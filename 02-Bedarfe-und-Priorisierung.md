> **Verantwortlich:** Jessica (Requirement Engineer) mit Yaso und Henning · **Stand:** 13.12.2026

Alle Bedarfe an Data, AI-Architektur und SCT kommen über das Anforderungsportal. Kleine Bedarfe plant der PO direkt ein. Große Bedarfe werden bewertet, laufend gerankt und einmal im Quartal in der Quartalsplanung entschieden.

[[_TOC_]]

## Drei Wege

| | OKRs | Anforderungsportal | Betrieb und Bugfixes |
|---|---|---|---|
| Was | Ziele und Key Results von F-EA und den Teams | alle Bedarfe an Data, AI-Architektur und SCT | Bugfixes, Störungen, Betrieb |
| Rhythmus | quartalsweise | laufend | sofort |
| Wo | Workpath, als Bedarf ins Portal überführt | Portal, dann Azure DevOps | direkt im Team |
| Bewertung | im OKR-Prozess | große Bedarfe mit der Formel | keine |
| Kapazität | Topf 2 | klein: Topf 1, groß: Topf 2 | Topf 1 |

Ein Zyklus, ein Eingang, ein Abgleich: Fristen richten sich nach dem OKR-Quartal, alles geht über das Portal ein, final priorisiert wird in der Quartalsplanung.

## Bedarf melden

1. **Melden:** Im Anforderungsportal **[ergänzen: Link]** die Pflichtfelder ausfüllen: Titel, Problem, Ziel, Nutzen, Fachbereich, Ansprechperson, Größe, Zielteam. Die Eingangsbestätigung kommt sofort. Bis das Portal live ist: **[ergänzen: Übergangsweg]**.
2. **Klären:** Jessica prüft in ca. 5 Arbeitstagen, stellt Rückfragen und ordnet klein oder groß zu.
3. **Bei großen Bedarfen** den [Projektsteckbrief](/07-Vorlagen/07.1-Projektsteckbrief) liefern. Er ist die Grundlage der Bewertung. Nach „ist eingeplant“ folgt das [Fachkonzept](/07-Vorlagen/07.2-Fachkonzept) bis zur genannten Frist.
4. **Stand verfolgen:** im Portal; in der Umsetzung Rückfragen beantworten und im Review abnehmen.

Kein Eingang sind Anfragen direkt an Entwickler:innen oder POs, Wünsche im Daily oder Chat und Nebensätze in Lenkungskreisen.

**Was einen Bedarf stark macht:** Problem und Nutzen mit Zahlen (wer, wie oft, was kostet es heute); Termine mit Verbindlichkeit (fest heißt Gesetz, Vertrag oder Gremium); eine erste nutzbare Ausbaustufe, denn kleiner geschnittene Bedarfe werden früher eingeplant; benötigte Daten, Teams und Partner. Beschreibe, was erreicht werden soll, nicht, wie es gebaut wird.

## Klein oder groß

| | Klein | Groß |
|---|---|---|
| Woran erkennbar | in einem Sprint machbar **und** nur ein Team **und** keine neuen Daten | mindestens eine der drei Fragen mit „nein“ |
| Weg | Portal → RE → PO → Team | Portal → RE → Steckbrief → Bewertung → Rangfolge → Quartalsplanung |
| Kapazität | Topf 1: Team-Puffer | Topf 2: Quartalskapazität |
| Rückmeldung | „für Sprint X eingeplant“ | „ist eingeplant“ (Team, Quartal, Fertigtermin) oder „bewertet, nicht eingeplant“ |

Große Bedarfe über mehr als ein Quartal oder mehrere Teams werden als OKR geführt und in Quartalsscheiben geschnitten.

## Gates und Fristen

::: mermaid
graph LR
  M["Bedarf melden"] --> E["Eingang: RE prüft"]
  E --> G1{"Gate 1: klein oder groß?"}
  G1 -- klein --> P["PO plant ein, Topf 1"]
  G1 -- groß --> S["Steckbrief"]
  S --> G2["Gate 2: bewertet"]
  G2 --> R["laufende Rangfolge"]
  R --> G3{"Gate 3: Quartalsplanung"}
  G3 -- eingeplant --> U["Umsetzung, Topf 2"]
  G3 -- nicht eingeplant --> R
