# PS3 → real 2560×1440 over HDMI

**Working:** A PS3 Slim (CECH-2504, Evilnat 4.93 D-PEX) outputs a real **2560×1440 signal** over HDMI, at 29.97 Hz in the guide and clean up to **~35 Hz** in a frame rate sweep. This comes from a RAM patch of lv1's video timing table. Measured with an Elgato HD60 S+ (OBS reports 2560×1440 @ 29.970 fps; 35.32 fps at the limit).

**Not working yet:** The RSX still reads only a **1920×1080 window** from the framebuffer. The picture therefore sits inside the 1440p frame with black borders, even when an app renders the full 2560×1440. lv1 resets that read width to 1920 on every flip, so a RAM poke of it does not hold.

![Default: the 1920×1080 picture in the top-left of the 2560×1440 frame](images/default-top-left.png)

## Documents

| File | Contents |
|---|---|
| [HOW-TO.md](HOW-TO.md) | **Step-by-step guide:** what you need, the webMAN commands for the timing patch, optional centering, the 1440p app test |
| [PS3-1440P-FINDINGS.md](PS3-1440P-FINDINGS.md) | What works, what was tested and ruled out, analysis of the display chain, open questions |
| [LV1-1440P-PAYLOAD-PLAN.md](LV1-1440P-PAYLOAD-PLAN.md) | Plan for an lv1/kernel payload that sets the read size to 2560×1440 every frame (milestones M1–M5) |
| [app/tee-vanced-1440p-test.patch](app/tee-vanced-1440p-test.patch) | App side: the TEE Vanced test build with 2560×1440 display buffers |

## Not included

The flash, RAM and lv1 dumps, `dev_flash*`, `eid_root_key` and `metldr` stay local. They contain console-specific data (IDPS, EID) and Sony firmware. None of them are needed to apply the patch.

## Caution

All patches are RAM only. During the experiments the console froze completely twice (RSX freeze, emergency shutdown with 3 beeps); a reboot restored everything both times. **Never flash lv1.**
