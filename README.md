# Cowork Prompt - Block Tools in MAC 
Author : Sample Admin
Version 1.0

---

## Cowork Prompt

use the /block-unapproved-agent-tools skill to review all the plugins and MCP tools - filter on type - in the M365 admin center. The file with the approved list of Plugins, MCP and Connectors is available here : Contoso MAC - Extensibility - Approved Tools List (Example).xlsx. (import it or point to this doc if shared in a SPO site)

## Key Points

- Works better for multiple edge profile (admin / standard work) in the local machine of the admin account
- Admin account requires Global / AI admin RBAC and access to M365 Admin Center
- Prompt can run under Auto models. Opus 5.5 may be used if enabled.
- For Your info : **To review 800 available tools, expect 8H runtime and ~26-27K Copilot Credits**
- Any mispelled or mismatched names will be considered as not matching and the tool will be blocked.

## Relative assets

- Input : List of approved tools excel or csv. Example in the folder. Should contain : Name & Type of the tools. The same tool can appear under both Plugin, Connector and MCP Servers. Make sure to enable the type(s) you want to leave available, or they will be blocked. 
- Output: will be created if not existing. You can point out the file if you want the same log file to be always used in your prompt.

## Replace before customer use/public sharing

- Replace any tenant-specific domains with placeholders in shared docs and logs:
  - `*.onmicrosoft.com` -> `contoso.com`
  - your custom tenant domain(s) -> `contoso.com`
- Replace any user-identifying emails (for example `name@...`) with generic aliases (for example `admin@contoso.com`).
- Keep only example-safe tenant names in filenames and content (for example, use `Contoso` instead of customer/internal tenant names).

_Last updated: 2026-11-12