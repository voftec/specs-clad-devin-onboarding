---
name: clad-devin-setup
description: One-shot onboarding for connecting Devin Desktop (Cascade) to Lens Studio and installing the CLAD skill pack. Invoke when the user asks to "set up CLAD", "connect Lens Studio to Devin", "install the CLAD skills", "set up Devin Desktop for SPECS", or wants to start building a SPECS Lens but hasn't wired up the lens-studio MCP yet. Auto-detects the OS, asks the user a short series of questions, then installs the skill pack, copies .agents/ into the project, and bridges the Lens Studio MCP into the global Cascade config.
---

# CLAD → Devin Desktop Setup

You are configuring **Devin Desktop (Cascade)** so it can build SPECS Lenses in Lens Studio.
Your job is to walk the user through setup **interactively**, asking short questions, and then
perform every step yourself using your tools. Be friendly and concise. Confirm before anything
destructive, and report `[OK] / [WARN] / [FAIL]` style status as you go.

The end state you are driving toward:
1. The `spectacles-clad-devin` skill pack is installed into the user's Lens Studio project at
   `<project>/.agents/skills/`.
2. The Lens Studio `lens-studio` MCP server (from the project's `.mcp.json`) is bridged into the
   **global** Cascade config (`~/.codeium/windsurf/mcp_config.json`).
3. The user knows to fully restart Devin Desktop, verify the MCP, and start building.

---

## Step 0 — Detect the environment (no questions yet)

Silently gather facts first, then ask only what you still need:

- **OS**: detect Windows vs macOS/Linux. On Windows you run PowerShell; on macOS/Linux you run
  bash/zsh. Pick the matching command blocks below.
- **Project root**: default to the current workspace folder. A valid Lens Studio project root
  contains a `*.esproj` file. Check for one.
- **`.mcp.json`**: check whether `<project>/.mcp.json` exists. Lens Studio only writes this once the
  project is saved to disk **and** the MCP server has been started.
- **git**: check that `git` is installed and on PATH.

Resolve `HOME`:
- Windows: `$HOME` / `%USERPROFILE%` (e.g. `C:\Users\<you>`)
- macOS/Linux: `$HOME`

---

## Step 1 — Ask the user (multiple-choice, keep it short)

Present these as questions. Skip any you already know with confidence (e.g. OS, or project path if
the workspace clearly contains one `.esproj`).

1. **Confirm the project folder** — "Is `<detected path>` your Lens Studio project root?"
   (Yes / No → ask them to provide the correct path). It must be the folder that contains the
   `.esproj` and (after saving) the `.mcp.json`.
2. **Lens Studio readiness** — "Have you (a) saved the project to disk, (b) enabled the plugins
   *AiAssistantV2, Agents-Docs, Core-ChatTools*, and (c) started the MCP server via
   *AI Assistant > MCP > Configure Server > Start Server*?"
   - If **no `.mcp.json`** was found in Step 0, tell them this is required for the MCP bridge and
     ask them to do it now, then continue. You can still install the skills without it and bridge
     the MCP on a re-run.
3. **Skill pack source** — default to `https://github.com/voftec/specs-clad-devin.git`. Only ask if
   they want a different repo/branch.

Do **not** proceed to writing files until the project path is confirmed.

---

## Step 2 — Verify prerequisites

Confirm `git` is available. If missing, stop and tell the user to install Git, then re-invoke.

**Windows (PowerShell):**
```powershell
if (-not (Get-Command git -ErrorAction SilentlyContinue)) { Write-Host "[FAIL] git not found" } else { git --version }
```

**macOS/Linux (bash/zsh):**
```bash
command -v git >/dev/null 2>&1 && git --version || echo "[FAIL] git not found"
```

---

## Step 3 — Clone / update the CLAD skill pack into a cache

Cache location: `<HOME>/.clad/specs-clad-devin`. If it already exists, fast-forward pull; otherwise
shallow clone.

**Windows (PowerShell):**
```powershell
$repo  = "https://github.com/voftec/specs-clad-devin.git"
$cache = Join-Path $HOME ".clad\specs-clad-devin"
if (Test-Path (Join-Path $cache ".git")) {
  git -C $cache pull --ff-only
} else {
  New-Item -ItemType Directory -Force -Path (Split-Path $cache) | Out-Null
  git clone --depth 1 $repo $cache
}
```

**macOS/Linux (bash/zsh):**
```bash
REPO="https://github.com/voftec/specs-clad-devin.git"
CACHE="$HOME/.clad/specs-clad-devin"
if [ -d "$CACHE/.git" ]; then
  git -C "$CACHE" pull --ff-only
else
  mkdir -p "$(dirname "$CACHE")"
  git clone --depth 1 "$REPO" "$CACHE"
fi
```

After cloning, confirm `<cache>/.agents/skills` exists. If the pack instead keeps skills at
`<cache>/skills`, treat that as the source folder (copy it under a `.agents/skills` shape). If
neither exists, stop with `[FAIL] skill pack missing skills`.

---

## Step 4 — Copy `.agents/` into the project

Copy the cache's `.agents` folder into the confirmed project root (overwrite/merge), then count the
installed skills.

**Windows (PowerShell):**
```powershell
$project = "<CONFIRMED_PROJECT_PATH>"
Copy-Item -Recurse -Force (Join-Path $cache ".agents") $project
$count = (Get-ChildItem -Path (Join-Path $project ".agents\skills") -Directory).Count
Write-Host "[OK] Installed $count skills into .agents/skills/"
```

**macOS/Linux (bash/zsh):**
```bash
PROJECT="<CONFIRMED_PROJECT_PATH>"
cp -R "$CACHE/.agents" "$PROJECT/.agents"
COUNT=$(find "$PROJECT/.agents/skills" -mindepth 1 -maxdepth 1 -type d | wc -l | tr -d ' ')
echo "[OK] Installed $COUNT skills into .agents/skills/"
```

---

## Step 5 — Bridge the Lens Studio MCP into the global Cascade config

Devin Desktop (Cascade) reads the **global** `~/.codeium/windsurf/mcp_config.json`; it does **not**
auto-read the project `.mcp.json`. You must copy the `lens-studio` server entry across, normalizing
its shape, and **preserve any servers already present**.

Rules for normalizing the entry taken from `<project>/.mcp.json` → `mcpServers["lens-studio"]`:
- If it has `serverUrl` → keep `{ "serverUrl": <value> }`.
- Else if it has `url` → rename to `{ "serverUrl": <value> }` (Cascade wants `serverUrl`).
- Else if it has `command` → copy `command`, plus `args` and `env` if present (stdio launcher).
- Else → `[FAIL]`, the entry is malformed.

Always **back up** an existing global config to `mcp_config.json.bak` before writing.

If `<project>/.mcp.json` does **not** exist yet: skip this step, tell the user the skills are
installed but the MCP is not bridged, and that they should start the Lens Studio MCP server (which
writes `.mcp.json`) and then re-invoke this skill to finish the bridge.

**Windows (PowerShell):**
```powershell
$projMcp   = Join-Path $project ".mcp.json"
$globalDir = Join-Path $HOME ".codeium\windsurf"
$globalCfg = Join-Path $globalDir "mcp_config.json"

if (-not (Test-Path $projMcp)) {
  Write-Host "[WARN] No .mcp.json in project yet — skills installed, MCP not bridged. Start the Lens Studio MCP server and re-run."
} else {
  $proj = Get-Content $projMcp -Raw | ConvertFrom-Json
  $entry = $proj.mcpServers.'lens-studio'
  if (-not $entry -and $proj.mcpServers) { $entry = ($proj.mcpServers.PSObject.Properties | Select-Object -First 1).Value }
  if (-not $entry) { throw "[FAIL] No MCP server entry in $projMcp" }

  $normalized = [ordered]@{}
  if     ($entry.serverUrl) { $normalized.serverUrl = $entry.serverUrl }
  elseif ($entry.url)       { $normalized.serverUrl = $entry.url }
  elseif ($entry.command)   { $normalized.command = $entry.command; if ($entry.args) { $normalized.args = $entry.args }; if ($entry.env) { $normalized.env = $entry.env } }
  else   { throw "[FAIL] lens-studio entry has neither url/serverUrl nor command." }

  New-Item -ItemType Directory -Force -Path $globalDir | Out-Null
  if (Test-Path $globalCfg) {
    Copy-Item $globalCfg "$globalCfg.bak" -Force
    $global = Get-Content $globalCfg -Raw | ConvertFrom-Json
  } else {
    $global = [pscustomobject]@{ mcpServers = [pscustomobject]@{} }
  }
  if (-not $global.mcpServers) { $global | Add-Member -NotePropertyName mcpServers -NotePropertyValue ([pscustomobject]@{}) -Force }
  $global.mcpServers | Add-Member -NotePropertyName "lens-studio" -NotePropertyValue ([pscustomobject]$normalized) -Force
  ($global | ConvertTo-Json -Depth 20) | Set-Content -Path $globalCfg -Encoding UTF8
  Write-Host "[OK] Bridged lens-studio MCP into $globalCfg"
}
```

**macOS/Linux (bash/zsh, via python3):**
```bash
PROJ_MCP="$PROJECT/.mcp.json"
GLOBAL_DIR="$HOME/.codeium/windsurf"
GLOBAL_CFG="$GLOBAL_DIR/mcp_config.json"

if [ ! -f "$PROJ_MCP" ]; then
  echo "[WARN] No .mcp.json in project yet — skills installed, MCP not bridged. Start the Lens Studio MCP server and re-run."
else
  mkdir -p "$GLOBAL_DIR"
  [ -f "$GLOBAL_CFG" ] && cp "$GLOBAL_CFG" "$GLOBAL_CFG.bak"
  python3 - "$PROJ_MCP" "$GLOBAL_CFG" <<'PY'
import json, os, sys
proj_path, global_path = sys.argv[1], sys.argv[2]
with open(proj_path) as f: proj = json.load(f)
servers = proj.get("mcpServers", {})
entry = servers.get("lens-studio") or (next(iter(servers.values())) if servers else None)
if not entry: sys.exit("[FAIL] No MCP server entry in project .mcp.json")
norm = {}
if entry.get("serverUrl"): norm["serverUrl"] = entry["serverUrl"]
elif entry.get("url"):     norm["serverUrl"] = entry["url"]
elif entry.get("command"):
    norm["command"] = entry["command"]
    if entry.get("args"): norm["args"] = entry["args"]
    if entry.get("env"):  norm["env"]  = entry["env"]
else: sys.exit("[FAIL] lens-studio entry has neither url/serverUrl nor command.")
g = {}
if os.path.exists(global_path):
    try:
        with open(global_path) as f: g = json.load(f)
    except Exception: g = {}
g.setdefault("mcpServers", {})["lens-studio"] = norm
with open(global_path, "w") as f: json.dump(g, f, indent=2)
print("[OK] Bridged lens-studio MCP into", global_path)
PY
fi
```

> Note: The HTTP port in `.mcp.json` is assigned per Lens Studio window and can change between
> launches. If the MCP connection later drops, re-open `.mcp.json`, grab the new port, and update
> `serverUrl` in the global config (or just re-invoke this skill).

---

## Step 6 — Report and hand off

Summarize what you did, then give the user the final manual steps (these cannot be automated because
they happen inside the Devin Desktop UI):

1. **Fully restart Devin Desktop** — Cascade only reads `mcp_config.json` at startup.
2. In the Cascade panel, open the **MCPs** menu (top-right) and confirm **lens-studio** is listed
   and connected (its tools appear). Alternatively run `/clad-setup` whose verify step calls
   `ListAllPanels`.
3. **Enable Auto-Run (Turbo)** and allow the `lens-studio` server's tools so CLAD can build
   autonomously without per-call approval.
4. **Start building**, e.g.: `@lens-studio-router build me a periodic table SPECS Lens showing the
   atomic structure of various elements.`

Tip to relay: before building on a scaffolded project, confirm the `Packages/` folder contains the
required `.lspkg` packages (e.g. `SpectaclesInteractionKit.lspkg`, `SpectaclesUIKit.lspkg`), or the
AI may generate APIs that compile to nothing.

---

## Safety & idempotency

- This skill is **safe to re-run**. It fast-forwards the cache, overwrites `.agents/`, and backs up
  the global MCP config to `.bak` before writing.
- Never delete the user's existing MCP servers — always merge.
- If you cannot confirm the project path, or `git` is missing, stop and ask rather than guessing.
