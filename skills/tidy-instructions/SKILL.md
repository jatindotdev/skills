---
name: tidy-instructions
description: Audit Jatin's layered agent instructions (global ~/.agents/AGENTS.md, ~/Work/personal/AGENTS.md, each repo's AGENTS.md) for duplicates, rules in the wrong layer, stale facts, bloat and missing CLAUDE.md symlinks, then propose fixes as a diff. Use when Jatin says "tidy the instructions", "clean up AGENTS.md", or every few weeks.
---

# Tidy instructions

The layers and the rule for which layer a rule belongs in are in `~/.agents/AGENTS.md` ("Where instructions live", "Saving what you learn"). Read that first.

## Audit

1. **Collect the files:**
   - `~/.agents/AGENTS.md`;
   - `~/Work/personal/AGENTS.md`;
   - every `AGENTS.md` under `~/Work/personal/*` and `~/Work/personal/niduslabs/*`, skipping `node_modules`, `target` and `.git`.
2. **Check the links:**
   - `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md` are symlinks to `~/.agents/AGENTS.md`.
   - Every `AGENTS.md` has a sibling `CLAUDE.md` that is a symlink to it, not an `@AGENTS.md` import.
3. **Find problems:**
   - **Duplicates:** the same rule in two layers. Keep it in the broadest layer where it's true.
   - **Wrong layer:**
     - a rule about how Jatin works, sitting in a repo file → global;
     - something about one project, sitting in global or personal → that repo;
     - project state (what's next, decisions in flight) in any `AGENTS.md` → `STATUS.md` or `plans/`.
   - **Stale facts:** versions, IDs, paths, device names or commands that no longer match the machine or the repo. Check before calling one stale.
   - **Bloat:** global over about 150 lines, or any file over about 200. Suggest moving long sections into `docs/`.
   - **Contradictions** between layers.
   - **Leftovers in Claude's auto memory:** files in `~/.claude/projects/*/memory/` newer than 2026-11-01 (auto memory should be off). Move what's worth keeping into a layer.

## Propose, then apply

- Show one short table of findings: file and line, problem, proposed fix. Then show the exact edits as a diff.
- Change nothing until Jatin agrees. Then apply only what he approved.
- Commit repo files the way that repo's instructions say. Never commit anything into employer repos.
- Report the new line counts.
