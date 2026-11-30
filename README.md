# Repo to learn docker swarm

A local Docker Swarm playground. `docker-compose.yml` starts three Docker-in-Docker
containers (`manager1`, `worker1`, `worker2`) on one network, so you can build a real
multi-node swarm on a single machine.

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

## 3. Services

A **service** is the desired state ("run 3 copies of nginx"). Swarm runs it as **tasks**,
and each task is one container on some node.

```bash
# whoami replies with its container hostname, which makes load balancing easy to see
m service create --name web --replicas 3 --publish 8080:80 traefik/whoami

m service ls                    # all services
m service ps web                # tasks and the node each one runs on
m service inspect web --pretty  # configuration
m service logs -f web           # logs from all replicas
```

Test the **routing mesh**. Port 8080 is published on every node, and manager1's port 8080
is mapped to your host:

```bash
for i in $(seq 6); do curl -s localhost:8080 | grep Hostname; done
```

The hostname changes because requests are spread across the replicas.

> Only port **8080** is mapped from manager1 to your host. To test other published ports
> (8081, 8083, ...), run the request from inside a node:
> `sudo docker compose exec manager1 wget -qO- localhost:8081`

### Scale

```bash
m service scale web=6
m service ps web
m service scale web=2
```

### Rolling update and rollback

```bash
m service create --name nginx --replicas 4 --publish 8081:80 \
  --update-parallelism 1 --update-delay 10s nginx:1.26

m service update --image nginx:1.27 nginx   # replaces tasks one at a time
m service ps nginx                          # old tasks show as "Shutdown"
m service rollback nginx                    # go back to the previous spec
```

Other things you can change on a running service:

```bash
m service update --env-add FOO=bar web
m service update --limit-memory 128M --reserve-cpu 0.1 web
m service update --publish-add 8082:80 web
m service update --force web                # redeploy without changing anything
```

### Global services

A global service runs one task on every node, which suits agents such as log or metrics
collectors:

```bash
m service create --name node-agent --mode global alpine sleep 1d
m service ps node-agent
```

### Remove services

```bash
m service rm web nginx node-agent
```

---

## 4. Node management

```bash
# Drain a node: its tasks move to other nodes (use this before maintenance)
m node update --availability drain worker1
m service ps web
m node update --availability active worker1

# Pause a node: it keeps its current tasks but gets no new ones
m node update --availability pause worker2

# Labels and placement constraints
m node update --label-add zone=blue worker1
m service create --name blue --replicas 2 \
  --constraint 'node.labels.zone==blue' nginx:alpine
m service create --name only-workers --replicas 2 \
  --constraint 'node.role==worker' nginx:alpine

# Promote or demote a node
m node promote worker1
m node ls                       # MANAGER STATUS shows Leader / Reachable
m node demote worker1
```

### Simulate a node failure

```bash
m service create --name ha --replicas 6 nginx:alpine
m service ps ha
sudo docker compose stop worker2     # "pull the plug"
m node ls                       # worker2 becomes Down after a few seconds
m service ps ha                 # its tasks are rescheduled on other nodes
sudo docker compose start worker2
```

> Swarm does **not** move tasks back to a node when it comes back. Use
> `m service update --force ha` to spread them out again.

### Remove a node

```bash
w2 swarm leave                  # on the node itself
m node rm worker2               # on a manager, after it shows Down
```

---

## 5. Overlay networks

Services on the same overlay network can reach each other by service name, from any node.

```bash
m network create -d overlay --attachable appnet
m network ls

m service create --name api --network appnet --replicas 2 traefik/whoami
m service create --name client --network appnet alpine sleep 1d

# Find the node that runs the client task, then exec into it on that node
m service ps client
# e.g. if it runs on worker1:
w1 ps --filter name=client -q
w1 exec -it <container-id> wget -qO- http://api    # service name works through built-in DNS
```

`api` resolves to a virtual IP (VIP) that load-balances across the replicas.
`tasks.api` resolves to each task's own IP:

```bash
w1 exec -it <container-id> nslookup tasks.api
```

---

## 6. Secrets and configs

Secrets are encrypted in the swarm and mounted only into the services that use them,
at `/run/secrets/<name>`.

```bash
printf 'supersecret' | sudo docker compose exec -T manager1 docker secret create db_password -
m secret ls

m service create --name db \
  --secret db_password \
  -e POSTGRES_PASSWORD_FILE=/run/secrets/db_password \
  postgres:16-alpine

m secret inspect db_password    # metadata only, never the value
```

Configs work the same way but are not encrypted. Use them for plain config files:

```bash
printf 'server { listen 80; location / { return 200 "hello from config\\n"; } }' \
  | sudo docker compose exec -T manager1 docker config create nginx_conf -

m service create --name cfg --publish 8083:80 \
  --config source=nginx_conf,target=/etc/nginx/conf.d/default.conf \
  nginx:alpine
```

Secrets and configs cannot be changed in place. To rotate one, create a new one and run
`service update --secret-rm old --secret-add new`.

---

## 7. Stacks (compose files on a swarm)

A **stack** deploys a whole compose file as swarm services. The `deploy:` section is what
Swarm reads.

```bash
cat <<'EOF' | sudo docker compose exec -T manager1 docker stack deploy -c - demo
services:
  web:
    image: traefik/whoami
    ports:
      - "8080:80"
    networks: [front]
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 5s
      restart_policy:
        condition: on-failure
networks:
  front:
    driver: overlay
EOF
```

Remove the `web` service from section 3 first (`m service rm web`), because both use port 8080.

```bash
m stack ls
m stack services demo
m stack ps demo
curl -s localhost:8080

# Re-run the same deploy command with changes to update the stack
m stack rm demo
```

---

## 8. Cleanup

```bash
m service rm $(sudo docker compose exec -T manager1 docker service ls -q)   # all services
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
| Stacks   | `docker stack deploy -c file.yml <stack>`         | Deploy or update a stack             |
|          | `docker stack services\|ps\|rm <stack>`           | Inspect or remove a stack            |

### Things to remember

- Run swarm management commands (`node`, `service`, `stack`, `secret`) on a **manager**.
- Use an **odd number of managers** (1, 3, 5). With 3 managers, the swarm survives losing 1.
- Ports swarm uses: `2377/tcp` (management), `7946/tcp+udp` (node gossip), `4789/udp` (overlay traffic).
- `docker compose up` ignores most of `deploy:`. `docker stack deploy` ignores `build:`, so images must already be built and pullable.
