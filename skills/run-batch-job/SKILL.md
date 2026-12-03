---
name: run-batch-job
description: Run your own code across every user with the Jobs snap — write and publish a BYOJob worker, create a job, test it, then run, watch and schedule it. Use for data migrations, backfills, reward grants and cleanups across a user base.
---

# Skill: Run a Batch Job (Jobs snap + BYOJob worker)

> **Before you start:** read `${CLAUDE_PLUGIN_ROOT}/skills/core-rules.md` if you have
> not read it in this session. It holds the prerequisite check and the rules that
> apply to every Snapser workflow.
>
> All `skills/` and `data/` paths in this file start at the plugin root,
> `${CLAUDE_PLUGIN_ROOT}`. If that value is not an absolute path, the plugin root is
> the folder two levels above this file.

The **Jobs** snap runs the user's own code over their whole user base. The user writes a
small HTTP service, called a **worker**, and publishes it as a container image with
`snapctl byojob publish`. A **job** says which users to process, which worker image to
use, and how fast to go. Each **run** of the job takes a snapshot of the matching users
and Snapser sends their IDs to the worker in batches. Snapser handles the pacing,
retries, progress tracking, pause and resume. The worker only processes the IDs it gets.

Full reference: `data/docs/infra/snaps/jobs/index.mdx` (worker contract, every setting
and limit, run states, troubleshooting). Web App tools:
`data/docs/infra/snaps/jobs/config-tools/jobs.mdx` and
`data/docs/infra/snaps/jobs/config-tools/runs.mdx`.

## Trigger Phrases
- "migrate every user's save data" / "run a data migration"
- "backfill" / "grant a reward to all users" / "fix inventory for every player"
- "clean up old user data" / "expire old entitlements"
- "run a batch job" / "create a job" / "byojob publish"
- "run this every night across all users" (Jobs + Scheduler)

## When Jobs fits — and when it does not

Good fit: one-off or recurring work that touches **each user** — migrations, backfills,
corrections, cleanups, scheduled maintenance.

Not a fit — point the user elsewhere:
- Work for one request or one user in real time → a BYOSnap (`skills/create-byosnap/SKILL.md`).
- A timed HTTP call that is not per user → a Scheduler task with the HTTP API action.
- Changing snap settings → `skills/configure-snap-settings/SKILL.md`.

Jobs is a **Premium** snap. Tell the user this up front.

## Requirements
- `snapctl` installed and logged in (core rules, prerequisite check)
- Docker installed and running (publishing builds an image)
- A live Snapend that has the **Jobs** snap (snap id `jobs`). Check with
  `skills/snapend-status/SKILL.md`. If it is missing, add it with
  `skills/update-backend/SKILL.md` first.

## Full Workflow

### Phase 1 — Understand the work

Ask the user:
- **What should happen to each user?** (e.g. "convert save data v1 → v2", "grant 100 gems").
- **Which users?** All users, or only users created in a time window (`created after` /
  `created before`). Users are the only source today.
- **Which snaps does the worker call?** (storage, inventory, profiles, …). The worker gets
  each snap's internal URL as an environment variable.
- **One-off or recurring?** Recurring runs use the Scheduler snap (Phase 7).

### Phase 2 — Get a worker

If the user already has a worker, skip to the checklist at the end of this phase.

Otherwise start from the community example. **Use `git clone`. Do NOT fetch single files
with curl or wget, and do NOT spawn an agent to download files.**

```bash
git clone https://github.com/snapser-community/snapser-byojobs.git
cp -r snapser-byojobs/basic/byojob-go ./<user-project-name>
rm -rf snapser-byojobs
```

The example is in Go. If the user wants another language, use it as the reference and
write the same two endpoints in that language with a Dockerfile.

**Worker contract** (details in `data/docs/infra/snaps/jobs/index.mdx`, "The worker contract"):

