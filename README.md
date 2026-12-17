# Take Marker – Timestamps am Set markieren

Web-App für iPhone: **https://lordascona.github.io/take-maker/** in Safari öffnen → Teilen → „Zum Home-Bildschirm“. Läuft danach offline wie eine App.

## Bedienung
1. **＋ Neue Session** → Name, Framerate, Timecode-Basis wählen → *Starten*.
2. **👍 GUT / 👌 OK / 👎 SCHLECHT** drücken → Uhrzeit + Laufzeit werden beim ersten Berühren auf die Millisekunde gespeichert.
3. **⟲ Laufzeit auf 0** beim Kamerastart / an der Klappe drücken (setzt den Nullpunkt der Laufzeit).
4. Marker antippen → Notiz, Bewertung ändern, löschen. Fehldruck: direkt „Rückgängig“.
5. **Export** → Premiere-XML, Textliste (.txt), Tabelle (.csv) – per AirDrop, Mail, Dateien …

## Premiere Pro
*Datei › Importieren* → XML wählen → Es entsteht eine Sequenz „Marker – <Session>“ mit allen Markern
(Name `GUT #n` / `OK #n` / `SCHLECHT #n`, Notiz + Uhrzeit + Laufzeit im Kommentar).
- Basis **Uhrzeit**: Sequenz-Start = volle Minute vor dem ersten Marker; Marker sitzen auf Time-of-Day-Timecode.
- Basis **Laufzeit**: Sequenz-Start 00:00:00:00 = Moment von ⟲.

## Hinweise
- Genauigkeit hängt an der iPhone-Uhr (automatische Zeit aktiviert lassen). Kamera-TC ggf. vorher mit der Uhrzeit abgleichen.
- 29.97/59.94 wird als Non-Drop-Frame exportiert.
- Daten liegen lokal auf dem iPhone. Safari-Websitedaten löschen = Marker weg → nach dem Dreh exportieren.
- Vibration: iOS 18+.

Ausführliche Anleitung, Exportformate und Datenformat: siehe [DOKUMENTATION.md](DOKUMENTATION.md).
