
# Day 4 – Running ClaimDesk on Kubernetes

Today I took the ClaimDesk app (`ksuchita/claimdesk`) and put it through the things Kubernetes is actually good at: deploying a version, updating it without downtime, rolling it back, scaling it, and watching it heal itself when things break.

Everything ran on my two-node cluster: `kmaster` (control plane) and `kworker` (where the pods run).

Below is each step with its screenshot and what I took away from it.

---

## 1. Getting the images onto Docker Hub

Before anything else, Kubernetes needs something to pull. I checked the Docker Hub API to confirm both versions of the app were published.

| Tag | Last updated |
|---|---|
| `v2` | 2026-12-17, 10:16 UTC |
| `v1` | 2026-12-17, 10:00 UTC |
| `day1` | 2026-12-14, 10:30 UTC |

`v1` and `v2` are ready to go, and `day1` is the image from my first day.

![Docker Hub v1 and v2 images](images/01-dockerhub-v1-v2.png)

---

## 2. Deploying v1

I started with the baseline: a Deployment running two replicas of `ksuchita/claimdesk:v1`.

- Deployment showed `2/2` ready, up to date and available.
- Both Pods were `Running` with 0 restarts, on `kworker`.

Nothing fancy yet, just a healthy starting point to compare everything else against.

![V1 deployment](images/02-v1-deployment.png)

---

## 3. Rolling update to v2

Then I switched the Deployment over to `v2`.

The Pod names changed from `claimdesk-84b4c4f95-...` to `claimdesk-69695565d4-...`. That changed hash means Kubernetes created a brand-new ReplicaSet for v2 and replaced the Pods through a rolling update.

The Deployment still showed `2/2` ready, and the new Pods were running.

Commands used:

```bash
kubectl set image deployment/claimdesk claimdesk=ksuchita/claimdesk:v2
kubectl rollout status deployment/claimdesk --timeout=180s
kubectl get deployment claimdesk -o wide
```

![Rolling update](images/03-rolling-update.png)

---

## 4. Checking the API

To make sure the app was really working (and not just "Running"), I called the API:

```bash
curl http://localhost:8080/claims
```

It returned a claim for **Priya Nair**: policy `MM-POL-10234`, a motor claim for `45000.00`, describing rear bumper damage in a parking lot, with status `submitted`.

I compared the behavior of both image versions:

| Version | Claim description returned |
|---|---|
| v1 | `Rear bumper damage, parking lot` |
| v2 | `rear bumper damage, parking lot` |

The v2 application converts the returned claim descriptions to lowercase. This difference confirmed that the updated application version was serving requests.

![API response comparison](images/04-api-comparison.png)

---

## 5. Rolling back to v1

Next I pretended v2 was a bad release and rolled back.

Kubernetes confirmed `successfully rolled out`, the image was `v1` again, and the Pods were named `claimdesk-84b4c4f95-...`, the same hash as the original v1 Pods.

It reused the previous ReplicaSet instead of building a new image. That's why rollbacks are so quick.

Commands used:

```bash
kubectl rollout undo deployment/claimdesk
kubectl rollout status deployment/claimdesk --timeout=180s
kubectl get deployment claimdesk -o wide
kubectl get pods -l app=claimdesk -o wide
```

![Rollback to v1](images/05-rollback.png)

---

## 6. Scaling up from 2 to 5

I bumped the replicas to 5.

The Deployment showed `5/5` ready: the two older Pods kept running, and three new ones joined them.

Scaling up adds capacity by increasing the desired replica count.

Commands used:

```bash
kubectl scale deployment claimdesk --replicas=5
kubectl rollout status deployment/claimdesk --timeout=180s
kubectl get deployment claimdesk
kubectl get pods -l app=claimdesk -o wide
```

![Scaling from 2 to 5](images/06a-scaling-2-to-5.png)

---

## 7. When things break

### 7A. A missing Pod gets replaced

I deleted one of the running ClaimDesk Pods to test Kubernetes self-healing.

Command used:

```bash
kubectl delete pod <claimdesk-pod-name>
kubectl get deployment claimdesk
kubectl get pods -l app=claimdesk -o wide
```

The Deployment returned to `2/2` ready. A new Pod was created by the ReplicaSet to get back to the desired replica count.

The replacement had a new Pod name, showing that Kubernetes created a new Pod rather than recovering the deleted one.

![Pod recovery](images/07a-pod-recovery.png)

### 7B. A crashed container gets restarted

This one was my favourite. The app has an admin endpoint that deliberately crashes it.

Command used:

```bash
curl -X POST http://localhost:8081/admin/crash
```

A couple of things happened here:

- My first attempt failed with `command not found`. A stray `[200~` got pasted into the command (a terminal paste glitch). Retyping it worked.
- The real call returned `Empty reply from server`. That's expected, since the app dies before it can answer.
- Afterwards, Pod `bb6rp` showed `RESTARTS 1` and was `Running` again, with the same name and IP.

So this wasn't a new Pod. The kubelet on the node noticed the container died and restarted it in place.

Verification command:

```bash
kubectl get pods -l app=claimdesk -o wide
```

| | Pod deleted (7A) | Container crashed (7B) |
|---|---|---|
| Handled by | ReplicaSet | kubelet |
| What you see | A new Pod name and IP | Same Pod, restart count goes up |

![Container failure recovery](images/07b-container-recovery.png)

---

## 8. Scaling back down to 1

Finally I scaled down to a single replica.

The Deployment showed `1/1` with the `xpd4j` Pod still running. After the extra Pod terminated, one Pod remained ready.

Commands used:

```bash
kubectl scale deployment claimdesk --replicas=1
kubectl get deployment claimdesk
kubectl get pods -l app=claimdesk -o wide
```

![Scaling from 5 to 1](images/06b-scaling-5-to-1.png)

---

## Commands I used

```bash
kubectl get deployment claimdesk -o wide
kubectl get pods -l app=claimdesk -o wide
kubectl set image deployment/claimdesk claimdesk=ksuchita/claimdesk:v2
kubectl rollout status deployment/claimdesk --timeout=180s
kubectl rollout undo deployment/claimdesk
kubectl scale deployment claimdesk --replicas=5
kubectl scale deployment claimdesk --replicas=1
kubectl delete pod <claimdesk-pod-name>
```

## What I learned

- A Deployment manages ReplicaSets, and ReplicaSets manage Pods. Each image version gets its own ReplicaSet (that's the hash in the Pod name).
- Rolling updates replace Pods gradually.
- Rollbacks are fast because the old ReplicaSet is still around.
- Scaling is changing the desired replica count.
- Kubernetes heals at two levels: the ReplicaSet replaces missing Pods, and the kubelet restarts crashed containers.

## Conclusion

Day 4 gave me practical experience with Kubernetes Deployments, ReplicaSets, rolling updates, rollbacks, scaling, and automatic recovery. I verified these behaviors using the ClaimDesk application running on my AWS two-node cluster.
