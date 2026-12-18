# Cisco Packet Tracer — Login Bypass (Reverse Engineering Project)

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-blue)
![Target](https://img.shields.io/badge/Target-Packet%20Tracer%208.1.1-lightgrey)
![Tool](https://img.shields.io/badge/Tool-Ghidra%2012.x-orange)
![Category](https://img.shields.io/badge/Category-Reverse%20Engineering-red)
![Status](https://img.shields.io/badge/Status-Educational-green)
![Made with Ghidra](https://img.shields.io/badge/Made%20with-Ghidra-orange?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Static%20Analysis-blueviolet?style=flat-square)

An educational reverse engineering study demonstrating static binary inspection, cross-reference tracing, and instruction patching on **Cisco Packet Tracer v8.1.1 (x64 Windows PE)** using **Ghidra**.

---

## ⚠️ Educational Disclaimer & Legal Notice

This repository and its contents are created **strictly for academic, educational, and security research purposes only**.

- **No Copyright Infringement Intended:** This repository does **not** contain, distribute, or host any copyrighted binaries, cracked executables, or proprietary assets of Cisco Systems, Inc.
- **Research Scope:** The objective is to study static binary analysis, control-flow manipulation, and x64 instruction patching.
- **Version-Specific:** All memory addresses, offsets, and byte patterns documented here are specific to **Cisco Packet Tracer v8.1.1 (x64)**. Other versions may differ and require re-analysis.
- **No Warranty / No Misuse:** The author assumes no responsibility for any misuse or violation of third-party Terms of Service.

---

## 📌 Project Overview

This project demonstrates the practical reverse engineering pipeline for a native x64 Windows PE application:

1. **Static Binary Inspection** — Importing `PacketTracer.exe` into Ghidra and performing auto-analysis.
2. **String Reference Tracing** — Identifying authentication-related strings via *Defined Strings* (`CNetspaceLogin`).
3. **Cross-Reference (XREF) Resolution** — Following string references to the authentication logic.
4. **Control-Flow Patching** — Converting a conditional jump (`JNZ`) into an unconditional jump (`JMP`) at the main login branch.
5. **Binary Re-Export** — Exporting the patched program via Ghidra (*Export Program → Original File*) and verifying behavior.

---

## 🛠️ Tools Used

| Tool | Purpose & Justification |
|------|------------------------|
| **Ghidra 12.x** | Static disassembly/decompilation, Defined Strings search, XREF tracing, and Patch Instruction for x64 PE binaries. |
| **Windows x64** | Target platform for `PacketTracer.exe`. |

---

## 🧠 Technical Workflow

### 1. Defined Strings
After auto-analysis completes, the *Defined Strings* window is filtered with the keyword `CNetspaceLogin`. The string `"CNetspaceLogin"` is located at address `1432c39d0`, associated with the Cisco NetAcad authentication module.

![Defined Strings](docs/screenshots/01_defined_strings.png)

### 2. Cross-Reference (XREF) Tracing
The XREF for `1432c39d0` points to `FUN_142214204`, specifically at `14221420f`. The instruction there is only a string load:

~~~asm
14221420f   LEA R8, [s_CNetspaceLogin_1432c39d0]
~~~

Since this is only string initialization, analysis proceeds to the main control-flow branch governing the login window logic.

![XREF](docs/screenshots/02_xref.png)

### 3. Main Authentication Branch
Using **Go To (`G`)** to jump to `14222706c`, the authentication branch is identified.

![Go To](docs/screenshots/03_go_to.png)

**Before Patch:**
~~~asm
14222706c   0f 85 ed 09 00 00   JNZ LAB_142227a5f
~~~
The conditional jump validates login status before allowing the program to skip the login UI block (`QWidget::hide` and subsequent login routines).

![Before Patch](docs/screenshots/04_before_patch.png)

**After Patch:**
~~~asm
14222706c   48 e9 ed 09 00 00   JMP LAB_142227a5f
~~~
The `JNZ` is patched into an unconditional `JMP`, forcing execution directly to the valid exit point of the login block.

![After Patch](docs/screenshots/05_after_patch.png)

> *Note:* An initial mistaken jump target (`0x14222aa5f`) was corrected to the valid exit address (`0x142227a5f`).

### 4. Export & Verification
The patched program is exported via **File → Export Program → Original File** and executed. The program bypasses the NetAcad login screen and opens the workspace directly and stably.

![Workspace Bypass](docs/screenshots/06_workspace_bypass.png)

---

## 📂 Repository Structure

~~~text
Cisco-Reverse-Engineering/
├── README.md
├── .gitignore
├── LICENSE
├── docs/
│   ├── report.pdf
│   └── screenshots/
│       ├── 01_defined_strings.png
│       ├── 02_xref.png
│       ├── 03_go_to.png
│       ├── 04_before_patch.png
│       ├── 05_after_patch.png
│       └── 06_workspace_bypass.png
└── analysis/
    └── notes.md
~~~

---

## 🔍 Key Findings Summary

| Item | Value |
|------|-------|
| Target Version | Cisco Packet Tracer **8.1.1** (x64) |
| String | `CNetspaceLogin` @ `1432c39d0` |
| XREF | `FUN_142214204` / `14221420f` |
| Auth Branch | `14222706c` |
| Before Patch | `JNZ LAB_142227a5f` (`0f 85 ed 09 00 00`) |
| After Patch | `JMP LAB_142227a5f` (`48 e9 ed 09 00 00`) |

---

## 📎 Evidence & Documentation

- Full report: [`docs/report.pdf`](docs/report.pdf)
- Screenshots: [`docs/screenshots/`](docs/screenshots/)
- Demo video: `[Insert Google Drive / YouTube link]`

---

## 🧾 Notes

- All addresses and byte patterns are specific to **Packet Tracer v8.1.1**.
- The patched executable is **not** distributed in this repository.
- This study is intended to illustrate static reverse engineering methodology, not to encourage piracy or ToS violation.