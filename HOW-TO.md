# How to switch the PS3's HDMI output to 2560×1440

This guide gets a real **2560×1440 @ 29.97 Hz** signal out of the PS3's HDMI port (clean 1440p was measured up to ~35 Hz, see [Limits](#limits-and-warnings)). It does **not** yet give you a full 1440p picture: the RSX still reads only a 1920×1080 window from the framebuffer, so the picture sits inside the 1440p frame with black borders (see [Current result](#current-result)).

**No files on the console are changed.** Everything is a write to lv1 RAM through webMAN MOD. A reboot puts everything back to stock.

## What you need

| | Tested with |
|---|---|
| PS3 with CFW and Cobra | CECH-2504 Slim, Evilnat 4.93 D-PEX (DEX mode) |
| webMAN MOD, web server reachable from your PC | webMAN MOD 1.47.48f |
| A display or capture device that accepts 2560×1440 @ 29.97 Hz | Elgato HD60 S+ (OBS reports 2560×1440 @ 29.970 fps). A 1080p monitor also accepted the signal and scaled it down. |
| For capture devices: something that strips HDCP | A 1440p-capable HDMI splitter in front of the Elgato. PS3 HDMI is always HDCP-encrypted. |
| PS3 video output set to **HDMI 1080p** | |

The addresses below belong to the **lv1 of firmware 4.93**. On any other firmware or lv1 build they can be different, so always check the original values first (step 1).

## Step 1: check the original values

