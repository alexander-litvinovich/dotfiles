---
name: evidence
description: Capture verifiable behavior changes as screenshots, short demos, or terminal recordings, and attach them to a pull request. Use evidence setup for a full read-only inventory and an installation plan.
---

# Evidence

Use for observable behavior changes or when asked to show that a feature works.
If the change has no observable demo, report the relevant tests and results instead.

## Choose a mode

- **evidence**: Capture the smallest real scenario that demonstrates the change. Use existing tools first, then deliver the result.
- **evidence setup**: Check every capability by default, including optional tools. Do not ask the user to choose a recording mode.

## Evidence setup

Run checks on the actual recording target, including a specified container, WSL distribution or CI runner.
If unreachable, report every capability as unknown in one table. Give the reason and omit commands. Never substitute the host.

   ```sh
   uname -sm
   case "$(uname -s)" in
     Darwin) sw_vers -productVersion ;;
     Linux)
       release=/etc/os-release
       [ -r "$release" ] || release=/usr/lib/os-release
       grep -E '^(ID|VERSION_ID|PRETTY_NAME)=' "$release" || echo "Unknown Linux distribution" ;;
   esac
   ```

On Linux, check `uname -r` for WSL and inspect the target's graphical session.
Follow workplace policy. Inspect project scripts, lockfiles, configuration and installed local tools before checking PATH with `command -v`.
Use read-only version and help checks. Avoid package fetches, cache refreshes, launches, recordings, uploads and system or project changes.

### Check every capability

- Check PNG screenshots and desktop video separately. Inspect system recorder options, such as `screencapture -h` on macOS.
  Report capture permissions separately. Mark desktop capture unavailable when there is no accessible desktop.
- Prefer installed project automation such as Puppeteer or Playwright. Otherwise check for an independent CLI such as `playwright-cli`.
  Never add Playwright to project dependencies. Skip duplicate providers when one covers the capability.
- Check the browser executable and version or revision against the selected tool's supported channels or required revision.
  Report unknown compatibility or unchecked launch separately. A cache directory alone proves neither.
- Check `asciinema` for terminal casts, `agg` for the default GIF preview and `ffmpeg` for optional MP4 encoding.
- Check `gh --version` and `gh pr comment --help` for the native `--attach` flag. Report flag support separately from posting access.

### Report one installation plan

Name the target, OS, release, architecture and installation destinations. Return one table with these columns.

