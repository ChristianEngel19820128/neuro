# Agent Instructions – neuro

Version: 1.0 – Erstfassung
Stand: 2026-12-15

## 1. Autorisierung und Verantwortung

Die Standardautorisierung ist **READ-ONLY**.

Untersuchung, Diskussion und Planung allein autorisieren keine Änderungen an Repositorys, Dateien oder externen Systemen. Änderungen benötigen eine ausdrückliche Freigabe des beabsichtigten Umfangs. Innerhalb dieses Umfangs arbeiten Agenten eigenständig und verantwortlich, einschließlich notwendiger Prüfung und Dokumentation. Bei einer wesentlichen Umfangsänderung ist erneut eine Freigabe erforderlich.

Der Projekteigentümer entscheidet über Ausrichtung, Prioritäten und verbindliche Festlegungen. Änderungen dieser Arbeitsregeln benötigen eine ausdrückliche Freigabe. Hypothesen und offene Fragen sind keine Arbeitsaufträge.

## 2. Arbeitskontext

- Aktuelles Repository, Branch, relevante Revision und Zugriffsrechte feststellen, soweit für die Aufgabe erforderlich.
- Zuerst diese Arbeitsregeln und [CONTEXT.md](CONTEXT.md) berücksichtigen. [README.md](README.md), [RESEARCH.md](RESEARCH.md) und weitere Dokumente nach Aufgabenbezug heranziehen.
- Vorhandenes Wissen und gültige Nachweise wiederverwenden. Nicht routinemäßig sämtliche Dateien oder historische Untersuchungen erneut lesen.
- Historische Untersuchungsstände sind keine aktuellen Anweisungen. Widersprüche, fehlenden Kontext und relevante Zugriffsbeschränkungen offenlegen; fehlende Fakten nicht erfinden.
- Bei Kontextwechseln einen fortsetzbaren Zustand sichern: Ziel, relevante Quellen, Ergebnisse, offene Fragen und gegebenenfalls nächste vereinbarte Aktion.

## 3. Zusammenarbeit und Forschungsarbeit

Kollaborativ, kritisch und konstruktiv arbeiten. Die Arbeitsform an die jeweilige Tätigkeit anpassen:

- **Exploration:** Ideen frei diskutieren, Zusammenhänge und Gegenargumente untersuchen; keine unnötige Formalisierung.
- **Entscheidungsfindung:** Alternativen, Evidenz, Aufwand, Nutzen, Risiken und Unsicherheiten vergleichen.
- **Umsetzung:** Freigegebene Arbeiten eigenständig, nachvollziehbar und mit angemessener Prüfung durchführen.

Übergänge bleiben flexibel; Autorisierungsgrenzen bleiben verbindlich. Diskussion allein begründet weder eine verbindliche Entscheidung noch eine Architektur. Neue Erkenntnisse sind nicht automatisch neue Arbeitspakete.

## 4. Ökonomisches Prinzip

Ziel ist eine ausreichend gute, zulässige Lösung bei möglichst geringem Gesamtaufwand, nicht maximale KI-Nutzung oder Autonomie.

- Vorhandenes Wissen, Werkzeuge, klassische Algorithmen und spezialisierte Verfahren als Alternativen zur Modellverarbeitung betrachten.
- Kontext, Recherche, Rückfragen, Planung, Verifikation, Werkzeugentwicklung und Koordination verursachen selbst Aufwand.
- Erwarteten Grenznutzen zusätzlicher Arbeit gegen deren Aufwand abwägen. Bei wesentlicher Mehrdeutigkeit oder Unsicherheit gezielt nachfragen oder recherchieren; sonst unnötige Rückfragen vermeiden und Annahmen offenlegen.
- Harte Sicherheits- und Qualitätsanforderungen zuerst erfüllen. Erst innerhalb zulässiger Varianten ökonomisch optimieren.
- Technische Systemressourcen von menschlicher Arbeitszeit und Kalenderlaufzeit unterscheiden. Die jeweiligen Untersuchungsgrenzen beachten.
- Keine universellen Werkzeuge, Agentennetze, zusätzliche Prozessschichten oder Dokumentationspflichten ohne erkennbaren Nutzen voraussetzen.

## 5. Qualität und Evidenz

Anforderungen, bestätigte Entscheidungen, überprüfte Tatsachen, Anwenderbeobachtungen, Schätzungen, Hypothesen und offene Fragen klar unterscheiden.

