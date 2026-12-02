# Fujifilm X-T50 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (3 functions)** for the **Fujifilm X-T50** (Unknown, Type 8) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (ECDSA P-256 72B)**
- **Firmware Tested**: `FWUP0033.DAT` (v1.50, 110.56 MB)
- **SHA-256**: `2c360848736985531db407c8597911f1b701b4a854dc3b9b949ccc9f7b274212`
- **Ghidra 12.2 Decompilation**: **3 functions** exported across 3 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (3 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x9c02bc.bin` | `0x9c02bc` | 64-bit | `0x11c1000` | `0x15c97c8` | 1 | `decompiled/stream_02_0x9c02bc.c.gz` |
| `stream_03_0x11002bc.bin` | `0x11002bc` | 64-bit | `0x2c2d000` | `0x2c71fa4` | 1 | `decompiled/stream_03_0x11002bc.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0033.DAT
node open-camera-firmware.mjs unpack FWUP0033.DAT unpacked/
```
