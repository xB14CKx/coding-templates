---
description: Fast path for a small, single-file fix (no fan-out)
agent: warroom
---

Handle this change directly: $ARGUMENTS

Use this only when the change is single-file, single-concern, and has no design
choice. If any of those is false, stop and use `/plan` or `/ship` instead.

1. Recall only if needed — grep `.opencode/brain/INDEX.md` for the area.
2. Inspect the existing implementation before editing, and extend it rather than
   adding a parallel one.
3. Make the smallest complete diff yourself. Hand it to one `hammer` only when
   the work genuinely warrants it. No fan-out, no `cartographer`.
4. Run the closest affected check from `.opencode/brain/stack.md`, or say it is
   unverified and why.

Report the files changed, what was verified, and any gaps. Keep it short.
