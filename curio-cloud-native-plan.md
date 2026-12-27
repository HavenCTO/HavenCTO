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
independently scalable workloads using Curio's native config **layers** (zero code changes), replace
single-host stateful components with managed or outsourced equivalents, and add pipeline-style
orchestration (scheduling, alerting, autoscaling) where safe.

Two deployment profiles cover the same architecture's knobs at opposite cost points (see Section 6):

- **Cost-floor profile (~$37-40/mo compute before piece storage)**: two small EC2 hosts, outsourced
  chain node (Chain.Love), piece payloads on S3 Files (no local data volume), thin-provisioned virtual
  disks to satisfy capacity reporting cheaply, plus a self-built ARM (Graviton) Curio-PDP image. This
  is the profile to run on Calibration and as the solo-SP start.
- **HA profile**: the same layers split as Kubernetes workloads on EKS with managed YugabyteDB,
  per-stage autoscaling, and pipeline observability. This is the scale path once traffic or SLA
  demands it.

## 2. Current architecture (as-is)

| Service | Role | Constraint |
|---|---|---|
| `curio` | Monolith: PDP HTTP API (:12300), all HarmonyTasks, admin GUI (:4701) | Long-running; serves uploads + `/piece/{cid}` synchronously; stock images x86-only |
| `yugabyte` | HarmonyDB: task queue, config layers, PDP state, piece index (YSQL + YCQL) | Needs low-latency disk; NFS unsupported upstream; losing it loses all pipeline state |
| `forest` | Chain node: tipset reads, message submit | ~256 GiB minimum light node; or outsource |
| piece-server / indexer / contracts-bootstrap | Dev-aux services only | Not needed in prod PDP flow |

Hard limits (no full serverless): the RPC service URL must be a stable public HTTPS endpoint answering
PDP requests; pieces go up to 64 GiB (exceeds API Gateway/Lambda payload limits); HarmonyDB needs fast
non-NFS primary storage; only piece payloads tolerate slow/object storage.

## 3. Target architecture (to-be)

### 3.1 Workload split via config layers (no code changes)

A node started with `--layers=base,X,Y` only registers and claims the task types those layers enable.
Splitting layers = independent scaling per pipeline stage. In the cost-floor profile all of these rows
except `chain-node` collapse onto two VMs; the split below is the HA-profile form.

| Workload | Layers | Claims | Cost-floor host | HA-profile form |
|---|---|---|---|---|
| `pdp-api` | `base,pdp-http` | none; HTTP serve only | same VM as workers | Deployment 2-6 + LB + HPA |
| `pdp-workers` | `base,pdp` | ParkPiece, PDPCommP, pdpv0/v1 add-pieces, init/next prove, payments, GC | t3.small / t4g Curio host | Deployment, KEDA on queue depth |
| `post-workers` | `base,wdpost,wnpost` | WdPost(+Recover/Submit), WinningPoSt | Curio host (CPU-capacity limited) | time-critical node group + PriorityClass |
| `seal-workers` (full Curio only) | `base,sdr,treerc,finalize,movestorage` | SDR, SDRTrees, PoRep, Finalize, MoveStorage | n/a for PDP-only | GPU node group |
| `chain` | -- | Forest | **outsourced** (Chain.Love) | 1-replica StatefulSet or managed RPC |

Every worker registers in `harmony_task_machines` on start; the broker round-robins unclaimed
`harmony_task` rows by type/capacity; follower tasks fire on successful outcomes in
`harmony_task_history`; a node loss orphans task rows re-bid after the 10-minute heartbeat timeout.

### 3.2 State layer

- **YugabyteDB** (cost-floor): t4g.medium (ARM; official ARM image ships) with gp3; scheduled dumps to
  S3 because the DB holds the provider wallet key. (HA): YugabyteDB Aeon multi-AZ.
- **Piece payloads** (both profiles): S3 Files (AWS NFS-mounted S3) under the Curio host/container for
  payload data; pays per GB stored + file-system access instead of pre-allocated EBS. Indexes stay in
  YCQL regardless.
