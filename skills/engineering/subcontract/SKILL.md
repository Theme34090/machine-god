---
name: subcontract
description: Subcontract a task to one background orchestrator so the main session stays quiet. Use for /subcontract or when asked to run a build quietly in the background.
---

Fanning out workers directly from the main session floods the user's thread with intermediate wake-ups and blocks normal conversation. Delegating the entire build loop to **one** background orchestrator isolates all worker chatter inside that run: the main session stays free for the user and wakes up only when the work is done or a human decision is needed. When a detail is underspecified, bias toward keeping the main session quiet and responsive.

Defaults (override if the user names other models):
- **Orchestrator:** `claude-fable-5-2`
- **Workers:** `claude-opus-5-5`

## Main session

1. Clarify scope if anything is ambiguous; otherwise proceed.
2. Launch **one** async `delegate_task` on the orchestrator model (use `isolation: "worktree"` when another subcontract is already active in this workspace) with a self-contained, user-authorized brief (goal, constraints, workspace context, done criteria) that explicitly instructs it to:
   - Own the full loop: write the contract/briefs, spawn parallel workers on the worker model, run checks, review, and fix.
   - Keep all worker coordination inside its own run; return to the main session only with the final report or a blocker requiring a human decision.
3. Reply briefly with what was subcontracted and return control to the user. Wait passively for the wake-up.
4. On wake-up, verify the final report against the original request, note if an isolated worktree pushed commits ahead of this checkout or its dev servers, and summarize the result for the user.
