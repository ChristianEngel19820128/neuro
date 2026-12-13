# Übertragbare Untersuchung und Entscheidungsvorlage

Status: methodischer Vorschlag; keine Messwerte, Produktfreigabe oder regulatorische Bewertung.

## Dokumentationsgrenze

Neuro hält die allgemeine Methode, öffentliche Quellen, synthetische Beispiele, Architekturvarianten und Berechnungsmodelle fest. Eine separate, zugriffsgeschützte betriebliche Dokumentation ergänzt konkrete Produktdaten, Zeitvorgaben, Messwerte, Kosten, Befunde, Freigaben und Entscheidungen. Keine vertraulichen Artefakte oder Rückschlüsse auf interne Projekte in neuro übernehmen.

## Interner Erhebungsbogen (Platzhalter)

| Gegenstand | Zu erheben |
|---|---|
| Bestand | Commit/Snapshot, physische und logische LOC mit Zählmethode, Sprachen, Units, Projekte, generierter und fremder Code, Build-Varianten |
| Schutz und Qualität | Datenklassifikation, zulässige Datenflüsse, Prüfziele, Risikoprioritäten, Freigabeverantwortung |
| Regulatorischer Rahmen | Produktstatus, einschlägige Anforderungen, bestätigte Stichtage, interne Meilensteine, notwendige Nachweise |
| Kapazität | Verfügbare Personentage, Hardware, Lizenz- und Betriebsbudget |
| Pilot | Repräsentativer Prüfumfang, Referenzbefunde, Werkzeug-/Modellversionen, Konfiguration, Vergleichsbasis |

Jede Zahl als Schätzung, Messung oder verbindliche Vorgabe kennzeichnen; Quelle, Zeitpunkt und Unsicherheit festhalten.

## Vergleichbare Kennzahlen

- Abdeckung: analysierbare Dateien/Units und Build-Varianten relativ zum festgelegten Umfang; nicht mit tatsächlicher Prüfqualität gleichsetzen.
- Befundqualität: bestätigte Befunde / geprüfte Meldungen; bekannte erkannte Referenzfehler / alle bekannten Referenzfehler; Schweregrad und Stichprobenverfahren dokumentieren. Unbekannte Fehlerzahl bleibt unbekannt.
- Aufwand: Einrichtungs-, Analyse-, menschliche Validierungs- und Nacharbeitszeit getrennt; Rechenzeit und Kalenderlaufzeit unterscheiden.
- Kosten: Lizenzen, Hardware, API, Betrieb, Integration, Wartung und menschlicher Aufwand; einmalige und wiederkehrende Kosten separat.
- Nachvollziehbarkeit: Anteil geprüfter Befunde mit reproduzierbarer Quellreferenz, Regel/Modellversion, Build-Kontext und dokumentierter Bewertung.
- Nutzen der KI: zusätzliche bestätigte Befunde, vermiedene manuelle Arbeit und zusätzliche Fehlalarme gegenüber klassischer Baseline.
- Vertraulichkeit: Einhaltung freigegebener Datenflüsse als Ausschlusskriterium; nicht durch bessere Punktwerte kompensierbar.

## Vorgehen unter Zeitdruck

1. Anforderungen, Ausschlusskriterien und messbaren Ausgangsbestand klären.
2. Verfügbare Verfahren vergleichen und klassische Baseline früh produktiv nutzbar machen, soweit intern freigegeben.
3. Repräsentativen Pilot mit identischen Prüfaufträgen und Referenzbefunden durchführen; Cloud nur auf synthetischen/öffentlich freigegebenen Daten, wenn echte Daten nicht freigegeben sind.
4. Gesamtkosten und Unsicherheiten extrapolieren, Entscheidungsvarianten mit Begründung und verbleibenden Risiken vorlegen.
5. Auswahl validieren, Einführung und erste verwertbare Prüfergebnisse vor dem intern festgelegten Termin anstreben.

Meilensteine rückwärts vom bestätigten Zieltermin planen; Reserve für Freigaben, Beschaffung, Validierung und Fehlerbehebung vorsehen. Keine vollständige regulatorische Konformität aus einem KI-Review ableiten.

## Öffentlich zugängliche regulatorische Quellen (EU-Beispiel)

- [Verordnung (EU) 2023/607](https://eur-lex.europa.eu/eli/reg/2023/607/oj/deu): Änderungen an MDR Art. 120, bedingte Übergangsfristen 31.12.2027 bzw. 31.12.2028. Anwendbarkeit produktbezogen klären; kein pauschales Nutzungsverbot bereits rechtmäßig in Verkehr gebrachter Produkte.
- [MDCG-Leitlinienübersicht](https://health.ec.europa.eu/medical-devices-sector/new-regulations/guidance-mdcg-endorsed-documents-and-other-guidance_en): insbesondere MDCG 2021-25 Rev. 1 zu Legacy-Produkten.
- [MDR/IVDR-Änderungsvorschlag COM(2025) 1023](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX%3A52025PC1023): Gesetzgebungsverfahren gesondert vom geltenden Recht beobachten; keine Verlängerung voraussetzen.

Leitgedanke: nicht möglichst viel KI einsetzen, sondern ermitteln, wie viel KI tatsächlich notwendig ist.
