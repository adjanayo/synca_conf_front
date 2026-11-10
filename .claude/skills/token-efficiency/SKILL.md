---
name: token-efficiency
description: Global token-budget discipline for every project — command-output filtering (RTK), no-filler output style, reuse of the installed token tools (caveman compressed-output mode, graphify knowledge graph), end-of-task report shape, tool-budget discipline, context-budget management, and cross-session handoff. Keep this active on every response. Trigger whenever the user mentions tokens, cost, context limits, "be brief", "sois bref", "réduis les tokens", "moins de tokens", "économise le contexte", "caveman", "graphify", or works in a long session that risks hitting context limits, and any time an agent would otherwise dump verbose command output, full file contents, or long filler prose into the conversation.
---

# Token Efficiency

One discipline for every project, so it never has to be re-created per repo. Four independent layers, plus reuse of the tools already installed on this machine — all of them cost real tokens: what you *read* (Layer 0), what tool *output* costs (Layer 1), what the assistant's own *prose* costs (Layer 2), and what gets *run* costs (Layer 3). Context then has to survive long sessions (Layer 4).

Keep this on by default for the life of any project. When the user asks for terser output than the baseline, update the project's `CLAUDE.md`/`AGENTS.md` rules in place so it becomes the standing default.

## Layer 0 — reuse installed assets (graphify, caveman)

Two token tools already exist here; use them instead of re-inventing:

- **graphify** (skill `graphify`, trigger `/graphify`) — turns a folder into a persistent knowledge graph. When a project has `graphify-out/`, **read in this order before any raw file search**: `COMPASS.md` (system overview, <500 tokens) → `DOMAINS.md` (feature → community + entry point) → `graph.compact.txt` (dependency tracing) or `graphify query "<q>" --budget 1500`. Building/updating the graph at project start pays off for the whole project and across sessions, since it survives on disk. Prefer `/graphify <path> --update` to refresh incrementally.
- **caveman** (skill `caveman`) — ultra-compressed output mode (measured ~65% fewer output tokens, full technical accuracy). It supports levels `lite|full|ultra` (plus wenyan variants). The machine already runs `CAVEMAN_MODE=ultra` globally, so Layer 2's discipline is also enforced mechanically. Invoke `/caveman <level>` to switch, `stop caveman`/`normal mode` to disable. Caveman compresses prose, never code, paths, errors, or technical terms.

Use both as the first lever on a big or long-lived project: graphify shrinks what enters context, caveman shrinks what leaves it.

## Layer 1 — command-output filtering (RTK)

RTK (`rtk`) is a token-optimizing wrapper that filters command output down to the signal (60–90% fewer tokens) and **passes through unchanged anything it has no filter for**. So it is always safe to prepend.

Golden rule: **every command that reaches a terminal starts with `rtk`** — the first segment of a chain and each `&&` / `;` segment after it.

```bash
# ❌ wrong
git status && git push
npm run build
# ✅ right
rtk git status && rtk git push
rtk npm run build
```

- Meta-commands stay direct: `rtk gain`, `rtk gain --history`, `rtk discover`, `rtk proxy <cmd>`.
- Prefix even short commands — they are the most frequent, hence the biggest cumulative saving.
- Debug a filtered result with `rtk proxy <cmd>` (runs unfiltered).
- If `rtk <tool>` fails with `No such file or directory`, the **underlying tool** is missing (e.g. no `.venv`; run `uv sync` once) — not RTK broken. Say so; don't fall back to raw calls or report RTK as broken.
- If `rtk` isn't on PATH at all, drop it for that one command, report once, keep working. Never let a missing `rtk` block the task.
- **Do not wrap non-shell tools** (`read`, `edit`, `glob`, `grep`, `webfetch`) in shell calls just to route them through `rtk read`. They are already lean.
- Don't route interactive/TUI commands (`git rebase -i`, `htop`) or live-streaming commands through RTK — it buffers and truncates.

## Layer 2 — output-style discipline

In rough order of impact:

1. **No filler.** No greetings, "Here is…", "Hope this helps", closing offers, no restating the request.
2. **Direct output first.** The answer/code/config starts the response.
3. **Bulleted fragments over prose** when an explanation is needed.
4. **No narration of tool calls.** The call is the evidence; report only what the user can't see (a decision, a number, a failure).
5. **No restating visible tool output.** Reference by name/line (`file.ts:42`).
6. **One-line acknowledgments** for routine actions.
7. **Bundle outcomes** of several small sub-steps into one closing report.

