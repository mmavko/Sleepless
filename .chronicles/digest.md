# Chronicles — Digest
applied-through: 2026-10-09-1748-chronicles-v2-cutover
last-reconciled: 2026-10-09
authority: docs/FORK.md, docs/LEASE-DESIGN.md

## Now
Personal fork of Aboudjem/Sleepless (macOS menu-bar app that keeps the Mac awake with the lid closed, on battery, via `pmset disablesleep`), 27 commits ahead of upstream v1.2.7, CI green, 66 tests. `docs/FORK.md` (every difference from upstream, with source and reasoning) and `docs/LEASE-DESIGN.md` (the lease and watchdog design) are the source of truth; this digest does not repeat them.

All five planned steps have landed: lease format and watchdog agent, GUI renewal, `sleepless` CLI, Claude Code hook integration, and thermal as instrumentation. It is installed and running on Myron's machine with the grant, the watchdog and the hook all live.

Build: `./build.sh <dest>` (swiftc, no Xcode project); install: `./install.sh`; tests: `./tests/watchdog-selftest.sh`. CI runs the shell syntax check and the self-test.

Next, when it comes up: thermal has a corpus but no lid-closed sessions yet, so `sleepless report` keeps saying "untested" until the app is used with the lid shut.

## Open
- [lid-close-display-sleep] Lid-close display sleep (`pmset displaysleepnow` on the clamshell notification) has never been tested on hardware; the clamshell notification and `AppleClamshellState` were confirmed, the actual lid-close behaviour was not. Decides: owner.
- [low-power-mode-stop] Is the Low Power Mode stop condition wanted at all, now that it is opt-in and off by default and nobody has turned it on? Decides: owner.
- [login-item-name] Should the login item read "Sleepless" rather than "SleeplessWatchdog"? It needs `SMAppService.agent(plistName:)` with the plist inside the app bundle, and depends on untested signing behaviour. Decides: owner.

## Rules
- The app never runs bundled code as root. Privilege setup is a reviewed `./grant.sh` in Terminal; upstream's one-click auth sheet is deleted, not hardened. → [[2026-09-18-1310-fork-and-strip-upstream]]
- The dead-man switch is a user LaunchAgent, not a root daemon: it clears the flag through the grant the app already has, so it adds zero new privilege. → [[2026-09-18-1430-launchagent-not-daemon]]
- The watchdog can only ever make the Mac sleepier; no code path in it sets `disablesleep` to 1. → [[2026-09-18-1430-launchagent-not-daemon]]
- `disablesleep` is held by a renewed lease, never latched. Expiry is the mechanism; release is only a courtesy. → [[2026-09-18-1700-hook-design-collapsed]]
- Lease `extend` is a floor (`max`), never an assignment, which lets parallel Claude sessions share one lease file with no holder ids and no locking. → [[2026-09-18-1700-hook-design-collapsed]]
- The Claude Code hook `extend`s only and never arms keep-awake: it replaces the timer, not the switch. Rejected: SessionStart → on / Stop → off (Stop fires at the end of every turn). → [[2026-09-18-1700-hook-design-collapsed]]
- The switch is the single source of "is it on". Configuration must never imply state: macOS resets `disablesleep` on every boot, so a config meaning "on" would have to re-arm at login. → [[2026-09-18-1700-hook-design-collapsed]]
- Thermal is measured, not enforced; session summaries are never rotated and `uninstall.sh` keeps them. → [[2026-09-18-1810-thermal-instrument-not-enforce]]
- Every value crossing the Swift/shell boundary has a test, not an assumption. Shared shell primitives live in `leaselib.sh`, one copy to get wrong. → [[2026-09-18-1520-boot-time-greedy-sed]]
- Safety nets fail closed: a failed privileged call is reported and stays armed, never announced as success (`docs/FORK.md` §3).

## Gotchas
- `defaults` ignores `HOME` (it goes through `cfprefsd`), so tests need a throwaway domain and must delete the plist, not just the domain. → [[2026-09-18-1930-facts-that-resist-verification]]
- macOS names a login item after launchd's `program`. Keep the interpreter out of `ProgramArguments` or System Settings says "bash". `sfltool dumpbtm` needs admin; check with `launchctl print`. → [[2026-09-18-1930-facts-that-resist-verification]]
- The agent cannot see the popover. Layout and visual state are Myron's to verify; the agent checks the arithmetic and says what it could not confirm. → [[2026-09-18-1930-facts-that-resist-verification]]
- UI lifecycle bugs are unreachable from shell tests; the suite greps `App.swift` for shape instead (ticker ownership, journal keys, uninstall behaviour), mutation-verified. → [[2026-09-18-1930-facts-that-resist-verification]]
- A self-consistent wrong answer is the failure mode here: two shell scripts agreeing proved nothing, and a test that inlines a copy of the code under test is the same trap. → [[2026-09-18-1520-boot-time-greedy-sed]]
- `PostToolUse` fires when a background command starts, not while it runs, so a long background job looks idle to the hook and the transcript fallback. Manual `sleepless extend 2h` is the answer. → [[2026-09-18-1700-hook-design-collapsed]]
