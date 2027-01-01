# Changelog

## Unreleased

- Add opt-in checkpoint startup with `prepare_baseline()` and `fork_from`.

## 0.3.0 - 2027-01-01

- Require Sprites 2. Use `/home/sprite/openenv` and `/home/sprite/openenv-bin`
  so the default user can clone the source and install `uv` without root.
- Register `http` by default. Route health checks and WebSockets to the
  service's own URL when a custom service name is configured.

## 0.2.0 - 2026-08-28

- Harden fresh-Sprite provisioning, exact source revision resolution, frozen
  dependency installation, readiness diagnostics, and bounded cleanup retries.
- Keep the Sprites bearer token client-side with a capability-protected
  loopback WebSocket bridge.
- Add Sprite resource configuration, safe command overrides, lifecycle timing,
  concurrent fresh-lifecycle coverage, typed package metadata, and CI.
- Add open-source contribution and security policies, dependency monitoring,
  pinned workflow dependencies, and PyPI Trusted Publishing automation.
- Preserve an allocation seam for future fork-backed startup without adding a
  pre-provisioned pool.

## 0.1.0

- Initial experimental OpenEnv provider and Echo/Coding examples.
