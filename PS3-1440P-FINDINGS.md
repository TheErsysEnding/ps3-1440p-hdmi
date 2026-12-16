# PS3 → real 2560×1440 over HDMI — analysis and status

**Summary:** A PS3 (Slim CECH-2504, 4.93 Evilnat D-PEX) outputs a real **2560×1440 HDMI signal** — clean from 24 to **~35 Hz** at the stock per-mode clock (see 1c). Two things were thought to be fixed and turned out not to be: (a) the pixel clock is **not** unfindable — it sits in a pokeable lv1 table, and the PLL can be pushed from 148 MHz to **297 MHz** with one byte (see **1d**), which is the 1440p60 / 4K30 clock; (b) the open question is now only whether the HDMI chip transmits it. **Still missing** for a full picture: the RSX reads only a 1920×1080 window from the framebuffer and resets it to 1920 every frame (section 2).

This document records everything that works, what was tested and ruled out, and where a shortcut might be.

---

## 1. What demonstrably works

### 1a. 2560×1440 HDMI signal via lv1 timing patch (RAM, webMAN poke)

lv1's timing table is at `0x13EB60` (26 entries of 14 big-endian u32: h_active−1, h_total−1, 2× HSync, v_active−1, v_total−1, 3× VSync, 3 packed words, 0, flags `0x1100xxxx`). Directly behind it, at `0x13F160`, is a description table (26 records of 24 bytes: refresh float, interlace, pixel repetition, width, height, flag).

The 1080p60 entry (index 11, `0x13EDC8`) was rewritten to **2560×1440 active, 3300×1500 total**, and its description record (`0x13F268`) to **30.0 Hz**:

| Address | Original | New (1440p30) |
|---|---|---|
| `0x13EDC8` | `0000077F00000897` | `000009FF00000CE3` |
| `0x13EDD0` | `000007D700000803` | `00000A5700000A83` |
| `0x13EDD8` | `0000043700000464` | `0000059F000005DB` |
| `0x13EDE0` | `0000043C0000043B` | `000005A4000005A3` |
| `0x13EDE8` | `0000044003A1038B` | `000005A803FB03E5` |
| `0x13EDF0` | `038B035F0440043B` | `03E503B905A805A3` |
| `0x13F268` (refresh) | `426FC28F` (59.94) | `41F00000` (30.0) |

**Pixel clock = h_total · v_total · refresh**, here 3300·1500·30 = **148.5 MHz** — exactly the 1080p60 clock the HDMI chip handles safely. Importantly, h_total 3300 and v_total 1500 already occur in existing modes (576i uses h_total 3456; the 3D modes use v_total 1500), and the horizontal frequency of 45 kHz equals 720p60. Every single value is therefore inside a proven range.

**Measured:** An Elgato HD60 S+ in OBS reports the input as **2560×1440 @ 29.970 fps** (`v4l2-ctl --list-formats-ext`: `Discrete 2560x1440 … 29.970 fps`). A Full HD monitor also accepted the signal and scaled it down. A 1440p-capable HDMI splitter in front removes HDCP (PS3 HDMI is always HDCP-encrypted and cannot really be turned off on retail/DEX).

> The clock is **fixed** per mode, not calculated freely (confirmed: description refresh = 30.0 → measured 29.97 = 148.351 MHz / (3300·1500), not 30.00). Through this slot only rasters on **148.351 MHz** are reachable. The frame rate follows from the raster size: 148.351 MHz / (h_total·v_total). The measured limit is in 1c.

In the standard procedure the width and height of the same description record are also set to 2560×1440 (`0x13F270=0000000100000A00`, `0x13F278=000005A000000000`), which centers the picture (section 2). The step-by-step procedure is in [HOW-TO.md](HOW-TO.md): PS3 to 720p, write the values, then switch to 1080p.

### 1b. App renders fully in 2560×1440

Test build of TEE Vanced (YouTube client, Yo! Player fork, Cell SDK): in test mode `gfx.c` forces `screenW/H = 2560/1440`, framebuffer **pitch 10240**, and at runtime patches the sysutil size table in its own process through PS3MAPI (`cellVideoOutGetResolution` then returns 2560×1440). The log confirms: `[gfx] ready: 2560 x 1440, pitch=10240`. The 3 GCM display buffers are 2560×1440. The patch is in [app/tee-vanced-1440p-test.patch](app/tee-vanced-1440p-test.patch).

### 1c. Frame rate limit at 1440p (measured, 2026-12-16)

