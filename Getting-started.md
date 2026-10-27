Every Ordo command runs on the server host and reaches the server through the Unix socket in its state directory: `--state DIR`, else `$ORDO_STATE`, else `$XDG_STATE_HOME/ordo/server` (`~/.local/state/ordo/server`).

## 1. Prepare workers

Each worker needs Linux, rootless Podman with delegated `cpuset` and `memory` cgroup controllers, lingering for the worker user (`loginctl enable-linger`), and an SSH alias in the server's `~/.ssh/config` that logs in without prompting.
Nothing of Ordo is installed on a worker.

## 2. Configure the server

Write `~/.config/ordo/server.json` (`$XDG_CONFIG_HOME/ordo/server.json`; `ordo server --config FILE` reads another):

```json
{"workers":[{"host":"vegeta","cpus":"0-31,64-95","memory_mib":65536,"tags":["l40s"]}]}
```

- `state_dir`, the worker's private directory, defaults to `~/.local/state/ordo/worker` in the worker user's home; the server asks for that home over SSH on first start and remembers it.
- `cpus` is the pool of logical CPUs, in cpuset list syntax, that Ordo may hand out on that worker; it never uses a CPU outside it.
- The pool must hold whole physical cores: every online SMT sibling of each listed CPU.
  On a host where CPU `N` and `N+64` share a core, `"0-31,64-95"` is 32 physical cores, while `"1-32"` keeps the worker offline with `CPU 1 requires all online SMT siblings … in the pool`.
  Find the pairs with `lscpu -e=CPU,CORE,ONLINE`.
- Jobs request physical cores, each pinned exclusively to one attempt.
- `memory_mib` is the total budget that running attempts' memory limits must fit within.
- Neither reserves anything from the host: other processes may still use those CPUs and that memory.

## 3. Start the server

```sh
nix run github:r3clab/Ordo -- server
```

It prints the web UI address and the path of its token file.
When jobs need them, add `"secrets":{"NAME":"FILE"}` or `"services":{"NAME":"HOST:PORT"}` to the config; `listen` moves the web UI from `127.0.0.1:7331`.

## 4. Write jobs

A job is one JSON line naming the `out` directory its results belong in, an `image`, its `resources`, and the command to run.
`image` is a Nix installable that builds a nix2container image, built on the server host, or a registry image pinned as `docker://NAME@sha256:DIGEST`.
Any generator may write them; a sweep is a loop:

```sh
for program in grep sed; do
  for rep in 1 2 3; do
    jq -nc --arg program "$program" --arg rep "$rep" '{
      out: "results/\($program)/\($rep)",
      image: "/srv/eval#images.klee",
      inputs: {bitcode: "bitcode/\($program).bc"},
      resources: {cores: 1, memory_mib: 4096},
      args: ["-c", "klee --output-dir=/outputs/klee /inputs/bitcode"]
    }'
  done
done > jobs.jsonl
```

- Inputs mount read-only at `/inputs/NAME`; the job writes its results under `/outputs`.
- Relative `out` and input paths are taken from the directory `ordo submit` runs in.
- `steps` runs several containers in sequence, each with its own image and resources, each starting from the previous step's `/outputs`: for example, KLEE on one core, then replay and coverage on eight.
- An input inside another unfinished job's `out` makes the job wait for that one, and skips it if that job fails.
- `ordo schema` prints the JSON Schema.

## 5. Submit and wait

```sh
ordo submit --file jobs.jsonl --wait
```

It prints one result per line, then each job's line again with its final state as it ends, and exits nonzero if any did not succeed.
Resubmitting the same file is safe: a line whose `out` already holds results is done, a line whose job is still unfinished returns that job, and the same `out` with a changed request is an error.

## 6. Watch and control

Use the web UI, `ordo queue list [--under DIR]`, or `ordo queue get --out DIR`.
`ordo queue cancel` and `stop` take `--id ID`, `--out DIR`, or `--under DIR`, plus `--reason TEXT`; see [stop versus cancel](https://github.com/r3clab/Ordo/wiki/Command-map#stop-versus-cancel).

## 7. Read results

Each job's results are in its `out`, with `.ordo/job.json` (the full record, including its final state) and each step's logs as `.ordo/STEP.stdout` and `.ordo/STEP.stderr`.
A failed job delivers what it wrote too; delete its `out` and resubmit to run it again.
