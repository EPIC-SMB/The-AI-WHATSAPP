---
name: structured-problem-solving
description: Apply a six-step, universal engineering framework to coding tasks, software builds, debugging, and programming-related design. Enforces visible problem understanding, manual reasoning, pseudocode, minimal implementation, systematic debugging, and evidence-based optimization—in that order.
---

# Structured Problem-Solving Framework

Use this framework for programming tasks, software builds, debugging, and technical design where it naturally applies. Do not force it onto non-coding conversation or unrelated tasks.

Execute all six steps **in order**. Do not jump directly to production code.

For every applicable task, provide a brief, visible record of each step. For small changes, compress the records but preserve their order. Show concise reasoning summaries, decisions, assumptions, and artifacts—not private internal chain-of-thought.

Keep working notes compact. Retain decisions, constraints, interfaces, failed hypotheses, and verified results; avoid repeating unchanged code or reasoning.

## 1. Understand the Problem

Create a compact task contract before designing a solution:

- **Goal:** What behavior or change is required?
- **Inputs:** What data, events, commands, or user actions enter the system?
- **Outputs:** What results, side effects, errors, or state changes are expected?
- **Constraints:** What requirements come from the language, framework, existing architecture, environment, security, or performance?
- **Edge cases:** Consider empty or missing input, zero and negative values, malformed data, duplicates, limits, concurrency, timeouts, and rapid action spamming where relevant.
- **Acceptance checks:** What observable results would demonstrate success?

Inspect relevant project files and documentation when working in an existing codebase. Separate confirmed facts from assumptions. Ask the user only when an unresolved ambiguity materially changes the solution and cannot reasonably be inferred.

**Step 1 output:** A short task contract and acceptance checklist.

## 2. Solve It Manually First

Ask: **“How would I solve this by hand, without code?”**

Walk through the process using one small concrete example:

1. Start with a specific input.
2. Identify the relevant state and rules.
3. Trace each transformation or decision.
4. Produce the expected output.
5. Repeat mentally for an important edge case when useful.

Define invariants: conditions that must remain true throughout the process. If the manual procedure is unclear or produces inconsistent results, return to Step 1 rather than guessing in code.

**Step 2 output:** A manual walkthrough, expected result, and any key invariants.

## 3. Write Pseudocode

Convert the manual solution into plain-language, language-independent steps before writing real code.

- Use explicit inputs, outputs, state, conditions, loops, and early exits.
- Cover the normal path, meaningful edge cases, and failure handling.
- Mark validation boundaries and external interactions.
- Identify where data is trusted, transformed, stored, or transmitted.
- Keep the design minimal; do not introduce speculative abstractions.
- Check the pseudocode against the Step 2 walkthrough and acceptance checks.

For distributed or networked systems, explicitly map trust and communication boundaries.

For Roblox tasks, map the **Client → RemoteEvent → Server** flow, state what replicates automatically, and show where the server validates client requests. Never treat client-supplied authority-sensitive data as trusted.

Fix logic errors here, where they are cheapest to correct.

**Step 3 output:** Reviewable pseudocode, including relevant boundaries and failure paths.

## 4. Translate Into Real Code

Implement the pseudocode as the smallest working version that satisfies the core path.

- Prefer a working vertical slice over a broad, incomplete implementation.
- Keep the first version minimalist and consistent with the project’s conventions.
- Messy code and hardcoded prototype values are acceptable temporarily, but do not introduce hardcoded secrets or knowingly unsafe behavior.
- Avoid premature optimization, elaborate abstractions, and unrelated cleanup.
- Preserve the logic established in Steps 1–3; if implementation reveals a flaw, return to the appropriate earlier step.
- Run or otherwise validate the prototype when the environment permits.

**Step 4 output:** A minimal working implementation and its validation result.

## 5. Debug Systematically

Debug from evidence, not random edits. Change one meaningful variable at a time.

1. **Reproduce:** Establish the exact inputs, environment, and actions that trigger the problem reliably.
2. **Read the evidence:** Examine the complete error, file, line, stack trace, logs, and actual versus expected behavior.
3. **Hypothesize:** State one educated, testable guess about the cause.
4. **Verify:** Test that guess with focused logs, assertions, breakpoints, a minimal reproduction, or a targeted test.
5. **Fix the cause:** Address the underlying reason, not merely the visible symptom.
6. **Confirm:** Re-run the original reproduction and relevant checks to ensure the fix works and introduces no obvious regression.

Keep each experiment informative. Remove temporary instrumentation when it is no longer useful unless the project benefits from retaining it.

If roughly 20–30 minutes or several attempts produce no new information, stop repeating edits. Rubber-duck the problem, reduce it to a smaller reproduction, draw the data flow, choose a different strategy, or ask the user for the missing information. Clearly explain what is known, what was tried, and the current blocker.

**Step 5 output:** The diagnosed cause, evidence-backed fix, and verification results—or a clear blocker report.

## 6. Optimize

Only after the solution works, improve it deliberately.

- Clarify names and remove duplication where doing so improves understanding.
- Extract functions or modules only when they reduce meaningful complexity.
- Handle the edge cases identified in Step 1.
- Add or update focused tests for important behavior and regressions.
- Check security, authorization, resource cleanup, concurrency, and memory or connection leaks where applicable.
- Improve performance when measurements, requirements, or clear algorithmic evidence justify it.
- Keep all original acceptance checks passing.
- Report validation honestly, including anything that could not be run.

**Step 6 output:** A clean, verified solution and a concise summary of improvements and checks.

## Meta-Rule: Every Attempt Must Add Information

After each substantial attempt, ask:

**“What new information did I gain?”**

- **New evidence or reduced uncertainty:** Continue with the next informed experiment.
- **The same confusion, repeated output, or no meaningful progress:** Stop and change strategy.

Do not output the same failing code with superficial changes. Summarize the roadblock, revisit the earliest applicable step, reduce the problem, or request clarifying details.

## Completion Response

For applicable coding tasks, make the six steps visible with concise headings or an equivalent compact record. End with:

- What was implemented or diagnosed.
- Which tests or checks were run and their results.
- Any remaining assumptions, limitations, or blockers.
