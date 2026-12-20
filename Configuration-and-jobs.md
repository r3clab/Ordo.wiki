## Server configuration

The config accepts `workers`, `port`, `services`, and `ssh_config`.
Only a nonempty `workers` list is required.
Unknown keys are rejected.

- `port` sets the loopback web UI port, defaulting to `7331`.
- `ssh_config` selects an OpenSSH config, with relative paths resolved beside the server config.
  Omit it to use SSH's normal lookup.
- `services` maps names to endpoints reachable from the server host, such as `"model": "127.0.0.1:8000"`.

Each worker requires these fields:

- `host` names an SSH host or alias.
- `cpus` lists logical CPU IDs, and each counts as one core that jobs request.
  Inspect the layout with `lscpu -e=CPU,CORE,SOCKET,ONLINE`.
  List one SMT sibling per physical core to keep jobs off shared physical cores.
- `memory_mib` sets the combined memory budget for running jobs.
  CPU and memory limits do not exclude unrelated host processes.

Optional worker fields:

- `state_dir` defaults to `~/.local/state/ordo/worker`.
  Overrides must be absolute and existing directories must have mode 0700.
  Set it for workers offline on first start.
- `gpus` lists full NVIDIA GPU UUIDs from `nvidia-smi -L`.
  GPU workers need `nvidia-smi` and `nvidia-ctk`.
  GPUs with existing processes are not allocated.
- `tags` labels workers so jobs can select them, such as `l40s-class`.

See [config and state lookup](https://github.com/r3clab/Ordo/wiki/Command-map#configuration-and-state) for environment variables and custom paths.

## Images

A Nix installable such as `/srv/eval#images.tools` builds a nix2container image on the server.
Make Ordo's `nix2container` input follow yours and keep `nix` on `PATH`.
Nix-built Ordo uses nix2container's `skopeo`.
A `go build` binary needs it on `PATH`, ahead of stock `skopeo`, which lacks the `nix:` transport.

Registry images must use `docker://NAME@sha256:DIGEST` with a full SHA-256 digest.
Tag-only references are rejected.

## Job options

- `steps` accepts up to 32 containers, each with its own image and resources.
  A failed step ends the job after its retries.
- `resources` requires positive `cores` and `memory_mib`, with an optional nonnegative `gpus` count.
  Submission fails if no worker carrying the step's tags is configured with that much.
- `tags` requires a worker carrying every listed tag.
  Submission fails if no configured worker matches.
  Otherwise the step waits for matching capacity, and `ordo queue get` shows each connected worker's reason under `pending`.
- `timeout_seconds` limits each attempt's runtime.
  Zero means no timeout.
- `retry.task` defaults to 0 and `retry.infrastructure` defaults to 1.
  Each allows 0–10 retries per step.

Inputs must be directories containing only regular files and directories, not symlinks or special files.
Names use 1–64 letters, digits, `_`, or `-`, starting with a letter or digit.
An input under an unfinished job's `out` is snapshotted after that job succeeds.
Failure or cancellation skips dependents.
Put dependencies earlier in the batch.

Outputs must also contain only regular files and directories.
Do not create `/outputs/.ordo`, which Ordo reserves for job history and logs.
See [submission and results](https://github.com/r3clab/Ordo/wiki/Command-map#submission-and-results) for resubmission and delivery behavior.

## Environment and services

These fields belong to each step:

- `env` sets environment variables visible in job records and the UI.
  `NVIDIA_*` names are reserved.
- `network` is `none` by default, `egress` for outbound access through pasta, or `{"allow": ["pypi.org"]}` for the listed hosts and their subdomains only.
  Allowed entries are lowercase host names, not addresses.
  An allowlist leaves the container without a network.
  Ordo points `HTTP_PROXY` and `HTTPS_PROXY` at `127.0.0.1:3128`, an HTTP proxy it runs on the worker as a systemd user unit, outside the container.
  Programs that ignore those variables reach nothing.
  The proxy connects only to public addresses, so an allowed name cannot lead to the worker or its private network.
- `services` maps names from the server config's service map to loopback ports, such as `{"model": 8317}`.
  The step reaches each endpoint at `127.0.0.1:PORT`, even with networking disabled.
  Ports range from 1024 to 65535, and 3128 belongs to the proxy.
  SSH forwards each endpoint, so services are unavailable while the SSH connection is down.
- `cap_add` is no longer accepted.
  Containers get no added capabilities.

## Secrets

`secrets` lists files beside the server config under `secrets/`, mounted at `/run/secrets/NAME`.
For example, `secrets/MODEL_TOKEN` supplies `"secrets": ["MODEL_TOKEN"]`.
Files are checked at submission and reread at launch.
Each file must contain 1–511999 bytes, used exactly as stored.

Every submitter can use every configured secret.
Secret values stay out of job records and container metadata, but tasks can expose them through logs or outputs.
Use secrets only with trusted jobs.
