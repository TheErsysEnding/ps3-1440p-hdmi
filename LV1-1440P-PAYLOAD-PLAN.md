# PS3 → real 2560×1440: lv1 payload — roadmap

Status: 2026-12-04. Test PS3: CECH-2504, 4.93 Evilnat D-PEX, webMAN 1.47.48f.

## 1. Starting point — what already works

- **The PS3 outputs real 2560×1440 at 29.97 Hz over HDMI.** Achieved with a RAM patch of lv1's timing table: the 1080p entry (lv1 `0x13EDC8`) → 2560×1440 active, 3300×1500 total; description record `0x13F268` → 30 Hz. Clock: 3300·1500·30 = 148.5 MHz (= the 1080p60 clock, which the HDMI chip handles safely). Confirmed on an Elgato HD60 S+ (OBS reports 2560×1440) and on a Full HD monitor. Procedure: [HOW-TO.md](HOW-TO.md).
- **TEE Vanced renders fully in 2560×1440** (framebuffer pitch 10240), test build `275-68ea53b-dirty`. At runtime it patches its own sysutil size table through PS3MAPI (`gfx.c` → `patchSysutilSizeTable`).
- The whole display chain has been examined (4 agents + hardware tests).

## 2. The one remaining blocker

The RSX **reads** only a 1920×1080 window from the (2560-wide) framebuffer and places it 1:1 in the top-left corner of the 2560×1440 raster — black L-shaped borders.

- This **read size (image-in)** lives in a protected RSX MMIO register, presumably **PCRTC `0x600820`** (width) + a height register in the PCRTC range `0x600xxx`.
- Only lv1 writes this register, and it **re-derives 1920 on every flip** and writes it again. That is why no RAM poke holds: the flip overwrites it within ~33 ms.
- The lv1 code that does this (mode-set helpers `0x378188`/`0x377968`, reached from the mode-set function `0x3755E4`) is in an **encrypted lv1 segment** (`0x377000`–`0x380000`, entropy 7.8) and cannot be read in the dump → a static code patch is impossible.
- The readable alternatives (resolution table `0x89E690`, sysutil functions `0xA382A4`/`0xA3859C`) have been tested: no effect, or the XMB turns black.

**Conclusion:** Not solvable with webMAN pokes alone. It needs code with hypervisor access that is fast enough to write every frame.

## 3. Goal of the payload

Make the RSX **scan 2560×1440 1:1**: image-in register = 2560×1440, FP scaler set to NATIVE (no scaling), set again every frame so it overrides lv1's re-derivation. The 2560×1440 output raster is already provided by the existing timing patch.

## 4. Architecture — lv2/CFW kernel payload

No app-level way (confirmed: no `cellGcm` API, no FIFO command, the `lv1_gpu_context_attribute` opcodes carry no source size). So a **kernel payload** (an sprx plugin like a webMAN plugin, or a mamba/Cobra payload):

1. **Find the RSX register base at runtime.** The base is in the device struct (`[ctx+0x18]` in the mode-set function) or behind an lv1 TOC pointer. Cleanest: hook `lv1_gpu_context_attribute` (lv1 call **225**) in the payload and read the base from the context. Register = base + `addis 0x60/0x68` + offset, head stride `0x2000`.
2. **Hook into the flip.** Either use the VBLANK interrupt (`lv1_gpu_context_intr`, call 227 / the VBLANK event) or hook the flip path (opcode `0x102` DISPLAY_FLIP).
3. **Write every frame**, right **after** lv1's re-derivation: image-in width = 2560 (`0xA00`), height = 1440 (`0x5A0`). Write primitive: the CFW's own lv1 poke (syscall 8 / PS3MAPI `LV1_POKE`) to `base+0x600820` — the same primitive webMAN uses, just from inside the kernel and without HTTP latency.
4. **Set the FP scaler to NATIVE once:** `FP_TG_CONTROL` = base+`0x680848`, bits 8–9. Do **not** touch the **output** timing register `0x680820` (FP_HDISPLAY_END, from table `0x13EB60`).

## 5. Open questions — and how to settle them (before building)

| # | Question | How to settle it |
|---|---|---|
| 1 | Is `0x600820` really the image-in width? Where is the height? | M1: read registers `0x600800`–`0x600840` at runtime, compare with 1920/1080; then a single write and watch one frame. |
| 2 | Live EA of the RSX register base | Read the device struct in the `context_attribute` hook (at runtime, simpler than statically). |
| 3 | Does the CFW lv1 poke reach MMIO EAs? | Test from the kernel payload (webMAN may manage it over HTTP too, but too slowly). |
| 4 | Is the FP scaler already NATIVE? | Read `0x680848`. |
| 5 | Write timing (after flip, before scanout) | VBLANK-synchronous; if needed, in the flip callback chain. |

## 6. Milestones (incremental, each testable on its own, RAM only)

- **M1 — Read:** a minimal payload that finds the RSX register base and **only reads** `0x600800`–`0x600840` + `0x680840`–`0x680850` and writes them to a log. Confirms the register identity without any risk.
- **M2 — Single write:** set the image-in width to 2560 once, right after a flip; does a wider picture flash up for one frame? → register confirmed.
- **M3 — Per-frame hook:** a VBLANK/flip hook that writes 2560×1440 every frame → stable full 1440p.
- **M4 — Scaler & stability:** FP_TG_CONTROL NATIVE, output timing consistent, stable for minutes, no emergency shutdown.
- **M5 — Packaging:** as a webMAN plugin / mamba payload + a TEE Vanced 1440p build, behind a switch (like the existing marker file).

## 7. Build & test

- Build the payload with ps3dev/PSL1GHT (for an sprx) or with the Cell SDK on the Windows VM (like the test build). Load it through the webMAN plugin loader or mamba.
- Always iterate in RAM only. A reboot restores everything. **Never flash lv1.**
- The existing dumps (`LV1-FW4.93.bin`, `dump_full.bin`, `dump_lv1.bin`) serve as reference; the encrypted helper area stays unreadable, but this approach does not need it.

## 8. Risks

- Hypervisor level: a wrong register value can hang the graphics → emergency shutdown (happened twice). All RAM only; a reboot fixes it.
- Do not touch the encrypted segment; do not change the output timing (`0x13EB60`, `0x680820`).
- Build in an off switch; develop only on the test PS3.

## 9. References (saved in the working folder)

`sys_rsx.cpp`, `cellGcmSys.cpp`, `cellVideoOut.cpp`, `ps3gpu.h`, `lv1call.h`, `marcan_lv1.txt`, `nvreg.h` (NV04 display registers), `psdevwiki_rsx.txt`, `ps3mapi_payload.h`/`wm_ps3mapi.h` (PS3MAPI lv1 poke).

lv1 GPU calls: `gpu_context_attribute` = 225 (6 args: ctx, opcode, p1–p4); DISPLAY opcodes 0x100 mode, 0x101 VSync, 0x102 flip, 0x104 buffer, 0x108 VBlank. The image-in size is in **none** of these opcodes → hence the direct register approach.
