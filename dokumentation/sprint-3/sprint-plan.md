# HTL-Verleih: Sprintplan

**Unterrichts-Sprint 3 · Gruppe 4 · Sebastian Sitz · 17.12.2026**  
Planung für drei Produkt-Sprints. Mit KI-Unterstützung vorbereiteter Entwurf zur persönlichen Prüfung und Teamabstimmung; keine Ist-Zeiten.

## Ziel, Backlog, Increment und Stunden

Je Produkt-Sprint: **6 Personenstunden** (3 × 2 h), davon **1,50 h** für Scrum, Integration und Puffer. Für Arbeitspakete bleiben **4,50 h**. Voraussetzung: nutzbares Grundgerüst, Testkonten und vorbereitete Gerätedaten.

| Sprint / Planwoche | Ziel | Sprint-Backlog mit Aufwand | Vorführbares Increment | Gesamt inkl. 1,50 h |
|---|---|---|---|---:|
| **1 · 11.–17. Jän.** | Ein freies Gerät sicher reservieren. | AP 1.1 Katalog (1,25 h); AP 1.2 Zeitraum und Reservierung (1,75 h); AP 1.3 Rollen und Buchungszugriff (1,50 h). US01, US02, US05, US11. | Freie Einzelgeräte anzeigen, Einzelbuchung speichern, Doppelbuchungen und Zugriff auf fremde Buchungen abweisen. | **6,00 h** |
| **2 · 18.–24. Jän.** | Übergaben und Defekte nachvollziehbar erfassen. | AP 2.1 Ausgabe mit Zubehör, AP 2.2 Rückgabe mit Fehlteilen, AP 2.3 Schaden und Sperre (je 1,50 h). US03, US04, US05, US11. | Verwaltung erfasst Ausgabe und Rückgabe; Fehlteile bleiben sichtbar, gesperrte Geräte sind nicht neu buchbar. | **6,00 h** |
| **3 · 25.–31. Jän.** | Mehrwöchige Ausleihe abnehmen und übergeben. | AP 3.2 US08 (1,75–2,25 h); AP 3.3 Abschlusstest und Übergabe (1,00–1,50 h); US11 mitprüfen. | Mehrwöchige Anfrage mit Start und Ende bestätigen oder begründet ablehnen; bestätigte Zeiträume schützen; Kernablauf und Übergabe dokumentieren. | **4,25–5,25 h** |

**Gesamt: 16,25–17,25 von 18 h.** Sprint 1 und 2 haben neben dem eingeplanten Puffer keine zusätzliche Reserve. In Sprint 1 übernimmt AP 1.1 den 0,25-h-Integrationstest nach AP 1.2; je Person bleiben höchstens 1,50 h Paketarbeit. Für Sprint 3: Anfrage bis 1,25 h, Freigabe und Kollisionstests bis 1,00 h, Abschluss bis 1,50 h.

## Kapazitätscheck und Terminrisiko

- **Sprint 1, Stückzahlanzeige: 0,75 h Zielwert.** Nachschätzvorschlag: 0,25 h Aggregation, 0,25 h Anzeige, 0,25 h eigener Test. Nur bei Überhang verschieben: 6,75 − 0,75 = 6,00 h. Anzeige freier Einzelgeräte, Zeitraumprüfung und Buchungsschutz bleiben.
- **Sprint 2, separate Freigabemaske: 0,50 h Zielwert.** Nachschätzvorschlag: 0,25 h Maske, 0,25 h eigener Test. Nur bei Überhang und mit vereinbartem Ersatzverfahren verschieben: 6,50 − 0,50 = 6,00 h. Gerätesperre und Buchungsausschluss bleiben. Beide Zielwerte sind zu bestätigen; nicht nochmals von den bereits budgetierten 6,00 h abziehen.
- **Sprint 3, US09:** Der alte 1,50-h-Ansatz für AP 3.3 enthielt auch die Nutzungsübersicht; ihr Einzelaufwand ist nicht belegt. US09 bleibt außerhalb der drei Sprints. Für Abschlusstest und Übergabe stehen separat 1,00–1,50 h im Plan; **keine zusätzliche Einsparung anrechnen**. US06, US07, QR und beide Überhang-Optionen nicht in Sprint 3 einplanen: Die zwei Optionen zusammen ergäben bis zu 6,50 h.
- **US08:** Rechnerisch im Budget, mit 0,75–1,75 h Rest. Start der drei Planwochen spätestens am 11.01.; Übergabeziel **29.01.2027**, erster Bedarf **01.02.2027 nur als Annahme**. Vor Sprint 3 klärt Stefan Ausgabe, Leihdauer oder Rückgabe, Gerätetypen, Stückzahlen, verfügbare Geräte und Freigabe. Fehlt die Bestätigung, Terminrisiko melden und manuelle Reservierung mit der Geräteverwaltung abstimmen.

**Muss-Empfehlung, Teamfreigabe offen:** US08 als Mindestumfang; US10 als frühes Kundenreview mit Demo und Feedback im Unterricht, nicht als Entwicklungsarbeit; US11 durchgängig in der Abnahme (Tastatur, sichtbarer Fokus, Screenreader, verständliche Textmeldungen).

## Testgeräte-Demo · vorbereitet, noch nicht durchgeführt

**Setup:** Zwei fiktive Laptops L-01/L-02 derselben Kategorie, ein Ladekabel, ein fiktives Messgerät M-01, zwei Ausleihkonten A/B und ein Verwaltungskonto. Testdaten und keine echten Buchungen. Ist noch keine Anwendung vorhanden, den Ablauf im Board mit erwarteten Ergebnissen zeigen, nicht als bestandenen Test ausgeben.

| Schritt | Erwartetes Ergebnis |
|---|---|
| A reserviert L-01 im Demozeitraum. B versucht, dasselbe Gerät überlappend zu buchen und As Buchung direkt zu öffnen. | Nur As Reservierung wird gespeichert; L-02 bleibt frei. Doppelbuchung und fremder Zugriff werden abgewiesen. |
| Verwaltung gibt L-01 mit Ladekabel aus und nimmt ihn ohne Kabel zurück. Danach wird ein Defekt erfasst und das Gerät gesperrt. | Fehlteil bleibt im Vorgang sichtbar; gesperrter L-01 kann nicht neu gebucht werden. |
| A fragt M-01 für mehrere Wochen an. Verwaltung bestätigt; B versucht eine überlappende Ausleihe. | Bestätigung belegt den Zeitraum. Der zweite Antrag lässt sich nicht bestätigen. |
| Einen Kernschritt nur mit Tastatur wiederholen; Meldung und Status mit Screenreader prüfen. | Fokus bleibt sichtbar. Felder, Fehler und Status sind als Text verständlich. |

**Im Review erfassen:** tatsächliches Datum, Teilnehmende, gezeigter Stand, Feedback und nächste Schritte. Demo-Vorbereitung ersetzt keinen Review- oder Abgabenachweis.

**Grundlagen:** [Sprint-2-Plan](../sprint-2/sprint-plan.md) · [Sprint-2-Backlog](../sprint-2/product-backlog.md) · [Sprint-3-Protokoll](scrum-protokoll.md) · [US08 im Board](https://trello.com/c/Igc8p9UJ).
