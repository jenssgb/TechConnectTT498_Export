# Azure AI Foundry Management — Copilot Agent Mode Demo

This folder contains the **Copilot instruction file** for Azure AI Foundry management using GitHub Copilot Agent Mode.

## Setup

1. Copy the `.github/copilot-instructions.md` file into your own repository root.
2. Replace all `<your-...>` placeholders with your actual Azure details.
3. Open the workspace in VS Code with GitHub Copilot installed.

## What the Instruction File Does

The instruction file tells Copilot:
- Your Azure tenant and subscription details
- How to **list AI Foundry resources** (AI Services, model deployments, hubs/projects)
- To prefer **Azure CLI** (`az`) for all operations
- To execute commands directly in the terminal (not create script files)
- To research via Microsoft Learn MCP before executing

## Prerequisites

- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed and authenticated
- An Azure subscription with Azure AI Foundry resources
- (Optional) Existing AI Foundry hub/project for model deployments

## Prompts

See [Prompts.md](../Prompts.md) — Section 3: Foundry Management.
