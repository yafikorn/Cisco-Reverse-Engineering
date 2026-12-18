# Methodology — Static Analysis & Control-Flow Patching

## 1. Binary Triage
- Identified target as x64 Windows PE executable.
- Imported into Ghidra and ran auto-analysis.

## 2. String Recon
- Used `Defined Strings` with filter `CNetspaceLogin`.
- Found authentication-related string at `1432c39d0`.

## 3. XREF Tracing
- Followed XREF from string to `FUN_142214204` (`14221420f`).
- Found only a `LEA` instruction (string init), so proceeded to main control flow.

## 4. Branch Identification
- Used Go To (`G`) to jump to `14222706c`.
- Identified `JNZ LAB_142227a5f` (`0f 85 ed 09 00 00`) as login gate.

## 5. Patching
- Patched `JNZ` → `JMP` (`48 e9 ed 09 00 00`).
- Corrected jump target from `0x14222aa5f` to `0x142227a5f`.

## 6. Verification
- Exported patched binary via `File → Export Program → Original File`.
- Verified direct entry to workspace without NetAcad login.