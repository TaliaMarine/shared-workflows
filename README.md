# shared-workflows

Reusable GitHub Actions (composite actions, and reusable workflows as they're
added) for the `TaliaMarine` org's self-hosted CI fleet
(`action-runners-taliamarine`, built on
[`golang-runner`](https://github.com/TaliaMarine/golang-runner)).

Each app repo keeps its own job shape (version generation, chart packaging,
GitOps deploy, etc.) and calls into these for the parts that are genuinely
identical across repos, instead of copy-pasting them.

## Actions

### `actions/docker-build-gocache`

Wires a Docker buildx build to a [`golang-cache`](https://github.com/TaliaMarine/golang-cache)
`GOCACHEPROG` proxy sidecar over the host network, so a Dockerfile's Go-compile
stage gets a real shared build cache during CI image builds. See that action's
own `action.yml` for inputs/outputs.

Requires:
- Running on a `golang-runner`-based runner (bakes in `/usr/local/bin/golang-cache`
  and the `GCACHE_S3_*` credentials the proxy needs).
- The Dockerfile's build stage copies the `golang-cache` client binary from its
  own published image and sets `GOCACHEPROG="/usr/local/bin/golang-cache client"`
  / `GCACHE_PROXY_URL="http://127.0.0.1:8080"`, with `RUN --network=host` on the
  steps that need it (`# syntax=docker/dockerfile:1.4` or later). See
  [`downloads`](https://github.com/TaliaMarine/downloads)'s Dockerfile for a
  worked example.

Usage:

```yaml
- uses: TaliaMarine/shared-workflows/actions/docker-build-gocache@v1
  with:
    push: ${{ steps.flags.outputs.publish == 'true' }}
    tags: |
      registry.example/my-app:latest
      registry.example/my-app:1.2.3
```

Native (non-Docker) `go build`/`go vet`/`go test` steps don't need this action
at all -- just set `GOCACHEPROG: /usr/local/bin/golang-cache direct` as a job
or step env var. That mode talks to S3 directly using the runner container's
own `GCACHE_S3_*` credentials (already present via `envFrom` on
`action-runners-taliamarine`), since nothing there gets baked into a shipped
image.
