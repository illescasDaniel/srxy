# Now
Updated: 2026-12-08 (memory clean-up to memory-1 limits)

## Doing
v1.8.0 release scope on `feature/1.8.0`: native Windows/macOS review, then a normal release.

## Done recently
- Removed jevmem entirely (48d1633, [note](notes/jevmem-removed.md)); do not reintroduce its hooks or MCP entries.
- Pinned `codenav-mcp==1.0.2` in all agent configs and probed it end to end ([note](notes/codenav-mcp-1-0-1-pinned.md)).
- Migrated memory to memory-1 and docs to docs-1 ([memory](notes/memory-layout-memory-1.md)); old files are in `memory/archive/`.

## Next
1. Review `feature/1.8.0` on native Windows and macOS: ignore-editor states and native folder-picker behavior.
2. Cut the normal v1.8.0 release once native review passes.
3. Repair the Qt 6.11.1 fallback picker defect for reserved-character paths when its scope is approved.
4. Leave the Unlimited OCR draft PR #38 untouched; it is not a v1.8.0 requirement.

## Open questions / blocked
- Two `(User)` lines in `memory/LATER.md` are older than 30 days (native Windows/macOS review; macOS installer check): keep or drop?
- Qt 6.11.1 fallback picker lists the wrong directory for `#` / literal `%20`; limitation accepted, backend repair open ([note](notes/qt-fallback-picker-reserved-characters.md)).
- Native Windows/macOS visual QA of the ignore editor and folder picker is still outstanding.
