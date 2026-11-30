# Container Dashboard on FABRIC

CSC 478 Cloud Engineering · Ethan Charest

This project takes the **Container Dashboard**, a three-tier web app I built in CSC 468 (Nginx frontend, Flask REST API, PostgreSQL database), and moves it from a single Docker host onto a **three-node Kubernetes cluster (RKE2) on the FABRIC testbed**.

In CSC 468 the whole app ran with Docker Compose on one CloudLab VM, so if that machine went down, the app went down. Here, every step is automated, from creating the virtual machines to running the app, and Kubernetes keeps the app running: it spreads copies across machines, replaces failed containers, and scales on demand.

**Status:** the full pipeline works end to end. GitHub Actions builds the images, `notebooks/deploy.ipynb` builds the cluster and deploys the app with Helm, and `notebooks/project_tests.ipynb` checks scaling, self-healing, persistence, upgrades and rollbacks, and recovery from node maintenance and node failure.

## Architecture

![Implemented architecture](docs/architecture.svg)

The system has three stages, each owned by a different tool:

| Stage | Tool | Result |
|---|---|---|
| **Build** | GitHub Actions | Frontend and backend images on GitHub Container Registry (GHCR) |
| **Infrastructure** | FABlib + Ansible (`notebooks/deploy.ipynb`) | 3 Ubuntu VMs on a private network, running RKE2 Kubernetes, with an NFS share and Helm |
| **Application** | Helm (`notebooks/deploy.ipynb`) | The Container Dashboard running in namespace `csc478` |
| **Verification** | `notebooks/project_tests.ipynb` | Nine PASS/FAIL tests of the running system |

**Request path:** browser → SSH tunnel through the FABRIC bastion → Traefik ingress (port 80) → `frontend` Service → Nginx pods → `/api/` → `backend` Service → Flask pods → `db` Service → PostgreSQL → files on the NFS share on node1.

