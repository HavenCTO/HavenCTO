# Curio Cloud-Native Pipeline: Golden Architecture

Date: 2026-12-27
Scope: filecoin-project/curio Curio-PDP stack (Curio node + YugabyteDB; greenfield, no legacy estate).

---

## 1. Summary

Curio is already a distributed task pipeline internally: the `harmony_task` / `harmony_task_history` /
`harmony_task_machines` tables in YugabyteDB (HarmonyDB) act as the work queue, HarmonyTask workers
greedily claim tasks by type and capacity, `CurioChainSched` injects new tasks per tipset, and nodes
heartbeat every 10 minutes. So the golden cloud-native design is not a rewrite of the Go codebase - it
is the layout below, with zero Curio code changes:

- Two small ARM (Graviton) hosts running the Curio-PDP containers and YugabyteDB
- Outsourced chain node (Chain.Love hosted RPC) - no self-hosted Forest at all
- Piece payloads on S3 Files (NFS-mounted S3): billed per GB actually stored, no pre-allocated volume
- Thin-provisioned virtual disks so capacity requirements are "met" without provisioning the storage
- Self-built ARM64 Curio-PDP image (stock images are x86-only)

Target: **~$42/mo all-in compute + base disk** before piece-storage fees, versus ~$589/mo for the
reference everything-on-one-box full-size server.

## 2. Constraints that shape the design

- The on-chain registered Service URL must be a stable public HTTPS endpoint answering PDP requests
  synchronously, including uploads and `/piece/{cid}` retrieval. No API Gateway / Lambda in the
  request path (payload limits, request-time semantics); they are usable only for auxiliary,
  non-request jobs.
- Pieces can be up to 64 GiB: long-running containers, streaming I/O, no function compute.
- HarmonyDB needs fast, non-NFS primary storage; NFS is unsupported upstream for YugabyteDB. Only
  immutable piece payloads tolerate object storage semantics.
- HarmonyDB holds the provider wallet key (`eth_keys`, role=pdp): backups and host hardening are
  part of the architecture, not an afterthought.

## 3. Architecture

```
              clients
                 |
          [Elastic IP / small ALB]
                 |
    +------------------------+        +------------------------+
    |  t4g.small (Curio)     |  YSQL  |  t4g.medium (Yugabyte) |
    |  curio-pdp (ARM64)     |------->|  HarmonyDB             |
    |  piece path = S3 Files |  5433/ |  gp3 disk              |
    |  api + worker procs    |  9042  |  scheduled dumps -> S3 |
    +------------------------+        +------------------------+
                 |
          Chain.Love hosted RPC (wss), zero-cost tipset access
```

### 3.1 Process split on the Curio host (native config layers, no code changes)

Curio enables job types per config layer stored in HarmonyDB. Run the API and the task runner as
separate processes/containers on the host so a heavy proving burst never stalls the registered API
endpoint, and so each can be resized or moved independently later:

| Process | Layers | Role |
|---|---|---|
| `curio-api` | `base,pdp-http` | Serves the registered Service URL: uploads, `/piece/{cid}` retrieval |
| `curio-worker` | `base,pdp` | ParkPiece, CommP, add-pieces, init/next proving period, prove, payments, GC |

Both register in `harmony_task_machines`; Harmony's greedy scheduler claims work round-robin per
declared capacity, and follower tasks trigger on successful outcomes in `harmony_task_history`. The
same `--layers` split scales later by adding hosts - the design does not change.

### 3.2 YugabyteDB host

- t4g.medium (official ARM64 image; minimum 2 cores / 2 GB per checklist; 4 GB is the safer pick)
- gp3 volume; DB private IP; security group opens 5433 (YSQL) / 9042 (YCQL) to the Curio host only
- Curio connects via `CURIO_DB_HOST` to the DB private IP; the DB advertises that same IP
- Non-default password set at first boot; wallet key lives in `eth_keys`
- Scheduled logical dumps to plain S3 (not S3 Files): the disaster-recovery path for the queue,
  PDP state, and wallet key

