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
| [US02 · Ein Gerät reservieren](https://trello.com/c/CZcEe7BC) | Muss | 1 | Eine Reservierung ist der zentrale Einstieg in den Verleih. |
| [US03 · Aus- und Rückgabe mit Zubehör erfassen](https://trello.com/c/MSHELkaO) | Muss | 2 | Geräteverwaltung muss den Zustand und mitgegebenes Zubehör nachvollziehen können. |
| [US04 · Schäden melden und Geräte sperren](https://trello.com/c/suX29xl5) | Muss | 2 | Defekte Geräte dürfen nicht erneut reserviert werden; zunächst genügt eine einfache Meldung mit Sperre. |
| [US05 · Buchungsdaten schützen](https://trello.com/c/wwodmoO6) | Muss | 1 | Entlehnerdaten dürfen nicht für unbeteiligte Personen sichtbar sein; die Grundregeln gehören in Sprint 1. |
| [US06 · Rückgabeerinnerung erhalten](https://trello.com/c/bctaoj2l) | Soll | 3 | Erinnerungen helfen gegen verspätete Rückgaben, der Kernablauf funktioniert auch ohne sie. |
| [US07 · Mehrere Geräte in einem Antrag bündeln](https://trello.com/c/wxV9lWZt) | Kann | 3, falls Kapazität | Stefan: Lehrpersonen können Geräte in der ersten Version einzeln anfragen. |
| [US08 · Langzeitausleihe anfragen](https://trello.com/c/Igc8p9UJ) | Soll | 3 | Wichtig für Diplomarbeitsteams, aber erst nach Klärung von Fristen und Genehmigung. |
| [US09 · Gerätenutzung zusammengefasst auswerten](https://trello.com/c/c00WJaq9) | Kann | 3, falls Kapazität | Die Auswertung unterstützt Kaufentscheidungen, ist aber keine Voraussetzung für den Verleih. |

Die Akzeptanzkriterien stehen auf den verlinkten Story-Karten. Die vorhandenen Stundenwerte sind Schätzungen für Arbeitspakete; sie werden nicht zusätzlich einzelnen Stories zugerechnet, solange keine Aufteilung abgestimmt ist. Produkt-Sprints beschreiben geplante Arbeit, keine durchgeführte Entwicklung.

## Feedback von Stefan (Product Owner), 03.12.2026

- MoSCoW für das Backlog verwenden, sofern das Team noch keine andere Methode verbindlich beschlossen hat.
- **Muss:** Verfügbarkeit anzeigen (US01) und Aus- und Rückgaben erfassen (US03). Den Kernablauf zuerst innerhalb der 18 Stunden planen.
- **Soll:** Rückgabe-Erinnerung (US06), weil sie gegen verspätete Rückgaben hilft, der Kernablauf aber auch ohne sie möglich ist.
- **Kann:** Mehrere Geräte in einer Anfrage (US07). Einzelanfragen sind als Alternative vorhanden.
- **Won’t in dieser Version:** GPS-Ortung. Nicht mit einem grundsätzlich ausgeschlossenen späteren Bedarf verwechseln.
- Übermittelt von Aaron. Die übrigen Einstufungen sind weiterhin Vorschläge, keine bestätigte Teamentscheidung.

## Im Team noch zu bestätigen

1. **Stefan (Product Owner):** Die Rückmeldung liegt vor. Offen sind die übrigen Story-Einstufungen und eventuelle weitere Muss-Kriterien.
2. **Sebastian (Developer):** Passt die Reihenfolge der Stories und der geplante Aufwand in sechs Teamstunden je Sprint? Welche Abhängigkeit fehlt? Welche Kann- oder Soll-Story würdest du zuerst verschieben, falls es zu eng wird?
3. **Alle:** Was muss der Kunde noch entscheiden, bevor wir eine Story fest zusagen? Wer klärt das bis wann?

Nach der echten Abstimmung: Entscheidung, geänderte Einstufungen und Grund im Projektjournal erfassen, Git-Commit pushen und in Trello verlinken. Keine Story nur wegen ihrer Einstufung als Done markieren.
