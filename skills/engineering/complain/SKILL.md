---
name: complain
description: Log codebase friction from this session for a fixer agent.
---

# Complain

Log the friction this repo caused you this session. A fixer agent will read the log later without your context, so each entry must stand alone: reproducible from the entry, fixable without asking you.

**Friction** is anything in the repo that cost you a wasted step: a misleading name, a stale doc, a command that fails without saying why, a test needing undocumented setup, two paths doing one job, a convention learned only by breaking it. Log friction you actually hit, while the evidence is still in your context. The repo is the target; your own slips and the harness belong elsewhere. No complaints is a normal, acceptable outcome: say so and stop.

## Steps

1. Locate the log. Worktrees share the origin remote, so they share the log.
   ```bash
   repo=$(basename -s .git "$(git remote get-url origin 2>/dev/null || dirname "$(git rev-parse --path-format=absolute --git-common-dir)")")
   log=~/.agents/complaints/$repo.md; mkdir -p "${log%/*}"; touch "$log"
   ```
2. Record where you are: `git rev-parse --short HEAD`, `git branch --show-current`, and `gh pr view --json url,state -q '.url+" "+.state'` if the branch has a PR. Check each friction against the default branch (`git show origin/<default>:<path>`), since friction that lives only on an unmerged branch disappears if its PR closes.
3. Read the log. Friction already logged gets a line under its entry: `- +1 YYYY-MM-DD: <one-line new evidence>`. The fixer ranks by +1 count.
4. Append one entry per new friction:
   ```markdown
   ## YYYY-MM-DD · <symptom, greppable>
   - **Hit:** what you tried, what happened. Exact error text.
   - **Where:** `path:line`, command, or doc.
   - **Seen at:** `<short SHA>` on `<branch>`, plus the PR URL when the branch has one. Say whether the friction is also on the default branch.
   - **Cost:** concrete units: tool calls, wrong edits, reruns.
   - **Fix guess:** optional, one line. The fixer decides.
   ```
5. Reply with each entry's title (new or +1) and the log path.

Done when every friction that cost you a wasted step is a new entry or a +1.

## Writing for the fixer

- Evidence, not adjectives. "Confusing" tells the fixer nothing; "`getUser` writes to the DB (`src/user.ts:42`)" is fixable.
- One friction per entry.
- **Seen at** gives the fixer the exact tree to read (`git show <SHA>:<path>`). For a fixer: when an entry says the friction is only on a PR branch and that PR closed unmerged, drop the entry instead of fixing it.
- The title names the symptom, so the next agent's grep finds it before they write a duplicate.
