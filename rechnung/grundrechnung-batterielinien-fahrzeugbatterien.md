# Grundrechnung: Batterielinien und Fahrzeugbatterien

**Issue:** [#16 – Grundrechnung der übrigen Wege](https://github.com/DontFred/bmt/issues/16)  
**Stand:** 6. Dezember 2026  

## Grundlage und Abgrenzung

Die Auswertung verwendet das gespeicherte **Basisszenario** des Modells `wanshou-rechnung.xlsx`, Stand [PR #35](https://github.com/DontFred/bmt/pull/35), Blätter „Batterielinien“ und „Fahrzeugbatterien“. Betrachtet werden Jahr 0 bis Jahr 5. Alle Geldbeträge sind in **Mio. Yuan** und auf zwei Nachkommastellen gerundet; Rundungsdifferenzen sind möglich. Die Finanzabteilungswerte aus Anlage 7 sind **konstruiert**.

Es handelt sich um zwei getrennte Wege. Eine Kombination wird hier nicht unterstellt; ob Wege verändert oder kombiniert werden, ist gemeinsam in [#11](https://github.com/DontFred/bmt/issues/11) festzulegen. Das Modell rechnet vor Steuern, ohne Abzinsung und ohne zusätzliche Zuflüsse aus dem bestehenden Batteriegeschäft. Die Ergebnisse sind anhand von Anlage 7a–7c und der Formeln zu prüfen. [Rusn26, Anlage 7a–7c; Rechenmodell]

## 1. Zusätzliche Li-Ion-Batterielinien

### Annahmen im Basisfall

- Auslastung: **85 %**. Der Umsatz bei voller Auslastung im ersten Jahr beträgt 400; der Preis sinkt jährlich um **10 %**.
- Deckungsbeitragsquote: **35 %**; jährliche Fixkosten: 30.
- Investition in neue Linien: **235 in Jahr 0**; Nachrüstung: **40 in Jahr 3**. Qualifizierungskosten: 10 in Jahr 1 und 5 in Jahr 2.
- Abschreibungen laut Modell: 47 pro Jahr für die Linien, ab Jahr 3 insgesamt 55 einschließlich Nachrüstung. [Rusn26, Anlage 7b–7c; Modell „Batterielinien“]

### Rechnung

| Kennzahl | Jahr 0 | Jahr 1 | Jahr 2 | Jahr 3 | Jahr 4 | Jahr 5 |
|---|---:|---:|---:|---:|---:|---:|
| Umsatz | – | 340,00 | 306,00 | 275,40 | 247,86 | 223,07 |
| Deckungsbeitrag | – | 119,00 | 107,10 | 96,39 | 86,75 | 78,08 |
| Operativer Überschuss | – | 89,00 | 77,10 | 66,39 | 56,75 | 48,08 |
| Zahlungsstrom | −235,00 | 79,00 | 72,10 | 26,39 | 56,75 | 48,08 |
| Kumulierter Zahlungsstrom inkl. Jahr 0 | −235,00 | −156,00 | −83,90 | −57,51 | −0,76 | 47,32 |
| Buchhalterisches Ergebnis | – | 32,00 | 25,10 | 11,39 | 1,75 | −6,92 |

**Höchster Mittelbedarf:** 235,00 in Jahr 0.  
**Kumulierter Zahlungsstrom Ende Jahr 5:** +47,32.  
**Kumuliertes buchhalterisches Ergebnis Jahre 1–5:** +63,32.

### Interpretation

Die Zahlungsströme sind in jedem der fünf Betriebsjahre positiv; im Modell wird der kumulierte Zahlungsstrom erst in **Jahr 5** positiv. Der operative Überschuss sinkt trotz gleichbleibender Auslastung infolge der angenommenen Preisrückgänge. Das buchhalterische Jahresergebnis ist im fünften Jahr negativ, obwohl der Zahlungsstrom positiv bleibt: Abschreibungen und Investitionszahlungen wirken zu unterschiedlichen Zeitpunkten. Die Ergebnisse nach Jahr 5 und gegebenenfalls nötige Ersatzinvestitionen sind hier nicht bewertet.

## 2. Fahrzeugbatterien als Zulieferer

### Annahmen im Basisfall

- Entwicklung: **35 in Jahr 1, 35 in Jahr 2 und 20 in Jahr 3**; Investition in die Pilotanlage: **70 in Jahr 3**.
- Ein Abnehmer ist im Basisweg vorgesehen. Absatz im Modell: 1.500 Systeme in Jahr 3, 4.500 in Jahr 4 und 9.000 in Jahr 5; Preis je System 20.000 Yuan.
- Deckungsbeitragsquote: **25 %**; Fixkosten ab Jahr 3: 15 pro Jahr. Erprobungskosten: 5 in Jahr 2 sowie je 10 in den Jahren 3–5.
- Ein Zuschuss ist im Modell nicht angesetzt. Dieser Weg enthält **keine Übernahme des Fahrzeugbauers**. [Rusn26, Anlage 7b–7c; Modell „Fahrzeugbatterien“]

### Rechnung

| Kennzahl | Jahr 0 | Jahr 1 | Jahr 2 | Jahr 3 | Jahr 4 | Jahr 5 |
|---|---:|---:|---:|---:|---:|---:|
| Umsatz | – | 0,00 | 0,00 | 30,00 | 90,00 | 180,00 |
| Deckungsbeitrag | – | 0,00 | 0,00 | 7,50 | 22,50 | 45,00 |
| Operativer Überschuss | – | 0,00 | 0,00 | −7,50 | 7,50 | 30,00 |
| Zahlungsstrom | 0,00 | −35,00 | −40,00 | −107,50 | −2,50 | 20,00 |
| Kumulierter Zahlungsstrom inkl. Jahr 0 | 0,00 | −35,00 | −75,00 | −182,50 | −185,00 | −165,00 |
| Buchhalterisches Ergebnis | – | −35,00 | −40,00 | −51,50 | −16,50 | 6,00 |

**Höchster Mittelbedarf:** 185,00 in Jahr 4.  
**Kumulierter Zahlungsstrom Ende Jahr 5:** −165,00.  
**Kumuliertes buchhalterisches Ergebnis Jahre 1–5:** −137,00.

### Interpretation

In den ersten beiden Jahren entstehen Ausgaben ohne Absatz; in Jahr 3 kommen die Pilotanlage und weitere Kosten hinzu. Der operative Überschuss wird im Modell in Jahr 4 positiv. Nach Berücksichtigung der Erprobungskosten ist der jährliche Zahlungsstrom allerdings erst in **Jahr 5** positiv. Ende Jahr 5 bleibt der kumulierte Zahlungsstrom bei −165,00; das bedeutet, dass die Auszahlungen bis dahin noch nicht vollständig zurückgeflossen sind. Eine mögliche Entwicklung nach Jahr 5 ist in dieser Betrachtung nicht enthalten.

## 3. Vergleich der beiden Basiswege

| Kennzahl | Zusätzliche Li-Ion-Linien | Fahrzeugbatterien |
|---|---:|---:|
| Höchster Mittelbedarf | 235,00 | 185,00 |
| Kumulierter Zahlungsstrom Ende Jahr 5 | +47,32 | −165,00 |
| Kumuliertes buchhalterisches Ergebnis Jahre 1–5 | +63,32 | −137,00 |

Im Fünfjahreszeitraum zeigen die zusätzlichen Linien im Modell einen positiven kumulierten Zahlungsstrom; der Zuliefererweg für Fahrzeugbatterien bleibt darunter negativ. Daraus folgt noch keine vollständige strategische Entscheidung: Die Wege unterscheiden sich unter anderem in Kundschaft, Entwicklungshorizont und Risiken. Mittelbedarf, buchhalterisches Ergebnis und strategische Vorteile sind getrennt zu beurteilen.

## Noch zu prüfen

1. Die Eingaben und Formeln der drei Modellblätter wurden laut Review in #35 durch eine zweite Person gegen Anlage 7a und 7b plausibilisiert. Die vorliegende Auswertung einschließlich Abschreibungen, Qualifizierung und Erprobung mit dem endgültigen Modellstand und Anlage 7c abgleichen.
2. Mit dem Team klären, ob die zwei Wege unverändert bleiben oder gemäß #11 abgewandelt beziehungsweise kombiniert werden. Zusatzannahmen dann getrennt kennzeichnen und neu rechnen.
3. Die Vergleichbarkeit mit der Übernahmerechnung aus #15 prüfen, insbesondere Betrachtungszeitraum und mögliche Nebenwirkungen auf das bestehende Batteriegeschäft. Der hier gezeigte Modellstand enthält für diese beiden Wege keine gesonderte Nebenwirkungsrechnung.
4. Fundstellen und gegebenenfalls Register-IDs vor der Übernahme ins Dossier abgleichen.

**Quellen:** [Rusn26, Anlage 7a–7c] und `rechnung/wanshou-rechnung.xlsx`, Blätter „Annahmen“, „Batterielinien“ und „Fahrzeugbatterien“, Stand PR #35. Die Tabellen wurden aus dem gespeicherten Modellstand übertragen; die Plausibilitätsprüfung des Modells ist in #35 dokumentiert. Die Auswertung selbst ist noch mit dem endgültigen Stand abzugleichen.
