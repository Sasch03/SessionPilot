# SessionPilot

**Stay on time. Stay on track.**

Plane den Ablauf deiner Schulung, behalte währenddessen die Zeit im Blick und sieh danach, wie gut dein Zeitplan gepasst hat.

**[SessionPilot im Browser öffnen](https://sasch03.github.io/SessionPilot/)** · [Anleitung](#deine-erste-schulung) · [Offline-Nutzung](#offline-nutzen-und-daten-sichern) · [English](#quick-start)

![Schulungsübersicht mit farbigen Markierungen und geöffnetem Zeitplan](docs/sessionpilot.png)

## Deine erste Schulung

### 1. Zeitplan anlegen

Wähle **Neue Schulung** und gib einen Namen ein, zum Beispiel „Einführung für neue Mitarbeitende“. Für eine Schulung von anderthalb Stunden trägst du **1 Stunde** und **30 Minuten** ein. Bei **Farbe** kannst du ihr eine Markierung zuweisen. Sie erscheint in der Übersicht, neben dem Schulungsnamen im Live-Modus und in der Auswertung.

Mit **+ Eintrag** fügst du Programmpunkte hinzu. Die Zeiten zählen ab dem Start der Schulung. Beginnt sie um 9:00 Uhr, steht Minute 10 für 9:10 Uhr.

| Typ | Bezeichnung | Start | Ende |
| --- | --- | ---: | ---: |
| Meilenstein | Begrüßung abgeschlossen | 10 Min. | |
| Kapitelwechsel | Praxisbeispiel | 25 Min. | |
| Pause | Kaffeepause | 45 Min. | 55 Min. |
| Fragenzeit | Offene Fragen | 75 Min. | 90 Min. |

Wähle **Speichern**. Deine Schulung erscheint links unter **Meine Schulungen**. Um sie später umzufärben, öffne sie dort, ändere **Farbe** und speichere erneut.

> **Tipp zum Ausprobieren:** Beim ersten Öffnen findest du eine Beispielschulung mit fertigem Zeitplan.

### 2. Während der Schulung den Überblick behalten

Wähle **Zum Live-Modus →** und klicke zum tatsächlichen Beginn auf **Schulung starten**. Der Timer zeigt dir, wie viel Zeit vergangen ist und wie viel noch bleibt. Auf dem Zeitstrahl zeigt die **blaue Nadel** deine aktuelle Position.

Mit **Erreicht** hältst du fest, wann du einen Programmpunkt tatsächlich erreicht hast. Die **verbleibende Zeit** zeigt den Status des letzten bestätigten Programmpunkts in Blau (**Voraus**), Grün (**Im Plan**) oder Bernstein (**Hinterher**). Ist die Gesamtdauer abgelaufen, wechselt die Anzeige auf Rot und zählt die überschrittene Zeit. In der Ansicht **Kompakt** steht ein kleiner Zeitstrahl direkt unter dem Timer.

### 3. Danach auswerten

Wähle **Schulung beenden**. In der **Auswertung** siehst du die geplante und die tatsächliche Dauer sowie den Vergleich für bestätigte Programmpunkte. Über **Drucken / PDF** kannst du den Bericht als PDF sichern. **CSV exportieren** erstellt eine Datei für Excel oder ein anderes Tabellenprogramm.

## Offline nutzen und Daten sichern

- **Ohne Internet nutzen.** Lade [SessionPilot.html](SessionPilot.html) aus dem Repository herunter und öffne die Datei per Doppelklick im Browser. Eine Installation ist nicht nötig.
- **Schulungen mitnehmen.** Klicke in der Übersicht auf **Alle exportieren** und bewahre die heruntergeladene Datei auf. Mit **Importieren** kannst du sie in einem anderen Browser oder auf einem anderen Gerät öffnen. Die Farben werden mitgespeichert.
- **Auswertungen aufbewahren.** Sichere einzelne Berichte als PDF oder CSV. Unter **Verlauf exportieren (JSON)** kannst du zusätzlich den gesamten Auswertungsverlauf als Datei herunterladen.

SessionPilot speichert deine Daten im Browser, in dem du die App nutzt. Wenn du zwischen der Online- und Offline-Version wechselst, übertrage deine Schulungen über **Exportieren** und **Importieren**.

## Quick start

1. **Plan.** Choose **New session**, enter a name and a duration in hours and minutes, and pick a color for the session list. Add schedule entries using minutes from the start, then save.
2. **Run.** Open **Live view** and choose **Start session**. Use **Reached** to record when you actually get to a scheduled entry.
3. **Review.** Choose **End session** to compare planned and actual timings. Save the report as a PDF or export it to CSV for a spreadsheet.

For offline use, download [SessionPilot.html](SessionPilot.html) and open it in your browser. Use **Export all** and **Import** to move your session plans to another browser or device.

## Lizenz · License

[MIT](LICENSE)
