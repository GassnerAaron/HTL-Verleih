# Kundenauftrag und MVP-Entscheidung · HTL-Verleih

Stand 03.12.2026 · Sprint 1 der Schulplanung · Arbeitsentwurf für Stefan

## Kundenauftrag

Die Schule verwaltet den Geräteverleih derzeit mit Excel, E-Mails und Zetteln. Dadurch sind Verfügbarkeiten unklar, Rückgaben kommen zu spät und Zubehör fehlt. Die erste Version soll den durchgehenden Ablauf abdecken: Ein verfügbares Gerät für einen Zeitraum finden und reservieren, es mit Zubehör ausgeben und zurücknehmen sowie Defekte erfassen und betroffene Geräte sperren.

Schülerinnen und Schüler wünschen eine Verfügbarkeitsanzeige, Rückgabeerinnerungen und schlagen GPS vor. Lehrpersonen wollen mehrere Geräte gemeinsam anfragen. Diplomarbeitsteams brauchen längere Leihfristen. Die Geräteverwaltung will Zubehör nachvollziehen und defekte Geräte sperren. Die Direktion wünscht Nutzungszahlen. Die Elternvertretung fragt nach Schadensmeldungen und dem Schutz von Ausleihdaten.

## MoSCoW und Begründung

Stefan (Product Owner) befürwortet MoSCoW und hat die Einstufungen zu US01, US03, US06 und US07 sowie den GPS-Ausschluss vorgegeben. Die übrigen Einstufungen sind Vorschläge zur Bestätigung im Team. Die Kundenregeln unten sind offen.

| Priorität | Anforderung | Begründung |
| --- | --- | --- |
| Muss | **US01 · Geräteverfügbarkeit für einen Zeitraum anzeigen** | Ausleihende brauchen eine verlässliche Grundlage für ihre Reservierung. |
| Muss | **US02 · Ein Gerät reservieren und den Buchungsstatus sehen** | Die Reservierung sichert den Zeitraum. Überschneidende Buchungen desselben Geräts müssen verhindert werden. |
| Muss | **US03 · Ausgabe und Rückgabe mit Zubehör erfassen** | Die Geräteverwaltung kann nachvollziehen, was ausgegeben und vollständig zurückgebracht wurde. |
| Muss | **US04 · Schäden einfach erfassen und defekte Geräte sperren** | Defekte Geräte dürfen für neue Buchungen nicht verfügbar sein. Betroffene bestehende Reservierungen müssen für die Verwaltung sichtbar sein. |
| Muss | **US05 · Buchungsdaten schützen** | Ausleihende sehen ausschließlich ihre eigenen gespeicherten Buchungen. Der Zugriffsschutz wird als Teil der Abnahme von US02 mitgeprüft. |
| Soll | **US06 · Rückgabehinweis anzeigen** | Der Hinweis hilft gegen verspätete Rückgaben. Als schlanke erste Variante ist ein Hinweis im Konto vorgesehen. Zeitpunkt und Kanal sind mit dem Kunden zu klären. |
| Soll | **US08 · Langzeitausleihe anfragen** | Diplomarbeitsteams brauchen längere Fristen. Die Planung hängt von der Leihdauer, den Ausnahmen und der Genehmigung ab. |
| Kann | **US07 · Mehrere Geräte in einer Anfrage bündeln** | Einzelanfragen decken den Bedarf im Kern ab. Sammelanfragen sparen Lehrpersonen Zeit und kommen bei Restkapazität infrage. |
| Kann | **US09 · Gerätenutzung zusammengefasst auswerten** | Die Direktion erhält eine Grundlage für Anschaffungen. Der technische Abgleich sieht die Auswertung erst nach Sprint 3 vor. Die Story-Karte führt sie derzeit noch als Soll in Sprint 3. |
| Diesmal nicht | **GPS-Ortung** | Ein Standort zeigt weder die Verfügbarkeit für einen Zeitraum noch Vollständigkeit oder Gerätezustand. GPS bringt zusätzliche Hardware, Betriebsaufwand und Standortdaten mit sich. Gerätestatus und Übergabeprotokoll decken den Bedarf für das MVP ab. |

Für die geplante Umsetzung stehen drei einwöchige Produkt-Sprints mit je sechs Teamstunden zur Verfügung, insgesamt 18 Stunden. Die Planung setzt zuerst auf Katalog, Reservierung und Zugriffsschutz, danach auf Ausgabe, Rückgabe und Defektsperre. In Sprint 3 haben Abschlusstest und Übergabe Vorrang. Soll- und Kann-Funktionen brauchen geklärte Regeln und freie Kapazität.

## Offene Kundenfragen

| Thema | Frage zur Klärung |
| --- | --- |
| Reservierung und Freigabe | Wer darf reservieren oder für eine Klasse anfragen? Werden Einzelanfragen automatisch bestätigt oder durch die Geräteverwaltung freigegeben? Wer entscheidet bei konkurrierenden Anfragen? |
| Abholung, Rückgabe und Leihdauer | Wie laufen Abholung und Rückgabe ab? Welche Standard- und Höchstfristen gelten? Wer genehmigt Verlängerungen und Langzeitausleihen? |
| Zubehör und Schäden | Welches Zubehör muss pro Gerät bei Ausgabe und Rückgabe geprüft werden? Wie werden Fehlteile und Schäden erfasst? Wer bearbeitet Meldungen, kümmert sich um betroffene Buchungen und hebt eine Sperre auf? |
| Rückgabeerinnerung | Wann, an wen und über welchen Kanal soll erinnert werden? Genügt der vorgeschlagene Hinweis im Schulkonto? |
| Schul-Login und Datenschutz | Welcher Schul-Login steht zur Verfügung? Welche personenbezogenen Daten braucht die Verwaltung, wer darf sie sehen und wie lange werden sie aufbewahrt? Bis zur Klärung sind Testkonten und Testdaten vorgesehen. |
| Nutzungsauswertung | Welche Kennzahlen und Zeiträume braucht die Direktion? Genügen zusammengefasste Ausleihzahlen je Gerätekategorie? |

Stefan sammelt als Product Owner die Rückmeldungen der Geräteverwaltung, der Schul-IT und der weiteren betroffenen Ansprechpersonen. Bestätigte Regeln fließen in die betroffenen Stories und Akzeptanzkriterien ein.

Grundlagen und Detailstand · [Backlog-Priorisierung](https://github.com/GassnerAaron/HTL-Verleih/blob/main/dokumentation/Backlog-Priorisierung.md) · [Projektjournal](https://github.com/GassnerAaron/HTL-Verleih/blob/main/dokumentation/Projektjournal.md) · [Sprintplan und Aufwand](https://github.com/GassnerAaron/HTL-Verleih/blob/main/dokumentation/sprint-1/sprintplan-aufwand.md) · [Trello · Kundenauftrag und offene Wünsche](https://trello.com/c/T4RT1SpO) · [Trello · Backlog-Entscheidungen und offene Kundenfragen](https://trello.com/c/yX3OeXYX)
