# Plan Checklist

Use this checklist before presenting an implementation plan.

## 1) Scope Confirmation
- What exactly is the user asking for?
- Is the request planning-only or planning plus implementation?
- Which packages/nodes are in scope?

## 2) Docs Review
- Read relevant files in `docs/**`.
- Extract declared interfaces:
  - topics
  - services
  - actions
  - ownership/authority rules
- Note any explicit phase labels (current vs future).

## 3) Code Review
- Confirm runtime interfaces in `src/**`.
- Check `config/*.yaml` for topic/parameter names.
- Check launch files for wiring and runtime profiles.
- Check package manifests and CMake dependencies if interface types changed.

## 4) Gap Analysis
- Doc says X but code does Y.
- Code has behavior not documented.
- Ambiguous or missing ownership rules.

## 5) Plan Construction
- Break work into small phases.
- For each phase include:
  - objective
  - target files
  - expected diff summary
  - validation step
- Keep one clearly testable outcome per phase.

## 6) Risk and Validation
- List top risks (integration, mapping assumptions, runtime dependency gaps).
- Define validation method for each risk.
- Mark what cannot be validated in the current environment.

## 7) Open Questions
- Ask only blocking questions.
- If non-blocking, proceed with a documented assumption.
