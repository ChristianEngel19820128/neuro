# Pilotmethodik für vergleichende Code-Reviews

Status: Vorschlag, nicht empirisch validiert. Reale Pilotdaten und Ergebnisse bleiben intern. Externe Modelle nur mit öffentlichen oder synthetischen Testfällen einsetzen, sofern keine gesonderte Freigabe besteht.

## Versuchsaufbau

- Prüfziele und zulässige Datenflüsse vorab definieren. Sicherheitsanforderungen sind Ausschlusskriterien, kein verrechenbarer Punktwert.
- Repräsentativen lokalen Ausschnitt wählen: Syntaxvarianten, Abhängigkeiten, Build-Kontexte, Formulare, Datenzugriffe und bekannte Referenzbefunde, soweit relevant. Synthetische Fälle separat kennzeichnen; keine Gleichwertigkeit mit realer Software unterstellen.
- Gleiche Prüfaufträge und Referenzbasis je vergleichbarer Variante. Klassische lokale Analyse als Baseline; lokale Modellanalyse, Index-gestützte Analyse und hybride Werkzeuge ergänzend. Externe Modelle auf derselben öffentlich/synthetisch zulässigen Basis vergleichen; Ergebnisse auf unterschiedlichen Beständen nicht direkt gleichsetzen.
- Werkzeug- und Modellversion, Konfiguration, Snapshot, Eingabebudget, Laufzeit, Hardware, Wiederholungen und Ausfälle erfassen. Stochastische Ergebnisse bei vertretbarem Aufwand wiederholen.
- Prüfergebnisse getrennt nach Beobachtung, Ableitung und Modellbehauptung verwalten. Fachliche Beurteilung anhand von Anforderungen und unabhängigen Nachweisen. Nicht erkannte oder nicht prüfbare Bereiche dokumentieren.

## Messung

| Kennzahl | Definition |
|---|---|
| Analysierbarkeit | erfolgreich analysierte Einheiten / Einheiten im festgelegten Umfang |
| Bestätigungsquote | bestätigte eindeutige Befunde / menschlich überprüfte eindeutige Meldungen |
| Referenzabdeckung | erkannte bekannte Referenzfehler / bekannte Referenzfehler im Prüfauftrag |
| Prüfaufwand | Einrichtungs-, Maschinen-, menschliche Prüf- und Nacharbeitszeit getrennt |
| Kosten | einmalige und laufende Kosten; Integration und Wartung getrennt |
| Nachvollziehbarkeit | belegte Quellstelle, Prüfmethode, Version und Validierungsstatus |
| Zusatznutzen | bestätigte zusätzliche Befunde bzw. vermiedene Arbeit gegenüber Baseline, bei vergleichbarem Prüfziel |
| Inkrementelle Analyse | Umfang, Zeit und Aufwand bei definierten Änderungen |

Keine Schlussfolgerung über unbekannte Fehlerpopulation oder regulatorische Konformität aus diesen Kennzahlen. Fehlalarme, Dubletten, unbewertete Meldungen und Schweregrad getrennt erfassen.

## Entscheidung und Abbruch

Vor dem Pilot festlegen, welche Nachweise, Mindestqualität und Ressourcenlimits eine weitere Untersuchung rechtfertigen. Bei Sicherheitsverstoß sofort stoppen; bei geringem Zusatznutzen oder zu hohem Aufwand Variante zurückstellen und Begründung sichern. Extrapolation mit Bandbreiten und Annahmen; Abhängigkeiten und nichtlineare Skalierung berücksichtigen. Keine automatische Produktivfreigabe aus Pilotresultaten.

Siehe [Varianten und Kosten](options-and-costs.md) und [Entscheidungsvorlage](evaluation-template.md).
