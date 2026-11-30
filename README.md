# Repo to learn docker swarm

A local Docker Swarm playground. `docker-compose.yml` starts three Docker-in-Docker
containers (`manager1`, `worker1`, `worker2`) on one network, so you can build a real
multi-node swarm on a single machine.

How Swarm works behind the scenes (open them in draw.io, app.diagrams.net, or the VS Code draw.io extension):

- [`docs/swarm-behind-the-scenes.drawio`](docs/swarm-behind-the-scenes.drawio): stack deploy (control plane) and networking (data plane)
- [`docs/swarm-updates-and-more.drawio`](docs/swarm-updates-and-more.drawio): rolling updates, rollback, task lifecycle,
  self-healing, Raft leader election, and how secrets reach a container

---

## 0. Prerequisites

- Docker Engine with the Compose plugin (`sudo docker compose version`). Commands here use `sudo`; drop it if your user is in the `docker` group.
- `curl` on the host
- **The `br_netfilter` kernel module.** Swarm's overlay and ingress networks need it
  inside the DinD nodes. Without it, published ports and service-to-service traffic
  can fail. Load it now, and make it load at boot:

  ```bash
  sudo modprobe br_netfilter
  echo br_netfilter | sudo tee /etc/modules-load.d/br_netfilter.conf
  ```

  Check that it is loaded:

  ```bash
  lsmod | grep br_netfilter
  ```

---

## 1. Start the lab

```bash
sudo docker compose up -d
sudo docker compose ps
```

`manager1` mounts the repo's `stacks/` folder at `/stacks`. If you edit `docker-compose.yml`
while the lab is running, run `sudo docker compose up -d` again to apply it.

Add these shell aliases so you can run Docker commands on each node:

```bash
alias m='sudo docker compose exec manager1 docker'   # run docker on manager1
alias w1='sudo docker compose exec worker1 docker'   # run docker on worker1
alias w2='sudo docker compose exec worker2 docker'   # run docker on worker2
```

> `docker compose exec` gives the command a TTY by default. When you pipe something
> into a command (`... | m secret create ...`), use `sudo docker compose exec -T manager1 docker ...`.

To get a shell inside a node instead:

```bash
sudo docker compose exec manager1 sh
```

---

## 2. Create the swarm

```bash
# Turn manager1 into the first manager
m swarm init --advertise-addr eth0

# Get the worker join token
TOKEN=$(sudo docker compose exec -T manager1 docker swarm join-token -q worker)

# Join both workers (manager1 resolves by name on the compose network)
w1 swarm join --token "$TOKEN" manager1:2377
w2 swarm join --token "$TOKEN" manager1:2377

# List the nodes (run this on a manager only)
m node ls
```

Other useful commands:

```bash
m info                          # look at the "Swarm:" section
m swarm join-token worker       # print the full join command for workers
m swarm join-token manager      # print the full join command for managers
m swarm join-token --rotate worker   # invalidate the old token
m node inspect manager1 --pretty
```

---

## 3. Services (from a compose file)

A **service** is the desired state ("run 3 copies of whoami"). Swarm runs it as **tasks**,
and each task is one container on some node.

You describe services in a compose file and deploy them as a **stack**. Swarm reads the
`deploy:` section. This repo has one stack file, [`stacks/web.yml`](stacks/web.yml),
mounted into `manager1` at `/stacks`. It has two services:

- `web`: 3 copies of `traefik/whoami` on port 8080
- `node-agent`: one `alpine` container on every node (global mode)

```bash
m stack deploy -c /stacks/web.yml demo

m stack ls                       # all stacks
m stack services demo            # services, named demo_<service>
m stack ps demo                  # tasks and the node each one runs on
m service logs -f demo_web       # logs from all replicas
```

Test the **routing mesh**. Port 8080 is published on every node, and manager1's port 8080
is mapped to your host:

```bash
for i in $(seq 6); do curl -s localhost:8080 | grep Hostname; done
```

The hostname changes because requests are spread across the replicas.

### Change the stack: edit the file and deploy again

`stack deploy` is also the update command. Swarm changes only what differs from the file.

- **Scale:** set `replicas: 6`, then run `m stack deploy -c /stacks/web.yml demo` and `m service ps demo_web`.
- **Rolling update:** change `WHOAMI_NAME: v1` to `v2` and deploy again. Run `m service ps demo_web`
  to see tasks replaced one at a time, 10s apart, and `curl -s localhost:8080` to see `Name: v2`.

### Rollback

Swarm remembers the previous version of each service, so you can go back one step:

```bash
m service rollback demo_web     # back to the previous spec (WHOAMI_NAME=v1)
m service ps demo_web           # tasks are replaced again, one at a time
curl -s localhost:8080 | grep Name
```

> The rollback only changes the running service. `stacks/web.yml` still says `v2`, so
> change it back to `v1` too, or the next `stack deploy` updates it to `v2` again.

**Automatic rollback:** `web.yml` sets `failure_action: rollback`. If new tasks fail during
an update, Swarm stops the update and rolls back on its own. To try it, set `image:` to
something that doesn't exist (for example `traefik/whoami:nope`), deploy, and watch
`m service ps demo_web`. Then fix the file.

`docker service` commands such as `m service scale demo_web=2` also work, but the next
`stack deploy` resets anything that differs from the file.

---

## 4. Node management

