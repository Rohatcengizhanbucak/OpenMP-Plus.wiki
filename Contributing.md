# Contributing

OpenMP-Plus should evolve carefully. The project touches GTA SA client memory,
open.mp component loading, native RPC transport, legacy fallback transport, and
PAWN scripting. Small, verified changes are better than large untested ports.

## Contribution Checklist

Before opening a change:

- Build the affected binary or compile the affected PAWN file.
- Add or update a smoke test.
- Update README or wiki documentation.
- Avoid unrelated formatting churn.
- Avoid committing temporary build outputs.
- Clearly mark unverified API as unverified.

## Coding Guidelines

- Prefer existing project structure.
- Keep safe ASI behavior separate from old full-hook behavior.
- Validate packet reads and string lengths.
- Keep PAWN-facing behavior stable.
- Avoid changing public native signatures unless absolutely necessary.

## Demo Guidelines

Good demo filterscripts:

- Are small and focused.
- Have fallback commands.
- Print clear in-game messages.
- Clean up objects, labels, and TextDraws.
- Do not clear keybinds owned by other scripts.

## Commit Guidelines

Use short, descriptive commits:

```text
Add menu keybind demo
Harden keybind action parsing
Document safe ASI packaging
```

## Review Focus

Reviewers should look for:

- Crashes on missing client ASI.
- Invalid player IDs.
- Packet length assumptions.
- String truncation behavior.
- Cross-filterscript keybind conflicts.
- Stale release binaries.

## Release Discipline

Do not publish a binary unless it was built from the current source and smoke-tested.
