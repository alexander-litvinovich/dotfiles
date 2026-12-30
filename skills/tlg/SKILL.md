---
name: tlg
description: >
  Sends Telegram notifications and native Rich Messages with tables, formulas,
  headings and collapsible sections via tlgme,
  or blocks on a Telegram question by adding --prompt to a tlgme command when
  the agent needs the user's input. Use when the user invokes /tlg or $tlg,
  asks to notify them in Telegram, send them a message, ping in tlg, or says
  "скинуть в телегу"; when a long multi-step process completes and they
  wanted a ping at the end; or when the agent needs to ask the user something
  and wait for their answer over Telegram instead of blocking chat; or when
  the user asks to send a plan or proposal to Telegram for approval, in which
  case use the interactive --prompt flow with approval buttons.
argument-hint: "[message]"
---

# tlg

Ping the user on Telegram once, or ask them a question and wait for the reply. Not a log stream.

## When to send

- **Once per invocation**, at the very end of the work (after the normal chat reply is ready).
- Send when triggered explicitly (`/tlg`, `$tlg`, or natural-language requests above), or when the user asked for a Telegram ping and a long or multi-step task just finished.
- **Do not** send progress updates, intermediate steps, or more than one message per task.

## When to prompt instead

- Use the prompt flow (below) only when you genuinely need the user's answer to proceed, and they're likely away from chat (e.g. a long task and they asked to be pinged, or they're only reachable via Telegram right now).
- Prefer asking directly in chat when the user is actively present; the prompt flow is for cases where Telegram is the more reliable channel.

## How to send

```bash
tlgme --text '✅: Fixed <code>login()</code>'
```

Run `tlgme` without arguments for first-time setup. Full setup and override
instructions: [tlgme README](https://github.com/bettertomorrow-dev/tlgme#readme).

`tlgme` retries transient Telegram send failures twice by default. Use
`--retry N` to set the number of additional attempts, or `--retry 0` for one
attempt. A transport failure can happen after Telegram accepts a message, so a
retry may deliver a duplicate. Do not add your own retry loop around `tlgme`.

## Send a Rich Message

With tlgme v0.2.0 or later, choose `--rich` explicitly for a structured report or native table. Use a UTF-8
file or `-` for stdin. Keep ordinary notifications and questions on `--text`.

```bash
tlgme --rich - --retry 0 <<'EOF_MD'
# Build times

| Step | Seconds |
| --- | ---: |
| Compile | 25 |
| Test | 15 |
EOF_MD

tlgme --rich report.md --silent
tlgme --rich-html report.html
tlgme --rich-html - --dry-run < report.html
```

Each command stands alone. Rich Markdown supports pipe tables with a header
and separator row, lists, quotes, fenced code, `$$E=mc^2$$` and
`<details><summary>More</summary>Notes</details>`. Use Rich HTML for finer
control over tables. Keep MarkdownV2 escaping out of Rich Markdown.

[Telegram limits](https://core.telegram.org/bots/api#rich-message-formatting-options)
include 32,768 text characters including formula source and emoji alternatives,
500 blocks including nested blocks, list items and table rows, 16 nesting
levels, 20 columns per table and 50 media attachments. TlgMe accepts up to
1 MiB of raw markup. Telegram checks the parsed limits and syntax.
`--dry-run` only checks local input and reports the rich format.

TlgMe sends one [sendRichMessage](https://core.telegram.org/bots/api#sendrichmessage)
request per attempt using either Markdown or HTML. It accepts no raw block
JSON or media uploads in this mode. Omit `--text`, `--parse-mode`, attachments
and `--prompt`. Use `--retry 0` for one attempt. If delivery is uncertain,
do not resend. If `tlgme --help` lacks `--rich`, use a current checkout build
or report the missing feature. Never substitute a padded table or screenshot.

## Quiet delivery

Use `--silent` when the user asks for a quiet, silent, or no-sound Telegram
notification. It suppresses the Telegram notification sound for that command.
Leave it out for the normal audible completion ping.

```bash
tlgme --text "Done: nightly build passed" --silent
```

For a quiet question, add it to the prompt command. The question, any
check-in, and the timeout notice all stay silent.

```bash
answer=$(tlgme --text "Deploy tonight?" --prompt --silent --button Yes --button No)
```

## Attaching an image or a file

An attachment replaces the normal completion ping. Do not send a second
message for the same task.

Use `--image` when the user needs an inline preview: screenshots, charts,
diagrams, and rendered output.

```bash
tlgme --text "Done: rendered the dependency graph" --image /tmp/graph.png
```

Use `--file` when the bytes matter or the result is not an image: logs,
reports, PDFs, archives, `.excalidraw` and `.tldr` source files, and
text-heavy screenshots that Telegram would blur.

```bash
tlgme --text "Done: attached the audit report" --file /tmp/report.pdf
```

Pass the path the agent just wrote whenever possible. `--image` and `--file`
also accept an HTTP(S) URL, base64 data, a base64 `data:` URI, or `-` for
stdin. Use `--filename report.pdf` with stdin or base64 when the displayed
filename matters.

`--text` becomes the attachment caption. Keep routine captions brief and within
1024 characters after formatting is parsed; detailed results stay in chat. `--image` falls back to a
file with a warning when the upload exceeds 10 MB or is not an image.

## First-time setup

No preflight check: just attempt the send. When the util is not configured,
any send or `--learn` exits 1 and prints one line to stdout:

```
not configured: missing bot token
not configured: missing chat ID
not configured: missing bot token and chat ID
```

Nudge the user based on what is missing:

- **chat ID only** — run `tlgme --learn` and ask the user to send `/start` to the bot from their Telegram app. The command blocks until the message arrives (Ctrl+C stops it), then saves the chat ID and sends a test message.
- **bot token only** — ask the user for the bot's API token (they create a bot via @BotFather), run `tlgme --set-token TOKEN`, then `--learn` if the chat ID is also missing.
- **both** — offer two paths: the user runs `tlgme` in a terminal and goes through the interactive chat wizard (preferred), or hands you the token for `--set-token` + `--learn` as above.

Ask for the token only in a private chat with the user; it grants full
control of the bot. Tokens passed via `--token` or `TG_BOT_TOKEN` apply to
one invocation only and are never saved.

## Asking the user a question

When you need an answer from the user (not a one-way ping), block on:

```bash
tlgme --text "your question here" --prompt
```

This sends the question, waits up to 5 minutes for a plain-text reply or an inline button tap, and prints the answer on stdout (button label or reply text). Use `--timeout DURATION` to set a different initial wait, for example `--timeout 90s`. Durations use Go syntax such as `30s`, `2m`, or `1h`; the default is `5m` and the value must be positive. A button tap edits the question message to append `Answer: <label>` and reacts with 👍, so the choice stays visible; a text reply gets a 👀 reaction and the buttons are removed instead. For waits longer than 30 seconds, the bot sends a check-in 30 seconds before the deadline. Shorter waits skip it. If the user reacts to a check-in, the wait extends by 5 more minutes. On timeout the command exits non-zero, the chat gets a timeout notice, buttons are removed, and stdout is empty. Treat that like any other missing answer: tell the user in chat and don't retry in a loop. Full details: [tlgme README](https://github.com/bettertomorrow-dev/tlgme#readme).

For yes/no or fixed choices, add `--button` (repeatable):

```bash
answer=$(tlgme --text "Proceed with deploy?" --prompt --button Yes --button No)
```

For visual approval, attach the preview to the question. The answer still
arrives on stdout:

```bash
answer=$(tlgme --text "Does this look right?" --image /tmp/preview.png \
  --prompt --button "Looks good" --button "Fix it")
```

Use `--text "question" --prompt` without `--button` for a free-form answer.

Use this only when you truly need their input; use a one-way send without `--prompt` for completion pings.

### Sending a plan or proposal for approval

When the user asks you to send a plan, proposal, or set of changes to Telegram for them to check or approve, you **must** use `--prompt` with explicit approval buttons — not a one-way `tlgme` message followed by silent waiting. This lets the user approve or reject directly from Telegram. Capture the answer and act on it: proceed on approval; incorporate the feedback or halt on rejection.

```bash
answer=$(tlgme --text "Plan ready: migrate auth to OAuth in 3 steps. Approve?" --prompt --button Approve --button "Request changes")
```

Use a brief summary in `--text`, with short formatted lines when they help the
user decide. Keep the full plan in chat unless the user asks for it in Telegram.

## Message content

Write ordinary agent-authored Telegram messages with the same formatting you would use
in the agent chat. Translate that formatting into Telegram HTML before sending;
tlgme does not convert Markdown automatically. This applies to completion pings,
questions, proposals, and attachment captions.

| Situation                             | Message                                                |
| ------------------------------------- | ------------------------------------------------------ |
| Success                               | `✅: <what was accomplished>`                          |
| Failure                               | `❌: <task> - <short reason>`                          |
| User gave text after `/tlg` or `$tlg` | Send that text **verbatim**                            |
| `/tlg` or `$tlg` with no extra text   | Brief status of the current task (same rules as above) |

Keep routine notifications push-sized. Use a few short lines for a summary or
proposal when helpful, and longer content only when requested. Keep stack
traces and diffs in chat or attachments.

### Formatting

HTML parsing is enabled by default, so use `tlgme --text` without an extra
formatting flag for agent-authored messages. Preserve the
meaning and structure of normal chat formatting with these equivalents:

| In agent chat | In Telegram HTML |
| --- | --- |
| Inline code, including commit hashes, commands, paths, branches, and identifiers | `<code>...</code>` |
| Code blocks and multiline output | `<pre>...</pre>` or `<pre><code class="language-python">...</code></pre>` |
| Bold emphasis or short headings | `<b>...</b>` |
| Italic emphasis | `<i>...</i>` |
| Strikethrough | `<s>...</s>` |
| Links with readable labels | `<a href="URL">label</a>` |
| Quotes | `<blockquote>...</blockquote>` |
| Spoilers | `<tg-spoiler>...</tg-spoiler>` |
| Lists and paragraphs | Literal newlines, `•` bullets, or numbered lines |

For ordinary `--text` messages, use bold for short headings. Use `--rich`
for native tables and structured reports. Keep interactive questions on
`--text --prompt`. See [ordinary formatting options](https://core.telegram.org/bots/api#formatting-options).

For example, if the user requests the final commit hash in a completion ping,
format it as code, just as you would in chat:

```bash
tlgme --text '✅: Formatting support ready.
Commit: <code>db1241cfa143b331e6da354648c2761bb3df6f89</code>
<a href="https://github.com/bettertomorrow-dev/tlgme/pull/39">PR #39</a>'
```

Replace the example hash and URL with the actual results. Include identifiers
only when requested or useful to the task.

Escape dynamic text before inserting it into HTML: `&` becomes `&amp;`, `<`
becomes `&lt;`, `>` becomes `&gt;`, and attribute quotes become `&quot;`.
Only Telegram's supported tags work. The single-quoted shell example keeps
backticks and `$` literal; for text containing apostrophes, pass a safely quoted
variable or a quoted heredoc instead of interpolating it into shell code.

`--parse-mode MarkdownV2` is also supported, but uses Telegram-specific syntax
and escaping, not ordinary Markdown. Use it when explicitly requested; otherwise
translate chat formatting into HTML.

The mode applies to messages, attachment captions, and prompt-answer edits.
Button labels are literal text and are escaped when appended to a formatted
question. Use `--parse-mode plain` when forwarding the user's verbatim text or
when they request plain text, unless they explicitly request a formatting mode.

Telegram permits 4096 characters per ordinary message and 1024 per caption after
formatting is parsed. It validates formatted lengths and malformed markup;
`--dry-run` reports the mode but cannot validate Telegram's parsing. An API
error is a failed send, not a reason to silently resend plain text. If the installed
CLI lacks default HTML support, use an updated local build when the checkout is
available. Otherwise report that the installed version needs updating. Preserve
the intended formatting instead of silently falling back to a plain-text send.

## Errors

If `tlgme` exits non-zero (including a `--prompt` timeout), tell the user once in chat what failed (stderr is enough). The same applies to invalid attachments and caption-length errors. Point them to [tlgme README](https://github.com/bettertomorrow-dev/tlgme#readme). Do not retry in a loop.

## Examples

**After fixing a bug (user said "ping me in tlg when done"):**

```bash
tlgme --text '✅: Fixed <code>login()</code> redirect loop'
```

**Immediate ping with custom text:**

User: `$tlg tests green on main`

```bash
tlgme --parse-mode plain --text "tests green on main"
```

**Need a decision before continuing (user is away from chat):**

```bash
answer=$(tlgme --text "Deploy to prod now, or wait for review?" --prompt --button Deploy --button Wait)
```
