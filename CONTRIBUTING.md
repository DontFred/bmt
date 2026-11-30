# Zusammenarbeit im Repo

Fallstudie „Zehntausend Hände – Eine Linie, an der nichts stand“ (Wanshou Energiezellen), Modul Business Model Transformation, Gruppe B.
Abgabe/Präsentation: **5. Januar 2027**.

## Ablauf in Kürze

1. Du nimmst dir ein Issue und trägst dich als **Assignee** ein. Ein Issue hat genau eine verantwortliche Person, andere helfen über Kommentare.
2. Du legst einen Branch an, der zum Issue passt (siehe unten).
3. Du committest klein und oft und hältst dich dabei an die Commit-Konvention.
4. Du öffnest einen Pull Request mit `Closes #<nr>`. **Eine andere Person** aus dem Team reviewt ihn, dann wird er mit *Squash & Merge* übernommen.
5. Was die Gruppe gemeinsam entscheidet (z. B. Wege oder Kriterien), wird **im Issue-Kommentar** festgehalten, nicht nur in WhatsApp oder Discord.

## Ordnerstruktur

| Ordner | Inhalt |
|---|---|
| `docs/` | Fallstudie (PDF), Aufgabenstellung, Zusatzquellen |
| `analyse/` | Arbeitsstände der Stränge (Geschäftsmodell, Markt, Technik, Stakeholder …) |
| `rechnung/` | Wirtschaftlichkeitsrechnung nach Anlage 7 (Tabellenmodell + Export) |
| `nachweise/` | Claim-Evidence-Register, KI-Entscheidungsprotokoll, Methodenbegründung |
| `dossier/` | Case-Dossier (Entscheidungsvorlage) |
| `praesentation/` | Folien, Sprechnotizen, Q&A-Vorbereitung |

Dateinamen sind klein geschrieben, ohne Leerzeichen und Umlaute, z. B. `analyse/vrio-wanshou.md`.

## Commit-Konvention

Wir verwenden [Conventional Commits](https://www.conventionalcommits.org/de/v1.0.0/):

```
<typ>(<scope>): <kurze Beschreibung im Imperativ>

[optional: Text mit dem Warum]

Refs #<issue>   oder   Closes #<issue>
```

### Typen

| Typ | Wann |
|---|---|
| `feat` | neuer Inhalt, z. B. ein Abschnitt, eine Analyse, ein Rechenblatt oder eine Folie |
| `fix` | Korrektur von Zahlen, Fakten, Quellenangaben oder Rechenfehlern |
| `refactor` | Umstrukturierung ohne inhaltliche Änderung |
| `style` | nur Formatierung, Rechtschreibung oder Layout |
| `docs` | README, CONTRIBUTING, Orga-Dokumente |
| `chore` | Sonstiges, z. B. Templates, Dateien verschieben, `.gitignore` |

### Scopes (= Arbeitsstränge und Bereiche)

| Scope | Bereich |
|---|---|
| `gm` | Geschäftsmodell & Fähigkeiten |
| `markt` | Markt, Kundschaft, Customer Journey |
| `tech` | Technologie & Operations |
| `fin` | Finanzen & Wirtschaftlichkeit (Rechnung) |
| `stake` | Kapitalmarkt & Stakeholder |
| `evidenz` | Evidenz, Quellen, Register, KI-Protokoll |
| `wege` | die drei Wege, Entscheidungsmatrix, Umsetzung |
| `dossier` | Case-Dossier (Zusammenführung, Redaktion) |
| `praes` | Präsentation |
| `orga` | Organisation, Repo |

### Regeln

- Die Beschreibung ist **auf Deutsch**, im Imperativ, ohne Punkt am Ende und höchstens ca. 72 Zeichen lang.
- In jedem Commit steht ein Issue-Bezug (`Refs #12`). Mit `Closes #12` wird das Issue beim Merge geschlossen.
- Ein Commit enthält eine inhaltliche Änderung. Zahlen und Text nicht in einem Riesen-Commit mischen.
- Wenn eine Zahl geändert wird, steht im Commit-Text **woher** sie kommt (Anlage oder Annahme).

### Beispiele

```
feat(fin): Zahlungsstrom Basisfall Übernahme mit 0/5/10 % Nebenwirkung

Refs #15
```

```
fix(fin): Abschreibung Modernisierung ab Investitionsjahr statt Jahr 1

Anlage 7b: "linear über 10 Jahre ab dem Jahr der Investition".
Closes #15
```

```
feat(gm): VRIO-Analyse der Fertigungsfähigkeiten ergänzen

Refs #5
```

```
fix(evidenz): Fundstelle Liquidität auf [Rusn26, Anlage 2a] korrigieren
```

## Branches

```
<typ>/<issue-nr>-<kurzbeschreibung>
```

Beispiele: `feat/15-grundrechnung-uebernahme`, `fix/15-abschreibung`, `docs/1-repo-setup`

`main` ist immer der abgestimmte Stand. Niemand pusht direkt auf `main`.

## Labels

- `strang: …` zeigt, zu welchem Arbeitsstrang ein Issue gehört.
- `aufgabe: 1` … `aufgabe: 6` zeigt die Vorbereitungsaufgabe aus dem Arbeitsauftrag.
- `nachweis` kennzeichnet Pflichtnachweise (Register, KI-Protokoll, Methodenbegründung).
- `gemeinsam` heißt: Die Gruppe muss das zusammen entscheiden, z. B. in einem Termin.
- `blockiert` heißt: Das Issue wartet auf ein anderes Issue.

## Quellen- und Zitierregeln (aus dem Arbeitsauftrag)

- Als Evidenz zählen **nur** das Datenpaket (Falltext + Anlagen 1–7) und die fünf zugelassenen Zusatzquellen. Keine Recherche zum Unternehmen oder zu ähnlichen Fällen.
- Zitiert wird im LNI-Stil, z. B. `[Rusn26, Anlage 4a]` oder `[Rusn26, Szene „Nachtschicht“]`.
- Werte der Finanzabteilung (Anlage 7) werden mit dem Vermerk **„konstruiert“** angegeben. Eigene Annahmen werden als solche gekennzeichnet.
- Jede Nutzung eines KI-Werkzeugs, die eine Entscheidung beeinflusst, kommt ins KI-Entscheidungsprotokoll.
- Wissen über ein vermutetes reales Vorbild ist **keine Evidenz**. Wir notieren es nur im Protokoll unter „Wiedererkennung“.
