# Small Site MCP

The official local MCP bundle for [Small Site](https://rw0.io). It gives coding agents four narrow tools to validate an already-built static website, list owned sites, publish a manifest-matched create or update, and read immutable release status.

Small Site never runs customer source, dependency installation, build commands, server code, databases, secrets, or background jobs. The MCP process reads only beneath the workspace directory selected during installation. Account access, billing, publishing-token creation, rollback, and deletion remain human-controlled in the dashboard.

## Install

1. Create or sign in to a Small Site account at [app.rw0.io](https://app.rw0.io/signup).
2. Open **Profile settings → Agent access** and create a publishing token. Save it in a mode-`0600` file outside your website projects.
3. Download the latest `.mcpb` file from [Releases](https://github.com/dot-billy/small-site-mcp/releases/latest) and open it in a compatible MCPB desktop host.
4. Choose the website workspace the agent may read and the publishing-token file.

Version `0.5.0` SHA-256:

```text
09356aabe43311d0a61bc9d318fcca66dfe842c1500c9b239178744e9c0eb83e
```

The package is also listed in the official MCP Registry as `io.github.dot-billy/small-site`.

## Publishing contract

Start with the [complete AI website publishing guide](https://rw0.io/how-to-put-an-ai-generated-website-online/) or use the [free ZIP readiness checker](https://app.rw0.io/check) before signing in.

Support, privacy, and service terms are published at [app.rw0.io/legal/support](https://app.rw0.io/legal/support).