Frame rate sweep on the same fixed 148.351 MHz slot clock, sink = Elgato HD60 S+. All modes are 2560×1440 active; only the total raster (= blanking) changes:

| Total raster | H blanking | Real frame rate | Result on the Elgato |
|---|---|---|---|
| 3300×1500 | 740 | 29.97 Hz | clean |
| 3600×1650 | – | 24.97 Hz | clean (standard rate) |
| 3750×1650 | – | 23.98 Hz | clean (standard rate) |
| 3000×1500 | 440 | 32.97 Hz | **clean** (confirmed) |
| 2800×1500 | 240 | 35.32 Hz | **clean** (confirmed, 2560×1440 @ 35.32 fps) |
| 2720×1500 | 160 | 36.36 Hz | **noise** (signal locks, pixels not clean) |
| 2640×1481 | 80 | 37.94 Hz | **black** (no lock) |

**Result:** Clean 1440p runs up to **~35 Hz**. The limit is the **minimum horizontal blanking** (~240 px needed), **not** the clock — all modes run at 148.351 MHz. From ~36 Hz (blanking below ~200) sampling gets unclean (noise); from ~38 Hz there is no picture.

**For 50/60 Hz**, 1440p would need about 195 / 235 MHz pixel clock (with reduced blanking) — far above the slot's fixed 148 MHz. That is not reachable through the timing table; it would need a higher PLL clock step (not located, possibly in the protected lv1 area) and probably more than the HDMI chip can do.

**Two pitfalls** (confirmed): (1) The refresh rate in the description table (`0x13F268`) **must match the real output** — announcing "60" while the real rate is 38 gives a black screen. (2) The XMB's **30-second fallback** to the previous resolution is a reliable safety net when a mode fails.

**For video**, **30 Hz** stays the best choice because it divides 30 fps material evenly; 35 Hz is the measured maximum but divides no common frame rate. A monitor with variable refresh (FreeSync) might use the odd rates; the Elgato accepts them up to ~35 Hz.

**How the sweep entries were built.** Every mode keeps the horizontal front porch 88 and sync 44 and the vertical front porch 4, sync 5 and total 1500 of the working 30 Hz mode; only h_total changes. The 14 words of a timing entry follow from these numbers. This generator reproduces the confirmed 30 Hz (3300) and 33 Hz (3000) entries byte for byte, and its 35 Hz (2800) entry matches the console's readback:

```python
import struct

def build(ha, hfp, hs, ht, va, vfp, vs, vt, flags=0x11003111):
    w2, w3 = ha + hfp - 1, ha + hfp + hs - 1
    w6, w7, w8 = va + vfp, va + vfp - 1, va + vfp + vs - 1
    half, mid = ht // 2, (w2 + w3) // 2
    return [ha - 1, ht - 1, w2, w3, va - 1, vt - 1, w6, w7, w8,
            ((mid - half) << 16) | (w2 - half),
            ((w2 - half) << 16) | (w2 - half - hs),
            (w8 << 16) | w7, 0, flags]

ht, vt = 2800, 1500                       # 35.32 Hz
entry = struct.pack(">14I", *build(2560, 88, 44, ht, 1440, 4, 5, vt))
for i in range(6):                        # the 6 pokes from 0x13EDC8
    print(f"{0x13EDC8 + 8 * i:X}={entry[8 * i:8 * i + 8].hex().upper()}")
refresh = 148.351e6 / (ht * vt)           # real rate, for 0x13F268
print(f"13F268={struct.pack('>f', refresh).hex().upper()}")
```

#### Poke values for 33 and 35 Hz (webMAN `/poke.lv1?`, 1080p60 slot)

All go into the **1080p60 slot** (`0x13EDC8` / `0x13F268`), like 1440p30 in 1a. The description width/height (`0x13F270` / `0x13F278`) is **2560×1440** for all of them. To go back to stock, write the "Original" column of the table in 1a.

**33 Hz** — raster 3000×1500, real 32.97 Hz:
```
0x13EDC8=000009FF00000BB7
0x13EDD0=00000A5700000A83
0x13EDD8=0000059F000005DB
0x13EDE0=000005A4000005A3
0x13EDE8=000005A80491047B
0x13EDF0=047B044F05A805A3
0x13F268=42040000            (refresh 33.0)
0x13F270=0000000100000A00    0x13F278=000005A000000000
```

