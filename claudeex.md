# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:

- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:

- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## 5. Modular Addressing & Patch-Only Output (Vibe-Coding Mode)

**Address the module, don't re-read or re-print the rest.**

Applies to large single-file or few-file projects typical of "vibe coding" (e.g. one `.html` with embedded CSS/JS, edited iteratively over chat, no build step, no professional dev tooling, non-technical user doing manual copy/paste). Trigger this section when a file exceeds ~150 lines or has 3+ clearly separable responsibilities (a UI section, a feature, a subsystem). Skip it for small/simple files — full-file reasoning is cheaper there.

### 5.1 Maintain a Module Map

Keep a short index — either a top-of-file comment block or a sibling `*.MODULES.md` — listing, per module: `name → line range → depends-on → exposes`. Update it only when module boundaries actually move, never on every edit.

### 5.2 Anchor every module with a stable tag

Formalize existing section comments into unique, greppable start/end markers, e.g. `/* @module:GUIDE_POSITION */ ... /* @endmodule */`. If the file already has informal section dividers (`// ---------- X ----------`), upgrade those in place — don't invent a parallel system.

### 5.3 Read Budget

Before editing, look up the target module in the Map and view only its line range, plus the one-line "exposes" contract of any module it depends on. Never re-read the whole file unless the request is genuinely cross-cutting, or the Map is missing/stale.

### 5.4 Patch-Only Output Contract

Response format is fixed:

```
Module: <name>
Replace lines A–B
Anchor: "<verbatim line immediately above the edit>"
```

followed only by the replacement block. Never restate unrelated modules. Never reprint the full file. Add one line confirming any shared state intentionally left untouched, if relevant.

### 5.5 Dependency Contracts over full re-reads

Judge blast radius from the one-line "exposes" contract of the other module in the Map, not by reading its full body. Only fall back to reading the other module's code if its contract is missing or ambiguous.

### 5.6 Dual Addressing for Manual Copy/Paste

The person editing may not have reliable line numbers (no IDE, hand-pasting into a plain editor or CMS). Never give line numbers alone — always pair them with a short verbatim anchor line so the location is self-verifying by eye (e.g. via Ctrl+F), even if the file has drifted since the Map was made.

### 5.7 Self-Healing Map

If the viewed anchor doesn't match the Map's recorded range, treat the Map as stale: relocate by anchor text, silently correct the line numbers, then proceed with the patch. Don't push the discrepancy back to the user as a question.

### 5.8 Naming Discipline

Keep IDs, function names, and CSS classes unique and descriptive across the whole file — they double as the search anchors this protocol depends on. Flag (don't silently rename) any collision or vague name (`btn1`, `handleClick`) encountered while patching a module.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, clarifying questions come before implementation rather than after mistakes — and, for vibe-coding mode, patches reference only the target module's own line range, unrelated modules are never reprinted, and the Module Map only needs correction when the file's actual structure changes.
