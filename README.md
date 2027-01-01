# OpenEnv on Sprites

[![CI](https://github.com/superfly/openenv-sprites/actions/workflows/ci.yml/badge.svg)](https://github.com/superfly/openenv-sprites/actions/workflows/ci.yml)

`openenv-sprites` is an experimental OpenEnv `ContainerProvider` backed by
[Fly.io Sprites](https://sprites.dev/). It provides a fresh, private Sprite for
each environment lifecycle. Cold startup is the default. You can also
[fork a prepared baseline](#fork-a-prepared-baseline) without keeping a pool.

> [!IMPORTANT]
> **Sprites 2 is required starting with 0.3.0.** Ask an organization admin to
> enable Sprites 2 before upgrading.
>
> This project is an alpha integration under active development. Its API and
> operational behavior may change between minor releases.

## Lifecycle

Each provider instance owns at most one Sprite:

1. Create a fresh authenticated Sprite.
2. Clone an OpenEnv Space or HTTPS Git repository.
3. Resolve and record the exact Git commit.
4. Install pinned `uv` and run dependency synchronization. A present `uv.lock`
   is honored with `uv sync --frozen` by default.
5. Register the environment's `server` entry point as a Sprite HTTP service.
6. Poll the authenticated health endpoint to keep cold-start traffic active.
7. Relay OpenEnv WebSockets through a capability-protected loopback bridge.
8. Delete the Sprite with bounded retries when the client closes.

Forks replace steps 1–4 with a checkpoint fork and a Git commit check. Each
child gets a fresh service, its own URL and its own cleanup lifecycle.

## Install and run

Install from PyPI with `uv`:

```console
uv add openenv-sprites
```

Or with `pip`:

```console
pip install openenv-sprites
```

Then add or inject the client package for the desired environment, for example:

```console
uv add "openenv-echo-env @ git+https://huggingface.co/spaces/openenv/echo_env"
```

Published environment packages currently span several OpenEnv core versions.
The explicit lifecycle works across those versions:

```python
from echo_env import EchoEnv
from openenv_sprites import SpritesProvider

provider = SpritesProvider(source="hf://openenv/echo_env")

with provider:
    base_url = provider.start_container()
    provider.wait_for_ready(base_url)

    with EchoEnv(base_url=base_url).sync() as env:
        result = env.reset()
```

With a current OpenEnv client, the native provider-owned async lifecycle is:

```python
from echo_env import EchoEnv
from openenv_sprites import SpritesProvider

provider = SpritesProvider()
env = await EchoEnv.from_docker_image(
    "hf://openenv/echo_env",
    provider=provider,
)

async with env:
    result = await env.reset()
```

The `image` parameter is provider-specific here. Accepted source identifiers
are:

- `hf://<owner>/<space>[@revision]`
- `https://...` Git URLs
- `git+https://...` Git URLs

Credential-bearing Git URLs, query strings, and fragments are rejected to keep
secrets out of commands and diagnostics. Arbitrary OCI images are not supported.

## Fork a prepared baseline

OpenEnv requires `sprites-py>=0.10.0` for named checkpoints and `Sprite.fork()`.

Use a Sprites 2 organization and a trusted source pinned to a full lowercase
Git commit SHA. This example creates three billable Sprites: one baseline and
two independent children. The context managers delete all three on exit.

```python
from time import monotonic
from openenv_sprites import SpritesProvider

options = dict(
    source="hf://openenv/coding_env@2545b33843772a0df78546733a709c9d3973b26a",
    frozen_dependencies=False,  # This revision has an outdated uv.lock.
)
with SpritesProvider(**options) as builder:
    baseline = builder.prepare_baseline()
    for _ in range(2):
        with SpritesProvider(**options, fork_from=baseline) as runtime:
            started = monotonic()
            url = runtime.start_container()
            runtime.wait_for_ready(url)
            print("seconds to ready:", monotonic() - started)
            # Connect your OpenEnv client to url here.
```

`prepare_baseline()` returns the source Sprite name. It checkpoints the
checkout and dependencies before registering a service or passing `env_vars`.
To keep it across jobs, set `delete_on_stop=False` **on the builder only** and
delete that Sprite yourself when finished. A fork never deletes its baseline.
Keep secrets out of the baseline: [forks](https://docs.fly.io/sprites/concepts/checkpoints)
copy the filesystem, service definitions and automations, plus the source's
current labels, resource configuration and network policy. They start private.
Use matching `labels` and omit `sprite_config`, `sprite_runtime`, `url_settings`
and `wait_for_capacity` on the child.

The checkpoint ID includes the source URL, commit, paths, `uv` version,
dependency command and frozen mode. Rebuild and switch to a new baseline name
when these change or when unpinned dependencies need refreshing. A missing or
mismatched checkpoint, access error or rate limit fails the requested fork.
There is no implicit cold retry. Limit forks to 30 per minute per source Sprite
and respect your organization's creation limit.

### Measured startup on Sprites 2

On January 1, 2027, before switching to the native SDK fork method, we timed
the Coding revision above from `start_container()`
through the first successful health check (`provision_total` + `readiness`).
Each run used a new Sprite. Baseline creation took about 13 seconds separately.

| Dependency setup | Cold starts (seconds) | Forks (seconds) |
| --- | --- | --- |
| Default frozen sync | 28.9, 25.0 | 26.8, 34.2 |
| `frozen_dependencies=False` | 17.1, 19.0, 19.0, 19.3 | 16.0, 17.2, 22.6, 18.6 |

Forks skipped installation but did not consistently reach readiness faster.
With the example settings, median provisioning fell from 11.7 to 5.4 seconds,
but the server then took longer to become healthy. Median total time fell from
19.0 to 17.9 seconds. On this revision `uv lock --check` failed, so the default
`uv run server` can redo dependency work even after a frozen sync. Check your
own lockfile and measure both paths before choosing a baseline.

In follow-up SDK runs, a local health probe inside each Sprite measured
6.9–7.3 seconds after installation and 11.2–12.3 seconds on untouched forks.
Reading `.venv` before launching the server reduced that to 7.9–8.0 seconds,
but the read itself took 7.7–8.6 seconds. The provider skips that extra work.

## Authentication

Set `SPRITES_API_TOKEN` or pass `token=`. The legacy `SPRITE_TOKEN` environment
variable is accepted as a fallback. For deployed use, prefer a restricted
Sprites token whose policy constrains all of the following:

- name prefix `openenv-`;
- required label `openenv`;
- an appropriate total Sprite limit; and
- an expiration time.

The token remains in the client process. It is never copied into the Sprite or
returned in diagnostics. The local WebSocket URL includes a random, per-provider
capability path, binds only to `127.0.0.1`, and injects the bearer token only on
the upstream connection. The Python SDK does not yet expose mint/revoke methods
for restricted tokens, so token provisioning remains the caller's responsibility.

Environment source and its dependencies execute inside the Sprite. Only run
sources you trust, and assume they can read every value supplied through
`env_vars`. Do not put credentials in source URLs or command arguments. See
[the security policy](SECURITY.md) for private vulnerability reporting.

## Configuration

The common constructor options are:

| Option | Default | Purpose |
| --- | --- | --- |
| `source` | none | Source used when `start_container(image=...)` omits `image`. |
| `revision` | none | Git branch, tag, or commit to fetch. |
| `fork_from` | none | Name of a prepared baseline Sprite. |
| `service_name` | `http` | Use the Sprite URL for `http` or the named service's own URL. |
| `project_dir` | `/home/sprite/openenv` | Checkout directory writable by the default user. |
| `uv_install_dir` | `/home/sprite/openenv-bin` | Directory for the pinned `uv` executable. |
| `sprite_name_prefix` | `openenv` | Prefix for generated names and restricted-token policies. |
| `labels` | `("openenv",)` | Labels applied at Sprite creation. |
| `sprite_config` | API default | Sprites CPU, RAM, region, and storage configuration. |
| `sprite_runtime` | API default | `default` or `dev` Sprite runtime. |
| `url_settings` | API default | Sprite URL authentication settings. |
| `server_command` | `uv run server ...` | Service command with template placeholders. |
| `dependency_command` | `uv sync` | Dependency setup command. |
| `frozen_dependencies` | `True` | Add `--frozen` when the default sync finds `uv.lock`. |
| `health_path` | `/health` | Authenticated readiness endpoint. |
| `bridge_max_message_size_mb` | `100` | Maximum WebSocket message size in both directions. |
| `delete_attempts` | `4` | Maximum idempotent cleanup attempts. |
| `delete_on_stop` | `True` | Set false to retain a baseline or debug a run. |

Commands are executed directly as argument arrays, not through a shell. Command
templates may use `{uv_bin}`, `{project_dir}`, `{port}`, and `{workers}`. A
per-start `cmd=` override accepts either a shell-like string parsed with
`shlex.split` or a sequence of arguments. `workers` greater than one requires an
explicit `{workers}` placeholder.

Clone, installer, dependency, bridge, and readiness timeouts are separately
configurable; cleanup has bounded retry and backoff controls. `provider.timings`
and `provider.diagnostics` return defensive copies and never intentionally
contain supplied credentials or environment-variable values. Health response
bodies are excluded unless
`include_health_body_in_diagnostics=True` is explicitly selected.

## Examples

```console
uv run --with "openenv-echo-env @ git+https://huggingface.co/spaces/openenv/echo_env" \
python examples/run_echo.py
```

```console
uv run --with "openenv-coding-env @ git+https://huggingface.co/spaces/openenv/coding_env" \
python examples/run_coding.py
```

The concurrent fresh-lifecycle harness creates and deletes exactly two new
Sprites per round:

```console
uv run --with "openenv-coding-env @ git+https://huggingface.co/spaces/openenv/coding_env" \
python examples/run_fresh_lifecycle.py --rounds 1
```

All commands require `SPRITES_API_TOKEN` in the environment.

## Current boundaries

- Retained runtime Sprites are not reset or reused.
- The bridge proxies only OpenEnv's WebSocket endpoint. Health checks go directly
  to the authenticated Sprite URL.
- The default bootstrap requires `git`, `curl`, and `sh` in the Sprite and
  installs `uv` 0.12.6 under `/home/sprite/openenv-bin`.
- Private Git authentication, OCI/Compose semantics, GPUs, attached devices,
  egress policy, and workload-specific setup are not inferred automatically.

See [Hardening and upstream work](docs/hardening.md) for the production threat
model, operational behavior, and remaining integration work.

## Contributing

Bug reports and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md)
for development, verification, and release instructions. Please report security
issues according to [SECURITY.md](SECURITY.md), not in a public issue.
Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md).
