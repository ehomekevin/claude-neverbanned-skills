<div align="center">

<img src="assets/hero-banner.png" alt="Claude NeverBanned Skills — Scan, Clean & Network Audit" width="100%" />

<br />

[简体中文](README.md) · **English** · [NeverBanned Website](https://neverbanned.app/en) · [Engineering Guides](https://neverbanned.app/en/guides) · [X (@Egg_2rich)](https://x.com/Egg_2rich)

[![License: MIT](https://img.shields.io/badge/License-MIT-171e1a.svg)](LICENSE)
[![Node.js >= 18](https://img.shields.io/badge/Node.js-%E2%89%A518-246842.svg)](https://nodejs.org/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-c8f36b.svg?labelColor=171e1a)](scripts/claude_neverbanned_skills.cjs)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-3d3b37.svg)](#platform-support)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-15%2B%20Agents-171e1a.svg)](#install-into-coding-agents)

</div>

A zero-dependency **Agent Skill & CLI** (Node.js 18+) for **macOS and Windows** that scans and cleans local **Claude Desktop** and **Claude Code** residue—with explicit backup choice (USB export or zero-residue wipe) and one-click restore—plus a read-only `netcheck` audit for exit IP quality, DNS leaks, WebRTC UDP leaks, Cloudflare challenges, IPv6, and timezone/locale alignment.

Extracted from the local hygiene module of [NeverBanned](https://neverbanned.app/en). Works standalone in the terminal or as a guided workflow inside Claude Code, Codex, Cursor, Gemini CLI, and Antigravity.

---

## 10-Second Quick Start

```bash
# Option A: Install as an Agent Skill (recommended)
npx skills add ehomekevin/claude-neverbanned-skills --skill claude-neverbanned-skills -a claude-code -g -y

# Option B: Run directly from a local clone (Node 18+, zero dependencies)
git clone https://github.com/ehomekevin/claude-neverbanned-skills.git
cd claude-neverbanned-skills

node scripts/claude_neverbanned_skills.cjs scan       # 1. Read-only scan (writes nothing)
node scripts/claude_neverbanned_skills.cjs netcheck   # 2. Read-only IP / DNS / WebRTC / timezone audit
```

> Once installed as a skill, ask your agent to *"scan my local Claude residue"* or *"clean Claude environment and run netcheck"*. [SKILL.md](SKILL.md) enforces a strict read-only scan, explicit consequence notice, running-process guard, and backup-strategy confirmation before touching any files.

<br />

<img src="assets/workflow-en.png" alt="Safe Local Cleanup and Pre-Flight Network Audit Workflow" width="100%" />

---

## Sample Terminal Output (Sanitized)

```text
$ node scripts/claude_neverbanned_skills.cjs scan
Claude Local Residue Scan  HOME=/Users/dev
[1/6] Desktop storage & device IDs .. 3 items (ant-did, ccd-ids.json, 2 session dirs)
[2/6] System logs & caches .......... 2 items (Library/Logs/Claude, HTTPStorages)
[3/6] CLI identity & sessions ....... 4 items (~/.claude.json tracking fields, statsig, history.jsonl)
[4/6] Keychain ...................... Credentials detected (preserved unless --keychain is passed)
[5/6] Proxy & relay configs ......... 1 item  (stale credentials inside settings.json.bak)
[6/6] Ban traces (banTrace) ......... 1 hit   (organization_disabled)
Protected allowlist untouched: mcpServers / skills / plugins / projects / CLAUDE.md / Claude.app signature

$ node scripts/claude_neverbanned_skills.cjs netcheck
[Exit IP]    203.0.113.xx (ASxxxx · Residential/ISP · via macOS system proxy)
[DNS Region] US (matches exit IP ✓)
[WebRTC]     No ISP UDP IP leaked over STUN ✓
[Cloudflare] No extra challenge on claude.ai · trace=US/LAX ✓
[IPv6]       No public IPv6 egress mismatch ✓
[Timezone]   America/Los_Angeles (aligned with exit region ✓)
```

---

## Commands & Scan Coverage

| Command | Behavior |
| :--- | :--- |
| `scan` | Read-only inspection across 6 residue categories. Never writes files or prints secret tokens, cookies, or Keychain passwords. |
| `netcheck` | Read-only 6-dimension network audit: IP reputation/type, DNS region, real STUN/UDP WebRTC leak test, Cloudflare challenge check, IPv6 egress, and timezone/locale alignment. |
| `clean --yes` | Backs up and cleans detected residue. Refuses to run without `--yes` or while Claude Desktop/CLI processes are active. |
| `restore --from <backup-dir>` | Restores backed-up state. Skips existing files by default; pass `--force` for full overwrite rollback. |

### 6 Residue Categories Inspected

1. **Desktop Storage & Device IDs**: `ant-did`, `ant-device-registry.json`, `ccd-ids.json`, cookies/local storage, and historical account session directories.
2. **System Logs & Caches**: `Library/Logs/Claude`, `HTTPStorages`, WebKit, and `defaults` on macOS, plus `~/.cache/claude` and `~/.local/state/claude`.
3. **CLI Identity & Sessions**: tracking fields in `~/.claude.json`, `.credentials.json`, `statsig`, `history.jsonl`, etc.
4. **macOS Keychain**: presence check only unless `--keychain` or `--keychain-desktop` is explicitly passed.
5. **Proxy & Relay Variables**: `ANTHROPIC_BASE_URL`, `HTTPS_PROXY`, etc.—including **stale credentials inside `settings.json.bak` backups**.
6. **Ban Traces (`banTrace`)**: read-only log scan for `organization_disabled`, `account_banned`, or `deactivated` entries.

See [SKILL.md](SKILL.md) for the full allowlist and safety protocol.

---

## Backup Policy & CLI Flags

The local staging folder `~/.claude-neverbanned-skills-backups/` is temporary—always finish with one of two choices:
- **Option A — Move to USB**: move the backup folder to an external drive, verify integrity, then remove the local copy.
- **Option B — Zero-Residue Wipe**: delete the backup folder immediately after cleanup (irreversible, zero local residue).

```bash
# Full CLI workflow
node scripts/claude_neverbanned_skills.cjs scan
# Quit Claude Desktop (Cmd+Q / tray exit) and all `claude` terminal sessions first:
node scripts/claude_neverbanned_skills.cjs clean --yes
node scripts/claude_neverbanned_skills.cjs netcheck
# Optional rollback if backup was retained:
node scripts/claude_neverbanned_skills.cjs restore --from ~/.claude-neverbanned-skills-backups/<timestamp>
```

Flags: `--json`, `--keychain`, `--keychain-desktop`, `--keep-relay`, `--no-proxy` (forces `netcheck` direct egress for comparison). On macOS, `netcheck` reads `scutil --proxy` and tunnels HTTPS through the active system proxy so it measures the real Claude exit rather than your direct ISP.

---

## Platform Support

| Capability | macOS | Windows |
| :--- | :--- | :--- |
| Desktop data directory | `~/Library/Application Support/Claude/` | `%APPDATA%\Claude` |
| Device IDs / cookies / sessions | ✓ | ✓ |
| Desktop logs & ban trace scan | ✓ | ✓ |
| Running process guard | `ps` | `tasklist` |
| `netcheck` proxy awareness | Reads `scutil --proxy` automatically | Reads proxy env vars |
| Keychain / `defaults` | ✓ | Skipped automatically |

---

## Install into Coding Agents

Follows the open [Agent Skills](https://agentskills.io/specification) specification:

```bash
# Option A: Standard Skills CLI (Node 22.20+)
npx skills add ehomekevin/claude-neverbanned-skills --skill claude-neverbanned-skills -a claude-code -g -y

# Option B: Zero-dependency repo installer (Node 18+)
node scripts/install.cjs --list
node scripts/install.cjs --agent claude-code
node scripts/install.cjs --agent codex,cursor,gemini-cli
node scripts/install.cjs --agent codex --project .
node scripts/install.cjs --agent claude-code --copy
```

<details>
<summary>Expand full compatibility matrix (15+ coding agents)</summary>

<br />

| Agent | `--agent` | Global Path | Project Path |
| :--- | :--- | :--- | :--- |
| Claude Code | `claude-code` | `~/.claude/skills/` | `.claude/skills/` |
| Codex CLI | `codex` | `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `cursor` | `~/.cursor/skills/` | `.agents/skills/` |
| Gemini CLI | `gemini-cli` | `~/.gemini/skills/` | `.agents/skills/` |
| GitHub Copilot | `github-copilot` | `~/.copilot/skills/` | `.agents/skills/` |
| OpenCode | `opencode` | `~/.config/opencode/skills/` | `.agents/skills/` |
| Antigravity | `antigravity` | `~/.gemini/config/skills/` | `.agents/skills/` |
| Windsurf | `windsurf` | `~/.codeium/windsurf/skills/` | `.windsurf/skills/` |
| Cline | `cline` | `~/.agents/skills/` | `.agents/skills/` |
| Continue | `continue` | `~/.continue/skills/` | `.continue/skills/` |
| Roo Code | `roo` | `~/.roo/skills/` | `.roo/skills/` |
| Qwen Code | `qwen-code` | `~/.qwen/skills/` | `.qwen/skills/` |
| Amp | `amp` | `~/.config/agents/skills/` | `.agents/skills/` |
| WorkBuddy | `workbuddy` | `~/.workbuddy/skills/` | `.workbuddy/skills/` |
| Generic `.agents` (DSH, etc.) | `agents` / `dsh` | `~/.agents/skills/` | `.agents/skills/` |

</details>

---

## Side Effects & Boundaries

- **After cleanup**: Claude Desktop and Claude Code are signed out and require re-authentication. **Your MCP servers (`mcpServers`), `skills/`, `plugins/`, `projects/`, `CLAUDE.md`, and `/Applications/Claude.app` code signature remain untouched.** Shell rc files such as `~/.zshrc` are only reported, never modified.
- **Scope**: This is a local hygiene and pre-flight audit tool. It **cannot unban accounts** or alter browser-level hardware traits (WebGL/Canvas). Always comply with Anthropic's Terms of Service.

---

## After Cleanup: Continuous Runtime Leak Protection

`claude-neverbanned-skills` handles **one-time residue cleanup and pre-flight audits**. For continuous runtime protection on macOS (blocking proxy subscription overwrites, silent updater bypasses, FakeIP leaks, and multi-account contamination):

| Scope | `claude-neverbanned-skills` (Open Source) | [NeverBanned](https://neverbanned.app/en) (macOS Fail-Closed Gate) |
| :--- | :--- | :--- |
| **When it runs** | On-demand before/after switching devices or environments | Continuously every time Claude Desktop, CLI, browser, or IDE extensions run |
| **Protection** | Local residue scan/clean + `netcheck` audit | 6 pre-entry checks, static exit IP lock, `<1s` drift/drop cutoff |
| **Multi-account** | Cleans prior multi-account residue | Per-profile static IP, isolated Desktop `--user-data-dir` & CLI dirs, 60-line handoffs |
| **System impact** | Read-only `netcheck`; cleanup touches Claude files only | Zero macOS default route or global DNS changes; everyday apps stay untouched |

Read more: [Why Zero-Spoofing Beats Fingerprint Hacks](https://neverbanned.app/en/guides/claude-anti-ban-zero-spoofing) · [Local macOS Gate vs. Remote VPS SOP](https://neverbanned.app/en/guides/macos-claude-local-gate-sop)

---

## Self-Test & License

```bash
bash scripts/selftest.sh   # Runs isolated fake-HOME tests; expects ALL PASS
```

[MIT](LICENSE) © 2026 ehomekevin
