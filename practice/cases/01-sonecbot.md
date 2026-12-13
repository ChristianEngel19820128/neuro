# C01 – SonecBot

Ziel: Entwicklung bis zum Release. Wissensstruktur und Arbeitsweise entstanden begleitend zum Projekt. Der Anwender beschreibt den derzeitigen Ablauf als zielgerichtet und effizient mit wenigen Korrekturschleifen; keine Messung. Menschlich gesteuert, kein autonomes Agentennetzwerk.

Untersuchungsfragen: Welche Wissensartefakte unterstützen die konkreten Teilziele? Welche Entscheidungen und Zustände werden persistent gehalten? Welche Elemente der Arbeitsweise lassen sich auf andere Projekte übertragen?

Details der tatsächlichen Repository-Struktur und konkrete Messwerte sind noch zu erheben; keine Annahmen darüber als Tatsachen dokumentieren.

## Praxisbeobachtung: gezieltes Analysewerkzeug
Der Anwender berichtet von der schnellen Erstellung eines kleinen projektspezifischen Analysewerkzeugs für Qualität und Performance in AppGameKit Studio. Keine kontrollierte Aufwandsmessung. Dies motiviert die Hypothese, dass KI zur Erzeugung spezialisierter Werkzeuge eingesetzt werden kann, statt alle Analysen selbst durchzuführen. Siehe [C03 – gezielte Prüfwerkzeuge](03-legacy-review/targeted-tools.md).

## Belegter Anwendungsfall: AGK Static Code Analyzer

Quellen (SonecBot, festgehaltener Develop-Stand):
- [Implementierung: ref_audit.php](https://github.com/ChristianEngel19820128/SonecBot/blob/f99c10f2def576ca01da0ee8f4f25dffc285d6fc/tools/ref_audit.php)
- [Bedienung, Metriken, Validierung und Community-Feedback](https://github.com/ChristianEngel19820128/SonecBot/blob/f99c10f2def576ca01da0ee8f4f25dffc285d6fc/tools/AGK_ANALYZER.md)
- [Performance-Untersuchungen und historische Messreferenzen](https://github.com/ChristianEngel19820128/SonecBot/blob/f99c10f2def576ca01da0ee8f4f25dffc285d6fc/docs/PERFORMANCE.md)

### Funktionsweise und Evidenz
Der lokale, lesende PHP-Analyzer erfasst unter anderem Includes, Typen, Arrays, REF-/Wertparameter, nominale numerische Speicherlast und lexikalische Funktionsaufrufe. HTML5-Hinweise sind heuristische Prüfkandidaten, keine nachgewiesenen Laufzeitprobleme. Die dokumentierte Performance-Untersuchung enthält gezielte Laufzeittests, vergleichende Messreihen und explizite Grenzen ihrer Aussagekraft. Der Anwender beschreibt die Kombination aus statischem Werkzeug, KI-gestützter Interpretation seiner Ergebnisse und vorausgehenden Performance-Untersuchungen als nützlich für SonecBot/HTML5. Die Erstellung in weniger als einem Viertel Arbeitstag ist eine retrospektive Aufwandsschätzung, keine kontrollierte Messung.

Die Analyzer-Dokumentation berichtet 34 Assertions an zwei synthetischen Projekten, drei Pfad-Ausschlusstests, sieben Browserchecks und 10/10 Entwicklerprüfungen in SonecBot (01.12.2026). Diese Tests belegen nur den jeweils geprüften Umfang. Der Analyzer ist kein vollständiger Parser oder Laufzeitprofiler. Es werden weder tatsächlicher RAM-Verbrauch noch garantierte Performance-Gewinne nachgewiesen.

### Community-Feedback und Grenzen der Übertragung
Der erste dokumentierte externe Bericht vom 02.12.2026 betrifft ein kleines prozedurales Projekt. Unvollständige Speicherabschätzungen und die praktische Bedeutung der Metriken waren für Anwender nicht ausreichend verständlich. Die offene Liste PHP9–PHP16 enthält unter anderem Kommentarerkennung, Erklärung der Metriken, projektspezifische Zusammenfassungen für prozedurale/modulare Projekte, transparentere Speicherabschätzungen, implizite Variablen und die Differenzierung von Schleifen. Laut Anwender war der Analyzer für anders aufgebaute Community-Projekte nicht unmittelbar so nützlich wie für SonecBot. Keine systematische Fremdprojektvalidierung oder allgemeine Aussage über andere Programmierstile.

### Forschungsbezug
- Extraktion beobachtbarer Eigenschaften und Interpretation/Empfehlung sind unterschiedliche Aufgaben.
- Ein nützliches Spezialwerkzeug kann außerhalb seines ursprünglichen Gültigkeitsbereichs technisch korrekte, aber praktisch wenig hilfreiche Ergebnisse liefern.
- Die vorausgehende empirische Untersuchung und das dort entstandene Wissen sind Teil des Systems; sie dürfen bei Aufwand und Übertragbarkeit nicht ignoriert werden.
- Projektkontext, Referenzbefunde, Grenzen der Heuristiken und erwarteter Nutzen müssen bei Auswahl und Interpretation des Werkzeugs berücksichtigt werden.
- Hypothese: Ein generischer Erhebungskern mit projektspezifischer Interpretation oder gezielt ergänzten Regeln könnte die Übertragbarkeit verbessern. Gegenüber einem neuen Spezialwerkzeug ökonomisch prüfen.

Siehe [C03 – gezielte Prüfwerkzeuge](03-legacy-review/targeted-tools.md) und [parametrisierte Benchmarks](03-legacy-review/benchmark-design.md). Keine Änderung am SonecBot-Analyzer durch diese Dokumentation.

### Entstehung der Untersuchungsmethode (ergänzende Anwenderbeobachtung)
Der Anwender erinnert sich an ungefähr eine Woche intensiver Performance-Untersuchung, während der die Arbeits- und Prüfprozesse mehrfach optimiert wurden. Ein großer Teil der Prüfungen ließ sich automatisieren; einzelne Testreihen dauerten nach seiner Erinnerung etwa 15–30 Minuten. Diese Angaben sind retrospektive Schätzungen, keine Zeitmessung. Aus den Erfahrungen entstand die Entscheidung, ergänzend statische Prüfungen durchzuführen und den Analyzer zu entwickeln. Statische und dynamische Analyse sind komplementär, nicht gleichwertig.

Die Investition erzeugte neben konkreten Optimierungen wiederverwendbare Testverfahren, Wissen und Werkzeuge. Für die praktische Wirtschaftlichkeit menschliche Arbeitszeit, Maschinenlaufzeit, Kalenderlaufzeit und Ressourcenkosten getrennt erfassen. Die kurze Analyzer-Erstellung nicht isoliert als Gesamtaufwand interpretieren; zugleich Grundlagenaufwand nicht jedem späteren Einsatz vollständig erneut zurechnen.
