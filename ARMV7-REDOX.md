# Redox ARMv7 Cargo porting notes

This document tracks Cargo's role in the Redox ARMv7-A / AArch32 bring-up,
initially targeting the Allwinner H3 / Cortex-A7 Orange Pi One.

## Existing Redox integration

This branch already has dependencies selected for `target_os = "redox"`,
including Redox syscall and terminal integration. Those operating-system
conditionals are separate from CPU-architecture support: Cargo still needs a
valid Rust target, linker, sysroot, and compatible build dependencies.

## Porting and validation checklist

- Confirm Cargo accepts and preserves the Redox ARMv7 target triple throughout
  dependency resolution, build-script execution, and compiler invocations.
- Test `--target` builds with the Redox ARMv7 linker and sysroot.
- Check host-versus-target dependency selection so build tools run on the host
  while target crates are compiled for AArch32.
- Review crates and build scripts that assume x86, 64-bit pointers, or a
  particular linker/assembler.
- Validate lockfile resolution, vendored dependencies, package builds, and
  representative workspace tests in the Redox cross-compilation environment.

## Status

**Cargo's Redox ARMv7 workflow is not yet validated here.** This document is a
checklist, not a statement that every Cargo subcommand or dependency currently
works for the target.
