# Entscheidungsvarianten und Aufwandsschätzung

Stand: 2026-12-13. Generischer Vergleich für große vertrauliche Legacy-Codebasen; keine realen Unternehmenszahlen, keine Produktauswahl. Ziel ist eine umsetzbare Entscheidung innerhalb eines begrenzten Untersuchungszeitraums.

## Varianten
A: Klassische lokale Analyse als Referenz.
B: Externer Agent mit direktem Zugriff; nur bei explizit zulässiger externer Verarbeitung.
C: Externe API mit selektivem Retrieval; auch Ausschnitte sind geschützt, daher dieselbe Freigabe erforderlich.
D: Lokales Modell mit direktem Codezugriff und begrenzten Werkzeugrechten.
E: Lokale Analyse, Code-Modell und lokales Modell.
F: Extern entwickelte generische Prüfwerkzeuge, lokal geprüfte Ausführung, Code-Modell und optionales lokales Modell.
Managed/private Cloud oder vertraglich abgesicherte externe Verarbeitung als Untervarianten B/C prüfen; Datenresidenz und Aufbewahrung sind nicht gleich lokaler Inferenz.

## Kostenmodell (hypothetisch, pro 1 Mio. physischer Codezeilen)
Annahmen: 15 Tokens/Zeile (Sensitivität 10–20; tatsächlich lokal messen); 15 Mio. Code-Tokens. Eingabemultiplikator m umfasst Wiederholungen, zusätzliche Kontexte und Prompts; Ausgabe = 5 % der gesamten Eingabe als reine Szenarioannahme einschließlich abrechenbarer Reasoning-Tokens. Keine Cache-/Batch-Rabatte. Kosten in USD, ohne Tools, Lizenzen, Infrastruktur, Steuern, menschliche Prüfung oder Integration.

Kosten = 15 * m * (Eingabepreis + 0,05 * Ausgabepreis), Preise pro Mio. Tokens.

| Szenario | m | Input Mio. | Output Mio. | 2/10 USD | 4/20 USD | 8/40 USD |
|---|---:|---:|---:|---:|---:|---:|
| Ein Lesedurchlauf | 1 | 15 | 0,75 | 37,50 | 75 | 150 |
| Mehrfachanalyse | 5 | 75 | 3,75 | 187,50 | 375 | 750 |
| Intensive Exploration | 20 | 300 | 15 | 750 | 1500 | 3000 |

Multiplikatoren sind keine Vorhersagen. Nicht jede Zeile muss gelesen werden; einzelne Zeilen können mehrfach geladen werden. Lesedurchlauf ist kein vollständiger Review. Preise verifizieren zum Entscheidungszeitpunkt: [OpenAI API](https://developers.openai.com/api/docs/pricing), [Claude API](https://platform.claude.com/docs/en/about-claude/pricing). Preise 2/10, 4/20, 8/40 entsprechen am Stichtag beispielsweise GPT-6.2 Sol bzw. Claude Sonnet 5.5, Claude Opus 5.5 und GPT-6.3 Astra bzw. Claude Fable 5.2. Copilot PR-Review ist ein anderer Abrechnungs- und Anwendungsfall; [GitHub-Dokumentation](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review).

## Evaluierung
Identische synthetische oder freigegebene repräsentative Testbasis, Prüfaufträge und Referenzbefunde für alle zulässigen Varianten. Cloud-Varianten ohne Freigabe nur auf öffentlichen/synthetischen Daten evaluieren. Messen: Abdeckung, bestätigte Befunde, übersehene Referenzfehler, Fehlalarme, Nachvollziehbarkeit, Zeit und Aufwand für menschliche Prüfung, Kosten, Betrieb und Integration. Keine Gleichsetzung mit vollständiger Sicherheit.

## Ablauf
Anforderungen und Ausschlusskriterien klären; Werkzeuge und Varianten sichten; kleiner Pilot; Aufwand extrapolieren mit Bandbreiten; Entscheidungsvorlage und Einführung planen. Klassische Analyzer als vorhandene Kandidaten prüfen (Lite und Vollversion nicht gleichsetzen). DelphiAST bietet eine ergänzende Syntaxbasis, aber keine projektweite Symbolauflösung.

Keine geschützten Artefakte oder realen Befunde in diesem öffentlichen Repository.