:::

| Gate | Erreicht, wenn … | Wer | Wann |
|---|---|---|---|
| Eingang | Pflichtfelder vollständig | RE | ca. 5 Arbeitstage nach Eingang |
| Gate 1 sortiert | Größe bestätigt, Team zugeordnet, Bezug zu OKR geprüft | RE, unklare Fälle im Integrations-Weekly | wöchentlich |
| Gate 2 bewertet | Steckbrief angenommen, alle fünf Faktoren bewertet und begründet | RE mit Fachseite und Team | laufend |
| Gate 3 eingeplant | Team, Quartal und Topf 2 zugeordnet, Feature angelegt, Anforderer mit Frist für das Fachkonzept informiert | Yaso, Henning | quartalsweise |

| Vor Quartalsstart | Was |
|---|---|
| ca. 8 Wochen | große Bedarfe, die OKR-Kandidat werden sollen, sind bekannt |
| ca. 4 Wochen | Stichtag Bewertung: Steckbrief liegt vor und ist bewertet, sonst Folgequartal |
| ca. 3 Wochen | Quartalsplanung |
| ca. 2 Wochen | Rückmeldung an alle Anforderer |

## Bewertung

### Formel

**WSJF = Cost of Delay ÷ Komplexität**

**Cost of Delay = 50 % × Nutzen + 25 % × Zeitkritikalität + 25 % × Risikoreduktion und Befähigung**

**Komplexität = ⅔ × Lieferaufwand + ⅓ × Team-Abhängigkeiten**

| Faktor | Leitfrage | Schätzt |
|---|---|---|
| Nutzen | Wie wertvoll für Nutzer:innen, Einkauf und Unternehmen? | Anforderer mit RE |
| Zeitkritikalität | Was kostet es, wenn es ein Quartal später kommt? | Anforderer mit RE |
| Risikoreduktion und Befähigung | Senkt es ein Risiko oder ermöglicht es anderes? | RE mit den POs |
| Lieferaufwand | Wie viele Team-Sprints über alle Teams, technische Schwierigkeit eingerechnet? | PO mit dem Team |
| Team-Abhängigkeiten | Wie viele Teams und Partner, wie stark abhängig? | RE mit den POs |

Jeder Faktor bekommt eine ganze Zahl von 1 bis 5 und einen Satz Begründung. Das Portal rechnet den Score (0,2 bis 5,0) und aktualisiert die Rangfolge sofort. Ein Team-Sprint ist die volle Kapazität eines Teams für einen Sprint.

### Skalen

| Stufe | Nutzen | Zeitkritikalität | Risikoreduktion und Befähigung |
|---|---|---|---|
| 1 | keine spürbare Verbesserung | kein Zeitbezug | weder Risiko noch Befähigung |
| 2 | kleine Nutzergruppe oder seltener Ablauf etwas besser | früher wäre schön, später kostet kaum etwas | kleines Risiko sinkt oder ein Feature wird einfacher |
| 3 | Kernnutzergruppe oder häufiger Ablauf deutlich besser | ein Quartal später kostet spürbar Nutzen oder blockiert ein Vorhaben | mittleres Risiko sinkt oder ein weiteres Vorhaben wird möglich |
| 4 | viele profitieren stark oder ein OKR wird direkt unterstützt | fester Termin in den nächsten zwei Quartalen | hohes Risiko sinkt deutlich oder Voraussetzung für mehrere Vorhaben |
| 5 | grundlegende Wirkung auf Effizienz, Entscheidungen oder Ergebnis des Einkaufs | fester Termin im nächsten Quartal, Verzug schadet | Compliance-Risiko entfällt oder die Roadmap hängt daran |

