# Operativer Break-even der drei Wege

**Issue:** [#17 – Operativer Break-even je Jahr und Break-even-Menge](https://github.com/DontFred/bmt/issues/17)  
**Stand:** 6. Dezember 2026  

## Abgrenzung

Der operative Break-even ist hier erreicht, wenn der **operative Überschuss mindestens null** beträgt. Die Definition folgt dem verwendeten Modell: Deckungsbeiträge abzüglich dort berücksichtigter Fixkosten und gegebenenfalls Nebenwirkungen. Kaufpreis, Investitionsauszahlungen, Entwicklung, Einführung, Qualifizierung und Erprobung können darüber hinaus anfallen und sind nicht gleichbedeutend mit dem operativen Break-even. Er ist daher **weder eine Aussage über den gesamten Zahlungsstrom noch über die Amortisation**.

Geldbeträge: Mio. Yuan. Die Werte der Finanzabteilung in Anlage 7 sind **konstruiert**. Die Analyse überträgt den gespeicherten Modellstand und ist gegen Anlage 7a–7c und das endgültig gegengeprüfte Modell abzugleichen. Die Wege sind noch nicht abschließend im Team festgelegt (#11).

## 1. Übernahme Beiyuan: Fahrzeugbau

In Jahren 1 und 2 wird die erforderliche Kolibri-Menge berechnet. Ab Jahr 3 wird die erforderliche Menge des **eigenen Modells bei dem jeweils geplanten Kolibri-Absatz** berechnet. Ab Jahr 3 ist die Schwelle somit keine Gesamtfahrzeugmenge. Angaben in Stück; rechnerische Schwellen auf ganze Fahrzeuge **aufgerundet**.

| Jahr | Geplante Kolibri | Geplantes eigenes Modell | Erforderlich für operativen Break-even | Operativer Überschuss, Mio. Yuan | Erreicht? |
|---|---:|---:|---:|---:|---|
| 1 | 25.000 | 0 | 27.750 Kolibri | −11,00 | Nein |
| 2 | 28.000 | 0 | 39.167 Kolibri | −40,20 | Nein |
| 3 | 25.000 | 18.000 | 13.750 eigene Fahrzeuge | +34,00 | Ja |
| 4 | 18.000 | 45.000 | 18.564 eigene Fahrzeuge | +211,49 | Ja |
| 5 | 12.000 | 70.000 | 21.189 eigene Fahrzeuge | +390,49 | Ja |

**Berechnung:** In Jahren 1–2: `(Fixkosten Bestandswerk + Fixkosten Ausbau) / DB je Kolibri`. Ab Jahr 3: `(Fixkosten Bestandswerk + Fixkosten Ausbau − DB der geplanten Kolibri) / DB je eigenem Fahrzeug`, jeweils bei 0 % Nebenwirkung. Beispiel Jahr 3: `(61 + 130 − 81) / 8.000 Yuan = 13.750 Fahrzeuge`, bei Geldbeträgen im Zähler in Mio. Yuan umgerechnet. In der Modellrechnung sind die Zinsen von 18 bereits in den Fixkosten des Bestandswerks enthalten.

**Kapazitätsvergleich:** Die Fallangabe von 45.000 Fahrzeugen pro Jahr dient als Referenz für die bisherige Kapazität. Die geplanten Gesamtmengen betragen 25.000, 28.000, 43.000, 63.000 und 82.000. In Jahr 4 und 5 liegen sie damit um 18.000 beziehungsweise 37.000 über dieser Referenz. Auch die Schwellen-Gesamtmengen ab Jahr 3 sind 38.750, 36.564 und 33.189 Fahrzeuge (geplante Kolibri plus jeweils benötigte eigene Fahrzeuge). Ob nach Modernisierung und Ausbau ausreichende Kapazität bereitsteht, muss anhand der Fallvorgaben geprüft werden; der Vergleich allein belegt keine tatsächliche Kapazitätsgrenze nach Ausbau.

Bei 5 % oder 10 % Nebenwirkung steigt die erforderliche Menge, da das Modell einen zusätzlichen jährlichen Verlust im Batteriegeschäft von 41,20 beziehungsweise 82,40 Mio. Yuan ansetzt. Die obige Tabelle gilt nicht für diese Varianten.

| Jahr | Operativer Überschuss bei 0 % | bei 5 % | bei 10 % |
|---|---:|---:|---:|
| 1 | −11,00 | −52,20 | −93,40 |
| 2 | −40,20 | −81,40 | −122,60 |
| 3 | +34,00 | −7,20 | −48,40 |
| 4 | +211,49 | +170,29 | +129,09 |
| 5 | +390,49 | +349,29 | +308,09 |

Bei 0 % ist der operative Überschuss erstmals in Jahr 3 positiv; bei 5 % und 10 % erst in **Jahr 4**. Die Beträge beruhen auf den im Modell angesetzten jährlichen Nebenwirkungen; die Szenarien sind keine Prognosen.

## 2. Zusätzliche Li-Ion-Batterielinien

Im Basisfall beträgt die geplante Auslastung jährlich **85 %**. Die notwendige Auslastung entspricht `Fixkosten / (Umsatz bei Vollauslastung × DB-Quote)`. Umsatz bei Vollauslastung und damit der Deckungsbeitrag sinken annahmegemäß mit dem Zellpreis.

| Jahr | Umsatz bei Vollauslastung, Mio. Yuan | Nötige Auslastung | Geplante Auslastung | Operativer Überschuss, Mio. Yuan | Erreicht? |
|---|---:|---:|---:|---:|---|
| 1 | 400,00 | 21,43 % | 85 % | +89,00 | Ja |
| 2 | 360,00 | 23,81 % | 85 % | +77,10 | Ja |
| 3 | 324,00 | 26,46 % | 85 % | +66,39 | Ja |
| 4 | 291,60 | 29,39 % | 85 % | +56,75 | Ja |
| 5 | 262,44 | 32,66 % | 85 % | +48,08 | Ja |

Der operative Break-even wird im Modell jedes Jahr erreicht. Die benötigte Auslastung steigt durch den angenommenen Preisrückgang; Qualifizierung und Nachrüstung sind in dieser operativen Schwelle nicht enthalten.

## 3. Fahrzeugbatterien als Zulieferer

Im Modell beginnt der Absatz in **Jahr 3**. Bei einer DB-Quote von 25 %, jährlichen Fixkosten von 15 Mio. Yuan und einem Preis von 20.000 Yuan je System beträgt der notwendige Umsatz `15 / 0,25 = 60 Mio. Yuan` beziehungsweise die erforderliche Menge `60 Mio. / 20.000 = 3.000 Systeme`.

| Jahr | Geplanter Umsatz, Mio. Yuan | Geplante Systeme | Nötiger Umsatz, Mio. Yuan | Nötige Systeme | Operativer Überschuss, Mio. Yuan | Erreicht? |
|---|---:|---:|---:|---:|---:|---|
| 1 | 0,00 | 0 | – | – | 0,00 | Kein Absatz; nicht bewertet |
| 2 | 0,00 | 0 | – | – | 0,00 | Kein Absatz; nicht bewertet |
| 3 | 30,00 | 1.500 | 60,00 | 3.000 | −7,50 | Nein |
| 4 | 90,00 | 4.500 | 60,00 | 3.000 | +7,50 | Ja |
| 5 | 180,00 | 9.000 | 60,00 | 3.000 | +30,00 | Ja |

Die operativen Überschüsse für die Jahre 1 und 2 sind im Modell null, weil noch kein Absatz und keine operativen Fixkosten angesetzt werden. Sie bedeuten **nicht**, dass keine Ausgaben entstehen: Entwicklung und Erprobung beeinflussen Zahlungsstrom und buchhalterisches Ergebnis. Die Fahrzeugkapazität von 45.000 betrifft Beiyuan und ist keine Kapazitätsangabe für Batteriesysteme.

## Ergebnis und offene Prüfung

Im gespeicherten Basisstand erreicht der Fahrzeugbau den operativen Break-even ab Jahr 3, die Li-Ion-Linien in allen fünf Betriebsjahren und der Fahrzeugbatterie-Weg ab Jahr 4. Für alle drei Wege bleiben Investitionen und weitere Ausgaben außerhalb der operativen Schwelle relevant.

Die Eingaben und Formeln der drei Modellblätter wurden laut Review in #35 von einer zweiten Person gegen Anlage 7a und 7b plausibilisiert. Die ergänzten Break-even-Werte und die endgültige Abgrenzung der Wege sind weiterhin abzugleichen. Die Kapazität nach Ausbau nennt der Fall nicht; die bisherige Kapazität ist daher keine belegte Grenze nach Ausbau. Die Ergebnisse beziehen sich auf den gespeicherten Basisstand und keine abgeschlossene strategische Entscheidung.

**Quelle:** `rechnung/wanshou-rechnung.xlsx`, Stand PR #35, Blätter „Fahrzeugbau“, „Batterielinien“ und „Fahrzeugbatterien“; [Rusn26, Anlage 7a–7c].
