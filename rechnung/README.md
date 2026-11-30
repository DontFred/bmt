# Rechnung (Excel)

**Verantwortlich:** Bennet · **Issues:** #14–#20

| Datei | Inhalt |
|---|---|
| `wanshou-rechnung.xlsx` | Das eine Rechenmodell nach Anlage 7: Annahmen, alle Wege, Szenarien, Break-even, Sensitivität |
| `export/` | PDF- oder PNG-Exporte der Tabellen für Dossier und Folien |

## Regeln für die Excel-Datei

- Es gibt **nur eine** Arbeitsdatei: `wanshou-rechnung.xlsx`. Bitte keine Kopien wie `_v2` oder `_final`, dafür gibt es Git.
- Excel-Dateien lassen sich in Git **nicht mergen**. Deshalb bearbeitet immer nur **eine Person gleichzeitig** die Datei. Wer sie bearbeitet, sagt vorher in der WhatsApp-Gruppe Bescheid, dann folgen Commit und Push.
- Vor dem Bearbeiten immer `git pull` ausführen.
- Aufbau der Arbeitsmappe:
  - `Annahmen`: alle Eingangswerte aus Anlage 7b, Vermerk „konstruiert“, eigene Annahmen farbig markiert
  - `Übernahme`, `Linien`, `Fahrzeugbatterien`: je Weg Jahr 0–5
  - `Szenarien`: vorsichtig / Basis / ambitioniert, Nebenwirkung 0/5/10 %
  - `Break-even`, `Sensitivität`, `Übersicht`
- Keine fest eingetippten Zahlen in den Rechenblättern. Alles verweist auf das Blatt `Annahmen`.
