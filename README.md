# TechConnect 2026 — Session TT498 Export

> **Copilot Agent Mode: Prompts & Instruction Files**
> Shared with participants of the TechConnect 2026 session on February 11, 2026.

## What's in This Repo?

This repository contains everything you need to recreate the demos from today's session using **GitHub Copilot Agent Mode** in VS Code.

```
TechConnectTT498_Export/
├── README.md                ← You are here
├── Prompts.md               ← All demo prompts (consolidated)
├── M365-Management/
│   ├── README.md            ← Setup guide
│   └── .github/
│       └── copilot-instructions.md
├── Azure-Management/
│   ├── README.md            ← Setup guide
│   └── .github/
│       └── copilot-instructions.md
└── Foundry-Management/
    ├── README.md            ← Setup guide
    └── .github/
        └── copilot-instructions.md
```

## Quick Start

1. **Pick a scenario** — Choose one of the three folders (M365, Azure, or Foundry).
2. **Copy `.github/copilot-instructions.md`** into your own repo root.
3. **Replace placeholders** — Update all `<your-...>` values with your tenant/subscription details.
4. **Open in VS Code** — Make sure GitHub Copilot is installed and activated.
5. **Use Agent Mode** — Open Copilot Chat, switch to Agent Mode, and paste prompts from [Prompts.md](Prompts.md).

## What Are Copilot Instruction Files?

The `.github/copilot-instructions.md` file is automatically included in every Copilot Chat request when placed in your repository root. It gives Copilot persistent context about:

- Your environment (tenant IDs, subscriptions, domains)
- Preferred tools and modules (Azure CLI, Graph PowerShell, PnP)
- Execution rules (run in terminal, don't create scripts)
- Resource blueprints (VM templates, connection snippets)

This means you don't have to repeat environment details in every prompt — Copilot already knows your setup.

## Prerequisites

| Tool | Required For | Install Link |
|---|---|---|
| VS Code | All demos | [Download](https://code.visualstudio.com/) |
| GitHub Copilot | All demos | [Docs](https://docs.github.com/en/copilot) |
| Azure CLI | Azure & Foundry | [Install](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) |
| Graph PowerShell SDK | M365 | [Install](https://learn.microsoft.com/en-us/powershell/microsoftgraph/installation) |
| PnP.PowerShell | SharePoint | [Docs](https://pnp.github.io/powershell/) |

## Important Notes

- All secrets and tenant-specific values have been replaced with `<your-...>` placeholders.
- The instruction files are **templates** — adapt them to your own environment.
- Prompts work best in **Agent Mode** (not inline or standard chat).

## Session Info

- **Session:** TT498 — GitHub Copilot Agent Mode for IT Pros
- **Date:** February 11, 2026
- **Event:** TechConnect 2026

---

*Happy prompting!*
