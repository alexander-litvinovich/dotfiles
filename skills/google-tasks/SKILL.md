---
name: google-tasks
description: Save personal to-dos in Google Tasks when the user says "remind me to", "add a task for me", "запиши мне задачу", or "напомни мне". Use the Google Tasks MCP and preserve any requested deadline or reminder time.
---

# Google Tasks

Use this skill when the user asks you to record something **they** will do later. An explicit request for another list, destination, or reminder channel takes precedence. Do not create a task for a request to do the work yourself or to remember a fact or preference.

## Check the connection on every use

1. Check that the configured Google Tasks MCP exposes `list_task_lists` and `create_task`.
2. Call `list_task_lists` with a small page to verify access before writing. Reuse this result for list selection; fetch further pages only if needed.
3. If the tools are absent, check the client's MCP configuration without exposing credentials. In Codex, start with `codex mcp list`. If the server is missing, offer to set it up. If it is configured but absent from this session, check whether it is disabled or needs a new session.
4. If Google requires authentication, offer to sign in again using the existing configuration. In Codex, run `codex mcp login google_tasks` (or use the actual configured server name). For other failures, report the actual error; do not reinstall or start OAuth for a network failure.

Until the connection works, tell the user the task was not saved. Do not silently use a browser, a different account, or another task service. After setup or sign-in, repeat the read-only check, then save the original pending task once.

## Set up the official MCP when the user agrees

1. Use [Google's Personal mode setup](https://developers.google.com/workspace/tasks/guides/configure-mcp-server#quick-setup-for-personal-use). Reuse an existing compatible personal OAuth client when available. Otherwise, guide the user through registering an AI-agent OAuth client with the redirect URI supported by their MCP client. The user approves Google access in the browser.
2. Add Google's official Streamable HTTP endpoint `https://tasksmcp.googleapis.com/mcp/v1` to the current MCP client. Request `https://www.googleapis.com/auth/tasks` and `offline_access` for refresh, without adding Calendar, Gmail, or Drive scopes. Keep the OAuth credentials in private machine-local configuration. Never print them, ask for them in chat, or commit them.
3. In Codex 0.179.0 or a compatible version, use `[mcp_servers.google_tasks]` for the URL and scopes and `[mcp_servers.google_tasks.oauth]` for the registered OAuth settings. Match `callback_url` and `callback_port` to the redirect registered at Google. See the [Codex configuration schema](https://github.com/openai/codex/blob/rust-v0.179.0/codex-rs/core/config.schema.json).
4. On a headless machine, run OAuth on that machine and forward the loopback callback port over SSH. Open Google's approval page on the user's computer. Keep the callback private and let each machine obtain its own token. Do not copy tokens or expose the callback port publicly.
5. After consent, reload the MCP client if needed and verify with `list_task_lists`. Do not create a test task without permission.

## Save the task

1. Use the connected Google Tasks MCP's `create_task` tool. Omit `taskListId` for the default list («Мои задачи»). If the user names another list, resolve its ID from the list results. Ask if there is no unique match; do not create a new list.
2. Write a short action title in the user's language. Use `description` for useful context and links. Keep only the details needed to do the task.
3. Set dates according to what the user asks:
   - No date or “без срока”: omit `deadlineDate`, `scheduledDate`, and `scheduledTime`.
   - “До пятницы” or an explicit due date: set `deadlineDate`. For a deadline with a time, also set `scheduledDate` and `scheduledTime` to that time unless the user gave a different reminder time.
   - “В пятницу” or “напомни завтра в 10”: set `scheduledDate` and include `scheduledTime` only if a time was given. Do not add a deadline unless requested.
   - “Срочно” with no clear date: ask what date to use. Do not turn urgency into an invented deadline.
   - Resolve relative dates using the current date in the user's time zone, not the server's clock zone. Pass the user's IANA `timeZone` when setting dates or times. Ask if a material date or time zone is unclear.
4. Confirm what the MCP actually saved: the title, any deadline or reminder, and the task link if returned. If a call times out or returns an ambiguous result, check the target list for that task before retrying. Do not create a confirmed duplicate.

[Google Tasks MCP: create_task](https://developers.google.com/workspace/tasks/reference/mcp/tools_list/create_task)
