# fujifilm-x-t50-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T50** (`FWUP0033.DAT`, v1.50).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T50** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0033.DAT` (v1.50, 110.56 MB) |
| **Container Type** | Type 8 |
| **Support Status** | **READ-ONLY (ECDSA P-256 72B)** |
| **SHA-256** | `2c360848736985531db407c8597911f1b701b4a854dc3b9b949ccc9f7b274212` |
| **Decompiled Functions** | **3** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x9c02bc.bin` | `0x9c02bc` | 64-bit | `0x11c1000` | `0x15c97c8` | 1 | `decompiled/stream_02_0x9c02bc.c.gz` |
| `stream_03_0x11002bc.bin` | `0x11002bc` | 64-bit | `0x2c2d000` | `0x2c71fa4` | 1 | `decompiled/stream_03_0x11002bc.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0033.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0033.DAT
node open-camera-firmware.mjs unpack FWUP0033.DAT unpacked/
```