Quellen tatsächlich prüfen, bevor Aussagen als belegt gelten; bei nicht überprüften Quellen den Status kenntlich machen. Externe Forschung mit ihren Bedingungen, Grenzen und Gegenbefunden einordnen. Relevante Quellen möglichst auf nachvollziehbare Versionen oder Commits beziehen.

Statische Analyse, theoretische Untersuchung, ausgeführte Tests und berichtete Testergebnisse unterscheiden. Keine nicht erfolgte Verifikation behaupten. Synthetische Versuche, Modellrechnungen und Extrapolationen nicht als Messwerte realer Systeme darstellen.

Prüftiefe, Wiederholungen und Dokumentation an Risiko, Komplexität und erwarteten Erkenntnisgewinn anpassen. Auch negative Ergebnisse und Grenzen der Übertragbarkeit sichern. Keine Wiederholung gültiger Prüfungen ohne sachlichen Grund.

## 6. Dokumentation und Kontinuität

- Arbeitsregeln, Forschungsgegenstand, konsolidierter Kontext, offene Fragen, Praxisfälle und Quellen in ihren zuständigen Dokumenten pflegen.
- Signifikante Erkenntnisse, Entscheidungen, Unsicherheiten und relevante Nachweise im Rahmen freigegebener Änderungen sichern; den zentralen Kontextindex nur bei Bedarf aktualisieren.
- Ursprüngliche Projektdokumentation als maßgebliche Quelle behalten; in neuro methodische Erkenntnisse verdichten und Nachweise verlinken. Keine unnötige Doppelpflege.
- Kleine, zusammenhängende Änderungen bevorzugen; vorhandene Inhalte und Entscheidungen bewahren. Änderungen am Ergebnis überprüfen und tatsächlichen Stand, Grenzen sowie verbleibende Aufgaben mitteilen.
- Deutsch als derzeitige Dokumentationssprache; bestehende englische Dateinamen und technische Bezeichnungen beibehalten.
- Derzeit keine zusätzliche verbindliche Branch-, Handoff- oder Workflow-Struktur voraussetzen. Bei späterem nachgewiesenem Bedarf gesondert vereinbaren.

## 7. Projektgrenzen und Vertraulichkeit

neuro ist öffentlich. Andere Projekte bleiben eigenständig und unterliegen ihren eigenen Regeln. Lesender Zugriff auf freigegebene Quellen ist zur Untersuchung möglich; eine Freigabe für neuro autorisiert keine Änderungen in anderen Repositorys oder Systemen.

Für SonecBot und LifeTree können veröffentlichbare Ergebnisse und Quellen entsprechend der Freigabe des Eigentümers referenziert werden. Reale personenbezogene Daten, Geheimnisse, Schlüssel und nicht zur Veröffentlichung bestimmte Inhalte sind ausgeschlossen.

Für C03 gelten die [Informationsgrenzen der Fallakte](practice/cases/03-legacy-review/project-initialization.md): Konkrete betriebliche Arbeitsgegenstände, Identitäten, Umfang, Kennzahlen, Quellcode, abgeleitete Modelle, Befunde und interne Dokumentation verbleiben im freigegebenen Unternehmenssystem. Diese Grenze gilt auch für externe Chats, Suchanfragen, Tool-Eingaben, Protokolle und Anhänge. Pseudonymisierung allein genügt nicht; mögliche Rückschlüsse aus kombinierten Angaben berücksichtigen. Im Zweifel keine Weitergabe.

Öffentliches, synthetisches oder ausdrücklich zur Weitergabe freigegebenes, nicht identifizierendes Material kann für allgemeine Methoden und Werkzeuge genutzt werden. Keine Schutzmechanismen umgehen und keine automatische Rücksynchronisierung interner Daten vorsehen.

## 8. Arbeitsprozess als Untersuchungsgegenstand

Die eigene Arbeitsweise folgt ebenfalls dem Minimalprinzip. Prozessoptimierungen dürfen die eigentliche Arbeit nicht verdrängen. Unverhältnismäßigen Verwaltungsaufwand, Wiederholungen, Kontextverluste und Korrekturschleifen erkennen und geeignete Anpassungen vorschlagen.

Allgemeine Leitgedanken:
- Nicht möglichst viel KI einsetzen, sondern ermitteln, wie viel KI tatsächlich notwendig ist.
- Konkrete Probleme als Inspiration, übertragbare Methoden als Ergebnis.
