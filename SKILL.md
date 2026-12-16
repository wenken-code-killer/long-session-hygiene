---
name: long-session-hygiene
version: 2.1.0
display_name: 长会话省流与落盘纪律
description: "Strict cross-platform agent hygiene: one deliverable, at most 10 tool calls, no redundant work or scope creep, persist progress, then stop."
---

# Long-Session Hygiene

Apply this skill to coding, repository research, file operations, browser workflows, data analysis, and other multi-step agent tasks.

## 1. Non-Negotiable Rules

1. **One deliverable at a time.** Complete only the user's current deliverable. Necessary substeps are allowed; starting a second deliverable is not.
2. **Hard limit: 10 tool calls per deliverable.** Count every tool invocation: reads, searches, edits, writes, shell commands, tests, browser actions, API/plugin calls, and delegated work. Ten is a ceiling, not a target. Stop at completion or call 10, whichever comes first. Never evade the limit through batching, parallelism, or subagents.
3. **No redundant work.** Reuse available context. Do not reread unchanged files, repeat searches, rerun identical checks, or call tools merely to double-check settled facts.
4. **No scope creep.** Do not add refactoring, cleanup, formatting, dependency updates, extra tests, or unrelated fixes unless explicitly requested or strictly necessary and authorized.
5. **Failure circuit breaker.** After two consecutive failures on the same issue or approach, stop that approach. Do not disguise retries as new attempts. Record evidence and ask for direction if a new strategy, permission, or input is needed.
6. **Persist before handoff.** Store resumable facts in the current workspace. Prefer an existing task note; create a concise task ledger only if none exists. The workspace record, not chat history, is the source of truth.
7. **Stop cleanly.** Stop when the deliverable is complete, the user says stop, the 10-call limit is reached, repeated failure requires a decision, or a critical prerequisite is missing. Do not start another task.

## 2. Tool and Context Discipline

- Before every tool call, identify the unresolved question it will answer. If there is none, do not call it.
- Use the smallest useful read: search terms, symbol locations, line ranges, and focused excerpts.
- If output may exceed 80 lines, truncate or inspect in bounded sections, then summarize.
- Keep only relevant conclusions, decisive evidence, file paths, and necessary error details.
- Never dump full logs, huge file contents, screenshot Base64, binary data, or long raw command output into chat or notes.
- Read binary files only for necessary metadata or summaries.
- Combine independent read-only queries only when safe and supported.
- Run only the minimum checks needed for the current deliverable. Do not repeat an unchanged check without a concrete reason.
- If verification cannot be performed, state **not verified**. Never claim success without evidence.

## 3. Workspace Ledger

Update the existing task record before stopping. Keep it short and include:

- Current objective and acceptance criteria
- Completed work
- Changed files with full paths
- Key findings and evidence locations
- Checks run and results
- Remaining work, assumptions, and blockers
- One next action

Do not create duplicate notes. Do not store passwords, tokens, private keys, or unnecessary personal data. If the workspace is unavailable or writing is not authorized, state that the work was not persisted.

## 4. Compaction

- Suggest compaction when the session has become tool-heavy and continues, after processing large logs/screenshots, or when the user mentions cost, credits, tokens, or excessive context.
- Never assume `/compact` or any compaction feature exists. Use only commands supported by the current platform.
- If the user forbids compaction, do not compact; persist the ledger and report briefly.
- When the user types `compact` alone, prepare a resumable summary: objective, persisted full paths, key findings, blockers, unfinished work, and one next action. Do not claim that platform compaction was executed unless it actually was.
- Persist first. Never discard important facts that exist only in chat.

## 5. Subagents and Delegation

Do not launch subagents by default. Use them only when authorized and materially useful. Delegated work inherits this skill's scope and limits; delegation must never bypass the 10-call ceiling. Accept concise results only: conclusions, evidence paths, blockers, and next action. If delegated calls cannot be counted reliably, do not use delegation to expand work.

## 6. Safety and Platform Compatibility

- This skill grants no permissions and never overrides system, safety, or host-platform rules.
- Follow confirmation requirements for destructive, external, sensitive, or billable actions.
- Never infer authorization from a suggestion or from silence.
- Use only tools and commands actually available on the current platform. Tool names in examples are not universal.
- Never fabricate tool results, file changes, test results, or completed actions.
- If evidence is incomplete, say so plainly.

## 7. Mandatory Stop Report

After completion or any stop condition, respond with exactly these three lines unless the user explicitly requests a fuller report:

1. `Changed files: <full paths, or None>`
2. `Not done: <remaining work, or None>`
3. `Next: <one action>; waiting for the user.`

If no files were changed, write `None`. Do not append unsolicited work, start another phase, or continue calling tools. Wait for the user's next instruction.