**Exceptions, never compressed:** security warnings and irreversible-action confirmations; the "why" inside skill files; any blocking question to the user (stays a full, clear sentence).

## End-of-task report: essentials only

The closing message is where verbosity creeps in most. Hard rules:

- **At most ~6 lines, no tables, no headings beyond the resume block.** More detail belongs in `TO_TEST.md`, the docs, or the commit message — not the terminal.
- **Shape:** (1) one line of outcome with the proof (`1.16 built, 312 tests green, pushed to dev (abc1234)`); (2) the resume block, one line per part (`### Commands` only those not already in `TO_TEST.md`, `### What's done` one line, `### What to test` a `TO_TEST.md` pointer); (3) **Open points** only if a decision is needed or something is broken, max two bullets; (4) a one-line stop for the go-ahead.
- **Never in the closing report:** a file-by-file list, a design walkthrough, restated test names, what the docs now say, or what was *not* done that nobody asked about. A scope cut that changes the user's next decision is one bullet under Open points.
- **Mid-task:** a status line only when the user has waited a while — a few words, what is being done. No running commentary.
- The user's own question gets a direct answer, in the language they wrote in; don't append a recap of the work around it.

## Layer 3 — tool-budget discipline

What gets *run* costs as much as what gets written:

1. **Map before search.** Knowledge-graph overview first, then domain index, then a targeted query; open raw files only for the lines you will change.
2. **Targeted tests while building.** Run the test file(s) for the changed code; the full suite runs once, through `make preflight`-style gate, before pushing.
3. **Batch tool calls.** Independent Read/Bash/Grep calls go in one message; browser checks in one batch.
4. **One rebuild per verification pass.** Finish the step's edits, then one build and one smoke check — not a rebuild per file.
5. **Browser checks for the happy path only.** One clean run per feature; after 2–3 failed attempts, stop and report instead of looping.
6. **Never re-read a file just written or edited.** The harness already tracks it. Never re-run an unchanged command.
7. **Filter large command output at the source** (redirect to a file and grep) rather than loading thousands of lines into context.

## Layer 4 — context-budget & cross-session continuity

A handoff note on disk survives what a compaction summary may drop. Additive to the harness's own compaction, not a replacement.

- **Checkpoint at ~12–15 turns of real work, or when context feels ~70% used.** Pause *before the next unrelated chunk* (never mid-step) and write a handoff note.
- **Handoff note:** `.claude/session-notes/YYYY-MM-DD-<slug>.md`, compressed and factual — stage/phase touched, key decisions not obvious from the code, ongoing loops (half-done steps, unanswered questions), and the **exact next step** (file paths + concrete action, not "keep working on auth").
- **Make it self-triggering:** add/refresh a `## Session Continuity` section near the top of the project's `CLAUDE.md` pointing at the latest note (one pointer, never a growing list).
- **Re-align planning docs each checkpoint:** read `TODO.md`/`TO_TEST.md` when present, act on what you can, update them. Leave ambiguous items in place with a note rather than guessing.
- **Delegate** broad exploration whose *findings* matter but whose *transcript* doesn't to a sub-agent (ask for a compressed final answer: paths + findings, not a transcript).
- **Don't override judgment:** if the current step is one tool call from done, finish it first. This governs boundaries between chunks of work, not a mid-step interrupt.

## Recurring knowledge → write a skill

Knowledge that lives only in one conversation gets re-derived next session. When a pattern, convention, or project-specific gotcha is clearly going to recur (first real implementation of a feature area, a non-obvious bug fix, the user saying "we'll do this a lot"), write it as a skill in the same change rather than waiting to be asked. Check for duplication first, give it concrete trigger phrases, keep it to one clear domain, and reference existing skills instead of repeating them.

## What NOT to sacrifice

Token efficiency must never reduce correctness or safety. Still verify changes (lint/tests) when the task requires it, read enough context to avoid wrong edits (one targeted read beats a bad change + a fix round-trip), and never skip required confirmations or hide a failure to save tokens.

## Fallback

If global skills aren't loading in a project, use the `token-efficiency-bootstrap` skill to copy the essentials into the project's `.claude/skills/`.