### 3.3 Chain node: fully outsourced

No Forest/Lotus in the estate. Chain.Love hosted Filecoin RPC (free API key; Calibration endpoint
for rehearsal: `wss://calibration.filecoin.chain.love/ws`). This removes a whole VM (~$30+) and its
>=256 GiB SSD (~$16) from the bill. Curio tolerates transient RPC gaps via retry + rebid, so the
external dependency is acceptable provided proving deadlines are monitored tightly.

### 3.4 Piece payloads on S3 Files (no local data volume)

Mount an AWS S3 Files (NFS-mounted S3) file system at the piece payload path of the Curio host;
the Curio container reads/writes pieces directly against it.

- Billed per GB stored plus file-system access: cost follows actual payload volume, never a leased
  1 TiB EBS volume
- Pieces are write-once/read-many, matching NFS object-store semantics well
- Mount target placed in the same AZ as both hosts
- Indexes stay in Yugabyte YCQL on gp3 - never on the S3 mount

### 3.5 Ingress and the Service URL

Single Elastic IP (or small ALB) terminating on `curio-api`. The on-chain Service URL is registered
once against that address. Long timeouts for big uploads; health checks hit the API, not the worker.

### 3.6 Observability

CloudWatch agent on both hosts (host CPU/RSS/disk, container liveness) plus checks derived from the
harmony tables (or the in-repo Prometheus exporter + alertmanager):

- `heartbeat` in `harmony_task_machines` stale > 11 min -> node-lost alert
- `harmony_task` pending with no claiming capacity for > 15 min -> pipeline-starved alert
- error streaks in `harmony_task_history` past retry limits -> retry-streak alert
- thin-pool utilization alert at ~75% (see Section 5)

## 4. Compiling Curio-PDP for Graviton (ARM64)

Stock `filecoin/curio-pdp` images are x86-only, so build locally for ARM. Only Curio needs building:
YugabyteDB already ships an official ARM64 image and there is no Forest host.

```bash
# On a temporary LARGER Graviton instance (>=8 GB RAM; 2 GB hosts OOM during linking):
git clone https://github.com/filecoin-project/curio
cd curio
make docker/curio-pdp            # -> image tag :dev (ARM64, mainnet-capable)
make docker/curio-pdp-calibnet   # -> image tag :calibnet-dev (rehearsal image)
```

Point devnet/skiff compose at the local build: `SKIFF_IMAGE=filecoin/curio-pdp:dev` in
`docker/skiff/.env`. Persist the image (docker save / ECR push) and terminate the build host - never
build on the 2 GB production hosts.

Verified to compile with official Makefile settings; the ARM runtime is not yet soaked. Rehearse on
Calibration (`:calibnet-dev`) end-to-end including a full proving period, watching RSS on the 2 GB
host during upload/prove bursts. If Curio or Yugabyte OOMs, step that one host up a size
(t4g.small -> t4g.medium) - the architecture is unchanged.

## 5. Storage design: meeting capacity requirements without provisioning the bytes

1. **Thin-provisioned LVM.** Curio measures provider storage capacity from what the filesystem
   reports (`lib/hashfolder/capacity_unix.go`), not from physically-backed bytes. Present a 1 TiB
   thin logical volume over a small real pool; consumption is only allocated data, growing as
   payloads arrive:

   ```bash
   pvcreate /dev/nvme1n1
   vgcreate pdp /dev/nvme1n1
   lvcreate -l 95%FREE --thinpool pool pdp
   lvcreate -V 1T --thinpool pool pdp -n data
   mkfs.xfs /dev/pdp/data
   ```

   Where a disk would otherwise need large provisioned capacity (a 1 TiB gp3 ~ $82/mo),
   thin-presenting it over ~200 GB real (~$16) is a ~$66/mo difference. Untested against Curio's
   capacity registration end-to-end - this is a Calibration-first experiment. Never run an
   unmonitored thin pool: exhaustion corrupts everything on it.

