# Multiple Ghidra versions and multiple agents

GhidraMCP supports more than one Ghidra install and more than one live Ghidra
instance. The rule is simple: every live Ghidra instance needs its own MCP port,
and every agent should either connect to the port it owns or pass `target_port`
explicitly on each tool call.

## Build for a specific Ghidra install

Builds are tied to the Ghidra API version they compile against. Use the wrapper
so the Ghidra install is explicit and the detected version is printed:

```bash
scripts/build-extension-for-ghidra /opt/ghidra_12.1.2_PUBLIC
scripts/build-extension-for-ghidra /opt/ghidra_12.0.4_PUBLIC
```

The script sets `GHIDRA_INSTALL_DIR` for Gradle and prints the version from
`Ghidra/application.properties` before building.

## Run two agents against two Ghidra instances

1. Install the extension into each Ghidra version you want to use.
2. Start each Ghidra version and open the project/binary for that agent.
3. Configure each GhidraMCP plugin instance with a unique port, for example:
   - Ghidra 12.1.2 / Elden Ring project: `8765`
   - Ghidra 12.0.4 / firmware project: `8766`
4. Give each Pi/Claude/MCP client a separate server entry.

Pi-compatible MCP config example:

```json
{
  "mcpServers": {
    "ghidra-12-1-er": {
      "command": "/path/to/GhidraMCP/scripts/pi-ghidra-mcp",
      "args": [],
      "env": {
        "GHIDRA_INSTALL_DIR": "/opt/ghidra_12.1.2_PUBLIC",
        "GHIDRA_MCP_PORT": "8765"
      }
    },
    "ghidra-12-0-fw": {
      "command": "/path/to/GhidraMCP/scripts/pi-ghidra-mcp",
      "args": [],
      "env": {
        "GHIDRA_INSTALL_DIR": "/opt/ghidra_12.0.4_PUBLIC",
        "GHIDRA_MCP_PORT": "8766"
      }
    }
  }
}
```

`scripts/pi-ghidra-mcp` prints the detected Ghidra version to stderr when the
MCP server starts. That makes setup mistakes obvious in Pi without consuming a
tool call.

## One bridge, explicit routing

The bridge also supports per-call routing with `target_port`. This is useful
when one agent intentionally controls multiple Ghidra windows. For strict
agent isolation, prefer separate MCP server entries with different default ports
as shown above.

## Local conventions

Environment variables understood by `scripts/pi-ghidra-mcp`:

| Variable | Purpose | Default |
| --- | --- | --- |
| `GHIDRA_INSTALL_DIR` | Ghidra install used only for version display and human verification | unset |
| `GHIDRA_MCP_HOST` | GhidraMCP plugin host | `localhost` |
| `GHIDRA_MCP_PORT` | GhidraMCP plugin port | `8765` |
| `GHIDRA_MCP_BRIDGE` | Explicit bridge binary path | `mcp-bridge/mcp_bridge` |

If the bridge binary is missing, the script falls back to `go run .` inside
`mcp-bridge/` when Go is installed. Release builds should ship compiled bridge
binaries instead of relying on Go at runtime.
