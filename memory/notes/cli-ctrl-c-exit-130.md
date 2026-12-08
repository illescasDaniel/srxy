---
name: cli-ctrl-c-exit-130
description: CLI Ctrl+C exits with code 130 and prints `Search cancelled.` with no traceback
type: decision
date: 2026-10-26
status: current
supersedes:
superseded_by:
source:
---

A keyboard interrupt in the CLI search returns exit code 130 and prints `Search cancelled.`, with no traceback (commit 7073c33).

**Verified by:** 114 CLI tests plus a real SIGINT smoke run.
**How to apply:** keep this behaviour when changing the CLI search entrypoint; do not let `KeyboardInterrupt` escape as a traceback.