**35 Hz** — raster 2800×1500, real 35.32 Hz:
```
0x13EDC8=000009FF00000AEF
0x13EDD0=00000A5700000A83
0x13EDD8=0000059F000005DB
0x13EDE0=000005A4000005A3
0x13EDE8=000005A804F504DF
0x13EDF0=04DF04B305A805A3
0x13F268=420D4963            (refresh 35.32)
0x13F270=0000000100000A00    0x13F278=000005A000000000
```

Procedure: set the PS3 to 720p, write the values, then switch to 1080p in the XMB (the pokes live in RAM only; a reboot restores everything). `0x13EDD0`, `0x13EDD8`, `0x13EDE0` and the description width/height are identical for all 1440p rates; only `0x13EDC8` (h_total), `0x13EDE8`/`0x13EDF0` (HSync position) and `0x13F268` (refresh) change. Ready-to-use URLs and a script: [HOW-TO.md](HOW-TO.md#other-frame-rates-33-and-35-hz).

### 1d. The pixel clock IS in a pokeable table — the 154 MHz "wall" is a table limit, not hardware (2026-12-16)

A deeper dump analysis (two independent passes, then re-verified byte-for-byte against `LV1-FW4.93.bin`) overturns the earlier assumption that the clock is unfindable and fixed. **There is a per-mode PLL coefficient table in lv1, in the clear, at the same pokeable offsets as the timing table**, right after the description table:

- **Table A @ `0x13F400`**, **Table B @ `0x13F478`** — 8 records of 12 bytes each, preceded by the 54.0 MHz reference marker (`0x42580000`) at `0x13F3F4`.
- Record layout: `[f32 clock MHz][u8 ctrl=0][u8 N1][u8 M1][u8 N2][u8 M2][u8 P][u16 pad]`.
- **Formula, verified on all 16 entries:** `clock = 54 MHz × (N1/M1) × (N2/M2) / 2^P`. It is the two-stage NV40 VPLL; the two tables carry the same 8 clocks with different factorizations (the two display heads / PLL stages). The two coefficient u32 the earlier scan saw as opaque "mid/trail" words are exactly these `N1,M1,N2,M2,P` bytes.

lv1 writes the clock during mode-set from **clear code at `0x6815b4`** (measured entropy 4.3 = ordinary code, *not* the encrypted `0x377xxx` segment) into the nouveau NV40 VPLL registers `0x680508`/`0x680578` (head0) via the known `addis 0x0068` MMIO idiom. Only the *row selection* (which entry per resolution) lives in the encrypted segment — that does not block editing a row **in place**, because the writer reads only the coefficient bytes, never the float.

Decoded table A (the stock clocks, all verified):

| @offset | clock | N1 | M1 | N2 | M2 | P | VCO |
|---|---:|---:|---:|---:|---:|---:|---:|
| `0x13F40C` | 148.35 | 50 | 13 | 20 | 7 | 2 | 593.4 |
| `0x13F424` | 148.5 | 9 | 2 | 22 | 9 | 2 | 594.0 |
| `0x13F43C` | 108.0 | 14 | 4 | 16 | 7 | 2 | 432.0 |
| `0x13F448` | 154.0 | 22 | 9 | 14 | 3 | 2 | 616.0 |
| `0x13F454` | 85.5 | 8 | 2 | 19 | 6 | 3 | 684.0 |

**The key insight:** the 1080p60/1440p slot's clock entry (`0x13F40C`, the 148.351 MHz we measured) already has a **VCO of 593.4 MHz**. `P` is only a post-VCO power-of-two divider, so it can be lowered without re-locking the VCO:

| P | clock | rate on the 3300×1500 (1440p) raster |
|---:|---:|---|
| 2 (stock) | 148.35 MHz | 29.97 Hz |
| **1** | **296.7 MHz** | **59.94 Hz** |
| 0 | 593.4 MHz | 119.9 Hz |

So **297 MHz is one byte away** — the "154 MHz is the most the PS3 makes" ceiling was the *table's* highest entry, not the PLL's limit. 296.7 MHz is the standard clock for both **1440p60** and **4K30**.

**The real wall now — untested:** whether the RSX TMDS output plus the Panasonic MN8647091 HDMI transmitter will actually lock and transmit ~297 MHz. The chip has no public datasheet; by class analogy to the SiI9134 / AD9389B its usable pixel-clock limit is ~165 MHz (→ it would refuse 297 and the screen stays black). But the PS3 is HDMI 1.3 (spec cap 340 MHz), and only a console test settles it. This is the single highest-leverage experiment left.

**Feasibility, updated:**

| Target | clock needed | PLL can make it | HDMI chip | Verdict |
|---|---|---|---|---|
| 1440p60 | 296.7 (std) / ~241 (RB) | **yes** — P=1, verified | unknown (~165 inferred) | **testable** |
| 4K30 | 296.7 (std) / ~262 (RB) | **yes** — P=1 | unknown | **testable** (+ scanout) |
| 4K60 | ~533–594 | yes — P=0 = 593.4 | no — over HDMI 1.3's 340 MHz | **excluded** at the output |

Two caveats for real 4K: the **scanout 1920×1080 image-in blocker** (section 2) is independent of the clock — even a 4K30 or 1440p60 signal would still show a centred 1080p image until that payload is done; and 4K60's clock exceeds the HDMI 1.3 link spec regardless.

**The experiment (RAM-only, reversible, 30-second XMB fallback).** Take the working 1440p30 mode (raster 3300×1500, section 1a) and halve `P` on both tables, then keep the 59.94 descriptor refresh so the announced rate matches the real output:

```
# turn the existing 1440p30 slot into 1440p60 (296.7 MHz) — TEST, chip limit unknown
http://<PS3-IP>/poke.lv1?13F415=01        # table A, 148.35 entry: P 2 -> 1
http://<PS3-IP>/poke.lv1?13F48D=01        # table B, 148.35 entry: P 2 -> 1
http://<PS3-IP>/poke.lv1?13F268=426FC28F  # descriptor refresh back to 59.94
```

Both tables are poked because which one feeds the active head is not yet confirmed. Then switch 720p → 1080p as usual. If the Elgato locks at 2560×1440 @ 59.94, the chip passes ~297 MHz and 1440p60 / 4K30 timings become real (scanout caveat aside). A black screen means the ~165 MHz chip wall is confirmed; the 30-second fallback restores 720p. Watch for an RSX freeze — a reboot restores everything. (This supersedes section 1d's earlier "~154 MHz is the wall, 4K doubly excluded" conclusion: the PLL side is not the wall; the chip is, and it is now empirically testable.)

---

## 2. The blocker: RSX image-in (scanout source) = 1920×1080

The RSX display unit reads only **1920×1080** from the (2560-wide) framebuffer and places it **1:1** into the 2560×1440 raster → black borders. No scaling, just cropping.

- **Stock** (only the timing patch, as at first) the window sits in the **top-left** corner ([figure 1](images/default-top-left.png)).
- With the description record's W/H (`0x13F274` / `0x13F278`, written as `0x13F270`/`0x13F278`) set to the output raster 2560×1440, it is **centered** ([figure 2](images/centered.png)). This is now part of the standard procedure. Confirmed by calculation: the visible window is exactly 1920×1080 at offset (320, 180) = ((2560−1920)/2, (1440−1080)/2).

| ![Default: top-left](images/default-top-left.png) | ![Centered](images/centered.png) |
|---|---|
| Figure 1 – timing patch only (stock position) | Figure 2 – with the description W/H (standard procedure) |

**lv1 resets this read size to 1920 on EVERY flip.** That is why no RAM poke holds.

---

## 3. What was tested and ruled out (all live, RAM poke)

| Location | Address | Result |
|---|---|---|
| Scanout shadow (H/W) | `0x1046D60` / `0x1046D64` | width poke → **back to 1920 after ~33 ms** (the flip overwrites it) |
| Mode state (W/H) | `0x376924` / `0x376928` | keeps 2560×1440, **no effect** on scanout |
| Display buffer dims | `0x1046D2C` / `0x1046D30` | keeps 2560×1440, **no effect** on scanout |
| Description table W/H | `0x13F274` / `0x13F278` | = **output raster** (patching it centered the picture) |
| Resolution table {id,w,h} | `0x89E690` (id1 @ `0x89E694`) | **no effect** (only feeds queries/allocation) |
| sysutil size function | `0xA382A4` / `0xA3859C` | **turns the XMB black** (the XMB uses it) |
| App side (gfx.c) | — | all levers already at 2560×1440, **no effect** on scanout |

The console froze completely twice during these attempts (RSX freeze → emergency shutdown with 3 beeps). Everything was RAM only; a reboot restored it.

---

## 4. Analysis of the display chain (4 agents + hardware)

- **cellVideoOutConfigure** carries only `{resolutionId, format, pitch}` — **no** width/height. The flip carries only the buffer ID (matched by offset). → The W/H of `cellGcmSetDisplayBuffer` never reach the hardware.
- **lv1_gpu_context_attribute** (lv1 call **225**, opcodes 0x100 mode, 0x101 VSync, 0x102 flip, 0x104 buffer, 0x108 VBlank) has a source size in **none** of its opcodes. Syscall 674 reaches the same thing. No `cellGcm` API and no RSX FIFO command programs the scanout.
- The size lives in **RSX MMIO** (the BAR is accessible only to lv1). RSX = G70/NV47 (pre-G80). Registers (nouveau dispnv04 family):
  - **image-OUT / FP timing:** `FP_HDISPLAY_END 0x680820`, `FP_HTOTAL/HVALID 0x680824/834/838` — fed from the timing table `0x13EB60` via lv1 function `0x120ca4`. **This is the output raster — do not touch.**
  - **FP scaler:** `FP_TG_CONTROL 0x680848` (bits 8–9 SCALE/CENTER/NATIVE), `FP_DEBUG_0 0x680880`, `FP_DEBUG_1 0x680884`.
  - **image-IN (the read width we are after):** PCRTC horizontal registers in the `0x600xxx` range. Best hit: **PCRTC `0x600820`**, written by lv1 code at `0x223ca8` (`stwx r29,r3,r9`), with the value coming from lv2 / the mode-set helper. Head stride `0x2000`.
- lv1 addresses MMIO through the device struct base (`[ctx+0x18]`) or a TOC pointer + `addis 0x60/0x68` + offset.
- **Mode-set function `0x3755E4`** (valid). It passes the geometry to helpers `0x378188`/`0x377968`/… — **these are in an encrypted lv1 segment `0x377000–0x380000`** (entropy 7.8; even a fresh dump with the app running stays noise). The actual instruction that writes 1920 is therefore **not readable** in the dump. (Open: really protected at runtime, or just unreachable through webMAN's dump path, or a wrong attribution — possibly readable on a debug test kit.)

**Key hint for a possible shortcut:** The PS3 has the modes **1600/1440/1280/960 × 1080** (anamorphic), in which the RSX reads exactly a **narrower source width** and scales it up to 1920. So the image-in register **is** programmable, and there is already an official way to set it ≠ 1920. The question is whether it can be brought to **2560** (through one of these mode IDs or their lv1 path) instead of building a payload.

---

## 5. Remaining known way

An **lv1/kernel payload** that finds the RSX register base at runtime, hooks into VBLANK/flip, and writes **2560/1440** into the PCRTC image-in register every frame (+ `FP_TG_CONTROL` NATIVE), overriding lv1's re-derivation. Details in [LV1-1440P-PAYLOAD-PLAN.md](LV1-1440P-PAYLOAD-PLAN.md) (milestones M1–M5).

---

## 6. Open questions — a simpler solution might be here

1. **Anamorphic in reverse:** Can the existing mechanism of the 1600/1440/960×1080 modes reach a source width of 2560 without a custom payload? Where exactly does lv1 choose the image-in width per mode ID?
2. **Upscaling with the FP scaler:** If the FP scaler is set to SCALE instead of NATIVE (`0x680848`), it stretches the 1920×1080 source to 2560×1440 — not real 1440p, but full screen. "Good enough" for a media player, and without a per-frame hook?
3. **Is `0x600820` really the image-in width, and where is the height?** (M1: only read the register and compare with 1920/1080.)
4. **Debug test kit (DECH):** Is the display segment readable there / the path more open? Its lv1 is a different build (different addresses), but the hardware logic is identical.
5. **Does the CFW lv1 poke reach MMIO EAs at all**, or only mapped RAM?

---

## 7. Environment / references

- Test PS3: CECH-2504 Slim, 4.93 Evilnat D-PEX (DEX), webMAN 1.47.48f MOD, "GOOD RSX". HDMI chip: Panasonic MN8647091 (for comparison, SiI9134: max. 225 MHz TMDS / 165 MHz pixel in).
- Reference sources (cross-checked): RPCS3 (`sys_rsx.cpp`, `cellGcmSys.cpp`, `cellVideoOut.cpp`), PS3 Linux (`ps3fb.c`, `ps3av.c`, `ps3gpu.h`, `lv1call.h`), FreeBSD ps3, nouveau `dispnv04/nvreg.h`, fail0verflow lv1 notes. PSDevWiki (RSX MMIO map) could not be fetched behind Cloudflare — that is where the exact RSX-specific offsets would be.

*Written on 2026-12-05 as a handover document. The lv1 timing and app-side parts are reproduced and measured; the image-in register location (`0x600820`) is the best, but not hardware-confirmed, assumption.*
