# Curio Cloud-Native Pipeline: Cost-Optimized Architecture Plan

Date: 2026-12-27
Scope: filecoin-project/curio (Curio-PDP stack: Forest + YugabyteDB + Curio node), as currently run via the upstream `docker/docker-compose.yaml`.

---

## 1. Executive summary

Do not rewrite Curio's Go codebase. Curio is already a distributed task pipeline internally:
`harmony_task`/`harmony_task_history`/`harmony_task_machines` tables in YugabyteDB (HarmonyDB) act as
the work queue, HarmonyTask workers greedily claim tasks by type and capacity, `CurioChainSched` injects
new tasks per tipset, and nodes heartbeat every 10 minutes. A full code rewrite would be a multi-engineer
project and would forfeit upstream maintenance (e.g. the v1.28.3 scheduling overhaul).

The cloud-native pipeline is therefore a **re-platforming** of the compose stack into a cost-optimized,
service-oriented layout, with zero Curio code changes:

- Two small ARM hosts (Graviton) running the Curio-PDP containers and YugabyteDB
- Outsourced chain node (Chain.Love hosted RPC) - no self-hosted Forest at all
- Piece payloads on S3 Files (NFS-mounted S3): billing per GB actually stored, no pre-allocated volume
- Thin-provisioned virtual disks so capacity requirements are "met" without provisioning the storage
- Self-built ARM64 Curio-PDP image (stock images are x86-only)

Target: **~$37/mo compute** before piece-storage fees, versus ~$589/mo for the reference full-size
everything-on-one-box server.

## 2. Current architecture (as-is)

Provided docker-compose devnet, all on one host:

| Service | Role | Constraint |
|---|---|---|
| `curio` | Monolith: PDP HTTP API (:12300), all HarmonyTasks, admin GUI (:4701) | Long-running; serves uploads + `/piece/{cid}` synchronously; stock images x86-only |
| `yugabyte` | HarmonyDB: task queue, config layers, PDP state, piece index (YSQL + YCQL) | Needs low-latency local disk; NFS unsupported upstream; losing it loses pipeline state |
| `forest` | Chain node: tipset reads, message submit | ~256 GiB minimum for a light node |
| piece-server / indexer / contracts-bootstrap | Dev-aux services only | Not needed in the prod PDP flow |

Hard limits (no full serverless): the on-chain RPC service URL must be a stable public HTTPS endpoint
answering PDP requests synchronously; pieces go up to 64 GiB (exceeds API Gateway/Lambda payload
limits); HarmonyDB needs fast non-NFS primary storage; only piece payloads tolerate object storage.
API Gateway / Lambda stays out of the request path - usable only for auxiliary, non-request jobs.

## 3. Target architecture

```
              clients
                 |
          [Elastic IP / small ALB]
                 |
    +------------------------+        +------------------------+
    |  t4g.small (Curio)     |  YSQL  |  t4g.medium (Yugabyte) |
    |  curio-pdp (ARM64)     |------->|  HarmonyDB             |
    |  layers: base,pdp      |  5433/ |  gp3 disk              |
    |  piece path = S3 Files |  9042  |  scheduled dumps -> S3 |
    +------------------------+        +------------------------+
                 |
          Chain.Love hosted RPC (wss), zero-cost tiyerset access
```

### 3.1 Process split on the Curio host (Curio native layers, no code changes)

Curio runs its job types via config layers in HarmonyDB. Even on one small host, run the API and
the task runner as separate containers/processes so a heavy proving burst doesn't stall the
registered API endpoint, and so each can be resized or moved independently later:

| Process | Layers | Role |
|---|---|---|
| `curio-api` | `base,pdp-http` | Serves the registered Service URL: uploads, `/piece/{cid}` retrieval |
| `curio-worker` | `base,pdp` | ParkPiece, CommP, add-pieces, init/next prove, prove, payments, GC |

Both register in `harmony_task_machines`; Harmony's greedy scheduler claims work per capacity. The
same `--layers` split scales later by just adding hosts - no rearchitecture.

### 3.2 YugabyteDB host

- t4g.medium, gp3 volume, private network to the Curio host only (security group opens 5433/9042 to
  the Curio host's IP; Curio points at it with `CURIO_DB_HOST` to the DB private IP and the DB
  advertises that IP)
- Change the default DB password on day one; the DB holds the provider wallet key in `eth_keys`
  (role=pdp)
