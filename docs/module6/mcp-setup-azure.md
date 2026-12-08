# Exercise 6.1 — Connect Claude Code to the Azure MCP Server

**Goal:** Check Claude Code is connected to the Azure MCP Server. In this lab, we use the 
online SaaS MCP Server. In the Claude Code settings, Tenant, and Service Principal accounts
are set (do not share)
 
**Customer problem:** "We want to let developers use an AI coding agent with Azure
access, but we need visibility and control over what the agent actually does."

**Prerequisites:**

- Proxy verified — [Exercise 2.2](/module2/test-proxy.md) passed.
- Claude Code (Desktop) is installed on the Windows 11 VM and the SurePath helper is
  configured.

> **Safety scope.** This exercise uses a **read-only** Azure Service Principal scoped to GSA Tenant. Do not use 
> share it.

---

## Step 1 - Launch Claude Code Desktop and authenticate as a user

1. Launch the Claude Code application (icon in the task bar)

2. Authenticate with a Claude user

   1. We recommand to use you own trial account. No worries, this UDF is yours and only yours.
   2. If you don't have one, you can use this one : fdemo2026@gmail.com. The password is into the UDF Deployment documentation.

   > But keep in mind this account is shared between 600 SE, it means its trial quota is reached very quickly every day. Don't use
   > it if you have an event or a customer demo planned. Use your own trial account.

3. Check in the Plugins > Connectors that ``azure-mcp`` is enabled. It can take a few seconds to come.

   ![Azure MCP Toggle button](../images/mcp-azure-toggle.png ':size=700')

## Step 2 - Send a first prompt using the Azure MCP Server

1. Send the prompt below so that Claude use the Azure MCP Server and provide with the right answer

   ```powershell
   list all subscription from my azure tenant
   ```

2. You will get all subscriptions attached to the Azure Service Principal used by Claude. On purpore, it is limited to only on subscription

   ![MCP Subs](../images/mcp-subs.png ':size=700')

3. Now, send another prompt asking to list all Azure Resource Groups from this subscription

   ```powershell
   list all resource group from this subs aacd7ba7-e47c-4cb7-a8b7-90f81fdd3865
   ```

   You can see all Resources Groups from all regions.

   ![MCP RG](../images/mcp-rg.png ':size=700')


## Step 3 - Check out the insights into the WAIS Console

1. First, let's find your prompt and the tools used by Claude. Click on the Tools tab. You can see which tools have been selected (executed) by Claude

   ![MCP Tools insights](../images/mcp-tools-insights.png ':size=700')

2. Click on the Messages tab, and check how Claude found this tools and decided to use them

   ![MCP Tools message](../images/mcp-message-insights.png ':size=700')


> Now it is time to enforce which tool we DO NOT want to allow.


## Step 4 - Disallow MCP Tools

1. In your WAIS console, edit your Default Policy

2. In MCP Tools tab, add the 3 MCP tools from the last previous tests (Resource Groups) to the ``Blocked MCP Tools`` list

   - Unassigned arm
   - Unassigned group_list
   - Unassigned group_resource_list

   ![MCP Tools add](../images/mcp-tools-add.png ':size=700')  

3. Save your configuration

> Important note: As you can see, we do not use the native Azure MCP server tools, but the unassigned. There are many MCP servers for the same job (Azure, github ...). By doing the first test in ``Step 3`` we learned the MCP Server was not the official Azure MCP Server.

## Step 5 - Test your new WAIS policy revision with MCP Tools blocked

1. Start a new discussion in Claude Code (don't use the same)

2. Send the same prompts (if you are asked to run a command, approve it)

   ```powershell
   list all subscription from my azure tenant
   ```

   ```powershell
   list all resource group from this subs aacd7ba7-e47c-4cb7-a8b7-90f81fdd3865
   ```

3. You will see Claude tries to find tools, but it can't, and finally tells you to run an ``azure cli`` command instead.

   ![MCP az cli](../images/mcp-az-cli.png ':size=700') 


## Step 6 - Check out the insights with this new policy

1. Find your prompt and check out the Tools list. Search for ``resource``

   ![MCP tools deleted](../images/mcp-tools-deleted.png ':size=700') 

2. You can see what happened

   1. Claude asked the list of tools (including all tools from the MCP Server)
   2. Claude sent a message to his LLM with this list of tools + your prompt
   3. WAIS intercepted this prompt (witht he tool list) and ``DELETED`` the 3 Tools not allowed
   4. The LLM received a prompt and a list of tools without the 3 not allowed
   5. Claude shift to a workaround with AZ CLI

> This is how MCP intercept and enforcement works. It is not so easy as LLM are very smart and can bypass DELETED tools by using other tools :) 

---

[Next: Exercise 6.2 — Configure MCP tool governance →](/module6/mcp-policy-azure.md)
