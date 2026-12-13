> **Verantwortlich:** **[ergänzen: Wiki-Verantwortliche Person]** · **Stand:** 13.12.2026

Hier steht, wie die drei Scrum Teams des Innovation Hub (F-EA) zusammenarbeiten: wie ein Bedarf aufgenommen, bewertet, eingeplant und umgesetzt wird.

## Das Modell in Kürze

Level 3 (Yaso, Henning, Jens) setzt den Rahmen und entscheidet einmal im Quartal, was umgesetzt wird. Das Integration Team (Level 2) koordiniert die Teams. Drei Scrum Teams (Level 1) liefern im gemeinsamen 3-Wochen-Sprint: Supply Chain Tower, Data Team und AI-Architektur.

## Fünf Regeln

1. **Ein Eingang:** Jeder Bedarf an Data, AI-Architektur oder SCT kommt über das Anforderungsportal. Nur Betrieb, Störungen und Bugfixes gehen direkt ins Team.
2. **Klein oder groß:** Klein ist, was in einem Sprint, mit einem Team und ohne neue Daten machbar ist. Das plant der PO direkt ein. Alles andere wird bewertet und in der Quartalsplanung entschieden.
3. **Laufend ranken, einmal im Quartal entscheiden:** OKRs zuerst, im Quartal wird nicht getauscht.
4. **Ready vor Sprint:** Ein Feature geht erst ins Team, wenn es die Definition of Ready erfüllt. Datenbedarf geht mindestens einen Sprint vorher an das Data Team.
5. **Das Board gilt:** Abhängigkeiten sind Predecessor/Successor-Links, Risiken sind Issues. Was nicht im Board steht, ist nicht geplant.

## So läuft ein Bedarf

::: mermaid
graph LR
  A["Bedarf im Portal"] --> B{"klein oder groß?"}
  B -- klein --> C["PO plant Sprint ein"]
  B -- groß --> D["Steckbrief und Bewertung"]
  D --> E["Rangfolge im Portal"]
  O["OKRs aus Workpath"] --> Q["Quartalsplanung"]
  E --> Q
  Q --> F["Feature im Integration Board"]
  C --> S["Umsetzung im Sprint"]
  F --> S
  S --> R["Review und Abnahme"]
:::

## Wo finde ich was?

| Frage | Seite |
|---|---|
| Wer macht was, welches Team liefert was? | [01 Teams und Rollen](/01-Teams-und-Rollen) |
| Wie bringe ich einen Bedarf ein, wie wird bewertet und priorisiert? | [02 Bedarfe und Priorisierung](/02-Bedarfe-und-Priorisierung) |
| Wann ist ein Feature ready, wann done? Wie melde ich Abhängigkeiten? | [03 Umsetzung](/03-Umsetzung) |
| Welche Termine gibt es? | [04 Termine und Rituale](/04-Termine-und-Rituale) |
| Wie arbeite ich in Azure DevOps? | [05 Azure DevOps](/05-Azure-DevOps) |
| Sonderfall oder Begriff unklar? | [06 FAQ und Glossar](/06-FAQ-und-Glossar) |
| Steckbrief, Konzepte, Ticketvorlagen | [07 Vorlagen](/07-Vorlagen) |

## Ansprechpersonen

| Thema | Wer |
|---|---|
| Neuer Bedarf, Fragen zum Prozess | Jessica (Requirement Engineer) |
| Supply Chain Tower, Data Team, AI-Architektur | Chris, Barbara, Robin (Product Owner) |
| Quartalsplanung, Eskalationen | Yaso, Henning |
| Zugang und Einstellungen in Azure DevOps | **[ergänzen: Project Admin]** |
| Dieses Wiki | **[ergänzen: Wiki-Verantwortliche Person]** |

## Links

| Was | Link |
|---|---|
| Anforderungsportal | **[ergänzen: Link]** |
| Azure-DevOps-Projekt F-EA | **[ergänzen: Link]** |
| Integration Board | **[ergänzen: Link]** |
| Dashboard Integration Team | **[ergänzen: Link]** |
| SharePoint-Seite F-EAH | **[ergänzen: Link]** |