- Scheduled logical dumps to plain S3 (not S3 Files): this is the disaster-recovery path for the
  queue and the wallet key

### 3.3 Chain node: fully outsourced

Drop Forest/Lotus from your infrastructure. Subscribe to a Chain.Love hosted Filecoin RPC endpoint
(free API key; Calibration endpoint for rehearsal: `wss://calibration.filecoin.chain.love/ws`).
This removes both the chain-host VM (~$30+) and its ~256 GiB+ SSD (~$16) from the bill, at the cost
of an external dependency for tipset reads and message submission - acceptable for PDP because
Curio tolerates transient RPC gaps (retry + rebid), as long as proving deadlines are monitored.

### 3.4 Piece payloads on S3 Files (no local data volume)

Mount an AWS S3 Files (NFS-mounted S3) file system at the piece payload path of the Curio host.
The Curio container reads and writes pieces directly against it.

- Billed per GB stored + file-system access: cost scales with actual payloads, not a leased 1 TiB
  EBS volume
- Pieces are write-once/read-many, which matches NFS/S3-filesystem semantics well
- In the same AZ as both hosts (mount target placement)
- Indexes stay in Yugabyte YCQL on gp3 - never on the S3 mount

### 3.5 Ingress and the registered Service URL

Elastic IP (or small ALB) terminating on the `curio-api` container. The registered on-chain Service
URL points at that address and must not change during migration phases. No API Gateway in the path.

### 3.6 Observability (minimum viable)

CloudWatch agent on both hosts: host CPU/RSS/disk, container liveness, plus query-level checks of
the harmony tables (or the Prometheus exporter + alertmanager already bundled in the repo):

- `heartbeat` in `harmony_task_machines` stale > 11 min -> node lost alert
- `harmony_task` pending depth > 0 with no capacity for > 15 min -> pipeline starved alert
- errors in `harmony_task_history` climbing past retry limits -> retry-streak alert

## 4. Compiling Curio-PDP for Graviton (ARM64)

Stock `filecoin/curio-pdp` images are x86-only, so run a local build for ARM. Only Curio needs
building: YugabyteDB already publishes an official ARM64 image, and there is no Forest host.

```bash
# On a temporary LARGER Graviton instance (>=8 GB RAM; 2 GB hosts OOM during linking):
git clone https://github.com/filecoin-project/curio
cd curio
make docker/curio-pdp            # -> image tag :dev (ARM64, mainnet-capable)
make docker/curio-pdp-calibnet   # -> image tag :calibnet-dev (start with this)
```

Point the devnet/skiff compose at the local build: in `docker/skiff/.env` set
`SKIFF_IMAGE=filecoin/curio-pdp:dev`. Save the built image (docker save/push to ECR) and terminate
the build host; do not build on the 2 GB production hosts.

Verified to compile with official Makefile settings; not yet runtime-soaked on Graviton. Soak on
Calibration end-to-end, including one full proving period, and watch RSS on the 2 GB host during
bursts. If Curio or Yugabyte gets OOM-killed, step that one host up a size (t4g.small -> t4g.medium)
- the architecture stays; only the instance label changes.

## 5. Storage workarounds: meeting capacity requirements without provisioning the storage

1. **Thin-provisioned LVM (the key trick).** Curio measures provider storage capacity from what the
   filesystem reports (`lib/hashfolder/capacity_unix.go`), not from physically-backed bytes. Present
   a 1 TiB thin logical volume over a small real volume group; actual consumption is whatever is
   allocated (tens of GB at start), growing as data arrives:

   ```bash
   pvcreate /dev/nvme1n1
   vgcreate pdp /dev/nvme1n1
   lvcreate -l 95%FREE --thinpool pool pdp
   lvcreate -V 1T --thinpool pool pdp -n data
   mkfs.xfs /dev/pdp/data
   ```

   When a disk must report large capacity (e.g. a previously self-hosted chain/DB disk at 1 TiB,
   ~$82/mo gp3), thin-presenting it at 200 GB real (~$16) saves ~$66/mo. Untested against Curio's
   capacity registration end-to-end - validate on Calibration first. Never thin-provision without
   monitoring: a full thin pool corrupts every volume on it.

2. **S3 Files for payloads.** Replaces the local piece volume entirely (see 3.4). This is the
   "elasticity" leverage: store 100 GiB or 10 TiB of pieces without resizing any EBS volume.

