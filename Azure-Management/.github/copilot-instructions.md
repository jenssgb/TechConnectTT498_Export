# Copilot Instructions — Azure Management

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

## VM Blueprints

### Windows 11 VM (Default)
Use this blueprint whenever creating a new Windows 11 VM unless specified otherwise.

| Setting | Value |
|---|---|
| **Resource Group** | `<your-resource-group>` |
| **Location** | `<your-location>` |
| **VM Size** | `Standard_D8s_v5` |
| **Image** | `MicrosoftWindowsDesktop:windows-11:win11-25h2-pro:latest` |
| **OS Disk Caching** | `ReadWrite` |
| **OS Disk Delete Option** | `Detach` |
| **Admin Username** | `<your-admin-username>` |
| **Admin Password** | Retrieve from Key Vault: `az keyvault secret show --vault-name <your-keyvault> --name vm-default-password --query value -o tsv` |
| **VNet** | `<your-vnet>` |
| **Subnet** | `<your-subnet>` |
| **Public IP** | None (private IP only) |
| **Security Type** | `TrustedLaunch` |
| **Secure Boot** | Enabled |
| **vTPM** | Enabled |
| **Identity** | `SystemAssigned` |
| **Patch Mode** | `AutomaticByOS` |
| **Auto Updates** | Enabled |

Once VM is ready show me the new internal IP address and the VM's resource ID.

## VM Deletion
When deleting a VM, ensure to also delete the associated OS disk and any unattached resources to avoid unnecessary costs. Always confirm the resource IDs before deletion.

## Key Vault
- **Key Vault Name:** `<your-keyvault-name>`
- **Resource Group:** `<your-resource-group>`
- **Location:** `<your-location>`
- When creating a VM, always retrieve the password from Key Vault instead of prompting the user.
