---
name: init-code-harness
description: Initialize or reconcile Code Harness in a target repository on explicit request. Connect pstack and project verification to existing agent instructions and prove one user path.
disable-model-invocation: true
---

# Initialize Code Harness

Work in the target checkout. Leave a new agent enough information to find the right workflow and reproduce one observed result. Loading this skill does not install its companions.

## 1. Inspect before editing

- Read applicable agent instructions, repository guidance and the working diff. Preserve user edits. Identify the primary app or package from the request, current directory and manifests. Ask only if choosing a scope would be ambiguous.
- Locate source entry points, package manager, documented launch and check commands, fixtures, CI, tests and existing automation. Identify a low-risk observable path and its expected outcome from the contract or tests.
- Find the active instruction file and follow imports. Respect scoped instructions, generated files and symlinks. Discover installed skills by name in the current client or its readable skill directories. Inspect project-local verification instructions, maps and drivers, including custom names.
- Limit edits to agent guidance, project verification assets and narrow ignore entries for generated evidence or runtime state. Leave product behavior, CI, secrets and existing tests untouched. Use local isolated data. Do not publish changes or interact with production as part of initialization.

## 2. Reuse or create verification

Use the following decision order for the selected scope.

1. **Existing project skill:** read it and use its documented commands. If several match, resolve by package and surface or ask which one. Preserve custom drivers and maps. For partial or broken setups, diagnose the gap and resume safe unfinished steps. Do not overwrite or generate a second skill. Leave full audits to an explicit `maintain-verification-skill` request.
2. **Tests or drivers only:** use them as the execution layer for the new skill. Preserve the existing runner, fixtures and assertions. Avoid a second automation stack.
3. **No project skill:** follow the installed `create-verification-skill` in this scope, including its proof and cleanup steps. If nested invocation is unavailable, read and follow its SKILL.md directly. Pass along the discovered commands and drivers. If creation is required but unavailable, report the missing companion and skip generation. Do not invent an entry point.

Check that `pstack` is available. If a required companion is missing, name it and point to `npx skills add Johnny-zbb/code-harness` for selection. Continue independent checks. Do not silently install tools or write references to missing skills.

## 3. Prove one path

Reuse the creator's successful run from this invocation if it covers the chosen scope and evidence requirements. Otherwise run the project skill yourself.

- Follow the documented startup and readiness checks. Use a dedicated instance or an explicitly shared test environment. Never take over another session.
- Exercise one real user action and assert a concrete result, such as a filtered row, CLI output, API response or public library result. Record expected and observed values. A build or health probe alone is insufficient.
- On success or failure clean up only owned resources. Confirm the evidence still exists after cleanup. Keep sanitized evidence out of Git. Report missing prerequisites, failed assertions and missing evidence separately. Never relax acceptance criteria to pass.

## 4. Connect the working routes

Patch the nearest authoritative agent instructions for the selected scope. If none exist, create a minimal AGENTS.md there. Preserve imports and unrelated sections. Do not create parallel client-specific copies.

- Add only missing navigation, check commands and routing. Link existing documentation for details. Use verified repository-relative paths and actual skill names. Preserve equivalent rules even when phrased differently.
- For non-trivial features, bug fixes and refactors, route to the matching `pstack` playbook. Keep simple edits, exploration and review scoped to the request.
- For runtime changes, point to the selected project verification skill and the relevant user path. Include a reproducible command or link to its instructions. Keep unproven routes marked incomplete. Do not add initialization to the daily workflow.

Example for a repository with both routes installed. Substitute the actual target and omit redundant lines.

```markdown
## Engineering workflow

Use pstack for non-trivial features, bug fixes and refactors.
For user-facing changes, follow [project verification](.agents/skills/verify-app/SKILL.md)
and report the observed result and evidence location.
```

## 5. Check convergence and report

Re-read the diff and resolve each new link from the instruction file. Check that the selected skill, map and driver agree. Re-evaluate the plan against the resulting files. With unchanged inputs, another invocation must reuse the same routes without appending sections, regenerating maps or changing tracked timestamps. Runtime evidence can be fresh.

Report **ready** only when both routes resolve and the selected path passed with retained evidence. Otherwise report **blocked**, the smallest missing prerequisite and which steps are complete. Include scope, reused and changed files, command, observed result, evidence path and untested boundaries. One passing path does not establish full coverage.
