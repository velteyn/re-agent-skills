---
name: re-harness-discipline
description: Run a binary reverse-engineering or reconstruction project so every decode stays measurable - pin and verify the toolchain, prove the oracle, build the comparator before decoding, enforce evidence rules, and keep probes honest. Use when starting a disassembly/decompilation project, when probes or breakpoints keep missing, when decompiled argument names conflict with the code, when a reimplementation is being fitted to captures instead of decoded, or when a toolchain move changed behavior.
metadata:
  version: "1"
---

# RE harness discipline

The rules below are about the **loop**, not about a toolchain. They apply to
native C/C++ binaries, hand-written assembly (where there is no compiler spec,
no prototypes and often no symbols: verify entry points, register usage and the
call convention by hand instead), managed/bytecode targets and firmware.
Concrete examples (Ghidra specs, prototypes, objdump, emulator breakpoints)
illustrate one instance - substitute the equivalents for the target class
rather than importing them literally.

The expensive failures in binary reconstruction are rarely "we could not read the
code". They are: a harness that silently misses, a decompiler artefact read as
semantics, and a rule fitted to captures instead of decoded. Fix those before
writing a single rule.

## Day-one checklist

1. **Pin the toolchain.** Latest release, one stable path (e.g. a symlink), and
   record the version in the project notes. Re-check the resolved path and
   version before analysis; project databases are often version-locked and
   refuse to open in an older install.
2. **Verify the disassembler, not just install it.** Print the disassembler's
   language/processor spec (and the compiler convention when the target has
   one), then spot-check 3-5 known routines against an independent
   disassembler byte for byte, including control-flow tables and routine
   exits (a `ret` vs `ret n`/`leave` tells you the convention and who cleans
   stack arguments; hand-written assembly may need both read by hand).
3. **Prove the oracle.** Decide how you will make the target produce a *known*
   artefact and diff it. If the target cannot replay a saved state or a known
   input, that is the project's critical path - solve it before decoding
   behavior, or accept explicitly that only static claims are testable.
4. **Build the comparator first.** A script that diffs your output against the
   capture (field by field, then composition) pays back more per hour than any
   probe. Keep it read-only and deterministic.
5. **Fix the evidence rules before the first claim** (below).
6. **Timebox tooling.** Stop refining when the loop works. Extra plugins are
   usually yak-shaving; a correct cspec, prototypes and a batch export are
   enough to make a whole image greppable.

## Evidence rules

- A claim carries an **address** (or capture line) **and a measurement**. A
  plausible-looking decompile is a hypothesis, not a finding.
- **Statistics validate; they never find.** Fit a parameter only to confirm a
  rule you already derived from code or a controlled probe.
- **A declared type or prototype is a claim.** Types and signatures change how
  the decompiler reads the code; a wrong one is worse than none. Verify
  argument storage at call sites and exits before trusting a signature. If
  the target has no compiler metadata, reconstruct the convention yourself and
  record it as a finding.
- **Record negatives.** "Gate X was tested and rejected, with numbers" prevents
  a later session from repeating the experiment.

## Probe hygiene

Non-negotiable in one line: **a probe that misses must be distinguishable from a
target that did not run the code.** Assert the artefact changed, arm addresses on
every plausible selector, confirm fresh-run vs replay, and keep one variable per
probe.

The detailed checklist, breakpoint/selector rules, memory-reading, pause/step,
screenshot and evidence rules, and a minimal probe skeleton are in
[references/probes.md](references/probes.md).

## Decompiler setup

- Set the **compiler spec** first (calling convention), then apply prototypes.
  Do not force custom variable storage unless the convention is wrong: it locks
  parameters and produces "unknown calling convention" warnings.
- Functions without prototypes decompile with `unaff_<reg>` names. That is a
  typing gap, not a wrong cspec; fix it with real prototypes before reading
  semantics into argument order.
- Prefer a batch export (TSV inventory + one C file per function) over
  one-address-at-a-time decompilation; then grep by name, not by address.

## Anti-patterns

- Fitting a threshold/parameter to captures while the decision code is known.
- Reading a scrollable on-screen list or a screenshot as data.
- Treating "the breakpoint did not fire" as "the function is not called".
- Trusting decompiler argument names/order without checking the convention.
- Over-refining tools before the measurement loop exists.

## Working loop

```
decode (static, by address/name)
  -> instrument (probe/breakpoint with an asserted effect)
  -> measure (comparator against the capture)
  -> document (note + rule status table, with the numbers)
  -> gate (acceptance test must not regress; keep new behavior behind flags)
```

Keep every behavior change behind a flag whose default reproduces the known
good baseline, and state the baseline numbers in the commit message. A
measurement that only moves one metric while breaking another is a rejection,
not a partial win.
