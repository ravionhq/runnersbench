# M8azn Metal · Ubuntu 24 · isolated storage comparison

This is an inert template, not a workflow for the shared fork. Do not dispatch
Benchmark, copy its schedules, or set a variable on either RunnersBench repo.

## Gates, in order

1. Verify a published Linux CI runner containing flightcontrol #11402 (or its
   equivalent) is actually served to the new pool without pin or flag changes.
   Confirm Actions reads `RAVION_TMPFS_WORKSPACE` from the claimed job's `vars`.
   Workflow `env`, secrets, labels and step exports do not opt in.
2. Obtain an approved, exclusive, Actions-enabled repository already connected
   to Ravion, with permission to manage its Actions variables. No unrelated jobs,
   inherited opt-in or other dispatchers. Neither an idle queue nor public-repo
   access proves isolation. Obtain separate approval for repo creation or grants.
3. Only then create a fresh `rb-azn-tmpfs-635c` sandbox EE for both arms in
   us-east-2. Match the original HIGH_PERFORMANCE pool: m8azn.metal-12xl only,
   2,000 GiB gp3, 80,000 IOPS, 2,000 MB/s. `allowPublicRepositories=true` is
   approved only on new test EEs. Verify no unrelated load. Never reuse or edit
   existing pools. Verify the resolved host image and runner release match
   across arms; reject drift. The guest is Ravion `ubuntu-24`, not GitHub's image.
4. In the isolated repository only, stage this revision's unchanged harness and
   tool versions with **only** `isolated.yml.in` installed as `.github/workflows/azn.yml`
   on its default branch. Substitute the verified numeric repository ID. Review
   all three routes: fresh bench disk cache off; cold and cached Docker share
   `docker-<rep>` within one run/attempt only. No publish or watchdog jobs.

## Collection

Hold exclusive dispatch ownership. Before each arm check all workflows for
pending, queued, requested, waiting and running jobs, and prior dispatches for
that arm and SHA. Stop if busy or ambiguous. Record the run URL immediately;
never retry an uncertain dispatch. Unique concurrency groups prevent pending
run replacement; they do not enforce exclusivity. Use the same commit twice:
`storage=disk` with variable absent or `false`, then only after all jobs finish,
`storage=tmpfs` with the isolated repository variable `true`. Restore its original
state after completion. Never change a variable while jobs can still claim it.

Check actual EE, host type, guest, runner SHA and both mounts for every job.
The synthetic I/O tests use `RUNNER_TEMP`. Keep Docker's restored-disk checkout
separate from full tmpfs; report temp-only explicitly. Reject fallback on fresh
checkouts. Record peak guest used KiB (1 s samples, total minus available),
cgroup peak in bytes where available with its scope, pressure, OOM event deltas,
ENOSPC, cancellations, retries and missing evidence. Sampling can miss spikes;
use external guest telemetry for lost jobs, otherwise mark peak unknown.

Report all nine job outcomes per arm and inspect JSON errors even on green jobs.
Merge Docker artifacts per arm with `python bench/docker.py merge docker results`.
Pair only complete successful repetitions by rep, after both arms are terminal.
Report individual values, matched count and medians for disk/fsync and the
unchanged CI total including both Docker builds. Do not impute missing values.
Runs 48881045888 and lockyer-labs/48955801999 are context, not paired controls.
