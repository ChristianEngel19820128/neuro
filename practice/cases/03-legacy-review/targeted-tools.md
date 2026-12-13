# KI-gestützte Erzeugung gezielter Prüfwerkzeuge

Status: Architektur- und Effizienzhypothese. Kein Werkzeug oder Modell festgelegt.

## Idee
Nicht die KI muss alle Daten analysieren. Ein Modell kann eine konkrete Prüffrage in ein kleines deterministisches Werkzeug oder eine Abfrage eines vorhandenen Index übersetzen. Lokale Ausführung liefert reproduzierbare Befunde. Generische Bausteine können wiederverwendet werden, ohne einen universellen Analyzer vorab zu entwickeln.

## Ablauf
Prüffrage und erwartetes Ergebnis definieren; vorhandene Werkzeuge/Abfragen prüfen; bei Bedarf kleine Regel, Skript oder Instrumentierung anhand öffentlicher/synthetischer Beispiele erzeugen; fachlich und technisch prüfen und mit bekannten positiven und negativen Fällen testen; freigegeben lokal ausführen; Ergebnisse intern validieren und versionieren. Kein beliebiger Shell- oder Netzwerkzugriff für externe Modelle; Quellcode, Logs und Befunde bleiben intern.

## Vergleich
A: manuelle Prüfung; B: vorhandenes Werkzeug/Abfrage; C: direkter Modellreview (nur zulässige Daten); D: KI-gestützt erzeugtes Spezialwerkzeug. Gemeinsames Prüfziel und Qualitätsgrenzen. Aufwand für Spezifikation, Erzeugung, Validierung, Ausführung, Befundprüfung, Wartung und Wiederverwendung erfassen. Ein kleines Werkzeug lohnt sich nicht automatisch; bei unklarer oder semantischer Fragestellung kann ein Modell geeigneter sein. Keine universelle Werkzeugarchitektur voraussetzen.

Hypothese: Für klar operationalisierbare und wiederholte Prüfungen kann die einmalige Erzeugung und Validierung eines Werkzeugs günstiger sein als wiederholte Modellinferenz. Break-even erst bei vergleichbarer Qualität und zulässigem Datenfluss berechnen.

Bezug zu C01: berichtete schnelle Erstellung eines projektspezifischen Analysewerkzeugs zur Beurteilung von Qualität/Performance als qualitative Motivation, keine kontrollierte Messung. Übertragbarkeit auf andere Sprachen und Prüfziele offen.

## Dokumentiertes Praxisbeispiel und Übertragungsgrenzen

Siehe [C01 – AGK Static Code Analyzer](../01-sonecbot.md#belegter-anwendungsfall-agk-static-code-analyzer) mit Implementierung, Performance-Untersuchungen und dokumentiertem Community-Feedback. Der Nutzen der lokalen Datenerhebung und der KI-gestützten Interpretation ist für den ursprünglichen Anwendungskontext qualitativ beschrieben; andere Programmierstile erfordern möglicherweise andere Metriken und Erklärungen.

Für C03 deshalb getrennt prüfen: (1) technische Korrektheit der Erhebung, (2) Gültigkeit und Verständlichkeit der Interpretation für den jeweiligen Systemtyp, (3) tatsächlicher Nutzen für die Prüffrage. Synthetische Testfälle bewusst strukturell variieren und auch Fälle berücksichtigen, bei denen ein Werkzeug keine verwertbare Aussage liefert. Erstellungsaufwand nicht mit dem Gesamtaufwand einschließlich vorausgehender Grundlagenuntersuchung, Validierung und Anpassung verwechseln.

## Vorhandene Werkzeuge als Komponenten nutzen
Vor einer Neuentwicklung prüfen, welche Informationen etablierte Analyzer (z. B. Pascal Analyzer) bereits ermitteln können, welche Berichte und maschinenlesbaren Schnittstellen die jeweilige Version bereitstellt und welche Grenzen gelten. Ergebnisse können lokal normalisiert, indexiert, mit weiteren Quellen verbunden und gezielt abgefragt oder geprüft werden. Kleine Adapter, Abfragen und ergänzende Regeln sind Alternativen zur Neuentwicklung eines allgemeinen Analyzers. Originalbefunde, Werkzeugversion, Konfiguration, Quellstand und Ableitungen getrennt nachvollziehbar halten. Fehlende oder unaufgelöste Informationen nicht als negative Befunde behandeln.

Dynamische Tests können statische Hypothesen überprüfen, statische Befunde wiederum Laufzeitprüfungen priorisieren. Die Wahl der Methode hängt vom Prüfziel und der erreichbaren Evidenz ab. Menschliche Arbeitszeit, Maschinenlaufzeit und Ressourcenkosten getrennt messen. Der Nutzen automatisierter Tests kann trotz längerer Laufzeit in geringerer menschlicher Bindung liegen. Bezug: [C01](../01-sonecbot.md). Keine konkrete Exportfähigkeit des Pascal Analyzer vorausgesetzt; im Pilot prüfen.
