# PS3 → echtes 2560×1440 über HDMI — Analyse & Stand

**Kurzfassung:** Eine PS3 (Slim CECH-2504, 4.93 Evilnat D-PEX) gibt ein echtes **2560×1440-HDMI-Signal bei 29,97 Hz** aus, und eine App rendert voll in 1440p. Es fehlt **genau ein Schritt**: Die RSX liest nur ein 1920×1080-Fenster aus dem Framebuffer. Dieses eine Register wird bei jedem Bild vom lv1 neu auf 1920 gesetzt. Dieses Dokument hält alles fest, was funktioniert, was getestet und ausgeschlossen wurde, und wo eine Abkürzung liegen könnte.

Es geht **nicht** um 4K, sondern um 1440p (2560×1440).

---

## 1. Was nachweislich funktioniert

### 1a. 2560×1440-HDMI-Signal via lv1-Timing-Patch (RAM, webMAN-Poke)

Die lv1-Timing-Tabelle liegt bei `0x13EB60` (26 Einträge à 14 big-endian u32: h_active-1, h_total-1, 2× HSync, v_active-1, v_total-1, 3× VSync, 3 gepackte Wörter, 0, Flags `0x1100xxxx`). Direkt dahinter bei `0x13F160` eine Beschreibungstabelle (26 Sätze à 24 Byte: Refresh-Float, Interlace, Pixel-Rep, Breite, Höhe, Flag).

Der 1080p60-Eintrag (Index 11, `0x13EDC8`) wurde zu **2560×1440 aktiv, Gesamtraster 3300×1500** umgeschrieben, der Beschreibungssatz (`0x13F268`) auf **30,0 Hz**:

| Adresse | Original | Neu (1440p30) |
|---|---|---|
| `0x13EDC8` | `0000077F00000897` | `000009FF00000CE3` |
| `0x13EDD0` | `000007D700000803` | `00000A5700000A83` |
| `0x13EDD8` | `0000043700000464` | `0000059F000005DB` |
| `0x13EDE0` | `0000043C0000043B` | `000005A4000005A3` |
| `0x13EDE8` | `0000044003A1038B` | `000005A803FB03E5` |
| `0x13EDF0` | `038B035F0440043B` | `03E503B905A805A3` |
| `0x13F268` (Refresh) | `426FC28F` (59,94) | `41F00000` (30,0) |

**Pixeltakt = h_total · v_total · Refresh**, hier 3300·1500·30 = **148,5 MHz** — exakt der 1080p60-Takt, den der HDMI-Chip sicher kann. Wichtig: h_total 3300 und v_total 1500 kommen in bestehenden Modi schon vor (576i nutzt h_total 3456; 3D-Modi nutzen v_total 1500), H-Frequenz 45 kHz = wie 720p60. Jeder Einzelwert ist also im bewiesenen Bereich.

**Gemessen:** Elgato HD60 S+ in OBS meldet Eingang **2560×1440 @ 29,970 fps** (`v4l2-ctl --list-formats-ext`: `Discrete 2560x1440 … 29.970 fps`). Auch ein Full-HD-Monitor nahm das Signal an und skalierte es herunter. Ein 1440p-fähiger HDMI-Splitter davor entfernt HDCP (PS3-HDMI ist immer HDCP-verschlüsselt und auf Retail/DEX nicht wirklich abschaltbar).

> Der Takt ist pro Modus **fest**, nicht frei berechnet. Über diesen Eintrag sind damit nur Rasterkombinationen auf vorhandenen Takten erreichbar: **29,97 Hz** (3300×1500) und **23,976 Hz** (3750×1650) aus dem 59,94-Slot; max. ~39 Hz. 50/60 Hz bräuchten einen höheren Takt (eigene Taktberechnung).

### 1b. App rendert voll in 2560×1440

Testbuild von TEE Vanced (YouTube-Client, Yo!-Player-Fork, Cell SDK): `gfx.c` erzwingt im Testmodus `screenW/H = 2560/1440`, Framebuffer **pitch 10240**, und patcht zur Laufzeit die sysutil-Größentabelle im eigenen Prozess über PS3MAPI (`cellVideoOutGetResolution` liefert dann 2560×1440). Log bestätigt: `[gfx] ready: 2560 x 1440, pitch=10240`. Die 3 GCM-Displaybuffer sind 2560×1440.

