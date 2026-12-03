# pi-remote-automation

A local and SSH task monitoring extension for Pi: set reminders, poll for conditions, manage background jobs, and get notified right in your current session when something matches.

English | [简体中文](README.zh-CN.md)

[Quickstart](#quickstart) · [Everyday prompts](#everyday-prompts) · [SSH setup](#ssh-setup) · [Monitoring and controls](#monitoring-and-controls) · [Tools](#tools) · [Sessions and boundaries](#sessions-and-boundaries)

Stop switching back to a terminal every few minutes just to check whether a run has finished. Once installed, you can handle all of this without leaving your Pi session:

- **Reminders and condition watches** — set one-off or recurring reminders, or run periodic JSON probes and get pinged when a file appears or a condition matches.
- **Managed background jobs** — start, attach to, inspect, and check recent output of jobs locally or over SSH; managed jobs can keep running even after Pi exits.
- **Compact status widget and full inspector** — the Activity widget below the editor summarizes active and unread sources, while `/remote activity` shows check times, observations, and response history.
- **Optional dedicated response model** — by default, updates wait until the main assistant is idle; or pick a separate model with `/remote model` to reply right away without interrupting your main conversation.

Here is a 10-second reminder running in a local Pi session, showing the Monitor processing markers in chat and the Activity widget below the editor:

![A local Pi session with a 10-second reminder](docs/assets/remote-automation-local.png)

## Quickstart

You need **Node.js 22+**, **Pi** with package support, and **Git** (Windows, Linux, or macOS). Install the package from your terminal:

```bash
pi install git:github.com/klay7w/pi-remote-automation
```

Restart Pi, or run `/reload` in an existing session. Installation writes to your personal settings by default; add `-l` to install into project settings instead (Pi only loads project packages once the project is trusted). Use `pi list` to see installed packages and `pi remove <source>` to uninstall one.

<details>
<summary>Install from a local checkout (for source development)</summary>

Clone the repository, then run `pi install "/absolute/path/to/pi-remote-automation"` with the checkout's absolute path. Pi loads the package directly from that directory.

</details>

<details>
<summary>Ask a coding agent to install and configure it</summary>

Replace the placeholders and send either prompt to your coding agent.

Local:

```text
Install this Pi plugin: <repository URL or local directory>.
Set it up for local use in <project directory>, check that it loads,
and show me how to create a reminder for 10 seconds from now.
```

SSH:

```text
Install this Pi plugin: <repository URL or local directory>.
Configure automation over <SSH alias> in <absolute project path>;
the target OS is <Windows/Linux/macOS>. Check the connection, deploy the
runner, and give me a ready-to-use Pi launch command.
```

</details>

Start Pi in your project directory:

```bash
# POSIX
cd /path/to/project
pi
```

```powershell
# Windows PowerShell
cd C:/work/project
pi
```

Automation defaults to your local machine and Pi's current directory. To point at another local folder, start Pi with `pi --automation-target local --automation-cwd <absolute-project-path>`.

Inside Pi, run `/remote resume` (new and restored sessions always start paused so nothing runs checks behind your back), then send this prompt:

> Use remote_schedule to remind me to check this project in 10 seconds.

Keep the session running — about 10 seconds later, Pi will deliver the reminder. Run `/remote activity` to inspect the activity record.

## Everyday prompts

You don't need to memorize tool arguments — just tell Pi what you want in plain language:

- "Check every 30 seconds whether `result.json` has appeared, and notify me once when it does."
- "Remind me to check back on this project in 10 seconds."
- "Start the background job I specify, then let me check its status and recent output."

> File checks work by running a custom JSON probe on the selected target. Probes and background jobs run with the target user's permissions, so review any command Pi proposes before approving it.

## SSH setup

To monitor a remote server or another machine, install an OpenSSH client locally and **Node.js 22+** on the target. Configure an SSH alias with non-interactive authentication (such as SSH keys) and a verified host key in `known_hosts`.

Launch Pi with the SSH alias, an absolute working directory on the target, and the target platform:

```bash
# POSIX target (sh login)
pi --automation-target ssh:lab --automation-cwd /srv/project --automation-platform posix
```

```powershell
# Windows target (PowerShell login)
pi --automation-target ssh:lab --automation-cwd C:/work/project --automation-platform win32
```

Inside Pi, run three commands in order:

1. `/remote doctor` — inspect the target environment, Node version, and available shells.
2. `/remote deploy-runner` — explicitly copy the bundled runner to the SSH user's state directory (nothing is uploaded silently).
3. `/remote resume` — start monitoring.

These flags only scope the automation tools: with `--automation-target ssh:lab`, automation commands run on `lab`.

<details>
<summary>Using Pi's legacy --ssh example extension</summary>

Pi ships a separate official SSH example extension that also redirects normal Pi tools and requires `bash` on the target. Replace the path with the actual path to Pi's `examples/extensions/ssh.ts`, then run:

```bash
pi install "/absolute/path/to/pi-coding-agent/examples/extensions/ssh.ts"
pi --ssh lab:/srv/project
```

Choose either legacy `--ssh` or the `--automation-*` flags when starting Pi — don't mix both. Legacy SSH defaults to tmux jobs on POSIX targets and requires tmux for those jobs. Managed jobs still require Node.js 22+ on the target and an explicit `/remote deploy-runner` in Pi.

</details>

## Monitoring and controls

While tasks are being watched, the **Activity widget** appears below the editor and shows up to three active or unread sources so it stays compact. Confirmed cancelled sources drop to the bottom; within each group, sources are ordered by latest change (or observation time if nothing has changed yet). Sources with errors still stand out with attention styling. Open `/remote activity` for the full list, check times, observations, and notification submission status.

No need to remember every subcommand: type a space after `/remote` to see completions, or a space after `/remote activity` for `hide`, `show`, and `clear`.

| Command | Action |
| --- | --- |
| `/remote` or `/remote menu` | Open the Remote menu. Select Activity to view updates, toggle the widget, or mark updates as read. Press `Esc` in the Activity submenu to go back to the Remote menu. |
| `/remote activity` | Open the Activity inspector. Press `r` to view Monitor response records. |
| `/remote model` | Choose the model for `replyVia: "selected"` and notifications that omit `replyVia`. Pick **Follow main model** to restore the default. |
| `/remote status` | Open the Activity overview. |
| `/remote jobs`, `/remote watches`, `/remote schedules` | Open Activity filtered to a single source type. |
| `/remote activity hide` / `/remote activity show` | Hide the Activity widget for this session, or restore automatic visibility. |
| `/remote activity clear` | Mark all Activity updates as viewed while keeping registrations and history. |
| `/remote doctor` | Check target capabilities. |
| `/remote deploy-runner` | Deploy the managed runner to the SSH target's user state directory. |
| `/remote pause` / `/remote resume` | Pause or resume checks and notification delivery. |
| `/remote clear` | Forget this session's monitoring registrations and clear Activity history. |

Pausing monitoring never stops running background jobs. If a watch hits three consecutive probe errors, it disables itself to avoid spamming failures — recreate that watch whenever you're ready to retry.

### Using a dedicated response model

By default, monitoring waits until your main assistant is idle, then sends it a follow-up. If your main assistant is busy working on code and you don't want to interrupt that turn — or you'd rather have a faster, cheaper model report events — you can pick a dedicated model for monitor replies.

Run `/remote model` and choose a `provider/model` entry. If you configured a model scope in Pi, those models show up first; select `Show all available models` to browse the full list. Your choice is saved for the current session, and picking `Follow main model` switches back to the default.

When creating a watch or schedule, starting a job, or attaching to a job for the first time, use `replyVia` to control who handles its notifications:

- `replyVia: "main"` — wait for the main assistant to become idle and hand the notification to it.
- `replyVia: "selected"` — send the notification to the model currently selected in `/remote model`. If no separate model is selected, it waits for the main assistant to become idle and includes a note explaining how to choose one.
- Omit `replyVia` — follow the session's `/remote model` setting.

If you only want a watch or schedule to record updates in Activity without waking any model, set `delivery: "activity"`.

A dedicated response model sees only the event details — no tools and no chat history — so it can reply immediately even while the main assistant is busy. Its reply displays the model name, renders as Markdown in chat and Monitor response details, and does not start a main assistant turn. If a request to the selected model fails, monitoring pauses and keeps the pending events for retry rather than silently falling back to the main assistant. Fix the credentials or choose another model, then run `/remote resume` to retry.

### Monitor response records

Inspect any notification alongside the assistant reply it triggered:

![Pi Monitor response detail with the associated notification and assistant text](docs/assets/remote-automation-response.png)

Inside `/remote activity`, press `r` to browse response records for the current conversation branch, newest first. Use `↑`/`↓` to pick a record, `Enter` to open its details, and `Esc` to step back out (detail → record list → Activity → chat). The inspector shows a snapshot taken when you opened Activity — reopen it to see newer records.

In Follow main model mode, each record bundles the notification, event timestamps, and stored assistant text linked by explicit message IDs. Keep in mind that a record tracks **how the assistant processed the notification**, not whether a remote task actually succeeded — use `remote_job` to check real job status.

| Response status | Meaning |
| --- | --- |
| `response ended` | The assistant finished processing the notification. |
| `interrupted` | Processing stopped early. |
| `user handover / source uncertain` | User input or another message made the response's source uncertain. |
| `incomplete / unknown` | The record lacks an end marker. |

Chat displays Monitor processing markers around associated responses, and stored assistant messages with a known association show a `Monitor-triggered response` label when rendered.

### Mark as read vs. clear everything

These two commands look similar, but they do very different things:

- **Just clear unread badges:** use `/remote activity clear`. Updates are marked as viewed while your watches, schedules, jobs, and history remain intact.
- **Wipe this session's monitoring state:** use `/remote clear` (tool equivalent: `remote_control` with `action: "clear"`). This removes all watches, schedules, job monitoring registrations, unsubmitted events, and Activity history for the session, saves an empty state, pauses monitoring, and hides older Monitor response records in the inspector. Create new registrations to start monitoring again.

`/remote clear` **never** kills running jobs, deletes target files, or erases chat text. One thing to note: it also clears local job ownership records, so jobs attached again afterward are observe-only.

## Tools

| Tool | Purpose |
| --- | --- |
| `remote_watch` | Run a custom JSON probe and watch for a matching state. |
| `remote_schedule` | Send a one-off or recurring reminder, or run scheduled checks. |
| `remote_job` | Start or attach to a background job, inspect status or output, or cancel an owned job. |
| `remote_control` | Check target capabilities and control monitoring, deployment, and cleanup. |

## Sessions and boundaries

A few practical details worth knowing up front:

- **Session lifetime vs. background jobs:** watches and schedules need a running Pi session to keep firing. Managed background jobs can continue running after Pi exits, and checking job output returns a bounded tail of recent output.
- **Restored sessions start paused:** set `persist: true` when creating a watch or schedule to restore its configuration in the same session and target. Restored monitoring always starts paused — run `/remote resume` to continue checks from the current time.
- **Notification statuses:** `Follow-up requested` means the request was submitted to Pi; `Model responded` means your selected event response model replied. Open Monitor response records to read the associated reply. If submission fails, inspect `/remote activity` and run `/remote resume` to retry.
- **Session data and credentials:** the session stores Activity history, pending events, and tool arguments (`persist` only controls whether watch and schedule configs are saved). Use credentials already configured on the target rather than putting secrets in prompts, and review session contents before sharing them.

## License

[MIT](LICENSE)
