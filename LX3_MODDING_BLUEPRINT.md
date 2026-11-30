# Panasonic Lumix DMC-LX3 — Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-LX3
- **SoC / CPU**: Venus Engine IV (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: µITRON
- **Firmware**: `LX3__220.bin` (v2.20, `6096384` bytes / `0x5d0600`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `8f4016696d71d9d5a383c7001412326a` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `7590199f8b74892e6d08d51c985ef6daf9d65aea493ac35381b9acdf73a8520f`
- **SDRAM Load Address (VMA)**: `0x77be0000`
- **Ghidra 12.2 C Decompilation**: **6 160 functions** (**99.95% clean**, 275 091 lines, 6.75 MB) in `decompiled/lx3_program_all.c`

---

## 2. Partition Table (8 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00300000` |
| `03` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00304000` |
| `04` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00308000` |
| `05` | `eep_fixx` | `0x2cb600` | `0x5000` (20 KB) | `0x0030b000` |
| `06` | `osdover` | `0x2d0600` | `0x180000` (1536 KB) | `0x00320000` |
| `07` | `osddata` | `0x450600` | `0x180000` (1536 KB) | `0x004a0000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: LX3 v2.20 ===
Partitions: 8
Program VMA (detected): 0x77be0000
Free Code Cave (0xFF) : 0x2823a0..0x2bffff (247.1 KB)
  DMC-          -> 0xff10:"DMC-LX3"
  .upd          -> 0x22dc8f:"A:\\LX3e.upd", 0x22dc9a:"A:\\LX3.upd"
  .AHX          -> 0x23b018:"w\\LX3.AHX", 0x23b022:"\\LX3E.AHX"
  FIRMWARE.BIN  -> 0x251409:"B:\\FIRMWARE.BIN", 0x251419:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x2513eb:"B:\\ROMDATA.BIN", 0x2513fa:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x2510ff:"B:\\SETUP.ADJ", 0x25110d:"A:\\SETUP.ADJ", 0x2513cf:"wB:\\SETUP.ADJ"
  .RW2          -> 0x24fed0:".RW2", 0x251195:".RW2", 0x251250:".RW2"
  .RAW          -> 0x25119b:".RAW", 0x251256:".RAW", 0x2514c2:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ not found
```