---

## 2. Der Blocker: RSX image-in (scanout source) = 1920×1080

Die RSX-Anzeigeeinheit liest nur **1920×1080** aus dem (2560 breiten) Framebuffer und setzt es **1:1, zentriert** ins 2560×1440-Raster → schwarze L-Ränder. Rechnerisch bestätigt: sichtbares Fenster exakt 1920×1080 bei Versatz (320, 180) = (2560−1920)/2, (1440−1080)/2. Kein Skalieren, nur Beschnitt.

**Diese Lesegröße wird bei JEDEM Bildwechsel vom lv1 neu auf 1920 gesetzt.** Deshalb hält kein RAM-Poke.

---

## 3. Was getestet und ausgeschlossen wurde (alles live, RAM-Poke)

| Stelle | Adresse | Ergebnis |
|---|---|---|
| Scanout-Shadow (H/W) | `0x1046D60` / `0x1046D64` | Breite-Poke → **nach ~33 ms zurück auf 1920** (Flip überschreibt) |
| Modus-Zustand (W/H) | `0x376924` / `0x376928` | hält 2560×1440, **keine Wirkung** auf Scanout |
| Displaybuffer-Dims | `0x1046D2C` / `0x1046D30` | hält 2560×1440, **keine Wirkung** auf Scanout |
| Beschreibungstabelle W/H | `0x13F274` / `0x13F278` | = **Ausgaberaster** (Patchen zentrierte das Bild) |
| Auflösungstabelle {id,w,h} | `0x89E690` (id1 @ `0x89E694`) | **keine Wirkung** (speist nur Query/Alloc) |
| sysutil-Größenfunktion | `0xA382A4` / `0xA3859C` | **macht das XMB schwarz** (XMB nutzt sie) |
| App-seitig (gfx.c) | — | alle Hebel schon 2560×1440, **keine Wirkung** auf Scanout |

Die Konsole hing bei diesen Versuchen 2× komplett (RSX-Freeze → Notabschaltung mit 3 Pieptönen), alles nur RAM, Neustart stellte her.

---

## 4. Analyse der Anzeigekette (4 Agenten + Hardware)

- **cellVideoOutConfigure** trägt nur `{resolutionId, format, pitch}` — **keine** Breite/Höhe. Der Flip trägt nur die Puffer-ID (per Offset gematcht). → `cellGcmSetDisplayBuffer`-W/H erreichen die Hardware nicht.
- **lv1_gpu_context_attribute** (lv1-Call **225**, Opcodes 0x100 Mode, 0x101 VSync, 0x102 Flip, 0x104 Buffer, 0x108 VBlank) enthält in **keinem** Opcode eine Quellgröße. syscall 674 erreicht dasselbe. Kein `cellGcm`-API, kein RSX-FIFO-Befehl programmiert den Scanout.
- Die Größe sitzt in **RSX-MMIO** (BAR nur dem lv1 zugänglich). RSX = G70/NV47 (pre-G80). Register (nouveau dispnv04-Familie):
  - **image-OUT / FP-Timing:** `FP_HDISPLAY_END 0x680820`, `FP_HTOTAL/HVALID 0x680824/834/838` — gespeist aus Timing-Tabelle `0x13EB60` via lv1-Funktion `0x120ca4`. **Das ist das Ausgaberaster — nicht anfassen.**
  - **FP-Skalierer:** `FP_TG_CONTROL 0x680848` (Bits 8–9 SCALE/CENTER/NATIVE), `FP_DEBUG_0 0x680880`, `FP_DEBUG_1 0x680884`.
  - **image-IN (gesuchte Lesebreite):** PCRTC-Horizontalregister im Bereich `0x600xxx`. Bester Treffer: **PCRTC `0x600820`**, geschrieben von lv1-Code `0x223ca8` (`stwx r29,r3,r9`), Wert aus lv2/dem Mode-Set-Helfer. Head-Stride `0x2000`.
