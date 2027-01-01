# Sidekick

English · [简体中文](README.zh-CN.md) · [Polski](README.pl.md) · [Español](README.es.md)

**Your personal AI workspace for macOS and Linux.**

Sidekick brings AI chat, agents, notes, project files, and a terminal into one workspace. It runs on your computer and opens in your browser.

**Free to use** · Bring your own models · No Sidekick cloud account required

[Download Sidekick](#download) · [Getting started](#getting-started) · [Features](#features) · [Sandbox and approval modes](#sandbox-and-approval-modes) · [FAQ](#faq) · [Feedback](#feedback)

Connect a model provider or a local model server to get started. Your conversations and notes are stored locally by default. External providers may charge for usage.

## Example prompts

**Research a decision**

> Compare these three proposals. Which assumptions do they share? Where do the numbers disagree? Cite the source of each figure and list what we still need to ask.

**Write from your notes**

> Turn my field notes into a short article. Keep my opening paragraph, use the examples in my notes, and flag any claim that needs a source.

**Get to know a codebase**

> Trace what happens when a user clicks Save. Show me the relevant files, where the data ends up, and the tests that cover it. Don't edit anything.

**Keep up with a project**

> Every Friday at 4 pm, review this week's changes in the project. Summarize what's ready, what's blocked, and what needs a decision. Notify me when the report is ready.

For the last example, ask Home to set up a schedule and confirm the next run in **Triggers**. Sidekick needs to be running when the task is due.

## Features

### Start in Home, focus in Work

Use **Home** for everyday questions, planning, and coordinating assignments. Choose a specialist with `@` and give it a goal and a workspace. The assignment runs in a separate Work session. Its final answer comes back to Home, and you can open the session to see the details.

You can also start **Work** directly with a role of your choice. Attach a local folder when the task needs one. In a workspace, `@` lets you pick project files. Inspect changes, open a terminal, and follow tool activity alongside the conversation.

### Choose a model for each role

Connect providers such as OpenAI, Anthropic, Google Gemini, or OpenRouter, or use a local model through Ollama. You can also configure compatible API endpoints.

Give each agent its own model, instructions, skills, and tools. For example, a writer might work from your notes while a reviewer checks claims against sources. In Work, a lead agent can delegate an independent check to another role when you enable delegation. **Usage** lets you compare token counts and estimated costs by model or session.

### Keep useful context and reuse good work

Search previous conversations, attach files, and organize Markdown notes into collections with tags. Reference the note you need in a new conversation without pasting the whole discussion. Private collections stay out of the agent's Notes tool.

| When you want to… | Use |
| --- | --- |
| Reuse a prompt and edit it before sending | **Commands** — type `/` to choose one |
| Teach an agent a procedure, such as your review checklist | **Skills** — select one with `$` or enable it for a role |
| React to a tool or agent event | **Hooks** — for example, notify you when a run fails |
| Give a role access to an external service | **MCP** — connect the service and select which tools the role can use |

### Schedule work and follow the results

**Triggers** can run once, repeat on a schedule, or respond to an authenticated request from another service. Choose an agent, describe the task, and specify when you want to be notified. Open the resulting session for the full report.

Check notifications inside Sidekick or configure delivery through Telegram, email, Discord, Slack, or a webhook.

### Voice, web, and media

You can also dictate a prompt using local speech recognition after downloading a language pack. Web search and media generation are available with the appropriate tools and models configured.

## Sandbox and approval modes

**The sandbox limits what a tool can access. The approval mode decides when the agent asks you first.** Approving a command doesn't give it access to a folder outside its sandbox. Likewise, asking an agent not to edit files doesn't revoke write access.

### Filesystem allowlists

Choose the tools each role can use in **Agents → Tools**. By default, sandboxed commands can write to the workspace and system temporary directories. They don't get read access to your entire home directory.

For recurring needs, add absolute paths under your home directory in **Settings → Sandbox → Filesystem access**:

- **Additional readable paths** grants read access, for example to a reference document.
- **Additional writable paths** grants both read and write access, for example to a folder for exported reports. You can't add your entire home directory here.

Directory grants cover their contents. **Write access takes precedence**: listing a file as readable won't protect it if its parent folder is already writable. This page also shows the `sandbox_readable_paths` and `sandbox_writable_paths` presets from `config.yaml`. To change those presets, edit the file and restart Sidekick.

For a one-off task, the agent can request temporary access with `request_permissions`. If it only needs to compare a project file with one document in Downloads, approve read access to that document rather than adding the whole folder to the allowlist.

### Network and command rules

- **Settings → Sandbox → Network access** lets you allow sandboxed shell commands to go online or require permission. JavaScript and TypeScript scripts run through `code_exec`, which has its own network switch, off by default even in Full Access.
- **Settings → Tools Settings → shell** has separate command rules. Adding `pwd` to **Always allow commands** skips its usual confirmation in Restricted. It doesn't override blocked commands or grant file or network access.
- **Inherited environment variables** limits which host variables a sandboxed shell and `code_exec` inherit. An empty list means **no allowlist filtering**, not an empty environment. **Use login shell** also disables this filter for both tools.

### Choose when to approve actions

**Home** always uses **Trusted**. In **Work**, select a mode next to the message input. New Work sessions default to **Supervised**. Change that default in **Settings → General → New Session Approval Mode**.

| Mode | File operations | Agent shell commands | `code_exec` scripts |
| --- | --- | --- | --- |
| **Restricted** | Review ordinary reads and edits, even in the workspace. | Sandboxed. Asks first unless an **Always allow** rule applies. | Always asks. |
| **Supervised** | Workspace reads and edits run automatically. Writes to linked Skill folders still require approval. | Sandboxed. Routine commands run automatically. | Asks by default. You can change this in **Settings → Tools Settings**. |
| **Trusted** | Reads and edits run automatically within granted permissions. Extra paths need approval. | Sandboxed. Routine commands run automatically. | Runs automatically inside the sandbox. |
| **Full Access** | File tools can reach beyond the workspace, subject to tool and OS limits. | Interactive commands run **outside the shell sandbox**, with network access. | Still sandboxed. No routine approval prompt. |

**Trusted keeps the sandbox on.** If just one command needs to run outside it, you can review a one-time request where supported. That exception doesn't change the session mode or apply to `code_exec`. Shell **Always confirm** rules and explicit MCP approvals still apply in every mode.

These settings govern the agent's tools, not commands you type in the terminal. Shell commands run by a Hook Agent stay sandboxed. Don't assume external MCP servers or command Hooks inherit the agent's sandbox.

## Download

Download the latest version from the table below. For older versions, see [Releases](https://github.com/gihnius/sidekick/releases). Use `uname -m` in Terminal if you're unsure which file to choose. Ignore GitHub's **Source code** archives; they do not contain the app.

| System | Processor | Download |
| --- | --- | --- |
| macOS | Apple silicon (`arm64`) | [`sidekick-darwin-arm64.dmg`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-darwin-arm64.dmg) |
| macOS | Intel (`x86_64`) | [`sidekick-darwin-x64.dmg`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-darwin-x64.dmg) |
| Linux | Intel/AMD (`x86_64`) | [`sidekick-linux-x64`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-linux-x64) |
| Linux | ARM64 (`aarch64`) | [`sidekick-linux-arm64`](https://github.com/gihnius/sidekick/releases/latest/download/sidekick-linux-arm64) |

To verify a download, compare its hash with the matching entry in [`checksums.txt`](https://github.com/gihnius/sidekick/releases/latest/download/checksums.txt) from the same release. Run `shasum -a 256 FILE` on macOS or `sha256sum FILE` on Linux, replacing `FILE` with the filename.

## Install

**macOS** — Open the DMG, copy `Sidekick.app` to `~/Applications` (create the folder if needed), eject the image and open the copy. Sidekick has no Apple Developer ID signature or notarization. If macOS blocks it, verify the download first. If you trust it, follow [Apple's Open Anyway instructions](https://support.apple.com/en-us/102445) in **System Settings → Privacy & Security**. You may need to approve a later version again.

If you previously ran a standalone Mac executable, quit it and install the app from the DMG once. Future updates work from inside the app.

**Linux desktop (Debian, Ubuntu)** — Download [`install-desktop.sh`](https://github.com/gihnius/sidekick/releases/latest/download/install-desktop.sh) alongside your Linux binary from the same release. Keep the original names. In that directory, run:

```sh
sh install-desktop.sh
```

This installs or replaces `~/.local/bin/sidekick` and adds a Sidekick icon to your applications menu. No `sudo` needed. To run without installing, use `chmod +x sidekick-linux-x64` then `./sidekick-linux-x64` (replace `x64` with `arm64` on ARM).

## Getting started

1. Open Sidekick. If no tab appears, visit [localhost:1897](http://localhost:1897) or use **Open in browser** in the tray menu. Create your local admin account and confirm the port.
2. In **Settings → LLM Providers**, enable a provider and sign in, enter your API key, or configure a local endpoint. Find a chat model and mark it as a favorite.
3. In **Agents**, create or select a role. Assign the model under **About** and review the role's **Tools**. Marking a model as a favorite doesn't assign it to an agent.
4. Start a **Work** session with that role. You can chat without a folder. To try file tools, add a test folder in **Workspaces**, select it for the session, and choose **Restricted** for more frequent approval prompts.

Try: “What files are here? Give me a one-line summary of each without changing anything.”

## Privacy and backups

Sidekick stores conversations, notes, and settings locally by default in `~/.local/share/sidekick/`. When you use an external model or tool, it may receive prompts, file contents, or other context needed for the task. Review the services you connect before working with sensitive material.

Before upgrading, pause agent activity and export your data under **Settings → System → Data Management**. The archive is **not encrypted**. Keep it private and back up project files and the default working folder separately.

## Updates

Sidekick checks for updates every 48 hours while running and sends one in-app notification per new version. To check sooner, choose **Check Update** in the tray menu or **Settings → About → Check for Updates**.

In **Settings → About**, choose **Update Now** to start the download. Sidekick verifies the download, replaces the app in a writable location, and restarts automatically when idle. If the download fails, choose **Retry Update**. After the restart, save your work and choose **Refresh now** to load the new interface.

If a session, terminal, or background hook is still active, Sidekick installs the update without restarting. Wait for the work to finish, choose **Quit** from the tray menu, and reopen Sidekick. Closing the browser tab alone doesn't quit the app.

The restart reminder stays visible when you switch pages. You can dismiss it with **Later**. Sidekick still checks for new versions, but you must restart before installing another update.

**Linux without a tray icon:** If you launched Sidekick from the applications menu, open System Monitor, select your `sidekick` process, and choose **End Process** (`SIGTERM`), not **Kill Process**. Wait for the process to exit, then reopen Sidekick from the applications menu. If you started it in a terminal, press `Ctrl+C` there instead, then run the same command again.

## FAQ

**Is Sidekick free?**

Yes. Sidekick is currently free to download and use. There's no Sidekick subscription. API credits aren't included, and external providers may charge for usage.

**Why do I need an account if there's no cloud sign-up?**

The account you create during setup protects your local installation. It's separate from any account you use to access an AI provider.

**Do I need an API key? Can I work offline?**

It depends on your model. Some providers support sign-in instead of an API key. With a local server such as Ollama and a model already downloaded, you can chat without a cloud API. Web search and remote services still need a connection. Sidekick also checks GitHub for updates and may download Bun for script execution.

**Is Sidekick open source?**

No. We distribute the compiled application. This repository hosts the public guides, downloads, and issue tracker.

## Feedback

[Report a problem](https://github.com/gihnius/sidekick/issues) with your Sidekick version, OS, processor and steps to reproduce. Leave out keys, personal conversations and private files.

Third-party licenses are included in [`THIRD-PARTY-NOTICES.txt`](https://github.com/gihnius/sidekick/releases/latest/download/THIRD-PARTY-NOTICES.txt) in each release.