3. **Virtual XFS disk in a file on the S3-Files mount (for the DB, if ever forced onto it).**
   S3 Files exports NFS; YugabyteDB's deployment checklist marks NFS as unsupported. The workaround
   that makes it function is an XFS filesystem formatted inside a loop-backed file on the mount.
   It works mechanically, but per-GB billing runs several times gp3 and it adds failure modes, so
   it's retained here as a documented experiment only. The DB stays on gp3.

4. **Joining small, growing later.** Register with the minimum footprint and grow into actual
   payload volume as uploads arrive; combined with (1) and (2), upfront provisioned storage spend
   is tens of GB of gp3 total.

## 6. Migration plan (strangler pattern)

1. **Phase 0 - Calibnet rehearsal.** Stand up the entire target architecture with test funds:
   Graviton build (`:calibnet-dev`), two t4g hosts, S3 Files mount, Chain.Love Calibration endpoint.
   Exercise upload -> prove -> retrieve end-to-end, plus one full proving period.
2. **Phase 1 - Database out.** Move HarmonyDB to the t4g.medium; repoint compose via `CURIO_DB_HOST`;
   switch on scheduled S3 dumps immediately (wallet-key safety).
3. **Phase 2 - Split API from worker.** Split the Curio process into the two layer profiles (3.1);
   move the Service URL only after responses match parity.
4. **Phase 3 - Payloads to S3 Files.** Mount, migrate, verify proves against S3-backed payload
   reads; keep a small on-disk fallback until a full prove cycle passes.
5. **Phase 4 - Chain dependence swap.** Final cutover of mainnet reads/writes to Chain.Love; monitor
   proving deadlines during the first windows.

**Done criteria:** two full proving periods with zero missed heartbeats; p99 < 2s for `/piece/{cid}`;
`harmony_task` depth drains to 0 within minutes of a burst; monthly bill matches Section 7 within a
few dollars.

## 7. Cost table (target)

| Component | Choice | Monthly (on-demand, approx.) |
|---|---|---|
| Curio host | t4g.small (2 GB ARM, self-built image) | ~$12 |
| YugabyteDB host | t4g.medium (4 GB ARM, official image) | ~$25 |
| Chain node | Chain.Love hosted RPC | $0 |
| Piece payloads | S3 Files | per GB stored + access fees (billed on use) |
| Local disks | 2x small gp3 (DB + thin pool backing) | ~$5 |
| **Compute + base disk total** | | **~$42** (Graviton bump saves further if both go t4g.small) |

Reference point: the everything-on-one-box full-size x86 server (m7i.4xlarge) is ~$589/mo alone.
Server sizing and the outsourced chain, not disk tricks, are the dominant cost levers.

Budget checks: measure S3 Files access fees on an upload-burst day on Calibration before scaling
the assumption; spot/RI not safe for the heartbeat-carrying DB host.

## 8. Risks and non-goals

- **Graviton runtime is unproven.** Build compiles; memory and proving behavior on ARM need the
  Calibration soak.
- **NFS near HarmonyDB is unsupported territory** upstream; keep the DB on gp3 and treat XFS-in-file
  as a bounded experiment.
- **Thin provisioning fails ugly.** Alerts at ~75% of the real pool; SSD host sized so the physical
  pool is a true fraction of reported capacity.
- **External chain dependency.** A Chain.Love outage during a proving window costs real penalty risk
  on mainnet; rehearse the failover/probe windows on Calibration and keep the alert above tight.
- **The wallet key lives in the DB.** Dumps to S3 are the recovery path; treat key export as a
  separate, deliberate step.
- Non-goal: rewriting the proof or upload paths to be serverless; those stay in long-running
  containers.

## 9. References

- github.com/filecoin-project/curio `documentation/en/design/` (HarmonyDB / HarmonyTask / ChainScheduler)
- docs.curiostorage.org/design/harmony-tasks (task types)
- docs.curiostorage.org/getting-started/curio-pdp (disk constraints, provider floor)
- github.com/filecoin-project/curio `lib/hashfolder/capacity_unix.go` (filesystem-reported capacity)
- github.com/filecoin-project/curio `Makefile` / `docker/skiff/` (ARM/Graviton build targets, image override)
- docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files.html (S3 Files; NFS semantics; metering)
- docs.yugabyte.com/stable/deploy/checklist (NFS unsupported; 250 GB prod guidance)
- docs.forest.chainsafe.io/getting_started/hardware-reqs/ (256 GiB light node minimum - the disk we avoid by outsourcing)
- chain-love.gitbook.io (hosted Filecoin RPC)
