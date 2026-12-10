# Sprintplan und Aufwand · HTL-Verleih

**Unterrichts-Sprint 2 · 10.12.2026 · Technischer Arbeitsentwurf für Sebastian Sitz, mit Codex erstellt.** Der Plan beschreibt drei mögliche Produkt-Sprints mit je 6 Personenstunden. Grundlage sind die beiden Kurs-PDFs aus Teams, der bisherige Sprintplan und die Trello-Karten. Stefan schlägt US08, US10 und US11 als Muss vor. Die Teamfreigabe für diese Vorschläge und die übrigen offenen Prioritäten steht aus. Stundenwerte und Zuschnitte sind Planungsannahmen.

## Rückblick auf Unterrichts-Sprint 1

Die [Teilabgabekarte](https://trello.com/c/IXy3WmN9) steht bei **2/5**. Repo-Link und README sind abgehakt. Der Nachweis für reinen Lesezugriff für AL und BN, dokumentiertes Review samt Retrospektive und Teams-Teilabgabe bleibt auf der Karte offen. [Sprint-1-Protokoll](../sprint-1/scrum-protokoll.md) und [Sprint-1-Aufwandsplan](../sprint-1/sprintplan-aufwand.md) belegen den dokumentierten Stand und die bisherigen Testfälle. Aaron prüft die offenen Nachweise.

`01_Scrum-Projekt_Sprint2.pdf`, S. 2–6, nennt klassenweit fehlende Review- und Retro-Dokumentation, Lücken bei Kriterien und Schätzungen, teilweise unvollständige Boards und fehlende persönliche Git-Nachweise. Für meinen Teil ist der [Sprint-1-Commit 92eea1e](https://github.com/GassnerAaron/HTL-Verleih/commit/92eea1e) sichtbar. Der alte Plan enthält die Buchungs- und Zugriffstests sowie die 6-h-Rechnung. Einzelansätze für die aufgeteilten Pakete in Produkt-Sprint 3 waren offen. Dieser Entwurf ergänzt Einzelansätze, Abhängigkeiten und prüfbare Kriterien. Sprint-1-Review und Retro samt konkreter Maßnahme und PDF-Nachweis sind mit Aaron zu klären. Der Plan dokumentiert nur belegte Ergebnisse.

## Abgleich der fünf Meldungen

Quellenstellen aus `02_Sprint2_Kundenmeldungen_alle.pdf`. Abgeglichen mit [Stefans Arbeitsstand](product-backlog.md) und den Story-Karten. **Offen** bezeichnet die ausstehende Teamfreigabe der Priorität. Die Reihenfolge unten ist ein technischer Vorschlag für die Kapazitätsrechnung.

| Meldung | Story und Arbeitspaket | Priorität und Vorschlag | Zusätzlicher Aufwand und Abhängigkeit | Akzeptanzkriterium für den Änderungsvorschlag |
| --- | --- | --- | --- | --- |
| A · QR-Codes für Jännerinventur und Kaution · S. 8 | US03/05, AP 2.1/2.2 manuell, eigenes QR-Paket | Offen. Manuelle Ausgabe und Rückgabe in Produkt-Sprint 2. QR verschieben und Inventurtermin gesondert klären. Kautionsregel außerhalb der App vorschlagen. | QR **2,0–3,0 h** für Zuordnung, Scan und Test auf einem vorgesehenen Handy, abhängig von verfügbaren Codes/Scan-Geräten und Entscheidung je Teil oder Set. App-Kaution separat offen, abhängig von Betrag, Rückzahlung, Zugriff und Prozessverantwortung. | Codes für Gerät und Zubehör ordnen bei Ausgabe und Rückgabe den richtigen Datensatz zu. Ein unlesbarer Code kann per Kennung ersetzt werden. Die manuelle MVP-Abnahme dokumentiert Fehlteile und benötigt keine Zahlungsdaten. |
| B · Messgeräte ab Anfang Februar · S. 9 | US08, eigenes Paket in Produkt-Sprint 3 aus AP 3.2 | **Muss (Vorschlag von Stefan, Teamfreigabe offen).** Minimalen Langzeitverleih vor Komfortfunktionen einplanen, damit der Februarbedarf geprüft werden kann. | **1,75–2,25 h** inkl. Text-/Tastaturprüfung, unter Wiederverwendung von US02, US05 und der Verfügbarkeitsprüfung. Erster fester Termin, Frist, Messgeräte und Genehmigungsrolle vom PO klären lassen. | Ein Diplomarbeitsteam fragt ein Messgerät für mehrere Wochen mit Anfang und Ende an. Die Verwaltung kann mit Begründung ablehnen oder bestätigen. Ist der Zeitraum inzwischen belegt, scheitert die Bestätigung. Erfolgreich genehmigte Zeiträume zählen bei allen weiteren Buchungen als belegt. |
| C · Zwölf Laptops jeden Dienstag · S. 10 | US07, eigenes Paket aus AP 3.2. US01/02 liefern Kapazitätsprüfung | Offen. Einzeltermine der Sammelanfrage nach Produkt-Sprint 3. Automatische Semester-Serien separat entscheiden. | **1,0–1,5 h** für Einzeltermine bei vorhandener Freigabe und geklärter Kontingentregel. Serienbuchung offen. Vorrang für Unterricht, Diplomarbeit und Einzelanfragen, Kontingent und Höchstdauer mit Stefan und Geräteverwaltung klären. | Bei zwölf angefragten und elf verfügbaren Laptops wird eine Bestätigung über zwölf verweigert. Das gilt auch bei zwölf freien Laptops, falls ein vereinbartes Kontingent von mindestens einem Gerät für Einzelanfragen unterschritten würde. Der betroffene Termin und der Grund sind sichtbar. |
| Y · Demo nach Sprint 2 · S. 16 | [US10](https://trello.com/c/xXQ290ob), [Unterrichtsreview](https://trello.com/c/1pd7m6Km) | **Muss (Vorschlag von Stefan, Teamfreigabe offen).** Vorgezogenen Termin im Unterrichts-Sprint 2 vorsehen. | **15–25 Personenminuten für Vorbereitung** im Unterrichtsplan. Demo im bestehenden Review-Zeitfenster. Kundenvertretung, Termin und Format sind zu bestätigen. | Am Beispiel eines Testgeräts zeigen die Planungsunterlagen eine Reservierung, Ausgabe und Rückgabe mit fehlendem Zubehör. Ergebnis, ausgelassener Umfang und tatsächliches Kundenfeedback werden im Review festgehalten. |
| Z · Barrierefreiheit für alle Anwendungen · S. 17 | [US11](https://trello.com/c/NTY9oTIE), AP 1.1–1.3, AP 2.1–2.3 und Abnahme von US08 | **Muss (Vorschlag von Stefan, Teamfreigabe offen).** Die Vorgabe der Schulleitung gilt für den gesamten geplanten Verleih. Barrierefreiheit in die DoD und jedes betroffene Paket aufnehmen. | Gegenüber dem bisherigen Zuschnitt **+0,75 h in Sprint 1, +0,5 h in Sprint 2**. In Sprint 3 stecken die Prüfungen im Ansatz für US08 und im Abschlusstest. Voraussetzung sind native, beschriftete Bedienelemente und ein vereinbarter Screenreader. Testumgebung und Abnahme mit Schul-IT klären. | Nur per Tastatur mit sichtbarem Fokus den Ablauf Katalog → Buchung → eigener Status und als Verwaltung Ausgabe → Rückgabe → Schadensstatus abschließen. Screenreader gibt Feldnamen, Fehler und Status verständlich aus. Fehlteile, Sperren und Fristen bleiben als Text verständlich. Bei späterem QR-Scan bleibt die Eingabe per Kennung möglich. |

Trello sieht für US05 eine Prüfung in Sprint 2 vor. Der Repo-Plan testet eigene und fremde Buchungen bereits in Sprint 1 mit US02. Dieser Entwurf behält den frühen Test bei und ergänzt in Sprint 2 die Zugriffsprüfung für Übergaben und Schäden. US09 steht auf der Story-Karte als Soll in Sprint 3. Stefans Arbeitsstand und der technische Entwurf verschieben die Auswertung hinter Sprint 3. Trello-Abweichungen bleiben bis zur Teamabstimmung sichtbar. [US05](https://trello.com/c/wwodmoO6) · [US09](https://trello.com/c/c00WJaq9)

## Arbeitspakete und prüfbare Abnahme

Die Einzelwerte in Sprint 1 und 2 starten bei den bisherigen Trello-Ansätzen. Die Tabelle zeigt einen engeren Zuschnitt einschließlich der Story-Abnahme und der Barrierefreiheitsprüfung. Das Team prüft die Einsparungen vor einer Zusage. Vorausgesetzt sind ein nutzbares Grundgerüst, vorbereitete Konten für zwei Ausleihende und die Geräteverwaltung sowie Testgeräte und Zubehördaten.

| Sprint · Paket · Story | Geplanter Aufwand | Abhängigkeit | Prüffall und erwartetes Ergebnis |
| --- | ---: | --- | --- |
| 1 · [AP 1.1 Datenmodell und Katalog](https://trello.com/c/KiKBRya7) · US01/11 | 1,25 h (1,5 + 0,25 − 0,5) | Grundgerüst und Testgeräte | Zwei Laptops im Bestand ergeben zwei Katalogeinträge derselben Kategorie. Der Zeitraumtest gehört zur Integration nach AP 1.2. |
| 1 · [AP 1.2 Zeitraum und Einzelreservierung](https://trello.com/c/aL7DtMgO) · US01/02/11 | 1,75 h (1,75 + 0,25 − 0,25) | AP 1.1, für Abnahme auch AP 1.3 | A bucht das letzte freie Gerät und sieht Gerät, Zeitraum, Rückgabedatum und Status. Zwei konkurrierende Buchungen für dasselbe Gerät und einen überschneidenden Zeitraum ergeben genau eine gespeicherte Buchung und eine verständliche Ablehnung. |
| 1 · [AP 1.3 Rollen und eigene Buchungen](https://trello.com/c/b3H9oAgF) · US02/05/11 | 1,5 h (1,25 + 0,25) | Testkonten, gespeicherte Buchungen aus AP 1.2 für den Abnahmetest | A und B sehen je ihre eigene Buchung. Beide Direktaufrufe der jeweils fremden Buchung werden abgewiesen, ohne Buchungsdetails auszugeben. |
| 2 · [AP 2.1 Ausgabe und Zubehörprüfung](https://trello.com/c/MoExzeBh) · US03/05/11 | 1,5 h (1,5 + 0,25 − 0,25) | Bestätigte Reservierung und Rollen aus Sprint 1, Zubehörliste | Die Geräteverwaltung gibt eine bestätigte Reservierung aus und speichert das mitgegebene Zubehör. Nach erneutem Öffnen zeigt das Protokoll denselben Bestand. Ein Ausleihkonto kann die Ausgabe nicht buchen. |
| 2 · [AP 2.2 Rückgabe und Fehlteile](https://trello.com/c/zejzjfvn) · US03/11 | 1,5 h (1,5 + 0,25 − 0,25) | AP 2.1 | Die Verwaltung nimmt ein Gerät zurück, dessen mitgegebenes Ladekabel fehlt. Der Status wechselt auf zurückgegeben und das Ladekabel bleibt beim Vorgang als Fehlteil sichtbar. Bei einer vollständigen Rückgabe erscheint kein Fehlteil. |
| 2 · [AP 2.3 Schaden, Sperre und Freigabe](https://trello.com/c/fyBdnFJQ) · US04/05/11 | 1,5 h | Geräte-, Buchungs- und Rollenmodell aus Sprint 1, AP 2.2 für den Test bei Rückgabe | Die Verwaltung speichert Gerät, Zeitpunkt, Beschreibung und Bearbeitungsstatus zur Meldung. Nach Sperre sinkt die freie Stückzahl und eine neue Buchung wird abgewiesen. Bestehende betroffene Reservierungen sind für die Verwaltung sichtbar. Ein Ausleihkonto kann weder Schadensdaten fremder Vorgänge öffnen noch das Gerät freigeben. Die Verwaltung kann es nach Prüfung freigeben. |
| 3 · AP 3.2 Langzeitverleih · [US08](https://trello.com/c/Igc8p9UJ)/US11 | 1,75–2,25 h | AP 1.2/1.3, abgestimmte Freigabe und Leihfrist | Mehrwöchige Anfrage, Ablehnung, Bestätigung und konkurrierende Buchung mit beschriftetem Formular, Tastatur und Screenreader prüfen. |
| 3 · [AP 3.3 Abschlusstest und Übergabe](https://trello.com/c/roov7oUI) | 1,0–1,5 h | Abgenommene Kernpakete aus Sprint 1/2 und der für Sprint 3 zugesagte Umfang | Durchgängigen Test von Einzel- und Langzeitbuchung bis Rückgabe mit Fehlteil und Gerätesperre vorführen. Rechte, Barrierefreiheit, Startanleitung und Testergebnisse dokumentieren. |

**Integrationstest nach AP 1.2 (US01/US02).** AP 1.1 liefert zwei freie Laptops derselben Kategorie, AP 1.2 speichert eine Buchung für einen Laptop. Im gebuchten Zeitraum ist im Katalog genau der zweite Laptop frei. Für einen nicht überlappenden Zeitraum bleiben beide frei. Im geplanten Vollumfang sinkt auch die freie Stückzahl der Kategorie von zwei auf eins. Ein vertauschter Von-bis-Zeitraum ergibt eine verständliche Fehlermeldung. Für diesen Test sind 0,25 h innerhalb von AP 1.2 eingeplant.

Der Abschlusstest prüft das Zusammenspiel der bereits abgenommenen Teile. Die Produkt-DoD verlangt außerdem erfüllte Kriterien, Rechteprüfung, Integration und einen vorführbaren Stand. Für die Schulplanung steht das Gegenlesen des Entwurfs durch ein weiteres Teammitglied aus. [Definition of Done](https://trello.com/c/W4e3Oamc)

## Kapazität und Verschiebungen

**Je Woche** stehen 3 × 2 h = **6 Personenstunden** bereit. Davon sind **1,5 h** für Scrum-Events, Integration und Puffer eingeplant. Für Arbeitspakete bleiben **4,5 h**. Über drei Wochen sind das 18 h gesamt und 13,5 h für Pakete. Stunden sind Personenstunden, auch bei gemeinsamen Terminen.

| Produkt-Sprint | Ziel und geplantes Inkrement | Arbeitspakete inkl. Story-Tests | Gesamt inkl. 1,5 h | Freie Kapazität |
| --- | --- | ---: | ---: | ---: |
| 1 | Katalog, Zeitraum, Einzelreservierung, Buchungszugriff | 1,25 + 1,75 + 1,5 = 4,5 h | **6,0 h** | **0 h** |
| 2 | Ausgabe, Rückgabe mit Zubehör, Fehlteile und Defektsperre | 1,5 + 1,5 + 1,5 = 4,5 h | **6,0 h** | **0 h** |
| 3 | Minimaler Langzeitverleih, Abschlusstest und Übergabe | 1,75–2,25 + 1,0–1,5 = 2,75–3,75 h | **4,25–5,25 h** | **0,75–1,75 h** |
| **Gesamt** | | **11,75–12,75 h** | **16,25–17,25 h** | **0,75–1,75 h** |

Sprint 1 setzt vorbereitete Testgeräte und einen einfachen Listenkatalog ohne separate Katalogpflege voraus (AP 1.1, −0,5 h). Verfügbarkeitsabfrage und Buchung verwenden dieselbe Zeitraumprüfung (AP 1.2, −0,25 h). Sprint 2 verwendet eine vorbereitete Zubehörliste und dieselbe beschriftete Checkliste für Ausgabe und Rückgabe (AP 2.1 und 2.2, jeweils −0,25 h). Sichtbare Textstatus und vorhandene Formular-Bausteine werden in AP 2.3 mitgeprüft. Scheitern die Einsparungen, liegen die ersten beiden Sprints vor einem neuen Zuschnitt bei **6,75 h** und **6,5 h**. Für diesen Fall hat Stefan die folgenden Verschiebungen bestätigt. Das Team prüft die Einsparungen.

Je Person sind 2 h pro Sprint verfügbar. Bei gleichmäßig je 0,5 h für die gemeinsamen Zeiten bleiben je 1,5 h Paketarbeit. Vorschlag für Sprint 1: Die Person mit AP 1.1 übernimmt nach Abschluss von AP 1.2 dessen 0,25-h-Integrationstest. Sprint 2 passt mit einem Paket pro Person. Im oberen Szenario für Sprint 3 teilt das Team US08 in Anfrage (1,25 h) und Freigabe/Kollisionstests (1,0 h). Die dritte Person übernimmt Abschlusstest und Übergabe (1,5 h).

### Stefans Entscheidung bei Überhang

Stefan hat am 10.12.2026 um 13:51 Uhr in Teams beiden Verschiebungen für den Fall zugestimmt, dass der jeweilige Überhang bleibt. Die Einsparungen sind Zielwerte. Das Team schätzt beide Zuschnitte nach und prüft sie gegen die 6 Personenstunden je Sprint.

| Überhang | Von Stefan bestätigte Verschiebung bei Überhang | Abnahme bei kleinerem Umfang |
| --- | --- | --- |
| Produkt-Sprint 1 · **0,75 h** | Berechnung, Anzeige und Prüfung der freien Stückzahl je Gerätekategorie aus US01 in ein späteres Paket verschieben. Ziel **−0,75 h**, damit **6,0 h**. | Der Katalog zeigt für den gewählten Zeitraum weiterhin freie Einzelgeräte. Im Integrationstest bleibt nach der Buchung genau der zweite Laptop frei. Der Buchungsschutz und die barrierefreie Bedienung bleiben Teil der Abnahme. |
| Produkt-Sprint 2 · **0,5 h** | Separate Freigabemaske für gesperrte Geräte aus US04 in ein späteres Paket verschieben. Ziel **−0,5 h**, damit **6,0 h**. Geräte bleiben gesperrt, bis sie nach dem mit der Geräteverwaltung vereinbarten Verfahren freigegeben werden. | Sofortsperre, Ausschluss von Neubuchungen, Sichtbarkeit betroffener Reservierungen, Zubehörprüfung und Barrierefreiheit bleiben Teil der Abnahme. Die Freigabeprüfung wandert mit der Maske. |

Die beiden verschobenen Teile sind nach dem ersten Ausleihtermin eingeordnet. Wenn beide mit zusammen 1,25 h Zusatzaufwand in Produkt-Sprint 3 fallen, steigt die obere Schätzung auf **6,5 h**. Stefan bestätigt für Produkt-Sprint 3 den Vorrang für Langzeitausleihe, Abschlusstest und Übergabe. Das Team entscheidet nach der Nachschätzung, bei welchem Sprint der kleinere Umfang nötig ist.

### Terminprüfung für die Messgeräte

Die Kundenmeldung nennt **Anfang Februar 2027**. Stefan bestätigt den **29. Jänner 2027 als Planungsziel für die abgenommene Übergabe**. Der **erste verbindliche Ausleihtermin im Februar** bleibt offen. Der 1. Februar dient weiterhin als früheste Annahme für die Rückwärtsplanung. Für das Übergabeziel müssen drei verfügbare Produkt-Sprintwochen spätestens ab **11. Jänner** beginnen.

| Planwoche | Ergebnis auf dem Terminpfad |
| --- | --- |
| 11.–17. Jänner · Produkt-Sprint 1 | Katalog, Verfügbarkeit, Reservierung und Rollen abgenommen. Den tatsächlichen Gerätebestand und mögliche Kollisionen für den ersten Februartermin mit der Geräteverwaltung prüfen. |
| 18.–24. Jänner · Produkt-Sprint 2 | Ausgabe, Rückgabe und Sperre abgenommen. Stefan klärt vor Sprint 3 mit Geräteverwaltung und Diplomarbeitsbetreuung das Datum, Messgerätetypen, Stückzahlen, Bestand, Leihdauer, Freigaberegel und die Zuständigkeit bei Konflikten. |
| 25.–31. Jänner · Produkt-Sprint 3 | US08 erhält zuerst 1,75–2,25 h, Abschlusstest und Übergabe 1,0–1,5 h. Bis 29. Jänner eine mehrwöchige Reservierung mit den vereinbarten Gerätetypen und Stückzahlen durchspielen. Die Geräteverwaltung bestätigt separat, dass die benötigten Geräte am Ausleihtermin tatsächlich verfügbar und ausgabebereit sind. |

**Ergebnis:** Die Umsetzung von US08 passt rechnerisch in die dritte Woche. Der Februarbedarf ist erst abgesichert, wenn Sprintwochen, Ausleihtermin, Bestand und Freigabe bestätigt sind. Fehlt vor Sprint 3 eine Voraussetzung, meldet Stefan das Terminrisiko und klärt mit der Geräteverwaltung eine manuelle Reservierung und Ausgabe als Übergang.

**Weitere Verschiebungsvorschläge.** QR passt selbst bei 1,75 h Rest in Sprint 3 nicht hinein. Für Jänner muss Stefan den Inventurtermin und die manuelle Zwischenlösung klären. Rückgabehinweis US06 kostet laut Board 1,0 h, mit eingeplanter barrierefreier Abnahme vorläufig 1,25 h. Er passt im oberen Aufwandsszenario nicht zuverlässig hinein und bleibt hinter dem Februarbedarf. US07 und US09 bleiben nach Sprint 3. Die Semester-Serie und Kaution in der App sind im aktuellen Zuschnitt nicht vorgesehen. Stefan bestätigt die Prioritäten und legt dem Kunden Termin, kleinsten Umfang und Verschiebungen zur Abstimmung vor.

## Offene Schätzungen für Aaron

- **Sebastian und Team:** Zuschnitt und Einsparungen aus Sprint 1/2 mit Grundgerüst und Testkonten prüfen. Bei verbleibendem Überhang die von Stefan bestätigten Zuschnitte für 0,75 h bzw. 0,5 h nachschätzen und im Team entscheiden.
- **Stefan mit Geräteverwaltung und Diplomarbeitsbetreuung:** Ersten Februartermin, Messgerätebedarf, Bestand, Leihdauer, Freigabe und Konfliktentscheidung klären. Kontingent für US07 separat mit der Geräteverwaltung abstimmen. **Sebastian:** US08 und US07 nach den Regelentscheidungen separat schätzen. QR nach Wahl der Scan-Geräte und Zubehörkennzeichnung nachschätzen. Kaution und Serienfunktion haben noch keinen belastbaren Umfang.
- **Aaron und Team:** Aufwand für Abschlusstest und Übergabe in AP 3.3 bestätigen. Der frühere 1,5-h-Ansatz umfasste auch US09. Der freigewordene Auswertungsanteil ist noch offen. Frühdemo im Unterrichtsreview und Gegenlesen dieses Entwurfs einplanen.
- **Stefan und Schul-IT:** Abnahmekriterien, Testumgebung und zuständige Abnahme für Barrierefreiheit klären. Die fünf Zuordnungen und der Budgetvorschlag stehen zur Abstimmung.

[Trello · Unterricht 2, Sprintplanung](https://trello.com/c/aTqIbKWt) · [Scrum-Protokoll Sprint 2](scrum-protokoll.md)
