Run the server and CLI on the same host.
Only the workers must run Linux.
Ordo drives workers over SSH without installing an Ordo process on them.

## 1. Prepare workers

Workers need rootless Podman, cgroup v2 with delegated `cpuset` and `memory` controllers, and a systemd user manager with lingering enabled.
On Ubuntu, run these commands as the worker user:

```sh
sudo apt update
sudo apt install -y podman uidmap passt fuse-overlayfs dbus-user-session \
  openssh-server tar findutils coreutils util-linux
sudo systemctl enable --now ssh
sudo loginctl enable-linger "$(id -un)"

# Both files must contain a subordinate ID range for this user
grep "^$(id -un):" /etc/subuid /etc/subgid
```

Verify rootless mode, cgroup v2, and both controllers with `podman info`.
Installing packages may not enable delegation.
Check that SSH from the server works without prompts.

## 2. Install and configure

With Nix and flakes enabled, install the CLI on the server host:

```sh
nix profile add github:r3clab/Ordo
mkdir -p ~/.config/ordo
```

Save this as `~/.config/ordo/server.json`, replacing the host, CPU IDs, and memory budget:

```json
{
  "workers": [
    {"host": "cpu1", "cpus": "0,1,64,65", "memory_mib": 4096}
  ]
}
```

- `host` is an SSH host or alias.
  Top-level `ssh_config` optionally selects a client config file.
- `cpus` lists the logical CPUs jobs may use, and each counts as one core.
  Inspect the layout with `lscpu -e=CPU,CORE,SOCKET,ONLINE`.
  If CPUs 0 and 64 share one physical core, list only one of them to keep jobs off shared physical cores.
- `memory_mib` limits the combined memory budgets of running jobs.
  These CPU and memory limits do not exclude unrelated host processes.
- Worker `state_dir` defaults to `~/.local/state/ordo/worker` and must have mode 0700 if it already exists.
  Set an absolute path explicitly if the worker will be offline on first start.

See [configuration options](https://github.com/r3clab/Ordo/wiki/Configuration-and-jobs#server-configuration) for GPUs, tags, and services, or [config lookup](https://github.com/r3clab/Ordo/wiki/Command-map#configuration-and-state) for custom paths.
Secrets are files in a `secrets` directory beside the config, not a config field.

## 3. Start the server

```sh
ordo server
```

The server prints its web UI address, normally `http://127.0.0.1:7331`.
Set `port` in the config to change the port.
The listener stays on loopback.
**There is no TLS or authentication.
Use a single-user host and never expose the UI publicly.**

For remote browser access, use `ssh -L 7331:127.0.0.1:7331 SERVER`.
Run CLI commands on the server host in another terminal.

## 4. Write a job

A job needs an output directory, image, and resources.
This example assumes `/srv/eval#images.tools` builds a nix2container image with a shell entrypoint and `wc`.
A registry image pinned as `docker://NAME@sha256:DIGEST` also works.
Tag-only references are rejected.

Create an input directory and save this job as `job.json`:

```sh
mkdir -p data
printf '%s\n' 'Hello Ordo' > data/input.txt
```

```json
{
  "out": "results/word-count",
  "inputs": {"dataset": "data"},
  "image": "/srv/eval#images.tools",
  "resources": {"cores": 1, "memory_mib": 256},
  "timeout_seconds": 60,
  "args": ["-c", "wc -w < /inputs/dataset/input.txt > /outputs/count.txt"]
}
```

Inputs are server-host directories containing only regular files and directories.
Ordo snapshots them and mounts them read-only at `/inputs/NAME`.
Tasks write results to `/outputs`.
Relative input and output paths start where you run `ordo submit`.

For multiple containers, use up to 32 `steps`, each with its own image and resources.
Each step starts from the previous step's outputs.
See the [two-step example](https://github.com/r3clab/Ordo#jobs).
An input under an unfinished job's `out` waits for it to succeed.
Failure or cancellation skips the dependent job.
Put dependencies before their consumers in a batch.

## 5. Submit and wait

Use `jq` to convert the example into JSONL with one job per line:

```sh
jq -c . job.json > jobs.jsonl
ordo submit --file jobs.jsonl --wait
```

The command reports each submission, then each tracked job's final result.
It exits nonzero if a submission fails or a tracked job does not succeed.
A submission error prevents waiting but does not undo accepted jobs.

A nonempty `out` with no unfinished job returns `done`, even after a task failure.
A matching unfinished request returns `existing`.
A changed request for that unfinished `out` is rejected.
Run `ordo schema` to inspect the full job format without starting a server.

## 6. Watch and control

Use the UI or `ordo queue list --under results` to watch jobs.
Inspect one with `ordo queue get --out results/word-count`.

`ordo queue stop` ends a running step but keeps its outputs.
Later steps run if it exits successfully.
`ordo queue cancel` abandons the job without delivering outputs.
See the [command reference](https://github.com/r3clab/Ordo/wiki/Command-map) for selectors and recovery behavior.

## 7. Read results

Results arrive atomically in `out`, including `.ordo/job.json` with the full attempt history.
Each step's last collected logs are `.ordo/STEP.stdout` and `.ordo/STEP.stderr`.
`STEP` is its name or its position starting at 1.
Do not create `/outputs/.ordo`, which Ordo reserves for metadata.

Task failures still deliver collected outputs.
Cancelled and skipped jobs deliver nothing.
To rerun a finished job, use a new `out` or move the old results aside before resubmitting.
