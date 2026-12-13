> **Verantwortlich:** **[ergänzen: Project Admin]** · **Stand:** 13.12.2026

Alle drei Teams arbeiten im gemeinsamen Projekt **F-EA** **[ergänzen: Link]**, jedes in seinem Area Path: `F-EA\F-EAH SCT Team`, `F-EA\F-EAH Data Team`, `F-EA\F-EAH AI Team`. Sprints heißen `Snn (KWxx-KWyy)`. Das Integration Team sieht die Features aller Teams.

[[_TOC_]]

## Tickets

![Tickettypen und Links](/.attachments/Tickettypen_und_Links_Ebenen.png =1200x)

| Typ | Nutzung | Wofür | Legt an | Pflichtfelder |
|---|---|---|---|---|
| Ziel, Maßnahme | Pflicht | OKR des Quartals, aus Workpath | OKR-Owner per Import | Kürzel (Z01, Z01.1), Assigned To, Target Date, Tag `OKR-JJJJ-Qn`; Maßnahme mit Start- und Zielwert |
| Epic | optional | Klammer über die Features eines Vorhabens | PO | Titel, Area Path |
| Feature | Pflicht | ein Ergebnis, genau ein Team | RE | Description, Area Path, Priority, Related zur Maßnahme; bei ready Effort, Start und Target Date |
| User Story | Pflicht | Umsetzung, passt in einen Sprint | Team mit PO | Story-Satz, Acceptance Criteria, Parent; vor dem Sprint Story Points, Sprint, Assigned To |
| Bug | optional | Fehler, Child des Features | alle | Repro Steps, Severity, Priority, Parent |
| Task | optional | Unteraufgabe einer Story | Entwickler:in | Titel |
| Issue | Pflicht | Risiko oder Hindernis | RE, alle dürfen | Tag `risiko` oder `impediment`, Due Date, Assigned To, Related |

**Titel** beschreiben ein Ergebnis, kein Tun: „Lieferantenscore im Supply Chain Tower anzeigen“ statt „Backend Score“, „Export bricht ab bei mehr als 10.000 Zeilen“ statt „Fehler Export“. Beschreibungen füllst du mit den [Ticketvorlagen](/07-Vorlagen).

**Status:** User Story New → Active → In Acceptance → Closed (Closed setzt der PO). Bug New → Active → Resolved → Closed. Feature New → Active (erste Story im Sprint) → Closed. Issue Active → Closed mit einem Satz zur Lösung. **Removed** nur mit Begründung, gelöscht wird nichts. **Assigned To** ist genau eine Person: beim Feature bis ready der RE, danach der PO.

## Links

| Linktyp | Bedeutung | Beispiel |
|---|---|---|
| Parent / Child | gehört zu | Ziel → Maßnahme, Epic → Feature → Story → Task |
| Related | hängt inhaltlich zusammen | Maßnahme ↔ Feature, Issue ↔ Feature |
| Predecessor / Successor | muss vorher fertig sein | Abhängigkeiten zwischen Teams |
| Wiki page | verweist aufs Wiki | Feature ↔ Fachkonzept |

Merksatz: Hierarchie über Parent/Child, Abhängigkeit über Predecessor/Successor, alles andere über Related. Commits und Pull Requests verknüpfst du mit `#<ID>` in der Nachricht, auch aus Repos in anderen Projekten der Organisation.

## Tags

Klein geschrieben, mit Bindestrich. Neue Tags führt nur das Integration Team ein.

| Tag | Bedeutung | Karte |
|---|---|---|
| `feature-ready` | Feature erfüllt die Definition of Ready | grün |
| `blocked` | niemand kann weiterarbeiten (Stories nutzen den State Blocked) | rot |
| `on-hold` | bewusst zurückgestellt | grau |
| `ac-offen` | Akzeptanzkriterien fehlen | gelb |
| `duplikat-pruefen` | mögliche Dublette | orange |
| `risiko`, `impediment` | Art des Issues | |
| `tech-debt`, `betrieb` | technische Arbeit aus dem Team, Betrieb im Data Team | |
| `OKR-JJJJ-Qn` | Quartal von Ziel und Maßnahme | |

