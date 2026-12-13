> **Verantwortlich:** Yaso · **Stand:** 13.12.2026

Drei autonome Scrum Teams liefern Datenprodukte, digitale Lösungen und KI-Anwendungen mit messbarem Mehrwert für den Einkauf. Bisher kamen Anforderungen über viele Kanäle in Teams mit eigenen Prioritäten, und Abhängigkeiten, vor allem zum Data Team, wurden zu spät erkannt. Das Modell macht sie früh sichtbar und steuert sie über eine gemeinsame Planung.

[[_TOC_]]

## Drei Ebenen

| Ebene | Wer | Aufgabe |
|---|---|---|
| Level 3: Steuerung | Yaso, Henning, Jens | Jahresziele und Headlines (Jens), OKRs, Vorpriorisierung, Kapazität, Gewichte der Bewertung; Quartalsplanung und Eskalationen (Yaso, Henning) |
| Level 2: Integration Team | POs der drei Teams, Jessica (RE), Yaso, Henning | gemeinsames Backlog auf die Teams verteilen, Abhängigkeiten und Risiken wöchentlich prüfen, Ressourcenkonflikte lösen |
| Level 1: Scrum Teams | Supply Chain Tower, Data Team, AI-Architektur | liefern parallel im 3-Wochen-Sprint |

::: mermaid
graph TB
  L3["Level 3: Yaso, Henning, Jens"] --> L2["Level 2: Integration Team"]
  L2 --> T1["Scrum Team 1: Supply Chain Tower"]
  L2 --> T2["Scrum Team 2: Data Team"]
  L2 --> T3["Scrum Team 3: AI-Architektur"]
  T2 -.->|Datenprodukte| T1
  T2 -.->|Datenprodukte| T3
:::

## Rollen

| Rolle | Wer | Aufgaben | Entscheidet |
|---|---|---|---|
| Anforderer, Business Owner | fachlich Verantwortliche je Bedarf im Fachbereich | meldet im Portal, liefert Steckbrief und Fachkonzept, beantwortet Rückfragen, nimmt im Review ab | Inhalt und Nutzen des Bedarfs |
| Requirement Engineer (RE) | Jessica | prüft den Eingang, sortiert klein oder groß, bewertet mit Fachseite und Team, klärt Daten und Schnittstellen vor Sprintbeginn, legt Features an, moderiert die Integrationstermine | Gate 1 und Gate 2; empfiehlt Prioritäten, entscheidet sie nicht |
| Product Owner | Chris (Team 1), Barbara (Team 2), Robin (Team 3) | Backlog und Sprintziel des Teams, kleine Bedarfe in den Team-Puffer, Datenbedarf früh anmelden, vertritt das Team im Integration Team | Was und Wann der Umsetzung im Team |
| Scrum Master | Ole (Team 2), Robin (Team 3), **[ergänzen: Team 1]** | moderiert Sprintplanung, Daily und Retro, beseitigt Hindernisse | – |
| Entwickler:innen | interne und externe Entwickler:innen der Teams | technisches Konzept, Umsetzung, Test, betriebsfähige Übergabe | technische Umsetzung |
| Level 3 | Yaso, Henning, Jens | Rahmen setzen, nicht durchsteuern; Eskalationen zügig entscheiden, sonst steht der Sprint | Quartalsplanung, Eskalationen |

**Abgrenzungen**

- **Prioritäten:** Jessica empfiehlt nach Machbarkeit, Abhängigkeiten und Datenverfügbarkeit, die POs entscheiden. Bei starker Uneinigkeit entscheiden Yaso und Henning.
- **Feature und Stories:** Der RE legt das Feature an und erarbeitet mit Architekt:innen und Entwickler:innen das Konzept. Danach übernimmt der PO und schneidet mit dem Team die User Stories.
- **Technisches Konzept:** Der RE verantwortet Vollständigkeit und Qualität, die Entwickler:innen erarbeiten es (beim SCT Tobi).
- **Jessica** gehört zu Team 3, arbeitet als RE aber teamübergreifend.
- **Yaso und Henning** setzen im Integration Team den Rahmen und entscheiden Eskalationen; die Verteilung auf die Teams entscheiden die POs. Perspektivisch gehen sie aus den Terminen des Integration Teams heraus.

## Die drei Teams

| | Team 1: Supply Chain Tower | Team 2: Data Team | Team 3: AI-Architektur |
|---|---|---|---|
| Mitglieder | Chris (PO), Stefan H., Dennis, Luke, Vanessa, 2 externe Entwickler:innen | Barbara (PO), Ole (SM), Max, Johannes, Stefan B. | Robin (PO und SM), Jessica (RE), 6 externe Entwickler:innen |
| Aufgaben | Anforderungen aus dem Einkauf, Use Cases und Frontend, Testsupport, Nutzerfeedback | bereichsübergreifende Anforderungen, Datenprodukte aus der Datenstrategie, Schnittstellen, Betrieb der Datenprodukte, kurzfristige Anfragen | technologische Basis und Capabilities (auch für SCT), Use Cases wie Talk2Einkauf und Claim Agent, Deployment und Betrieb über den GenAI Hub |
| Plattform | Supply Chain Tower | Foundry, Power BI; Umstieg auf Databricks geplant | GenAI Hub |
| Area Path | `F-EA\F-EAH SCT Team` | `F-EA\F-EAH Data Team` | `F-EA\F-EAH AI Team` |
| Board | **[ergänzen: Link]** | **[ergänzen: Link]** | **[ergänzen: Link]** |
| Daily, Refinement | **[ergänzen]** | **[ergänzen]** | **[ergänzen]** |
| Optionale Tickettypen | **[ergänzen]** | Epic, Bug, Task | **[ergänzen]** |

Das Data Team ist an fast jedem Use Case beteiligt: Anforderungen aus SCT, AI-Architektur und Fachbereich treffen dort gebündelt auf. Datenbedarf geht deshalb mindestens einen Sprint vorher als Ticket an das Data Team, Barbara nimmt ihn an. KI-Capabilities liefert die AI-Architektur als Feature mit Predecessor-Link.

## Einführung

| Zeitraum | Schritt |
|---|---|
| Okt 2026 | Kick-off Integration Team, Start im neuen Modell, Integration Board |
| Nov 2026 | Umzug von Jira auf Azure DevOps, Vorlagen, Rollenprofile |
| Dez 2026 – Jan 2027 | Rollen befähigen, Priorisierung auf Level 3 verankern, OKR- und Quartalsplanung, SharePoint-Seite |
| Feb – März 2027 | Betriebsverantwortung und Abnahme-Checklisten, Retro zum Modell, Übergabe an die Teams |

Martin und Luisa begleiten die Einführung in bestehenden Terminen, mit Coaching und Vorlagen.

**Offen:** Business Owner bei Talk2Einkauf (Robin übergibt ab Januar/Februar 2027 an Stefan); Umbenennung der Rolle RE; Zeitanteil von Jessica als RE neben Claim und Vergabe-Workspace **[ergänzen]**.
