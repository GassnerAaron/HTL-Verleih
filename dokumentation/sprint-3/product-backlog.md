# Product Backlog · HTL-Verleih

4AHIT · Gruppe 4 · Unterrichts-Sprint 3 · 17.12.2026

Product Owner Stefan Reisinger · Mit Codex aus den Teamunterlagen verdichtet

## Prioritäten und Freigaben

**Für die erste Version** muss die Schule ein freies Gerät verbindlich reservieren, mit Zubehör ausgeben und zurücknehmen können. Nur Berechtigte sehen Buchungen. Defekte Geräte bleiben gesperrt. US01 bis US05 bilden dafür den bestehenden Muss-Umfang.

**Teamfreigabe vom 17.12.2026.** Stefan Reisinger, Aaron Gassner und Sebastian Sitz haben US08, US10 und US11 gemeinsam als Muss bestätigt. Stefan hat die Zustimmung beider Teammitglieder mitgeteilt. US08 und US11 sind einkalkuliert. US10 betrifft das Unterrichtsreview.

**Belegt am 10.12.2026.** Stefan hat bei verbleibender Zeitüberschreitung zwei Kürzungen zugestimmt. Die Stückzahlanzeige je Kategorie und die separate Freigabemaske dürfen dann später folgen. Die konkreten Bedingungen stehen im Abschnitt „Kapazität und Kürzungen“.

### US01 · Freie Geräte finden | Muss · Sprint 1 · AP 1.1 und 1.2

Als Schüler möchte ich freie Geräte für einen Zeitraum sehen, damit ich meine Ausleihe planen kann.

**Abnahme.** Von zwei Laptops ist einer gebucht. Im selben Zeitraum erscheint nur der zweite als frei, außerhalb beide. Die freie Stückzahl wechselt von zwei auf eins, sofern die Anzeige im Umfang bleibt. Ein Enddatum vor dem Beginn führt zu einer verständlichen Fehlermeldung.

### US02 · Einzelgerät reservieren | Muss · Sprint 1 · AP 1.2 und 1.3

Als Schüler möchte ich ein Gerät reservieren, damit es mir im gewählten Zeitraum zur Verfügung steht.

**Abnahme.** Bei zwei gleichzeitigen Anfragen für dasselbe letzte Gerät gelingt genau eine Buchung. Die Bestätigung zeigt Gerät, Zeitraum, Rückgabetermin und Status. Die zweite Person erhält eine begründete Ablehnung.

### US05 · Buchungsdaten schützen | Muss · Sprint 1 und 2 · AP 1.3, 2.1 und 2.3

Als ausleihende Person möchte ich meine Buchungen geschützt einsehen, damit andere Ausleihende meine Daten nicht sehen.

**Abnahme.** Zwei Testkonten sehen jeweils nur ihre eigenen Buchungen. Auch ein direkter Link auf die fremde Buchung liefert keine Details. Nur die Verwaltung darf Ausgaben erfassen und gesperrte Geräte freigeben.

### US03 · Zubehör prüfen | Muss · Sprint 2 · AP 2.1 und 2.2

Als Geräteverwalter möchte ich Zubehör bei Ausgabe und Rückgabe abhaken, damit fehlende Teile nachvollziehbar bleiben.

**Abnahme.** Nach erneutem Öffnen ist das ausgegebene Zubehör sichtbar. Fehlt bei der Rückgabe das Ladekabel, steht das Gerät auf „zurückgegeben“ und das Kabel bleibt als Fehlteil vermerkt. Bei vollständiger Rückgabe ist die Fehlteilliste leer.

### US04 · Schäden und Sperren erfassen | Muss · Sprint 2 · AP 2.3

Als Geräteverwalter möchte ich beschädigte Geräte sperren, damit sie niemand erneut bucht.

**Abnahme.** Die Meldung enthält Gerät, Zeitpunkt, Beschreibung und Bearbeitungsstatus. Eine Sperre verhindert Neubuchungen sofort. Betroffene Reservierungen bleiben für die Verwaltung sichtbar. Eine Freigabe setzt die Prüfung durch die Verwaltung voraus.

## Fünf Kundenmeldungen und ihre Folgen

Das [Änderungsprotokoll](../sprint-2/aenderungsprotokoll.pdf) ordnet die Meldungen A, B, C, Y und Z den Kundenwünschen zu. Nach den drei Produkt-Sprints ist die Reihenfolge QR-Scan, Rückgabehinweis, Sammelanfrage und Nutzungsübersicht.

