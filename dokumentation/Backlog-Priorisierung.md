# Backlog-Priorisierung · HTL-Verleih

**Stand 03.12.2026: Feedback des Product Owners eingearbeitet.** Stefan befürwortet MoSCoW. Aufwand, Abhängigkeiten und finale Sprintzuordnung prüft das Team noch. Die Trello-Karten bleiben maßgeblich für den laufenden Stand. Hier sind die Einstufungen und Gründe versioniert.

## Methode: MoSCoW, von Stefan befürwortet

- **Muss:** Ohne das Ergebnis funktioniert der Kern der ersten Version nicht oder eine notwendige Regel wäre verletzt.
- **Soll:** Wichtiger Nutzen, der für den Kernablauf zunächst verzichtbar ist.
- **Kann:** Zusatznutzen, wenn Kapazität übrig bleibt.
- **Diesmal nicht:** Nicht Teil dieses geplanten Umfangs. Beispiel: GPS-Ortung. Sie löst weder Terminverfügbarkeit noch Zubehörkontrolle und verursacht Zusatzaufwand.

MoSCoW legt die Priorität fest, nicht den Aufwand. Sebastian und das Team prüfen die geschätzten Stunden und Abhängigkeiten getrennt. Es gelten sechs Teamstunden pro geplantem Produkt-Sprint und 18 insgesamt. Reihenfolge bei gleicher Priorität: erst die Voraussetzungen, dann der nächste Schritt des Verleihablaufs.

## Einstufung der neun User Stories

