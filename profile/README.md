<div align="center">

<p>
  <a href="https://officedex.ai/?utm_source=github&utm_medium=org_profile&utm_campaign=readme&utm_content=desktop_logo"><img src="./assets/officedex-app-icon.png" alt="OfficeDex" width="64" height="64" /></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://officecli.io/?utm_source=github&utm_medium=org_profile&utm_campaign=readme&utm_content=cli_logo"><img src="./assets/officecli-logo.png" alt="OfficeCLI" width="64" height="64" /></a>
</p>

# OfficeCLI · OfficeDex

**AI-Powered Office Document Creation & Editing — VibeOfficing Ecosystem**

<sub><strong>OfficeDex</strong> is an open-source desktop workspace for creating and editing PowerPoint (PPTX), Word (DOCX), and Excel (XLSX) files.<br/><strong>OfficeCLI</strong> is a local-first single-binary CLI &amp; Agent Skills runtime for generating editable Office files, HTML reports, and images from scripts, CI pipelines, and AI agents.</sub>

<p>
  <a href="https://officedex.ai/?utm_source=github&utm_medium=org_profile&utm_campaign=readme&utm_content=desktop_badge"><img src="https://img.shields.io/badge/Desktop-OfficeDex.ai-5645d4?style=flat-square" alt="OfficeDex Desktop Website" /></a>
  <a href="https://officecli.io/?utm_source=github&utm_medium=org_profile&utm_campaign=readme&utm_content=cli_badge"><img src="https://img.shields.io/badge/CLI-OfficeCLI.io-0f766e?style=flat-square" alt="OfficeCLI Website" /></a>
  <a href="https://github.com/officecli/officedex"><img src="https://img.shields.io/github/stars/officecli/officedex?style=flat-square&label=OfficeDex%20Stars" alt="OfficeDex GitHub Stars" /></a>
  <a href="https://www.npmjs.com/package/officecli"><img src="https://img.shields.io/npm/v/officecli?style=flat-square&label=officecli%20npm" alt="officecli npm version" /></a>
</p>

</div>

## Two Surfaces, One Native Office Engine

OfficeDex and OfficeCLI share the same native OOXML generation engine and hosted credit account, giving you the right interface for your workflow:

| | **[OfficeDex](https://github.com/officecli/officedex)** | **[OfficeCLI](https://github.com/officecli/officecli)** |
| --- | --- | --- |
| **What it is** | Visual AI-native desktop workspace for VibeOfficing | Local-first single-binary CLI & Agent Skills runtime |
| **Best for** | Knowledge workers, founders, analysts, and teams who want visual drafting, preview, and direct editing without terminal commands | Developers, shell scripts, CI/CD pipelines, AI coding agents (Claude Code, Codex, OpenClaw), and `agent-bridge` integrations |
| **Outputs** | Native editable `.pptx`, `.docx`, and `.xlsx` with built-in preview & direct editor | Native editable `.pptx`, `.docx`, and `.xlsx`, plus workbook-backed HTML `report` and standalone `img` outputs |
| **Platforms** | macOS (Apple Silicon & Intel) · Windows x64 | macOS · Linux · Windows (`npm`, Homebrew, or release binary) |
| **Licensing** | **Open Source** (GPL-3.0 desktop application) | Public Agent Skills & distribution repos; closed-source engine binary |
| **Access & Runtime** | Free direct local editing; optional AI via hosted credits or your own model provider | Hosted trial / credits (`platform.officecli.io`) or External Mode (BYO LLM; performs a platform license check by default) |
| **Website** | [OfficeDex Website](https://officedex.ai/) | [OfficeCLI Website](https://officecli.io/) |

## Quick Start

### Visual Desktop App — OfficeDex

[Download OfficeDex](https://officedex.ai/download/) for macOS (Apple Silicon or Intel) or Windows x64, or explore the GPL-3.0 source code in [`officecli/officedex`](https://github.com/officecli/officedex).

### Terminal, CI & AI Agents — OfficeCLI

```bash
npm install -g officecli
officecli new pptx "Q3 Business Review" --prompt "Create a six-slide executive deck covering growth, retention, risks, and next-quarter actions."
```

Also available via Homebrew (`brew tap officecli/officecli && brew install officecli`) or direct release binary — see [Install OfficeCLI](https://officecli.io/download/) and [Install OfficeCLI Agent Skills](https://officecli.io/officecli/install/).

## What You Can Build

| Workflow | What you get | Learn More |
| --- | --- | --- |
| **AI PowerPoint (`.pptx`)** | Editable decks with structured slide layouts and generated visuals | [PPTX Generator CLI](https://officecli.io/pptx-generator-cli/) · [AI PowerPoint Generator](https://officedex.ai/ai-pptx-generator/) |
| **AI Word Documents (`.docx`)** | Proposals, briefs, and multi-section reports with native OOXML styles | [DOCX Generator CLI](https://officecli.io/docx-generator-cli/) · [AI Word Generator](https://officedex.ai/ai-docx-generator/) |
| **AI Excel & Reports (`.xlsx`)** | Formula-ready workbooks and workbook-backed HTML executive reports | [XLSX & Report Generation](https://officecli.io/xlsx-report-generation/) · [AI Excel Generator](https://officedex.ai/ai-xlsx-generator/) |
| **AI Image Generation (`img`)** | Standalone visuals with aspect-ratio control and reference images | [AI Image Generator](https://officedex.ai/ai-image-generator/) · [OfficeCLI Docs](https://officecli.io/docs/) |
| **AI Agent Skills** | Native Office generation for Claude Code, Codex, and OpenClaw | [Agent Skills Hub](https://officecli.io/officecli/) · [Office Automation for AI Agents](https://officecli.io/office-automation-ai-agents/) |
| **Free Local Office Editor** | Direct local editing of `.docx`, `.pptx`, and `.xlsx` without Microsoft 365 | [Free Office Editor](https://officedex.ai/office-editor/) · [OfficeDex Agent Workspace](https://officedex.ai/agent-workspace/) |

## Featured Repositories

- **[`officecli/officedex`](https://github.com/officecli/officedex)** — Open-source (GPL-3.0) AI-native desktop workspace for Word, Excel, and PowerPoint
- **[`officecli/officecli`](https://github.com/officecli/officecli)** — OfficeCLI documentation, demos, and Agent Skills for Claude Code, Codex, and OpenClaw
- **[`officecli/officecli-dist`](https://github.com/officecli/officecli-dist)** — Prebuilt OfficeCLI release binaries and install scripts
- **[`officecli/homebrew-officecli`](https://github.com/officecli/homebrew-officecli)** — Official Homebrew tap for `officecli`

## Documentation & Community

- **Docs & Guides**: [OfficeCLI Documentation](https://officecli.io/docs/) · [OfficeDex Help Center](https://officedex.ai/help-center/) · [OfficeCLI vs python-docx / openpyxl / LibreOffice](https://officecli.io/officecli-vs-python-docx-openpyxl-libreoffice/) · [OfficeDex Blog](https://officedex.ai/blog/)
- **Pricing & FAQ**: [OfficeCLI Pricing](https://officecli.io/pricing/) · [OfficeCLI FAQ](https://officecli.io/faq/)
- **Community**: [GitHub Discussions](https://github.com/officecli/officedex/discussions) · [Discord](https://discord.gg/ezAHMkdG) · [X (@officecli)](https://x.com/officecli) · [support@officecli.io](mailto:support@officecli.io)
