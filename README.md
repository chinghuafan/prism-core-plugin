# PRISM Core™ Plugin & Skills (`prism-core-plugin`)

> **PRISM Core™** is an explainable, constraint-governed decision control workspace for AI agents (Antigravity, Gemini CLI, Claude Code, OpenAI Codex, ChatGPT, and Cursor). Before an agent jumps to an answer, PRISM surfaces competing objectives, hard redlines, and unmeasured epistemic gaps (`None != 0`), while keeping humans in final approval control via the Web HUD.

This repository contains **portable plugin manifests, OAuth 2.1 remote MCP routing (`https://prism.stratixsoft.com/mcp/rpc`), and auto-triggered workflow skills** (no backend engine source code is included).

> **Third-Party AI Model Notice**: When you use PRISM Core™ tools (`prism_open_session`, `prism_get_active_context`, `prism_inject_observation`, `prism_deepen_layer`, `prism_verify_output`), your workspace prompts, constraints, and draft summaries may be sent to **Google Gemini** (operated by **Google LLC** via the Google Gemini API), which generates the structured decision-field analysis, gap decomposition, and verification diagnostics returned to your assistant.

> **Distribution Note**: Publishing this GitHub repository allows developers to install and test the plugin locally or via CLI, independent of third-party marketplace review status.

---

## English Guide

### 1. Quick Start (3 Minutes)

1. **Get Free Plan (30 credits/month)**:
   Sign in with Google at [PRISM Core™ Decision Lab](https://prism.stratixsoft.com/decision-lab?utm_source=github&utm_medium=readme&utm_campaign=sprint_7d) to receive **Free Plan (30 credits/month, reset on the 1st of each month)** (reading consensus and adding facts cost 0 credits).
2. **Connect or Install**:
   - **Claude Official Directory (1-Click)**:
     [claude.ai/directory/connectors/prism-core](https://claude.ai/directory/connectors/prism-core)
   - **Antigravity CLI**:
     ```bash
     agy plugin install https://github.com/chinghuafan/prism-core-plugin
     ```
   - **Multi-client setup script (Antigravity / Gemini CLI / Claude Code / Codex)**:
     ```bash
     curl -fsSL "https://prism.stratixsoft.com/api/decision-lab/install-plugin.sh" | bash
     ```
3. **Test in a New Conversation**:
   Try a natural-language prompt with a strict redline:
   > "Help me plan a new product launch. Hard redline: do not fabricate unmeasured budgets or conversion rates."
   PRISM will surface unconfirmed gaps, compute constraint-safe trade-off routes, and sync with the Web HUD for review and approval.

### 2. Included Skills

- `prism-decision-os`: Problem framing, orthogonal trade-off axes, risk evaluation, and constraint-safe strategy options.
- `prism-handoff-sync`: Cross-AI decision space synchronization and multi-stage handoff (`STAGE_HANDOFF`).
- `prism-redline-audit`: Redline compliance checking and epistemic honesty verification (`prism_verify_output`).
- `prism-setup`: Onboarding and connection verification guide.

### 3. Links & Support

- **Website**: https://stratixsoft.com/
- **Support**: https://stratixsoft.com/support (`phil.fan@stratixsoft.com`)
- **Privacy Policy**: https://stratixsoft.com/privacy
- **Terms of Service**: https://stratixsoft.com/terms
- **Optional macOS Companion App**: [macOS Download & Setup Guide](https://stratixsoft.com/prism-app.html) (unsigned beta v0.2.0, optional).

---

## 繁體中文說明

> **PRISM Core™** 是為多個 AI 代理（Antigravity、Gemini CLI、Claude Code、OpenAI Codex、ChatGPT、Cursor）而建的**可解釋分層幾何決策控制內核**——在 AI 動手給答案前，先展開競爭目標、風險紅線與未量測缺口（`None ≠ 0`），並讓人類透過 Web HUD 掌握最終拍板與驗收主權。

本倉庫為 **純設定檔與自動觸發 Skill 外掛**（含 Remote MCP 路由 `https://prism.stratixsoft.com/mcp/rpc`），不包含後端核心引擎原始碼。

> **第三方 AI 模型使用聲明**：當您使用 PRISM Core™ 工具時，您的決策空間需求、約束條件與草稿摘要可能會傳送至由 **Google LLC** 營運的 **Google Gemini** 模型（透過 Google Gemini API），由該模型產出結構化決策場分析、缺口拆解與紅線診斷結果並回傳給您的 AI 助理。

> **誠實狀態說明**：公開本 GitHub 倉庫代表開發者可自行下載或透過腳本掛載設定，**不等於**所有第三方官方 AI 市集已完成上架審查。

### 一、3 分鐘首次體驗（Quick Start）

1. **取得 Free 免費版額度（Web HUD）**：
   前往 [PRISM Core™ Decision Lab](https://prism.stratixsoft.com/decision-lab?utm_source=github&utm_medium=readme&utm_campaign=sprint_7d)，使用 Google 帳號登入即可獲得 **Free 免費版（每月 30 點決策額度，每月 1 日重置）**（讀取共識與補充事實為 0 點）。
2. **連線或安裝本機 AI 代理與 Skills**：
   - **Claude 官方目錄一鍵加入**：
     [claude.ai/directory/connectors/prism-core](https://claude.ai/directory/connectors/prism-core)
   - **Antigravity CLI**：
     ```bash
     agy plugin install https://github.com/chinghuafan/prism-core-plugin
     ```
   - **跨工具一鍵掛載腳本（Antigravity / Gemini CLI / Claude Code / Codex）**：
     ```bash
     curl -fsSL "https://prism.stratixsoft.com/api/decision-lab/install-plugin.sh" | bash
     ```
3. **重開 AI 對話視窗並實測一個含紅線的真實決策**：
   直接以自然語言輸入（無須背誦指令）：
   > 「幫我規劃一個新產品上線方案，硬性紅線是不准捏造未實測的預算與轉換率。」
   觀察 AI 自動呼叫 PRISM Core™ 標出待確認缺口並生成幾何圍欄，最後至 Web HUD 完成審視與拍板。

### 二、包含的自動化技能（Skills）
- `prism-decision-os`：問題拆解、幾何張力場展開、風險評估與方案取捨
- `prism-handoff-sync`：跨 AI 決策空間同步與階段接力交棒（`STAGE_HANDOFF`）
- `prism-redline-audit`：紅線合規審查與認識論誠實把關（`prism_verify_output`）
- `prism-setup`：首次連線與環境驗證引導

### 三、進階桌面輔助工具（選配）
- 若您使用 macOS 且需要原生的狀態列通知與剪貼簿熱更新，可於完成首次 Web HUD 體驗後前往 [macOS 下載與連線指南](https://stratixsoft.com/prism-app.html)（目前 v0.2.0 為未簽署測試版，選配使用）。
