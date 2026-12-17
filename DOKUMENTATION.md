# Take Marker – Dokumentation

Take Marker ist eine Web-App fürs iPhone. Am Set drückst du einen von drei Buttons, und die App speichert den Moment auf die Millisekunde genau zusammen mit deiner Bewertung. Nach dem Dreh exportierst du die Marker für Premiere Pro oder als Liste.

**Adresse:** https://lordascona.github.io/take-maker/
**Code:** https://github.com/lordascona/take-maker

---

## 1. Installation auf dem iPhone

1. Die Adresse oben in **Safari** öffnen (nicht in Chrome, sonst klappt „Zum Home-Bildschirm“ nicht richtig).
2. Teilen-Symbol › **„Zum Home-Bildschirm“** › Hinzufügen.
3. Die App einmal vom Homescreen starten, solange Internet da ist. Danach läuft sie auch ohne Netz.

Updates: Wenn eine neue Version online ist, lädt die App sie im Hintergrund. Sichtbar wird sie beim **übernächsten** Start. Wer es eilig hat, öffnet die App zweimal hintereinander (mit Netz).

---

## 2. Bedienung

### Sessions
Eine Session ist ein Drehtag, eine Szene oder ein Block, den du getrennt exportieren willst.

| Einstellung | Bedeutung |
|---|---|
| **Name** | Frei wählbar, z. B. „Dreh 17.12. – Szene 4“. Wird zum Dateinamen beim Export. |
| **Framerate** | 23.976, 24, 25, 29.97, 30, 50, 59.94 oder 60 fps. Muss zur Kamera passen. |
| **Timecode-Basis** | **Uhrzeit**: Die Kamera nimmt mit Time-of-Day-Timecode auf (TC = Uhrzeit). **Laufzeit**: Die Zeit zählt ab dem Moment, in dem du „⟲ Laufzeit auf 0“ drückst. |

Auf der Startseite hat jede Session zwei Buttons:
- **⤴︎ Exportieren** öffnet direkt das Export-Menü, ohne die Session zu öffnen. Bei Sessions ohne Marker ist der Button ausgegraut.
- **🗑 Löschen** löscht die Session nach einer Sicherheitsabfrage. Gelöschte Marker lassen sich nicht wiederherstellen, also vorher exportieren.

Einstellungen lassen sich später über **⚙︎ Einstellungen** in der Session ändern. Dort kann die Session ebenfalls gelöscht werden.

### Markieren
| Button | Bewertung | Export-Name |
|---|---|---|
| 👍 grün | gut | `GUT #n` |
| 🆗 gelb | ok / mittel | `OK #n` |
| 👎 rot | schlecht | `SCHLECHT #n` |

- Der Zeitpunkt wird beim **ersten Berühren** gespeichert, nicht beim Loslassen.
- Rückmeldung: kurzer Farbblitz, Vibration (ab iOS 18) und eine Einblendung mit „Rückgängig“ für ca. 3 Sekunden.
- Während eine Session offen ist, bleibt der Bildschirm an (sofern iOS das zulässt).

### Laufzeit auf 0
„⟲ Laufzeit auf 0“ setzt den Nullpunkt der Laufzeit auf jetzt, z. B. beim Kamerastart oder an der Klappe. Die Uhrzeiten vorhandener Marker bleiben gleich, nur ihre Laufzeit wird neu berechnet. Marker, die vor dem Nullpunkt liegen, bekommen eine negative Laufzeit.

### Marker bearbeiten
Marker in der Liste antippen. Dort kannst du
- die Bewertung ändern (👍 / 🆗 / 👎),
- eine Notiz hinzufügen (max. 500 Zeichen),
- den Marker löschen.

