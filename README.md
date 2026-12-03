# DCC-MCP Smithsonian 3D Assets

<p align="center">
  <img src="docs/assets/dcc-asset-smithsonian3d.svg" alt="DCC-MCP · SMITHSONIAN3D-ASSETS" width="600">
</p>

## Agent workflow

AI agents can use `dccmcp` for discovery and calls; the default local
profile may call an instance directly, while gateway routing is available.
IDE users may use the MCP endpoint. Prefer typed skills and tools over raw scripts.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents.
The `dcc-mcp-cli` executable remains a compatibility alias. If `dccmcp` is
missing, even when an older `dcc-mcp-cli` exists, ask the user before
installing the latest official release:

```bash
# Linux/macOS
curl -fsSL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh | sh

# Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` checks, downloads, and stages the latest CLI. In CLI v0.23.3, a later
ordinary command such as `dccmcp list` can apply it during startup. Help, version,
`update inspect`, `update discover`, and `doctor` do not apply it;
`--no-update-maintenance` also skips automatic application. Run the update from
the executable you intend to update. It does not update a running
`dcc-mcp-server`; update that server in its own environment.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
# Follow the returned next_step before calling the selected tool.
dccmcp call <tool-slug> --json '{"key":"value"}'
```

`dcc-types` reports release-catalog support; `list` reports live sessions. If a
search returns a `next_step`, follow it to load a skill, describe the tool, or call it as directed. For post-task improvement,
route task calls with `--require-gateway --agent-session-id <task-id>`, then
query `dccmcp stats --range 24h --session-id <task-id>`. Direct local MCP
calls are not included in gateway statistics. Pass the bounded evidence to
the `review_skill_improvement` prompt from `dcc-mcp-skills-creator`.


![Workflow showcase](docs/images/dcc-asset-smithsonian3d-showcase.webp)

Search and download Smithsonian Open Access 3D files from the public S3 mirror
and Smithsonian 3D API document endpoint.

## Install

```bash
dccmcp marketplace add dcc-mcp/dcc-asset-smithsonian3d
dccmcp marketplace install dcc-asset-smithsonian3d
```

## License And Usage

Smithsonian Open Access assets are published under CC0. The Smithsonian Open
Access FAQ says CC0 items are dedicated into the public domain and may be used
for any purpose without further permission.

This skill returns `license_name` and `license_url` in results. The download
tool accepts arbitrary HTTP(S) URLs and attaches the same Smithsonian CC0
metadata without verifying the source or its license. Use verified
Smithsonian Open Access sources and independently check the item’s terms. The
document-listing tool also attaches that metadata without checking whether an
individual document is an Open Access item. Keep verified metadata with
downloaded files.

Search filters only the first S3 listing of up to 1,000 keys, and the result
limit can further restrict matches. Downloads write to the URL basename and
replace an existing same-name file without prompting; use an empty output
directory. The current download schema marks the operation non-destructive
despite this behavior.

## Tools

- `search_smithsonian3d_files`
- `list_smithsonian3d_document`
- `download_smithsonian3d_file`

