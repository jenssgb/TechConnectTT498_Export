# Copilot Instructions — Azure AI Foundry Management

## Azure Environment
- **Tenant ID:** `<your-tenant-id>`
- **Tenant Domain:** `<your-tenant>.onmicrosoft.com`
- **Subscription:** `<your-subscription-name>`
- **Subscription ID:** `<your-subscription-id>`
- **Admin:** `admin@<your-tenant>.onmicrosoft.com`
- Azure CLI is installed and authenticated – no login required.

## Workflow
- **Do not create scripts.** Run all commands directly in the terminal.
- Prefer Azure CLI (`az`).
- Always use the tenant and subscription configured above unless specified otherwise.
- Before running any commands, verify the CLI session is still active by running `az account show`. If the token has expired, re-authenticate.
- **Always research first** using the Microsoft Learn MCP Server (docs search, code sample search, docs fetch) before executing any Azure commands to ensure correct and up-to-date usage.

## Azure AI Foundry Resources

### Listing All Foundry Resources
To show all AI Foundry resources in the subscription, run these commands:

1. **AI Services accounts** (the core Foundry resources):
   ```
   az resource list --resource-type "Microsoft.CognitiveServices/accounts" --query "[?kind=='AIServices' || kind=='OpenAI']" -o table
   ```

2. **Model deployments** for each AI Services account:
   ```
   az cognitiveservices account deployment list --name <resource-name> --resource-group <rg-name> -o table
   ```

3. **AI Foundry hubs/projects** (Machine Learning workspaces):
   ```
   az resource list --resource-type "Microsoft.MachineLearningServices/workspaces" -o table
   ```
