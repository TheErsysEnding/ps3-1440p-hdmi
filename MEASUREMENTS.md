# What we measured & tried

A plain-language walkthrough of the whole experiment: what already works, every measurement, what we tried to push the RSX to a real 2560×1440, and exactly where the wall is. The terse technical detail lives in [PS3-1440P-FINDINGS.md](PS3-1440P-FINDINGS.md) and [LV1-1440P-PAYLOAD-PLAN.md](LV1-1440P-PAYLOAD-PLAN.md); this file tells the story.

Everything here is **RAM-only via webMAN** — a reboot reverts it, nothing is ever written to flash.

## 1. The result so far

The PS3 puts out a **real 2560×1440 signal over HDMI** at ~30 Hz. Measured on an Elgato HD60 S+ capture card, OBS reports **2560×1440 @ 29.970 fps**. It is a genuine 1440p raster, not an upscale.

The catch: the **RSX still only reads a 1920×1080 window** from the framebuffer and places it in the top-left of the 1440p raster, so you get black L-shaped borders. Removing those is the open problem.

## 2. Getting the 2560×1440 signal

lv1 (the hypervisor) holds a **video-timing table**. We patched the 1080p entry in RAM (via webMAN `poke.lv1`) to describe a 2560×1440 raster: 2560×1440 active, 3300×1500 total. At 30 Hz that is a pixel clock of 3300 × 1500 × 30 = **148.5 MHz** — which happens to equal the 1080p60 clock, so the HDMI transmitter handles it without complaint.

Result: a clean 2560×1440 signal, confirmed on the capture card and on a 1440p monitor.

## 3. Frame-rate sweep

Sweeping the refresh rate, the signal stays **clean up to ~35 Hz** (OBS reported up to 35.32 fps at the edge). Above that the picture starts to break up.

## 4. The pixel clock is adjustable — and there is headroom

The pixel clock comes from a **PLL** whose coefficients live in an lv1 table (`clock = 54 MHz × (N1/M1) × (N2/M2) / 2^P`). Those coefficients are **pokeable**, and we measured the PLL reaching about **297 MHz** — enough, clock-wise, for **1440p60** or even **4K30**. So the clock itself is not the limit.

## 5. ...but content tiles above ~154 MHz

Push the pixel clock past roughly **154 MHz** and the **content starts to tile** — the picture repeats across the screen (see `images/tiled-171mhz.png` and `images/tiled-216mhz.png`, captured at 171 and 216 MHz). The HDMI chip clearly carries the higher clock (216 MHz is a clean signal), but something in the pipeline tiles the content above ~154 MHz. Finding and lifting that limit is what stands between us and higher refresh rates / 4K.

## 6. The real blocker: the RSX reads only 1920 wide

Why the borders? The output raster is 2560×1440, but the RSX's **scanout "image-in" read width** stays at **1920×1080**. We traced it to a single RSX MMIO register (**`0x600820`**, in the RSX register space at base `0x28000000000`). lv1 keeps re-applying 1920 there, so the RSX reads a 1920-wide window and paints it top-left — hence the L-borders.

## 7. What we tried to change the read width

This is where it got deep. Short version: **you cannot change that register with webMAN pokes alone.**

- **Direct MMIO poke** — webMAN's `poke.lv1` reaches the low RSX register area (the clock registers), but the display-register area (`0x600xxx`) is outside its window and **hard-crashed** the console when touched. So no direct poke.
- **Patch lv1's own writer** — lv1 writes 1920 from a single instruction. We patched it in RAM to write 2560 instead. **No effect** — the CPU's instruction cache still held the old instruction, and webMAN cannot flush it.
- **Run our own code inside the hypervisor** — the only real fix. We built a tiny reader, injected it into unused lv1 RAM, and redirected a function pointer the hypervisor calls, so our code would run in hypervisor context (where it *can* flush the cache / write the register). The mechanism was byte-verified and the target confirmed against a live RAM dump.
- **Triggering it** — the wall. The hooked call (`gpu_context_attribute` opcode `0x100`) is the only pokeable indirect call in that dispatcher, but **none of the triggers we could cause fired it**: a 720p→1080p change, a real 1080p→720p change, and launching an app all came back empty (3/3). The hook was correct; the event simply does not route through it.
- **The webMAN "RSX overclock" lead** — webMAN can change the RSX *clock* temporarily (no flash) by writing RSX MMIO with a proper barrier. Nice proof that temporary RSX-register writes are possible — but the clock registers sit in the reachable window, while our scanout register (`0x600820`) does not, and the scanout value is re-applied continuously. So it is not a shortcut either.

**Conclusion:** changing `0x600820` needs code actually running in the hypervisor, invoked by something we can trigger on demand. The current best lead is calling an lv1 function directly from a small homebrew (via a CFW syscall) to fire the hook — buildable without any special hypervisor toolchain. That is the next step.

## 8. Two layers, not one (why the XMB is the hard case)

A real 2560×1440 needs three things stacked:

1. **Output timing 2560×1440** — ✅ done (the lv1 timing patch).
2. **Scanout read-width = 2560** — the shared blocker above.
3. **The source actually rendered at 2560** — an app can do this itself (a test build already renders a true 2560×1440 framebuffer, so for it only layer 2 is missing). The **XMB**, though, renders its menu at 1920, and making the system UI render at 2560 is a separate, harder problem.

So: a media app can reach clean 1440p with just the scanout fix; a pixel-perfect 1440p **XMB** additionally needs the UI itself to render at 2560.

## 9. How you can help

If you know the RSX / NV display path — especially how to force the scanout read-width, or what tiles the content above ~154 MHz — input is very welcome. Everything is reproducible from the pokes in [HOW-TO.md](HOW-TO.md), all RAM-only and reboot-safe.

---

More of my work: **https://linktr.ee/theersyending**
Support the server for my upcoming game project: **https://bero-host.de/spenden/x8atfjdyolqr**
Big thanks to **MrRenicon** for the first donation. 🙏
