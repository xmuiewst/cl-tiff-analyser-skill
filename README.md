# cl-tiff-analyser skill

An Agent Skill (SKILL.md) that teaches an AI agent to use **CL TIFF Analyser**'s headless
MCP server (Model Context Protocol, stdio JSON-RPC) to read ODEMIS / Delmic cathodoluminescence
spectral TIFFs, compute maps, extract spectra, fit peaks and trends, and export PNG / CSV / OME-TIFF.

> 中文：这是一份给 AI Agent 用的 Skill —— 教会它通过 CL TIFF Analyser 的无界面 MCP 服务器
> 读取 ODEMIS 阴极发光光谱 TIFF、计算映射、取光谱、拟合峰/趋势，并导出 PNG / CSV / OME-TIFF。

## What is inside

| File | Purpose |
| --- | --- |
| `SKILL.md` | The skill itself: when to use it, conventions, workflows, pitfalls |
| `references/tools.md` | Full parameter reference for the 8 MCP tools |
| `LICENSE` | MIT |

## Install

1. Install **CL TIFF Analyser** (Windows installer) from
   [cl-tiff-analyser-install](https://github.com/xmuiewst/cl-tiff-analyser-install/releases/latest),
   or run the source tree with Python 3.11 (see cl-tiff-analyser-python).
2. Copy this folder into your agent's skills directory, e.g.:
   - DSH: ```/.dsh/skills/cl-tiff-analyser/```
   - Claude Code / Claude Desktop: ```/.claude/skills/cl-tiff-analyser/```
3. Add the MCP server to your MCP client configuration:

```json
{
  "mcpServers": {
    "cl-tiff-analyser": {
      "command": "C:/Program Files/CL TIFF Analyser/CL-Analyser.exe",
      "args": ["--mcp"]
    }
  }
}
```

From source instead of the installer: `command: "python"`, `args: ["<repo>/mcp_server.py"]`.

## Example prompts

- "Read scan.ome.tiff with CL TIFF Analyser and tell me its shape, wavelength range and pixel size."
- "Compute the Peak Wavelength map for scan.ome.tiff, save it as PNG using the current export preset, and report the min/max."
- "Fit the Gaussian peaks in the ROI [10,10,40,40] of scan.ome.tiff."
- "Fit a Varshni trend to these (T, E) pairs: ..."
- "Export the ROI [10,10,40,40] as an OME-TIFF."

## Links

- App (installer + release notes): https://github.com/xmuiewst/cl-tiff-analyser-install
- Source / README: https://github.com/xmuiewst/cl-tiff-analyser-python

MIT License.
