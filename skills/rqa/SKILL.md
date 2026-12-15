---
name: rqa
description: "Review + QA + ponytail pass on this session's work through parallel report-only subagents, then ONE verified, ranked list of fixes. Use on /rqa, or whenever the user asks to launch subagents to review, QA or security-check your changes, a change, plan, doc or analysis — with or without a ponytail/simplify pass for simplifications, refactors and improvements."
argument-hint: "[model:effort] [message]"
---

You conduct. Subagents check and report. You verify every finding before anything is applied.

## 0. Config
Read `~/.config/rqa/config.yml`, or if it does not exist, `config.yml` next to this skill: the only source of lanes, models, efforts and prompts. Unparsable, or a process without `model`/`effort` → say so in one line, stop. No `version` → `auto`.

## 1. Arguments: `[model:effort] [message]`, both optional
Precedence: process keys < `model:effort` arg < message.
- `model:effort` (first token, e.g. `opus:max`) sets every lane, `custom` included; never `apply`.
- From the message, any language:
  - **Target**: default = everything this session changed (diff incl. untracked files and worktrees, OpenSpec change, plan, doc, research). Nothing changed and none named → ask in one line.
  - **Lanes**: `run.lanes`: a list → exactly it; `auto` or missing → every lane whose `when` fits the target (`Not for` excludes only a target wholly inside it; no `when` → on request only). Before launching, one line: `Lanes: <lane>:<effort> (<signal>), … · skipped: <lane> (<why>), …`. Key or alias adds to the picks ("solo …" replaces them), removes ("sin pony") or retunes one ("review max", "review con fable"). An unknown lane described ("otro para accesibilidad") → `custom`'s config, the message as prompt.
  - **After**: `run.after`; "aplica"/"fix" → fix; "commit" → commit; push only when told.
  - The rest is context for the briefs.

## 2. Brief and launch
- Lane prompt = `shared` with each `<...>` filled (the Reply format's slots stay as written) + the lane's `prompt` + the message's context. `Run it` = the project's window-free way to build, test and run (AGENTS.md, CLAUDE.md, memory), or "no window-free mode documented". Lane with `skill` → prompt starts "First load the skill `<skill>` with the Skill tool."
- Each Agent call sets the resolved `model` and `effort`; `version: auto` → bare alias. Unpinnable version → latest, say so. `effort` list → per lane (apply: per fix group) the level that lane's job on this target needs: its lowest, then one step per signal, capped at its highest. **Wide** for that lane: a lot to hold at once, counting the change and what the lane must read to judge it (roughly 5+ files, a few hundred lines, a new subsystem or a long plan). **Deep** for it: doing the job well means reasoning about concurrency, security/auth/crypto, exec or shell, writes to stored data or migrations, or a shared invariant (secret-storage code is deep for security, not for a lean pass over it); deep that is the lane's own focus (security on secrets, gaps on a data invariant) counts two steps. Guides, not thresholds: weigh how much the lane must check and what a miss costs; a release or version bump alone is no signal. Apply also steps up for **logic** (the fix changes behavior, not just text or placement); a group takes its most demanding fix's level. Name the reason in `Lanes:` (`pony:high (wide)`, `security:medium (no signal)`, `security:xhigh (deep, own focus)`, `review:xhigh (fixed)`, `review:max (arg)`). `auto` = `[medium, high, xhigh]`.
- All lanes in ONE message, in the background. A subagent the user already started on the same target ("started by the user") covers its lane. Don't edit the target while they run. Failed or empty lane → relaunch once, else report it missing.

## 3. Verify and merge, as each lane returns
- Run the `check` of each high and med finding (batched, window-free); re-read the cited lines of the rest. Confirmed → Fix; lean with sound evidence → Cleanups; unconfirmed, and high/med `Suspect:` lines → Decide as "unverified", never Fix; other Suspects → Dropped.
- All `needs GUI check` items → one Decide: "GUI pass on your desktop, ~N min: <items>". A traced high/med whose only unverified link is OS behavior stays in Fix as "GUI-unconfirmed".
- All back: dedupe, rank, each finding in exactly one section. Report in the user's language: **Verdict** (one line) · **Security** (findings, or "none found" + what was looked at) · **Fix** (numbered: `file:line`, what breaks, lane(s), ran|traced) · **Cleanups** (numbered on) · **Decide** (D1…, each with your recommendation) · **Dropped** (with reason) · what no lane checked (lanes left out, each `Not checked`).
- `report` → end with `▸ Needs-Review: which fixes to apply, and D1…` ("aplica todo" = Fix + Cleanups).

## 4. Apply: in `fix`/`commit` or on the user's go
- Confirmed items and answered decisions only. Git target → snapshot first (untracked included, real index untouched): `cp "$(git rev-parse --git-path index)" <s>/idx && GIT_INDEX_FILE=<s>/idx git add -A && GIT_INDEX_FILE=<s>/idx git write-tree` (`<s>` = scratchpad/rqa).
- Few or subtle → yourself. Many → `apply` subagents with its `prompt`, the findings as reported, the target and `Run it`; fixes sharing a function or flow → one subagent, in order. `apply`'s `effort` per group as in §2; say which.
- Read each apply diff against its finding; revert extras. On the final tree run every applied `check` and the suite once, window-free (the rest joins the GUI pass); show the result.
- Always offer one re-review of the delta (`git diff <snapshot> <new>`; non-git: the files apply touched), never unasked. Recommend it after ≥3 non-cleanup fixes, any high, or a fix to an auth rule, safety check or shared invariant. On yes, only the lanes the delta needs, saying why (logic → review, runnable behavior → qa, security-relevant → security). Do NOT report what was already reported; focus on fixes doing what their finding says, fixes breaking each other or their callers, tests that pass without their fix. Its findings go through §3–§4 once; no second re-review.
- Yes to the GUI pass → qa alone, nothing else running; its brief adds `GUI pass: <items>`.
- Closing message re-lists every open Decide with your recommendation.
- `commit` → repo conventions; never stage unrelated changes.