```bash
# Drain a node: its tasks move to other nodes (use this before maintenance)
m node update --availability drain worker1
m stack ps demo
m node update --availability active worker1

# Pause a node: it keeps its current tasks but gets no new ones
m node update --availability pause worker2
m node update --availability active worker2

# Promote or demote a node
m node promote worker1
m node ls                       # MANAGER STATUS shows Leader / Reachable
m node demote worker1
```

### Placement constraints

`stacks/web.yml` keeps `web` off the manager with this under `web.deploy`:

```yaml
      placement:
        constraints:
          - node.role == worker
```

```bash
m service ps demo_web           # all 3 tasks on worker1 / worker2, none on manager1
curl -s localhost:8080          # still works: manager1's routing mesh forwards to a worker
```

You can also use your own labels: `m node update --label-add zone=blue worker1`, then
`node.labels.zone == blue`.

### Simulate a node failure

```bash
m stack ps demo
sudo docker compose stop worker2     # "pull the plug"
m node ls                       # worker2 becomes Down after a few seconds
m service ps demo_web           # its tasks are rescheduled on other nodes
sudo docker compose start worker2
```

> Swarm does **not** move tasks back to a node when it comes back. Use
> `m service update --force demo_web` to spread them out again.

### Remove a node

```bash
w2 swarm leave                  # on the node itself
m node rm worker2               # on a manager, after it shows Down
```

---

## 5. Overlay networks

`stack deploy` creates an overlay network for the stack (`demo_default`), and every service
in the stack joins it. Services reach each other by name, from any node.

`node-agent` runs on every node, so use the one on manager1 as a client:

```bash
m network ls                    # demo_default, driver overlay, scope swarm
CID=$(sudo docker compose exec -T manager1 docker ps -q --filter name=demo_node-agent)
m exec -it $CID wget -qO- http://web       # "web" resolves through built-in DNS
m exec -it $CID nslookup web               # one virtual IP (VIP) that load-balances
m exec -it $CID nslookup tasks.demo_web    # one IP per task
```

---

## 6. Secrets

Secrets are encrypted in the swarm and mounted only into the services that use them,
at `/run/secrets/<name>`.

```bash
printf 'supersecret' | sudo docker compose exec -T manager1 docker secret create db_password -
m secret ls
m secret inspect db_password    # metadata only, never the value
```

Give it to `node-agent` by adding this to `stacks/web.yml`, then deploy again:

```yaml
  node-agent:
    # ...existing lines...
    secrets:
      - db_password

secrets:                        # top level, next to services:
  db_password:
    external: true              # created with the CLI above, so it is not in the repo
```

```bash
CID=$(sudo docker compose exec -T manager1 docker ps -q --filter name=demo_node-agent)
m exec $CID cat /run/secrets/db_password
```

**Configs** (`docker config create`, top-level `configs:`) work the same way but are not
encrypted, so use them for plain config files. Neither can be changed in place. To rotate
one, create it under a new name and point the stack file at it.

---

## 7. Stack commands

```bash
m stack ls                       # all stacks
m stack services <stack>         # its services and replica counts
m stack ps <stack>               # its tasks
m stack deploy -c <file> <stack> # create, or update after editing the file
m stack rm <stack>               # remove its services and networks
```

A stack file is a normal compose file, with two differences:

- `docker stack deploy` ignores `build:`, so images must already be built and pullable.
- `docker compose up` ignores most of `deploy:`, so use `stack deploy` for these files.

---

## 8. Cleanup

```bash
m stack rm demo
m secret rm db_password
sudo docker compose down -v          # removes the whole lab
```

To start over with a fresh swarm, run `sudo docker compose down -v && sudo docker compose up -d`
and repeat section 2.

---

## Cheat sheet

| Area     | Command                                           | What it does                         |
|----------|---------------------------------------------------|--------------------------------------|
| Swarm    | `docker swarm init --advertise-addr <ip>`         | Create a swarm                       |
|          | `docker swarm join --token <t> <mgr>:2377`        | Join a swarm                         |
|          | `docker swarm join-token worker\|manager`         | Show the join command                |
|          | `docker swarm leave [--force]`                    | Leave the swarm                      |
| Nodes    | `docker node ls`                                  | List nodes                           |
|          | `docker node update --availability drain <n>`     | Move tasks off a node                |
|          | `docker node update --label-add k=v <n>`          | Label a node                         |
|          | `docker node promote\|demote <n>`                 | Change a node's role                 |
| Services | `docker service create --name x --replicas N img` | Create a service                     |
|          | `docker service ls` / `ps <svc>`                  | List services / tasks                |
|          | `docker service scale <svc>=N`                    | Scale                                |
|          | `docker service update --image img:tag <svc>`     | Rolling update                       |
|          | `docker service rollback <svc>`                   | Roll back                            |
|          | `docker service logs -f <svc>`                    | Follow logs                          |
| Network  | `docker network create -d overlay <net>`          | Multi-host network                   |
| Secrets  | `docker secret create <name> -`                   | Create a secret from stdin           |
| Configs  | `docker config create <name> <file>`              | Create a config                      |
| Stacks   | `docker stack deploy -c file.yml <stack>`         | Create services from a compose file, or update them |
|          | `docker stack services\|ps\|rm <stack>`           | Inspect or remove a stack            |

### Things to remember

- Run swarm management commands (`node`, `service`, `stack`, `secret`) on a **manager**.
- Use an **odd number of managers** (1, 3, 5). With 3 managers, the swarm survives losing 1.
- Ports swarm uses: `2377/tcp` (management), `7946/tcp+udp` (node gossip), `4789/udp` (overlay traffic).
- Keep services in stack files and change them by editing the file and running `stack deploy` again.
