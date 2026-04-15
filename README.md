# demo-mcp-server

A demo [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server built with Python, distributed as a Docker image via [GitHub Container Registry (ghcr.io)](https://ghcr.io).

## Tools

| Tool | Description |
|------|-------------|
| `echo` | Echo back a message |
| `add` | Add two numbers |
| `current_time` | Return the current UTC time |

## Usage

### Pull from ghcr.io

```bash
docker pull ghcr.io/<your-github-username>/githubregistrymcp:latest
```

### Configure in Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "demo": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i",
        "ghcr.io/<your-github-username>/githubregistrymcp:latest"
      ]
    }
  }
}
```

### Run locally

```bash
# Install dependencies
pip install -r requirements.txt

# Run the server
python src/server.py
```

### Build the Docker image locally

```bash
docker build -t demo-mcp-server .
docker run --rm -i demo-mcp-server
```

## CI/CD

Pushing to `main` or creating a `v*.*.*` tag automatically builds and publishes the image to `ghcr.io` via GitHub Actions.

The workflow uses `GITHUB_TOKEN` — no additional secrets are needed.

## Making the package public

By default, packages pushed to ghcr.io are private. To make the image publicly pullable:

1. Go to your GitHub profile → **Packages**
2. Select the package → **Package settings**
3. Change visibility to **Public**
