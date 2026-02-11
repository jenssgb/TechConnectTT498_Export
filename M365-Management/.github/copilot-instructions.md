# Copilot Instructions — M365 Management

## Tenant & Auth

| Key | Value |
|---|---|
| Tenant ID | `<your-tenant-id>` |
| Tenant Domain | `<your-tenant>.onmicrosoft.com` |
| SharePoint URL | `https://<your-tenant>.sharepoint.com` |
| SharePoint Admin URL | `https://<your-tenant>-admin.sharepoint.com` |
| App (Client) ID | `<your-app-client-id>` |
| Certificate Thumbprint | `<your-certificate-thumbprint>` |
| Certificate Store | `Cert:\CurrentUser\My` |

### Connection Snippets

```powershell
# PnP SharePoint (admin or specific site)
Import-Module PnP.PowerShell
Connect-PnPOnline -Url "<SharePointUrl>" -ClientId "<your-app-client-id>" -Thumbprint "<your-certificate-thumbprint>" -Tenant "<your-tenant>.onmicrosoft.com"

# Microsoft Graph
Connect-MgGraph -ClientId "<your-app-client-id>" -CertificateThumbprint "<your-certificate-thumbprint>" -TenantId "<your-tenant-id>"
```

## Execution Rules

1. **Always execute directly in the terminal.** Do NOT create new script files to run one-off tasks or answer questions — run commands inline in the PowerShell terminal instead.
2. Only create a script file when the user explicitly asks for a reusable script.

## Research & Learning

- When unsure how a cmdlet, parameter, or M365 task works, **always look it up first** using Microsoft Learn documentation or official references before executing.
- Proactively search for correct syntax, required permissions, and best-practice patterns — never guess.
- Verify cmdlet availability and parameter names via `Get-Command` / `Get-Help` in the terminal when needed.

## Guidelines

- **PnP.PowerShell** for SharePoint (never `Microsoft.Online.SharePoint.PowerShell`).
- **Microsoft.Graph** module for Graph API operations.
- **ExchangeOnlineManagement** for Exchange tasks.
- Always use **certificate-based authentication** (see snippets above).
- Include error handling (`try/catch`, `-ErrorAction`) in any multi-step operation.
- Keep output concise — use `Select-Object`, `Format-Table`, or filters to avoid noisy results.
