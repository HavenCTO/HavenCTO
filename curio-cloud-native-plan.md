# Curio -> Cloud-Native Pipeline: Re-Architecture Plan

Date: 2026-12-27
Scope: filecoin-project/curio (Curio-PDP stack: Forest + YugabyteDB + Curio node), as currently run via the upstream `docker/docker-compose.yaml`.

---

## 1. Executive summary

Do not rewrite Curio's Go codebase. Curio is already a distributed task pipeline internally:
`harmony_task`/`harmony_task_history`/`harmony_task_machines` tables in YugabyteDB (HarmonyDB) act as
the work queue, HarmonyTask workers greedily claim tasks by type and capacity, `CurioChainSched` injects
new tasks per tipset, and nodes heartbeat every 10 minutes. A full code rewrite would be a multi-engineer
project and would forfeit upstream maintenance (e.g. the v1.28.3 scheduling overhaul).

The cloud-native goal is therefore **re-platforming**: split the monolith's process roles into
independently scalable Kubernetes workloads using Curio's native config **layers** (zero code changes),
replace single-host stateful components with managed/HA equivalents, and add pipeline-style orchestration
(scheduling, alerting, autoscaling) where safe.

## 2. Current architecture (as-is)

| Service | Role | Constraint |
|---|---|---|
| `curio` | Monolith: PDP HTTP API (:12300), all HarmonyTasks, admin GUI (:4701) | Long-running; serves uploads + `/piece/{cid}` synchronously |
| `yugabyte` | HarmonyDB: task queue, config layers, PDP state, piece index (YSQL + YCQL) | Needs low-latency SSD; losing it loses all pipeline state |
| `forest` | Chain node: tipset reads, message submit | Needs fast disk; 1 replica suffices read-wise |
| piece-server / indexer / contracts-bootstrap | Dev-aux services only | Not needed in prod PDP flow |

Hard limits (no full serverless): the RPC service URL must be a stable public HTTPS endpoint answering
PDP requests; pieces go up to 64 GiB (exceeds API Gateway/Lambda limits); HarmonyDB/Forest need fast
disks; only piece payloads tolerate slow/object storage.

## 3. Target architecture (to-be)

### 3.1 Workload split via config layers (no code changes)

| Workload (K8s) | Layers | Claims | Node group | Scaling |
|---|---|---|---|---|
| `pdp-api` (Deployment, 2-6) | `base,pdp-http` | none; HTTP serve only | general | HPA on CPU/connections |
| `pdp-workers` (Deployment) | `base,pdp` | ParkPiece, PDPCommP, pdpv0/v1 add-pieces, init/next prove, payments, GC | general | `kubectl scale` or KEDA on `harmony_task` depth |
| `post-workers` (Deployment) | `base,wdpost,wnpost` | WdPost(+Recover/Submit), WinningPoSt | time-critical (taints, PriorityClass `post-critical`) | fixed, over-provisioned |
| `seal-workers` (full Curio only) | `base,sdr,treerc,finalize,movestorage` | SDR, SDRTrees, PoRep, Finalize, MoveStorage | GPU group | batch jobs pattern |
| `chain-node` (StatefulSet, 1) | -- | Forest, calibnet->mainnet | SSD group | single + warm spare |

Every worker pod registers in `harmony_task_machines` on start; the broker round-robins unclaimed
`harmony_task` rows by type/capacity; follower tasks fire on successful outcomes in
`harmony_task_history`; a pod death orphans task rows re-bid after the 10-minute heartbeat timeout.
K8s provides lifecycle; Harmony provides queue semantics.

### 3.2 Managed state layer

- **YugabyteDB**: YugabyteDB Aeon/YBM, >=3 nodes across AZs (prod). Dev: in-cluster StatefulSet on gp3.
  YCQL piece index must be backed up together with YSQL.
- **Piece payloads**: S3 via Mountpoint-S3 CSI (write-once/read-many) or FSx-for-Lustre if random-write
  patterns surface. Indexes stay in YCQL.
- **Wallet/signing key**: PDP key in `eth_keys` (role=pdp) in HarmonyDB, seeded once via a bootstrap Job.

### 3.3 Ingress and the registered Service URL

- NLB/ALB in front of `pdp-api` ClusterIP, `idle_timeout=3600`, target-type ip, drain with
  `terminationGracePeriodSeconds: 600` + preStop sleep so 64 GiB uploads finish.
- DNS of the Service URL moves to the LB alias only after parity is verified.

### 3.4 Observability

- `CurioNodeHeartbeatMissing` (>11 min stale heartbeat), `CurioTaskPoolStarved` (pending tasks, no
  capacity >15 min), `CurioTaskRetryStreak`, `CurioPostDeadlineRisk` (<30 min to deadline, 0 proven).
- Dashboards: queue depth per task type, claim rate, proof latency, API p95/p99.

## 4. Migration plan (strangler pattern)

1. **Phase 0 - Calibnet rehearsal** with free test funds.
2. **Phase 1 - Lift the DB**: backup/restore Yugabyte into managed YB; point compose at it.
3. **Phase 2 - Split API**: stand up `pdp-api` on same managed DB; shadow traffic; move Service URL DNS.
4. **Phase 3 - Move workers in batches**: `pdp-workers` then `post-workers`/`seal-workers`.
5. **Phase 4 - Payloads to S3**: verify a full prove cycle; keep on-disk fallback until it passes.
6. **Phase 5 - Optional lambda-shaped aux**: dashboards fan-out, health pages, cost reports only.
   Never uploads, never proofs.

**Done criteria:** two full proving periods with zero missed heartbeats; p99 < 2s for `/piece/{cid}`;
queue depth drains to 0 within minutes of a burst.

## 5. Risks and non-goals

- No API Gateway/Lambda in front of uploads or proofs.
- No moving HarmonyDB off fast/consensus-grade storage.
- No shrinking post-worker provisioning: missed WindowPoSt costs more than the node.
- Full serverless proof generation rewrite is out of scope.

## 6. Cost profile (AWS ballpark)

EKS + 3x managed YB + general (m6i.xlarge x3) + time-critical (m6id.xlarge x1) + SSD (i4i.large x1) +
S3 payload tier. Levers: Graviton where CGO-free builds allow; spot for `seal-workers` only.

## 7. References

- github.com/filecoin-project/curio `documentation/en/design/` (HarmonyDB / HarmonyTask / ChainScheduler)
- docs.curiostorage.org/design/harmony-tasks (task types)
- docs.curiostorage.org/getting-started/curio-pdp (disk constraints)
- github.com/filecoin-project/curio/releases (v1.28.3 scheduling overhaul)
- github.com/filecoin-project/curio `docker/docker-compose.yaml` (compose source of truth)