### A · Inventur und Kaution | S. 8 · US03 und US05

**Manuelle Prüfung bleibt Muss. QR-Scan ist Soll.** Die Zubehörliste deckt den Verleih auch ohne Scanner ab. Ein Scan würde die Jännerinventur beschleunigen, braucht aber 2–3 h zusätzlich. Selbst im günstigsten Fall bleiben nur 1,75 h frei. Deshalb folgt der Scan nach Sprint 3. Die Geräteverwaltung klärt Inventurtermin, Testhandy und Kennzeichnung je Set oder Einzelteil.

**Abnahme.** Ein lesbarer Code ordnet Gerät und Zubehör bei beiden Übergaben richtig zu. Bei unlesbarem Code funktioniert die Eingabe per Kennung. Kaution und Zahlungsstatus bleiben außerhalb der App, bis Betrag, Rückzahlung und Zugriffsrechte geklärt sind. Der aktuelle Ablauf speichert keine Zahlungsdaten.

### B · US08 · Langzeitausleihe | S. 9 · Muss · Sprint 3 · AP 3.2

Als Diplomarbeitsteam möchte ich ein Messgerät für mehrere Wochen anfragen, damit ich eine Versuchsreihe ohne Unterbrechung durchführen kann.

**Von Soll auf Muss hochgestuft.** Der Bedarf beginnt Anfang Februar. Deshalb haben Anfrage und Genehmigung Vorrang vor Erinnerungen, Sammelbuchungen und Statistik. Die vorhandene Zeitraumprüfung begrenzt den Aufwand auf 1,75–2,25 h. Der 29.01.2027 ist das Übergabeziel. Erster Ausleihtermin, Bestand, zulässige Dauer und Genehmigungsrolle bleiben zu klären.

**Abnahme.** Eine achtwöchige Anfrage mit Start und Ende lässt sich begründet ablehnen oder bestätigen. Ist das Gerät inzwischen belegt, scheitert die Bestätigung. Nach Zusage blockiert der Zeitraum auch Einzelbuchungen.

### C · US07 · Klassensatz | S. 10 · Kann · nach Sprint 3

Als Lehrperson möchte ich zwölf Laptops für einen Unterrichtstermin gemeinsam anfragen, damit ich den Klassensatz in einem Vorgang organisieren kann.

**Einzeltermine zuerst.** Einzelbuchungen sind bereits möglich. Für Sammelanfragen fehlen noch Vorrang- und Kontingentregeln. Der Einzeltermin benötigt geschätzt 1–1,5 h. Eine automatische Serie für jeden Dienstag im Semester bleibt außerhalb des Umfangs und ist separat zu schätzen.

**Abnahme.** Bei elf freien Geräten wird die Anfrage über zwölf abgelehnt. Auch bei zwölf freien Geräten scheitert sie, falls ein vereinbartes Mindestkontingent von einem Gerät für Einzelanfragen gilt. Termin und Grund sind sichtbar.

### Y · US10 · Frühes Review | S. 16 · Muss · Unterrichts-Sprint 2

Als Kunde möchte ich die Planung bereits nach der zweiten Einheit sehen, damit mein Feedback vor der Endabgabe einfließen kann.

**Termin vorgezogen.** Die Vorbereitung benötigt 15–25 Personenminuten im Unterricht. Sie belastet die 18 Stunden der geplanten Umsetzung nicht. Für die Demo genügt ein Testgerät mit Reservierung, Ausgabe und Rückgabe ohne Ladekabel.

**Nachweis.** Im Reviewprotokoll müssen Datum, Teilnehmende, gezeigter Ablauf, offene Punkte und tatsächliches Feedback stehen. Der Demoablauf ist vorbereitet. Die Durchführung ist im geprüften Protokoll nicht belegt.

## Abnahme und verbleibender Umfang

### Z · US11 · Barrierefreiheit | S. 17 · Muss · alle Produkt-Sprints

Als Person mit Seh- oder Hörbeeinträchtigung möchte ich den Verleih selbstständig bedienen, damit ich Geräte buchen und Rückgabeinformationen verstehen kann.