- lv1 adressiert MMIO: Device-Struct-Basis (`[ctx+0x18]`) bzw. TOC-Zeiger + `addis 0x60/0x68` + Offset.
- **Mode-Set-Funktion `0x3755E4`** (valide). Sie übergibt die Geometrie an Helfer `0x378188`/`0x377968`/… — **die liegen in einem verschlüsselten lv1-Segment `0x377000–0x380000`** (Entropie 7,8; auch ein frischer Dump mit laufender App bleibt Rauschen). Der eigentliche 1920-Schreibbefehl ist daher im Dump **nicht lesbar**. (Offen: echt laufzeitgeschützt, oder nur über webMANs Dump-Pfad nicht erreichbar, oder Fehlzuordnung — auf einem Debug-Testkit evtl. lesbar.)

**Schlüssel-Hinweis für eine mögliche Abkürzung:** Die PS3 hat Modi **1600/1440/1280/960 × 1080** (anamorph), bei denen die RSX genau eine **schmalere Quellbreite** liest und auf 1920 hochskaliert. Das image-IN-Register **ist** also programmierbar, und es gibt bereits einen offiziellen Weg, es ≠ 1920 zu setzen. Die Frage ist, ob man es (über eine dieser Mode-IDs oder deren lv1-Pfad) auf **2560** bekommt, statt ein Payload zu bauen.

---

## 5. Verbleibender Weg (bekannt)

Ein **lv1/Kernel-Payload**, das die RSX-Registerbasis zur Laufzeit findet, sich in VBLANK/Flip einklinkt und pro Bild **2560/1440** ins PCRTC-image-in-Register schreibt (+ `FP_TG_CONTROL` NATIVE), um die lv1-Neuableitung zu überschreiben. Details im separaten `LV1-1440P-PAYLOAD-PLAN.md` (Meilensteine M1–M5).

---

## 6. Offene Fragen — hier könnte eine einfachere Lösung liegen

1. **Anamorph rückwärts:** Lässt sich über den vorhandenen Mechanismus der 1600/1440/960×1080-Modi eine Quellbreite 2560 erreichen, ohne eigenes Payload? Wo genau wählt das lv1 die image-in-Breite pro Mode-ID?
2. **FP-Skalierer upscalen:** Wenn man den FP-Skalierer auf SCALE statt NATIVE setzt (`0x680848`), füllt er die 1920×1080-Quelle auf 2560×1440 — kein echtes 1440p, aber Vollbild. Für einen Media-Player evtl. „gut genug" und ohne Per-Frame-Hook?
3. **Ist `0x600820` wirklich die image-in-Breite, und wo die Höhe?** (M1: Register nur lesen und mit 1920/1080 abgleichen.)
4. **Debug-Testkit (DECH):** Ist das Display-Segment dort lesbar / der Pfad offener? Lv1 ist ein anderer Build (Adressen abweichend), die Hardware-Logik aber identisch.
5. **Erreicht die CFW-lv1-Poke überhaupt MMIO-EAs**, oder nur gemappten RAM?

---

## 7. Umgebung / Referenzen

- Test-PS3: CECH-2504 Slim, 4.93 Evilnat D-PEX (DEX), webMAN 1.47.48f MOD, „GOOD RSX". HDMI-Chip: Panasonic MN8647091 (Vergleich SiI9134: max. 225 MHz TMDS / 165 MHz Pixel-In).
- Referenzquellen (abgeglichen): RPCS3 (`sys_rsx.cpp`, `cellGcmSys.cpp`, `cellVideoOut.cpp`), PS3-Linux (`ps3fb.c`, `ps3av.c`, `ps3gpu.h`, `lv1call.h`), FreeBSD ps3, nouveau `dispnv04/nvreg.h`, fail0verflow lv1-Notizen. PSDevWiki (RSX-MMIO-Map) war hinter Cloudflare nicht abrufbar — dort lägen die exakten RSX-spezifischen Offsets.

*Erstellt am 2026-12-05 als Übergabe-Dokument. Die lv1-Timing- und App-seitigen Teile sind reproduziert und gemessen; der image-in-Registerort (`0x600820`) ist die beste, aber nicht hardwareseitig bestätigte Annahme.*
