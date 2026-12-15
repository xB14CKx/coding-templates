# Borrow opencode-arise patterns as docs/checks, not runtime plugin code

## Context

`moinulmoin/opencode-arise` v0.1.6 was reviewed as a reference only. It offers useful hook ideas (compaction preservation, error-safe output shaping, idle TODO reminders) but also ships orchestration/agent behavior that overlaps this template.

## Decision

Do not install or copy arise code/dependency. Borrow the useful resilience ideas through prompt rules, workflow guidance, doctor guidance, and template verification checks. WARROOM remains the only orchestrator.

## Why

- Keeps the template self-contained and reviewable in-repo.
- Avoids plugin API / SDK-CLI version coupling and runtime hook breakage.
- Avoids a second orchestrator/agent roster conflicting with WARROOM routing.

## Consequences

- Compaction, truncated-output, and TODO-resume resilience are convention-based (explicit plan/OPEN/verification state, narrowed reruns, honest evidence).
- `doctor`/`verify-template.js` now flag conflicting orchestrator plugins/local runtime plugin files as gaps.
- Revisit only if OpenCode adds stable config-native hooks that provide the same guarantees without shipping runtime plugin code.
