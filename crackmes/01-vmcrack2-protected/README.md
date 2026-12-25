# vmcrack2.protected

## Overview
- **Source:** (https://crackmes.one/crackme/6afddc654ab951a9999da75a)
- **Architecture:** x86-64 PE64
- **Objective:** Analyze protection layers & recover valid key
- **SHA-256:** `6063361886FE37DBC261A7E72864C0EB98BFFD0A345B28D4DE0400A0F1491E3B`
- **Imphash (MD5):** `E1D69ABC76ADD7601D44F2A19B41752A`

## 1. Static Analysis
- **File Type & Packer:** 64-bit Windows console executable (3.09 MB). Missing Rich Header and has numbered sections (`/4`-`/81`) that point to a MinGW/GCC build wrapped in a custom protector (`.aegis`, `.aegisd`, `.aeg`).
- **Entry Point & TLS Callback:** Both entry point & TLS callback(`.aegis:0000000000015075`) are in `.aegis`. So, protector code runs before `main()`.
- **Notable PE Sections:** [images/.aegSections.png]
  - `.aegis`: Entropy `7.547`, `28,672 bytes`.
  - `.aegisd`: Entropy `7.909`, `45,568 bytes`.
  - `.aeg`: Entropy `5.488`, `3,145,728 bytes`.
  - `.rdata`: Entropy `7.958`.
- **Notable Strings:** 44,372 raw strings, with ascii encoding (mostly from `.aeg`).
- **Suspicious Imports:** `VirtualProtect` & `IsDebuggerPresent`.

## 2. Code Analysis (Ghidra)
- Walk through the main logic or obfuscation routine.
- Add cropped screenshots of the decompiled C code or disassembly graph with renamed variables and functions.

## 3. Dynamic Analysis (x64dbg / Wireshark / Procmon)
- Document breakpoints hit, register/memory values observed, or network/filesystem changes made at runtime.

## 4. Solution / Artifacts
- Link to your Python decoder/keygen script or paste a custom YARA rule to detect the sample.