**Vorgabe der Schulleitung.** Barrierefreiheit gehört in die Definition of Done jedes betroffenen Pakets. Eine spätere Nachrüstung würde die Abnahme des Kernablaufs gefährden. Die Kalkulation enthält zusätzlich 0,75 h in Sprint 1 und 0,5 h in Sprint 2. In Sprint 3 sind die Tests in AP 3.2 und 3.3 enthalten.

**Abnahme.** Katalog, Buchung, eigener Status, Ausgabe, Rückgabe und Schadensmeldung funktionieren per Tastatur mit sichtbarem Fokus. Der Screenreader liest Feldnamen, Fehler und Status vor. Fristen, Sperren und Fehlteile stehen als Text bereit. Die Schul-IT bestätigt noch die Testumgebung.

### US06 · Rückgabehinweis | Soll · nach Sprint 3 · bisher AP 3.1

Als Schüler möchte ich rechtzeitig an die Rückgabe erinnert werden, damit ich die Frist einhalte.

**Abnahme.** Ab 24 Stunden vor Fälligkeit erscheint ein Hinweis im Konto, danach „Überfällig“. Nach der Rückgabe verschwindet er. Der Termin ist bereits in US02 sichtbar. Für den zusätzlichen Hinweis reichen die im ungünstigsten Fall freien 0,75 h bei geschätzten 1,25 h inklusive Abnahme nicht aus.

### US09 · Nutzungsübersicht | Kann · nach Sprint 3 · bisher Teil von AP 3.3

Als Direktion möchte ich die Ausgaben je Gerätekategorie sehen, damit ich Anschaffungen nach dem tatsächlichen Bedarf planen kann.

**Abnahme.** Zwei Ausgaben und eine reine Reservierung derselben Kategorie ergeben im gewählten Zeitraum den Wert zwei. Namen und Einzelbuchungen bleiben verborgen. Der Abschlusstest hat Vorrang. Der Statistikanteil des früheren Pakets ist noch separat zu schätzen.

**GPS-Ortung entfällt.** Zusätzliche Hardware und Standortdaten helfen bei der Suche nach einem freien Gerät für einen bestimmten Zeitraum nicht weiter.

### Kapazität und Kürzungen

Je Woche stehen 3 × 2 Personenstunden zur Verfügung. 1,5 h pro Woche sind für Scrum-Termine, Integration und Reserve vorgesehen. Pakete enthalten die jeweiligen Story-Tests und zählen auch bei mehreren Story-Verweisen nur einmal.

| Sprint | Arbeitspakete in Personenstunden | Mit 1,5 h | Frei |
| --- | --- | --- | --- |
| 1 | AP 1.1 bis 1.3 · 1,25 + 1,75 + 1,50 | 6,00 h | 0 h |
| 2 | AP 2.1 bis 2.3 · 1,50 + 1,50 + 1,50 | 6,00 h | 0 h |
| 3 | AP 3.2 und 3.3 · 1,75–2,25 + 1,00–1,50 | 4,25–5,25 h | 0,75–1,75 h |
| Gesamt | 11,75–12,75 h für Arbeitspakete | 16,25–17,25 h | 0,75–1,75 h |

**Wenn die Wiederverwendung scheitert.** Ohne einfachen Katalog und gemeinsame Zeitraumprüfung drohen 6,75 h in Sprint 1. Dann entfällt zunächst die Stückzahlanzeige (Ziel −0,75 h). Ohne gemeinsame Zubehörcheckliste drohen 6,5 h in Sprint 2. Dann folgt die separate Freigabemaske später (Ziel −0,5 h). Freie Einzelgeräte bleiben sichtbar und Sperren bleiben wirksam. Beide Einsparungen sind nachzuschätzen.

**Grenze für Sprint 3.** Mit beiden Extras stiege der Gesamtaufwand auf bis zu 5,25 + 1,25 = 6,5 h. Langzeitausleihe, Abschlusstest und Übergabe haben Vorrang. Zurückgestellte Teile werden erst nach dem ersten Ausleihtermin neu eingeplant.

**Quellen.** [Sprintplan und Schätzungen](../sprint-2/sprint-plan.md) · [Backlog Sprint 2](../sprint-2/product-backlog.md) · [Protokoll vor Freigabe](scrum-protokoll.md) · [Technische Rückmeldung](https://trello.com/c/aTqIbKWt) · [Übergabe](https://trello.com/c/kK423Iwm)
