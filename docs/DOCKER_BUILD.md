# Docker build profiles

The default Docker image is the full ARTEX image. It includes the optional BBOT
recon orchestrator and Playwright MCP/CLI with Chromium. Keep the defaults for
production deployments that need those capabilities.

For faster local iteration, the Dockerfile exposes two build arguments that skip
only those heavyweight optional installations:

```sh
docker buildx build --load -t artex:dev \
  --build-arg ARTEX_INSTALL_BBOT=0 \
  --build-arg ARTEX_INSTALL_PLAYWRIGHT=0 \
  .
```

Or with Compose:

```sh
docker compose build \
  --build-arg ARTEX_INSTALL_BBOT=0 \
  --build-arg ARTEX_INSTALL_PLAYWRIGHT=0
```

The reduced image still builds the ARTEX frontend and Go server and retains the
other pinned recon tools installed by the Dockerfile. It does **not** contain the
`bbot` command, Playwright MCP/CLI, or the Playwright-managed Chromium browser.
Any workflows that depend on those components will be unavailable until you build
with the defaults.

Each argument defaults to `1`, so existing builds and Render deployments retain
the full feature set without configuration changes. You can also skip only one
component by setting just its argument to `0`.

## Build caching

Use Docker BuildKit/buildx (the Dockerfile declares the BuildKit syntax and already
uses cache mounts for npm, Next.js, and Go). Keep the same builder between builds
so those caches survive. The first full build still has to download and install
the complete toolchain; the reduced profile is intended for local development,
not as a replacement for a full production image.
