# M365 Management — Copilot Agent Mode Demo

This folder contains the **Copilot instruction file** for M365 tenant management using GitHub Copilot Agent Mode.

## Setup

1. Copy the `.github/copilot-instructions.md` file into your own repository root.
2. Replace all `<your-...>` placeholders with your actual tenant details.
3. Open the workspace in VS Code with GitHub Copilot installed.

## What the Instruction File Does

The instruction file tells Copilot:
- Your tenant ID, domain, and SharePoint URLs
- To use **PnP.PowerShell** for SharePoint operations
- To use **Microsoft.Graph** module for Graph API operations
- To always use **certificate-based authentication**
- To execute commands directly in the terminal (not create script files)
- To research via Microsoft Learn before executing

## Prerequisites

- [Microsoft Graph PowerShell SDK](https://learn.microsoft.com/en-us/powershell/microsoftgraph/installation)
- [PnP.PowerShell](https://pnp.github.io/powershell/)
- An M365 tenant with admin access
- App registration with certificate-based auth configured

## Prompts

See [Prompts.md](../Prompts.md) — Section 1: M365 Management.