Open this in a browser on your PC (replace `<PS3-IP>` with your console's IP):

```
http://<PS3-IP>/peek.lv1?13EDC8
```

webMAN shows a hex view that starts at `0x13EDC0`. The 16 bytes at `0x13EDC8` must be `00 00 07 7F 00 00 08 97 00 00 07 D7 00 00 08 03` (the start of the 1080p59.94 timing entry, see the table in step 3). If they are not, **stop**: your lv1 is a different build and the addresses do not match.

## Step 2: open the video output menu

On the PS3: **Settings → Display Settings → Video Output Settings**, and stay in that menu. The new timing is only used the next time the console sets a video mode, so you will re-select 1080p in step 4.

## Step 3: write the timing patch

The patch turns the **1080p59.94** entry of lv1's timing table (entry 11 at `0x13EDC8`) into **2560×1440 active, 3300×1500 total**, and its refresh rate (`0x13F268`) into **30 Hz**. Open these 7 URLs one after another:

```
http://<PS3-IP>/poke.lv1?13EDC8=000009FF00000CE3
http://<PS3-IP>/poke.lv1?13EDD0=00000A5700000A83
http://<PS3-IP>/poke.lv1?13EDD8=0000059F000005DB
http://<PS3-IP>/poke.lv1?13EDE0=000005A4000005A3
http://<PS3-IP>/poke.lv1?13EDE8=000005A803FB03E5
http://<PS3-IP>/poke.lv1?13EDF0=03E503B905A805A3
http://<PS3-IP>/poke.lv1?13F268=41F00000
```

Or all at once from a Linux/macOS terminal:

```bash
PS3=192.168.x.x   # your console's IP
for p in 13EDC8=000009FF00000CE3 13EDD0=00000A5700000A83 13EDD8=0000059F000005DB \
         13EDE0=000005A4000005A3 13EDE8=000005A803FB03E5 13EDF0=03E503B905A805A3 \
         13F268=41F00000; do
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

Why these numbers: **pixel clock = h_total × v_total × refresh**. Here 3300 × 1500 × 30 = **148.5 MHz**, exactly the 1080p60 clock the HDMI chip already handles. The slot really runs at 148.351 MHz (148.5 / 1.001), which is why the measured rate is 29.97 Hz. The refresh value at `0x13F268` must match the real output rate, otherwise the screen stays black. 3300 and 1500 are each already used by stock modes (576i uses h_total 3456; the 3D modes use v_total 1500), so every single value stays inside a proven range.

## Step 4: select 1080p again

In Video Output Settings, pick **HDMI → 1080p** again. The console sets the mode from the patched entry and the HDMI output switches to **2560×1440 @ 29.97 Hz**.

If the screen stays black, do nothing: after 30 seconds the XMB falls back to the previous resolution.

If the output does not change, switch to 720p first and then to 1080p. The frame rate sweep was done that way: the console sat in 720p, the slot was patched, then 1080p was selected.

## Optional: 35 Hz (the measured maximum)

Same procedure as steps 2–4, but write these 7 values instead of the ones in step 3. Total raster **2800×1500** (horizontal blanking 240 px), real rate 148.351 MHz / (2800 × 1500) = **35.32 Hz**. Measured clean on the Elgato (2560×1440 @ 35.32 fps); one step further (2720×1500, 36.36 Hz) already gave noise.

```
http://<PS3-IP>/poke.lv1?13EDC8=000009FF00000AEF
http://<PS3-IP>/poke.lv1?13EDD0=00000A5700000A83
http://<PS3-IP>/poke.lv1?13EDD8=0000059F000005DB
http://<PS3-IP>/poke.lv1?13EDE0=000005A4000005A3
http://<PS3-IP>/poke.lv1?13EDE8=000005A804F504DF
http://<PS3-IP>/poke.lv1?13EDF0=04DF04B305A805A3
http://<PS3-IP>/poke.lv1?13F268=420D4963
```

```bash
PS3=192.168.x.x   # your console's IP
for p in 13EDC8=000009FF00000AEF 13EDD0=00000A5700000A83 13EDD8=0000059F000005DB \
         13EDE0=000005A4000005A3 13EDE8=000005A804F504DF 13EDF0=04DF04B305A805A3 \
         13F268=420D4963; do
  curl -s "http://$PS3/poke.lv1?$p" > /dev/null
done
```

Compared with 30 Hz, only h_total−1 (`0x13EDC8`, 2799), the packed words at `0x13EDE8`/`0x13EDF0` and the refresh change. The refresh is the real rate, 35.32 as a float (`420D4963`), because it must match the output. How these values are computed is in [PS3-1440P-FINDINGS.md, 1c](PS3-1440P-FINDINGS.md#1c-frame-rate-limit-at-1440p-measured-2026-12-16). For video, 30 Hz stays the better choice.

## Optional: center the picture

By default the 1920×1080 picture sits in the **top-left** corner of the 1440p frame (figure 1). The description record of the same mode holds the output raster's width and height at `0x13F274` / `0x13F278` (stock `00000780` / `00000438` = 1920 / 1080). Setting them to the 1440p raster centers the picture at offset (320, 180) (figure 2):

```
http://<PS3-IP>/poke.lv1?13F274=00000A00000005A0
```

Write it together with step 3, before you re-select 1080p.

## Optional: an app that renders in 2560×1440

The XMB and games keep rendering at 1920×1080. To test a real 2560×1440 framebuffer there is a test build of [TEE Vanced](https://github.com/TheErsysEnding/TEE-Vanced-PS3):

1. Apply [`app/tee-vanced-1440p-test.patch`](app/tee-vanced-1440p-test.patch) to TEE Vanced at commit `68ea53b` (`git apply app/tee-vanced-1440p-test.patch`) and build it as usual.
2. Create an empty file **`/dev_hdd0/tmp/TEE_Vanced/1440p`** on the console (for example over FTP). That file is the switch: when it exists and the console is in 1080p, the app uses 2560×1440 display buffers (pitch 10240). Delete it to switch the test off.
3. Start the app after steps 1–4. The log shows `[gfx] ready: 2560 x 1440, pitch=10240`.

The app also patches its own copy of the system's video size table through PS3MAPI, so `cellVideoOutGetResolution` returns 2560×1440 for 1080p.

## Current result

| | |
|---|---|
| ![Default: top-left](images/default-top-left.png) | ![Centered](images/centered.png) |
| **Figure 1 – default:** the 1920×1080 picture in the top-left corner of the 2560×1440 frame | **Figure 2 – centered:** with the optional patch, offset (320, 180) |

The HDMI signal is 2560×1440, but the RSX scanout only reads **1920×1080** from the framebuffer. lv1 rewrites that read size to 1920 on every flip, so a RAM poke of it is undone within ~33 ms. Details: [PS3-1440P-FINDINGS.md](PS3-1440P-FINDINGS.md). The planned fix is an lv1/kernel payload that rewrites the size every frame: [LV1-1440P-PAYLOAD-PLAN.md](LV1-1440P-PAYLOAD-PLAN.md).

## Undo

Reboot the console. Everything above lives in RAM only.

## Limits and warnings

- The pixel clock of this slot is fixed at 148.351 MHz; the frame rate is 148.351 MHz / (h_total × v_total). A frame rate sweep on the Elgato (details in [PS3-1440P-FINDINGS.md, 1c](PS3-1440P-FINDINGS.md#1c-frame-rate-limit-at-1440p-measured-2026-12-16)) gave clean 1440p at 23.98, 24.97, 29.97, 32.97 and **35.32 Hz** (2800×1500), noise at 36.36 Hz and a black screen at 37.94 Hz. The limit is the horizontal blanking (~240 px minimum), not the clock. This guide lists the values for 29.97 Hz and 35.32 Hz.
- 50/60 Hz at 1440p would need about 195 / 235 MHz pixel clock, far above the slot's 148 MHz. That is not reachable through the timing table.
- For video, 30 Hz stays the best choice because it divides 30 fps material evenly.
- During the scanout experiments (not the timing patch itself) the console froze twice (RSX freeze, emergency shutdown with 3 beeps). A reboot fixed it both times.
- **Never flash lv1.** Only write to RAM, and only on a console you can afford to experiment with.
