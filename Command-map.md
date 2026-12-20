`ordo server` owns the durable queue and drives workers over SSH.
Run `submit` and `queue` on the server host.
They use a private Unix socket in the server state directory.
`ordo schema` and `ordo sandbox` run independently and need no server.
Use `ordo <command> --help` for exact syntax.

## Configuration and state

The server reads only `workers`, `port`, `services`, and `ssh_config` from its JSON config.
Unknown keys are rejected.
Secrets are files in the `secrets` directory beside that config.

Config lookup uses `--config FILE`, then `$ORDO_CONFIG`, then `$XDG_CONFIG_HOME/ordo/server.json`, then `~/.config/ordo/server.json`.
Server and client state lookup uses `--state DIR`, then `$ORDO_STATE`, then `$XDG_STATE_HOME/ordo/server`, then `~/.local/state/ordo/server`.
Both XDG variables must be absolute to take effect.
Clients must use the same state directory as the server.

## Commands

| Command | Purpose | Selection or options |
| --- | --- | --- |
| `ordo server` | Start scheduling, worker recovery, and the loopback web UI. | `--config FILE`, `--state DIR` |
| `ordo submit` | Submit one job per nonblank JSONL line and print each result. | Read stdin or `--file FILE`. Add `--wait` for final results. |
| `ordo queue list` | List job summaries. | All jobs, or `--under DIR` only. |
| `ordo queue get` | Read a full job record and attempt history. | `--id ID` or the latest job for `--out DIR`. |
| `ordo queue stop` | End the current step and keep its collected outputs. | `--id ID`, `--out DIR`, or unfinished jobs under `--under DIR`. |
| `ordo queue cancel` | Abandon a job without delivering outputs. | The same selectors as `stop`. |
| `ordo schema` | Print the job JSON Schema without contacting the server. | Optional `request`, or `--out DIR` to write `request.schema.json`. |
| `ordo sandbox` | Run `podman run` on this machine, in the foreground, with a step's network and services. | `--job JSON` with `network` and `services`, `--service NAME=HOST:PORT` per service, then `--` and the `podman run` arguments. |

## Submission and results

Each job identifies its server-host output directory with `out`.
Relative input and output paths start in the directory where you run `ordo submit`.
Inputs must be directories, not individual files.
Snapshots accept only directories and regular files.

- A nonempty `out` with no unfinished job returns `done` without running.
- A matching unfinished request returns `existing`.
  A different request for that unfinished `out` is rejected.
- An input under an unfinished job's `out` waits for that job to succeed.
  Put dependencies earlier in the batch.
  Dependents are skipped if a dependency fails or is cancelled.
- `--wait` reports tracked jobs as they finish and exits nonzero if any does not succeed.
  If any submission fails, the command exits nonzero without waiting.
  Accepted jobs are not undone.

Ordo delivers final outputs atomically into `out` with `.ordo/job.json` and `.ordo/STEP.stdout` and `.ordo/STEP.stderr`.
`STEP` is the step name or its position starting at 1.
Logs come from each step's last collected attempt.
Task failures still deliver collected outputs.
Failures before collection may have none.
Do not create `/outputs/.ordo` or write symlinks or special files into outputs.
Use a new `out` or move old results aside to rerun a finished job.

## Stop versus cancel

- **Stop** asks Podman to stop the running container, forcing termination after 10 seconds.
  The step keeps its outputs and is judged by its exit status, without retries.
  A successful exit allows later steps to run.
  A queued job is cancelled instead.
- **Cancel** abandons the job and skips jobs waiting on its output.
  It delivers nothing and does not erase existing results.
- Both accept `--reason TEXT` and persist the request.
  Termination may not be immediate.
  Requests do not interrupt a job already delivering results.

## Retries and recovery

`retry.task` defaults to 0 and `retry.infrastructure` defaults to 1.
Each allows 0–10 retries per step.
`timeout_seconds` applies to each attempt and expiry counts as a task failure.
A retry waits 10 seconds, doubling with each earlier failure of the same kind in the step, up to 5 minutes.
Other workers then have the retry to themselves for a minute before the worker it failed on may take it.
A failed image or input upload requeues the job after 10 seconds without consuming an attempt.

Running containers survive server restarts and SSH disconnects.
Disconnects consume no retries.
An uncertain outcome, such as a vanished container or changed worker machine ID, leaves the job `blocked` with its reservation held.
Inspect the worker before cancelling to release the reservation.
Blocked jobs are never retried automatically.

## Cleanup

Images and input snapshots that no unfinished job uses are removed from workers and the server after 24 hours without use.
Ordo removes only images it loaded itself.
The server forgets a finished job 30 days after it finished, deleting its record and logs.
The job's `out/.ordo` keeps its own copy of both.

## Web UI

The UI listens on `127.0.0.1:7331` by default, with the port set by `port`.
It shows workers, jobs, and collected logs, and can cancel jobs.
Submissions require the CLI socket.
There is no TLS, bearer token, or other authentication.
Use a single-user host, keep the listener on loopback, and use SSH forwarding for remote access.

See [getting started](https://github.com/r3clab/Ordo/wiki/Getting-started) for setup and [configuration and jobs](https://github.com/r3clab/Ordo/wiki/Configuration-and-jobs) for optional fields.
