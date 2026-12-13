# Übertragung auf ein konkretes Projekt

Status: allgemeine Startvorlage. Ausgefüllte Vorlagen gehören ausschließlich in die freigegebene betriebliche Umgebung.

## Informationsgrenze

ChatGPT (einschließlich privater Chats und Projektdateien), externe Suchdienste und das öffentliche neuro-Repository dienen ausschließlich der Erarbeitung allgemeiner Methoden anhand öffentlicher, freigegebener oder synthetischer Informationen. Keine nicht freigegebenen internen Informationen übertragen, auch nicht als Suchanfrage, Tool-Eingabe, Fehlermeldung oder Anhang.

Im Unternehmen verbleiben Identitäten, Produkt- und Partnerbezüge, konkrete Größenordnungen, Kapazitäten, Fristen, Quellcode, Daten, Konfigurationen, abgeleitete Code-Modelle, Analyseberichte, Befunde und Entscheidungen. Einzelne anonymisierte Merkmale können in Kombination reidentifizierend sein; Pseudonymisierung genügt nicht. Bei Zweifeln keine Weitergabe. Externe Veröffentlichung erfordert die erforderliche betriebliche Freigabe und Beachtung der Rechte an Werkzeugen und Ergebnissen.

Der Wissenstransfer erfolgt primär von neuro nach intern. Rücktransfer nur als freigegebene, nicht identifizierende methodische Erkenntnis oder unabhängig erzeugtes synthetisches Beispiel. Keine automatisierte Synchronisierung interner Daten nach außen.

## Initialisierung (intern)

1. Untersuchungsauftrag, Verantwortliche, Zieltermin und erwartete Entscheidung festhalten.
2. Schutzbedarf, freigegebene Werkzeuge und Datenflüsse klären; Zugriffe, Netzverkehr, Telemetrie, Protokolle und Updates berücksichtigen.
3. Interne Ablage und unveränderlichen Quellstand definieren; Rechte, Sicherung und Trennung von Originalen und Analyseartefakten festlegen.
4. Prüffragen, Qualitätsanforderungen, regulatorische Rahmenbedingungen und Ausschlusskriterien erfassen. Fachliche und regulatorische Bewertung durch Verantwortliche.
5. [Bestandsaufnahme](inventory-template.md) beginnen; Schätzungen von Messungen unterscheiden.
6. [Pilot](pilot-methodology.md) vorbereiten; vorhandene klassische Werkzeuge als Baseline.
7. Varianten, Zeitbudget, offene Fragen und nächste Tätigkeit dokumentieren. Entscheidungsvorlage gemäß [Evaluierung](evaluation-template.md) aufbauen.

## Minimale interne Ablage (Vorschlag)

README.md (Auftrag), CONTEXT.md (Index und Zustand), REQUIREMENTS.md (Anforderungen), INVENTORY.md (Bestand), OPTIONS.md (Varianten), DECISIONS.md (Begründungen), PLAN.md (Meilensteine); analysis/, experiments/, tools/, reports/, references/ nach Bedarf. Originalquellcode getrennt halten. neuro-Quellen mit Version/Commit referenzieren.

## Abschluss des ersten Arbeitsschritts

Ein fortsetzbarer Untersuchungsstand genügt: Auftrag, Grenzen, offene Fragen, erster Inventarstand oder Erhebungsplan, Pilotkandidat und nächste Aktion. Keine KI- oder Architekturwahl ohne ausreichende Grundlage.