- **Wallet/signing key**: PDP key in `eth_keys` (role=pdp) in HarmonyDB; back it up; never a pod env var.

### 3.3 Ingress and the registered Service URL

- Cost-floor: single public IP / small ALB in front of the Curio host. HA: NLB/ALB in front of
  `pdp-api` ClusterIP, `idle_timeout=3600`, target-type ip, drain with
  `terminationGracePeriodSeconds: 600` + preStop sleep so 64 GiB uploads finish.
- DNS of the Service URL moves to the LB alias only after parity is verified (Phase 2).

### 3.4 Observability

- `CurioNodeHeartbeatMissing` (>11 min stale heartbeat), `CurioTaskPoolStarved` (pending tasks, no
  capacity >15 min), `CurioTaskRetryStreak`, `CurioPostDeadlineRisk` (<30 min to deadline, 0 proven).
- Dashboards: queue depth per task type, claim rate, proof latency, API p95/p99.

## 4. Migration plan (strangler pattern)

1. **Phase 0 - Calibnet rehearsal.** Run the cost-floor profile end-to-end on Calibration with free
   test funds (Graviton build: image tag `:calibnet-dev`), including one full proof cycle, before any
   mainnet commitment.
2. **Phase 1 - Lift the DB.** Move Yugabyte onto its own small host (or managed YB later); point the
   existing compose stack at it (`CURIO_DB_HOST` to the DB host's private IP, advertise that IP, open
   5433/9042 to the Curio host only, change default password). Set up scheduled S3 dumps now - the DB
   holds the wallet key.
3. **Phase 2 - Split API.** Stand up `pdp-api` separately; shadow traffic; move the Service URL DNS
   once proofs/retrieval match.
4. **Phase 3 - Move workers in batches.** Replace the compose `curio` with the worker profiles; Harmony
   re-bids work during transitions; watch queue depth + alerts.
5. **Phase 4 - Payloads to S3 Files.** Mount the piece path from S3 Files; verify a full prove cycle
   against S3-backed payload reads; keep on-disk fallback until it passes.
6. **Phase 5 - Optional lambda-shaped aux.** Only non-request-path jobs (dashboards fan-out, health
   pages, cost reports). Never uploads, never proofs.

**Done criteria:** two full proving periods with zero missed heartbeats; p99 < 2s for `/piece/{cid}`;
queue depth drains to 0 within minutes of a burst.

## 5. Risks and non-goals

- No API Gateway/Lambda in front of uploads or proofs (payload size + synchronous response).
- No NFS as YugabyteDB primary storage (unsupported upstream; see section 6 for the workaround and why
  it is not the default).
- No shrinking post-worker provisioning: missed WindowPoSt deadlines cost far more than the node.
- Thin-provisioned/virtual-disk tricks trade reliability for cost; they are Calibration-first
  experiments, not the default for a wallet-holding mainnet node.
- The ARM build compiles with official settings but has not had a runtime soak on Graviton; treat
  mainnet memory/proof behavior as unproven until the Calibration rehearsal passes.

## 6. Cost-optimized profile (target ~$37/mo + piece storage)

Design agreed in the prior cost-scoping session; keep it as the Calibration and solo-SP baseline.

| Component | Choice | Monthly (on-demand, approx.) |
|---|---|---|
| Curio host | x86 fallback t3.small (2 GB) ~$15; ARM t4g.small after self-built Graviton image | ~$12 |
| YugabyteDB host | t4g.medium (4 GB) ARM (official ARM image exists) | ~$25 |
| Chain node | Outsourced: Chain.Love hosted endpoint (free key; calibnet `wss://calibration.filecoin.chain.love/ws`) | $0 |
| Piece payloads | S3 Files mount under the Curio host/container | per GB stored + access fees; no pre-allocated EBS volume |
| Compute total | t4g.small + t4g.medium (x86 fallback: t3.small + t4g.medium ~ $40) | **~$37** |

### Compiling Curio-PDP for Graviton (ARM64)

Stock `filecoin/curio-pdp` Docker images ship x86-only, so ARM hosts need a local build. Only Curio
needs building: YugabyteDB already publishes an official ARM64 image.

