<p align="center">
  <img src="banner.svg" alt="Gubernator: container orchestration for the machines you already have" width="100%">
</p>

You have a few servers and a `docker-compose.yml`. Swarm feels thin and Kubernetes feels like a second job. **Gubernator** runs your Compose files across those servers from one binary, `gbnt`, with a web dashboard, HTTPS ingress, DNS, backups and monitoring already wired together.

<p align="center">
  <a href="https://github.com/gubernator-org/gubernator"><b>Source</b></a> &nbsp;·&nbsp;
  <a href="https://gubernator-org.github.io/gubernator/"><b>Documentation</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/gubernator-org/gubernator/releases"><b>Releases</b></a> &nbsp;·&nbsp;
  <a href="https://hub.docker.com/r/cloudresources/gubernator"><b>Docker Hub</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/gubernator-org/gubernator/blob/main/manual-gubernator-v3.2.6.md"><b>Manual en español</b></a>
</p>

<img src="https://raw.githubusercontent.com/gubernator-org/gubernator/main/docs/images/v4.1.5/cluster-topology.png" alt="Cluster topology in the dashboard: ingress routes on the left, stacks in the middle, and the containers running on each host on the right" width="100%">

### Try it

```bash
docker run -d --name gbnt-manager \
  -p 4000:4000 -p 4001:4001 -p 4002:4002 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v gubernator-data:/data -v gubernator-home:/root/.gbnt \
  -e GBNT_WEB=true -e GBNT_WEB_USER=admin -e GBNT_WEB_PASSWORD='choose-a-password' \
  cloudresources/gubernator:latest serve
```

Open `http://localhost:4001` for the dashboard, or deploy from the terminal:

```bash
gbnt stack deploy -c docker-compose.yml my-stack
```

### What you get

| Area | Included |
|---|---|
| **Compose, across hosts** | Placement by label, architecture or GPU, replicas, and stacks that spread over several machines |
| **Updates without downtime** | Rolling and blue-green deploys with health checks, and rollback to an earlier revision |
| **Ingress and DNS** | Caddy and CoreDNS configured from your Compose labels |
| **Storage** | GlusterFS and network mounts, encrypted backups, scheduled snapshots |
| **Observability** | Prometheus, Grafana and Loki in one command, SLOs, live container logs, eBPF traffic map |
| **Security** | LDAP, Active Directory and roles, encrypted secrets, image scanning, compliance checks |

### A short dictionary

The project borrows its vocabulary from Rome, and you will meet it in the docs and the CLI.

| Gubernator says | It means |
|---|---|
| The Senate | The managers |
| Centurion | A worker node |
| Legion | A stack and its services |
| The Aqueducts | Ingress and DNS |
| The Praetorian Guard | Secrets and access control |

### Join in

Bug reports and pull requests are welcome in [gubernator-org/gubernator](https://github.com/gubernator-org/gubernator/issues). It is written in Go, with a Flutter dashboard, under the GPL-3.0 license.
