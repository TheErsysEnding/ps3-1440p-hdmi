# PS3 → real 2560×1440 over HDMI — analysis and status

**Summary:** A PS3 (Slim CECH-2504, 4.93 Evilnat D-PEX) outputs a real **2560×1440 HDMI signal**, clean from 24 to **~35 Hz** at the stock pixel clock (see 1c). The pixel clock itself turned out to be changeable: it sits in a pokeable lv1 PLL table (see **1d**). On the console the HDMI link carried **216 MHz** (2560×1440 @ 50 Hz with audio), but above ~154 MHz the picture content comes out tiled, and 296.7 MHz went black. **Still missing** for a full picture: the RSX reads only a 1920×1080 window from the framebuffer and resets it to 1920 every frame (section 2), and the content readout breaks above ~154 MHz (1d).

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

### 1d. Pixel clock: pokeable PLL table and console measurements (2026-12-16)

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

**Console tests** (Elgato HD60 S+, all RAM, console reset to stock after each). The 8 coefficient bytes were written over the 148.35 MHz entry at `0x13F410` (A) / `0x13F488` (B):

| Clock | PLL bytes A / B | Raster | HDMI signal | Picture content |
|---|---|---|---|---|
| 148.35 MHz | stock, P=2 | 3300×1500 … 2800×1500 | locks | **clean**, 1440p up to 35 Hz |
| 171.0 MHz | `0008021306020000` / `001803130C020000` (VCO 684, P=2) | 2880×1500 (39.6 Hz) | 2560×1440 + audio | **tiled** |
| 216.0 MHz | `000E041007010000` / `001C04100E010000` (VCO 432, P=1) | 2880×1500 | Elgato reports **2560×1440 @ 50.000 fps** + audio | **tiled** |
| 296.7 MHz | stock coefficients, only P 2→1 (VCO 593) | 3300×1500 | brief flicker, then **black** | — |

171 and 216 MHz reuse the VCOs of the stock 85.5 and 108 MHz entries (684 and 432 MHz), which are known to lock; only P differs from those entries.

**Certain (measured):**
1. The table is live: editing it changes the HDMI pixel clock (216 MHz → the Elgato measures exactly 50.000 Hz on a 2880×1500 raster).
2. The HDMI chain carries **at least 216 MHz** — a clean 2560×1440 @ 50 Hz signal with audio. The earlier ~165 MHz estimate for the Panasonic MN8647091 (by analogy to other chips) was wrong.
3. At 296.7 MHz the signal goes black. The ceiling of this chain lies between 216 and 297 MHz. (Measured with one capture card; it might also be the sink rejecting the unusual 3300×1500 @ 59.94 timing.)
4. Clean picture content only at 148 MHz. At 171 and 216 MHz it is tiled.
5. The tiling does not come from P (171 MHz at P=2 tiles like 216 MHz at P=1), and not from the buffer size (1440p30 ran clean with the same XMB buffer).

| ![216 MHz: 2560×1440 @ 50 Hz signal, content tiled](images/tiled-216mhz.png) | ![171 MHz: content tiled](images/tiled-171mhz.png) |
|---|---|
| Figure 3 – 216 MHz, Elgato reports 2560×1440 @ 50.000 Hz | Figure 4 – 171 MHz |

**Not proven — what the tiling looks like, and what it may be:**
- The broken content sits inside the same centered 1920×1080 window as the clean 148 MHz case. Window and centering are unchanged; only the readout inside the window breaks.
- It repeats horizontally about every 256 real pixels (≈ 1 KB at 32 bits per pixel) and shows fine line striping. That is the typical look of a display FIFO underrun: the display drains pixels faster than its FIFO is refilled and re-emits stale contents.
- Raw memory bandwidth is not the limit: 2560 px of 32-bit scanout at 216 MHz needs about 0.86 GB/s, a few percent of the RSX's ~20.8 GB/s GDDR3. More likely the FIFO **arbitration** (burst size, low watermark) is still set for the stock clock. On NV4x it has to be computed from the pixel clock; nouveau recomputes it for every mode (`dispnv04/arb.c`, `nouveau_calc_arb`). Not confirmed: a quick scan found no per-mode FIFO table next to the clock table, and no obvious VGA-CRTC FIFO register writes (CR1B / CR20 / CR47) in clear lv1 code. It may be computed in the encrypted mode-set helpers, or the RSX may use its own registers for it.
- The PS3 session's reading is that the same scanout pipeline also limits the width to 1920. Against a single shared mechanism: at 148 MHz the 1920 limit is present while the content is clean. So these are probably two separate settings; fixing one would not fix the other.
- The 1c result "2720×1500 at 148 MHz: signal locks, pixels unclean" has the same signature (link fine, content broken). The ~35 Hz limit may therefore be the same FIFO starvation (less refill time per line) rather than a limit of the sink.

**Important when reproducing:** the 148.35 MHz entry also drives normal 1080p59.94. If you change it and neither write it back nor reboot, regular 1080p also runs at the wrong clock. Original values:

