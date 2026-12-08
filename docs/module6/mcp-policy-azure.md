# Exercise 6.2 — Configure MCP Tool Governance in WAIS

**Goal:** Block a specific tool and confirm the block fires.

**Customer problem:** "We want to control with tool is used with my Azure subscription."

**Prerequisites:**

- Completed [Exercise 6.1](/module6/mcp-setup-azure.md) — Claude Code is connected to the
  GitHub MCP server and you have confirmed at least one tool call succeeds.
- Signed in to the WAIS admin console.

---

## Background: how WAIS governs MCP tool calls

Before configuring anything, understand how the enforcement model works:

- **Tool calls are intercepted before the LLM sees the prompt.** When Claude
  Code's model decides to call a tool, the call goes through the WAIS gateway. If
  the tool is on the block list, the Tool is **DELETE** from the available tool list — 
  the LLM receives a limited list of tools (without all BLOCKED)
- **The MCP Tools tab has three sections:** an **Allow list**, a **Block list**, and
  a **catch-all action** for tools on neither list. The catch-all governs every tool
  not explicitly named.
- **Allow/block precedence for MCP tools:** a tool on the block list is blocked even
  if it also appears on the allow list — the same precedence as the Service block list.

---

## Step 1 - Disallow MCP Tools

1. In your WAIS console, edit your Default Policy

2. In MCP Tools tab, add the 3 MCP tools from the last previous tests (Resource Groups) to the ``Blocked MCP Tools`` list

   - Unassigned arm
   - Unassigned group_list
   - Unassigned group_resource_list

   ![MCP Tools add](../images/mcp-tools-add.png ':size=700')  

3. Save your configuration

> Important note: As you can see, we do not use the native Azure MCP server tools, but the unassigned. There are many MCP servers for the same job (Azure, github ...). By doing the first test in ``Step 3`` we learned the MCP Server was not the official Azure MCP Server.

## Step 2 - Test your new WAIS policy revision with MCP Tools blocked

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


## Step 3 - Check out the insights with this new policy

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

## Reset / cleanup (required)

1. Navigate to **Workforce Security → Default Policy → MCP Tools** tab.
2. Remove all tools from the **Allow list** that you added in Step 3.
3. Remove all tools from the **Block list** that you added in Step 6 (if completed).
4. Return the **catch-all action** to its original value (recorded in Step 2).
5. Click **Save**.

---

[Back to Module 6 overview →](/module6/README.md)
