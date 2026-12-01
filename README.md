# Panasonic Lumix DMC-LX3 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (6 160 functions / 275 091 lines of C)** for the **Panasonic Lumix DMC-LX3** (Venus Engine IV (MN103S / AM33), µITRON RTOS) — powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key as DMC-TZ6 & DMC-FZ45).
  - MD5 verified (`@0x040`): `8f4016696d71d9d5a383c7001412326a`.
  - Roundtrip verified: `SHA-256 = 7590199f8b74892e6d08d51c985ef6daf9d65aea493ac35381b9acdf73a8520f`.
- **Full C Decompilation Included (`decompiled/lx3_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM base **`0x77be0000`** (`mn10300:LE:32:default`).
  - **6 160 functions** decompiled (**99.95% clean**, **275 091 lines of C**, ~6.75 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 8 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/lx3_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77be0000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all functions |
| `decrypted_partitions/` | All 8 extracted partitions + `partitions.json` |
| `LX3__220.bin` / `LX3__220_DECRYPTED.bin` | Official & decrypted v2.20 firmware images |
| `LX3_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info LX3__220.bin
node lumix_fw_tool.mjs decrypt LX3__220.bin LX3__220_DECRYPTED.bin
node lumix_fw_tool.mjs scan LX3__220_DECRYPTED.bin
node lumix_fw_tool.mjs unpack LX3__220_DECRYPTED.bin decrypted_partitions
```
