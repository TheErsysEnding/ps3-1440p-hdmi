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

---

## 10. Revised approach (2026-12-16): register resolved, but MMIO is payload-only

Two things changed since the plan above:

1. **The image-in register and its live address are resolved** (findings 2a): RSX MMIO base EA = `0x28000000000`, image-in = `0x28000600820` (head0, `+0x2000` for head1). The clear writer is `0x223C70`; the value it stores comes in as its 3rd argument (`r5`).
2. **webMAN cannot reach that MMIO, and probing it is dangerous.** Measured: `/peek.lv1` / `/poke.lv1` address only the 256 MB main RAM; a high-EA access **hard-crashed the console** (instant power-off, PSU lockout, ~60 s mains unplug). So there is no peek/poke shortcut — the register is reachable only from code running in lv1 context.

### Absolute rule: RAM only, never flash

Every step here is a **temporary RAM change**, reverted by a power cycle. **Never write lv1 (or any) flash.** A bad RAM poke or a crashing payload → hard-off → unplug ~60 s → clean boot. A bad *flash* write would hard-off on **every** boot, recovery mode included — unrecoverable. The 30-second XMB auto-revert covers a bad *video mode*; it does **not** catch an lv1 code fault, so a wrong code byte = immediate hard-off (recovered only by the power cycle, which is why RAM-only is safe and flash is forbidden).

### Route A — patch lv1's own writer in RAM (quick, RAM-only, risky)

lv1 already writes `0x600820` every flip. Instead of a separate per-frame hook, change the **value** lv1 writes, by patching the one clear instruction in `0x223C70`:

- At **`0x223C80`**: `or r29,r5,r5` = `7CBD2B78` → **`addi r29,r5,640`** = **`3BA50280`**.
- Effect: image-in becomes lv1's own value **+640**, i.e. 1920→2560 (and 1919→2559). Using the delta 640 makes it **encoding-agnostic** — correct whether the register holds width or width−1. lv1 re-applies it every flip, so no hook is needed.
- Poke: `/poke.lv1?223C80=3BA50280` · revert: `/poke.lv1?223C80=7CBD2B78` (or reboot).

Staging, safest first — do **not** skip straight to the patch:

- **P0 (read-only, low EA, safe):** `/peek.lv1?223C70` and a few words around it; compare with `LV1-FW4.93.bin`. This is a **low** address (< 256 MB), unlike the crash-causing high MMIO EA, and it answers two unknowns at zero risk: does webMAN reach lv1 **code**, and does the running lv1 match our dump?
- **P1 (no-op write):** poke `0x223C80` back with its **current** bytes `7CBD2B78` (identical). If accepted and the console stays up, lv1 code is writable in RAM.
- **P2 (the +640 patch):** only with the **TEE Vanced 1440p app running** (its framebuffer is 2560 wide, pitch 10240 — the XMB's is not, so don't test on the XMB). Apply `3BA50280`, watch the Elgato: if the black L-borders fill and the picture becomes full-width 2560, `0x600820` **is** the read width and real 1440p scanout works. Revert or reboot before using normal 1080p (the patch would make 1080p 2560-wide too).

**P0 + P1 result (2026-12-16, on the console):**
- **P0 passed:** `peek.lv1?223C70` returned bytes **identical** to `LV1-FW4.93.bin` for all 16 words. So webMAN reaches lv1 **code** (not just data tables), and the running lv1 **is** this image (no protected copy). Reachability is confirmed.
- **P1 accepted:** `poke.lv1?223C80=7CBD2B78` (no-op) → HTTP 200, readback correct, no crash, function intact. But a no-op write **does not prove** the write lands (same-value-in = same-value-out is indistinguishable from "ignored"). What we do know: webMAN definitely writes this low RAM region (dozens of effective timing/PLL data pokes at `0x13Exxx`/`0x13F4xx`), and the code is in the same RAM — so very likely writable, not hard-proven.

**Route A caveats (why it may still silently fail, and why B is cleaner):**
- **I-cache (the open risk):** a RAM write does **not** invalidate the PPE instruction cache, and Cobra's lv1-poke is a data primitive — it does not `icbi` the patched line. **If** `0x223C70` runs every flip it stays cached, and the patch reads as a no-op; **if** `0x600820` is set only per mode-set, `0x223C70` is cold and the 720p→1080p switch re-fetches the patched instruction, so it takes. Which one holds is **not established** — the measured "reverts in ~33 ms" was the RAM shadow `0x1046D60`, not the MMIO register, so the register's refresh rate is unknown. (Correction: an earlier draft here called `0x223C70` "the per-flip writer" as if proven — it is not.) So the I-cache may or may not block a webMAN patch; Route B removes the doubt by issuing `icbi` itself.
- **Reachability:** ruled out by P0 (running lv1 == dump).
- **Crash:** the patched instruction is itself valid (`addi`), so no illegal-instruction fault; the main failure modes are display corruption (revert/reboot) or, if `0x600820` is not the width, unpredictable visuals — lower crash risk than the MMIO-EA peek, but still lv1 code.

**So P2 is a real experiment with distinguishable outcomes** (the 720p→1080p switch gives `0x223C70` a re-fetch chance): borders fill **and stay** → `0x600820` is per-mode-set and Route A works durably; fill **for ~1 frame then revert** → the write and register are confirmed but a per-flip path resets it (→ Route B); **no change** → either I-cache (if the writer is hot) or not-the-width. A positive result proves everything and saves the Route B build, so P2 is worth running; a negative is ambiguous but still narrows it. Downside is a recoverable glitch, RAM-only.

### Route B — a loaded (not flashed) lv1/mamba payload (robust)

