# Azure Management — Copilot Agent Mode Demo

This folder contains the **Copilot instruction file** for Azure resource management using GitHub Copilot Agent Mode.

## Setup

1. Copy the `.github/copilot-instructions.md` file into your own repository root.
2. Replace all `<your-...>` placeholders with your actual Azure details.
3. Open the workspace in VS Code with GitHub Copilot installed.

## What the Instruction File Does

The instruction file tells Copilot:
- Your Azure tenant, subscription, and resource details
- A **VM blueprint** so Copilot creates VMs with consistent settings
- To prefer **Azure CLI** (`az`) over PowerShell Az module
- To execute commands directly in the terminal (not create script files)
- To retrieve secrets from **Key Vault** automatically
- To research via Microsoft Learn MCP before executing

## Prerequisites

- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed and authenticated
- An Azure subscription with permissions to create resources
- (Optional) Key Vault for secret management

## Prompts

See [Prompts.md](../Prompts.md) — Section 2: Azure Management.
