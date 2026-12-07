# Betrachtungshorizont und Sensitivität

**Issue:** [#19](https://github.com/DontFred/bmt/issues/19)  
**Stand:** 7. Dezember 2026

## Zeitraum und Mittel aus dem Batteriegeschäft

Die folgenden Rechnungen betrachten **Jahr 0 bis Jahr 5**; die jährlichen Betriebswerte beziehen sich auf Jahre 1–5. Fünf Jahre entsprechen dem vorgegebenen Planungshorizont und vermeiden eine zusätzliche Fortschreibung, für die keine vollständige Planung vorliegt. Langfristige Wirkungen und strategische Optionen bleiben damit außerhalb der Rechnung. Eine längere Betrachtung müsste insbesondere die Hinweise aus Anlage 7c Nr. 3 und 5 beachten: operativen Überschuss aus Jahr 5 fortschreiben, die 340 Mio. Yuan Schulden am Ende berücksichtigen und bei den Linien Preisverfall sowie mögliche Ersatzinvestitionen offenlegen. [Rusn26, Anlage 7a–7c] (konstruiert)

Zusätzliche Zuflüsse aus dem bestehenden Batteriegeschäft sind im zugrunde liegenden Modell **nicht** eingerechnet. Der im Fall genannte Höchstwert von 285 Mio. Yuan pro Jahr ist kein frei verfügbarer Überschuss: benötigte Erhaltungsinvestitionen und Mindestliquidität sind offen. Die Nebenwirkung auf das Batteriegeschäft wird beim Übernahmeweg separat als Verlust an Deckungsbeitrag berücksichtigt. [Rusn26, Anlage 7c]

## Einfache Sensitivitätsanalyse

Verglichen wird jeweils die Veränderung des **kumulierten Zahlungsstroms am Ende von Jahr 5** gegenüber dem jeweiligen Basisweg, in Mio. Yuan. Jede Zeile verändert nur eine Annahme; die Werte sind keine Wahrscheinlichkeiten und sagen nicht automatisch etwas über den höchsten zwischenzeitlichen Mittelbedarf aus. Das Modell aus #35 und die Auswertungen #36/#37 bilden die Grundlage. Die Varianten zu Absatz und Deckungsbeitrag sind eigene Rechenannahmen.

| Weg | Veränderung gegenüber Basis | Änderung bis Ende Jahr 5 | Berechnung / Abgrenzung |
|---|---|---:|---|
| Übernahme | Nebenwirkung 5 % statt 0 % | −206,00 | 2.060 × 40 % × 5 % × 5 Jahre |
| Übernahme | Nebenwirkung 10 % statt 0 % | −412,00 | 2.060 × 40 % × 10 % × 5 Jahre |
| Übernahme | 340 Bankschulden in Jahr 1 zurückzahlen | −340,00 | Einmaliger Zahlungsabfluss; Zinsen bleiben annahmegemäß in den Fixkosten |
| Übernahme | Absatz eigenes Modell in Jahren 3–5 jeweils 10 % niedriger | −106,40 | (18.000 + 45.000 + 70.000) × 10 % × 8.000 Yuan; übrige Kosten unverändert |
| Übernahme | DB je eigenem Fahrzeug um 1.000 Yuan niedriger | −133,00 | 133.000 Fahrzeuge × 1.000 Yuan; Mengen und übrige Kosten unverändert |
| Fahrzeugbatterien | DB-Quote 20 % statt 25 % | −15,00 | 5 Prozentpunkte × Umsatz von insgesamt 300 Mio. Yuan in Jahren 3–5 |

Beim Vergleich der **hier gewählten Änderungen** hat die Nebenwirkung von 10 % statt 0 % mit −412 Mio. Yuan die größte Wirkung auf den kumulierten Zahlungsstrom in Jahr 5. Das ist keine allgemeine Rangfolge aller Risiken: Das Ergebnis hängt von den gewählten Änderungsgrößen und der Kennzahl ab. Im Bankfall liegt der größte Finanzierungsbedarf bereits in Jahr 3, nicht erst am Ende des Betrachtungszeitraums; siehe #36.

Bei einer früheren Schuldentilgung ist die Behandlung der jährlichen Zinsen von 18 Mio. Yuan eine offene Annahme. Der Basisvergleich lässt sie unverändert in den Fixkosten. Würden die Zinsen bereits ab Jahr 1 entfallen, erhöhte das den kumulierten Zahlungsstrom bis Ende Jahr 5 um 90 Mio. Yuan gegenüber dieser Annahme. Anlage 7c klärt nicht, ob dies zutrifft.

## Noch abzustimmen

- Die drei Wege und etwaige Kombinationen sind in #11 im Team festzulegen. Für veränderte Wege müssen Zusatzannahmen gesondert ausgewiesen und neu gerechnet werden.
- Varianten und Rechenwege, insbesondere Absatz- und DB-Änderungen, vor Verwendung im Dossier am endgültigen Modellstand und anhand von Anlage 7 prüfen. Die Sensitivitätswerte sind eigenständig abgeleitet und noch nicht unabhängig gegengeprüft.
- Fundstellen und gegebenenfalls Register-IDs vor der Übernahme ins Dossier mit `nachweise/claim-evidence-register.md` abgleichen; die Startbefüllung enthält noch nicht alle Aussagen aus dem Finanzstrang.

**Quellen:** [Rusn26, Anlage 7a–7c] und `rechnung/wanshou-rechnung.xlsx`, Stand #35; Grundrechnungen #36 und #37. Alle Beträge in Mio. Yuan, soweit nicht anders angegeben.
