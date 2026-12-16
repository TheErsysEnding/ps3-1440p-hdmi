# How to switch the PS3's HDMI output to 2560×1440

This guide gets a real **2560×1440** signal out of the PS3's HDMI port, at **29.97 Hz**, **32.97 Hz** or **35.32 Hz** (the measured maximum). It does **not** yet give you a full 1440p picture: the RSX still reads only a 1920×1080 window from the framebuffer, so the picture sits in the middle of the 1440p frame with black borders (see [Current result](#current-result)).

**No files on the console are changed.** Everything is a write to lv1 RAM through webMAN MOD. A reboot puts everything back to stock.

## What you need

| | Tested with |
|---|---|
| PS3 with CFW and Cobra | CECH-2504 Slim, Evilnat 4.93 D-PEX (DEX mode) |
| webMAN MOD, web server reachable from your PC | webMAN MOD 1.47.48f |
| A display or capture device that accepts 2560×1440 at 30–35 Hz | Elgato HD60 S+ (OBS reports 2560×1440 @ 29.970 fps, up to 35.32 fps). A 1080p monitor also accepted the signal and scaled it down. |
| For capture devices: something that strips HDCP | A 1440p-capable HDMI splitter in front of the Elgato. PS3 HDMI is always HDCP-encrypted. |

The addresses below belong to the **lv1 of firmware 4.93**. On any other firmware or lv1 build they can be different, so always check the original values first (step 1).

## Step 1: check the original values

