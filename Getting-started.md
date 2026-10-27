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
- Tasks request physical cores, each pinned exclusively to one attempt.
- `memory_mib` is the total budget that running attempts' memory limits must fit within.
- Neither reserves anything from the host: other processes may still use those CPUs and that memory.

## 3. Start the server

```sh
nix run github:r3clab/Ordo -- server
```

It prints the web UI address and the path of its token file.
When tasks need them, add `"secrets":{"NAME":"FILE"}` or `"services":{"NAME":"HOST:PORT"}` to the config; `listen` moves the web UI from `127.0.0.1:7331`.

## 4. Write tasks

A task is a JSON object whose `image` is a Nix installable that builds a nix2container image.
In a flake, tasks are plain attrsets; `ordo.lib.image` turns an image derivation into an unbuilt `.drv` installable, and `ordo.lib.toJSONL` writes one line per task or workflow:

```nix
{
  inputs.ordo.url = "github:r3clab/Ordo";
  inputs.ordo.inputs.nix2container.follows = "nix2container";
  # …
  packages.x86_64-linux.jobs = pkgs.writeText "jobs.jsonl" (ordo.lib.toJSONL (map (seed: {
    id = "eval-${seed}";
    image = ordo.lib.image self.images.grep;
    args = [ "-c" "run-eval --seed ${seed} > /outputs/score" ];
    resources = { cores = 1; memory_mib = 256; };
  }) [ "1" "2" "3" ]));
}
```

Build it on the server host so the image `.drv` is in the server's Nix store.
Any other generator may write the same JSONL; `ordo schema` prints its JSON Schema.
A line with `tasks` is a workflow, whose tasks may name `depends_on` and `from`.

## 5. Submit

```sh
ordo submit --file "$(nix build --print-out-paths .#jobs)"
```

It prints one result per line.
Resubmitting the same file is safe: only new IDs are queued, and an existing ID with a changed request is an error.

## 6. Watch and control

Use the web UI, `ordo queue list`, or `ordo queue get --id ID`.
`ordo queue cancel`, `cancel-workflow`, and `stop` take `--id ID [--reason TEXT]`; see [stop versus cancel](https://github.com/r3clab/Ordo/wiki/Command-map#stop-versus-cancel).

## 7. Fetch results

```sh
ordo fetch --into results --wait
```

Each succeeded job lands in `results/ID/` with its outputs, `stdout.log`, `stderr.log`, and `run.json`.
