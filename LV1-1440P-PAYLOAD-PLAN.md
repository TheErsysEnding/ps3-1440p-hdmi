# PS3 → echtes 2560×1440: lv1-Payload — Fahrplan

Stand: 2026-12-04. Test-PS3: CECH-2504, 4.93 Evilnat D-PEX, webMAN 1.47.48f.

## 1. Ausgangslage — was schon funktioniert

- **Die PS3 gibt echtes 2560×1440 bei 29,97 Hz über HDMI aus.** Erreicht über einen RAM-Patch der lv1-Timing-Tabelle: Eintrag für 1080p (lv1 `0x13EDC8`) → aktiv 2560×1440, Gesamtraster 3300×1500; Beschreibungssatz `0x13F268` → 30 Hz. Takt: 3300·1500·30 = 148,5 MHz (= der 1080p60-Takt, vom HDMI-Chip sicher beherrscht). Nachgewiesen auf Elgato HD60 S+ (OBS meldet 2560×1440) und einem Full-HD-Monitor.
- **TEE Vanced rendert komplett in 2560×1440** (Framebuffer pitch 10240), Testbuild `275-68ea53b-dirty`. Er patcht zur Laufzeit seine eigene sysutil-Größentabelle über PS3MAPI (`gfx.c` → `patchSysutilSizeTable`).
- Die gesamte Anzeigekette ist durchleuchtet (4 Agenten + Hardware-Tests).

## 2. Der eine verbleibende Blocker

Die RSX **liest** nur ein 1920×1080-Fenster aus dem (2560 breiten) Framebuffer und setzt es 1:1 in die obere linke Ecke des 2560×1440-Rasters — schwarze L-Ränder.

- Diese **Lesegröße (image-in)** sitzt in einem geschützten RSX-MMIO-Register, mutmaßlich **PCRTC `0x600820`** (Breite) + ein Höhen-Register im PCRTC-Bereich `0x600xxx`.
- Nur das lv1 beschreibt dieses Register, und es **leitet 1920 bei jedem Bildwechsel neu ab** und schreibt es erneut. Deshalb hält kein RAM-Poke: der Flip überschreibt ihn binnen ~33 ms.
- Der lv1-Code, der das tut (Mode-Set-Helfer `0x378188`/`0x377968`, erreicht von der Mode-Set-Funktion `0x3755E4`), liegt in einem **verschlüsselten lv1-Segment** (`0x377000`–`0x380000`, Entropie 7,8) und ist im Dump nicht lesbar → statischer Code-Patch unmöglich.
- Die lesbaren Alternativen (Auflösungstabelle `0x89E690`, sysutil-Funktionen `0xA382A4`/`0xA3859C`) sind getestet: wirkungslos bzw. macht das XMB schwarz.

**Fazit:** Mit webMAN-Pokes allein nicht lösbar. Es braucht Code mit Hypervisor-Zugriff, der schnell genug ist, pro Bild zu schreiben.

## 3. Ziel des Payloads

Die RSX dazu bringen, **2560×1440 1:1 zu scannen**: image-in-Register = 2560×1440, FP-Skalierer auf NATIVE (keine Skalierung), bei jedem Bild erneut gesetzt, damit die lv1-Neuableitung überschrieben wird. Das 2560×1440-Ausgaberaster liefert bereits der vorhandene Timing-Patch.

## 4. Architektur — lv2/CFW-Kernel-Payload

Kein App-Weg (durch Agent bestätigt: keine `cellGcm`-API, kein FIFO-Befehl, `lv1_gpu_context_attribute`-Opcodes tragen keine Quellgröße). Also ein **Kernel-Payload** (sprx-Plugin wie ein webMAN-Plugin, oder ein mamba/cobra-Payload):

1. **RSX-Registerbasis zur Laufzeit ermitteln.** Die Basis steht im Device-Struct (`[ctx+0x18]` in der Mode-Set-Funktion) bzw. hinter einem lv1-TOC-Zeiger. Am saubersten: im Payload `lv1_gpu_context_attribute` (lv1-Call **225**) hooken und die Basis aus dem Kontext lesen. Register = Basis + `addis 0x60/0x68` + Offset, Head-Stride `0x2000`.
2. **In den Bildwechsel einklinken.** Entweder den VBLANK-Interrupt nutzen (`lv1_gpu_context_intr`, Call 227 / das VBLANK-Event) oder den Flip-Pfad hooken (Opcode `0x102` DISPLAY_FLIP).
3. **Pro Bild schreiben**, direkt **nach** der lv1-Neuableitung: image-in-Breite = 2560 (`0xA00`), Höhe = 1440 (`0x5A0`). Schreibprimitive: die CFW-eigene lv1-Poke (Syscall 8 / PS3MAPI `LV1_POKE`) auf `Basis+0x600820` — das ist dieselbe Primitive, die webMAN nutzt, nur aus dem Kernel heraus und ohne HTTP-Latenz.
4. **FP-Skalierer einmalig auf NATIVE** setzen: `FP_TG_CONTROL` = Basis+`0x680848`, Bits 8–9. Das **Ausgabe**-Timing-Register `0x680820` (FP_HDISPLAY_END, aus Tabelle `0x13EB60`) **nicht** anfassen.