The proper version: a payload loaded at runtime via the CFW's payload/plugin loader (mamba/Cobra), **never flashed**, that runs in lv1 context and:
1. resolves `base = *(*(r2-0x6FE0))` = `0x28000000000` (or reads it the same way `0x223C70` does),
2. on each VBLANK/flip (opcode `0x102`) writes `0x600820`/`0x602820` = 2560 (and `FP_TG_CONTROL 0x680848` NATIVE once), **with a proper I-cache/eieio barrier**,
3. sits behind the existing marker-file switch, and is gone after a reboot.

This avoids the I-cache and reachability problems of Route A and is the real M3. It needs the ps3dev/mamba build, so Route A/P0–P2 is the cheap way to first **confirm** `0x600820` is the width before investing in it.

### Order of work

P0 (safe, read-only) → P1 (no-op poke) → P2 (the +640 patch, 1440p app running) to confirm the register; then Route B for a stable per-frame version. Everything RAM-only; a reboot is the reset; flash is never touched. The content-tiling above ~154 MHz (findings 1d) is separate and only matters above ~35 Hz — 1440p30 is the clean target this unlocks.

## 11. P2 design for approval (2026-12-16) — the four questions

**1. Hook location.** `0x223CA8` (inside `0x223C70`) is the **sole** writer of RSX `0x600820` in all of lv1 — it is the only `addis 0x60` / `addi 0x820` / `stwx` sequence in the image. Every path that sets the read width (mode-set and the per-flip re-apply that the "reverts in ~33 ms" test proved) funnels through it. So **one patch point covers per-flip automatically**; there is no need to find the specific flip caller, and no separate hook/code-block in free RAM is needed to change the *value*. (A direct-MMIO-write hook into the flip path is possible but unnecessary given the funnel.) The value patch is one word at **`0x223C80`**: `or r29,r5,r5` `7CBD2B78` → `addi r29,r5,640` `3BA50280` (value+640 = 1920→2560, encoding-agnostic).

**2. I-cache — the honest verdict.** A webMAN RAM write does **not** invalidate the PPE instruction cache, and Cobra's lv1-poke is a data primitive (no `icbi`). **If** `0x223C70` runs every flip it stays cached and the patch would not take; **if** `0x600820` is set only per mode-set, `0x223C70` is cold and the 720p→1080p switch re-fetches the patched word, so it takes. Which holds is not established (the "33 ms revert" was the RAM shadow, not the register), so P2's outcome is genuinely uncertain, not a foregone no-op. `icbi`/`isync` can only be issued by code executing in the proper context; webMAN-poke alone cannot do it. **Conclusion: a pure-webMAN RAM code-patch (Route A) is not a reliable solution** — it is only worth one *opportunistic* shot (P2). The durable fix is a **loaded HV payload (Route B, mamba-class)** that, after writing `0x223C80` (or writing `0x600820` MMIO directly each flip), runs `dcbst; sync; icbi; isync` on the line. This payload is **loaded at runtime, never flashed**, and gone on reboot.

**3. Reversibility.** The patch is a single 4-byte **aligned** word, and an aligned word store is atomic on PPC — there is no half-written-instruction hazard, and for hot code the I-cache additionally shields the CPU from ever seeing an intermediate state. Removal: write the original `7CBD2B78` back (Route B also issues `icbi` after). The payload keeps the original word and restores it on unload. Nets: a bad *video mode* is caught by the 30-second XMB auto-revert; a bad *lv1 code* byte is **not** — the net there is the power-cycle (RAM clears). Flash is never touched, so nothing can persist across a reboot.

