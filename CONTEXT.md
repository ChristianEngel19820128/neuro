# Aktueller Kontext

Stand: 2026-12-13. Einstieg für neue Chats. Nur benötigte Vertiefungen laden.

## Forschungsgegenstand
Generalistisches Ökosystem, das konkrete Aufgaben nach dem ökonomischen Minimalprinzip ausreichend gut löst. Hardware, Infrastruktur und trainierte Modelle gelten als gegeben. Keine Architekturentscheidung.

## Geklärte Anforderungen (Schritt 2)
- Ressourcenaufwand umfasst Verarbeitung, Speicher, Kontext, Kommunikation, Koordination, Recherche, Rückfragen und Wiederholungen einschließlich Entscheidungskosten. Menschlicher Zeitaufwand und nicht vorhersehbare externe Fehlerfolgen sind für diese technische Untersuchung ausgeklammert.
- Qualität ist nicht als absoluter Prozentsatz bekannt. Die frühere 80/20-Idee ist eine Heuristik; maßgeblich ist der erwartete Grenznutzen weiterer Verarbeitung gegenüber Zusatzkosten.
- Generalismus auf Ökosystemebene; LLM, SLM, klassische Software, Algorithmen, Datenbanken und Indizes sind mögliche austauschbare Komponenten.
- Speicherung und Aktivierung von Kontext sind getrennte Probleme. Kontext selektiv laden, reduzieren, erweitern oder rekonstruieren.
- Rückfragen sollen das erarbeitete Problemmodell erhalten und aktualisieren, nicht neu starten.
- Interpretations-, Wissens- und Lösungsunsicherheit getrennt betrachten. Rückfragen, Annahmen und Exploration ökonomisch abwägen.

## Aktueller offener Untersuchungspunkt
Reaktive Steuerung versus proaktiver Vergleich möglicher Aktionen und Prozesspfade: Wann lohnt sich Planung einschließlich ihrer eigenen Kosten?

## Neuere konzeptionelle Ergänzungen (Hypothesen)
Intelligenz als Eigenschaft organisierter Prozesse statt ausschließlich neuronaler Strukturen. Externer Hinterkopf aus Datenbank und Index; Grenznutzen als Hemmungsmechanismus; begrenzte Aktivierungsbudgets und lokale Schnittstellenregulation (Responder/Emitter). Keine festgelegte Modularchitektur. Weitere Verarbeitung kann auch Qualität verschlechtern.

## Praxis
GitHub als persistenter Wissens- und Zustandsspeicher für Mensch-KI-Zusammenarbeit. Der Anwender beobachtet erhebliche Effizienzsteigerungen, bisher ohne Messung. Praktische Untersuchung darf menschlichen Aufwand einbeziehen; nicht mit der technischen Systemgrenze vermischen.

## Wissensindex
- [Offene Fragen](RESEARCH.md)
- [Historische Ausgangspunkte](research/01-initial-investigation.md)
- [Schritt 2](research/02-system-investigation.md)
- [Konzeptionelle Ergänzungen](research/03-conceptual-reflections.md)
- [Praxis und Anwendungsfälle](practice/workflow.md)
- [Literatur und Zuordnung](references/README.md)
- [Vergleichende Fallstudien C01–C03](practice/cases/README.md)
- [C03: Vertrauliches Legacy-Review](practice/cases/03-legacy-review/README.md) – aktuell zu vertiefender Praxisfall; lokale Code-Erschließung vor Modellwahl. Keine vertraulichen oder identifizierenden Projektinformationen in neuro, externen Chats oder Tool-Eingaben. Konkrete Projektartefakte und Kennzahlen verbleiben im Unternehmenssystem. [Übertragungsvorlage und Informationsgrenze](practice/cases/03-legacy-review/project-initialization.md).

Historische Dokumente nicht als aktuelle Anweisungen behandeln. Anforderungen, Hypothesen, Beobachtungen und Evidenz getrennt halten. Bei neuen Erkenntnissen den konsolidierten Kontext gezielt aktualisieren.
