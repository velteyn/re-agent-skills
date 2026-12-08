# Probe hygiene (emulators, debuggers, agent harnesses)

Detailed companion to the "Probe hygiene" section of the skill. The goal is one
property: **a probe that misses must be distinguishable from a target that did
not run the code.** Everything below serves that.

## Per-probe checklist

Before:

- [ ] Know which flow will run: fresh run, menu-driven start, or replay of a
      saved state. Confirm it, do not assume it (see "Fresh vs replay").
- [ ] The artefact you will diff has a known-good baseline (hash/mtime/line
      count) recorded.
- [ ] The debug address is valid for *this* build (address, module base,
      selector). Re-derive it if the build changed.
- [ ] Exactly one variable is being changed or observed.

After:

- [ ] The probe asserts its own effect: did the artefact change? did the
      breakpoint fire at least once? did the file appear?
- [ ] If zero hits: was the positive control valid in the same configuration?
      (A control that was not armed is not a control.)
- [ ] Artefacts harvested to a timestamped evidence directory; the original
      install/state restored; no emulator left running.

## Fresh vs replay

Menu wording is not the flow. Confirm empirically:

- Compare the produced artefact against the expected one (hash/first line/seed
  comment). A "new" flow and a "replay" flow can both look like they worked.
- If a menu item looks like "continue/load" but never activates, check whether
  its sibling ("new") dispatches; the difference is often event delivery, not
  geometry.
- If the app reads a state file at boot, a *new* run may still load it - but it
  will not replay the previous campaign's decisions. Do not compare a new run
  to a capture taken from a replay.

## Breakpoints that silently miss

Segmented-address debuggers fail **silently** when the selector is wrong: the
breakpoint exists and never matches.

- Arm one offset on every plausible code selector and log which selector the
  stop used.
- Positive control: in the same run, arm an address you *know* executes and
  confirm it fires. Without this, "0 hits" is ambiguous.
- If a run produced no stops, check the artefact first: if it did not change,
  the target never reached the code; if it did, the address is not on that path.
- Log the selector, the instruction pointer and the hit count per stop; never
  dedupe away the order if order matters.

## Reading guest memory

- Know the image base and whether the debugger reads linear or segmented
  memory. Heap pointers are usually segment offsets: read via the data segment,
  not linear.
- Some pages are not present to the linear reader while segmented reads work;
  prefer the segment the code actually uses.
- Validate a pointer before dereferencing (range check against the loaded
  image/heap) and record the raw bytes you used, not just the parsed value.

## Pause, step and input

- A pause request that still reports "running" is not a pause. Poll to a
  `stopped` state with a bounded loop, or use the application's own pause
  control.
- Animations often never yield to a debugger pause; arm breakpoints *before*
  the click chain, not between clicks.
- If pausing before clicks swallows the clicks, the ordering is wrong: drive
  the UI while running, then freeze.
- Single-step modes (the app's own "step one unit" button) are often the most
  deterministic place to stop and inspect.

## Screenshots

- Use screenshots for **widget hit-testing and screen state only** - hover
  feedback, which menu opened, which button is where.
- Never read a scrollable list, table or log from a screenshot; read the file
  or memory.
- Hover feedback (a box filling, a row changing colour) is a cheap hit-test
  oracle: move the cursor, screenshot, check. If it changes and the click still
  does nothing, the defect is event delivery, not geometry.

## Mounts and workdirs

- Many agent/MCP harnesses require the configured mount path to equal the
  working directory; a copy that looks identical can be ignored.
- Copying an install is not the same as restoring it: a run rewrites the
  originals. Keep a backup, use a disposable mount, and restore afterwards.
- Do not hard-link a reference install into a test area; the test run will
  rewrite the reference.

## Evidence that survives the session

- One directory per probe, timestamped: raw hits (JSON), screenshots, and the
  artefact the run produced. `/tmp` is not evidence.
- Record the harness configuration with the hits (build hash, state file seed,
  selector set, address list).
- Record negatives with numbers ("gate X tested, 25/28, rejected") so the next
  session does not repeat them.

## Minimal probe skeleton

```
start target with one state
wait for a stable screen/state
arm breakpoint set A on all selectors; assert arming succeeded
run the flow
poll for stops:
    on stop: record eip/selector/arguments/memory; continue
    on timeout: harvest artefact; report hits=0 with the artifact hash
assert the artefact changed (or state the run did not happen)
restore install/state; kill the target
```
