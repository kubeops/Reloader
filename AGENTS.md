# AGENTS.md

This file provides guidance to coding agents (e.g. Claude Code, claude.ai/code) when working with code in this repository.

## Repository purpose

The AppsCode/kubeops fork of [Stakater Reloader](https://github.com/stakater/Reloader) — a Kubernetes controller that watches `Secret`s, `ConfigMap`s (and optionally CSI-mounted secrets) and triggers rolling restarts of the workloads that reference them. Solves the standard Kubernetes gap that secret/configmap updates don't propagate to running pods.

The Go module path stays at upstream: `github.com/stakater/Reloader`. The git remote is `kubeops/Reloader` and this fork tracks upstream. The produced binary is the controller from `main.go`.

## Architecture (upstream layout)

- `main.go` — entry point at the module root; delegates to `internal/pkg/app.Run()`.
- `internal/pkg/`:
  - `app/` — application bootstrap (Cobra commands, config parsing, manager assembly).
  - `cmd/` — Cobra command tree.
  - `options/` — runtime options.
  - `controller/` — the workload reconciler. Watches Secrets/ConfigMaps and rolls referencing workloads.
  - `handler/` — change handlers per resource kind.
  - `callbacks/` — pluggable update strategies (annotation patch, env var bump, etc.).
  - `alerts/` — notifier integrations (sends rollout alerts).
  - `crypto/` — secret encryption helpers.
  - `leadership/` — leader election.
  - `metrics/` — Prometheus metrics.
  - `constants/` — annotation keys (user contract).
  - `util/`, `testutil/` — helpers.
- `pkg/`:
  - `common/` — shared types.
  - `kube/` — Kubernetes client helpers.
- `deployments/` — Kubernetes install manifests.
- `docs/` — documentation site (built by `Dockerfile-docs`; served via `docs-nginx.conf`).
- `Dockerfile`, `Dockerfile.ubi` — release images.
- `reloader-<version>.tgz` — packaged Helm chart artifact (release output, checked in).
- `theme_common/`, `theme_override/` — docs theming assets.
- `okteto.yml`, `sonar-project.properties`, `renovate.json` — third-party tooling configs.
- `test/` — integration / e2e tests.
- `Makefile`, `VERSION`, `MAINTAINERS`, `CODE_OF_CONDUCT.md` — upstream conventions.

## Common commands

This repo uses the upstream `stakater/Reloader` Makefile (local Go toolchain). Consult `Makefile` for the exact target set. Selected commonly-used:

- `make build` — Go build.
- `make test` — Go tests.
- `make docker` — build the controller image.
- `make help` — list targets.

Run a single Go test:

```
go test ./internal/pkg/controller/... -run TestName -v
```

## Conventions

- Module path is `github.com/stakater/Reloader` (**upstream**); imports must use that, not `kubeops/Reloader`.
- **Upstream-tracking** fork. Prefer rebasing onto upstream over diverging.
- License: Apache-2.0 (`LICENSE`).
- Sign off commits (`git commit -s`).
- The annotation keys in `internal/pkg/constants/` (e.g. `reloader.stakater.com/auto`) are the **user contract** — exposed in deployed `Deployment`/`StatefulSet` manifests. Don't rename without a coordinated migration.
- The shipped Helm chart artifact (`reloader-*.tgz`) is checked in by the release process; don't hand-edit it.
- Documentation pipeline uses a dedicated `Dockerfile-docs` and `theme_*` directories — those are not part of the controller build.
