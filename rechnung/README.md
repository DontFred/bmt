# Rechnung (Excel)

**Verantwortlich:** Bennet · **Issues:** #14–#20, #48

| Datei | Inhalt |
|---|---|
| `wanshou-rechnung.xlsx` | Grundmodell nach Anlage 7 für die drei Wege und Jahre 0–5 (siehe PR #35) |
| `auswertung-20-48.xlsx` | Darauf aufbauende Auswertung für #20 und #48, einschließlich Zehnjahresszenarien |
| `auswertung-issue-20-48.md` | Ergebnis, Annahmen und Grenzen der Auswertung |
| `export/` | PDF- oder PNG-Exporte der Tabellen für Dossier und Folien |

## Regeln für die Excel-Dateien

- Es gibt zwei Arbeitsmappen mit getrennten Aufgaben: das Grundmodell `wanshou-rechnung.xlsx` und die Auswertung `auswertung-20-48.xlsx`. Die Auswertung übernimmt Werte aus dem Grundmodell, ist aber nicht live damit verknüpft; bei Modelländerungen müssen die Eingaben abgeglichen werden. Bitte keine Versionskopien wie `_v2` oder `_final`; dafür gibt es Git.
- Excel-Dateien lassen sich in Git **nicht mergen**. Deshalb bearbeitet immer nur **eine Person gleichzeitig** dieselbe Datei. Wer sie bearbeitet, sagt vorher in der WhatsApp-Gruppe Bescheid, dann folgen Commit und Push.
- Vor dem Bearbeiten immer `git pull` ausführen.
- Vorgesehener Aufbau des Grundmodells:
  - `Annahmen`: alle Eingangswerte aus Anlage 7b, Vermerk „konstruiert“, eigene Annahmen farbig markiert
  - `Übernahme`, `Linien`, `Fahrzeugbatterien`: je Weg Jahr 0–5
  - `Szenarien`: vorsichtig / Basis / ambitioniert, Nebenwirkung 0/5/10 %
  - `Break-even`, `Sensitivität`, `Übersicht`
- Im Grundmodell stammen Eingangswerte aus dem Blatt `Annahmen`. Die separate Auswertung dokumentiert ihre übernommenen Eingaben und Quellen im eigenen Eingabeblatt.