| Endpoint | Must do |
|---|---|
| `GET /health` | Return `200` once ready. Keep it cheap: no calls to other services. |
| `POST /batch` | Body has `job_id`, `run_id`, `batch_id`, `attempt`, `items` (user IDs). Process them and answer. |

Listen on `PORT` (default 8080). Answers:
- `200` with no body or `{}` → every user succeeded.
- `200` with `{"results": [{"id": "...", "status": "retry" | "failed", "error": "..."}]}` →
  only list the users that did not succeed. `retry` = temporary, `failed` = permanent.
- `429` → slow down. Not counted as an error.
- Any other `4xx`/`5xx` or a timeout → the whole batch is retried and counts as errors.

Snapser sets `SNAPEND_<SNAP>_<PORT>_URL` (for example `SNAPEND_INVENTORY_HTTP_URL`) and
`SNAPEND_INTERNAL_HEADER_NAME` / `SNAPEND_INTERNAL_HEADER` so the worker can call the
snaps' internal APIs, plus `SNAPSER_JOB_ID`, `SNAPSER_RUN_ID`, `SNAPEND_ID`. Look up the
internal endpoints the worker needs in `data/snap-swaggers/`.

Checklist before publishing — confirm each with the user's code:
- **Idempotent.** Each user is delivered *at least once*. Running a user twice must be safe
  (e.g. check whether the migration is already applied).
- A full batch finishes well inside the batch timeout (default 30 s).
- Per-user `retry` / `failed` instead of failing the whole batch for one bad user.
- Handles `SIGTERM`: finish the current batch within 30 s.
- Logs to stdout with `run_id` and `batch_id`. Keeps personal data out of `error` text.
- A `Dockerfile` that builds for **linux/arm64**.

### Phase 3 — Publish the worker image

Gather the **image tag** (at most 56 characters, e.g. `user-migration-v1`; use a new tag
for each version) and the **code path**. Then:

```bash
snapctl byojob publish --tag $imageTag --path $pathToCode
# Dockerfile not at the root of the code path:
snapctl byojob publish --tag $imageTag --path $pathToCode --resources-path $pathToResources
```

On failure, look up the exit code in `skills/error_codes.md` (BYOJob errors, 130–138).
Code 136 means the tag already exists: pick a new tag. If the push is rejected because the
image repository is full (500 images, shared with BYOSnap and BYOGS), list and prune old
worker images with `snapctl image-manager list-images --category byojob` and
`delete-images` — confirm with the user before deleting anything.

The job refers to the tag **exactly as passed to `--tag`**. Never add the `byojob.` prefix.

### Phase 4 — Create the job

Agree on the job settings with the user. Defaults are fine for a first run:

| Setting | Default | Limits |
|---|---|---|
| Batch size | 100 | 1–1000 |
| Worker replicas | 1 | 1–8 |
| Concurrency | 4 | 1–64 |
| Rate (batches/s) | 10 | 1–100 |
| Batch timeout | 30 s | 1 s–5 min |
| Max attempts | 3 | 1–10 |
| Auto-pause error rate | 50% | 1%–100% |
| CPU / memory per replica | 200m / 200Mi | ≤ 2 cores / ≤ 1Gi |
| Overlap policy | Skip new | Skip new, Cancel active |

Create it with the **bundled Admin SDK**, exactly like any other settings change:
follow `skills/configure-snap-settings/SKILL.md` for the venv, API key and base URL
setup, and read the `jobs` section of `skills/configure-snap-settings/config-cheatsheet.md`
first — the SDK uses milliseconds, a 0..1 error fraction and string CPU/memory values.
Read the real signatures in `data/admin-sdk/sdk-python/snapser/api/jobs_service_api.py`
and the `jobs_*` models in `data/admin-sdk/sdk-python/snapser/models/`.