Die Nummern (#1, #2 …) richten sich immer nach der zeitlichen Reihenfolge.

---

## 3. Export

Über **Export** oben rechts in der Session oder über **⤴︎ Exportieren** auf der Startseite. Die Dateien gehen über das iOS-Teilen-Menü raus (AirDrop, Mail, Dateien, Nachrichten …).

| Datei | Inhalt | Wofür |
|---|---|---|
| `<Session>_Premiere-Marker.xml` | Sequenz mit allen Markern (Final-Cut-7-XML / xmeml v4) | Import in Premiere Pro |
| `<Session>_Marker.txt` | Lesbare Liste mit Kopfdaten | Weiterschicken, Ausdrucken |
| `<Session>_Marker.csv` | Tabelle, Trennzeichen `;`, UTF-8 | Excel, Numbers |

### Premiere Pro
1. XML-Datei auf den Rechner bringen.
2. **Datei › Importieren** → XML wählen. Es entsteht eine Sequenz „Marker – <Session>“.
3. Jeder Marker heißt `GUT #n`, `OK #n` oder `SCHLECHT #n`. Im Kommentar stehen Notiz, Uhrzeit und Laufzeit.
4. Marker lassen sich im Marker-Fenster auswählen und per Kopieren/Einfügen in andere Sequenzen übernehmen.

Wo die Sequenz beginnt:
- **Basis Uhrzeit:** an der vollen Minute vor dem ersten Marker (z. B. 14:32:00:00). Clips mit Time-of-Day-Timecode lassen sich danach ausrichten.
- **Basis Laufzeit:** bei 00:00:00:00, also dem Moment von „⟲ Laufzeit auf 0“.

### Spalten in TXT und CSV
| Spalte | Beispiel | Erklärung |
|---|---|---|
| Nr | 3 | Laufende Nummer, zeitlich sortiert |
| Bewertung | gut / ok / schlecht | |
| Uhrzeit | 14:32:07.418 | Uhrzeit des iPhones mit Millisekunden |
| Laufzeit | 00:12:45.302 | Zeit seit „Laufzeit auf 0“ |
| Timecode | 14:32:07:10 | Timecode nach Framerate und Basis der Session |
| Framerate | 25 | Nur in der CSV |
| Notiz | Take 3, Fokus weich | |

---

## 4. Datenspeicherung

- Alle Daten liegen **nur auf dem iPhone**, im lokalen Speicher von Safari. Es gibt keinen Server, keine Cloud und keinen Account.
- Jede Änderung wird sofort gespeichert. Schließen der App oder ein Neustart des iPhones sind kein Problem.
- **Risiko:** Werden in den iPhone-Einstellungen die Safari-Websitedaten gelöscht, sind die Marker weg. Deshalb nach jedem Drehtag exportieren.
- Die Daten sind an das Gerät gebunden. Auf einem zweiten iPhone fängt die App leer an.

### Datenformat (technisch)
Gespeichert unter dem Schlüssel `takemarker.v1` als JSON:

```json
{
  "activeId": "id der zuletzt offenen Session oder null",
  "sessions": [
    {
      "id": "zufällige ID",
      "name": "Dreh 17.12. – Szene 4",
      "fps": "25",
      "tcBase": "tod",
      "createdAt": 1797000000000,
      "t0": 1797000000123.4,
      "markers": [
        { "id": "zufällige ID", "t": 1797000012345.6, "r": 1, "note": "Take 3" }
      ]
    }
  ]
}
```

| Feld | Bedeutung |
|---|---|
| `fps` | Framerate als Text (`"23.976"`, `"25"`, `"29.97"` …) |
| `tcBase` | `"tod"` = Uhrzeit, `"run"` = Laufzeit |
| `createdAt` | Zeitpunkt der Erstellung (Unix-Zeit in ms) |
| `t0` | Nullpunkt der Laufzeit (Unix-Zeit in ms, mit Nachkommastellen) |
| `t` | Zeitpunkt des Markers (Unix-Zeit in ms, mit Nachkommastellen) |
| `r` | Bewertung: `1` = gut, `0` = ok, `-1` = schlecht |
| `note` | Notiz, leer wenn keine |

---

## 5. Genauigkeit und Grenzen

- **Uhrzeit:** Die App nimmt die Uhr des iPhones. In den iPhone-Einstellungen „Datum & Uhrzeit › Automatisch einstellen“ anlassen. Weicht die Kamera-Uhr ab, die Kamera vorher auf die Uhrzeit stellen oder den Versatz notieren.
- **Millisekunden:** gespeichert wird der Zeitpunkt der Berührung, den iOS meldet. Die Reaktionszeit des Menschen bleibt natürlich drin.
- **29.97 / 59.94 fps** werden als Non-Drop-Frame exportiert. Bei Kameras mit Drop-Frame-Timecode kann der Marker über längere Zeit um einige Frames abweichen.
- **Vibration** funktioniert erst ab iOS 18.
- **Premiere-Import:** Marker-Farben werden nicht übertragen, die Bewertung steht im Namen.

---

## 6. Technik

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette App (HTML, CSS, JavaScript in einer Datei, keine externen Bibliotheken) |
| `sw.js` | Service Worker, speichert die App für den Offline-Betrieb |
| `manifest.webmanifest` | Name, Farben und Icon für „Zum Home-Bildschirm“ |
| `icon-180.png`, `icon-512.png` | App-Icons |
| `.nojekyll` | Sorgt dafür, dass GitHub Pages die Dateien unverändert ausliefert |

**Hosting:** GitHub Pages, Branch `main`, Ordner `/`. Jeder Push auf `main` geht nach ca. einer Minute online.

**Bei Änderungen am Code** in `sw.js` die Versionsnummer in `CACHE` hochzählen (z. B. `takemarker-v4` → `takemarker-v5`), damit die iPhones die neue Version laden.

---

## 7. Änderungsprotokoll

| Datum | Änderung |
|---|---|
| 01.12.2026 | Erste Version: 👍/👎, Sessions, Notizen, Export als Premiere-XML, TXT und CSV, offline-fähig |
| 17.12.2026 | Mittlere Wertung 🆗 OK (gelb) ergänzt, in App und allen Exporten |
| 17.12.2026 | Sessions lassen sich direkt auf der Startseite exportieren und löschen |
| 17.12.2026 | Emoji der mittleren Wertung von 👌 auf 🆗 geändert |
