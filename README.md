# RE agent skills

Reusable agent skills for binary reverse-engineering and reconstruction work,
distilled from real projects and kept deliberately tool-agnostic.

## Skills

### re-harness-discipline

How to run an RE/reconstruction project so every decode stays measurable:
pin and verify the toolchain, prove the oracle before decoding behaviour,
build the comparator before the decoder, enforce evidence rules, and keep
probes honest (a probe that misses must be distinguishable from a target that
did not run the code).

```
re-harness-discipline/
  SKILL.md              the rules (8 points) + scope note
  references/probes.md  detailed probe hygiene: checklist, breakpoints and
                        selectors, fresh-run vs replay, memory reads,
                        pause/step ordering, screenshots, mounts, evidence
```

It applies to native C/C++ binaries, hand-written assembly (no compiler spec,
no prototypes, often no symbols), managed/bytecode targets and firmware.
Tool examples are illustrative and should be replaced by the target-class
equivalent.

## Install

Copy `re-harness-discipline/` into your agent's skills directory, or install
the repository with your skill manager.

## License

Provided as-is for reuse. See the upstream skill sources for any third-party
material; nothing here is derived from proprietary binaries.
