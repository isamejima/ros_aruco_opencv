---
name: doc-sync-after-interface-change
description: 'Update project documentation after interface or architecture changes. Use when topics, message types, services, actions, launch behavior, node authority, or runtime data flow change and docs under docs/ must be synced with source code. Also use when a refactor changes publishers, subscribers, parameters, or message types and the agent should search for stale documentation, update affected tables/notes/diagrams, and summarize the deltas.'
user-invocable: true
---

# Doc Sync After Interface Change

## When to Use
- ROS topic names changed
- Message type changed, such as `JointState` to `JointTrajectory`
- Publisher/subscriber ownership changed
- Launch or authority flow changed
- Node graph, architecture notes, or topic tables may be stale

## Goal
Keep `docs/` aligned with the actual implementation so that topic tables, node graphs, interface policies, and operational notes reflect the current source of truth.

## Procedure
1. Identify the runtime source of truth.
   - Read the changed node implementations in `src/**`.
   - Read package config files in `config/*.yaml` and relevant launch files.
2. Extract the exact interface delta.
   - Compare old and new topic names.
   - Compare message/service/action types.
   - Check whether publisher authority or bridging behavior changed.
3. Search documentation for stale references.
   - Search `docs/**` for old topic names, old message types, and affected node names.
   - Use the checklist in [references/doc-sync-checklist.md](./references/doc-sync-checklist.md).
4. Update documents with the smallest correct edits.
   - Fix topic tables first.
   - Fix architecture / node graph notes next.
   - Fix policy sections, command-authority notes, and migration notes last.
5. Verify consistency.
   - Ensure every doc uses the same topic names and types.
   - Ensure “current implementation” statements match runtime code, not future plans.
6. Summarize what changed.
   - Call out updated files.
   - Mention any unresolved ambiguity or places still intentionally future-facing.

## Output Expectations
- Update only the docs affected by the actual code delta.
- Preserve long-term roadmap notes, but clearly distinguish current behavior from future target behavior.
- Prefer concrete statements like topic names, message types, and node ownership.

## Common Checks
- Published Topics table in `docs/topics_and_services.md`
- Edge-by-edge interface policy in `docs/topics_and_services.md`
- Authority rules and deployment-profile notes
- `docs/node_graph.md` notes for runtime behavior vs target architecture
- `docs/architecture.md` if package responsibilities or deployment assumptions changed

## Validation
After doc edits, run a text search for the replaced topic/type names across `docs/**` and confirm no stale references remain unless they are intentionally historical.