Open this in a browser on your PC (replace `<PS3-IP>` with your console's IP):

```
http://<PS3-IP>/peek.lv1?13EDC8
```

webMAN shows a hex view that starts at `0x13EDC0`. The 16 bytes at `0x13EDC8` must be `00 00 07 7F 00 00 08 97 00 00 07 D7 00 00 08 03` (the start of the 1080p59.94 timing entry, see the table in step 3). If they are not, **stop**: your lv1 is a different build and the addresses do not match.

## Step 2: set the PS3 to 720p

On the PS3: **Settings → Display Settings → Video Output Settings**, set the output to **HDMI 720p**, and stay in that menu. The patch goes into the **1080p** mode, and the new timing is only used when the console switches into that mode, which you do in step 4.

## Step 3: write the patch

The patch turns the **1080p59.94** entry of lv1's timing table (entry 11 at `0x13EDC8`) into **2560×1440 active, 3300×1500 total**, sets its refresh rate (`0x13F268`) to **30 Hz**, and sets the width and height in its description record (`0x13F270` / `0x13F278`) to **2560×1440**, which centers the picture. Open these 9 URLs one after another:

```
http://<PS3-IP>/poke.lv1?13EDC8=000009FF00000CE3
http://<PS3-IP>/poke.lv1?13EDD0=00000A5700000A83
http://<PS3-IP>/poke.lv1?13EDD8=0000059F000005DB
http://<PS3-IP>/poke.lv1?13EDE0=000005A4000005A3
http://<PS3-IP>/poke.lv1?13EDE8=000005A803FB03E5
http://<PS3-IP>/poke.lv1?13EDF0=03E503B905A805A3
http://<PS3-IP>/poke.lv1?13F268=41F00000
http://<PS3-IP>/poke.lv1?13F270=0000000100000A00
http://<PS3-IP>/poke.lv1?13F278=000005A000000000
```

Or from a Linux/macOS terminal, for any of the three frame rates:

```bash
PS3=192.168.x.x   # your console's IP
RATE=30           # 30, 33 or 35
case $RATE in
  30) H=000009FF00000CE3 A=000005A803FB03E5 B=03E503B905A805A3 R=41F00000 ;;
  33) H=000009FF00000BB7 A=000005A80491047B B=047B044F05A805A3 R=42040000 ;;
  35) H=000009FF00000AEF A=000005A804F504DF B=04DF04B305A805A3 R=420D4963 ;;
esac
for p in 13EDC8=$H 13EDD0=00000A5700000A83 13EDD8=0000059F000005DB 13EDE0=000005A4000005A3 \
         13EDE8=$A 13EDF0=$B 13F268=$R 13F270=0000000100000A00 13F278=000005A000000000; do
  curl -s "http://$PS3/poke.lv1?$p" > /dev/null
done
```

| Address | Original | New (1440p30) | Meaning |
|---|---|---|---|
| `0x13EDC8` | `0000077F00000897` | `000009FF00000CE3` | h_active−1 = 2559, h_total−1 = 3299 |
| `0x13EDD0` | `000007D700000803` | `00000A5700000A83` | HSync start / end |
| `0x13EDD8` | `0000043700000464` | `0000059F000005DB` | v_active−1 = 1439, v_total−1 = 1499 |
| `0x13EDE0` | `0000043C0000043B` | `000005A4000005A3` | VSync |
| `0x13EDE8` | `0000044003A1038B` | `000005A803FB03E5` | VSync / packed words |
| `0x13EDF0` | `038B035F0440043B` | `03E503B905A805A3` | packed words |
| `0x13F268` | `426FC28F` (59.94) | `41F00000` (30.0) | refresh rate (float) |
| `0x13F270` | `0000000100000780` | `0000000100000A00` | pixel repetition 1, width 1920 → 2560 |
| `0x13F278` | `0000043800000000` | `000005A000000000` | height 1080 → 1440, flag 0 |

Why these numbers: **pixel clock = h_total × v_total × refresh**. Here 3300 × 1500 × 30 = **148.5 MHz**, exactly the 1080p60 clock the HDMI chip already handles. The slot really runs at 148.351 MHz (148.5 / 1.001), which is why the measured rate is 29.97 Hz. The refresh value at `0x13F268` must match the real output rate, otherwise the screen stays black. 3300 and 1500 are each already used by stock modes (576i uses h_total 3456; the 3D modes use v_total 1500), so every single value stays inside a proven range.

## Step 4: switch to 1080p

In Video Output Settings, select **HDMI 1080p**. The console sets the mode from the patched entry and the HDMI output switches to **2560×1440 @ 29.97 Hz** (or the rate you chose), with the picture centered.

If the screen stays black, do nothing: after 30 seconds the XMB falls back to 720p.

## Other frame rates: 33 and 35 Hz

All rates use the same 1080p slot and the same procedure. Only four of the nine values change; `0x13EDD0`, `0x13EDD8`, `0x13EDE0`, `0x13F270` and `0x13F278` stay as in step 3. The script in step 3 already contains all three sets.

| Address | 30 Hz | 33 Hz | 35 Hz |
|---|---|---|---|
| Total raster | 3300×1500 | 3000×1500 | 2800×1500 |
| Real rate | 29.97 Hz | 32.97 Hz | 35.32 Hz |
| `0x13EDC8` (h_total) | `000009FF00000CE3` | `000009FF00000BB7` | `000009FF00000AEF` |
| `0x13EDE8` | `000005A803FB03E5` | `000005A80491047B` | `000005A804F504DF` |
| `0x13EDF0` | `03E503B905A805A3` | `047B044F05A805A3` | `04DF04B305A805A3` |
| `0x13F268` (refresh) | `41F00000` (30.0) | `42040000` (33.0) | `420D4963` (35.32) |

All three were measured clean on the Elgato. One step further (2720×1500, 36.36 Hz) already gave noise, 2640×1481 (37.94 Hz) a black screen. For video, 30 Hz stays the best choice because it divides 30 fps material evenly. How these values are computed is in [PS3-1440P-FINDINGS.md, 1c](PS3-1440P-FINDINGS.md#1c-frame-rate-limit-at-1440p-measured-2026-12-16).

## Optional: an app that renders in 2560×1440

The XMB and games keep rendering at 1920×1080. To test a real 2560×1440 framebuffer there is a test build of [TEE Vanced](https://github.com/TheErsysEnding/TEE-Vanced-PS3):

1. Apply [`app/tee-vanced-1440p-test.patch`](app/tee-vanced-1440p-test.patch) to TEE Vanced and build it as usual. It touches only `libs/simple-lib-app/src/gfx.c`, which is **byte-identical across v4.0.0–v4.0.3**, so the patch applies cleanly to any of those tags (verified with `git apply --check` on v4.0.3) — check out the release you run, `git apply app/tee-vanced-1440p-test.patch`, build on the Cell SDK toolchain.
2. Create an empty file **`/dev_hdd0/tmp/TEE_Vanced/1440p`** on the console (for example over FTP). That file is the switch: when it exists and the console is in 1080p, the app uses 2560×1440 display buffers (pitch 10240). Delete it to switch the test off.
3. Start the app after steps 1–4. The log shows `[gfx] ready: 2560 x 1440, pitch=10240`.

The app also patches its own copy of the system's video size table through PS3MAPI, so `cellVideoOutGetResolution` returns 2560×1440 for 1080p.

## Current result

| | |
|---|---|
| ![Without the description patch: top-left](images/default-top-left.png) | ![With the description patch: centered](images/centered.png) |
| **Figure 1 – without `0x13F270`/`0x13F278`:** the 1920×1080 picture in the top-left corner of the 2560×1440 frame (how it looked at first) | **Figure 2 – with them (the procedure above):** centered at offset (320, 180) |

The HDMI signal is 2560×1440, but the RSX scanout only reads **1920×1080** from the framebuffer. lv1 rewrites that read size to 1920 on every flip, so a RAM poke of it is undone within ~33 ms. Details: [PS3-1440P-FINDINGS.md](PS3-1440P-FINDINGS.md). The planned fix is an lv1/kernel payload that rewrites the size every frame: [LV1-1440P-PAYLOAD-PLAN.md](LV1-1440P-PAYLOAD-PLAN.md).

## Undo

Reboot the console. Everything above lives in RAM only. Without a reboot, write the "Original" column from the table in step 3 back.

## Limits and warnings

- The pixel clock of this slot is fixed at 148.351 MHz; the frame rate is 148.351 MHz / (h_total × v_total). The limit is the horizontal blanking (~240 px minimum), not the clock. Details in [PS3-1440P-FINDINGS.md, 1c](PS3-1440P-FINDINGS.md#1c-frame-rate-limit-at-1440p-measured-2026-12-16).
- Higher rates need a higher pixel clock. The clock itself can be changed through lv1's PLL table, and the HDMI link carried 216 MHz on the console (2560×1440 @ 50 Hz with audio), but above ~154 MHz the picture content comes out tiled, and 296.7 MHz went black. Details, and the values to reset the shared 1080p clock entry: [PS3-1440P-FINDINGS.md, 1d](PS3-1440P-FINDINGS.md#1d-pixel-clock-pokeable-pll-table-and-console-measurements-2026-12-16).
- During the scanout experiments (not the timing patch itself) the console froze twice (RSX freeze, emergency shutdown with 3 beeps). A reboot fixed it both times.
- **Never flash lv1.** Only write to RAM, and only on a console you can afford to experiment with.
