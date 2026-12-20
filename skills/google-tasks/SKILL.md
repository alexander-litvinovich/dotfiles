---
name: google-tasks
description: Save personal to-dos in Google Tasks when the user says "remind me to", "add a task for me", "запиши мне задачу", or "напомни мне". Use the Google Tasks MCP and preserve any requested deadline or reminder time.
---

# Google Tasks

Use this skill when the user asks you to record something **they** will do later. An explicit request for another list, destination, or reminder channel takes precedence. Do not create a task for a request to do the work yourself or to remember a fact or preference.

1. Use the connected Google Tasks MCP's `create_task` tool. Omit `taskListId` for the default list («Мои задачи»). If the user names another list, resolve its ID with `list_task_lists`. Ask if there is no unique match; do not create a new list.
2. Write a short action title in the user's language. Use `description` for useful context and links. Keep only the details needed to do the task.
3. Set dates according to what the user asks:
   - No date or “без срока”: omit `deadlineDate`, `scheduledDate`, and `scheduledTime`.
   - “До пятницы” or an explicit due date: set `deadlineDate`. For a deadline with a time, also set `scheduledDate` and `scheduledTime` to that time unless the user gave a different reminder time.
   - “В пятницу” or “напомни завтра в 10”: set `scheduledDate` and include `scheduledTime` only if a time was given. Do not add a deadline unless requested.
   - “Срочно” with no clear date: ask what date to use. Do not turn urgency into an invented deadline.
   - Resolve relative dates using the current date in the user's time zone, not the server's clock zone. Pass the user's IANA `timeZone` when setting dates or times. Ask if a material date or time zone is unclear.
4. Confirm what the MCP actually saved: the title, any deadline or reminder, and the task link if returned. If a call times out or returns an ambiguous result, check the target list for that task before retrying. Do not create a confirmed duplicate.

If the MCP is unavailable or unauthenticated, say the task was not saved and name the setup step. For Codex with the server configured as `google_tasks`, use `codex mcp login google_tasks`. Do not silently switch to browser automation or another account.

[Google Tasks MCP: create_task](https://developers.google.com/workspace/tasks/reference/mcp/tools_list/create_task)
