# Claude Code Status Line — Curated Collection

<!-- SEO-KEYWORDS: claude-code-statusline, claude code status line, claude-code-hud, claude-statusline, claude-code-tokens, claude-code-context, claude-code-terminal, claude-code-prompt, claude-code-dashboard, claude-code-rate-limits, claude-code-usage, claude-code-cost-tracking, claude-code-git-status, claude-code-model-info, claude-code-usage-tracking, claude-code-cli, terminal-status-line, terminal-hud, AI-coding-assistant, AI-coding-status, Claude Code, Claude Code CLI, Claude Code extension, Claude Code plugin, Claude Code script, Claude Code tips, Claude Code tricks, Claude Code customization, Claude Code terminal, Claude Code configuration -->
<!-- TAGLINE: The #1 curated directory of Claude Code status lines, HUDs, and terminal dashboards — from basic to pro -->
<!-- GITHUB-TOPICS: claude-code, claude-code-statusline, claude-code-hud, claude-statusline, claude-code-plugin, claude-code-terminal, claude-code-extension, claude-code-script, claude-code-customization, claude-code-usage, claude-code-dashboard, claude-code-tokens, claude-code-context, claude-code-git, claude-code-rate-limits, claude-code-cost, claude-code-cost-tracking, claude-code-prompt-cache, claude-code-model-info, claude-code-cli, statusline, terminal-hud, terminal-status, AI-coding, coding-assistant, developer-tools, productivity -->

<p align="center">
  <img src="https://img.shields.io/badge/Projects-60%2B-blue?style=for-the-badge" alt="60+ Projects">
  <img src="https://img.shields.io/badge/GitHub%20Stars-12%2C000%2B-yellow?style=for-the-badge" alt="12,000+ Stars">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Linux%20%7C%20WSL2-orange?style=for-the-badge" alt="macOS Linux WSL2">
  <img src="https://img.shields.io/badge/Language-Bash%20%7C%20Python%20%7C%20Go%20%7C%20Rust-blue?style=for-the-badge" alt="Bash Python Go Rust">
</p>

---

> 🧭 **Everything you need to pimp your Claude Code status line.** From zero-dependency one-liners to full-featured HUDs with token counters, cost tracking, git status, and prompt-cache monitoring — all in one curated directory.

<p align="center">
  <a href="#-core-status-line-plugins"><strong>⚡ Core Status Lines</strong></a>&nbsp;&nbsp;|&nbsp;
  <a href="#-dashboard-hud-extensions"><strong>📊 Dashboards & HUDs</strong></a>&nbsp;&nbsp;|&nbsp;
  <a href="#-token-usage-cost-tracking"><strong>💰 Token & Cost Tracking</strong></a>&nbsp;&nbsp;|&nbsp;
  <a href="#-git-context-prompts-monitoring"><strong>🌿 Git, Context & Prompts</strong></a>&nbsp;&nbsp;|&nbsp;
  <a href="#-fun-experimental-quirks"><strong>🎮 Fun & Experimental</strong></a>&nbsp;&nbsp;|&nbsp;
  <a href="#-multi-provider-universal"><strong>🌐 Multi-Provider & Universal</strong></a>
</p>

---

## ⚡ Core Status Line Plugins

*The most popular Claude Code status line scripts — drop-in ready, minimal dependencies.*