The architecture planned in Deliverable 1 is in [`docs/architecture-deliverable1.svg`](docs/architecture-deliverable1.svg). What changed and why is described under [Changes since Deliverable 1](#changes-since-deliverable-1).

## Repository layout

```
.
├── .github/workflows/build-images.yml   CI: builds and pushes both images to GHCR
├── app/                                 the application source
│   ├── backend/                         Flask API (Gunicorn) + Dockerfile
│   ├── frontend/                        Nginx config, static UI + Dockerfile
│   ├── db/init.sql                      schema for local runs
│   └── docker-compose.yml               run the app locally without a cluster
├── charts/dashboard/                    Helm chart for the app on Kubernetes
│   ├── values.yaml                      every setting: replicas, image tag, storage, failover, ingress
│   ├── files/init.sql                   schema (Helm can only read files inside the chart)
│   └── templates/                       Deployments, StatefulSet, Services, PV/PVC, Secret, ConfigMaps, Ingress, PodDisruptionBudgets
├── notebooks/
│   ├── deploy.ipynb                     builds the cluster, deploys the app, opens the tunnel
│   └── project_tests.ipynb              tests the running system, PASS/FAIL
├── playbook/                            Ansible
│   ├── playbook-nfs.yml                 NFS server on node1, clients on node2/node3
│   ├── playbook-helm.yml                installs Helm on node1
│   └── (inventory, prereqs and RKE2 playbooks are generated on every run)
├── docs/                                Deliverable 1 report and architecture diagrams
└── resume/
```

## How to run it

### Prerequisites

- The course's `fabric-examples` environment running in Docker, with a valid FABRIC configuration (bastion key, slice key, project ID).
- This repository cloned into a git-ignored folder inside `fabric-examples`:

  ```bash
  cd fabric-examples
  mkdir projects && echo '*' > projects/.gitignore
  git clone https://github.com/ethancharest/CSC478-project.git projects/csc478-project
  ```

- `projects/` mounted into the container. Add `docker-compose.override.yml` next to the course's `docker-compose.yml`, then restart the container:

  ```yaml
  services:
    fabric:
      volumes:
        - ./projects:/home/fabric/projects
  ```

### 1. Deploy everything: `notebooks/deploy.ipynb`

Open it and **Run All**. It takes about 15–30 minutes and needs no other steps:

1. **Build the cluster.** Deletes any slice left from an earlier run, then finds a FABRIC site with enough free cores and RAM. If anything fails at a site, it deletes that slice and tries the next one. It creates 3 VMs (8 cores, 10 GB RAM, 50 GB disk each) on a private L2 network, `192.168.1.0/24`, generates the Ansible inventory and playbooks from the course templates, pins the RKE2 release, and runs four playbooks in order: **prereqs → NFS → RKE2 → Helm**. node1 becomes the RKE2 server and NFS server; node2 and node3 join as agents.
2. **Check the cluster.** All 3 nodes must be `Ready` on the pinned RKE2 version, and a test nginx app must answer on port 30080. The test app is then removed.
3. **Deploy the app.** Uploads `charts/dashboard` to node1, runs `helm lint`, then:

   ```bash
   helm upgrade --install dashboard <chart> --namespace csc478 --create-namespace \
     --set image.tag=sha-<commit> --wait --timeout 10m
   ```

4. **Verify it.** Lists the pods, Services, Ingress and PVC, and calls `/api/data` through the ingress several times. Different pod names come back, which shows the load balancing.
5. **Open it.** Starts an SSH tunnel through the FABRIC bastion in the background and checks that the app answers through it. Then open **http://localhost:3000** on your computer. Port 3000 is one of the ports the course container publishes.

Ansible output for each site goes to `notebooks/logs/<site>-ansible.log`, and the tunnel's output to `notebooks/logs/tunnel.log`. If the kernel restarts, set `RECONNECT = True` in section 9 to find the running slice and restart the tunnel without rebuilding.

### 2. Test it: `notebooks/project_tests.ipynb`

With the app deployed, open it and **Run All**. It takes about 10–15 minutes. Each test reports **PASS** or **FAIL** with its evidence and undoes its own changes, and a summary table is printed at the end.

| # | Test | Passes when |
|---|---|---|
| 1 | Cluster health | 3 nodes Ready on one RKE2 version, NFS export visible, Helm installed |
| 2 | App reachable | `/api/health` answers through the ingress with the database connected |
| 3 | Load balancing | 20 requests are answered by at least 2 different backend pods |
| 4 | Scaling | `helm upgrade --set backend.replicas=5` gives 5 serving pods on more than one node, then rolls back |
| 5 | Self-healing | A deleted backend pod is replaced automatically |
| 6 | Persistence | A log entry survives the database pod being deleted and recreated |
| 7 | Helm upgrade and rollback | An upgrade rolls out a new `environment` setting; `helm rollback` restores the old one |
| 8 | Node drain | A worker is drained for maintenance; its pods move and at least 95% of health checks succeed |
| 9 | Node failure | A worker's private network interface is taken down; it goes NotReady, its pods are replaced on the other nodes, the app is degraded for at most 120 s, and the node rejoins afterwards |

Tests 8 and 9 use a worker that is not running the database pod. A background probe on node1 calls `/api/health` once per second during the upgrade and node tests. For a planned drain the bar is zero downtime in practice (95% of checks). For an unplanned failure some requests are bound to time out until Kubernetes declares the node dead (about 50 s), so that test measures how long the app was degraded instead. Individual tests can be turned off in the notebook's Setup cell.

### 3. Clean up

The last section of `deploy.ipynb` has three flags, all off by default: `STOP_TUNNEL`, `UNINSTALL_APP` (runs `helm uninstall`; the database Secret and the data on NFS are kept on purpose) and `DELETE_SLICE`.

## How it works

### Build: GitHub Actions

`.github/workflows/build-images.yml` runs on every push to `main` that changes `app/`, on version tags (`v*`), or manually from the Actions tab.

- A matrix builds `frontend` and `backend` in parallel for `linux/amd64`.
- It logs in to GHCR with the workflow's temporary `GITHUB_TOKEN`, so no secrets are stored, and the workflow only gets `contents: read` and `packages: write`.
- Each image is tagged `latest` and `sha-<commit>`, plus `<version>` on release tags.
- `deploy.ipynb` deploys the `sha-` tag of the newest commit that changed `app/`, so the cluster runs exactly the code in the repo. It checks that the tag exists on GHCR first, and falls back to `latest` with a message if it doesn't. `IMAGE_TAG` in its Configuration cell overrides this.
- Layer caching keeps rebuilds fast.

The images are public: `ghcr.io/ethancharest/csc478-frontend` and `ghcr.io/ethancharest/csc478-backend`. The cluster never builds anything; containerd on each node pulls these images.

### Infrastructure: FABlib and Ansible

- **FABlib** creates the slice: three `default_ubuntu_22` VMs, each with a basic NIC on a shared L2 network, with static addresses `192.168.1.1–3`.
- **Ansible** configures the VMs over SSH through the FABRIC bastion:
  - `playbook-prereqs.yml`: packages, swap off, kernel modules, sysctl, hostnames, `/etc/hosts`.
  - `playbook-nfs.yml`: node1 exports `/opt/data` to `192.168.1.0/24`; node2 and node3 mount it.
  - `playbook-rke2.yml`: installs RKE2 with `node-ip` set to the private address. It configures Canal (Flannel/Calico) to pick the private NIC, because FABRIC management interfaces are often IPv6-only and own the default route. This playbook is generated from the course template on every run, so `deploy.ipynb` pins the release afterwards by adding `INSTALL_RKE2_VERSION` (`RKE2_VERSION` in its Configuration cell, currently `v1.36.5+rke2r1`) to both install commands. If the template ever changes so that this no longer matches, the notebook stops rather than installing an unpinned version.
  - `playbook-helm.yml`: installs Helm on node1.

### Application: the Helm chart

`charts/dashboard` creates everything in namespace `csc478`:

| Object | Purpose |
|---|---|
| `frontend` Deployment (2) + Service | Nginx serves the UI and proxies `/api/` to `backend:5000` |
| `backend` Deployment (3) + Service | Flask API under Gunicorn; readiness and liveness probes on `/api/health` |
| `postgres` StatefulSet (1) + `db` Service | PostgreSQL; a StatefulSet guarantees only one database pod at a time |
| PersistentVolume + Claim | Static NFS volume, `192.168.1.1:/opt/data`, reclaim policy `Retain` |
| Secret | Random database password, generated on the first install |
| ConfigMaps | `ENV`, `DB_HOST`, `DB_NAME`, and `init.sql` |
| Ingress | Traefik routes port 80 to the frontend; the only way into the cluster |
| PodDisruptionBudgets | A drain must leave at least one frontend and one backend pod running |

Design decisions:

- **Service names stay `frontend`, `backend` and `db`.** These are the hostnames the CSC 468 code already used, so Kubernetes DNS replaces Docker Compose networking with no code changes.
- **The database lives on NFS.** The Postgres pod can be rescheduled to any node and still find its data.
- **Postgres runs as uid 70, not root.** The NFS export squashes root, and Postgres's normal root startup fails on NFS.
- **The password is never in Git.** Helm generates it on the first install, and the Secret is kept on `helm uninstall`, so a reinstall still matches the existing database files.
- **The database has a startup probe.** It allows up to 5 minutes for the first initialization over NFS before liveness checks begin.
- **Topology spread constraints** put frontend and backend replicas on different nodes.
- **Fast failover.** When a node stops responding, Kubernetes normally waits 300 seconds before moving its pods. The chart's `failover.tolerationSeconds: 30` lowers that for the frontend and backend. The trade-off is that a short network blip can also move pods.
- **Pods finish serving before they stop.** Kubernetes removes a stopping pod from the load balancer at the same moment it tells the pod to stop, and the routing takes a moment to catch up. A 5-second `preStop` delay (`shutdownDelaySeconds`) keeps frontend and backend pods answering during that gap. The node drain test found this: without it, about 1 request in 20 failed during a drain.
- **Config changes roll the backend.** The backend reads its settings from the ConfigMap only at startup, so its pod template carries a checksum of the ConfigMap. Changing a setting with `helm upgrade` changes the checksum, which triggers a rolling update.
- **The Downward API** passes each backend pod its own pod, node and namespace name, which the dashboard displays. Refreshing the page shows requests being balanced across pods and nodes.

### Application changes from CSC 468

- Flask now runs under Gunicorn and as a non-root user.
- `/api/data` reports the pod, node and namespace.
- The dashboard's "Served By" card refreshes every 3 seconds.
- Fixed a cross-site scripting issue: log entries are inserted as text, not HTML.
- Database connections always close, and invalid POST bodies return 400.

## Local development

To run the app without a cluster:

```bash
cd app
docker compose up --build
```

Then open http://localhost. This uses the same Dockerfiles that GitHub Actions builds from.

## Changes since Deliverable 1

| Deliverable 1 plan | What was built | Why |
|---|---|---|
| A FABlib notebook for the VMs, then an Ansible notebook that installs RKE2 **and** deploys the app | One notebook, `deploy.ipynb`, builds the cluster and deploys the app; a second, `project_tests.ipynb`, tests it | One Run All rebuilds the whole system; the tests are separate so anyone can check the system without reading the deployment code |
| Plain Kubernetes files applied with `kubectl` | A **Helm chart** | One versioned release: install, upgrade, roll back and uninstall with one command, with settings in one `values.yaml` |
| Simple local storage that ties the database to one node | **NFS** share from node1 | The database pod can move between nodes and keep its data |
| Push images to GHCR | Automated with **GitHub Actions** | Every change to `app/` produces versioned images without manual steps |
| Expected to configure NAT64 for IPv6-only sites | Not needed so far | The nodes reached GitHub and GHCR at the sites used |
| Pin the RKE2 version | Pinned by `deploy.ipynb` after the playbook is generated | The course template installs whatever release is current, which would make rebuilds differ |
| Users reach the app through the ingress | Ingress plus an **SSH tunnel** through the FABRIC bastion, started by `deploy.ipynb` | The VMs have no public addresses, so the bastion is the only way in |
| Test that the app recovers when a container or node fails | `project_tests.ipynb`: self-healing, node drain, and a real node failure | Each goal from the report has a test that passes or fails on evidence |

## Known limitations

- **node1 is a single point of failure.** It is the Kubernetes control plane, the NFS server and the entry point for the tunnel, so the node tests only fail node2 or node3.
- **One database replica.** Two Postgres processes can't share a data directory; real replication would need a Postgres operator. If the database's node fails, Kubernetes deliberately does not start a second copy elsewhere until that node is confirmed gone, so the database stays down until the node returns.
- **Pods don't move back on their own.** After a drain or failure, the returning node stays empty until pods are rescheduled. The tests restore the balance with a rolling restart.
- **Reaching the app needs the tunnel.** The FABRIC VMs have no public IPv4 addresses.

## Documents

- [Deliverable 1 technical report (PDF, includes resume)](docs/Deliverable1.pdf)
- [Deliverable 1 architecture diagram](docs/architecture-deliverable1.svg)
- [Resume](resume/resume.pdf)
