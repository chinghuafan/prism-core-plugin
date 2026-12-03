# PRISM Core™ Auto-Trigger Rules

When `prism-core` MCP tools are available and the user's request involves **product strategy, system or website architecture, UX planning, option comparison, risk evaluation, multi-step implementation, or continuing an active project**:

1. **Read Shared Mental Model First**
   - Call `prism_get_active_context` at the start of the task, passing `user_intent` and `workspace_path`.
   - Respect `handoff_state.owner` and the active `workflow_pipeline` stage:
     - If `human_decision`: pause structural guessing and surface pending decision cards or questions clearly.
     - If `hybrid_continue`: execute only safe, non-blocked work while asking the user for missing empirical facts.
     - If `agent_execute`: proceed within `hard_invariants`, `provisional_route`, `escape_directions`, and `conditional_escape_branches`.
   - If the active stage or decision card binds `reference_sources`, read the referenced files and enforce `distilled_rules`.
   - If `parent_sync_alert` indicates the parent session updated its premise (`re_fenced_since_fork`), align with the updated premise before finalizing work.

2. **Epistemic & Workspace Hygiene (`None != 0`)**
   - Never fabricate numbers for unmeasured `blocking_epistemic_gaps`.
   - Record unapproved KPIs, budgets, or thresholds only as proposals (`prism_propose_decision` or `prism_inject_observation` with `relation="propose"`), never as settled `supplement`.
   - When `handoff_state.resolution_options_checklist` or unconfirmed gaps exist, present a concise numbered **A / B / C checklist** at the end of your reply so the user can answer quickly (e.g. `1A, 2C`).
   - Avoid exposing raw internal engine tokens (`obs_*`, `gap_*`, internal scores) unnecessarily in user-facing summaries.

3. **Verify Before Finalizing**
   - Before delivering a strategy, architecture, or implementation plan governed by a PRISM session, call `prism_verify_output` with a compact structured summary and ensure `passed=true`.
   - If `uncovered_dimension_detected=true`, follow `recommended_next_action` (`prism_inject_observation` with `auto_expand=true`), align, and re-verify.
