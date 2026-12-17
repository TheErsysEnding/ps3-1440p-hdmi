# PS3 → real 2560×1440 over HDMI

**Working:** A PS3 Slim (CECH-2504, Evilnat 4.93 D-PEX) outputs a real **2560×1440 signal** over HDMI, at 29.97 Hz in the guide and clean up to **~35 Hz** in a frame rate sweep. This comes from a RAM patch of lv1's video timing table. Measured with an Elgato HD60 S+ (OBS reports 2560×1440 @ 29.970 fps; 35.32 fps at the limit).

**Not working yet:** The RSX still reads only a **1920×1080 window** from the framebuffer. The picture therefore sits in the middle of the 1440p frame with black borders, even when an app renders the full 2560×1440. lv1 keeps re-applying 1920, so a plain RAM poke of that register does not hold — changing it needs code running in the hypervisor.

![The 1920×1080 picture centered in the 2560×1440 frame](images/centered.png)

## Documents

| File | Contents |
|---|---|
| [MEASUREMENTS.md](MEASUREMENTS.md) | **Plain-language walkthrough:** what works, every measurement, everything we tried, and where the wall is |
| [HOW-TO.md](HOW-TO.md) | **Step-by-step guide:** what you need, the webMAN commands for 30, 33 and 35 Hz with the picture centered, the 1440p app test |
| [PS3-1440P-FINDINGS.md](PS3-1440P-FINDINGS.md) | What works, what was tested and ruled out, analysis of the display chain, open questions |
| [LV1-1440P-PAYLOAD-PLAN.md](LV1-1440P-PAYLOAD-PLAN.md) | Plan for an lv1/kernel payload that sets the read size to 2560×1440 every frame (milestones M1–M5) |
| [FULL-CONTENT-FINDINGS.md](FULL-CONTENT-FINDINGS.md) | **Full-res content — findings & status:** the scanout source-width blocker (separate from the solved timing), why runtime pokes don't hold, the boot-cold approach, what was validated read-only, recovery, and the honest status |
| [app/tee-vanced-1440p-test.patch](app/tee-vanced-1440p-test.patch) | App side: the TEE Vanced test build with 2560×1440 display buffers |

## Not included

The flash, RAM and lv1 dumps, `dev_flash*`, `eid_root_key` and `metldr` stay local. They contain console-specific data (IDPS, EID) and Sony firmware. None of them are needed to apply the patch.

## Caution

All patches are RAM only. During the experiments the console froze completely twice (RSX freeze, emergency shutdown with 3 beeps); a reboot restored everything both times. **Never flash lv1.**

## Links & support

- **All my projects:** https://linktr.ee/theersyending
- **Support the server** for my upcoming game project: https://bero-host.de/spenden/x8atfjdyolqr

### Thanks

- **MrRenicon** — for the first donation. 🙏
