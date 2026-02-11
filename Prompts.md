# TechConnect TT498 — Prompt Collection

> All prompts demonstrated during the TechConnect 2026 session TT498.
> Copy these prompts into GitHub Copilot Agent Mode in your own workspace.

---

## 1. M365 Management Prompts

### 1.1 Connect to M365 Tenant

```prompt
Connect to my M365 tenant using Microsoft Graph PowerShell.

Admin account: admin@<your-tenant>.onmicrosoft.com

Use the scopes needed for:
- User management (create users, assign licenses)
- Group management (create M365 groups)
- SharePoint site creation
```

### 1.2 Create Demo Users & Assign Licenses

```prompt
Create 3 new demo users in my M365 tenant:

Alex Weyer (AlexW@<your-tenant>.onmicrosoft.com)
Mario Vesik (MarioV@<your-tenant>.onmicrosoft.com)
Rowan Murphy (RowanM@<your-tenant>.onmicrosoft.com)

For passwords: Create a temp password for all three users. Force password change on first login: No (for demo purposes).

Then assign licenses. For each license type, check availability first:

Microsoft 365 E5 (need 3):
If available: Assign to all 3 users.
If not enough: Show me which users currently have E5 licenses and ask me which ones I want to reclaim.

Microsoft 365 Copilot (need 2):
If available: Assign to Alex and Mario.
If not enough: Show me which users currently have Copilot licenses and ask me which ones I want to reclaim.

Rowan gets E5 only (no Copilot - will use Copilot Chat for comparison).
```

### 1.3 Create Security Group

```prompt
Create a security group called "FinanceDemo" and add the 3 new users to it.
```

### 1.4 Create SharePoint Site & Grant Access

```prompt
Create a modern Team Site named "FinanceDemo" at https://<your-tenant>.sharepoint.com/sites/FinanceDemo with owner admin@<your-tenant>.onmicrosoft.com and 1024 MB storage quota.

Add the recently created security group to the site as Member.
```

### 1.5 Create Sensitivity Label

```prompt
Use the Learn MCP server to understand how to do the following task in CLI and DO IT: Create a new sensitivity label named "FinanceDemo" and deploy it to all users in the Tenant (tenant wide).
```

### 1.6 Research Excel Copilot Agent Mode

```prompt
I need a complete demo scenario to showcase "Excel Copilot Agent Mode" starting from scratch. Please create a set of files for this demo:

1. A rich, complex Excel dataset specifically designed to challenge Agent Mode's reasoning capabilities (e.g. multi-table sales data with trends and anomalies). You are free to use Python to generate this file.

Using LearnMCP, research Agent Mode in Excel:
* Search for Excel Agent Mode multi-step tasks and reasoning capabilities
* Look for information about Agent Mode working with tables, charts, formulas, and PivotTables

Additionally, fetch and review this support article for complete Agent Mode documentation:
https://support.microsoft.com/en-us/office/agent-mode-in-excel-a2fd6fe4-97ac-416b-b89a-22f4d1357c7a

3. A demo script where a Sales Director analyzes this data. Include 5-7 prompts that demonstrate capabilities like deep reasoning, planning, and cross-sheet analysis.

The generated data and the demo script must be perfectly aligned.
```

### 1.7 Humanize Demo Prompts

```prompt
Rewrite the demo prompts to sound conversational using our actual data:

Robotic: "Analyze the sales data and create a pivot table showing revenue by region"
Human: "I'm looking at Q4 sales - can you help me understand which region performed best?"

Use real names from our data in the prompts.
Mention actual products from the dataset.

Rewrite all prompts and add 2-3 follow-up questions.
```

---

## 2. Azure Management Prompts

### 2.1 Create a Workspace via Copilot CLI

```prompt
Create a new private GitHub repo "workspace-demo" using gh CLI. Clone it to C:\code. Create a desktop shortcut. Add a VSCode workspace file. Create .github/copilot-instructions.md with project info. Commit and push all changes.
```

### 2.2 Confirm Azure CLI Context

```prompt
Confirm Azure CLI context is set correctly.
Show current tenant and subscription.
```

### 2.3 List Resource Groups

```prompt
List all existing Azure resource groups.
Output name, location
```

### 2.4 Create a Resource Group

```prompt
Create a new Azure resource group "TC-2026"
```

### 2.5 Show VPN Configuration

```prompt
List virtual networks.
Show the existing VPN gateway configuration.
Include gateway type, IP ranges, and connection endpoints.
Do not modify anything.
```

### 2.6 List Key Vault

```prompt
List my Azure Key Vault
```

### 2.7 List VMs

```prompt
List the demo VMs and show power state and private IP addresses.
```

### 2.8 Create a VM

```prompt
Create a Windows VM name 'TC2026-Demo1'
```

### 2.9 Delete a VM

```prompt
Delete VM TC2026-Demo1
```

---

## 3. Azure AI Foundry Management Prompts

### 3.1 List Foundry Resources

```prompt
List existing Azure AI Foundry hubs and projects.
Show my deployed LLMs.
```

### 3.2 Check Model Quota

```prompt
Check available quota for LLM models.
What other models can I deploy?
```

### 3.3 Deploy a Model

```prompt
Deploy a gpt-5-mini model to the existing Azure AI Foundry project.

OR

Deploy a codex-mini model to the existing Azure AI Foundry project.
```

---

## Tips for Participants

1. **Replace placeholders** — All `<your-...>` values must be replaced with your own tenant/subscription details.
2. **Copilot Instruction Files** — Place the `.github/copilot-instructions.md` in your repo root so Copilot automatically picks up your environment context.
3. **Agent Mode** — Use GitHub Copilot Agent Mode (Ctrl+I → Agent) for best results with these prompts.
4. **MCP Servers** — Install the Microsoft Learn MCP Server for documentation lookups directly from Copilot.
