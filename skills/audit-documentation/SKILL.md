---
name: audit-documentation
description: Audit repository docs against source, tests and configuration for code narration, duplicated rules and stale guidance. Use for documentation audits, docs cleanup, 文档精简 or 清理代码复述. Report by default and edit when cleanup is requested.
---

# Audit documentation

Start with the reader's task. What would they lose if this section disappeared? Count the effort to reconstruct the answer across modules, systems and teams.

## Establish scope

- Follow repository instructions. Default to Markdown and MDX under `docs/`. Honor narrower paths. Read indexes, agent instructions and incoming links for context. Leave unrelated files, generated output, vendor files and local edits alone.
- For an audit, return findings without editing. For a cleanup request, apply supported edits within scope. Keep product code and enforcement changes separate.
- Inventory files recursively, including unlinked pages. Record path, purpose, bytes, lines, estimated tokens and related source. Use the same tokenizer before and after, or state the approximation (e.g. one token per CJK character plus one per four remaining characters). Report skipped files and incomplete coverage.

## Test each section against evidence

Read the actual implementation, types, tests, configuration and relevant specifications. Locate callers and consumers. For each proposed cut, identify the document heading or original lines, source path and symbol or rule, the equivalent information and any loss. A matching name alone proves nothing.

| Class | Decision |
| --- | --- |
| Code narration | Remove a local algorithm paraphrase, field list, directory dump or mirrored pseudocode only when a reader can cheaply recover everything from a stable entry point. |
| Enforceable rule | Verify the type, lint rule, test or CI check is active and covers the same cases, including exceptions. Trim redundant mechanics. Keep rationale and actionable guidance. If coverage is missing, retain the rule and propose a check. |
| Independent knowledge | Preserve decisions, rejected alternatives, business constraints, external contracts, supported examples, troubleshooting, measurements, security boundaries, setup and verification steps. Preserve cross-module diagrams that save substantial tracing. |
| Mixed | Keep the invariant, explanation and useful example. Replace volatile detail with a relative source link and symbol. Preserve important headings and anchors. |
| Duplicate or stale | Identify the canonical source and migrate unique details before merging. Check history, status and consumers before retiring anything. Flag unresolved spec drift, planned behavior and historical decisions separately. |

For example, a paragraph listing each assignment in a stream handler can become a link. Keep the ordering guarantee between reconnect and replay, its failure mode and the test that demonstrates it. A public payload table can be essential even when a private type mirrors it.

Never infer intent from implementation alone. Keep uncertain sections and name the missing evidence. Delete a whole page only after checking every section and its inbound references. Use no deletion quota.

## Verify cleanup

1. Review the diff against the inventory. Check that each unique constraint, decision and user workflow still has a discoverable home.
2. Check relative links, fragments and references from indexes, README, AGENTS, skills and other consumers. Repair in-scope links. Preserve a referenced target if a necessary repair is outside scope.
3. Run available documentation checks and inspect the diff for whitespace and unrelated edits. Distinguish existing failures from regressions. Recount the same scope.

## Report

Return results in the user's language. Keep the report in the response unless asked to save it.

- Give coverage and totals for files, lines, bytes and estimated tokens. For report-only runs show baseline and clearly label any projections.
- Tabulate path/section, size, class, estimated narration share, unique value, evidence and proposed or applied action. Group unchanged pages where useful. Explain estimates using redundant lines divided by reviewed lines.
- Summarize removals, trims, merges, proposed enforcement, unresolved risks, checks run and checks skipped. Distinguish proposals from completed work.

## Optional blind comparison

When requested, select real tasks that depend on disputed sections. Define observable success and violations in advance. Use isolated copies of the same source with original vs trimmed docs, fresh sessions, identical prompts, model, tools and budgets. Hide the removed content and audit report from the trimmed condition. Compare task success, test results and missed constraints first, then tokens, tool calls and elapsed time. Report trial counts and uncertainty. Reconsider cuts that harm correctness or materially increase effort. If isolation or execution is unavailable, report the experiment as unrun.
