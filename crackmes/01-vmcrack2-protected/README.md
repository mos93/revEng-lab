# vmcrack2.protected

## Overview
- **Source:** (https://crackmes.one/crackme/6afddc654ab951a9999da75a)
- **Architecture:** x86-64 PE
- **Objective:** (e.g., Bypass password check / Extract C2 domain)
- **SHA-256:** `6063361886FE37DBC261A7E72864C0EB98BFFD0A345B28D4DE0400A0F1491E3B`

## 1. Static Analysis
- **File Type & Packer:** (Output from Detect It Easy / PEStudio)
- **Notable Strings:** (Hardcoded IPs, URLs, error messages, XOR keys)
- **Suspicious Imports:** (e.g., `VirtualAlloc`, `CreateRemoteThread`, `InternetOpenA`)

## 2. Code Analysis (Ghidra)
- Walk through the main logic or obfuscation routine.
- Add cropped screenshots of the decompiled C code or disassembly graph with renamed variables and functions.

## 3. Dynamic Analysis (x64dbg / Wireshark / Procmon)
- Document breakpoints hit, register/memory values observed, or network/filesystem changes made at runtime.

## 4. Solution / Artifacts
- Link to your Python decoder/keygen script or paste a custom YARA rule to detect the sample.

## 5. Indicators of Compromise (IOCs) *(Malware Only)*
- **Hashes:** 
- **Network:** (Defang URLs/IPs, e.g., `hxxp://malicious[.]example[.]com`)
- **Host:** (Registry keys, mutexes, dropped file paths)
