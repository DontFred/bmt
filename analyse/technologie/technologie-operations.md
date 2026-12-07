# Technologie & Operations: Übertragbarkeit der Fertigung und Reife der Fahrzeugbatterien

**Verantwortlich:** Frederik
**Issue:** #6
**Stand:** 07.12.2026

**Leitfrage:** Was ist übertragbar, was muss neu aufgebaut werden, und in welcher Zeit? [Rusn26, Arbeitsauftrag, Analysefelder]

Wir schreiben als Strategiekreis. Diese Datei legt weder Problemhypothese noch Wege noch Entscheidung fest. Sie liefert die Befunde dieses Strangs und die Folgerungen daraus (Abschnitt 7). Die Ressourcenbewertung (VRIO) steht in `analyse/geschaeftsmodell/ausgangsgeschaeftsmodell.md` (#5); R1 und R2 beziehen sich darauf.

**Wege:** vorläufig nach [Rusn26, Anlage 7b]: *Übernahme*, *Linien*, *Fahrzeugbatterien* (wie in #9).

**Legende:** IDs aus `nachweise/faktenbasis.md` (#2). **F** Fallfakt · **K** konstruiert (Anlage 7) · **Z** Aussage einer Figur · **D** eigene Ableitung · **A** eigene Annahme · **L** Lücke. Neue Nummern dieser Datei: TO-D…, TO-A…, TO-L… (Abschnitt 8). Beträge in Mio. Yuan. Inhalte des Expertenberichts zitieren wir als [Rusn26, Anlage 6e] (Zitierschema `nachweise/quellen.md`, Nr. 5).

---

## 1. Methode

Wertkette [SB18] für das Batteriegeschäft und für den Fahrzeugbau, Aktivität für Aktivität verglichen. Für die Batteriereife werten wir den Expertenbericht in Anlage 6e und die Angaben in Anlage 6f aus und tragen beides auf der Zeitachse der Planjahre (K-01) ein. Die Methodenbegründung steht in `nachweise/methodenbegruendung.md` (#25), die Zuarbeit dafür in Abschnitt 9.

---

## 2. Wertkette heute: Batteriegeschäft Wanshou

| Aktivität | Befund | Belege |
|---|---|---|
| Eingangslogistik / Beschaffung | Rohstoffe für Lithium-Ionen sind Teil des Prospektpostens 270; sonst keine Angaben | F-27, GM-L1 |
| **Operationen** | Halbautomatische Linien, Handarbeit wo keine hohe Präzision nötig ist; Nachtschicht, Linien laut Lin rund um die Uhr; Formierung als eigener Schritt; Zellen **und Akkupacks** | F-22, Z-13, [Rusn26, Szene „Nachtschicht“], F-10 |
| Prüfung / Qualität | Prüfmaschinen überwiegend selbst gebaut; regelmäßige Audits der Kunden | F-23, Z-04, Z-05 |
| Marketing & Vertrieb | Direkt an Hersteller, Qualifizierung; Vertriebskosten rund 2 % | F-08, F-19, K-02 |
| **Technologieentwicklung** | Eigener Anlagen- und Vorrichtungsbau („unten in der Werkstatt“); Wechsel von Nickel-Cadmium zu Nickel-Metallhydrid und Lithium-Ionen gelungen | F-23, Z-07, F-06, F-07 |
| Personal | Rund 15.000, weit überwiegend Produktion; Unterkunft und Verpflegung im Personalaufwand (rund 10 % des Umsatzes); neue Handgriffe in einer Woche | F-17, F-18, Z-02 |
| Infrastruktur | Gründergeführt, börsennotiert seit Sommer 2002, keine Bankschulden | F-09, F-16, F-21 |

**Kern der Wertkette:** Operationen + eigene Technologieentwicklung (R1 + R2 in #5).

---

## 3. Wertkette Fahrzeugbau: Beiyuan und Plan der Finanzabteilung

| Aktivität | Befund | Belege |
|---|---|---|
| Entwicklung | Kolibri ist eine eigene Konstruktion; gut ein Zehntel von rund 650 Beschäftigten sind Ingenieure und Techniker, also rund 65; eigenes Modell soll 270 Entwicklung über drei Jahre kosten und ab Jahr 3 verkauft werden | F-44, F-48, TO-D1, K-03 |
| Beschaffung | Laut Szeto Hunderte Zulieferer je Hersteller; keine Angaben zu Beiyuans Lieferanten | Z-10, TO-L1 |
| **Operationen** | Kolibri auf **importierten Anlagen**; Halle mit Schweißplätzen; Kapazität rund 45.000, Auslastung rund 34 %; Modernisierung 500 über drei Jahre plus Fixkosten für Ausbau | F-44, F-45, D-08, K-03, [Rusn26, Szene „Das Werk in Huangtu“] |
| Marketing & Vertrieb | Knapp 20 Verkaufsstellen; Händlernetz und Marke 155 über fünf Jahre; Käufer zunehmend Private | F-48, K-03, F-62, F-63 |
| Service | keine Angaben | TO-L2 |
| Genehmigung | Staatliche Genehmigung für Personenfahrzeuge; ob sie den Eigentümerwechsel übersteht und ob Erweiterungen neu genehmigt werden müssen, ist offen | F-52, F-70, L-01, L-17 |

---

## 4. Übertragbarkeit: was trägt, was muss neu aufgebaut werden?

**+** übertragbar · **○** offen · **−** muss neu aufgebaut werden.

| Fähigkeit von Wanshou | Fahrzeugbau (*Übernahme*) | Fahrzeugbatterien | Begründung |
|---|---|---|---|
| **Handarbeit statt Vollautomation** (R1) | ○ | + | Wanshou setzt Handarbeit nur ein, wo keine hohe Präzision nötig ist (F-22). Welche Schritte im Fahrzeugbau hohe Präzision brauchen, sagt das Datenpaket nicht (TO-L3). Pans „tausend Handgriffe“ ist eine Behauptung, Tangs Frage nach größeren Produkten bleibt offen (Z-08). Bei Batteriezellen für Fahrzeuge bleibt es dieselbe Produktfamilie (F-07, F-26) |
| **Eigener Anlagen- und Vorrichtungsbau** (R2) | + / ○ | + | Beiyuan fertigt auf importierten Anlagen (F-44), die für 500 modernisiert werden sollen (K-03). Hier könnte Eigenbau Kosten senken (TO-A1, Annahme). Wie viel der 500 so ersetzbar wäre, ist nicht bezifferbar |
| **Schneller Modellwechsel** (Z-02) | ○ | ○ | Hilft beim Hochlauf des eigenen Modells ab Jahr 3 (K-03), sofern die Präzisionsfrage gelöst ist |
| **Produktentwicklung** | − | ○ | Wanshou hat keine Fahrzeugentwicklung; „Fahrzeugentwicklung ohne eigene Erfahrung“ nennt die Finanzabteilung als Risiko (K-08). Beiyuan bringt rund 65 Ingenieure und Techniker mit (TO-D1). Bei Batteriesystemen (statt Zellen) ist die Entwicklung 90 über drei Jahre angesetzt (D-18) |
| **Qualität und Audits** | ○ | + | Erfahrung mit Audits großer Kunden (Z-04) passt zu Zulieferbeziehungen; beim Fahrzeug für Endkunden fehlt die Kundenseite (GM-A4, GM-A5) |
| **Beschaffung** | − | ○ | Fahrzeugbau braucht ein Zulieferernetz (Z-10); Wanshou kauft heute Batterierohstoffe (F-27) |
| **Vertrieb an wenige Hersteller** | − | + | Fahrzeuge brauchen Händlernetz und Marke (K-03, F-48); Batteriesysteme gehen an Fahrzeughersteller (K-06) |
| **Belegschaft und Ingenieure** | − (Konflikt) | − (Konflikt) | Jeder Weg bindet Ingenieure, die dem Batteriegeschäft fehlen (F-04); wie viele, ist offen (L-10). Die Fahrzeugmontage braucht andere Handgriffe; angelernte Kräfte lernen schnell (Z-02), Ingenieure sind der Engpass (TO-A2) |

**Befund:** Übertragbar ist vor allem die **Technologieentwicklung (R2)**, mit offenem Nutzen in der Modernisierung. Neu aufzubauen sind beim Fahrzeugbau **Entwicklung, Beschaffung, Vertrieb und Service**, also fast die gesamte Wertkette außer der Halle. Bei *Fahrzeugbatterien* bleibt die Wertkette weitgehend erhalten; neu sind Systementwicklung und die Kunden.

### Kapazität: reicht das Werk?

Die Mengen in Anlage 7b übersteigen die heutige Kapazität des Werks (rund 45.000) schon im Basisfall:

| Fahrzeuge (Tsd.) | J1 | J2 | J3 | J4 | J5 |
|---|---|---|---|---|---|
| vorsichtig (Kolibri + eigenes Modell) | 18 | 16 | 17 | 20 | 24 |
| **Basis** | 25 | 28 | 43 | **63** | **82** |
| ambitioniert | 27 | 32 | 60 | 97 | 135 |
| Auslastung Basis bei 45.000 | 56 % | 62 % | 96 % | **140 %** | **182 %** |

Quelle: Mengen K-04 (konstruiert), Kapazität F-45; Rechenweg TO-D2.

Ab Jahr 4 braucht der Basisfall mehr Kapazität, als das Werk hat. Die Fixkosten „plus Ausbau“ (K-03) setzen einen Ausbau voraus; welche Investition dahinter steht, nennt Anlage 7b nicht gesondert (TO-L4). Pans „vier Linien, vielleicht fünf“ in der Halle (Z-20) ist die einzige Aussage zum Platz.

---

## 5. Reife der Fahrzeugbatterien (Stand der Daten Juni 2000 bis Ende 2002)

| Merkmal | Nickel-Metallhydrid | Lithium-Ionen | Belege |
|---|---|---|---|
| Einsatz heute | Batterie des verbreitetsten elektrifizierten Serienfahrzeugs (seit Dezember 1997, kombinierter Antrieb) | kein Serienfahrzeug genannt | F-74 |
| Energiedichte | Modul 65–70 Wh/kg; Einstufung „mittel“ | Einstufung „hoch“ | F-65, F-40 |
| Kosten | mindestens 350 / 300 / 225–250 US-Dollar je kWh bei 10.000 / 20.000 / 100.000 Batterien im Jahr, plus mindestens 1.200 US-Dollar je Batterie | bei 10.000 Batterien im Jahr teurer als Nickel-Metallhydrid | F-66, F-67 |
| Kostendegression | 10.000 → 100.000 Batterien im Jahr: −29 % bis −36 % je kWh | keine Angabe | TO-D3 |
| Lebensdauer | keine Angabe | derzeit typischerweise nur zwei bis vier Jahre | F-67 |
| Serienreife im Elektrofahrzeug | bereits im Einsatz (kombinierter Antrieb) | mindestens drei bis vier Jahre und weitere zwei Jahre, frühestens Mitte 2005 bis Mitte 2006 | F-68, D-19 |
| Kapazitätsbedarf | kombinierter Antrieb und Kleinst-Elektrofahrzeuge: 5–50 % der Kapazität eines reinen Elektrofahrzeugs | gleich | F-69 |
| Wanshou-Position | in Serie, China Platz 2, Marktwert −32 % | in Serie, China Platz 1 | F-07, F-31, F-33 |

**Grenzen:** Die Werte des Berichts gelten für Elektrofahrzeuge, nicht für Handyzellen. Sie sind in US-Dollar; einen Kurs US-Dollar zu Yuan enthält das Datenpaket nicht. Deshalb können wir die Kosten nicht mit dem Systempreis von 20.000 Yuan (K-06) vergleichen (TO-L5). Zur Sicherheit von Lithium-Ionen im Fahrzeug (Lins „brennt Ihnen das ganze Fahrzeug ab“, Z-23) enthalten die Anlagen nichts.

**Befund:** Im Planungszeitraum ist **Nickel-Metallhydrid für kombinierte Antriebe** die einsatzfähige Fahrzeugbatterie, Lithium-Ionen frühestens am Ende. Pans These, dass „so etwas mit Lithium“ fahren wird und Wanshou dort billiger sei (Z-22), betrifft frühestens Jahr 3–4 und ist für kombinierte Antriebe im Bericht nicht belegt (Z-23, Abgrenzung).

---

## 6. Zeitachse: was ist wann fertig?

Planjahre nach K-01 (Jahr 1 = 2003). Alle Werte aus Anlage 7 sind konstruiert.

| | J0 (Jan. 2003) | J1 2003 | J2 2004 | J3 2005 | J4 2006 | J5 2007 | später |
|---|---|---|---|---|---|---|---|
| ***Linien*** | Investition 235 | Umsatz ab J1 | | Nachrüstung 40 | | | |
| ***Fahrzeugbatterien*** | | Entwicklung 35 | Entwicklung 35, Erprobung | Entwicklung 20, Pilotanlage 70, **erste Systeme** (Basis 1.500) | 4.500 | 9.000 | Wert nicht beziffert (K-09 Nr. 2) |
| ***Übernahme*** | Kaufpreis 235 | Kolibri 25 Tsd., Modernisierung 250, Entwicklung 90 | Kolibri 28 Tsd., Modernisierung 170, Entwicklung 135, Händlernetz | **eigenes Modell** 18 Tsd. | Kapazitätsgrenze überschritten (Abschnitt 4) | 82 Tsd. Fahrzeuge | Wert von Genehmigung und E-Option nicht beziffert (K-09 Nr. 1) |
| Prospekt | | | „kommerzielle Fertigung dieser Batterien bis 2004“, Bezug offen (F-78, L-16) | | | | |
| Technik (6e, 3d) | Nickel-Metallhydrid im Hybrid seit 1997 im Einsatz (F-74) | | | Lithium-Ionen im Elektrofahrzeug **frühestens** (D-19) | | | kombinierter Antrieb als Standard „um 2010“ laut Unternehmensleitung (F-29) |

Quellen: K-03 bis K-06, D-19, F-29, F-74, F-78.

**Befund:** Am schnellsten wirkt *Linien* (Umsatz ab J1). *Fahrzeugbatterien* liefert ab J3 erste Systeme, das passt zur frühesten Reife von Lithium-Ionen. Bei der *Übernahme* fällt das eigene Modell (J3) mit dem Zeitpunkt zusammen, ab dem Lithium-Ionen frühestens fahrzeugreif ist. **Fahrzeuge mit eigener Batterie im Antrieb setzt Anlage 7 für die Übernahme nicht an.** Lin spricht von „Benzinfahrzeugen gegen die großen ausländischen Hersteller“ [Rusn26, Szene „Die Streitrunde“, S. 6]; welchen Antrieb das eigene Modell hat, nennt Anlage 7b nicht (TO-L7). Die Verbindung zur eigenen Batterie ist eine Option nach Jahr 5, die Anlage 7 nicht beziffert (K-09 Nr. 1).

---

## 7. Bedeutung für die Wege und die Entscheidung

Befund zum Strang, keine Festlegung von Wegen oder Entscheidung:

1. **Die Fertigungskompetenz trägt sicher nur innerhalb der Batterie.** Für Fahrzeuge ist sie eine offene Behauptung (Z-08) mit einer belegten Grenze (Präzision, F-22). Das spricht technisch für *Linien* und *Fahrzeugbatterien* und ist bei der *Übernahme* das größte ungeprüfte Glied.
2. **Fahrzeugbau heißt fast die ganze Wertkette neu aufbauen:** Entwicklung, Beschaffung, Vertrieb, Service. Übertragbar ist vor allem der Anlagenbau (R2).
3. **Die Batteriesynergie der Übernahme kommt bei Lithium-Ionen frühestens am Ende des Planungszeitraums und ist in Anlage 7 nicht angesetzt** (D-19, K-09 Nr. 1). Bis dahin ist Nickel-Metallhydrid die einsatzfähige Fahrzeugbatterie, bei der Wanshou in China nur Platz 2 ist (F-33, F-74).
4. **Der Basisfall der Übernahme setzt einen Kapazitätsausbau ab Jahr 4 voraus** (TO-D2), dessen Investition nicht gesondert ausgewiesen ist (TO-L4). Das gehört in die Sensitivität (#19).
5. **Ingenieure sind bei jedem Weg der Engpass** (F-04, L-10, TO-A2). Für den Umsetzungsplan (#23) muss je Weg feststehen, wie viele Ingenieure aus Xinhai gehen.
6. **Für die Matrix (#21)** schlagen wir als Kriterium vor: „technische Umsetzbarkeit im Planungszeitraum“ (Übertragbarkeit + Reife + Zeit bis Umsatz).

---

## 8. Offene Punkte für das Register (#3)

| Nr. | Art | Inhalt | Rechenweg / Begründung |
|---|---|---|---|
| TO-D1 | D | Beiyuan hat rund 65 Ingenieure und Techniker | 650 × 0,1 = 65; „gut ein Zehntel“, also eher mehr (F-48) |
| TO-D2 | D | Fahrzeugmengen und Auslastung je Fall (Tabelle Abschnitt 4); Basis J4 63 Tsd. = 140 %, J5 82 Tsd. = 182 % der Kapazität | Kolibri + eigenes Modell je Jahr (K-04); ÷ 45.000 (F-45) |
| TO-D3 | D | Kostendegression Nickel-Metallhydrid −29 % bis −36 % je kWh von 10.000 auf 100.000 Batterien im Jahr | (350 − 250) ÷ 350 = 0,286; (350 − 225) ÷ 350 = 0,357 (F-66) |
| TO-A1 | A | Eigener Anlagenbau könnte einen Teil der Modernisierung (500) günstiger machen | Beiyuan auf importierten Anlagen (F-44); Eigenbau bei Wanshou (F-23); Höhe nicht bezifferbar |
| TO-A2 | A | Engpass bei jedem Weg sind Ingenieure, nicht angelernte Kräfte | Handgriffe in einer Woche (Z-02); Bindung von Ingenieuren (F-04) |
| TO-L1 | L | Lieferanten und Zukaufteile von Beiyuan | nur Szetos allgemeine Aussage (Z-10) |
| TO-L2 | L | Service und Ersatzteilgeschäft beim Kolibri | nicht im Datenpaket |
| TO-L3 | L | Welche Schritte im Fahrzeugbau hohe Präzision brauchen | entscheidet über die Übertragbarkeit von R1 (F-22, Z-08) |
| TO-L4 | L | Investition für den Kapazitätsausbau über 45.000 | Anlage 7b nennt nur Fixkosten „plus Ausbau“ (K-03) |
| TO-L5 | L | Wechselkurs US-Dollar zu Yuan | nötig, um Anlage 6e mit dem Systempreis (K-06) zu vergleichen |
| TO-L6 | L | Zustand der Altanlagen von Beiyuan | Tang fragt nach den „alten Anlagen“ (F-05); nur „importiert“ bekannt (F-44) |
| TO-L7 | L | Antrieb des eigenen Modells ab Jahr 3 | Anlage 7b nennt nur Preis, DB und Mengen (K-03, K-04) |

Bestehende Lücke L-13 (Kapazität der eigenen Linien) bleibt offen und betrifft *Linien*.

---

## 9. Zuarbeit für die Methodenbegründung (#25)

**Wertkette [SB18].** Klärt, welche Aktivitäten Wanshou heute beherrscht und welche der Fahrzeugbau zusätzlich braucht. Gewählt, weil die Leitfrage des Strangs nach Übertragbarkeit fragt und sich das Aktivität für Aktivität prüfen lässt. Verworfen: Technologie-Roadmap, weil das Datenpaket nur wenige Zeitpunkte enthält; die Zeitachse in Abschnitt 6 nutzt nur diese. Ergebnis: Fahrzeugbau verlangt den Neuaufbau von Entwicklung, Beschaffung, Vertrieb und Service; übertragbar ist vor allem der Anlagenbau (Abschnitt 4). Grenze: Zu Beiyuans Beschaffung, Service und Präzisionsanforderungen fehlen Daten (TO-L1 bis TO-L3); die Bewertung bleibt qualitativ.

---

## Quellen

- [Rusn26, Szenen „Nachtschicht“, „Der Anruf des Fonds“, „Das Werk in Huangtu“, „Die Streitrunde“]
- [Rusn26, Anlage 1, 2a–2d, 3b, 3d, 4a, 4d, 5, 6e, 6f, 7a–7c]
- [Rusn26, Arbeitsauftrag]
- [SB18] (Methode)
