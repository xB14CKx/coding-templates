---
description: Check template health: structure, policies, and onboarding state
agent: warroom
---

Run a health check on this template. Work from the project root.

1. Run both scripts and report each command's exact output and pass/fail:

   ```sh
   node .opencode/scripts/verify-template.js
   node .opencode/scripts/policy-check.js
   ```

2. Check onboarding state. Read `.opencode/brain/stack.md` and `CONVENTIONS.md`
   and look for the placeholders `Not yet detected`, `Fill this in during
   /onboard`, and command rows that are not actually verified. Report whether the
   project is onboarded or not, and list the gaps.

3. If Block 1 (`experimental.policies`) was changed, remind the user that
   `policy-check.js` is static: only a real denied-tool smoke test proves the
   running server enforces the table.

4. Check for conflicting orchestrator plugins. Inspect .opencode/opencode.jsonc for a "plugin"/"plugins" entry and package.json dependencies/devDependencies for known orchestrators (opencode-arise, oh-my-opencode, opencode-ensemble, opencode-conclave, opencode-dynamic-workflows, opencode-mission-control, flowdeck). Also report if .opencode/plugins/ or .opencode/plugin/ contains local plugin files. These are not forbidden by the checker, but they conflict with WARROOM's "no second orchestrator / no runtime plugin by default" stance — report them as gaps.

Rules:

- Report what the tools actually printed, not what they should print.
- A FAIL is a valid result. Do not work around it.

Finish with a verdict: **pass**, **pass with gaps**, or **fail**, plus the
blocking gaps, plugin conflicts, and anything you could not verify.
