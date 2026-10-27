Every Ordo command goes through the managed queue: `ordo server` owns scheduling, and the other commands talk to it.
Command names below identify operations; run `ordo <command> --help` for required flags and exact syntax.

## Managed queue

Start `ordo server` first, for example with `nix run github:r3clab/Ordo -- server`, whose build bundles nix2container's `skopeo`; it drives the configured workers over SSH, one connection per worker, and installs nothing on them.
`ordo server` reads its workers, services, secrets, and web UI address from `$XDG_CONFIG_HOME/ordo/server.json` (`--config FILE` overrides it).
Every command finds the **server's state directory** from `--state`, else `$ORDO_STATE`, else `$XDG_STATE_HOME/ordo/server`.
The client talks to a local private Unix socket, not a public network API.

| Command | What it does |
| --- | --- |
| `ordo server` | Start the durable queue, worker reconciliation over SSH, and loopback web UI. |
| `ordo submit` | Queue JSONL jobs from stdin or `--file` and print one result per line; a line whose `out` already holds results is done and queues nothing. With `--wait`, print each job's line again as it ends and fail if any did not succeed. |
| `ordo queue list` | List a summary of every job, or of those whose `out` lies under `--under DIR`: out, state, step, image, resources, worker, attempt count, and the jobs it waits for. |
| `ordo queue get` | Inspect one job's full record and attempt history, by `--id ID` or by `--out DIR`. |
| `ordo queue stop` | End a job's running step early, keep its outputs, and classify it by exit status; later steps still run. |
| `ordo queue cancel` | Abandon a job, which then delivers nothing; jobs waiting on its `out` are skipped. |

`stop` and `cancel` act on `--id ID`, `--out DIR`, or every unfinished job under `--under DIR`.

Each job names an `out` directory on the server host.
When the job ends, the server moves its outputs there, with the job's record (`.ordo/job.json`) and each step's logs (`.ordo/STEP.stdout`, `.ordo/STEP.stderr`); a job whose task failed still delivers what it wrote.
A non-empty `out` means done: rerunning a generator only queues what is missing, and deleting an `out` runs that job again.

Images and input paths belong to the server's filesystem.
An image is a Nix installable, such as `"/path/flake#images.grep"` or `"/nix/store/….drv^*"`, built and exported on the server, or a registry image pinned as `"docker://NAME@sha256:DIGEST"`.
An input inside another unfinished job's `out` makes the job wait for that one.
Jobs run on workers in rootless Podman; the server schedules, transfers inputs/images, and collects and delivers verified results.
A failed image or input upload returns the job to the queue with its error and does not count as an attempt.
A disconnected worker is not assumed dead: unknown execution outcomes block automatic retries.

The web UI uses a bearer token and listens on `127.0.0.1:7331` by default; remote browser access uses SSH forwarding.
It can inspect and cancel, but submissions require the private CLI socket, not the browser.

## Specifications

| Command | What it does |
| --- | --- |
| `ordo schema` | Print the job JSON Schema; `--out DIR` writes it to a file. |

This generates a schema, not jobs.

## Stop versus cancel

- **Stop:** end the running step early, keep its outputs, and classify the outcome by its actual exit code; a step that exits zero hands the job to its next step.
  A stopped step is never retried by the server.
  Stopping a job that is not running cancels it instead.
- **Cancel:** abandon the job; it delivers nothing, and jobs waiting on its `out` are skipped.
  Results already in an `out` are not erased.
- Both operations accept `--reason TEXT` and persist the request; they do not promise immediate termination.

## Removed commands

Workers now run no Ordo process, so the direct-worker and local commands are gone: `ordo worker …` (`start`, `info`, `put-image`, `submit`, `get`, `fetch`, `stop`, `cancel`), `ordo agent`, `ordo run`, and `ordo recover`.
`ordo fetch` is gone: results land in each job's `out`, and `ordo submit --wait` waits for them.
Workflows and `ordo queue cancel-workflow` are gone: a job's `steps` run in sequence, and an input inside another job's `out` waits for that job.
The flake's Nix library (`ordo.lib.image`, `ordo.lib.toJSONL`) is gone: jobs are plain JSONL that any script can write.

See the [project README](https://github.com/r3clab/Ordo#readme) for complete invocation examples, configuration, and execution guarantees.
