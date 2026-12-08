---
name: block-unapproved-agent-tools
description: "Use when an admin asks to audit or lock down the Microsoft 365 Agents & Tools (MCP servers/plugins/skills) registry — reviewing every available tool, blocking any tool not on an approved exception list (an Excel file) or published by a trusted vendor, logging each block, and emailing the log. Triggers on phrases like \"block unapproved tools\", \"audit MCP tools\", \"enforce the tool allow-list\", \"lock down agent tools in the admin center\"."
allowed-tools:
  - Read
  - Write
  - sharepoint_onedrive/*
  - graph/QueryGraph
  - graph/CallGraph
  - outlook/SendEmailWithAttachments
  - me_profile/GetMyDetails
---

## When to use

Use this skill when an admin wants to audit or enforce an allow-list on the Microsoft 365 **Agents & Tools** registry (MCP servers, plugins, skills visible at {{admin_tools_url}}): block every currently-available tool that isn't explicitly approved, keep an audit trail, and notify the requester. Trigger on requests like "block unapproved tools", "audit MCP tools", "enforce the tool allow-list", or "lock down agent tools in the admin center".

Cowork has no browser automation, so this skill never navigates {{admin_tools_url}} directly — it treats that admin page as a view over data reachable through the Microsoft Graph API and drives everything through Graph calls instead.

## Procedure

1. **Locate the exception list** (calculation). Check whether the run prompt already supplies a link or path to the approved-tools Excel file. If not, ask the user for the SharePoint/OneDrive link before continuing — do not guess a file. Once you have it, find and read it with `sharepoint_onedrive/SearchDrive` + `sharepoint_onedrive/ReadFileContent` (or the `xlsx` skill). Produce a normalized list of approved `(tool name, tool type)` pairs from its rows.

2. **Enumerate available tools** (calculation). Use `graph/QueryGraph` to pull the tenant's registered MCP/agent tools — the same data the admin center renders at {{admin_tools_url}} — filtered to `Status = available`. For every entry, capture its name, type, and publisher. Handle an empty result (no available tools) by reporting that and stopping cleanly.

3. **Decide block or keep for each tool** (calculation). For every tool from step 2, keep it available if either:
   - its `(name, type)` pair matches an entry in the exception list from step 1, or
   - its publisher equals {{trusted_publisher}}.
   
   Otherwise, mark the tool for blocking. Do this for the full set returned — never limit the review to a sample.

4. **Block each unapproved tool** (action). For every tool marked for blocking in step 3, call the Graph API via `graph/QueryGraph`/`graph/CallGraph` to disable/block it — the same effect as the admin center's Block button. This is a write, so request the user's approval before each block (or a batched approval covering the whole list, per the user's preference). If the tenant's Graph schema has no exposed read/update for a given tool type, do not fake it: stop for that tool and tell the user to block it manually at {{admin_tools_url}}, then continue with the remaining tools.

5. **Log every block action** (action). For each tool actually blocked in step 4, append a row — date, tool name, tool type — to {{log_file_name}}, building a CSV audit log for this run. Create the file if it doesn't exist yet; append if it does.

6. **Email the log to the requester** (action). Send {{log_file_name}} as an attachment via `outlook/SendEmailWithAttachments` to the current signed-in user (use `me_profile/GetMyDetails` to resolve their address). The email body should summarize how many tools were reviewed, how many were kept, and how many were blocked (and name any tools that needed manual handling from step 4).

## Edge cases

- No link to the exception list and the user can't provide one: stop and ask rather than proceeding without a ground truth list.
- A tool's publisher or type is missing/ambiguous: treat it as **not** matching the trusted-publisher rule and fall back to the exception-list check only.
- Graph API lacks support for blocking a specific tool type: flag it for manual action at {{admin_tools_url}} instead of skipping it silently or simulating success.
- Nothing needs blocking: still send the summary email noting zero blocks, so the requester has a record the audit ran.
