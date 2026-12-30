# ChatGPT custom MCP connection

## Transport requirements

ChatGPT does not connect directly to a local stdio MCP process. It requires a reachable remote MCP endpoint over public HTTPS, or a supported Secure MCP Tunnel for a private server. The Playwright MCP server supports HTTP transport:

```bash
npx -y trt-playwright-mcp@latest --host 0.0.0.0 --port 8931 --headless --browser chromium
```

This command is a transport example only. Do not expose it directly to the public internet without authentication, TLS, host allowlisting, rate limiting, and network isolation. Browser automation can access logged-in sites and local files; keep the browser process isolated and its profile volume private.

## Deployment checklist

1. Build and test the container image from this repository.
2. Run the MCP HTTP transport behind a TLS reverse proxy or a supported Secure MCP Tunnel.
3. Configure an authentication method supported by the ChatGPT custom MCP connection flow. For OAuth, use a provider that issues refresh tokens and supports the required offline access scope.
4. Restrict allowed hosts/origins and expose only the MCP route.
5. Store each browser profile in a separate persistent volume with restrictive filesystem permissions.
6. Test the discovered tools and review the risk warning before enabling the connection.

## Connect in ChatGPT

In an eligible ChatGPT account or workspace, open **Plugins → Add custom MCP server**, enter the remote HTTPS MCP endpoint, configure authentication, review the tools, and test the connection. Workspace policies and plan availability apply. ChatGPT's custom MCP connection is currently documented for Business and Enterprise/Edu workspaces; confirm the current account's eligibility in the ChatGPT UI.

Official instructions: https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt

## Current project status

This repository prepares the MCP server and container workflow. It does not yet include a hosted HTTPS endpoint, OAuth provider, or Secure MCP Tunnel. No production VPS or public browser endpoint is deployed by this repository change. Do not enter a local stdio command as a ChatGPT server URL.