2. **S3 Files as the payload store.** The elasticity lever: payloads can grow from 100 GiB to
   10 TiB with zero EBS resizing - the per-GB bill simply follows uploads.

3. **Virtual XFS disk in a file on the S3-Files mount (bounded experiment only).** S3 Files exports
   NFS and Yugabyte marks NFS unsupported; an XFS volume inside a loop-backed file on the mount
   makes it function mechanically, at several times gp3's per-GB cost plus added failure modes. The
   DB itself stays on gp3; this path exists only as a documented experiment.

4. **Start small, grow with usage.** Register at the minimum footprint; (1) and (2) mean upfront
   provisioned storage is measured in tens of GB of gp3.

## 6. Acceptance criteria

The design is proven when, on Calibration first:

- Two consecutive full proving periods complete with zero missed heartbeats
- Full upload -> park -> prove -> `/piece/{cid}` retrieval loop passes end-to-end against
  S3-Files-backed payloads
- p99 < 2s for `/piece/{cid}`; `harmony_task` depth drains to 0 within minutes of a burst
- All Section 3.6 alerts fire in synthetic tests (kill a process, starve capacity, fill the pool)
- Actual monthly bill matches Section 7 within a few dollars (measure S3 Files access fees on an
  upload-burst day before locking the assumption)

## 7. Cost table (target)

| Component | Choice | Monthly (on-demand, approx.) |
|---|---|---|
| Curio host | t4g.small (2 GB ARM, self-built image) | ~$12 |
| YugabyteDB host | t4g.medium (4 GB ARM, official image) | ~$25 |
| Chain node | Chain.Love hosted RPC | $0 |
| Piece payloads | S3 Files | per GB stored + access fees (billed on use) |
| Local disks | small gp3 volumes (DB + thin pool backing) | ~$5 |
| **Compute + base disk total** | | **~$42** |

Reference: everything-on-one-box full-size x86 server (m7i.4xlarge) is ~$589/mo before disks.
Server sizing and the outsourced chain - not disk tricks - are the dominant levers. Spot/RI are
unsafe for the heartbeat-carrying DB host.

## 8. Risks

- **Graviton runtime unproven.** Build compiles; ARM memory/proving behavior needs the Calibration
  soak before mainnet money.
- **NFS near HarmonyDB is upstream-unsupported territory.** Keep the DB on gp3.
- **Thin pools fail ugly.** Alerts at ~75%; physical pool stays a true fraction of reported capacity.
- **External chain dependency.** A Chain.Love outage inside a proving window carries real penalty
  risk on mainnet; rehearse RPC-failure behavior on Calibration.
- **Wallet key custody.** It lives in HarmonyDB; S3 dumps are the recovery path and key export is a
  separate deliberate step.
- Non-goal: serverless proof/upload paths. They stay in long-running containers.

## 9. References

- github.com/filecoin-project/curio `documentation/en/design/` (HarmonyDB / HarmonyTask / ChainScheduler)
- docs.curiostorage.org/design/harmony-tasks (task types: SDR/TreeR/PoRep/Finalize/WdPost/SendMessage/ParkPiece)
- docs.curiostorage.org/getting-started/curio-pdp (disk constraints, provider registration)
- github.com/filecoin-project/curio `lib/hashfolder/capacity_unix.go` (filesystem-reported capacity)
- github.com/filecoin-project/curio `Makefile` / `docker/skiff/` (ARM/Graviton build targets, image override)
- docs.aws.amazon.com/AmazonS3/latest/userguide/s3-files.html (S3 Files; NFS semantics; metering)
- docs.yugabyte.com/stable/deploy/checklist (NFS unsupported; sizing)
- chain-love.gitbook.io (hosted Filecoin RPC)
