# CLAD → Devin Desktop Setup (skill)

A self-contained **Cascade / Devin Desktop skill** that onboards CLAD for you. Instead of running a
shell installer, you hand this skill to Devin Desktop and it **asks you a few questions and
auto-configures everything**:

1. Detects your OS (Windows vs macOS/Linux) and your Lens Studio project root.
2. Clones the `spectacles-clad-devin` skill pack into `~/.clad/`.
3. Copies the `.agents/` skills into your Lens Studio project.
4. Bridges the project's `.mcp.json` `lens-studio` server into the global Cascade config
   (`~/.codeium/windsurf/mcp_config.json`), backing up your existing config first.
5. Tells you the final manual steps (restart Devin Desktop, verify the MCP, enable Auto-Run).

The skill itself lives at [`.agents/skills/clad-devin-setup/SKILL.md`](.agents/skills/clad-devin-setup/SKILL.md).

---

## How to use it

Cascade discovers skills in `.agents/skills/` within the workspace and up to the git root, so you
just need the `.agents/` folder somewhere Devin Desktop can see it.

### Option A — drop the skill into your project (recommended)

Copy the `.agents/` folder from this repo into your **Lens Studio project root**:

**Windows (PowerShell):**
```powershell
Copy-Item -Recurse -Force "<path-to-this-repo>\.agents" "<your-project>\.agents"
```

**macOS / Linux (bash/zsh):**
```bash
cp -R "<path-to-this-repo>/.agents" "<your-project>/.agents"
```

Then open your Lens Studio project folder in Devin Desktop (**File > Open Folder**) and ask:

> @clad-devin-setup set up CLAD for this project

Devin will ask you to confirm the project path and Lens Studio readiness, then do the rest.

### Option B — open this folder directly

Open this repo as the workspace in Devin Desktop and run `@clad-devin-setup`. It will ask you for
your Lens Studio project path and configure that project.

---

## Before you run

In Lens Studio, so the MCP bridge can complete:

1. Open your SPECS-ready Lens Studio project.
2. **Save it to disk** (`File > Save As`) — this is what lets Lens Studio write `.mcp.json`.
3. Enable the plugins (Preferences > Plugins): **AiAssistantV2, Agents-Docs, Core-ChatTools**.
4. Start the MCP server: **AI Assistant > MCP > Configure Server > Start Server**.

If `.mcp.json` isn't there yet, the skill still installs the skills and tells you to start the
server and re-invoke it to finish the MCP bridge. **Safe to re-run anytime.**

---

## After you run

1. **Fully restart Devin Desktop** (Cascade reads `mcp_config.json` only at startup).
2. In Cascade, open the **MCPs** menu and confirm `lens-studio` is connected.
3. Enable **Auto-Run (Turbo)** and allow the `lens-studio` tools.
4. Build: `@lens-studio-router build me a SPECS lens that ...`

---

## Requirements

- `git` on PATH.
- Devin Desktop (Cascade).
- A saved Lens Studio project with the MCP server started.

## License

Apache-2.0.