| Tool | Official source | Exact install command |
| --- | --- | --- |
| ✅ **macOS screen capture**<br>PNG screenshots | | |
| ✅ **Chrome** 159.0.8154.112<br>Browser | | |
| ❌ **agg**<br>GIF rendering · optional | [Homebrew](https://formulae.brew.sh/formula/agg) | `brew install agg` |

These rows show layout only. Use actual tools, versions, statuses and commands from the target.
In the first cell, put the status icon, bold tool name and known version on the first line.
Put the capability below, in the same cell. Use `<br>` when the renderer supports it.
If it does not, use a short inline subtitle after `·`; never split a tool and its subtitle into two rows.

List ✅ installed tools first, then ❌ confirmed missing tools. Label optional capabilities even when missing.
Keep the table for tools and actionable installs. After it, report screen recording permission, browser launch and GitHub posting access as separate short paragraphs, not table rows. Include each when relevant, with its verified, untested or blocked status and any necessary manual action. Report other unknown or unavailable capabilities below the table too. Installed tools alone do not establish readiness.
Start each of the three paragraphs with a status icon and a bold check name:
✅ verified, ❌ blocked or failed, ❓ not checked. For example, `❓ **Browser launch**: Not tested.`
Leave commands blank for installed tools.

For each actionable gap, link one official source and give one copyable command for this target in execution order.
Verify the package source against upstream and confirm release and architecture support before offering a command.

- On macOS with Homebrew, check the [core catalog](https://formulae.brew.sh/) and formula source.
  Homebrew's `playwright-cli` packages [Microsoft's @playwright/cli](https://github.com/microsoft/playwright-cli). Avoid unscoped npm `playwright-cli`.
- On Linux or WSL, check official distribution packages and documentation for the detected release, such as [Ubuntu packages](https://packages.ubuntu.com/).
  An existing Homebrew installation with a supported bottle also works.
- Otherwise use a policy-approved official upstream release pinned to an exact version. Never install a package manager or switch providers silently.
- Only if a browser download is necessary, list it separately with its source, destination and exact command.
  If the need or source remains uncertain, mark it unknown and omit the command.

The table is the entire plan. Wait for explicit approval before making changes.
“Install all” authorizes exactly the listed actionable commands, including optional tools and any listed browser download.
Run approved commands once without reconfirming. Exclude unresolved gaps and alternatives. Seek fresh approval for any change to the plan.
For manual installation, direct the user to run the same table commands in order and rerun `evidence setup`.
After installation, or when tools are already installed, repeat the target checks and offer to verify readiness in this same setup session.

### Verify readiness

Offer one concise, scoped plan for the relevant checks that are still open. Say what will run, what needs the user's click, and what will not be published. If the user agrees, run those checks now. Do not repeat checks already confirmed for the same recorder, browser and repository.

- **Screen recording:** On macOS, if access is blocked, guide the user to System Settings → Privacy & Security → Screen & System Audio Recording and identify the app that actually launches the recorder. Let the user grant access and restart that app if macOS requires it. Retry a harmless local capture of a test window, not the user's desktop or other apps. On a headless target, mark desktop capture unavailable unless a suitable session exists.
- **Browser launch:** Run a smoke test with the selected automation tool and installed browser in an isolated profile. Open a blank or synthetic local page, verify it loads, then close it. Do not use the user's personal browser profile or logins. If another browser download is needed, show it in the install plan and ask before downloading.
- **GitHub posting access:** Check authentication and permissions for the intended repository without posting. Native PNG, GIF and MP4 attachments were verified on GitHub.com in [dotfiles PR #9](https://github.com/alexander-litvinovich/dotfiles/pull/9), including the `gh pr comment --attach` path. Do not repeat a test upload or report format support as untested during setup. If this environment lacks `--attach`, report that CLI limitation. If the repository is unknown, leave only the repository-specific permission check pending.

Report readiness for this target and one next action per remaining blocker. Keep the three status paragraphs below the table. Passing setup does not authorize later uploads or comments.

## Capture

Use the repository's documented launch and test commands. Run the changed build with synthetic or approved test data in an isolated session when possible. Choose the smallest set of artifacts that covers the change:

- **Visual change**: Capture the relevant state as PNG.
- **Web interaction**: Use the existing browser automation to capture the real action and outcome. Use headless recording when it covers the scenario; do not install Playwright or a browser simply because this skill was selected.
- **Desktop interaction**: Capture the running app with an available recorder. If an OS dialog is part of the change, capture that area too. Say what was simulated or skipped.
- **CLI or TUI**: Use `asciinema rec demo.cast` in a PTY, run the real scenario, then exit. Verify the cast with `asciinema play demo.cast`. Keep the raw cast locally and render `demo.gif` beside it with `agg --theme github-dark --idle-time-limit 2 demo.cast demo.gif`. Use a plain, readable terminal with ANSI colors; no CRT effects, overlays, or mock window frames. Open and inspect the rendered GIF, then share that playable artifact, not the cast alone. An existing encoder may produce MP4 instead when a GIF is impractically large. If no approved renderer is available or rendering fails, report the blocker and exact rendering command, and include a PNG of the verified result when possible. Do not silently install tooling or present the raw cast as the only finished evidence. If a cast cannot be recorded, report the actual command, outcome, and limitation.

Keep recordings short: initial state, action, result. Inspect the artifact before sharing it. Exclude credentials, personal or customer data, unrelated windows, and unrelated terminal history. Do not claim that a staged, mocked, or unrecorded step was verified.

Before ending a capture turn, list the current demo artifacts with their file paths, scenario, and tested branch or revision when known. Keep them outside the Git diff in a task-specific location that a later PR turn on the same machine can read. If both a screenshot and a video were captured for the same demo, keep both available. Mark superseded captures so a later turn does not pick an earlier demo by mistake.

## Deliver

Use the intended PR for the tested branch and repository. Verify the PR, audience, and permissions before attaching anything. Follow repository conventions. Do not create a PR just to attach evidence unless requested. Do not commit generated media.

For an authorized PR, use the latest relevant set from this task, including both screenshots and playable video when available. Check that the artifacts still represent the final behavior; recapture only what is stale or missing. A thread preview or local path is not a PR attachment. Inspect the recording, then attach a playable WebM or MP4 as captured. Do not transcode solely to upload to GitHub.

For an authorized GitHub PR comment, prefer native attachments. Check `gh pr comment --help` for `--attach`. For example:

```sh
gh pr comment "$pr_url" --body-file "$body_file" --attach "$screenshot" --attach "$video"
```

Pass one `--attach` per selected artifact. Include the scenario, expected and actual outcome, and any limits. Use PNG for stills and WebM, MP4, or GIF for playback. Keep the raw cast local; deliver the playable preview. If CLI attachment is unavailable, use GitHub's authenticated attachment UI when permitted. Otherwise use a repository-approved artifact link the PR audience can open. Do not upload work recordings to a public or unrelated service.

Read back the published comment and verify that it references all selected artifacts with reviewer-accessible URLs. Return the comment link. Avoid duplicate comments on retries; check the PR before retrying an uncertain upload. If no PR or posting approval is available, deliver through the authorized channel or say exactly what remains to attach. Never say evidence is in the PR if it is only on disk.
