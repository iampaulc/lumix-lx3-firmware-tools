# Session Handoff — Panasonic Lumix DMC-LX3

Point any AI agent or developer to `HANDOFF.md` + `LX3_MODDING_BLUEPRINT.md`.

## Verified State
- **Bit-for-Bit Decryption & Re-signing**: Verified via `lumix_fw_tool.mjs` (SHA-256: `7590199f8b74892e6d08d51c985ef6daf9d65aea493ac35381b9acdf73a8520f`).
- **Extracted Partitions**: All **8 partitions** in `decrypted_partitions/`.
- **Full C Decompilation**: **6 160 functions** (99.95% clean, 275 091 lines) in `decompiled/lx3_program_all.c` + `decompiled/functions_index.txt` (base VMA `0x77be0000`).

## Quick Commands
```bash
node lumix_fw_tool.mjs info LX3__220.bin
node lumix_fw_tool.mjs decrypt LX3__220.bin LX3__220_DECRYPTED.bin
node lumix_fw_tool.mjs scan LX3__220_DECRYPTED.bin
node lumix_fw_tool.mjs unpack LX3__220_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack LX3__220_DECRYPTED.bin decrypted_partitions LX3_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt LX3_MOD_DEC.bin LX3_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin lx3_program.elf auto
```