## 5. Offene Fragen — und wie klären (vor dem Bauen)

| # | Frage | Klärung |
|---|---|---|
| 1 | Ist `0x600820` wirklich image-in-Breite? Wo die Höhe? | M1: Register `0x600800`–`0x600840` zur Laufzeit lesen, mit 1920/1080 abgleichen; dann Einzel-Write und ein Bild beobachten. |
| 2 | Live-EA der RSX-Registerbasis | Im `context_attribute`-Hook das Device-Struct lesen (Laufzeit, einfacher als statisch). |
| 3 | Erreicht die CFW-lv1-Poke MMIO-EAs? | Aus dem Kernel-Payload testen (webMAN schafft es über HTTP evtl. auch, aber zu langsam). |
| 4 | FP-Skalierer schon NATIVE? | `0x680848` lesen. |
| 5 | Schreib-Zeitpunkt (nach Flip, vor Scanout) | VBLANK-synchron; notfalls in der Flip-Callback-Kette. |

## 6. Meilensteine (inkrementell, jeder einzeln testbar, nur RAM)

- **M1 — Lesen:** Minimal-Payload, das die RSX-Registerbasis findet und `0x600800`–`0x600840` + `0x680840`–`0x680850` **nur liest** und ins Log schreibt. Bestätigt die Register-Identität ohne jedes Risiko.
- **M2 — Einzel-Write:** image-in-Breite einmal direkt nach einem Flip auf 2560 setzen; blitzt für ein Bild ein breiteres Bild auf? → Register bestätigt.
- **M3 — Pro-Bild-Hook:** VBLANK-/Flip-Hook, der jedes Bild 2560×1440 schreibt → stabiles volles 1440p.
- **M4 — Skalierer & Stabilität:** FP_TG_CONTROL NATIVE, Ausgabe-Timing konsistent, Minuten stabil, keine Notabschaltung.
- **M5 — Paketieren:** als webMAN-Plugin / mamba-Payload + TEE-Vanced-1440p-Build, hinter einen Schalter gelegt (wie die vorhandene Marker-Datei).

## 7. Build & Test

- Payload bauen mit ps3dev/PSL1GHT (für ein sprx) oder dem Cell SDK auf der Windows-VM (wie der Testbuild). Laden über den webMAN-Plugin-Loader bzw. mamba.
- Immer nur im RAM iterieren. Neustart stellt alles her. **Niemals lv1 flashen.**
- Die vorhandenen Dumps (`LV1-FW4.93.bin`, `dump_full.bin`, `dump_lv1.bin`) als Referenz; der verschlüsselte Helfer-Bereich bleibt unlesbar, wird aber für diesen Weg auch nicht gebraucht.

## 8. Risiken

- Hypervisor-Ebene: ein falscher Registerwert kann die Grafik aufhängen → Notabschaltung (heute Nacht 2×). Alles nur RAM, Neustart behebt es.
- Verschlüsseltes Segment nicht anfassen; Ausgabe-Timing (`0x13EB60`, `0x680820`) nicht verändern.
- Schalter zum Abschalten einbauen; nur auf der Test-PS3 entwickeln.

## 9. Referenzen (im Arbeitsordner gesichert)

`sys_rsx.cpp`, `cellGcmSys.cpp`, `cellVideoOut.cpp`, `ps3gpu.h`, `lv1call.h`, `marcan_lv1.txt`, `nvreg.h` (NV04-Display-Register), `psdevwiki_rsx.txt`, `ps3mapi_payload.h`/`wm_ps3mapi.h` (PS3MAPI-lv1-Poke).

lv1-GPU-Calls: `gpu_context_attribute` = 225 (6 Args: ctx, opcode, p1–p4); DISPLAY-Opcodes 0x100 Mode, 0x101 VSync, 0x102 Flip, 0x104 Buffer, 0x108 VBlank. image-in-Größe ist in **keinem** dieser Opcodes enthalten → deshalb der direkte Registerweg.