```python
from snapser.api.jobs_service_api import JobsServiceApi
from snapser.models.jobs_create_job_request import JobsCreateJobRequest
from snapser.models.jobs_worker_spec import JobsWorkerSpec
from snapser.models.jobs_env_var import JobsEnvVar
from snapser.models.jobs_run_settings import JobsRunSettings

jobs = JobsServiceApi(ApiClient(config))   # config / api_key as in configure-snap-settings
job = jobs.jobs_create_job(
    api_key=api_key,
    cluster_id=snapend_id,
    body=JobsCreateJobRequest(
        name="user-migration",
        description="Move save data to v2",
        worker=JobsWorkerSpec(
            image_tag="user-migration-v1",
            env=[JobsEnvVar(key="TASK", value="migrate-saves")],
        ),
        settings=JobsRunSettings(batch_size=100, rate_per_sec=10),
    ),
)
print(job)   # note the job id
```

The user can also create the job in the Web App (Snapend → Jobs tool). After creating or
updating a job, download the manifest to the project root as core rules require.

### Phase 5 — Test on a few users, then run everyone

**Always** do a test run first and show the user the result before a full run.

```bash
snapctl byojob job-test --snapend-id $snapendId --job-id $jobId --sample-size 50
# or specific users:
snapctl byojob job-test --snapend-id $snapendId --job-id $jobId --ids $userId1,$userId2
snapctl byojob run-status --snapend-id $snapendId --job-id $jobId --run-id $runId --watch
```

`job-test`, `job-run` and `run-rerun-failures` return the run id as `id`. If the test run
has failures, run `run-failures` and fix the worker before going further.

Get the user's explicit go-ahead, then start the full run:

```bash
snapctl byojob job-run --snapend-id $snapendId --job-id $jobId
snapctl byojob run-status --snapend-id $snapendId --job-id $jobId --run-id $runId --watch
```

A Snapend runs **one run at a time**. If another run is active, the job's overlap policy
decides whether the start is rejected or the active run is cancelled.

### Phase 6 — Operate the run

| Goal | Command (all take `--snapend-id --job-id --run-id`) |
|---|---|
| Watch progress | `run-status --watch` |
| Speed up / ease off | `run-tune --rate N --replicas N --concurrency N` |
| Pause / resume | `run-pause` / `run-resume` (resume continues where it stopped) |
| Stop for good | `run-cancel` — confirm with the user first |
| See failures | `run-failures [--out-path-filename failures.csv]` |
| Retry only the failures | `run-rerun-failures` — fix the cause first, publish a new worker tag if needed and update the job |
| Delete old runs | `run-delete` — confirm with the user first |

Run states: `RUN_STATE_PENDING` → `RUNNING` → `COMPLETED`, or `PAUSED`, `FAILED`,
`CANCELLED`. A run **pauses itself** when the error rate goes above the auto-pause
threshold or the worker is unreachable. Find the cause in `run-failures` and the worker
logs, fix it, then `run-resume`. A run that **fails** right away usually means
a wrong or unpublished image tag, or a worker that never answers `/health` on the job's
port. See "Troubleshooting" in `data/docs/infra/snaps/jobs/index.mdx`.

A run uses the image tag the job had when the run started. To ship a fixed worker,
publish a **new** tag, update the job's `worker.image_tag`, then start a new run or rerun
the failures.

### Phase 7 — Schedule it (optional)

To run the job on a schedule (e.g. every night at 03:00), the Snapend also needs the
**Scheduler** snap. Create a Scheduler task with the **Job** action and pick the job —
see `data/docs/infra/snaps/scheduler/config-tools/tasks.mdx`. Each time the task fires it
starts a full run, and the job's overlap policy still applies.

## Notes
- Worker images live in the organization's private registry, shared with BYOSnap and BYOGS images.
- Snapser keeps the 50 most recent finished runs of each job. Export failures with
  `run-failures --out-path-filename` if the user needs them for longer.
- Full `snapctl byojob` reference: `skills/snapctl_commands.md`, section "BYO Job".
- Be conversational: walk the user through one phase at a time, and never start a full
  run, cancel a run or delete runs without their go-ahead.
