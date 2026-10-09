# 2026-10-09 1748 — Chronicles moved to the v2 procedure: digest rewritten, no index, checker added
kind: event
changes: .chronicles/

The project's chronicles now follow the v2 procedure in `.chronicles/README.md`, checked by `.chronicles/check`. Entries before this one are legacy and keep their old format. The generated `index.md` is gone; `.chronicles/check --list` replaces it. The digest was rewritten into the v2 template with `docs/FORK.md` and `docs/LEASE-DESIGN.md` as its authority, so it points to them and holds state only where they do not.

**Why:** the agent is the user of chronicles; a checker and a fixed digest shape keep it small and its pointers true.
**Rejected:** editing legacy entries to fit the new format — entries are immutable. No supersession pairs were added: the six legacy entries do not replace one another.
