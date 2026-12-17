# Full-Resolution 1440p Content — Findings & Status

The 1440p **signal** already works and is documented elsewhere in this repo. This note covers the
remaining piece: getting **full-resolution content** (not just the signal) — what the blocker is,
what was found, and where it stands. It is a **findings write-up, not a build guide**.

## Two independent layers

PS3 HDMI output has two separate things that are easy to confuse:

1. **Output timing / raster** — can already be set to 2560×1440 via an lv1 timing-table RAM poke
   (this is the "signal" documented in this repo).
2. **Scanout source width** — how wide the GPU reads *from the framebuffer*. This is a **separate**
   value, and it stays clamped at **1920** even when the raster is 2560.

Net effect: content fills only the **top-left 1920×1080** of the 2560×1440 frame; the rest is black.
So the timing is solved; the **scanout source width is the real blocker**.

## Why the scanout width is hard

- It is set by lv1 (the hypervisor) and re-derived essentially **per frame** — it does **not** come
  from the app's framebuffer configuration (confirmed: an app rendering a true 2560-wide buffer still
  gets a 1920-wide scanout).
- A **runtime** RAM poke (e.g. via webMAN) does **not** take effect: the lv1 code that writes this
  value is "hot" in the CPU instruction cache during normal operation, and a plain memory poke has no
  way to invalidate that cache line. (This was tested and confirmed as a no-op.)
- The GPU's actual scanout register lives in MMIO that the available poke interface cannot reach.

## The only remaining path (conceptual)

The patch would have to be applied while that lv1 code is still **"cold"** — i.e. **very early at
boot, before the display is first initialized**. On PS3 CFW, code that runs that early means a
**boot-loaded kernel plugin**. The patch is **conditional / mode-following**: in normal 1080p/720p
nothing changes (the scanout stays stock); the wider scanout only applies while the 1440p timing is
active. The actual kernel-plugin build is standard homebrew work with open scene tooling and is
**deliberately not included here** — this note documents the research conclusion only.

## What was verified (read-only)

- The active-raster value that such a patch would follow **does** correctly reflect 2560 in 1440p
  mode, and stays 1920 as the separate scanout source — confirmed live, read-only. So the approach
  is **sound in principle**.
- Recovery is well understood: a faulty boot plugin is recoverable **without reformatting or
  flashing** (the CFW's recovery mode skips boot plugins), so this class of experiment is **not a
  brick risk**.

## Honest status

- This sits at the **realistic edge** of what is achievable with these tools.
- Everything is **RAM / boot-config level on one's own console; nothing is flashed**.

## What already works (shipped)

- Real **1440p30** (clean signal) and a **4K24** signal, both via the lv1 timing-table method
  documented in this repo. These are the solid, reproducible results today.
