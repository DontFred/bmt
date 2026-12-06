# Grundrechnung: Übernahme von Beiyuan

**Issue:** [#15 – Grundrechnung Übernahme Beiyuan](https://github.com/DontFred/bmt/issues/15)  
**Stand:** 6. Dezember 2026  

## Grundlage und Abgrenzung

Ausgewertet wird das **Basisszenario** des Rechenmodells `wanshou-rechnung.xlsx`, Blatt „Fahrzeugbau“, für die Jahre 0 bis 5. Alle Geldbeträge sind in **Mio. Yuan**, gerundet auf zwei Nachkommastellen; Rundungsdifferenzen sind möglich. Die Finanzabteilungswerte aus Anlage 7 sind **konstruiert**. Der Modellstand liegt in [PR #35](https://github.com/DontFred/bmt/pull/35); die Rechnung und ihre Quellen sind vor Verwendung im Dossier fachlich gegenzuprüfen.

Das Modell berücksichtigt unter anderem den Kaufpreis von 235 in Jahr 0, den jährlichen Rückgang des Kolibri-Deckungsbeitrags um 10 % ab Jahr 2 und die Zinsen von 18 innerhalb der Fixkosten des Bestandswerks. Es rechnet vor Steuern, ohne Abzinsung, ohne zusätzliche Zuflüsse aus dem bestehenden Batteriegeschäft und ohne Minderheitenabzug für Beiyuan. Eine sofortige Rückzahlung der Beiyuan-Bankschulden oder ein Zuschuss ist im Basisstand nicht angesetzt. Strategische Werte und Entwicklungen nach Jahr 5 sind nicht enthalten. [Rusn26, Anlage 7a–7c; Modell „Fahrzeugbau“]

Die Nebenwirkung ist ein **Szenario**, keine Prognose eines tatsächlichen Kundenverlusts. Im Modell wird sie pro Jahr als 2.060 × 40 % × Nebenwirkungsquote berechnet. Sie vermindert den operativen Überschuss und damit sowohl Zahlungsstrom als auch buchhalterisches Ergebnis. Die Szenarien unterstellen einen gleichbleibenden jährlichen Effekt in den Jahren 1–5.

## Zahlungsströme und kumulierter Zahlungsstrom

Die Tabelle zeigt jeweils den jährlichen Zahlungsstrom; in Klammern steht der kumulierte Zahlungsstrom einschließlich Jahr 0. Die 5-%- und 10-%-Jahreswerte wurden aus dem 0-%-Basisstand des Modells abgeleitet: pro Jahr werden 41,20 beziehungsweise 82,40 abgezogen. Sie sind zusätzlich im Modell über die Schalter zu überprüfen.

| Jahr | 0 % Nebenwirkung | 5 % Nebenwirkung | 10 % Nebenwirkung |
|---|---:|---:|---:|
| 0 | −235,00 (−235,00) | −235,00 (−235,00) | −235,00 (−235,00) |
| 1 | −351,00 (−586,00) | −392,20 (−627,20) | −433,40 (−668,40) |
| 2 | −365,20 (−951,20) | −406,40 (−1.033,60) | −447,60 (−1.116,00) |
| 3 | −151,00 (−1.102,20) | −192,20 (−1.225,80) | −233,40 (−1.349,40) |
| 4 | 166,49 (−935,71) | 125,29 (−1.100,51) | 84,09 (−1.265,31) |
| 5 | 360,49 (−575,22) | 319,29 (−781,22) | 278,09 (−987,22) |

## Zusammenfassung nach Nebenwirkung

| Kennzahl | 0 % | 5 % | 10 % |
|---|---:|---:|---:|
| Jährliche Nebenwirkung im Batteriegeschäft, Jahre 1–5 | 0,00 | 41,20 | 82,40 |
| Höchster Mittelbedarf einschließlich Jahr 0 | 1.102,20 | 1.225,80 | 1.349,40 |
| Liquide Mittel Ende 2002 als Vergleich | 1.120,00 | 1.120,00 | 1.120,00 |
| Rechnerischer Puffer / Fehlbetrag am Punkt des höchsten Mittelbedarfs | +17,80 | −105,80 | −229,40 |
| Kumulierter Zahlungsstrom Ende Jahr 5 | −575,22 | −781,22 | −987,22 |
| Kumuliertes buchhalterisches Ergebnis Jahre 1–5 | −57,22 | −263,22 | −469,22 |

Die buchhalterischen Ergebnisse für 5 % und 10 % sind aus dem 0-%-Ergebnis abgeleitet, indem fünfmal die jeweilige jährliche Nebenwirkung abgezogen wurde. Der höchste Mittelbedarf ist der größte kumulierte Finanzierungsbedarf im Betrachtungszeitraum; in allen drei dargestellten Fällen liegt er in Jahr 3.

## Kurze Interpretation

- **Finanzierung:** Schon ohne Nebenwirkung beträgt der rechnerische Puffer gegenüber 1.120 Mio. Yuan nur 17,80. Bei 5 % beziehungsweise 10 % ergibt sich unter den Modellannahmen ein rechnerischer Fehlbetrag von 105,80 beziehungsweise 229,40. Das ist ein Vergleich mit dem Bestand an liquiden Mitteln, keine vollständige Liquiditätsplanung für den laufenden Geschäftsbetrieb.
- **Zeitpunkt und Rückfluss:** Der jährliche Zahlungsstrom ist im Basisfall ab Jahr 4 positiv. Ende Jahr 5 bleibt der kumulierte Zahlungsstrom einschließlich Kaufpreis in allen drei Nebenwirkungsfällen negativ. Ein positiver jährlicher Zahlungsstrom bedeutet daher noch keine vollständige Rückgewinnung der eingesetzten Mittel.
- **Buchhalterisches Ergebnis:** Über die fünf Betriebsjahre ist es in allen drei Fällen negativ. Es unterscheidet sich vom kumulierten Zahlungsstrom: Der Kaufpreis wird in Jahr 0 als Auszahlung berücksichtigt, aber nicht pauschal als Aufwand des Fünfjahresergebnisses. Investitionsauszahlungen und Abschreibungen wirken zudem zu unterschiedlichen Zeitpunkten.
- **Strategische Wirkung:** Eine mögliche Fahrzeugkompetenz, Genehmigung oder spätere Option auf Elektrofahrzeuge ist hier nicht bewertet. Ob solche Vorteile den Mittelbedarf und die Risiken rechtfertigen, muss die Gruppe zusammen mit den anderen Wegen beurteilen; ein negativer Fünfjahreswert beantwortet diese strategische Frage allein nicht.

## Für die Gegenprüfung

1. Rechenregeln und Eingaben inklusive Fixkosten, Zinsen, Abschreibungen und Nebenwirkung gegen Anlage 7a–7c und die Formeln im Modell prüfen; insbesondere den 5-%-Kontrollwert von 41,20 pro Jahr.
2. Im Blatt „Annahmen“ das Basisszenario sowie nacheinander 0 %, 5 % und 10 % auswählen und kontrollieren, ob Jahreswerte und Ergebnisse im Blatt „Fahrzeugbau“ mit den Tabellen übereinstimmen.
3. Die geplanten Fahrzeugmengen der Jahre 4 und 5 mit der im Fall vorgesehenen Kapazität **nach Ausbau** abgleichen. Die alte Kapazität von 45.000 allein belegt nicht, welche Mengen nach dem Ausbau möglich sind.
4. Festhalten, welche zusätzlichen Mittel oder Mindestliquidität Wanshou für das bestehende Geschäft benötigt. Der ausgewiesene rechnerische Puffer ist dafür kein Nachweis.

**Quellen:** [Rusn26, Anlage 7a–7c] und `rechnung/wanshou-rechnung.xlsx`, Blätter „Annahmen“, „Ausgangslage“ und „Fahrzeugbau“, Stand PR #35. Die Zahlen wurden aus dem gespeicherten Modellstand und dessen Formeln abgeleitet; eine vollständige unabhängige Prüfung gegen die Anlagen ist noch offen.
