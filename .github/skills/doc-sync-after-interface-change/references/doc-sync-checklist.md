# Doc Sync Checklist

Use this checklist after interface or architecture changes.

## Search Targets
- Old and new topic names
- Old and new message types
- Node names that changed publisher/subscriber roles
- Parameter names used to define topic names

## Files to Inspect First
- `docs/topics_and_services.md`
- `docs/node_graph.md`
- `docs/architecture.md`
- Package `config/*.yaml`
- Node source files under `src/**`

## Questions to Answer
1. What is the current publisher?
2. What is the current subscriber?
3. What is the exact runtime message type?
4. Is the path direct or bridged?
5. Is the doc describing current behavior or future target behavior?

## Editing Rules
- Update tables before prose when both exist.
- Keep “current implementation” and “future plan” separate.
- Do not leave outdated publishers in current-state topic tables.
- If a bridge exists, document both the bridge topic and the final control topic.
- If a standard message replaces a simpler one, mention why in one short note only when helpful.

## Final Verification
- Search `docs/**` for stale topic/type names.
- Confirm the topic table, graph notes, and authority section agree.
- Confirm message types match the code exactly.