| Story (Trello) | Vorschlag | Produkt-Sprint (Plan) | Begründung |
|---|---|---|---|
| [US01 · Geräte und Verfügbarkeit sehen](https://trello.com/c/0nPHQ5uB) | Muss | 1 | Ohne belastbare Verfügbarkeit kann niemand gezielt reservieren. |
| [US02 · Ein Gerät reservieren](https://trello.com/c/CZcEe7BC) | Muss | 1 | Kernablauf; Abnahme schließt den Zugriffsschutz aus US05 ein. |
| [US03 · Aus- und Rückgabe mit Zubehör erfassen](https://trello.com/c/MSHELkaO) | Muss | 2 | Geräteverwaltung muss den Zustand und mitgegebenes Zubehör nachvollziehen können. |
| [US04 · Schäden melden und Geräte sperren](https://trello.com/c/suX29xl5) | Muss | 2 | Defekte Geräte dürfen nicht erneut reserviert werden; zunächst genügt eine einfache Meldung mit Sperre. |
| [US05 · Buchungsdaten schützen](https://trello.com/c/wwodmoO6) | Muss | 1 | Ausleihende sehen nur eigene gespeicherte Buchungen. Bereits als Abnahmekriterium für US02 prüfen. |
| [US06 · Rückgabeerinnerung erhalten](https://trello.com/c/bctaoj2l) | Soll | 3 | Erinnerungen helfen gegen verspätete Rückgaben, der Kernablauf funktioniert auch ohne sie. |
| [US07 · Mehrere Geräte in einem Antrag bündeln](https://trello.com/c/wxV9lWZt) | Kann | 3, falls Kapazität | Stefan: Lehrpersonen können Geräte in der ersten Version einzeln anfragen. |
| [US08 · Langzeitausleihe anfragen](https://trello.com/c/Igc8p9UJ) | Soll | 3 | Wichtig für Diplomarbeitsteams, aber erst nach Klärung von Fristen und Genehmigung. |
| [US09 · Gerätenutzung zusammengefasst auswerten](https://trello.com/c/c00WJaq9) | Kann | Nach Sprint 3 | Als Erstes verschieben; Abschlusstest und Übergabe bleiben in Sprint 3. |

Die Akzeptanzkriterien stehen auf den verlinkten Story-Karten. Die vorhandenen Stundenwerte sind Schätzungen für Arbeitspakete; sie werden nicht zusätzlich einzelnen Stories zugerechnet, solange keine Aufteilung abgestimmt ist. Produkt-Sprints beschreiben geplante Arbeit, keine durchgeführte Entwicklung.

## Feedback von Stefan (Product Owner), 03.12.2026

- MoSCoW für das Backlog verwenden, sofern das Team noch keine andere Methode verbindlich beschlossen hat.
- **Muss:** Verfügbarkeit anzeigen (US01) und Aus- und Rückgaben erfassen (US03). Den Kernablauf zuerst innerhalb der 18 Stunden planen.
- **Soll:** Rückgabe-Erinnerung (US06), weil sie gegen verspätete Rückgaben hilft, der Kernablauf aber auch ohne sie möglich ist.
- **Kann:** Mehrere Geräte in einer Anfrage (US07). Einzelanfragen sind als Alternative vorhanden.
- **Won’t in dieser Version:** GPS-Ortung. Nicht mit einem grundsätzlich ausgeschlossenen späteren Bedarf verwechseln.
- Übermittelt von Aaron. Die übrigen Einstufungen sind weiterhin Vorschläge, keine bestätigte Teamentscheidung.

## Technischer Abgleich · 03.12.2026, 14:00 Uhr (Wien)

Die technische Rückmeldung bestätigt die grobe Reihenfolge: Sprint 1 Katalog und Reservierung, Sprint 2 Ausgabe und Rückgabe, Sprint 3 Erinnerung, nötiger Abschlusstest und Übergabe. Zusatzfunktionen nur, wenn Kapazität bleibt.

- **Sprint 1, US02 + US05:** US05 bleibt als Schutzanforderung sichtbar. Für US02 gilt als Abnahmekriterium: Ausleihende sehen ausschließlich ihre eigenen gespeicherten Buchungen. Test mit zwei Testkonten: A sieht die eigene Buchung und nicht die Buchung von B; auch ein direkter Aufruf der fremden Buchung darf keine Daten anzeigen. Ein Berechtigungstest soll ins Sprint-1-Inkrement, nicht erst ans Projektende.
- **Kapazität:** Je Sprint 6 Personenstunden = 4,5 h Arbeitspakete + 1,5 h Scrum-Events, Integration und Puffer. Über drei Sprints: 13,5 h Arbeitspakete und 4,5 h gemeinsame Termine, Integration und Puffer. Die Rechnung geht auf, sofern ein Grundgerüst und Testkonten vorhanden sind; Sprint 3 ist besonders knapp. Das ist eine Planung, kein Nachweis geleisteter Entwicklungsarbeit.
- **AP 3.2 trennen:** US08 Langzeitanfrage (abhängig von Frist und Genehmigungsregel) und US07 Sammelanfrage (Kann, nur mit Restkapazität) getrennt schätzen. Bisher sind 2 h als gemeinsamer Ansatz vorgesehen. Keine neue Einzelstundenzahl als bestätigt übernehmen; zuerst gemeinsame Termine absichern.
- **US09 verschieben:** Nutzungsübersicht aus Sprint 3 herausnehmen und im Backlog für später lassen. In AP 3.3 bleiben Abschlusstest und Übergabe fest eingeplant. Von den bisherigen 1,5 h wird nur der noch separat zu schätzende Auswertungsanteil frei, nicht das gesamte Paket.

## Im Team noch zu bestätigen

1. **Stefan (Product Owner):** Die Rückmeldung liegt vor. Offen sind die übrigen Story-Einstufungen und eventuelle weitere Muss-Kriterien.
2. **Sebastian (Developer):** Die technische Rückmeldung liegt vor. Offen sind die revidierten Einzelschätzungen für AP 3.2 und den Auswertungsanteil in AP 3.3.
3. **Alle:** Was muss der Kunde noch entscheiden, bevor wir eine Story fest zusagen? Wer klärt das bis wann?

Nach der echten Abstimmung: Entscheidung, geänderte Einstufungen und Grund im Projektjournal erfassen, Git-Commit pushen und in Trello verlinken. Keine Story nur wegen ihrer Einstufung als Done markieren.
