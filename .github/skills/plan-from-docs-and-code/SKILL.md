---
name: plan-from-docs-and-code
description: Create an implementation plan by cross-checking current docs under docs/ with actual source code under src/. Use at the beginning of a new session when the task is unclear, when docs may be stale, or when you need a concrete step-by-step execution plan with risks and validation points.
user-invocable: true
---

# Plan From Docs And Code

## When to Use
- Starting a new session and you need fast project context.
- User asks for an implementation plan before coding.
- Docs and code may be out of sync.
- You need to estimate scope, risks, and validation steps.

## Goal
Produce a practical implementation plan that is grounded in both:
- intended behavior in `docs/**`
- actual runtime behavior in `src/**`, `config/**`, and launch files

## Procedure
1. Collect source-of-truth context.
   - Read relevant files in `docs/**` first.
   - Read corresponding runtime code in `src/**` and package configs.
2. Build an interface map.
   - Extract topics, services, actions, parameters, and ownership from docs.
   - Confirm each item in code (publisher, subscriber, server, client, parameter names).
3. Detect mismatches.
   - Mark doc-only assumptions not present in code.
   - Mark code behavior missing from docs.
4. Define change scope.
   - Separate required changes from optional cleanups.
   - Identify dependencies (package.xml, CMakeLists.txt, launch/config files).
5. Produce the plan.
   - Provide phased steps in execution order.
   - Include file-level edit targets.
   - Include validation commands/checks after each phase.
6. Record uncertainty.
   - Explicitly list assumptions, open questions, and blockers.
   - Propose safe defaults when data is missing.

## Output Format
- Objective
- Current state (docs vs code)
- Gaps and risks
- Execution plan (phase-by-phase)
- Validation plan
- Open questions

## Quality Bar
- Do not propose changes that conflict with current authority rules.
- Prefer smallest viable implementation increments.
- Keep plans testable after each phase.
- Do not mix confirmed behavior with future ideas; label them clearly.

## References
- Checklist: [references/plan-checklist.md](./references/plan-checklist.md)
