# Design goals (updated)

> **Authoritative source:** This page reflects the current goals as defined in the latest `README.md` and recent strategic discussions.

## Core identity
**asm465** is a native-first, self-hosting editor/assembler for modern or expanded 65xx-based machines (Mega65, C64-class with Ultimate64/C64OS/REU/SD2IEC), with a file-compatible cross‑development environment written in Rust. It is designed for a fast, live, assembly‑centric workflow with modern features while targeting larger CPU variants (45GS02 / 65CE02).

## Strategic principles
1. **Native-first, crossdev-second.** Native builds are the primary goal; Rust crossdev exists to accelerate development and enable parity testing. All features and file formats are compatible across targets.
2. **Assembly‑centric UX.** The UI is purpose-built for assembly: dense code view, live feedback, and low-friction navigation.
3. **Full CPU family support.** First-class support for **45GS02** (including **65CE02**) instructions and addressing modes, plus 65C02/6502.
4. **Live background processing.** Continuous symbol/address/cycle resolution and on-the-fly assembly power rich, per-line insights.
5. **Pragmatic compatibility.** Syntax is **64tass‑inspired**, with import/export to plain ASCII; asm465’s own format preserves structural data for background analysis.

## Target platforms & UI
UI design maintains a consistent edit → assemble → test workflow and retro feel across platforms, while adapting to each environment:

- **Mega65**: 80×50 character mode. Native fast text UI optimized for dense code.
- **Ultimate64 / C64-class**: 40×25 character mode. Shares most UI/logic with Mega65.
- **Modern crossdev (Rust)**: Modern native UI (likely egui) with retro sensibilities. Higher, dynamic resolutions, scalable fonts, multi-pane layouts. Uses modern hardware for enhanced analysis and display but keeps the same workflow.

## Crossdev architecture
The crossdev version uses a 6502 simulator to host a custom target of the same assembler core code used on the retro platforms. A platform-specific MMIO interface connects this core to the modern Rust application/UI. This approach ensures ~80% of assembler code is shared across all targets, with a ~20% wrapper for platform-specific aspects.

## Editor UX goals
- Fast native editing tailored to assembly.
- Tiled panels (no floating windows).
- Optional per-line overlays: address, cycles, bank/page context.
- Syntax highlighting for 65xx assembly, directives, macros, modules.
- Autocomplete for labels/opcodes; jump-to-definition and cross‑reference navigation.
- Multiple open files; quick project/module navigation.

## Language & assembler features
- Modules and nested labels with scope.
- Rich pseudo-ops and structured control (.if/.for, etc.).
- Powerful macros.
- Full 45GS02/65CE02 opcode set and addressing modes.

## Background processing
- Continuous symbol & address resolution.
- Live cycle estimation (per line/block, target-specific timings).
- On-the-fly assembly for rapid feedback.

## File format & compatibility
- Structured, tokenized/text hybrid format for efficient parsing and native UI fidelity.
- Import/export: ASCII ↔ asm465 format.
- Syntax close to 64tass, diverging where beneficial for modules, scoping, or metadata.

## Self‑hosting trajectory
1. Basic feature parity between crossdev and native Mega65.
2. Background processing on native targets.
3. Expansion to Ultimate64/C64-class.
4. Native performance improvements until self‑hosting is viable.

## Testing & tooling
- Cross‑target deterministic builds.
- CPU/ISA test suites for 45GS02/65CE02.
- Cycle accounting tests per target.
- Source ↔ binary mapping for emulator integration.

## Non‑goals (for now)
- Perfect replication of external assembler syntax.
- Generic multi-language IDE features.
- Floating window UI paradigms.

