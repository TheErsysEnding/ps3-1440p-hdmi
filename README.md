# PS3 → echtes 2560×1440 über HDMI

**Geschafft:** Eine PS3 Slim (CECH-2504, Evilnat 4.93 D-PEX) gibt über HDMI ein echtes **2560×1440-Signal bei 29,97 Hz** aus. Erreicht wurde das mit einem RAM-Patch der lv1-Timing-Tabelle. Gemessen mit einer Elgato HD60 S+ (OBS meldet 2560×1440 @ 29,970 fps).

**Noch offen:** Die RSX liest weiterhin nur ein **1920×1080-Fenster** aus dem Framebuffer. Das Bild sitzt deshalb mit schwarzen Rändern im 1440p-Raster, obwohl die App schon voll in 2560×1440 rendert. Das lv1 setzt diese Lesebreite bei jedem Bildwechsel neu auf 1920, deshalb hält kein RAM-Poke.

## Dokumente

| Datei | Inhalt |
|---|---|
| [PS3-1440P-FINDINGS.md](PS3-1440P-FINDINGS.md) | Was funktioniert (Timing-Patch mit allen Adressen und Werten), was getestet und ausgeschlossen wurde, Analyse der Anzeigekette, offene Fragen |
| [LV1-1440P-PAYLOAD-PLAN.md](LV1-1440P-PAYLOAD-PLAN.md) | Fahrplan für ein lv1-/Kernel-Payload, das die Lesebreite pro Bild auf 2560×1440 setzt (Meilensteine M1–M5) |

## Nicht enthalten

Die Flash-, RAM- und lv1-Dumps, `dev_flash*`, `eid_root_key` und `metldr` bleiben lokal. Sie enthalten konsolenspezifische Daten (IDPS, EID) und Sony-Firmware.

## Vorsicht

Alle Patches nur im RAM. Bei den Versuchen hing die Konsole zweimal komplett (RSX-Freeze, Notabschaltung mit 3 Pieptönen); ein Neustart hat jedes Mal alles wiederhergestellt. **Niemals lv1 flashen.**
