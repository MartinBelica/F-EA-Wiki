> **Verantwortlich:** Jessica (Requirement Engineer) mit den POs · **Stand:** 13.12.2026

Ab der Einplanung ist der Weg für OKRs und große Bedarfe gleich: Das Feature wird im Integration Board vorbereitet, bis es ready ist, dann ans Team übergeben, in User Stories geschnitten und im Sprint umgesetzt. Kleine Bedarfe steigen direkt beim PO ein.

[[_TOC_]]

## Fünf Schritte

::: mermaid
graph LR
  A["1 Anforderung einbringen"] --> B["2 Feature im Integration Board"]
  B --> C["3 Vorbereiten bis ready"]
  C --> D["4 Übergabe ans Team"]
  D --> E["5 Stories schärfen und umsetzen"]
  E --> F["Review und Abnahme"]
:::

| Schritt | Wer macht was | Wo |
|---|---|---|
| 1 Anforderung einbringen | Anforderer bringt Anforderung und Fachkonzept ein, RE nimmt sie entgegen | Portal; OKRs aus der Quartalsplanung |
| 2 Feature anlegen | RE legt das Feature an, PO prüft den Bezug zu den OKRs | Integration Board, Spalte „Eingang“ |
| 3 Vorbereiten bis ready | RE klärt Daten, Schnittstellen und Abhängigkeiten; Entwickler:innen erarbeiten das technische Konzept; PO nimmt nach der Definition of Ready ab | „In Klärung“, dann „Ready“ |
| 4 Übergabe ans Team | RE stellt das Feature in der Sprintplanung vor, POs verteilen und schneiden mit dem Team User Stories | Sprintplanung Integration Team und Team |
| 5 Umsetzen | Team schärft, schätzt und setzt die Stories um; PO verantwortet Sprintziel und Abnahme | Team-Board, Review zentral |

## Definition of Ready

**Feature** (prüft der RE, nimmt der PO ab; Spalte „Ready“, Tag `feature-ready`)

- [ ] Fachkonzept verlinkt und vom Business Owner bestätigt, Akzeptanzkriterien in der Beschreibung
- [ ] Daten und Schnittstellen geklärt, Datenbedarf beim Data Team angemeldet
- [ ] Abhängigkeiten als Predecessor verlinkt und eingeplant, Risiken als Issue erfasst
- [ ] Technisches Konzept skizziert und verlinkt
- [ ] Effort grob geschätzt, Start und Target Date gesetzt
- [ ] Related-Link zur Maßnahme (OKR) oder begründete Ausnahme, Area Path des liefernden Teams

**User Story** (prüft das Team mit dem PO; Spalte „Bereit“)

- [ ] Story-Satz „Als … möchte ich …, damit …“ und prüfbare Akzeptanzkriterien (kein Tag `ac-offen`)
- [ ] Story Points geschätzt, passt in einen Sprint, einzeln lieferbar und testbar
- [ ] Abhängigkeiten verlinkt, Vorgänger fertig oder früher im selben Sprint

## Definition of Done

**User Story** (prüft das Team, Abnahme durch den PO im Review)

- [ ] Akzeptanzkriterien erfüllt
- [ ] Code im Vier-Augen-Prinzip geprüft **[ergänzen: Review-Regel je Team]**
- [ ] Automatisierte Tests laufen, läuft in der vereinbarten Umgebung **[ergänzen: Umgebung]**
- [ ] Technisches Konzept und Betriebsdokumentation aktualisiert, falls betroffen; bekannte Fehler als Bug erfasst

**Bug:** Fehler nachvollzogen (Repro Steps), Ursache behoben und mit Test abgesichert, Behebung von Melder:in oder PO bestätigt.

**Feature:** alle Stories und Bugs geschlossen oder bewusst verschoben, Akzeptanzkriterien im Review abgenommen, Konzepte entsprechen dem Stand, Nachfolger-Teams und OKR-Owner informiert, zugehörige Issues geschlossen.

**Zusätzlich je Team**

| Team | Ergänzung |
|---|---|
| Supply Chain Tower | Oberfläche mit dem Fachbereich abgestimmt, technisches Konzept aktualisiert |
| Data Team | Datenqualitätsprüfungen umgesetzt und dokumentiert, Datenprodukt beschrieben (Inhalt, Aktualität, Zugriff, Ansprechperson) |
| AI-Architektur | Evaluation dokumentiert (Testdatensatz, Metriken, Ergebnis), Modell, Prompt-Version und Konfiguration festgehalten, Kosten je Anfrage geschätzt |

Die Checklisten stehen auch im Board: **Zahnrad → Columns → Definition of done** der jeweiligen Spalte.

## Abhängigkeiten und Datenbedarf

- **Immer als Predecessor/Successor**, nie nur als Related oder im Gespräch, und zwar sobald bekannt, spätestens im Integrations-Weekly. Anlegen: **Related Work → Add link → Existing item**, Linktyp Predecessor oder Successor.
- **Sehen:** Delivery Plan des Integration Teams, Reiter **Links** am Ticket, Abfrage „Abhängigkeiten offen“.
- **Datenbedarf:** Der RE erkennt Datenlücken schon in der Anforderungsphase. Der Bedarf geht mindestens einen Sprint vor dem Sprint, in dem die Daten gebraucht werden, als Ticket an das Data Team ([Vorlage](/07-Vorlagen)). Jessica und Barbara stimmen den Aufwand ab, dann das Integrations-Weekly. Das Feature des Data Teams ist Predecessor des nutzenden Features, die Stories legt das Data Team selbst an.

## Blocker, Risiken, Eskalation

| Fall | So geht's |
|---|---|
| Story blockiert | State **Blocked**, Spalte „Blockiert“, Link auf die Ursache |
| Feature, Bug, Task blockiert | Tag `blocked`, Link auf die Ursache; bewusst zurückgestellt zusätzlich `on-hold` |
| Risiko oder Hindernis | Issue mit Tag `risiko` (droht) oder `impediment` (eingetreten), Due Date, Assigned To, Related zum Feature. Der RE erfasst, der PO steuert die Gegenmaßnahme |

Eskalation: erst im Team (PO entscheidet), dann im Integrations-Weekly (POs, Jessica empfiehlt), zuletzt Yaso und Henning, zügig und mit Eintrag im [Entscheidungslog](/09-Entscheidungslog).

## Abnahme und Abschluss

- **Review zentral** am Sprintende: Teams zeigen Ergebnisse, Anforderer geben Feedback. Abgenommene Stories gehen auf Closed, Feedback wird zu neuen Stories.
- **Feature abschließen:** Der PO schließt das Feature, wenn alle Stories fertig und die Akzeptanzkriterien abgenommen sind.
- **Übergabe in den Betrieb:** Betriebsverantwortung und Abnahme-Checklisten werden bis März 2027 festgelegt **[ergänzen]**. Bis dahin gilt die Definition of Done des Features.
