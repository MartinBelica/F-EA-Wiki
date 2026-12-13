> **Verantwortlich:** Jessica (Requirement Engineer) · **Stand:** 13.12.2026

| Vorlage | Wann | Wer füllt aus | Wiki | Word |
|---|---|---|---|---|
| Projektsteckbrief | großer Bedarf, vor der Bewertung (Gate 2) | Anforderer mit RE | [07.1](/07-Vorlagen/07.1-Projektsteckbrief) | [Vorlage](/.attachments/Vorlage_Projektsteckbrief.docx), [Beispiel im älteren Format](/.attachments/Beispiel_Projektsteckbrief_Next_Level_CM.docx) |
| Fachkonzept | nach „ist eingeplant“, bis zur Frist aus Gate 3 | Anforderer mit RE | [07.2](/07-Vorlagen/07.2-Fachkonzept) | [Vorlage](/.attachments/Vorlage_Fachkonzept.docx) |
| Technisches Konzept | vor „ready“ | Entwickler:innen, RE prüft | [07.3](/07-Vorlagen/07.3-Technisches-Konzept) | – |
| Ticketvorlagen | beim Anlegen eines Tickets | wer anlegt | unten auf dieser Seite | – |

Kleine Bedarfe brauchen keine Vorlage, alles steht im Portal.

**Wiki-Vorlage nutzen:** Unter [08 Vorhaben](/08-Vorhaben) eine Seite anlegen, die Vorlage hier öffnen, **⋯ → Edit**, Inhalt kopieren und einfügen, alles in _[…]_ ersetzen (★ = Pflicht). Dann am Feature verlinken: **Related Work → Add link → Existing item → Wiki page**. Wer lieber mit Word arbeitet, hängt die ausgefüllte Datei an die Seite.

## Ticketvorlagen

In Azure DevOps hinterlegt unter **Project settings → Team configuration → Templates** (Team, Tickettyp, **New template**, Felder Description und Area Path). Anwenden im Ticket über **⋯ → Templates**. Tags setzt eine Vorlage nicht, die ergänzt du von Hand. Die Texte sind ohne Formatierung, damit sie im Beschreibungsfeld sauber ankommen.

**Feature**

```
Ausgangslage: [Problem, für wen]
Ziel und Nutzen: [was danach besser ist, messbar]
Umfang: Im Umfang: […] / Nicht im Umfang: […]
Akzeptanzkriterien des Features:
1. […]
Fachkonzept: [Link] · Technisches Konzept: [Link]
Daten und Schnittstellen: [Daten, Systeme, Ticket ans Data Team]
Business Owner: [Name]
Offene Fragen: […]
```

**User Story** (Akzeptanzkriterien ins Feld Acceptance Criteria)

```
Story: Als [Rolle] möchte ich [Ziel], damit [Nutzen].
Kontext: [Hinweise, Beispiele, Links]
Akzeptanzkriterien:
- Gegeben […], wenn […], dann […]
```

**Bug** (ins Feld Repro Steps)

```
1. […]
Erwartet: […] · Tatsächlich: […]
Umgebung: […] · Severity: 1 kritisch bis 4 gering
```

**Issue**

```
Was droht oder hindert: […]
Auswirkung: [auf welches Feature, welchen Termin]
Gegenmaßnahme: […] · Verantwortlich: [Name] · Bis: [Datum]
```

**Anforderung an das Data Team** (User Story im Data Team, mindestens einen Sprint bevor die Daten gebraucht werden; Barbara nimmt an)

```
Nutzendes Feature: #[ID] [Titel], Team […] · Gebraucht ab Sprint: [Snn] · Ansprechperson: [Name]
Zweck: [wofür, welche Entscheidung oder Funktion hängt daran]
Benötigte Daten: [Daten, Quelle, Granularität, Zeitraum]
Qualität und Aktualität: [wie aktuell, wie vollständig, welche Prüfungen]
Bereitstellung: [Tabelle, View, API oder Datei; Zugriffsweg; Format]
Vertraulichkeit: [Personenbezug, Vertraulichkeitsstufe, wer darf zugreifen]
Abnahmekriterien:
1. […]
Zusage Data Team: machbar ja / teilweise / nein · Aufwand [Team-Sprints] · Lieferung bis Sprint [Snn] · Feature #[ID] als Predecessor
```

Das Data Team nutzt zusätzlich eigene Vorlagen für Betrieb (User Story und Bug, Tag `betrieb`).
