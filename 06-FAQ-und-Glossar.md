> **Verantwortlich:** Integration Team · **Stand:** 13.12.2026

[[_TOC_]]

## Sonderfälle

| Situation | Was tun | Entscheidet |
|---|---|---|
| Mitten im Quartal kommt etwas Großes | ins Ranking; im Quartal wird nicht getauscht, im nächsten kann es Laufendes verdrängen | Yaso, Henning |
| Bedarf über mehrere Quartale | in Quartalsscheiben schneiden, als OKR führen; Folgescheiben treten wieder in der Rangfolge an | Yaso, Henning |
| Kleiner Bedarf, Topf 1 ist voll | rutscht in den nächsten Sprint | PO |
| Fehler in Produktion | Bug direkt im Team, ohne Portal; Severity 1 sofort | PO |
| Technische Arbeit aus dem Team | Story mit Tag `tech-debt` im Team-Puffer | PO |
| Kein Bezug zu einem OKR | erlaubt, mit Begründung im Ticket | RE |
| Änderung im laufenden Sprint | nur im Tausch gegen eine gleich große Story | PO mit Team |
| Story wird nicht fertig | zurück ins Backlog oder in den nächsten Sprint, Rest neu schätzen | PO |
| Feature wird nicht mehr gebraucht | State Removed mit Begründung, nichts löschen | PO |

## Häufige Fragen

**Wird doppelt priorisiert?**

Nein. Große Bedarfe werden im Portal gerankt, OKRs im OKR-Prozess. Final priorisiert wird einmal, in der Quartalsplanung.

**Müssen alle Features über den RE laufen?**

Nein. Das Data Team kann zum Beispiel eigene Features für Betrieb und kurzfristige Anfragen anlegen.

**Was ist ein Issue, was ein Bug?**

Ein Bug ist ein Fehler, den das Team selbst beheben kann. Ein Issue ist ein Risiko oder Hindernis, das das Team nicht allein lösen kann.

**Wer owned das OKR, wenn ein anderes Team umsetzt?**

**[ergänzen: Klärung mit Yaso]**

**Wo liegen Fachkonzept und technisches Konzept?**

Als Unterseiten des Bedarfs unter [08 Vorhaben](/08-Vorhaben), verlinkt am Feature.

**Mein Ticket hat einen Tag, den ich nicht kenne.**

Die vereinbarten Tags stehen in [05 Azure DevOps](/05-Azure-DevOps). Ältere Tags aus der Migration (`komp-…`, Gruppen-Tags des SCT) entscheidet das Team.

## Glossar

| Begriff | Bedeutung |
|---|---|
| Anforderer, Business Owner | fachlich Verantwortliche:r im Fachbereich; meldet, liefert Steckbrief und Fachkonzept, nimmt ab |
| Anforderungsportal | einziger Eingang für Bedarfe; rechnet den Score und führt die Rangfolge |
| Ausbaustufe | kleinster Teil eines Bedarfs, der schon nutzbar ist |
| Bedarf, klein oder groß | klein: ein Sprint, ein Team, keine neuen Daten; groß: alles andere |
| Cost of Delay | Wert eines Bedarfs aus Nutzen, Zeitkritikalität, Risikoreduktion und Befähigung |
| Datenprodukt | vom Data Team bereitgestellte, beschriebene und gepflegte Daten |
| Definition of Ready, of Done | Checklisten, wann ein Ticket bereit für die Umsetzung bzw. fertig ist |
| Gate | Prüfpunkt: Eingang, Gate 1 sortiert, Gate 2 bewertet, Gate 3 eingeplant |
| Integration Team | Level 2: POs der drei Teams, RE, Yaso, Henning |
| Komplexität | Aufwand eines Bedarfs aus Lieferaufwand und Team-Abhängigkeiten |
| Level 3 | Steuerung: Yaso, Henning, Jens |
| Maßnahme, Ziel | Key Result und Objective eines OKR in Azure DevOps (Z01.1, Z01) |
| OKR, Workpath | Objectives and Key Results; führend gepflegt in Workpath |
| Projektsteckbrief | Kurzbeschreibung eines großen Bedarfs, Grundlage der Bewertung |
| Requirement Engineer (RE) | Jessica: Brücke zwischen Fachbereich, Data Team und Entwicklung |
| Team-Sprint | volle Kapazität eines Teams für einen Sprint, Einheit für Aufwand |
| Topf 1, Topf 2 | Team-Puffer (20 %, Kleines, Bugs, Betrieb) und Quartalskapazität (ca. 80 %, OKRs und große Bedarfe) |
| WSJF | Weighted Shortest Job First: Cost of Delay ÷ Komplexität |

## Dieses Wiki pflegen

- Jede Seite hat eine verantwortliche Person in der Kopfzeile. Sie hält die Seite aktuell und setzt das Datum.
- Tippfehler und Links darf jede:r korrigieren. Regeln ändert das Integration Team und trägt sie ins [Entscheidungslog](/09-Entscheidungslog) ein.
- Kurz halten: Was im Board, im Portal oder in einer Vorlage steht, wird verlinkt, nicht abgeschrieben.
- Diagramme sind Mermaid-Code im Seitentext und lassen sich direkt im Editor ändern. Neue Seitentitel ohne Bindestrich.
