Choose the managed queue for scheduled jobs and workflows, direct-worker commands for individual attempts, or local execution for a single unmanaged task.
Command names below identify operations; run `ordo <command> --help` for required flags and exact syntax.

## Managed queue

Start `ordo server` first; it bootstraps or reuses configured worker agents and maintains their SSH connections.
These commands use the **server's state directory** for `--state`.
The client talks to a local private Unix socket, not a public network API.

| Command | What it does |
| --- | --- |
| `ordo server` | Start the durable queue, worker bootstrap/reconciliation, and loopback web UI. |
| `ordo submit` | Queue JSONL jobs from stdin or `--file`; return one submission result per line. |
| `ordo queue workflow` | Submit an entire dependency graph atomically from `--file`. |
| `ordo queue list` | List a summary of every server job: state, workflow, image, resources, worker, and attempt count. |
| `ordo queue get` | Inspect one job's full record and attempt history by `--id`. |
| `ordo queue stop` | End a running job early, collect its result, and classify it by exit status; never retry it. |
| `ordo queue cancel` | Request job cancellation by `--id`; skip dependent tasks. |
| `ordo queue cancel-workflow` | Request cancellation across the workflow named by `--id`. |
| `ordo fetch` | Download succeeded jobs into `--into DIR`, one subdirectory per job; optionally select `--id` values or wait with `--wait`. |

Images and input paths belong to the server's filesystem.
Tasks run on workers in rootless Podman; the server schedules, transfers inputs/images, and collects verified results.
Failed attempts remain visible, but `ordo fetch` downloads only succeeded jobs.
A failed image or input upload returns the job to the queue with its error and does not count as an attempt.
A disconnected worker is not assumed dead: unknown execution outcomes block automatic retries.

The web UI uses a bearer token and listens on `127.0.0.1:7331` by default; remote browser access uses SSH forwarding.
Nix-build submissions require the private CLI API, not the browser.

## Direct worker

`ordo worker …` bypasses the server queue and reaches an agent through an SSH-forwarded private Unix socket.
Its `--state` is the **remote agent's directory**, not the server's directory.
The agent still enforces hardware constraints and resource reservations, but direct attempts have no server-side workflow, worker-tag policy, or retry scheduling.

| Command | What it does |
| --- | --- |
| `ordo worker start` | Upload a verified agent executable; start or reuse its persistent user service. |
| `ordo worker info` | Read capabilities, hardware, and held reservations. |
| `ordo worker put-image` | Transfer a local image or OCI archive and return its immutable image ID. |
| `ordo worker submit` | Snapshot inputs and submit one attempt by `--id`; reject admission if resources do not fit. |
| `ordo worker get` | Read an attempt's state and metadata by `--id`. |
| `ordo worker fetch` | Download an attempt's verified logs, outputs, and metadata into a new `--output` directory. |
| `ordo worker stop` | Request an early end to an attempt by `--id`, preserving its actual exit outcome. |
| `ordo worker cancel` | Request cancellation of an attempt by `--id`. |

The worker's agent is a separate, long-lived process:

| Command | What it does |
| --- | --- |
| `ordo agent` | Run on the worker and serve its private Unix socket; normally launched for you by server bootstrap or `ordo worker start`. |

`worker stop` and `worker cancel` target **attempts**, not the agent service.
Closing the client or SSH tunnel does not stop running tasks.

## Local tasks

These commands use local Podman without a server or agent.
CPU IDs are pinned but **not exclusively reserved**; local runs provide no GPU allocation or file-artifact export.

| Command | What it does |
| --- | --- |
| `ordo run` | Run one local container and save `stdout.log`, `stderr.log`, and `run.json` in a new `--output` directory. |
| `ordo recover` | Wait for and collect a retained local task using its existing `--output` directory; never create, start, or restart a container. |

Recovery must run on the same host as the original task, as the same Podman user.

## Specifications

| Command | What it does |
| --- | --- |
| `ordo schema` | Print the request or workflow JSON Schema with `ordo schema request` or `ordo schema workflow`; `--out DIR` writes both. |

This generates schemas, not jobs.

## Stop versus cancel

- **Stop:** end useful work early, keep its collected result, and classify the outcome by its actual exit code.
  A stopped job is never retried by the server.
  A stop before launch cancels the job or attempt instead.
- **Cancel:** abandon the work; in the managed queue, dependent tasks are skipped.
  Previously saved results are not erased.
- Both operations accept `--reason TEXT` and persist the request; they do not promise immediate termination.

See the [project README](https://github.com/r3clab/Ordo#readme) for complete invocation examples, configuration, and execution guarantees.