```bash
# On a temporary LARGER Graviton instance (>=8 GB; 2 GB hosts OOM during the link step):
git clone https://github.com/filecoin-project/curio
cd curio
make docker/curio-pdp            # -> image tag :dev (mainnet-capable ARM64 build)
make docker/curio-pdp-calibnet   # -> image tag :calibnet-dev (start with this)

# Point the devnet/skiff compose at the local build:
# docker/skiff/.env ->  SKIFF_IMAGE=filecoin/curio-pdp:dev
```

Build with the stock Makefile settings (verified to compile for ARM). It builds but has not been
runtime-tested on Graviton: copy the image to the t4g.small, run the Calibration flow end-to-end
(including a full proof) and watch RSS on the 2 GB host; if Yugabyte or Curio get OOM-killed during
bursts, step that host up one size before judging the architecture.

### Workarounds to meet capacity/storage requirements "without having the storage"

1. **Thin-provisioned LVM (the key trick).** Curio measures storage capacity from what the filesystem
   reports (`lib/hashfolder/capacity_unix.go`), not from underlying physical allocation. Present a 1 TiB
   thin logical volume (over-provisioned on a small real disk), and only approximately 40-200 GB of real
   capacity is consumed, growing as data arrives.

   ```bash
   pvcreate /dev/nvme1n1
   vgcreate pdp /dev/nvme1n1
   lvcreate -l 95%FREE --thinpool pool pdp
   lvcreate -V 1T --thinpool pool pdp -n data
   mkfs.xfs /dev/pdp/data
   ```

   Estimated effect (when self-hosting chain+DB): 1 TiB gp3 (~$82) -> 200 GB gp3 ($16): ~$66/mo saved.
   Untested against Curio's capacity check end-to-end - validate on Calibration before relying on it.
   Do not over-provision the *database* disk this way on a wallet-holding node without aggressive
   monitoring: thin pool exhaustion corrupts data.

2. **S3 Files for payloads (no local data volume).** The piece payload path is an NFS-mounted S3 file
   system under the long-running Curio process. You pay per stored GB plus file-system access; uploads
   up to 64 GiB still stream through the Curio host. Pieces are immutable, so NFS semantics fit
   write-once/read-many payloads well.

3. **Virtual XFS disk in a file on S3 Files (for the DB, if ever needed).** Because S3 Files exports
   NFS and YugabyteDB's checklist marks NFS as unsupported, the workaround is an XFS filesystem inside
   a loop-backed file on the S3 Files mount. It works mechanically but costs several times gp3 per GB
   plus reliability risk; keep gp3 for the DB and treat this as an experiment only.

4. **Backups to S3.** Scheduled Yugabyte dumps to plain S3 (cheap, not S3 Files) - the DB holds the
   PDP wallet key.

### Why this beats the single-host math

The prior full-size x86 server (m7i.4xlarge) was ~$589/mo; the split small-host + outsourced-chain +
S3-Files + Graviton design lands compute at ~$37/mo, with storage billed per-GB-used instead of
pre-provisioned TiB volumes. Server sizing, not disk tricks, was the dominant cost lever.

## 7. References

- github.com/filecoin-project/curio `documentation/en/design/` (HarmonyDB / HarmonyTask / ChainScheduler)
- docs.curiostorage.org/design/harmony-tasks (task types)
- docs.curiostorage.org/getting-started/curio-pdp (disk constraints, provider registration floor)
- github.com/filecoin-project/curio `lib/hashfolder/capacity_unix.go` (filesystem-reported capacity)
- github.com/filecoin-project/curio `Makefile` / `docker/skiff/` (ARM/Graviton build targets)
- github.com/filecoin-project/curio `docker/docker-compose.yaml` (compose source of truth)
- docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files.html (S3 Files; NFS; metering)
- docs.yugabyte.com/stable/deploy/checklist (NFS unsupported; 250 GB prod guidance)
- docs.forest.chainsafe.io/getting_started/hardware-reqs/ (256 GiB light node minimum)
- chain-love.gitbook.io (outsourced Filecoin RPC)
