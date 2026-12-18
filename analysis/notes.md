# Analysis Notes — Cisco Packet Tracer 8.1.1

## Target Info
- **Binary:** `PacketTracer.exe`
- **Version:** Cisco Packet Tracer 8.1.1 (x64 Windows PE)
- **Tool:** Ghidra 12.x
- **Platform:** Windows x64

## Static Analysis Findings
- **Keyword Filter:** `CNetspaceLogin`
- **String Address:** `1432c39d0` (`"CNetspaceLogin"`)
- **XREF Location:** `FUN_142214204` / `14221420f`
- **Instruction at XREF:** `LEA R8, [s_CNetspaceLogin_1432c39d0]`

## Authentication Branch
- **Branch Address:** `14222706c`
- **Before Patch:** `JNZ LAB_142227a5f` (`0f 85 ed 09 00 00`)
- **After Patch:**  `JMP LAB_142227a5f` (`48 e9 ed 09 00 00`)

## Patching Notes
- Used Ghidra **Patch Instruction** (`Ctrl+Shift+G`).
- Changed `JNZ` → `JMP` by modifying opcode bytes.
- Initial target mistake: `0x14222aa5f` → corrected to `0x142227a5f`.
- Exported via `File → Export Program → Original File`.

## Result
- Patched binary bypasses NetAcad login screen directly into workspace.
- No crash, stable execution.