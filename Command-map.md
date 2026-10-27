Every Ordo command goes through the managed queue: `ordo server` owns scheduling, and the other commands talk to it.
Command names below identify operations; run `ordo <command> --help` for required flags and exact syntax.

## Managed queue

Start `ordo server` first; it drives the configured workers over SSH, one connection per worker, and installs nothing on them.
The other commands take the **server's state directory** as `--state`.
The client talks to a local private Unix socket, not a public network API.

| Command | What it does |
| --- | --- |
| `ordo server` | Start the durable queue, worker reconciliation over SSH, and loopback web UI. |
| `ordo submit` | Queue JSONL jobs from stdin or `--file`; return one submission result per line. |
| `ordo queue workflow` | Submit an entire dependency graph atomically from `--file`. |
| `ordo queue list` | List a summary of every server job: state, workflow, image, resources, worker, and attempt count. |
| `ordo queue get` | Inspect one job's full record and attempt history by `--id`. |
| `ordo queue stop` | End a running job early, collect its result, and classify it by exit status; never retry it. |
| `ordo queue cancel` | Request job cancellation by `--id`; skip dependent tasks. |
| `ordo queue cancel-workflow` | Request cancellation across the workflow named by `--id`. |
| `ordo fetch` | Download succeeded jobs into `--into DIR`, one subdirectory per job; optionally select `--id` values or wait with `--wait`. |

Images and input paths belong to the server's filesystem.
Every image is `{"nix": INSTALLABLE}`, built and exported on the server.
Tasks run on workers in rootless Podman; the server schedules, transfers inputs/images, and collects verified results.
Failed attempts remain visible, but `ordo fetch` downloads only succeeded jobs.
A failed image or input upload returns the job to the queue with its error and does not count as an attempt.
A disconnected worker is not assumed dead: unknown execution outcomes block automatic retries.

The web UI uses a bearer token and listens on `127.0.0.1:7331` by default; remote browser access uses SSH forwarding.
It can inspect and cancel, but submissions require the private CLI socket, not the browser.

## Specifications

| Command | What it does |
| --- | --- |
| `ordo schema` | Print the request or workflow JSON Schema with `ordo schema request` or `ordo schema workflow`; `--out DIR` writes both. |

This generates schemas, not jobs.

## Stop versus cancel

- **Stop:** end useful work early, keep its collected result, and classify the outcome by its actual exit code.
  A stopped job is never retried by the server.
  A stop before launch cancels the job instead.
- **Cancel:** abandon the work; dependent tasks are skipped.
  Previously saved results are not erased.
- Both operations accept `--reason TEXT` and persist the request; they do not promise immediate termination.

## Removed commands

Workers now run no Ordo process, so the direct-worker and local commands are gone: `ordo worker …` (`start`, `info`, `put-image`, `submit`, `get`, `fetch`, `stop`, `cancel`), `ordo agent`, `ordo run`, and `ordo recover`.
Use the managed queue for every task.

See the [project README](https://github.com/r3clab/Ordo#readme) for complete invocation examples, configuration, and execution guarantees.
