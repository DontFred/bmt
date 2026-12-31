# Nicht bezifferter Nutzen und Ersatz der Pilotanlage

**Bezug:** Issues #20 und #48 · **Stand:** 31.12.2026 · **Status:** Entwurf zur Teamprüfung

Die Gruppe hat in der Zwischenpräsentation den Zuliefererweg für Fahrzeugbatterien gewählt. Der nachstehende Vergleich erläutert den finanziellen Abstand und die wesentlichen Unsicherheiten; er ersetzt nicht die gemeinsame Entscheidung in #21. Beträge in **Mio. Yuan**, vor Steuern und ohne Abzinsung. Die Planwerte der Finanzabteilung in Anlage 7 sind **didaktisch konstruiert**.

## 1. Vergleich nach fünf Jahren

| Kennzahl | Fahrzeugbatterien | Zusätzliche Linien | Übernahme: 5 % Nebenwirkung |
|---|---:|---:|---:|
| Kumulierter Zahlungsstrom Ende Jahr 5 | −165,00 | +47,32 | −781,22 |
| Höchster Mittelbedarf einschließlich Jahr 0 | 185,00 | 235,00 | 1.225,80 |

Quelle: [Rusn26, Anlage 7a–7c] (konstruiert); Rechenmodell [PR #35](https://github.com/DontFred/bmt/pull/35), Blätter Fahrzeugbatterien, Batterielinien, Fahrzeugbau und Annahmen. Szenarioannahme Übernahme: 5 % Nebenwirkung, keine vorzeitige Tilgung. Die Berechnung verwendet die ungerundeten Jahreswerte aus dem Modell; gerundet können Summen von den angezeigten Jahreszahlen abweichen.

Die Linien haben unter diesen Annahmen am Ende von Jahr 5 den höchsten Zahlungsstrom der beiden verworfenen Wege. Der Rückstand der Fahrzeugbatterien beträgt **47,3169 − (−165) = 212,3169**, gerundet **212,32**. Soll er später ausgeglichen werden, müssen die Fahrzeugbatterien gegenüber den Linien einen zusätzlichen **relativen Netto-Vorteil** in dieser Höhe erzielen. Dieser Schwellenwert ist kein Nachweis, dass der Vorteil tatsächlich entsteht. Auch Erträge und Kosten der Linien nach Jahr 5 sind im Vergleich zu berücksichtigen; bereits berücksichtigte Beträge dürfen nicht erneut als strategischer Wert gezählt werden.

Die Fahrzeugbatterien benötigen in der Fünfjahresrechnung höchstens 185, die Linien 235. Der Vergleich mit den liquiden Mitteln von 1.120 ist keine vollständige Liquiditätsplanung: Der Mittelbedarf des bestehenden Geschäfts und seine Erhaltungsinvestitionen sind nicht abschließend bestimmt [Rusn26, Anlage 2a, 7c Nr. 4].

## 2. Jahr 10 und Pilotanlage (#48)

Anlage 7c Nr. 3 erlaubt eine Fortschreibung des operativen Überschusses aus Jahr 5. Für Linien sind Preisverfall und Ersatzinvestitionen zu berücksichtigen oder begründet wegzulassen. Bei der Übernahme sind bei Fortschreibung über Jahr 5 hinaus die Schulden von 340 am Ende abzuziehen [Rusn26, Anlage 7c Nr. 3 und 5]. Die Werte ab Jahr 6 sind eigene **Annahmen**, keine fertige Planung der Finanzabteilung.

| Fortschreibung, kumuliert Ende Jahr 10 | Mio. Yuan, gerundet |
|---|---:|
| Übernahme mit 5 % Nebenwirkung, 340 Rückzahlung am Ende | +625,24 |
| Linien ohne Ersatz | +185,07 |
| Linien mit Ersatz von 235 in Jahr 6 | −49,93 |
| Fahrzeugbatterien, ein Abnehmer, ohne Pilotersatz | −15,00 |
| Fahrzeugbatterien, ein Abnehmer, mit Pilotersatz von 70 in Jahr 8 | −85,00 |
| Fahrzeugbatterien, zwei Abnehmer ab Jahr 6, ohne Pilotersatz | +210,00 |

Quelle: [Zwischendossier, Abschnitt 5.4 und Tabelle 12](https://github.com/DontFred/bmt/blob/feat/26-zwischenstand/dossier/zwischendossier-gruppe-b.pdf); für die Pilotanlage zusätzlich die unten erläuterte eigene Sensitivität. Kleinere Abweichungen zur Dossiertabelle entstehen durch die Rundung; das Dossier nennt z. B. rund +625 und −50.

**Basisannahmen:** Bei der Übernahme wird der operative Überschuss aus Jahr 5 über Jahre 6–10 fortgeschrieben. Bei den Fahrzeugbatterien mit einem Abnehmer werden 30 pro Jahr fortgeschrieben; der Ansatz zusätzlicher Entwicklungs-, Erprobungs- und Investitionszahlungen nach Jahr 5 ist offen. Die Linienpreise sinken annahmegemäß auch nach Jahr 5 um jährlich 10 %, bei gleichbleibender Auslastung und DB-Quote; Fixkosten bleiben konstant. Der Ersatz der Linien in Jahr 6 für 235 ist eine eigene Annahme. Der Fall mit zwei Abnehmern nimmt ab Jahr 6 18.000 Systeme und 75 Überschuss pro Jahr an; zusätzliche Produktionskapazität und Kosten sind nicht bewertet. Auch die für die Übernahme langfristig nötige Kapazität ist nicht nachgewiesen. Keine Abzinsung, Steuern, zusätzlichen Zuflüsse aus dem Bestandsgeschäft oder Änderungen des Umlaufvermögens.

**Pilotanlage – Entscheidung für die Darstellung:** Die bisherige Rechnung ohne Ersatz bleibt der Ausgangsfall. Ergänzend zeigt die Excel-Datei eine Sensitivität mit einmalig **70 in Jahr 8**. Betrag und Zeitpunkt sind eigene illustrative Annahmen; die Investition von 70 in Jahr 3 ist ein konstruierter Planwert aus Anlage 7b. Anlage 7b nennt fünf Abschreibungsjahre, legt aber keinen zwingenden Ersatz der Pilotanlage am Ende dieses Zeitraums fest. Nutzungsdauer, tatsächlicher Ersatzbedarf und Preis sind offen.

Im Vergleich zu Linien **mit** Ersatz liegt der Fahrzeugbatterie-Weg ohne Pilotersatz um rund **34,93** vorn; mit dem angenommenen Ersatz liegt er um rund **35,07** zurück. Wird bei den Linien kein Ersatz angesetzt, ändert sich der Vergleich ebenfalls erheblich. Die Frage ist damit für die Schlussfolgerung relevant, aber keines der Ersatzszenarien ist als sichere Prognose zu verstehen.

Der Zehnjahreswert der Übernahme ist im dargestellten Szenario höher als die Werte der beiden anderen Wege. Dies allein sagt noch nicht, dass die Übernahme angesichts ihres zwischenzeitlichen Mittelbedarfs, der offenen Kapazität und der nicht berücksichtigten Risiken umsetzbar ist. Eine Ablehnung sollte den möglichen langfristigen Ertrag nicht verschweigen.

## 3. Verzicht auf die Übernahme (#20)

**Worauf verzichten wir?** Die Übernahme könnte Zugang zu einem Fahrzeugwerk, Fahrzeugkompetenz, einer Genehmigung und einer späteren E-Fahrzeug-Option eröffnen. Der Wert dieser Chancen ist in Anlage 7c Nr. 1 nicht beziffert; insbesondere der Übergang der Genehmigung ist offen [Rusn26, Anlage 6f, 7c Nr. 1]. Die Fortschreibung weist außerdem den in Abschnitt 2 dargestellten möglichen späteren Zahlungsstrom aus.

**Welche Risiken vermeiden wir?** Die Übernahme kann eine Nebenwirkung auf das bestehende Batteriegeschäft auslösen. Im 5-%-Szenario sind das **2.060 × 40 % × 5 % = 41,2 pro Jahr** und **206 über fünf Jahre**. Die Nebenwirkung ist ein Szenario, kein nachgewiesener tatsächlicher Kundenverlust; sie ist bereits im Übernahme-Zahlungsstrom enthalten und darf nicht erneut abgezogen werden [Rusn26, Anlage 7a, 7b, 7c Nr. 7–8]. Hinzu kommen ein möglicher Bankfall, Fahrzeugentwicklung ohne eigene Erfahrung und mögliche Reaktionen der Kapitalmarktakteure [Rusn26, Anlage 7b, 7c Nr. 5; Szene „Der Anruf des Fonds“].

Bei 5 % Nebenwirkung liegt der höchste Mittelbedarf der Übernahme bei 1.225,80. Fordern die Banken die 340 in Jahr 1 zurück, steigt er auf 1.565,80; verglichen mit 1.120 liquiden Mitteln ergeben sich rein rechnerisch Fehlbeträge von 105,80 bzw. 445,80. **Annahme im Bankfall:** Die Zinsen von 18 pro Jahr bleiben nach Tilgung in den Fixkosten; Anlage 7c klärt nicht, ob sie entfallen. Die Rückforderung in Jahr 1 und der Abzug der Schulden am Ende einer Fortschreibung dürfen nicht doppelt angesetzt werden.

Die Fahrzeugbatterien sind ihrerseits mit Risiken verbunden, vor allem Technikreife, Zeitpunkt von Serienaufträgen und Abhängigkeit von Abnehmern [Rusn26, Anlage 7b] (konstruiert). Ein zweiter Abnehmer ist ein Szenario, keine bereits gesicherte Zusage.

**Vorschlag für die Präsentation:** „Fahrzeugbatterien benötigen im Basisfall weniger Mittel; den Rückstand von rund 212 Mio. Yuan auf die Linien nach fünf Jahren müssen sie durch spätere relative Nettovorteile ausgleichen, deren Höhe und erforderliche Ersatzinvestitionen noch unsicher sind.“

## 4. Review und verbleibende Punkte

- Formeln und Eingaben der separaten Excel-Auswertung unabhängig prüfen; sie ist nicht live mit dem Grundmodell verbunden. Nach Änderungen des Grundmodells Eingaben erneut abgleichen.
- Annahmen zur tatsächlichen Lebensdauer und zu Ersatzpreisen der Linien und Pilotanlage im Team prüfen; die fünfjährige Abschreibung ist für sich genommen kein Ersatznachweis.
- Auswirkungen zusätzlicher Erprobungs- und Fertigungskosten sowie der fehlenden Kapazitätsnachweise bei den Zehnjahresfällen beachten.
- Endgültige Entscheidung und Darstellung mit #21 und der Dossierredaktion abstimmen; Claim-Evidence-Register und KI-Protokoll gemäß Projektablauf ergänzen.

**Quellen:** [Rusn26, Anlage 2a, 6f, 7a–7c; Szene „Der Anruf des Fonds“]; [PR #35](https://github.com/DontFred/bmt/pull/35); Zwischendossier [PR #45](https://github.com/DontFred/bmt/pull/45), S. 14–15. Die Tabellen in Anlage 7b sind überwiegend didaktisch konstruierte Planwerte; dort ausgewiesene Ausnahmen, u. a. die Bankschulden 340, sind Fallwerte.
