---
name: maintain-verification-skill
description: Audit every entry in a project's verification skill against source and live user behavior. Use for /maintain-verification-skill or an explicit full feature map audit.
disable-model-invocation: true
---

# Maintain a project verification skill

Locate the project's verification skill (usually `.agents/skills/verify-*/`) and its feature map. Use the requested target. Ask only if multiple candidates remain ambiguous. If none exists, point to `/create-verification-skill` and stop.

Limit edits to the target's map, instructions and verification harness. Report product regressions separately. Respect repository instructions and the user's authorization for environments, changes and publication.

1. **Inventory.** Compare the feature index, feature files and registered drivers. Run the project's consistency check if available. Check recent user-facing changes for missing entries and cite the source before adding one. Include new entries in the audit.
2. **Read source.** For each feature record the source entry, current user behavior, likely drift and one live recipe. Review directly or in batches. When authorized and useful, parallel readers may inspect source only. They never edit or drive the application.
3. **Plan coverage.** Reconcile findings against source. Combine compatible recipes while retaining a separate verdict for every feature. Record attempts, assertions, prerequisites and untested steps in ignored local evidence. Keep audit notes out of Git.
4. **Drive serially.** The coordinator attempts every feature using the target's launch, health, evidence and cleanup procedures. Check health before the first drive, after failures and for each new session. Fix a broken in-scope health check and retry once before recording a blocker. Continue independent paths.
5. **Correct and recheck.** Fix confirmed map drift and deterministic harness gaps. Re-drive every fix. Never weaken assertions or change expected behavior to conceal a product failure. Record `verified-unreachable` only with an attempted route and a concrete unmet prerequisite. Count it as blocked, never as a pass.
6. **Close out.** Clean up owned resources even on failure. Confirm evidence survived cleanup and review the diff. Report totals, passed, failed and blocked paths, reasons, corrections and evidence locations. Use **blocked** for incomplete coverage, failed paths, missing evidence or unproven fixes. Otherwise use **changed** for proven local corrections or **clean** for a complete pass without corrections. Publication is separate from the verdict.
