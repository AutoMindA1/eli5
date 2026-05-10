# Claude — Out-of-the-Box, Maxed-Out Setup

A single-page runbook. ~10 minutes. No settings to tune, no permissions to
allowlist, no PWAs, no workarounds. Just the products Anthropic ships, signed
into one Max account, in the right order.

---

## Mac (do these in order)

1. **Install the Claude Code CLI**
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```

2. **Authenticate once**
   ```bash
   claude
   ```
   A browser tab opens. Log in with your Max account. Token is saved in
   `~/.claude/`. Every other Claude product on this Mac will piggyback on it.

3. **Install the VS Code extension**
   - Open VS Code → Extensions panel → search **"Claude Code"** (publisher:
     Anthropic) → Install → reload the window.
   - The extension picks up the CLI auth automatically.

4. **Install the Claude desktop app** (consumer chat, separate from Code)
   - Download from <https://claude.ai/download> → install → sign in with the
     same Max account.
   - Pin both **Claude** and **VS Code** to the Dock.

5. **Drop a `CLAUDE.md` in each repo you actively work in** *(highest-leverage
   habit; one file, every future session benefits)*

   Template — copy, fill in, commit at repo root:

   ```markdown
   # <project name>

   **Stack:** <e.g., Python 3.12, Django 5, Postgres>
   **Run tests:** `<command>`
   **Build:** `<command>`
   **Deploy:** `<command or "n/a">`
   **Do not touch:** `<paths or systems Claude should never modify>`
   ```

---

## iPhone

1. App Store → **Claude by Anthropic** → install → sign in with the same Max
   account. That's the entire phone setup.

> Heads up: the iOS app is consumer chat only. Claude Code (cloud sessions, PR
> review, branch work) is not available on iPhone today. Coding stays at the
> Mac.

---

## Web

Nothing to install. Both work in any browser when signed into your Max
account:

- <https://claude.ai> — chat, Projects, Artifacts.
- <https://claude.ai/code> — Claude Code cloud sessions (long-running tasks
  that don't need your laptop awake).

---

## What you now have

- **Mac**: VS Code extension + CLI + Claude Code on web + Claude desktop app
  hotkey — four leverage points, one account, zero config.
- **iPhone**: Claude App for anything mobile (chat, writing, Projects).
- **Web**: same account, every surface, anywhere.

## Verify

- Run `claude --version` in Terminal.
- In VS Code, open the Claude panel — it should show you signed in.
- On iPhone, open Claude App — your recent chats from the Mac/web should be
  there.
- On <https://claude.ai/code>, your repos and any cloud sessions should be
  listed.