Aus der Migration noch abzuarbeiten: `beschreibung-offen` (Kontext nachtragen oder schließen), `sp-aus-tshirt` (Story Points neu schätzen), `spillover-Snn` (in der Sprintplanung bestätigen).

## Boards

Eine Spalte ist die Sicht eines Boards, der State gilt im ganzen Projekt: Wer eine Karte zieht, ändert den State.

| Integration Board (Features) | State | Zieht |
|---|---|---|
| Eingang | New | RE |
| In Klärung | New | RE |
| Ready | New, Tag `feature-ready` | RE, Abnahme durch PO |
| In Umsetzung | Active | PO |
| Abgeschlossen | Closed | PO |

| Team-Board (Stories, Bugs) | State |
|---|---|
| Backlog | New |
| Bereit | New, Definition of Ready erfüllt |
| In Arbeit | Active |
| Blockiert | Blocked (Bugs: Active) |
| Review | In Acceptance (Bugs: Resolved) |
| Fertig | Closed |

Die Zahl im Spaltenkopf ist das WIP-Limit: Wird sie rot, erst fertig machen, dann neu anfangen. Weitere Sichten: OKR-Board (Ziele und Maßnahmen), Taskboard unter Sprints, Delivery Plan (Features je Team auf einer Zeitleiste mit Abhängigkeiten).

| Aufgabe | So geht's |
|---|---|
| Stories einem Feature zuordnen | Backlog → **View options → Mapping**, Story aufs Feature ziehen |
| Stories in einen Sprint planen | Backlog → **View options → Planning**, Story auf den Sprint ziehen |
| Kapazität pflegen | **Sprints → Capacity** |
| Eigene Abfrage | **Boards → Queries → New query**, unter My Queries speichern; gemeinsame Abfragen legt nur das Integration Team an |

| Dashboards und Abfragen | Link |
|---|---|
| Dashboard Integration Team | **[ergänzen]** |
| OKR-Ansicht | **[ergänzen]** |
| Team-Dashboards | **[ergänzen]** |
| Abfragen „Abhängigkeiten offen“, „Blockiert und on-hold“ | **[ergänzen]** |

## Administration

Änderungen an Prozess, Tickettypen, Spalten und Tags stimmt das Integration Team vorher ab und trägt sie ins [Entscheidungslog](/09-Entscheidungslog) ein.

| Aufgabe | So geht's |
|---|---|
| Sprints anlegen (je Quartal) | **Project settings → Project configuration → Iterations → F-EA → New child**, Montag bis Sonntag lückenlos; dann je Team unter **Team configuration → Iterations** auswählen. Fehlen noch: S19 bis S22 |
| Team-Einstellungen | Areas: eigener Area Path, Team Integration mit „Include sub areas“; Iterationen: F-EA; Bugs werden wie Requirements geführt |
| Kartenfarben, Ticketvorlagen | **Board → Zahnrad → Styles**; **Team configuration → Templates** |
| Rechte | Project Administrators: **[ergänzen: Project Admin]**; Team Administrators: PO je Team; Contributors: Teams, POs, RE; Stakeholder (lesen, kommentieren): Fachbereich und Level 3 bei Bedarf |
| Wöchentlich prüfen | Tickets ohne Parent, ohne Area Path, blockiert ohne Link |
| Person kommt oder geht | Zugang, Team zuordnen, aufs Wiki hinweisen; beim Gehen offene Tickets umhängen |

**Stand der Migration (Okt./Nov. 2026):** Workpath, Jira „EBA“ (Data Team) und „GenAI-CC-Supply-Chain-Tower“ (SCT) sind übertragen, „GenAI-CC-FEAH-IaDE-DevOps“ (AI Team): **[ergänzen: Stand]**. Alte Epics wurden Features, Anforderungen User Stories; am Ende jeder Beschreibung steht die Herkunft mit alter ID. Die `mig-…`-Tags sind seit 24.11.2026 entfernt. Offen: Feld „Anforderer“ aus Jira nachziehen **[ergänzen: Entscheidung Feld oder Tag]**; Repos und Pipelines im alten Projekt **[ergänzen: Team]** bleiben dort, dessen Boards werden abgeschaltet (**Project settings → Overview → Boards: Off**); alte Boards nur noch lesen ab **[ergänzen: Datum]**.