| Stufe | Lieferaufwand | Team-Abhängigkeiten |
|---|---|---|
| 1 | bis 1 Team-Sprint | ein Team allein, kein Partner |
| 2 | 2 bis 3 Team-Sprints | ein Team und eine einzelne Zulieferung, etwa ein Datenprodukt |
| 3 | 4 bis 6 Team-Sprints | zwei Teams oder ein Partner beteiligt |
| 4 | 7 bis 12 Team-Sprints | alle drei Teams oder ein Partner im kritischen Pfad |
| 5 | über 12: vorher in Ausbaustufen schneiden | alle drei Teams und mehrere Partner |

Die Stufen 1 und 5 stammen aus dem Konzept, 2 bis 4 sind ein Vorschlag.

### Spielregeln

- **Ohne Begründung gilt eine Zahl als nicht vergeben.** Im Zweifel beim Wert die niedrigere, bei der Komplexität die höhere Stufe.
- **Fest ist nur ein Termin von außen.** „Es ist dringend“ allein ergibt höchstens eine 2.
- **Vergleichen statt messen:** „Mehr oder weniger als Referenz-Bedarf X?“
- **Bei Lieferaufwand 5** wird die erste Ausbaustufe bewertet, nicht das Gesamtvorhaben.
- **Höchstens 30 Minuten** je Bewertung, Fachseite und Team gemeinsam.

### Beispiel

Erfundene Bedarfe. N Nutzen, Z Zeitkritikalität, R Risikoreduktion, L Lieferaufwand, T Team-Abhängigkeiten.

| Bedarf | N | Z | R | L | T | WSJF | Rang |
|---|---|---|---|---|---|---|---|
| E Frühwarnliste Lieferantenausfälle | 3 | 5 | 3 | 1 | 1 | **3,50** | 1 |
| A Datenbasis Vertragsdaten | 3 | 3 | 5 | 2 | 2 | **1,75** | 2 |
| D Wissensassistent Einkaufsrichtlinien | 3 | 2 | 2 | 2 | 1 | **1,50** | 3 |
| B Lieferantenscore im SCT | 4 | 3 | 2 | 3 | 3 | **1,08** | 4 |
| C Assistent für Ausschreibungstexte | 4 | 2 | 2 | 4 | 3 | **0,82** | 5 |

Rechenweg für A: Cost of Delay 0,50 × 3 + 0,25 × 3 + 0,25 × 5 = 3,50; Komplexität ⅔ × 2 + ⅓ × 2 = 2,00; WSJF 3,50 ÷ 2,00 = 1,75.

- **Klein und dringend schlägt groß und wertvoll:** E hat einen festen Termin und wenig Aufwand.
- **Befähigung zählt:** A hat weniger Nutzen als B und C, andere Vorhaben brauchen aber seine Daten.
- **Abhängigkeiten kosten, Schneiden hilft:** Mit einem Team allein käme B auf 1,39. C als erste Ausbaustufe (Lieferaufwand 2, Abhängigkeiten 2) steigt auf 1,25.

### Gewichte

- Level 3 legt die Gewichte fest und ändert sie im Portal nur zur nächsten Quartalsplanung. Je Gruppe ergeben sie 100 %. Leitplanken (Vorschlag): Wertfaktoren 15 bis 60 %, Komplexitätsfaktoren 25 bis 75 %.
- **Kalibrieren mit dem Paarvergleich:** Je Paar festlegen, welcher Faktor wichtiger ist (1 gleich, 2 leicht, 3 etwas, 5 deutlich, 9 extrem). „Nutzen leicht wichtiger als die beiden anderen“ ergibt 50 / 25 / 25 %, „Lieferaufwand leicht wichtiger als Abhängigkeiten“ ⅔ / ⅓.
- **Prüfen mit Referenzen:** Die Runde reiht fünf bis acht bewertete Bedarfe ohne Blick auf den Score. Stimmt die Formel zu mindestens 0,8 überein (Rangkorrelation), gelten die Gewichte.
- Gewichte werden nie für einen einzelnen Bedarf geändert. Wer etwas gegen den Score vorziehen will, begründet das in der Quartalsplanung.
- Die frühere Rechnung mit sieben Faktoren lässt sich im Portal je Bedarf als erweiterte Berechnung zuschalten. Standard ist die Formel oben.

