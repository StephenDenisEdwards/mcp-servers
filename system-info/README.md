# System Info

MCP server that exposes system information tools via stdio transport.

## Tools

| Tool | Description |
|------|-------------|
| `system_info` | OS, CPU, memory, uptime, and .NET runtime information |
| `disk_info` | Disk usage for all fixed drives |
| `network_info` | Network interfaces with IP addresses |

## Usage

```bash
dotnet run --project src
```

## Build

```bash
dotnet build src
```
