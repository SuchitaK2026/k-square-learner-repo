# Day 2 notes — Kubernetes on AWS (EKS) + the answers days/day-01/task.md expects

## Answers to the three questions `days/day-01/task.md` grades

### 1. Image size before and after, and the user it runs as

- `claimdesk:before` (starter Dockerfile): **456MB**

- `claimdesk:day1` (multi-stage, python:3.12-slim): **68.9MB** — ~84.9% smaller

- `docker run --rm claimdesk:day1 whoami` → **appuser** (non-root)

Full Docker write-up: [days/day-01/notes.md](../day-01/notes.md).

### 2. App pod deletion — `kubectl get pods -o wide`, before and after

BEFORE:

```text
NAME                         READY   STATUS    RESTARTS   AGE   IP       NODE
claimdesk-7f69f4f754-p5lll    1/1     Running   0          —     —        —
claimdesk-7f69f4f754-qt9lb    1/1     Running   0          —     —        —
postgres-5b8785d7fd-kc4hg    1/1     Running   0          —     —        —
```

`kubectl delete pod claimdesk-7f69f4f754-p5lll` — the ReplicaSet immediately created a replacement:

```text
NAME                         READY   STATUS    RESTARTS   AGE   IP       NODE
claimdesk-7f69f4f754-p5lll    —       Deleted   —          —     —        —
claimdesk-7f69f4f754-qt9lb    1/1     Running   0          —     —        —
postgres-5b8785d7fd-kc4hg    1/1     Running   0          —     —        —
```

The replacement pod was created automatically and the deployment returned to 2/2 running replicas.

One sentence: the deployment self-healed — a new claimdesk pod started automatically, which is why the app runs 2 replicas: one can fail while the other keeps serving.

### 3. What happened to the claims when the Postgres pod was deleted

After `kubectl delete pod postgres-5b8785d7fd-kc4hg`, the ReplicaSet replaced the database

pod with `postgres-5b8785d7fd-z9722`, and `curl localhost:8080/claims` returned `[]` (empty). Postgres kept its data in an

`emptyDir` volume, which lives and dies with the pod, so the claims were wiped and the app

recreated an empty table on the next request. This is expected on Day 1 — persistence is

fixed on Days 2 and 4 (persistent volume / managed database).

## How the deployment was done

1. **Verified the existing setup**: `aws sts get-caller-identity`, `eksctl get cluster`,

   `kubectl get nodes -o wide`, ECR repo/image checks — cluster `suchita-cluster`, AWS account

   `540553461942`, image `540553461942.dkr.ecr.ap-south-1.amazonaws.com/dev/claimdesk:day1`

   all healthy.

2. **Wiped the demo state** (deployments, services, secrets, ConfigMaps left by an earlier

   classroom demo) so the task ran from scratch.

3. **Completed the task TODOs**:

   - `k8s/app.yaml`: `replicas: 1 -> 2`, image -> ECR URI (TODOs 2 and 3)

   - `k8s/config.yaml`: password filled in both `POSTGRES_PASSWORD` and `DATABASE_URL` (TODO 1)

   - Postgres deployed with the repo's own `k8s/postgres.yaml`, unchanged

4. **Deployed in order**: `kubectl apply -f k8s/config.yaml -f k8s/postgres.yaml -f k8s/app.yaml`

   then `kubectl rollout status` — 2 claimdesk pods + 1 postgres pod Running.

5. **Seeded**: `python3 scripts/seed.py http://localhost:8080` through

   `kubectl port-forward svc/claimdesk 8080:80` — created the 4 sample claims and read them

   back with `curl localhost:8080/claims`.

6. **Break tests**: as documented in the answers above.

## Problems hit during the session and how they were fixed

- **`0/3 nodes are available: 3 Too many pods`** — EKS gives every pod a real VPC IP

  address; t3.micro nodes only have a few spare IPs after system pods (kube-proxy, aws-cni,

  ebs-csi) take theirs. The cluster was kept at 3 worker nodes, and the separate `suchita`

  deployment was scaled to 0 replicas to keep the required 3 application pods running.

- **CrashLoop after editing `config.yaml`** — editing a file does nothing until

  `kubectl apply -f k8s/config.yaml` runs; and after applying, running pods keep their old

  env until `kubectl rollout restart deployment/claimdesk`. Both steps fixed it

  (in between, the pods CrashLooped with database connection errors).

- **Double port-forward** — two background `kubectl port-forward` processes fought over

  port 8080 (the first died with its pod during the break test). Fixed with

  `pkill -f "kubectl port-forward"` and one clean restart.

- **Seed script dependency** — `httpx` is dev-only (not in the runtime image by design),

  so the script runs from the repo with a throwaway venv; `apt install python3.12-venv`

  was needed first on the EC2.

## Cost hygiene

EKS control plane + worker nodes bill hourly (~$0.15–0.17/hr for this setup: control

plane $0.10, 3 × t3.micro workers, public IPv4 addresses). Keep the cluster running only

while it is needed, and clean up resources when the assignment is complete.

The cluster used for this work is `suchita-cluster` in `ap-south-1`.