## Quartalsplanung

### Zwei Töpfe, drei Regeln

| Topf | Wofür | Umfang | Verteilt |
|---|---|---|---|
| Topf 1: Team-Puffer | Bugs, Betrieb, kleine Bedarfe | 20 % je Sprint (Startwert Q1 2027) | der PO; ist er voll, rutscht Kleines in den nächsten Sprint, Ungenutztes geht in Topf 2 |
| Topf 2: Quartalskapazität | OKRs und große Bedarfe | ca. 80 % | Yaso und Henning in der Quartalsplanung |

- **Laufend ranken, einmal im Quartal entscheiden.** Jede Bewertung ändert die Rangfolge, eingeplant wird nur in der Quartalsplanung.
- **OKR zuerst.** Zugesagte OKRs haben Vorrang, danach folgen die Ränge aus dem Portal.
- **Kein Tausch im Quartal.** Neues geht ins Ranking und kann erst im nächsten Quartal Laufendes verdrängen.

### Ablauf

2 bis 3 Stunden vor Quartalsbeginn, statt der Sprintplanung des Integration Teams. Lead: Yaso und Henning, dazu die POs und Jessica.

1. **Rahmen:** zugesagte OKRs, Kapazität je Team mit Abwesenheiten, bekannte Abhängigkeiten.
2. **OKRs zuerst** in Topf 2.
3. **Ränge auffüllen:** Die Restkapazität geht in der Reihenfolge der Rangfolge an große Bedarfe, je Team aufsummiert.
4. **Abhängigkeiten prüfen:** Das Data Team liefert Daten mindestens einen Sprint früher.
5. **Schneiden statt quetschen:** Passt ein Bedarf nicht, wird eine erste Ausbaustufe geprüft, sonst bleibt er „bewertet, nicht eingeplant“.
6. **Festhalten:** Team, Quartal, Fertigtermin, ggf. OKR-Verknüpfung, Feature anlegen; Abweichungen von der Rangfolge im Ticket begründen.

Beispiel: Nach den OKRs sind je Team noch 2,0 Team-Sprints frei.

| Rang | Bedarf | braucht | Ergebnis |
|---|---|---|---|
| 1 | E | SCT 1,0 | ist eingeplant |
| 2 | A | Data 1,5 | ist eingeplant |
| 3 | D | AI 1,5 | ist eingeplant |
| 4 | B | SCT 2,0, Data 0,5 | SCT hat nur noch 1,0 frei: Ausbaustufe prüfen, sonst nicht eingeplant |
| 5 | C | AI 3,0 | AI hat nur noch 0,5 frei: bewertet, nicht eingeplant |

Danach bekommt jeder Anforderer seine Rückmeldung im Portal. Nicht Eingeplantes bleibt bewertet und tritt im nächsten Quartal wieder an. Am Quartalsende prüfen POs, Yaso und Henning den Verbrauch beider Töpfe.

### OKR-Takt am Beispiel Q1 2027

| Termin | Schritt | Wer |
|---|---|---|
| 05.11.2026 | Headlines | Jens |
| 16. bis 18.11.2026 | OKR-Workshop, Entwürfe, Abstimmung L2 | OKR-Owner, L2 |
| 04.12.2026 | Finalisierung | Jens |
| 04. bis 11.12.2026 | OKRs ins Portal überführen | OKR-Owner |
| 07. bis 11.12.2026 | Quartalsplanung | Yaso, Henning |
| 16.12.2026 | Commitment | alle |
| 01.01.2027 | Quartalsstart | Teams |

Termine Q2 2027: **[ergänzen]**.

**OKRs in Azure DevOps:** Workpath ist führend, Azure DevOps spiegelt per Import Ziele (Kürzel Z01) und Key Results als Maßnahmen (Z01.1), Nummern je Quartal neu, Tag `OKR-JJJJ-Qn`. Maßnahme und Feature sind nur über Related verbunden; ein Feature kann auf mehrere Maßnahmen einzahlen. Den Fortschritt überträgt der OKR-Owner monatlich in die Discussion der Maßnahme.
