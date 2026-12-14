# PRISM Core™ Plugin (`prism-core-plugin`)

> **PRISM Core™** is an explainable, constraint-governed decision control workspace for AI agents. Before an agent jumps to an answer, PRISM surfaces competing objectives, hard redlines, and unmeasured epistemic gaps (`None != 0`), while keeping humans in final approval control via the Web HUD.

> **Third-Party AI Model Notice**: When you use PRISM Core™ tools (`prism_open_session`, `prism_get_active_context`, `prism_inject_observation`, `prism_deepen_layer`, `prism_verify_output`), your workspace prompts, constraints, and draft summaries may be sent to **Google Gemini** (operated by **Google LLC** via the Google Gemini API), which generates the structured decision-field analysis, gap decomposition, and verification diagnostics returned to Claude.

---

## Quick Start

1. **Get Free Plan (30 credits/month)**:
   Sign in with Google at [PRISM Core™ Decision Lab](https://prism.stratixsoft.com/decision-lab) to receive **Free Plan (30 credits/month, reset on the 1st of each month)** (reading consensus and adding facts cost 0 credits).
2. **Connect in Claude**:
   - **Claude Official Directory**: [claude.ai/directory/connectors/prism-core](https://claude.ai/directory/connectors/prism-core)
   - **Claude Code**: Install this plugin from the Claude Directory or add the remote MCP endpoint `https://prism.stratixsoft.com/mcp/rpc`.
3. **Try a Prompt with a Redline**:
   > "Help me plan a new product launch. Hard redline: do not fabricate unmeasured budgets or conversion rates."

## Included Skills

- `prism-decision-os`: Problem framing, orthogonal trade-off axes, risk evaluation, and constraint-safe strategy options.
- `prism-handoff-sync`: Cross-AI decision space synchronization and multi-stage handoff (`STAGE_HANDOFF`).
- `prism-redline-audit`: Redline compliance checking and epistemic honesty verification (`prism_verify_output`).
- `prism-setup`: Onboarding and connection verification guide.

## Links & Support

- **Website**: https://stratixsoft.com/
- **Support**: https://stratixsoft.com/support (`phil.fan@stratixsoft.com`)
- **Privacy Policy**: https://stratixsoft.com/privacy
- **Terms of Service**: https://stratixsoft.com/terms