| ⭐ Stars | Project | Description | Language | Install |
|----------|---------|-------------|----------|---------|
| ⭐ 8,897 | [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) | 43 tips for getting the most out of Claude Code — includes a custom status line script, dx plugin, and container mode | Bash | `brew install ykdojo/tap/claude-code-tips` |
| ⭐ 543 | [daniel3303/ClaudeCodeStatusLine](https://github.com/daniel3303/ClaudeCodeStatusLine) | Custom status line showing **model, tokens, rate limits, and git info** in real-time | Bash | Copy script → `~/.config/claude-code/` |
| ⭐ 127 | [kcchien/claude-code-statusline](https://github.com/kcchien/claude-code-statusline) | Beautiful, information-dense status line — **gradient progress bar**, smart hiding, git status, cost tracking | Bash + jq | `curl -sL https://... \| bash` |
| ⭐ 83 | [wolfdenpublishing/pyccsl](https://github.com/wolfdenpublishing/pyccsl) | **PyCCSL** — Python Claude Code Status Line, pronounced "pixel" — extensible plugin system | Python | `pip install pyccsl` |
| ⭐ 61 | [shanraisshan/claude-code-status-line](https://github.com/shanraisshan/claude-code-status-line) | Context window usage, **git status**, and model info at a glance | Bash | Manual install |
| ⭐ 38 | [anhannin/codex-hud](https://github.com/anhannin/codex-hud) | **Claude-HUD style** status line for Codex CLI — model, git, and 5h/7d usage | Bash | Copy to `.claude/` |
| ⭐ 31 | [himattm/prism](https://github.com/himattm/prism) | Fast, **customizable, and colorful** status line for Claude Code | Bash | `brew install prism` |
| ⭐ 29 | [tzengyuxio/claude-statusline](https://github.com/tzengyuxio/claude-statusline) | Two-line status line with **context bar, usage tracking, git status, Nerd Font icons** | Bash | Manual |
| ⭐ 22 | [gabriel-dehan/claude_monitor_statusline](https://github.com/gabriel-dehan/claude_monitor_statusline) | **Customizable** status line showing Claude Code usage info | Bash | Copy script |
| ⭐ 20 | [kangraemin/claude-status-bar](https://github.com/kangraemin/claude-status-bar) | Lightweight status bar script for Claude Code CLI | Bash | Manual |
| ⭐ 16 | [videvjs/claude-statusline](https://github.com/videvjs/claude-statusline) | Folder, git branch, model, context & **rate limits** — all in one line | Bash | Copy to `.claude/` |
| ⭐ 16 | [egerev/claude-status-line](https://github.com/egerev/claude-status-line) | Rich status bar — **context, cache, rate limits, prompt estimates** | Bash | `curl ...` |
| ⭐ 14 | [jsubroto/claude-code-statusline](https://github.com/jsubroto/claude-code-statusline) | **Terminal configurator** — pick fields, pick a theme, hit Enter | Bash | Interactive setup |
| ⭐ 14 | [benabraham/claude-code-status-line](https://github.com/benabraham/claude-code-status-line) | Shows **context + quota usage, model, git branch, pwd** | Bash | Copy script |
| ⭐ 14 | [ssenart/oh-my-claude](https://github.com/ssenart/oh-my-claude) | Fully **customized status line** for Claude Code — theme system | Bash | Install script |
| ⭐ 12 | [felipeelias/claude-statusline](https://github.com/felipeelias/claude-statusline) | Configurable status line with **multiple themes** | Bash | Copy to `.claude/` |
| ⭐ 12 | [aromanarguello/claude-statusline](https://github.com/aromanarguello/claude-statusline) | Rich **multi-line** status line | Bash | Manual |

---

## 📊 Dashboard & HUD Extensions

*Full-featured Claude Code dashboards — eye-candy meets intelligence.*

| ⭐ Stars | Project | Description | Language |
|----------|---------|-------------|----------|
| ⭐ 11,326 | [Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts) | 🔥 **All of Claude Code's system prompts** — builtin tools, sub-agent prompts, statusline prompt, cache prompts — updated per version | Text |
| ⭐ 513 | [uppinote20/claude-dashboard](https://github.com/uppinote20/claude-dashboard) | **Comprehensive status line plugin** — context usage, API rate limits, cost tracking | Bash |
| ⭐ 71 | [ChanMeng666/echook](https://github.com/ChanMeng666/echook) | 🔊 **Audio notifications** for Claude Code — 26 hooks, voice + chime themes, TTS, webhooks, rate-limit alerts, status line | Bash |
| ⭐ 49 | [hadamyeedady12-dev/claude-ultimate-hud](https://github.com/hadamyeedady12-dev/claude-ultimate-hud) | **Ultimate HUD** — rate limits, cost tracking, project info, tool activity, todo progress | Bash |
| ⭐ 432 | [Nanako0129/coralline](https://github.com/Nanako0129/coralline) | 🪸 **Powerlevel10k-inspired** status line for Claude Code — AI interview installer | Bash |
| ⭐ 282 | [leeguooooo/claude-code-usage-bar](https://github.com/leeguooooo/claude-code-usage-bar) | **Lightweight usage bar** — 5h/7d rate-limit, reset countdowns, 3 styles × 9 themes, daemon fast-mode | Bash |

---

## 💰 Token, Usage & Cost Tracking

*Never get surprised by your Claude Code bill again — real-time token burn rate and cost estimates.*

| ⭐ Stars | Project | Description | Language |
|----------|---------|-------------|----------|
| ⭐ 39 | [canack/claude-usage-line](https://github.com/canack/claude-usage-line) | **Rate limits, git branch, cost, diff stats** — at a glance | Bash |
| ⭐ 21 | [TylerGallenbeck/claude-code-limit-tracker](https://github.com/TylerGallenbeck/claude-code-limit-tracker) | **Comprehensive usage tracking** — real-time quota per model with accurate subscription limits | Bash |
| ⭐ 29 | [deluo/glm-quota-line](https://github.com/deluo/glm-quota-line) | Shows **GLM Coding Plan quota** in the Claude Code status line | Bash |
| ⭐ 29 | [rathi-prashant/claude-code-terminal-pro](https://github.com/rathi-prashant/claude-code-terminal-pro) | **Gruvbox theme** — model info, token usage, context progress bar, git branch | Bash |
| ⭐ 25 | [vbcherepanov/claude-statusbar](https://github.com/vbcherepanov/claude-statusbar) | 🖥️ **Rich two-line** status bar — model, context, tokens, cost, duration, git, cache stats | Bash |
| ⭐ 6 | [amazopic/claude-code-statusline](https://github.com/amazopic/claude-code-statusline) | 40 themes, 18 composable blocks, **CLI configurator**, `/statusline` slash command, zero deps | Bash + jq |
| ⭐ 3 | [hugohvf/claude-code-statusline](https://github.com/hugohvf/claude-code-statusline) | Context %, **session cost in USD + BRL**, prompt cache hit rate, model, git | Bash |
| ⭐ 3 | [tom-ha/ccbox](https://github.com/tom-ha/ccbox) | **Rust statusline** — model, context burn, tokens/cost, tasks, subagents | Rust |
| ⭐ 3 | [enpetrache/claude-vitals](https://github.com/enpetrache/claude-vitals) | **Two-line** — context %, session cost, 5-min prompt-cache TTL, rate limits | Bash |
| ⭐ 2 | [fletcherholt/cc-usage-statusline](https://github.com/fletcherholt/cc-usage-statusline) | Live **5-hour + weekly bars**, plan, credits — above the prompt | Bash |
| ⭐ 2 | [educlopez/ccvitals](https://github.com/educlopez/ccvitals) | **Prettiest statusline** — pure bash, never blocks prompt | Bash |
| ⭐ 2 | [limone-eth/terminally.social](https://github.com/limone-eth/terminally.social) | See **friend's token burn** in Claude Code status line — prompts never leave your machine | Bash |

---

## 🌿 Git, Context & Prompt Monitoring

*Git status, context window pressure, prompt-cache health — stay aware without breaking flow.*

| ⭐ Stars | Project | Description | Language |
|----------|---------|-------------|----------|
| ⭐ 22 | [Nadav-Fux/claude-2x-statusline](https://github.com/Nadav-Fux/claude-2x-statusline) | **Israel-timezone aware** — knows when 2X doubled-usage promotion is active | Bash |
| ⭐ 18 | [TeXmeijin/claude-code-mascot-statusline](https://github.com/TeXmeijin/claude-code-mascot-statusline) | 🐾 **Pixel pet** in your status line — thinks when you think, panics when context runs low | Bash |
| ⭐ 11 | [AlexZan/cc-cache-monitor](https://github.com/AlexZan/cc-cache-monitor) | **Prompt-cache health** diagnostic — detects flush events from the cache invalidation bug | Bash |
| ⭐ 6 | [Todmy/cc-cache-monitor](https://github.com/Todmy/cc-cache-monitor) | **Real-time prompt-cache** health monitor + cost-analysis CLI | Bash |
| ⭐ 4 | [rapita/claude-grammar](https://github.com/rapita/claude-grammar) | Background **English grammar coach** — corrections A1→C2+ in your statusline | Bash |
| ⭐ 10 | [rafsuntaskin/claude-usage-in-status](https://github.com/rafsuntaskin/claude-usage-in-status) | Live **context %, token counts, rate limit** status | Bash |
| ⭐ 8 | [saarshe/claude-code-statusline](https://github.com/saarshe/claude-code-statusline) | **Interactive setup wizard** — context, tokens, cost, cache, git. Single Go binary, zero runtime deps | Go |
| ⭐ 7 | [tomascabralh/cclimit](https://github.com/tomascabralh/cclimit) | **Credential-free** — plan-limit usage, context, git branch, session cost. No token, no Keychain | Bash |
| ⭐ 6 | [disconnect13/claude-code-statusline](https://github.com/disconnect13/claude-code-statusline) | ⚡ Real-time **token, context & agent dashboard** — zero polling, pure stdin | Bash |
| ⭐ 3 | [anykeith/claude-hud-deepseek](https://github.com/anykeith/claude-hud-deepseek) | **DeepSeek backend** support — context usage, token tracking, tool detection | Bash |
| ⭐ 3 | [Ripperox/cc-meter](https://github.com/Ripperox/cc-meter) | Cross-session **usage observability** + `/cc-meter` trends report | Bash |
| ⭐ 2 | [dyt27666-oss/claude-code-statusbar](https://github.com/dyt27666-oss/claude-code-statusbar) | Lightweight — **rate limits, context window, token usage** | Bash |

---

## 🎮 Fun & Experimental

* Quirky additions that make Claude Code feel alive.*

| ⭐ Stars | Project | Description | Language |
|----------|---------|-------------|----------|
| ⭐ 64 | [terryso/ccpet](https://github.com/terryso/ccpet) | 🐾 A **virtual pet** for your Claude Code status line | Bash |
| ⭐ 2 | [AndyXiaoyu/claude-code-prompt-hud](https://github.com/AndyXiaoyu/claude-code-prompt-hud) | 专为 Claude Code CLI打造的**增强型实时状态栏（HUD）插件** — 动态展示多项核心开发数据 | Bash |
| ⭐ 2 | [codename-cn/claude-statusline](https://github.com/codename-cn/claude-statusline) | **Zero-dependency three-line** — PEAK TIME indicator, model + effort glyphs, 55ms refresh | Bash |
| ⭐ 2 | [bmmmm/claudii](https://github.com/bmmmm/claudii) | Shell prompt layer — session costs, context %, rate limits, **zero daemons** | Bash + jq |
| ⭐ 1 | [beregcamlost/claude-code-p10k-statusline](https://github.com/beregcamlost/claude-code-p10k-statusline) | **Powerlevel10k mirror** — same palette, icons, powerline block aesthetic | Bash |
| ⭐ 1 | [dotcommander/statusline](https://github.com/dotcommander/statusline) | Two-line ANSI — **Tokyo Night palette**, context health, recent prompts | Bash |

---

## 🌐 Multi-Provider & Universal

*Works with Claude, OpenAI GPT, Google Gemini, xAI Grok, and more.*

| ⭐ Stars | Project | Description | Language |
|----------|---------|-------------|----------|
| ⭐ 13 | [dwillitzer/claude-statusline](https://github.com/dwillitzer/claude-statusline) | 🚀 **Multi-provider AI support** — Claude (Sonnet 4: 1M, 3.5: 200K), OpenAI GPT-4.1, Gemini 2.x, xAI Grok. Verified 2025 context limits | Bash |
| ⭐ 13 | [simplpear/claude-statusline-lite](https://github.com/simplpear/claude-statusline-lite) | **Minimal** status line with real rate limits — single Python file, zero dependencies | Python |
| ⭐ 2 | [nanacodesign/claude-code-statusline](https://github.com/nanacodesign/claude-code-statusline) | Single-line — model, context usage, **session limits, reset timer** | Bash |
| ⭐ 2 | [tablesguru/claude-code-statusline](https://github.com/tablesguru/claude-code-statusline) | **Multi-line** — context bar, 5h/7d rate-limit bars, pace overlay, git | Bash |
| ⭐ 2 | [dr-growth/claude-statusline](https://github.com/dr-growth/claude-statusline) | Model, context %, tokens, cost, duration, directory, **git branch** | Bash |
| ⭐ 2 | [wpfleger96/claude-code-status-line](https://github.com/wpfleger96/claude-code-status-line) | **Native status line hook** — model, context usage, session cost, git state | Bash |
| ⭐ 3 | [millenniumbismay/minimal-claude-status-line](https://github.com/millenniumbismay/minimal-claude-status-line) | **Minimal, information-dense** — context, tokens, rate limits, git state, cost | Bash |
| ⭐ 3 | [kukushking/claude-status](https://github.com/kukushking/claude-status) | **Live status line** — token usage, cost, cache hits, context pressure, Claude.ai rate limits | Bash |
| ⭐ 5 | [bart-turczynski/cc-cream](https://github.com/bart-turczynski/cc-cream) | **Cache health**, context fill, token burn, rate limits, peak hours — "cache rules everything" | Bash |
| ⭐ 4 | [craftowen/cc-alchemy-statusline](https://github.com/craftowen/cc-alchemy-statusline) | **Subscription usage (5h/7d)**, git branch, context window, last prompt | Bash |

---

## 🔧 Quick Install Guide

Pick any status line from the collection above and drop it into your Claude Code config.

### Method 1 — Via `statusLine` Config (Recommended)

Add to your `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "command": "bash ~/.claude/statusline.sh",
    "refresh": 1000
  }
}
```

### Method 2 — Via Shell Hook

Add to your `.zshrc` or `.bashrc`:

```bash
# Auto-start your Claude Code status line
[[ -f ~/.claude/statusline.sh ]] && bash ~/.claude/statusline.sh &
```

### Method 3 — Install from a Specific Repo

```bash
# Example: daniel3303/ClaudeCodeStatusLine
git clone https://github.com/daniel3303/ClaudeCodeStatusLine.git ~/.claude/ClaudeCodeStatusLine
echo 'source ~/.claude/ClaudeCodeStatusLine/statusline.sh' >> ~/.zshrc
```

---

## 📈 Usage Stats at a Glance

| Metric | Value |
|--------|-------|
| Total Repositories | 60+ |
| Total GitHub Stars | 12,000+ |
| Languages | Bash, Python, Go, Rust |
| Platforms | macOS, Linux, WSL2 |
| Features | Token tracking, Cost estimation, Git status, Context monitor, Rate limits, Prompt-cache, Multi-provider |

---

## 🏆 Top 10 by Stars

| Rank | Project | ⭐ Stars |
|------|---------|----------|
| 🥇 | [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) | 8,897 |
| 🥈 | [Piebald-AI/claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts) | 11,326 |
| 🥉 | [daniel3303/ClaudeCodeStatusLine](https://github.com/daniel3303/ClaudeCodeStatusLine) | 543 |
| 4 | [uppinote20/claude-dashboard](https://github.com/uppinote20/claude-dashboard) | 513 |
| 5 | [Nanako0129/coralline](https://github.com/Nanako0129/coralline) | 432 |
| 6 | [leeguooooo/claude-code-usage-bar](https://github.com/leeguooooo/claude-code-usage-bar) | 282 |
| 7 | [kcchien/claude-code-statusline](https://github.com/kcchien/claude-code-statusline) | 127 |
| 8 | [wolfdenpublishing/pyccsl](https://github.com/wolfdenpublishing/pyccsl) | 83 |
| 9 | [ChanMeng666/echook](https://github.com/ChanMeng666/echook) | 71 |
| 10 | [terryso/ccpet](https://github.com/terryso/ccpet) | 64 |

---

## 🔍 Search Keywords

> `claude code status line` · `claude code hud` · `claude statusline script` · `claude code terminal customization` · `claude code token counter` · `claude code cost tracker` · `claude code git status` · `claude code context monitor` · `claude code rate limit` · `claude code usage tracking` · `claude code prompt cache` · `claude code model info` · `claude code dashboard` · `claude code extension` · `claude code plugin` · `claude code terminal plugin` · `claude code bash script` · `claude code prompt status` · `claude code terminal增强` · `claude code cli tools`

---

## 📄 License

All listed repositories retain their original licenses. This collection is a curated index for discovery purposes.

Curated with ❤️ for the Claude Code community.

*Last updated: June 2026 — covers 60+ repositories across GitHub, 12,000+ combined stars.*
