# TRT operations

## Install

Use the public npm package:

```bash
npx -y @trt-services/trt-playwright-mcp@latest
```

The project retains the upstream Playwright MCP command-line options and tools. For a remote HTTP/SSE transport, configure `--port` and `--host` as documented in the upstream README.

## Persistent profiles and multiple accounts

Use one profile directory per account and per concurrent browser process:

```bash
npx -y @trt-services/trt-playwright-mcp@latest --user-data-dir "$HOME/.trt-playwright/profiles/account-a"
npx -y @trt-services/trt-playwright-mcp@latest --user-data-dir "$HOME/.trt-playwright/profiles/account-b"
```

A persistent profile retains browser authentication state. Treat it like a password: keep it outside the repository, restrict access to the owning user, encrypt persistent disks/backups, and never share it between untrusted users. One browser process at a time may use a profile. For isolated short-lived contexts, use the upstream `--isolated` option and/or `--storage-state` as appropriate.

## MCP client example

Generic stdio client configuration:

```json
{
  "mcpServers": {
    "trt-playwright": {
      "command": "npx",
      "args": ["-y", "@trt-services/trt-playwright-mcp@latest", "--user-data-dir", "/absolute/path/to/profile"]
    }
  }
}
```

For OpenCode and other MCP clients, use the same command and arguments in that client's MCP server configuration. The exact config file location varies by client.

## Docker Compose

The included `docker-compose.yml` starts the HTTP transport bound to localhost only and mounts a persistent browser profile from `./profiles/default`:

```bash
docker compose up -d --build
docker compose logs -f trt-playwright-mcp
```

The endpoint is local at `http://127.0.0.1:8931`. It is intentionally not exposed on a public interface. The upstream HTTP transport does not itself provide an authentication gateway in this setup; place it behind a separately configured authenticated TLS proxy or secure tunnel before any remote use. Never expose port 8931 directly to the internet.

## Container

The repository Dockerfile builds the upstream Playwright MCP runtime. Published images are tagged with the release version and `latest`:

```bash
docker pull ghcr.io/tecresearchtechnologies/trt-playwright-mcp:latest
docker run --rm -i --init \
  -v "$HOME/.trt-playwright/profiles/account-a:/profile" \
  ghcr.io/tecresearchtechnologies/trt-playwright-mcp:latest \
  --headless --browser chromium --no-sandbox --user-data-dir /profile
```

Use separate volumes for separate profiles. Never bake credentials or profile contents into an image.

## Release process

A version tag `vX.Y.Z` triggers the release workflow. The workflow installs dependencies, runs upstream tests, publishes the npm package, then builds and pushes versioned and `latest` GHCR images. GitHub Actions requires an `NPM_TOKEN` repository or organization secret with publish permission for the `trt-playwright-mcp` package. GHCR publishing uses the workflow's `GITHUB_TOKEN` and `packages: write` permission.

Do not create a release tag until CI is green and the npm package name is available to the publishing account.
