# HTL-Verleih · Product Backlog · Unterrichts-Sprint 2

**10.12.2026 · Product Owner: Stefan Reisinger · Planung zur Teamabstimmung**

## Sprint-1-Feedback und Konsequenz

[Stefans eigener Sprint-1-Commit `b327a75`](https://github.com/GassnerAaron/HTL-Verleih/commit/b327a75c086174c2a98db5ab2b7474451a21e5d7) ist auf GitHub sichtbar. Er dokumentiert Kundenauftrag, MVP, MoSCoW und offene Fragen. Die Rückschau in `01_Scrum-Projekt_Sprint2.pdf`, S. 2, gilt der ganzen Klasse. Sie lobt eingerichtete Repos und Boards, erfasste Stories und die kritische Prüfung von Wünschen. Als Lücken nennt sie fehlende Review- und Retro-Dokumentation, häufig fehlende Schätzungen und Akzeptanzkriterien, teils unvollständige Boards sowie pro Team mindestens einen in Git nicht sichtbaren Beitrag. Zum Beitrag von Stefan enthält die Rückschau keine individuelle Beurteilung. [Sprint-1-Beitrag](../sprint-1/kundenauftrag-moscow.md)

Für die fünf Änderungen sind unten überprüfbare Akzeptanzkriterien festgehalten. Sebastian schätzt die Änderungen und prüft die Abhängigkeiten. Durchführung und Ergebnisse von Review und Retro aus Sprint 1 sind im Projektstand offen. Aaron gleicht die Nachweise ab. [Sprint-2-Scrum-Protokoll](scrum-protokoll.md)

## Änderungsprotokoll · fünf Kundenmeldungen

Quellenstellen beziehen sich auf `02_Sprint2_Kundenmeldungen_alle.pdf`. Prioritäten und Verschiebungen sind Vorschläge des Product Owners für die Teamabstimmung. Offene Regeln klärt Stefan mit den genannten Ansprechpersonen.

### A · QR-Codes und Kaution · S. 8

**Story und Priorität.** [US03 · Aus- und Rückgabe mit Zubehör erfassen](https://trello.com/c/MSHELkaO) bleibt für den Kernablauf **Muss** im geplanten Produkt-Sprint 2. Der QR-Scan per Handy für Geräte und Zubehör kommt als **Soll**-Erweiterung ins Backlog. Er vereinfacht die Jännerinventur und die Übergaben. Die dokumentierte Zubehörprüfung funktioniert bereits mit manueller Erfassung. Kaution und Zahlungsstatus sind **diesmal nicht** im App-Umfang. Eine vorläufige Regelung außerhalb der App ist mit der Schule zu klären. Der Schutz der Buchungsdaten bleibt Bestandteil von [US05](https://trello.com/c/wwodmoO6).

**Abnahme.** Ausgabe und Rückgabe erfassen Gerät und Zubehör, bei der Rückgabe bleiben Fehlteile nachvollziehbar. Für den QR-Umfang muss der Scan das passende Gerät und Zubehör bei beiden Übergaben zuordnen. Bei unlesbarem Code ist die Zuordnung per Kennung oder Auswahl möglich. Der MVP speichert keinen Zahlungsstatus.

**Offen bei Geräteverwaltung und Elternvertretung.** Braucht jedes Zubehörteil einen QR-Code oder genügt ein Code pro Set? Welche Scan-Geräte stehen zur Verfügung und bis wann im Jänner wird der Scan benötigt? Welche Geräte sind kautionspflichtig, wer legt Betrag und Rückzahlungsregeln fest und wer darf Ausleihe oder Zahlung einsehen? Reicht die vorgeschlagene Regelung außerhalb der App?

### B · Diplomarbeiten ab Februar · S. 9

**Story und Priorität.** [US08 · Langzeitausleihe anfragen](https://trello.com/c/Igc8p9UJ) steigt von **Soll** auf **Muss**. Ab Anfang Februar brauchen Diplomarbeitsteams Messgeräte für mehrere Wochen. Die kleinste Ausbaustufe hat Vorrang vor QR-Scan, Rückgabehinweisen, Sammelanfragen und Auswertung. Der vorläufige Platz ist im geplanten Produkt-Sprint 3 nach dem Kernablauf. Sebastian prüft, ob die geplante Übergabe bis Anfang Februar erreichbar ist.

**Abnahme.** Ein Diplomarbeitsteam kann ein Messgerät für mehrere Wochen mit Start und Ende anfragen. Die Geräteverwaltung bestätigt oder lehnt mit kurzer Begründung ab. Ist der Zeitraum belegt, kann die Anfrage nicht doppelt bestätigt werden. Eine bestätigte Langzeitausleihe blockiert den Zeitraum für weitere Buchungen.

**Offen bei Diplomarbeitsbetreuung und Geräteverwaltung.** Was ist der erste verbindliche Ausleihtermin? Welche Messgeräte, Stückzahlen und Fristen werden benötigt? Wer genehmigt Anfragen, wie werden Verlängerungen entschieden und hat eine bereits genehmigte Belegung Vorrang? Stefan legt der Betreuung den kleinsten Umfang und die vorgeschlagenen Verschiebungen zur Bestätigung vor.

### C · Reservierungen für ganze Klassen · S. 10

**Story und Priorität.** [US07 · Mehrere Geräte in einem Antrag bündeln](https://trello.com/c/wxV9lWZt) bleibt **Kann** und rückt hinter die geplanten drei Produkt-Sprints. Der Wunsch nach zwölf Laptops jeden Dienstag ist erfasst. Automatische Serienbuchungen für ein ganzes Semester sind **diesmal nicht** im Umfang. Reguläre Einzelbuchung und die Verfügbarkeitsregel in [US02](https://trello.com/c/CZcEe7BC) bleiben **Muss**.

**Konfliktentscheidung und Abnahme.** Vorschlag für spätere Sammelanfragen ist eine Freigabe je Termin durch die Geräteverwaltung. Eine genehmigungsfähige Anfrage nennt Termin und Stückzahl, beachtet zugesagte Buchungen und lässt ein vom Kunden bestätigtes Mindestkontingent für Einzelanfragen frei. Bei fehlender Kapazität oder unterschrittenem Kontingent wird der betroffene Termin zur Klärung angezeigt. So kann Unterricht geplant werden, während Einzelpersonen weiterhin Zugang haben.

**Offen bei Geräteverwaltung, Lehrpersonen, Schülervertretung und Diplomarbeitsbetreuung.** Welcher Bedarf hat bei Kollisionen Vorrang? Wie viele Geräte bleiben je Kategorie und Tag für Einzelanfragen frei? Welche maximale Dauer und wie viele Termine darf eine Klassenanfrage umfassen? Wer entscheidet über Ausnahmen und wie wird die Regel begründet und bekanntgegeben?

### Y · Demo schon nach Sprint 2 · S. 16

**Neue Story [US10 · Planungsstand früh im Review zeigen](https://trello.com/c/xXQ290ob) · Muss.** Als Kunde möchte ich nach Sprint 2 den erreichten Stand sehen, damit ich vor der weiteren Planung Rückmeldung geben kann. Die Demo wird für das [Review der zweiten Unterrichtseinheit](https://trello.com/c/1pd7m6Km) vorbereitet. Der Terminwunsch ist ausdrücklich vorgezogen.

**Abnahme.** Der im Backlog und im Ablauf belegte Stand zu Reservierung, Ausgabe und Rückgabe wird anhand eines Beispiels mit Testdaten gezeigt. Offener Umfang und Kundenfeedback werden im Review festgehalten. Das Beispiel zeigt die geplante Anwendung anhand der Planungsunterlagen.

**Offen beim Kunden.** Wann findet der frühe Termin statt, wer nimmt teil und welche Abläufe soll die Demo enthalten? Reichen Board und ein durchgespieltes Beispiel mit Testdaten als Format?

### Z · Barrierefreiheit · S. 17

**Neue Story [US11 · Kernablauf barrierefrei bedienen](https://trello.com/c/NTY9oTIE) · Muss.** Als Person mit Seh- oder Hörbeeinträchtigung möchte ich den Geräteverleih selbstständig nutzen können, damit ich Verfügbarkeit, Buchung und Rückgabeinformationen zuverlässig erfasse. Die Vorgabe der Schulleitung gilt für den gesamten geplanten Verleih. US11 führt die gemeinsamen Anforderungen und die Prüfung in der [Definition of Done](https://trello.com/c/W4e3Oamc).

**Abnahme und Definition of Done.** Für jede betroffene Story werden die relevanten Prüfungen eingetragen. US01 und US02 sind per Tastatur mit sichtbarem Fokus bedienbar. Felder, Bedienelemente, Fehlermeldungen und Status sind beschriftet und mit Screenreader nachvollziehbar. In US03 lassen sich Gerät und Zubehör auch manuell auswählen, sobald ein QR-Scan vorgesehen ist. Fehlteile und Gerätesperre (US03/US04) sowie Rückgabehinweise (US06, sobald eingeplant) sind als Text verfügbar. Wesentliche Informationen müssen zusätzlich zu Farbe oder Ton verständlich sein. Für den Abschluss sind die anwendbaren Tastatur-, Screenreader- und Textprüfungen samt Ergebnis dokumentiert.

**Offen bei Schulleitung und Schul-IT.** Welche konkreten Abnahmekriterien, Testgeräte und assistiven Technologien gelten? Wer bestätigt die Abnahme? Welche Anforderungen gelten für weitere Medien, falls sie zum Einsatz kommen?

## Priorisierte Übergabe an Sebastian

| Priorität | Reihenfolge und Planung |
| --- | --- |
| **Muss** | **US01 → US02 mit US05 → US03 → US04.** Kernablauf in den geplanten Produkt-Sprints 1 und 2 absichern. US05 wird bei US02 mit zwei Testkonten und direktem Aufruf einer fremden Buchung geprüft. **US11** von Beginn an in diese Abnahmen aufnehmen. |
| **Muss** | **US10** im Review am Ende von Unterrichts-Sprint 2. Die Vorbereitung läuft im bestehenden Review-Zeitfenster. |
| **Muss** | **US08** als erstes zusätzliches Paket im geplanten Produkt-Sprint 3 für den Start Anfang Februar. Abschlusstest und Übergabe bleiben fest eingeplant. |
| **Soll** | **US03 QR-Erweiterung**, danach **US06 Rückgabehinweise**. Beide außerhalb der aktuellen Sprint-Zusage. Jännertermin für den QR-Scan separat prüfen. US06 behält seinen Nutzen gegen verspätete Rückgaben. |
| **Kann** | **US07 Sammelanfragen** nach den drei Produkt-Sprints, sobald die Freigabe- und Kontingentregeln geklärt sind. **US09 Nutzungsauswertung** danach. Die Auswertung hat gegenüber Abschlusstest und Übergabe weniger Dringlichkeit. |
| **Diesmal nicht** | Kaution mit Zahlungsstatus in der App, automatische Semester-Serienbuchungen und GPS-Ortung. Status und Übergabeprotokoll decken den Bedarf hinter dem früheren GPS-Wunsch ab. |

**Kapazität zur Prüfung.** Je geplantem Produkt-Sprint sind 6 Teamstunden vorgesehen, davon 4,5 h für Arbeitspakete und 1,5 h für Scrum, Integration und Puffer. In Produkt-Sprint 2 werden die Prüfungen aus US11 für die betroffenen Kernpakete mitgeschätzt. QR-Scan und Kaution kommen dort nicht hinzu. Im bisherigen Sprint-3-Plan werden die 1 h für AP 3.1 (US06) zur Neuplanung frei. AP 3.2 war mit 2 h für US07 und US08 zusammen angesetzt und wird auf den Mindestumfang von US08 zugeschnitten. Bei AP 3.3 wird nur der noch separat zu schätzende US09-Anteil frei. US09 war auf Trello als Soll in Sprint 3 geführt, im technischen Abgleich aus Sprint 1 als Kann nach Sprint 3. Dieser Backlog-Stand folgt der technischen Einordnung. [Bisherige Priorisierung und Kapazitätsannahmen](../Backlog-Priorisierung.md)

Sebastian prüft den Aufwand für US08, die Barrierefreiheitskriterien je betroffenem Paket und den freigewordenen Auswertungsanteil. Bei Überhang klärt das Team den kleinsten Lieferumfang und meldet das Terminrisiko. Neue Einzelstunden und feste Zusagen stehen bis zu dieser Prüfung aus.

[Übergabe und späterer Commit-Nachweis auf Trello](https://trello.com/c/7XxmEEKb)