**4. Conclusive write test (safe, no executing code).** Slot **`0x5901CC`** — zero-padding right after `blr @0x5901C8`, with **zero** branch-target references, so it is never executed. Test: `poke.lv1?5901CC=C0FFEE00` → `peek.lv1?5901CC` (reads `C0FFEE00` ⇒ the write **hard-lands** at a code-segment RAM address, which P1's no-op could not prove) → restore `poke.lv1?5901CC=00000000`. Zero execution risk. Note it proves the *write lands*, not that the I-cache will re-fetch executing code — only the patch taking can show that.

**Net recommendation:** the write test (`0x5901CC`) is now **done and passed** — webMAN hard-writes lv1 code RAM (wrote `C0FFEE00`, read back, restored). So **P2 (`0x223C80=3BA50280`, TEE Vanced 1440p app running, revert after) is worth running** — its outcome distinguishes per-mode-set (Route A works) from per-flip (needs Route B), and a hit saves the whole build. If P2 does not take, **Route B** (loaded payload with `icbi`) is the real result. All RAM-only, addresses < 16 MB, never flash. (dev_blind can be disabled as extra flash-write insurance; it does not block these lv1 pokes — confirmed on the console.)

## 12. P2 result (2026-12-16): no-op — Route A is dead

P2 was run with the v4.0.3 1440p app rendering real 2560×1440 (log `[gfx] ready: 2560 x 1440, pitch=10240`, Elgato 2560×1440 @ 29.97). The writer was patched live and verified in RAM (`0x223C80` `7CBD2B78` → `3BA50280`), then the user toggled 720p→1080p to re-run the mode-set. **Result: no change** — the scanout kept reading 1920 (black borders stayed, the 4th language column stayed clipped; mode-state `0x376920` = 1920×1080, pitch 8192).

**So Route A is dead, not merely doubted.** The most likely cause is the I-cache: `0x223C70` is a hot per-flip writer, its cache line held the old `or r29,r5,r5`, the mode-set toggle did not evict it, and webMAN cannot `icbi`. Register identity, code identity and RAM-code writability are all confirmed; only instruction-cache coherency blocks a webMAN patch of hot code.

**Honest caveat:** a no-op cannot, by itself, prove the patch ran — it is also formally consistent with "`0x600820` is not the read width." The I-cache explanation is the most likely given the single-funnel disassembly, but `0x600820` = width stays an inference. **Route B resolves both at once:** its first action reads `0x600820` live (confirming the width) before writing it.

**Route B is now the only path** for the scanout width: a loaded (never-flashed) mamba-class HV payload that, in lv1 context, writes `0x600820`/`0x602820` = 2560 each flip (or patches `0x223C80` once) **and** issues `dcbst; sync; icbi; isync`. That is a real ps3dev/mamba build, not a poke — a separate decision. Everything up to this register is solved; this is the frontier.

## 13. Route B spec (2026-12-16): the HV payload

Route B runs code in **lv1/HV context**, loaded at runtime, **never flashed**, gone on reboot. Everything it needs is already resolved from the dumps.

**The one gating question (CFW-specific, must be answered first):** what HV-code-execution path does this Evilnat 4.93 D-PEX / Cobra 8.5 setup expose? webMAN's lv1-poke is data-only (no `icbi`, proven), so it cannot install a working hook by itself. Candidates to confirm on the actual CFW: a chained **Cobra payload** (loaded with cache coherency by the payload loader), an entry in the CFW's **boot-time lv1-patch table** (applied coherently at boot), or a Cobra **syscall-8 "install lv1 hook"** primitive if 8.5 has one. This is not derivable from the dumps — it is a CFW-internals research step for whoever knows this CFW. Until it is known, Route B cannot be built; everything below is the payload *logic* to drop into whichever mechanism wins.

**Resolved constants (from §10):** RSX MMIO base `0x28000000000` (live: `*(*(r2-0x6FE0))`, i.e. `r11=*(0x353058)=0x363E60`, `base=*(0x363E60)`). image-in `base+0x600820` (head0), `+0x602820` (head1). FP_TG_CONTROL `base+0x680848`. The single clear writer is `0x223C70`; its value instruction is `0x223C80`.

**M1 — read-only payload (do this first, confirms the register):** in HV context, read `base+0x600820`, `base+0x602820`, `base+0x680820` (FP output raster, sanity), `base+0x680508` (VPLL, sanity) and log them. If `0x600820` reads ~`0x077F`/`0x0780` (1919/1920) at 1080p and stays ~1920 while the output raster is 2560, **`0x600820` is confirmed the read width** — the one thing the P2 no-op could not prove. Lowest risk, no display change.

**M2 — set the width.** Two equivalent options, both needing the HV `icbi` webMAN lacks:
- **(a) code-patch + flush:** write `0x223C80 = 3BA50280` (the Route-A word), then `dcbst; sync; icbi; isync` on that line. lv1's own per-flip calls then write value+640 = 2560. Simplest; affects 1080p too, so gate it on the 1440p marker / mode.
- **(b) flip hook:** hook the DISPLAY_FLIP path (gpu_context_attribute opcode `0x102`) and write `base+0x600820 = 0x0A00`/`0x09FF` (+`0x602820`) and `FP_TG_CONTROL` NATIVE each flip, after lv1's own write. More code, but conditional and self-contained.

**M3 — switch + package.** Gate on the existing marker file `/dev_hdd0/tmp/TEE_Vanced/1440p`; keep the original `0x223C80` word and restore it + `icbi` on unload; develop only on the test PS3; RAM-only, reboot is the reset, never flash.

**Expected payoff if it works:** lv1/the payload writes 2560 into the (I-cache-coherent) scanout width each flip → the RSX reads the full 2560 → the clipped 4th language column (§2b) appears → real full 2560×1440 at 29.97 Hz. The content-tiling limit (§1d) only matters above ~35 Hz, so 1440p30 is the clean target.

### 13a. Gating result (2026-12-16): mechanism confirmed, toolchain not ready

Checked against the real CFW and the local disk:
- **Mechanism:** the coherent HV-exec path is the **Cobra/Mamba payload itself** (boot-time lv1 patching, applied with a cache flush) — i.e. the "chained payload / boot lv1-patch table" candidate. A syscall-8 "install lv1 hook" could not be confirmed (the CFW is a binary PUP, not unpacked). webMAN lv1-poke stays data-only (P2 proved it).
- **Toolchain: not ready.** No working `ppu-gcc`; the Cell SDK VM builds only PPU apps, not HV; the ps3dev installs target lv2 userland, not lv1/HV bare-metal. No Mamba/Cobra source locally — only the binary `PS3UPDAT.PUP`.
- **So Route B is a real, not-yet-startable build project.** Three prerequisites, none derivable from the dumps: **(a)** Mamba source (open source, from GitHub); **(b)** a verified bare-metal PPC64 HV toolchain; **(c)** the exact payload-load mechanism for this Evilnat/Cobra 8.5. M1 (the read-only HV payload) presupposes all three.

The payload *logic* (§13) is complete and grounded; the gap is purely the HV build/load environment. This is the decision point: take on the HV-payload build project, or stop at the current documented result (working 1440p30 signal, the clock lever, and the scanout mapped to one register with the fix fully specified).

## 14. Route B scoping (2026-12-16): two non-flash paths

The goal is a hook that writes the scanout width (`0x600820`=2560) coherently, **without flashing**. Scoping found the flash-free routes and the one hard constraint.

**The constraint that rules out the "obvious" build.** This CFW's Cobra payload lives in **`/dev_flash/sys/stage2.{cex,dex}`** (seen in the console's dev_flash). Editing it = a flash write — forbidden. And a key fact from the record: a CFW kernel payload runs in **lv2 context**, which can read/write lv1 memory (that is what webMAN's lv1-poke does) but has **no clean way to run code in lv1/HV context or `icbi` lv1's instruction cache** — exactly why the P2 RAM patch was a no-op. So any approach that relies on patching hot lv1 code from lv2 at runtime fails the same way. Two routes get around this:

**Path A — custom Mamba payload, loaded from HDD (non-flash).** A minimal **standalone kernel plugin** (coexistent with Cobra, not a Mamba fork) is cleaner than swapping the whole Cobra. The CFW reads `/dev_hdd0/plugins/kernel/boot_plugins_kernel.txt` **every boot** and loads the listed plugins fresh into kernel memory — **on the HDD, never flash**. Not permanent: delete the file / entry → next boot it is gone, stock again. Boot-safety nuance: a buggy *kernel* plugin can hang the boot, but it is always removable (recovery/safe mode, FTP, or the HDD on a PC) — never a flash brick. The clean build base (clear_icache `dcbst/sync/icbi/isync`, the coherent function-call-patch infra) is in `aldostools/Mamba` even if we ship only a minimal plugin. Plan:
- Source: `aldostools/Mamba` (GPL-3). Toolchain: `ps3toolchain` (bucanero/ or ps3dev/), open-source autobuild — **not** the Cell SDK (which only builds PPU apps).
- Add our patch to Mamba's **boot-time lv1-patch set**: at boot, before the display writer `0x223C70` is ever executed (so its I-cache line is still cold and no `icbi` is needed), patch `0x223C80` `7CBD2B78`→`3BA50280`, or install a flip hook that writes `0x600820`/`0x602820`=2560 + `FP_TG_CONTROL` NATIVE. Gate it on the marker file.
- Caveats to confirm on Evilnat: that its built-in Cobra can be disabled and Mamba loaded from HDD instead (the "nocobra" path), and the exact point in Mamba's init where lv1 is patched coherently. Mamba cannot run alongside Cobra, so this swaps the CFW's payload for the session (reversible, non-flash).
- Effort: real build project — set up ps3toolchain, build Mamba, add ~20 lines, test-load. Days, iterative, crash-prone (RAM-only, reboot recovers).

**Path B — poke-only trampoline (no toolchain, no flash, webMAN only).** Sidesteps the I-cache without any build: redirect a **data function-pointer** that lv1 calls per flip (a data write — no I-cache issue) to a small routine we **inject into cold lv1 RAM** (never-executed scratch, so the first call fetches it fresh — no stale I-cache). That injected routine runs **in lv1 context**, so it can write `0x600820`=2560 (and `icbi` if it also patches the writer) and then tail-call the original target. Everything is webMAN `/poke.lv1` into the low (<16 MB) RAM we have proven writable.
- Found so far: the lv1 `gpu_context_attribute` (call 225) **opcode dispatcher is at ~`0x210500`–`0x2112E0`** (flip `0x102` at `0x210E24`), and lv1 has ~10 000 indirect calls (`bctrl`). What remains: pin down one per-flip indirect call whose pointer sits in **writable** RAM, hand-assemble the ~10-instruction routine, and find a cold scratch region (the padding runs like `0x5901CC`, or a larger free block).
- Effort: more reverse-engineering, no build; most delicate (a wrong pointer or routine = hard crash, reboot recovers). Constraint-perfect: RAM-only, no toolchain, no Cobra/Mamba swap.

**Feasibility verdict:** Route B is **feasible without flashing**, two ways. Path A is the more standard, more reliable route but needs a toolchain and a Cobra→Mamba swap; Path B needs no build but more RE and is the most delicate. Both honor RAM-only / never-flash. The **most non-permanent** way to test is the Path-B poke prototype (pure RAM, gone on reboot, no persistent file at all); package as a boot_plugins plugin only afterward, for convenience. Recommended next concrete step either way: still **M1 read** — confirm `0x600820` is the width — which Path A does cheaply in Mamba at boot, or Path B does once the trampoline runs.

Sources: aldostools/Mamba, Ps3itaTeam/MAMBA, bucanero/ps3toolchain, ps3dev/ps3toolchain, Evilnat/Cobra-PS3, PSDevWiki (Boot Order, Hypervisor RE), webMAN-MOD wiki.

## 15. The coherence mechanism, found (2026-12-16): vtable hijack → lv1-context installer

This is what P2 was missing and what both paths need: a way to run a one-shot routine **in lv1/HV context** (where `icbi` works), reachable without flash.

**Hijack point (found in the dump):** the lv1 `gpu_context_attribute` **opcode `0x100` (MODE)** handler makes a C++-style **vtable call** at `0x2108CC`:
```
2108b4: ld r11,0(r9)      ; vtable = *(object)
2108bc: ld r9,120(r11)    ; method OPD = *(vtable+0x78)
2108c4: ld r9,0(r9)       ; entry = *(OPD)
2108c8: mtctr r9 ; 2108cc: bctr
```
The method slot at **`vtable+0x78`** is **data**. Overwriting it (a data poke — no I-cache hazard) redirects the call. It fires on every **mode-set** (resolution switch), and the redirected code runs **in lv1 context**, so it can `icbi`.

**The installer (one-shot, runs in lv1 context):**
1. patch the hot writer: store `0x3BA50280` to lv1 `0x223C80`;
2. `li r3,0x223C80; dcbst 0,r3; sync; icbi 0,r3; isync` (Mamba's `clear_icache` — the exact routine the console session found in `aldostools/Mamba` lv2/src/patch.S);
3. jump to the original method entry (saved from `vtable+0x78`) so the mode-set completes;
4. optionally restore the slot so it runs once.
After it runs once (trigger: a 720p→1080p switch), lv1's own per-flip writer is patched **and** I-cache-flushed → it writes value+640 = 2560 every flip → full-width 2560 scanout. This is exactly the coherent patch P2 could not achieve from lv2.

**Answer to "how does an lv2 plugin patch lv1 coherently":** it does **not** do it from lv2 — it installs this trampoline (a data write to `vtable+0x78`) so the `icbi` executes in lv1 context. The same mechanism works from pure webMAN pokes **or** from a loaded plugin; the plugin just builds the installer reliably and can resolve the live vtable address at runtime (far easier than from a static dump). If Cobra 8.5 exposes a "run function in lv1" primitive, that replaces the vtable hijack with a direct HV call — cleaner; the console session is checking.

**Honest execution verdict.** Poke-only is now *mechanically* viable (hijack point + installer logic known), but executing it means hand-assembling the HV installer and poking it **blind** into cold RAM — one wrong opcode = hard crash, no debugger. The minimal **plugin** (toolchain being set up) implements the identical mechanism with compiled code, resolves the live vtable itself, and is **equally non-permanent** (removable HDD file, never flash). So the RE confirms the non-flash path is real; the reliable way to run it is the plugin, not blind hex. M1 (read `0x600820` to confirm the width) is the plugin's safe first action.

### 15a. Deployment safety: test at runtime, never via boot_plugins first

To avoid any boot-hang risk entirely, **load the plugin at runtime (webMAN plugin loader), NOT via `boot_plugins_kernel.txt`, while testing.** Then a crash is cleared by a plain reboot (the plugin does not auto-load) — the console boots normally: no boot-hang, no FTP race, no HDD removal, no `eid_root_key`.

- An FTP "quick-restore on boot-hang" is **unreliable**: if the plugin hangs the boot before the network/FTP service starts, FTP is not reachable. Do not rely on it as the safety net.
- Only add the plugin to `boot_plugins_kernel.txt` **after** it is proven stable across many runtime loads. Back up any existing boot_plugins file before editing it. A boot-hang then is recovered via **recovery/safe mode** (which does not load boot_plugins), not FTP.
- Everything stays non-flash; the `eid_root_key` stays local and is never needed for this.

## 16. M1 finalized (2026-12-16): read 0x600820 in lv1 context

Cobra 8.5 primitives (per the console session, from `aldostools/Mamba`, Cobra-API-shared): **`sys_cfw_lv1_call`** = syscall 10 `(a1..a7, num)` — almost certainly an lv1 **HV-call-by-number** (invokes an existing lv1 syscall), **not** a run-arbitrary-address call, so it cannot run our installer directly (verify the body in-source). Plus **lv1-poke** opcodes `0x7013–0x7019` (data writes to lv1 RAM — no `icbi`, as P2 showed). Mamba also has an **lv1/ module** (`hvcall.S`, `device.c`…) that runs in lv1 context — usable only if we swap Cobra→Mamba.

So, coexistent with Cobra, the lv1-context execution comes from the **§15 vtable hijack**. **M1 (read-only, confirms the width):**
1. lv1-poke a tiny **reader** routine into cold lv1 RAM (never-executed scratch): `base = *(*(r2-0x6FE0))`; `v = *(base+0x600820)`; store `v` to a fixed scratch slot (e.g. `0x5901CC`); also stash `*(base+0x680820)` (FP raster) and `*(base+0x680508)` (VPLL) as sanity; return to the original method.
2. lv1-poke the `vtable+0x78` slot (from `0x2108CC`) to point at the reader.
3. trigger one mode-set (720p→1080p) → the reader runs once **in lv1 context**.
4. restore the vtable slot; `peek.lv1?5901CC` → the stashed value.
If `0x5901CC` holds ~`0x077F`/`0x0780` (1919/1920) at 1080p and ~1920 while the raster is 2560, **`0x600820` is confirmed the read width** — the thing P2 could not prove. Read-only on the RSX; the only RAM changes are the cold reader + the vtable slot, both restored.

**Verify-points before trusting M1 (do not assume — P2's lesson):** (a) `sys_cfw_lv1_call` exact semantics (by-number vs address) — a quick source read; (b) whether Cobra's lv1-poke makes the injected reader bytes coherent enough to **fetch** (it must reach memory with `dcbst`/`sync`; the clock-table pokes taking effect suggests data writes do reach memory, but instruction fetch is stricter — if not, the reader must itself be installed by Mamba's lv1 module, path A); (c) resolve the **live** `vtable+0x78` address at runtime (easy on-console, hard from a static dump). M2 is the same mechanism with the installer (patch `0x223C80` + `clear_icache`) instead of the reader.

**Build/test:** build as a minimal lv2 kernel plugin (ps3toolchain), **runtime-load** it (not boot_plugins) per §15a. Coexists with Cobra, never flash, reboot clears it.

## 17. M1 concrete form (2026-12-16): minimal plugin spec

Target of M1 (read-only): get the live value of RSX MMIO `0x28000600820` out to where we can read it, to confirm it is the scanout read width. All lv2→lv1 memory moves are Cobra's lv1-poke/peek; the MMIO **read itself must run in lv1 context** (webMAN's lv1-peek cannot reach MMIO — it crashed on that EA).

**(a) Loading.** Build as a **minimal lv2 kernel plugin** (`.sprx`), the tiny subset only — do **not** pull in the Mamba code that hits the GCC ICE. For testing, **runtime-load** it (not `boot_plugins_kernel.txt`), per §15a: a crash clears on reboot. Add to boot_plugins only once stable.

**(b) Entry / init.** On load, the plugin's init runs the install-and-read sequence once. Coexists with Cobra.

**(c) The lv1-context read — mirror Mamba's own lv1-patch flow.** This is the crux and the honest uncertainty (P2's lesson: don't assume coherency). The plugin runs in **lv2**; it must get a short routine to run in **lv1 context** to read MMIO. **Use Mamba's proven mechanism, not a guess:** in the local `aldostools/Mamba` source, read how its `lv1/` module / `hvcall.S` installs an lv1 patch coherently (the exact `dcbst/sync/icbi/isync` flow and the context it runs in), and mirror it for this one read. Our fallback if Mamba's flow is Cobra-incompatible: the **§15 vtable hijack** (lv1-poke a compiled reader into cold lv1 RAM at e.g. `0x5901D0`, redirect `vtable+0x78` from `0x2108CC` to it, trigger a 720p→1080p mode-set so it runs in lv1 context). Either way the reader does:
```
base = *(*(r2 - 0x6FE0))            // = 0x28000000000
stash[0] = *(u32*)(base + 0x600820) // candidate width (head0)
stash[1] = *(u32*)(base + 0x680820) // FP raster (sanity)
stash[2] = *(u32*)(base + 0x680508) // VPLL (sanity)
```
to a fixed lv1 RAM slot (e.g. `0x5901CC`), then returns/forwards normally.

**Logging:** simplest — the reader stashes to `0x5901CC`; then `peek.lv1?5901CC` (webMAN) reads it, no file needed. Nicer — the lv2 plugin reads the stash (lv1-peek) and writes it to an HDD `dbg.txt` (like TEE Vanced), since lv2 can do file I/O (the lv1 reader cannot).

**Confirm:** stash[0] ≈ `0x077F`/`0x0780` (1919/1920) at 1080p, and stays ≈1920 while the output raster (stash[1]) is 2560 → **`0x600820` is the read width**. Then M2 swaps the reader for the installer (patch `0x223C80` + `clear_icache`), same mechanism.

**Honest verify-points (resolve in-source / on-console, do not assume):** (1) whether Cobra's lv1-poke makes injected code **I-fetch-coherent** (if not, the reader must be installed by Mamba's lv1-context flow, not raw pokes); (2) the **live** `vtable+0x78` address (resolve at runtime by walking the object chain from `0x2108CC`); (3) the vtable-method ABI (preserve r3–r8, forward to the saved original OPD) — compile the trampoline, don't hand-hex. A reading of 0 / garbage, or a hang, means (1) or (2) is wrong — reboot clears it (RAM-only, runtime-loaded).

### 17a. Coherency resolved: PPE L1-D is write-through (2026-12-16)

The console session correctly flagged that `lv1_pokew` does no `dcbst`/`icbi`, so (i) patching the **hot** writer `0x223C70` in place fails (stale I-cache line — the P2 no-op), and (ii) feared the **injected** installer in cold RAM might not be I-fetch-visible. Point (i) stands. Point (ii) is resolved by hardware:

- **The Cell PPE L1 data cache is write-through, no-write-allocate** (7-cpu.com Cell spec; L2 is write-back). So an `lv1_pokew` store is **not** stuck in the D-cache — it write-throughs to L2 immediately. A **cold** injected routine (never executed → no stale I-cache line) is therefore I-fetch-coherent: I-fetch misses L1-I, reads L2, gets the poked bytes. The stale-D-cache hazard is a write-*back* problem and does not apply to the PPE L1-D.
- Belt-and-suspenders: issue a `sync` after the injection pokes, and the trigger is a **user-initiated mode-set seconds later**, so the 16-entry store queue has long drained — no I-fetch/store race.
- The `icbi` is still needed for the **hot-writer patch** (M2), and that is done **by the injected installer, from lv1 context** (Mamba's `clear_icache`), where `icbi` works — exactly point (i)'s fix, applied where it belongs.

**So M1 does not need a ps2emu-stage1-style loader for the injection** — write-through covers it. The stage1/`icache.S` pattern is only a reference for the in-lv1 flush, which our installer already gets from Mamba's `clear_icache` for M2.

**M1 is self-validating and read-only:** if the injected reader runs and stashes a sane `0x600820` value, the whole bootstrap (write-through injection + vtable hijack + lv1-context execution + ABI forwarding) is proven at once. Garbage/hang → the write-through assumption or the live vtable/ABI is wrong → reboot clears it (RAM-only, runtime-loaded). This is the lowest-risk way to validate the mechanism before any patch.

Source: https://7-cpu.com/cpu/Cell.html (PPE L1-D: write-through, no-write-allocate, 16-entry store queue).

## 18. M1 concretized (2026-12-16): fixed hijack slot, no plugin needed

The whole chain resolved and verified against both dumps — M1 is a **poke recipe**, no sprx/boot_plugins.

**(a) Hijack target is a FIXED address.** The opcode-0x100 (MODE) handler's vtable call (`0x2108CC`) resolves (table global `*(0x352208)` → index 2 → object → vtable `0x35BC00`) to a method slot at **`0x35BC78`**, which is **static** (LV1 == RAM == `0x32B758`, part of the lv1 image, not heap — verified). So **no runtime chain-walking**: poke the 8-byte slot `0x35BC78` to point at our OPD. Original value `0x32B758` (the method OPD; entry `0x2191DC`, env@+0x10 `0`). Verify it still reads `0x32B758` before poking.

**(b) ABI — the dispatch does NOT set r2.** `0x2108b4-cc` loads `entry=*(OPD+0)`, `r11=*(OPD+0x10)`, `mtctr`, `bctr` — it never loads r2 from OPD+8, so the method runs on the **caller's r2** (= the lv1 TOC `0x35A038`) and uses r13 (non-volatile). Therefore the reader:
- must **preserve r3–r8, r2, r13** (r2 stays `0x35A038` — this is why `base = *(*(r2-0x6FE0))` works inside the reader); **do not set r2** (an earlier reader set r2=method-TOC — that is a bug, remove it);
- forwards by **replicating the dispatch**: `r11 = *(0x32B758+0x10) = 0`; `ctr = *(0x32B758) = 0x2191DC`; `bctr` — r3–r8 untouched. Simplest one-shot: first restore `0x35BC78 = 0x32B758`, then forward.

**(c) No plugin / no runtime-load for M1 — it is webMAN pokes:**
1. compile the ~92-byte reader for load address **`0x78100`** (cold, verified zero in LV1+RAM) and `poke.lv1` its bytes there;
2. build our OPD at **`0x78080`**: `poke.lv1?78080=0000000000078100` (entry) and `poke.lv1?78090=0000000000000000` (env);
3. redirect: `poke.lv1?35BC78=0000000000078080` (save the original `0x32B758` first);
4. (a `sync` is implicit in the seconds-long gap) the user switches 720p→1080p → the reader runs once in lv1 context → stashes width/raster/vpll to **`0x5901CC`** (+marker `0xB1B1B1B1`), restores the slot, forwards;
5. `peek.lv1?5901CC` → the three values.

Write-through L1-D (§17a) makes the cold reader at `0x78100` I-fetch-coherent. The compiled blob is the reliable part; pokes deploy it — no sprx, no boot_plugins. (A loadable plugin is only for M2/M3 persistence.) Scratch verified unused: blob/OPD `0x78010`-run (7 KB of zeros), stash `0x5901CC`. Confirm live (peek) that they are still zero before use. Test only with the user physically at the console; RAM-only, reboot clears any failure.

**M1 blob byte-verified (2026-12-16).** The 104-byte reader was independently disassembled and checked: base chain `ld r11,-0x6FE0(r2); ld r11,0(r11)` (r2 = caller's lv1 TOC `0x35A038`), 32-bit `lwz` reads of `0x600820`/`0x680820`/`0x680508`, stash to **`0x78200`** (+ marker `0xB1B1B1B1` at +0xC), one-shot restore `0x35BC78=0x32B758`, forward (`ld r0=*(0x32B758)`, `r11=*(+0x10)=0`, `mtctr`, `bctr`). Registers written = r0/r9/r10/r11/r12 only — **r3–r8, r2, r13 preserved** (ABI correct). The console pre-check caught a stash bug in this plan's earlier `0x5901CC` choice (only 12 B padding; `0x5901D8` is live lv1 code `0x8122A398`) — stash moved to `0x78200` in the verified-zero run. Scratch layout collision-free: OPD `0x78080`, reader `0x78100`, stash `0x78200`. Read-back: marker must be `0xB1B1B1B1`; stash[0]≈1920, stays ~1920 while stash[1] (FP raster) is 2560 → `0x600820` = width confirmed; stash[2] (VPLL) ≈148 MHz coeff = base chain sanity.

## 19. Poke-only hijack hits a wall (2026-12-16): triggerable paths are encrypted / runtime-dispatched

The §15–18 vtable hijack was deployed and tested on the console (user present, RAM-only, never flash). The mechanism is sound, but **there is no pokeable trigger for it**, and the dump shows why.

**Hook verified correct (runtime).** Against `RAM-FW4.93.bin` (1:1 map confirmed — code `0x223C80` and data `0x35BC78` byte-identical to LV1), the opcode-0x100 chain resolves exactly as assumed: `idxPtr=*(0x352230)=0x35b4c4`, `index=*(idxPtr)=2`, `tableBase=*(0x352208)=0x363e68`, `table[2]=0x7f3b7e0`, `object=*(+0x10)=0x7f3ba40`, `vtable=*(object)=0x35bc00`, slot `0x35bc78` = OPD `0x32b758` (entry `0x2191DC`). Injected reader + slot redirect + forward: all correct.

**But the hook never fired — 3/3 triggers negative:** 720p→1080p, a real 1080p→720p change (Elgato confirmed 720p), and a TEE Vanced launch (gcm init). Each time: stash `0x78200` all-zero, marker ≠ `B1B1B1B1`, slot `0x35BC78` **not** self-restored (⇒ the call site never executed), no crash. Slot reverted to stock after each.

**Why (from the dump):**
- `0x2108CC` is the **only** indirect call (`bctrl`) in the entire `gpu_context_attribute` dispatcher `0x210280`–`0x2112E0`. There is **no opcode `0x102`** — the old "flip = 0x102 @ 0x210E24" note was wrong. Opcodes present: 1, 2, 3, 0x100, 0x104, 0x105, 0x200, 0x201, 0x203, 0x204, 0x400–0x403, 0x500–0x502, 0x600.
- opcode 0x100's method `0x2191DC` is a generic RSX register-set (writes `p2` into `regtable[p1]`, gated by mask `0xc0001c1`) — **not** the scanout path. And opcode 0x100 is not invoked by XMB resolution changes or app gcm-init.
- The real scanout-width writer `0x223C70` is called (direct `bl`) only from command-processor **F** (`0x221d38`–`0x222374`) at `0x2220dc`/`0x2222a4` with `r4`=head(0/1), `r5`=width. **F has no cleartext callers**; the mode-set fn `0x3755E4` has none either — both entered from the encrypted segment (>`0x377000`) or runtime dispatch. `0x223C70` is never called virtually (no vtable holds its OPD `0x32cc70`).
- The per-frame display/VBLANK interrupt handler `0x219fb0` (reads/clears PCRTC INTR `0x600100` / INTR_EN `0x600140` at `0x21a0ac`+) has **no static pointer at all** — no bl-caller, no OPD, no 8-byte pointer, in LV1 or RAM. Dispatched via a runtime-registered pointer not locatable statically.
- The dispatcher entry `0x210280` itself has no static pointer (reached from encrypted/runtime code). Arg ABI there: `r3`=opcode, `r4`=p1, `r5`=p2, `r6`=p3, `r7`=p4; object comes from the global index, not a per-call ctx.

**Conclusion: a pure webMAN-poke pointer-hijack cannot reach a triggerable lv1-context execution.** The one pokeable indirect call (opcode 0x100) is not triggerable by us and not on the scanout path; every triggerable / auto-firing / scanout path is entered via encrypted or runtime-computed dispatch with no static, pokeable pointer. This is the wall the poke-only ("no toolchain") shortcut hits.

**Remaining paths:**
- **X — Direct lv1-call trigger (poke-adjacent).** If the CFW (Cobra/webMAN/PS3MAPI) can issue an arbitrary lv1 call, invoking `lv1_gpu_context_attribute` (call 225) with op=`0x100` triggers the verified hook on demand — no user event. Reuses everything built. Needs: the CFW primitive (e.g. `sys_cfw_lv1_call`/syscall 10 as call-by-number) + correct ABI/args (benign `p1` = an index gated out by `0xc0001c1`, e.g. 2, so the real method writes nothing). To confirm with the console session. Risk: bad args → crash (RAM-only, reboot heals).
- **Y — Runtime-loaded kernel plugin (the real Route B).** An lv2 plugin (HDD, never flash) that resolves the **runtime** VBLANK-handler dispatch pointer (which pokes cannot get statically, but live code can read) and hooks it coherently, or uses a Cobra lv1-exec primitive to run the installer (patch `0x223C80` + `clear_icache`). Needs `ps3toolchain` set up (the §13a blocker). This is precisely *why* a plugin is required and pokes are not enough: only runtime code can resolve the dynamic dispatch pointers.
- **Z — Stop at the current documented result.** Real 1440p30 HDMI signal works, the clock lever is found, and the scanout blocker is fully mapped to `0x600820` with the fix specified. The rest is a genuine HV-dev project.

## 20. On-demand trigger is viable (2026-12-16): syscall 10 → lv1 call 225, op 0x100

Follow-up to §19 — Path X is real. Confirmed from Mamba sources (Cobra's open-source pendant, interface-compatible; Cobra 8.5 is closed but ABI-compatible):

- **`sys_cfw_lv1_call` = lv2 syscall 10 is an UNrestricted call-by-number** `(a1..a7, num)` → `r3=a1 … r9=a7, r11=num, sc 1`. Any lv1 call number, no whitelist. There is **no** "run code at an lv1 address" primitive — so the §15 vtable hijack stays the only way to run *our* code in lv1; call 225 is the on-demand **trigger** for it.
- lv1 call 225 = `gpu_context_attribute(context_handle, operation, p1..p4)` → `r3=handle, r4=operation(=0x100), r5..r8=p1..p4`. This is the **outer** wrapper (resolves the handle); it is reached from the encrypted segment (no cleartext pointer) and calls the inner dispatcher `0x210280` (which takes `r3=opcode`) — exactly the split §18/§19 inferred.

**idxPtr is acquire-time state, not per-call (dump-confirmed):** the inner dispatcher `0x210280` only READS idxPtr (`*(0x352230)=0x35b4c4`), never writes it. The only writers are display-context acquire/release helpers — `0x20c54c`: `stw r30,0(idxPtr)` **only when it is currently 255**; `0x20c378`: `li r0,255; stw` on release — both with no cleartext callers (encrypted/mode-set path). So while a display context is active, `*idxPtr` holds the active head index (`=2` for the XMB) and stays 2; the acquire writer's "only if 255" guard means a passed handle cannot steal it. ⇒ **op=0x100 resolves to `table[2]` = our verified object `0x7f3ba40` → vtable `0x35bc00` → slot `0x35bc78` = our reader, independent of the handle passed** (the handle only needs to pass the outer wrapper's validation; the app's own gcm context handle does).

**Trigger plan (buildable, NO lv1 toolchain):**
1. App-side (lv2, builds fine): `syscall(10, ctx_handle, 0x100, 2, 0,0,0, 0, 225)` — `ctx_handle` = the app's own gcm context handle; `p1=2` is gated out by the method's mask `0xc0001c1`, so the forwarded real method `0x2191DC` writes nothing. `p1` does not affect reaching `0x2108CC` (the object comes from idxPtr, not p1). TEE Vanced already issues CFW syscalls (syscall8/PS3MAPI), so it can issue syscall 10; or a tiny standalone homebrew.
2. Re-arm the §18 vtable hook via webMAN pokes (slot `0x35BC78`→reader `0x78100`, OPD `0x78080`); blob still inert in scratch.
3. Run the app (user present) → op 0x100 → reader fires in lv1 ctx → stash `0x78200`, self-restore, forward → `peek 0x78200` = M1 confirmed.
4. M2: swap reader for installer (patch `0x223C80=3BA50280` + `dcbst;sync;icbi;isync`), same trigger; then a mode-set (F→`0x223C70`, now flushed) writes value+640 = 2560 → full-width scanout.

Empirical/open (outer wrapper is encrypted — resolve on-console): whether the outer wrapper accepts the app's own handle, and whether the state gate `*(0x352308)` (≤1) blocks op 0x100. RAM-only, reboot heals; test only with the user at the console.
