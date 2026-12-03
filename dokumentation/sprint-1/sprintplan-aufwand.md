# Sprintplan und Aufwand · HTL-Verleih

Arbeitsentwurf aus Unterrichtssprint 1 für die geplante Umsetzung in drei einwöchigen Produkt-Sprints. Die [Backlog-Priorisierung](../Backlog-Priorisierung.md) hält die Einstufung der Stories und offene Kundenfragen fest.

## Produkt-Sprint 1 · Abnahmetest für US02 und US05

[US02 · Ein Gerät reservieren](https://trello.com/c/CZcEe7BC) ist erst abgenommen, wenn auch der Zugriffsschutz aus [US05 · Buchungsdaten schützen](https://trello.com/c/wwodmoO6) geprüft ist.

**Testaufbau**

Zwei getrennte Testkonten für Ausleihende (A und B), ein verfügbares Testgerät und ein gültiger Buchungszeitraum. Für den Zugriffstest haben beide Konten je eine gespeicherte Buchung.

| Testschritt | Erwartetes Ergebnis |
|---|---|
| A reserviert das letzte freie Gerät im gewählten Zeitraum. | Die Buchung wird gespeichert. A sieht die Bestätigung mit Gerät, Zeitraum, Rückgabedatum und Status. |
| B versucht, dasselbe Gerät für einen überschneidenden Zeitraum zu reservieren. | Die zweite Buchung wird verständlich abgewiesen. Es entsteht keine Doppelbuchung. |
| A und B öffnen nacheinander ihre Buchungsübersicht. | Jedes Konto sieht ausschließlich seine eigenen gespeicherten Buchungen. |
| A ruft den direkten Link zur Buchung von B auf. B wiederholt den Test mit der Buchung von A. | Der Zugriff wird in beiden Richtungen abgewiesen. Es werden keine Details der fremden Buchung angezeigt. |

Alle vier Prüfschritte gehören zur Abnahme von US02 in Produkt-Sprint 1.

## Kapazität der drei Produkt-Sprints

Drei Teammitglieder haben je zwei Stunden pro Woche. Das ergibt **6 Personenstunden je Sprint** und **18 Personenstunden insgesamt**.

| Produkt-Sprint | Ziel | Arbeitspakete | Scrum-Events, Integration und Puffer | Gesamt |
|---|---|---:|---:|---:|
| 1 | Katalog, Verfügbarkeit und Reservierung mit Zugriffsschutz | 4,5 h | 1,5 h | 6 h |
| 2 | Ausgabe, Rückgabe und Gerätesperre | 4,5 h | 1,5 h | 6 h |
| 3 | Rückgabehinweise, Abschlusstest und Übergabe | 4,5 h | 1,5 h | 6 h |
| **Gesamt** | | **13,5 h** | **4,5 h** | **18 h** |

Die 4,5 h sind das Budget für die Arbeitspakete. Im Sprint Planning gleicht das Team deren Schätzungen und Zuständigkeiten mit den zwei Stunden pro Person ab und berücksichtigt dabei auch die gemeinsamen Termine. Der Plan setzt für die Umsetzung ein vorhandenes Grundgerüst und Testkonten voraus.

## Änderungen für Produkt-Sprint 3

| Story oder Arbeitspaket | Geplanter Umfang | Einzelaufwand |
|---|---|---|
| [US06 · Rückgabeerinnerung](https://trello.com/c/bctaoj2l) | Bleibt als Soll-Story im Sprint. | Offen |
| [US08 · Langzeitanfrage](https://trello.com/c/Igc8p9UJ) | Eigenes Arbeitspaket. Als Soll einplanen, sobald Leihfrist und Genehmigungsregel geklärt sind. Eine achtwöchige Anfrage dient als Prüffall. | Offen |
| [US07 · Sammelanfrage](https://trello.com/c/wxV9lWZt) | Eigenes Arbeitspaket. Als Kann nur bei Restkapazität aufnehmen. Eine Anfrage für zwölf Laptops dient als Prüffall. | Offen |
| Abschlusstest und Übergabe | Bleiben fest in Sprint 3. Den Kernablauf mit Testdaten durchspielen und die Übergabeunterlagen prüfen. | Offen |
| [US09 · Nutzungsübersicht](https://trello.com/c/c00WJaq9) | Aus Sprint 3 herausnehmen und für später im Product Backlog lassen. Der Verleihablauf funktioniert ohne die Auswertung. | Offen |

Das bisherige gemeinsame Arbeitspaket AP 3.2 wird in Sammel- und Langzeitanfrage aufgeteilt. Den Aufwand für beide Pakete schätzt das Team separat. Aus AP 3.3 wird nur der Auswertungsanteil von US09 frei. Im Planning schätzt das Team Abschlusstest und Übergabe separat und reserviert dafür zuerst Kapazität.
