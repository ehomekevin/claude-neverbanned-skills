<div align="center">

<img src="assets/hero-banner.png" alt="Claude NeverBanned Skills — Scan, Clean & Network Audit" width="100%" />

<br />

**简体中文** · [English](README.en.md) · [NeverBanned 官网](https://neverbanned.app) · [防封工程指南](https://neverbanned.app/guides) · [X (@Egg_2rich)](https://x.com/Egg_2rich)

[![License: MIT](https://img.shields.io/badge/License-MIT-171e1a.svg)](LICENSE)
[![Node.js >= 18](https://img.shields.io/badge/Node.js-%E2%89%A518-246842.svg)](https://nodejs.org/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-c8f36b.svg?labelColor=171e1a)](scripts/claude_neverbanned_skills.cjs)
[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-3d3b37.svg)](#平台支持)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-15%2B%20Agents-171e1a.svg)](#安装到主流-agent)

</div>

扫描并清理 macOS / Windows 上 **Claude Desktop** 与 **Claude Code** 的本地残留，备份策略由你选择（U 盘 / 不备份），支持一键还原；清理后可运行 `netcheck` 完成 6 维网络防漏体检。

提炼自 [NeverBanned](https://neverbanned.app) 的环境清理模块，独立运行，**零外部依赖**（Node 18+）。既可以作为 **Agent Skill** 交给 Claude Code / Codex / Cursor / Antigravity 等 Agent 全自动引导执行，也可以直接在终端运行。

---

## 10 秒快速开始

```bash
# 方式 A：作为 Agent Skill 安装到 Claude Code / Codex / Cursor 等（推荐）
npx skills add ehomekevin/claude-neverbanned-skills --skill claude-neverbanned-skills -a claude-code -g -y

# 方式 B：直接克隆后终端运行
git clone https://github.com/ehomekevin/claude-neverbanned-skills.git
cd claude-neverbanned-skills

node scripts/claude_neverbanned_skills.cjs scan       # 1. 只读扫描本机残留（不改任何文件）
node scripts/claude_neverbanned_skills.cjs netcheck   # 2. 只读检测出口 IP / DNS / WebRTC / 时区对齐
```

> 安装为 Agent Skill 后，只需对 Agent 说：**「帮我检查一下 Claude 本地残留」** 或 **「清理 Claude 环境并做 netcheck」**，[SKILL.md](SKILL.md) 会严格约束它先扫描、讲清后果并取得你的同意，再让你选择备份方式，最后才执行清理。

<br />

<img src="assets/workflow-zh.png" alt="安全清理与换号前置体检工作流" width="100%" />

---

## 终端输出示例（脱敏）

```text
$ node scripts/claude_neverbanned_skills.cjs scan
Claude 本地环境扫描  HOME=/Users/dev
[1/6] Desktop 存储与设备 ID .... 发现 3 项 (ant-did, ccd-ids.json, 2 个历史账号会话目录)
[2/6] 系统日志与缓存 ........... 发现 2 项 (Library/Logs/Claude, HTTPStorages)
[3/6] CLI 身份与会话 ........... 发现 4 项 (~/.claude.json 追踪字段, statsig, history.jsonl)
[4/6] Keychain ................. 检测到存在登录凭据（默认保留，加 --keychain 才清理）
[5/6] 中转与代理配置 ........... 发现 1 项 (settings.json.bak 残留旧凭据)
[6/6] 封禁痕迹 (banTrace) ...... 检出 1 条记录 (organization_disabled)
白名单保护：mcpServers / skills / plugins / projects / CLAUDE.md / Claude.app 签名不受影响

$ node scripts/claude_neverbanned_skills.cjs netcheck
[出口 IP]   203.0.113.xx (ASxxxx · ISP / 非机房 · via macOS 系统代理)
[DNS 归属]  US (与出口同区 ✓)
[WebRTC]    STUN UDP 未泄漏真实宽带 IP ✓
[Cloudflare] claude.ai 直连无额外挑战 · trace=US/LAX ✓
[IPv6]      未启用公网 IPv6（无双栈漂移 ✓）
[时区/语言]  系统时区 America/Los_Angeles · 与出口对齐 ✓
```

---

## 核心命令与扫描范围

| 命令 | 作用 |
| :--- | :--- |
| `scan` | 只读扫描。不写任何文件，不读取也不输出任何凭据、Cookie 内容或 Keychain 密码 |
| `netcheck` | 网络环境只读体检：IP 质量/类型、DNS 归属地、WebRTC/UDP 泄露（真实 STUN）、Cloudflare 挑战、IPv6、时区/语言对齐，并输出前置调整建议 |
| `clean --yes` | 备份后清理。不加 `--yes` 拒绝执行；检测到 Claude 仍在运行时拒绝执行 |
| `restore --from <备份目录>` | 从备份还原。默认不覆盖已存在文件，加 `--force` 完整回滚 |

### 扫描覆盖 6 类本地残留

1. **Desktop 存储与设备 ID**：`ant-did`、`ant-device-registry.json`、`ccd-ids.json`、Cookie/本地存储、历史账号会话目录等
2. **系统日志与缓存**（macOS）：`Library/Logs/Claude`、`HTTPStorages`、WebKit、defaults 等；全平台含 `~/.cache/claude`、`~/.local/state/claude`
3. **CLI 身份与会话**：`~/.claude.json` 跟踪字段、`.credentials.json`、`statsig` 等
4. **Keychain**（仅 macOS，只检测存在；需显式传 `--keychain` / `--keychain-desktop` 才删除）
5. **中转与代理配置**：`ANTHROPIC_BASE_URL`、`HTTPS_PROXY` 等，**含 `settings.json.bak` 等备份文件里的旧凭据残留**
6. **封禁痕迹（banTrace）**：只读检测 Desktop 日志中的 `organization_disabled` / `account_banned` / `deactivated` 等记录

详细的清理范围与保护清单见 [SKILL.md](SKILL.md)。

---

## 备份策略与完整命令行用法

本机的 `~/.claude-neverbanned-skills-backups/` 目录只是中转，清理完成后二选一：
- **A. 备份到 U 盘**：把备份目录移动到 U 盘，核对无误后删除本机副本（保留回滚能力且本机零残留）
- **B. 不备份**：直接删除备份目录，本机零残留（不可还原）

```bash
# 1. 只读扫描（加 --json 输出结构化结果）
node scripts/claude_neverbanned_skills.cjs scan

# 2. 完全退出 Claude Desktop（macOS ⌘Q / Windows 任务栏退出）和所有终端 claude 后执行清理
node scripts/claude_neverbanned_skills.cjs clean --yes

# 3. 清理后做一次只读网络环境体检（macOS 自动读取 scutil --proxy；加 --no-proxy 对比直连）
node scripts/claude_neverbanned_skills.cjs netcheck

# 4. 如需回滚（备份仍在时）
node scripts/claude_neverbanned_skills.cjs restore --from ~/.claude-neverbanned-skills-backups/<时间戳>
```

可选参数：`--json`（结构化输出）、`--keychain`（同时删 CLI 登录凭据）、`--keychain-desktop`（同时删 Desktop 加密密钥）、`--keep-relay`（保留 settings 中的中转变量）、`--no-proxy`（`netcheck` 强制直连对比）。

> **macOS 代理感知说明**：`netcheck` 会自动读取 macOS 系统代理（`scutil --proxy`）并通过 HTTP CONNECT 走**与 Claude 相同的出口**，避免测成直连宽带 IP 导致误判；IPv6 与 STUN/UDP 始终直连检测（UDP 不走 HTTP 代理）。

---

## 平台支持

| 功能 | macOS | Windows |
| :--- | :--- | :--- |
| Desktop 数据目录 | `~/Library/Application Support/Claude/` | `%APPDATA%\Claude` |
| 设备指纹 / Cookie / 会话清理 | ✓ | ✓ |
| Desktop 日志清理（含封禁痕迹） | ✓ | ✓ |
| 进程检测 | `ps` | `tasklist` |
| `netcheck` 出口检测 | 自动走系统代理（`scutil --proxy`） | 走环境变量代理 |
| Keychain / defaults | ✓ | 自动跳过（无对应机制） |

---

## 安装到主流 Agent

本仓库遵循 [Agent Skills](https://agentskills.io/specification) 开放规范，支持 Claude Code、Codex、Cursor、Gemini CLI、Antigravity、Windsurf 等主流编码助手：

```bash
# 方式 A：社区标准 CLI（Node 22.20+，自动识别 Agent；-g 全局，-y 跳过确认）
npx skills add ehomekevin/claude-neverbanned-skills --skill claude-neverbanned-skills -a claude-code -g -y

# 方式 B：本仓零依赖安装脚本（Node 18+，macOS / Linux / Windows）
node scripts/install.cjs --list                      # 查看各 Agent 的安装路径
node scripts/install.cjs --agent claude-code         # 装到用户级目录
node scripts/install.cjs --agent codex,cursor,gemini-cli
node scripts/install.cjs --agent codex --project .   # 装到当前项目的 .agents/skills
node scripts/install.cjs --agent claude-code --copy  # 复制而非符号链接（Windows 无权限时自动回退）
```

默认使用**符号链接**（`git pull` 后立即生效）；目标已存在非本 Skill 链接时会拒绝，加 `--force` 会先备份再替换。

<details>
<summary>展开查看全部 15 款主流 Agent 安装路径对照表</summary>

<br />

| Agent | `--agent` | 全局路径 | 项目路径 |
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
| 通用 `.agents`（DSH 等） | `agents` / `dsh` | `~/.agents/skills/` | `.agents/skills/` |

> 路径按 Agent Skills 规范与社区 [agent→path 表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)整理；Codex / Cursor / Gemini CLI / Copilot / OpenCode / Amp / Cline 等项目级目录共用 `.agents/skills`。

</details>

---

## 清理后会怎样 & 安全边界

- **清理影响**：Claude Desktop 与 Claude Code 都会退出登录，需要重新登录；**MCP 配置、`skills/`、`plugins/`、`projects/`、`CLAUDE.md` 与 `Claude.app` 本体签名都不会被触碰**；`~/.zshrc` 等 shell 配置只报告不修改。
- **工具边界**：这是本机环境卫生与网络自检工具，**不能保证解封，也不能恢复已封账号**。浏览器硬件派生特征（WebGL、Canvas 等）不在本地文件里，清理不会改变它们。请遵守 Anthropic 使用政策。

---

## 清理之后：如何保持日常长期不漏流？

`claude-neverbanned-skills` 解决的是**「一次性清理历史残留 + 换号前静态体检」**；但在日常高频使用中，Clash 订阅更新覆盖规则、静态节点抖动回退直连、Desktop 更新器旁路偷跑、或多人/多账号在同一台 Mac 切换，仍需要运行期实时守门：

| 定位 | `claude-neverbanned-skills`（本开源仓库） | [NeverBanned](https://neverbanned.app)（macOS 持续安全闸门） |
| :--- | :--- | :--- |
| **使用场景** | 新开 / 换设备前清理残留 + 一次性网络体检 | 日常每一次打开 Claude 的运行期实时锁流保护 |
| **覆盖范围** | macOS & Windows 残留清理 + `netcheck` | Claude Desktop、CLI、专属浏览器与 VS Code / Cursor / JetBrains 官方扩展 |
| **防漏机制** | 静态检测代理、DNS、STUN 与时区偏差 | 6 项开机自检（未检不进门）、断流 `<1s` 熔断、防更新器与 FakeIP 偷跑 |
| **多账号协同** | 检出历史多号痕迹并清理重置 | 每账号独立静态 IP、独立 Desktop/CLI 目录隔离与 60 行脱敏项目交接 |
| **日常网络** | 只读检测，不接管流量 | 不改系统默认路由与全局 DNS，微信 / 国内网页 / Clash 全程不断网 |

延伸阅读：[为什么放弃「伪装指纹」？macOS 防 Claude 封号工程正解](https://neverbanned.app/guides/claude-anti-ban-zero-spoofing) · [不用买海外 VPS：macOS 本机防封完整 SOP](https://neverbanned.app/guides/macos-claude-local-gate-sop)

---

## 自测

```bash
bash scripts/selftest.sh
```

在临时假 HOME 中完整跑一遍 `scan` → 拒绝无 `--yes` → `clean` → 白名单核验 → 复扫 → `restore`（含封禁痕迹与备份凭据用例），应输出 `ALL PASS`。

## License

[MIT](LICENSE) © 2026 ehomekevin