```
http://<PS3-IP>/poke.lv1?13F410=00320D1407020000   # table A, 148.35 MHz entry
http://<PS3-IP>/poke.lv1?13F488=003207140D020000   # table B, 148.35 MHz entry
```

**Feasibility, measured:**

| Target | Clock | PLL | HDMI link | Clean content | Status |
|---|---|---|---|---|---|
| 1440p30–35 | 148.35 | stock | yes | yes | **works** ([HOW-TO](HOW-TO.md)) |
| 1440p50 | 216 | yes | **yes, measured** | no — tiled | blocked by the content readout |
| 1440p60, CVT-RB (2720×1481) | 241.5 | candidate, VCO 483 | untested (between 216 ✓ and 297 ✗) | probably tiled | untested |
| 1440p60 / 4K30, standard timing | 296.7 | yes | **no — black** | — | not on this chain |
| 4K60 | ~594 | yes (P=0) | no (above HDMI 1.3's 340 MHz) | — | excluded |

**Next steps:**
1. The 1920 image-in width (section 2) still gates any real 1440p picture, at any clock.
2. For rates above ~35 Hz, the cause of the tiling has to be found and set for the new clock; the FIFO arbitration is the leading hypothesis.
3. Optional probe of the link ceiling with the standard 1440p60 timing (CVT-RB, 2720×1481 @ 241.5 MHz). Untested coefficients: A `0017030706010000` (N1 = 23, M1 = 3, N2 = 7, M2 = 6, P = 1), B `0017060703010000`; VCO 483 MHz, inside the 432–684 MHz range the stock entries already lock at; refresh float `426FCD5D` (59.95 Hz); timing words from the generator in 1c.

---

## 2. The blocker: RSX image-in (scanout source) = 1920×1080

The RSX display unit reads only **1920×1080** from the (2560-wide) framebuffer and places it **1:1** into the 2560×1440 raster → black borders. No scaling, just cropping.

- **Stock** (only the timing patch, as at first) the window sits in the **top-left** corner ([figure 1](images/default-top-left.png)).
- With the description record's W/H (`0x13F274` / `0x13F278`, written as `0x13F270`/`0x13F278`) set to the output raster 2560×1440, it is **centered** ([figure 2](images/centered.png)). This is now part of the standard procedure. Confirmed by calculation: the visible window is exactly 1920×1080 at offset (320, 180) = ((2560−1920)/2, (1440−1080)/2).

| ![Default: top-left](images/default-top-left.png) | ![Centered](images/centered.png) |
|---|---|
| Figure 1 – timing patch only (stock position) | Figure 2 – with the description W/H (standard procedure) |

**lv1 resets this read size to 1920 on EVERY flip.** That is why no RAM poke holds.

### 2a. The write path is in the clear — but the value is not in a pokeable table (2026-12-16)

Disassembly of the scanout write path (so we know why, unlike the clock, this has no quick poke):

- The accessor **`0x223C70`** writes its 3rd argument to **`base + 0x600820 + head*0x2000`** (`ld r11,-28640(r2)` → `ld r9,0(r11)` = RSX MMIO base; `addis 0x60` + `addi 0x820`; `rlwinm …,13` = ×`0x2000` head stride; `stwx`). Clear code, confirmed.
- Its only two callers are **`0x2220DC`** (head 1) and **`0x2222A4`** (head 0), both inside the mode-set register routine **`0x221D3C`**. That routine is `set_display_reg(ctx, reg_selector, value)` — a big switch on the selector — and it writes the **value it is given as an argument** (`r5` → `r30`) to `0x600820`.
- `0x221D3C` has **no direct callers**: it is dispatched indirectly (function pointer) from the mode-set path, whose computing helpers are the **encrypted `0x377xxx` segment**. So the width **value (1920) is computed upstream in encrypted code** and handed in.

**So the source width has no readable per-mode table** (the key difference from the pixel clock, which did — section 1d). Cross-checks:
- The source width is **not** the description-table width: patching `0x13F274` to 2560 moved the *output raster* (it centered the picture) while the source stayed 1920 — the two come from different places.
- The resolution table `0x89E690` has no effect (section 3).
- There is **no `2560×1440` and no `1919×1079` anywhere** in lv1 (searched), so there is no hidden slot to borrow; `1920×1080` appears in several tables, but which one the encrypted helper turns into the `0x600820` value is not visible.

There is also **no flat RSX MMIO mirror in the RAM dump**: `0x08600000` / `0x08680000` hold lv2 heap (sentinels `0xFEE1DEAD`, strings, save-lists of EAs), not the live register file, so the current `0x600820` value cannot be read from the dump either — it needs live MMIO access.

**Where the register lives (confirmed from the dumps, independently re-verified on the console session):**

- `0x223C70` reads the base as `ld r11,-0x6FE0(r2)` then `ld r9,0(r11)`. The TOC `r2 = 0x35A038` (from the OPD of `0x223C70` at lv1 `0x32CC70`). In the RAM dump: `*(0x353058) = 0x363E60`, and `*(0x363E60) = 0x0000028000000000`.
- So the **RSX MMIO window base EA = `0x28000000000`** (the documented lv1 RSX mapping). The image-in register is at **`0x28000600820`** (head0), `0x28000602820` (head1).

**webMAN CANNOT reach it — and trying it is dangerous (measured 2026-12-16).** A console test established:

- `/peek.lv1` and `/poke.lv1` address **only the 256 MB main RAM**, not the RSX MMIO window. `peek.lv1?0x28000600820` is clamped to the RAM end (`0x0FFFFDF0`, zeros); it never reaches `0x600820`.
- A lv1 access to a high EA at/above the 256 MB boundary **hard-crashed the console**: instant power-off, PSU lockout, standby LED fully off, recovered only by unplugging mains for ~60 s. No brick (nothing was ever written to flash), but a genuine hypervisor crash, not the 30-second fallback.
- This corrects an earlier claim here that such peeks were "read-only, harmless": **reading an unmapped / out-of-range lv1 EA is not safe** — it can fault the hypervisor and force a hard shutdown. It also answers open question #5: **no, a webMAN lv1 peek/poke does not reach RSX MMIO.**

**Consequence:** there is **no webMAN shortcut** for the scanout width. `0x600820` can be reached only from code running in lv1/RSX context, so confirming it (even just reading it) and setting it to 2560 both require the **per-frame writer payload** — milestones M1–M5 of [LV1-1440P-PAYLOAD-PLAN.md](LV1-1440P-PAYLOAD-PLAN.md), now with the base EA and register address already resolved. The payload's own first step is to read `0x28000600820` and confirm it is the read width (still an inference, since the console could never peek it). Do **not** probe these EAs with webMAN.

### 2b. P2 basis set up and confirmed on the v4.0.3 1440p app (2026-12-16)

The 1440p test build was rebuilt on **v4.0.3** (branch `test/1440p-v4.0.3`, the patch applies unchanged — gfx.c is identical v4.0.0–v4.0.3) and runs; the log confirms real 2560×1440 buffers: `[gfx] ready: 2560 x 1440 (virtual 1920 x 1080), pitch=10240`. With the console in the patched 2560×1440 @ 29.97 mode, the Elgato shows the app content in a 1920×1080 window with black borders — **and the 4th language column is clipped off the right edge**, i.e. the framebuffer genuinely holds content past x=1920 while the scanout reads only 1920. This is a clean, unambiguous basis for P2: if the scanout width goes to 2560, that clipped column must appear. (Also confirmed: the app's PS3MAPI sysutil-size-table patch works — the system reports 2560×1440 for 1080p.)

**P2 was run (2026-12-16): no-op.** The writer patch `0x223C80=3BA50280` was applied and verified in RAM, the user toggled 720p→1080p, and nothing changed — the scanout kept reading 1920 (the clipped column stayed clipped). So the webMAN code-patch (Route A) is dead; the most likely cause is the I-cache (hot per-flip writer, no `icbi` via webMAN). A no-op does not by itself prove `0x600820` is the width — Route B's first step (read it live) settles that. The scanout fix now needs a loaded HV payload; see [LV1-1440P-PAYLOAD-PLAN.md](LV1-1440P-PAYLOAD-PLAN.md) §12.

**Receiver note:** the custom **3300×1500 @ 29.97** raster locks cleanly on an Elgato HD60 S+, but the user's real monitor shows vertical noise bands — our raster is not a standard 1440p timing, so it is a receiver-tolerance issue, not a setup fault. For a monitor-friendly result later, trim the timing toward **CVT-RB 2560×1440** (standard sync positions, smaller blanking) rather than the generous 3300×1500 used here for the HDMI-chip margin.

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
5. **Does the CFW lv1 poke reach MMIO EAs at all**, or only mapped RAM? **Answered (2026-12-16): only mapped RAM** — webMAN /peek.lv1 and /poke.lv1 are clamped to the 256 MB main memory; a high-EA access hard-crashed the console (see 2a). RSX MMIO is reachable only from an lv1/kernel payload.
6. **Why does the content tile above ~154 MHz** (1d)? If it is the display FIFO arbitration, where does lv1 set it, and can it be set for 216 MHz?

---

## 7. Environment / references

- Test PS3: CECH-2504 Slim, 4.93 Evilnat D-PEX (DEX), webMAN 1.47.48f MOD, "GOOD RSX". HDMI chip: Panasonic MN8647091 (for comparison, SiI9134: max. 225 MHz TMDS / 165 MHz pixel in).
- Reference sources (cross-checked): RPCS3 (`sys_rsx.cpp`, `cellGcmSys.cpp`, `cellVideoOut.cpp`), PS3 Linux (`ps3fb.c`, `ps3av.c`, `ps3gpu.h`, `lv1call.h`), FreeBSD ps3, nouveau `dispnv04/nvreg.h`, fail0verflow lv1 notes. PSDevWiki (RSX MMIO map) could not be fetched behind Cloudflare — that is where the exact RSX-specific offsets would be.

*Written on 2026-12-05 as a handover document. The lv1 timing and app-side parts are reproduced and measured; the image-in register location (`0x600820`) is the best, but not hardware-confirmed, assumption.*
