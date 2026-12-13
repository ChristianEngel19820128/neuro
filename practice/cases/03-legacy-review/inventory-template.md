# Bestandsaufnahme – lokale Erhebungsvorlage

Nur intern ausfüllen. Keine Bestandswerte, Dateinamen, Pfade, Hashes, Protokolle oder Kombinationen identifizierender Merkmale an externe Dienste oder in neuro übertragen.

## Erhebungsfelder

| Bereich | Messgröße / Information | Methode |
|---|---|---|
| Referenzstand | Snapshot/Commit, Erhebungsdatum | lokale Versionsverwaltung |
| Umfang | Dateien, physische Zeilen, Code-/Kommentar-/Leerzeilen | lokaler Zähler, Version und Filter dokumentieren |
| Struktur | Anwendungen, Packages, Units, Includes, Formulare, Ressourcen | Inventarskript / Projektdateien |
| Herkunft | Eigen-, Fremd-, generierter und duplizierter Code | lokale Klassifikation; unbekannt markieren |
| Build | Compiler, Plattformen, Defines, Suchpfade, Konfigurationen | Projekt- und Builddateien |
| Abhängigkeiten | Bibliotheken, Komponenten, fehlende Referenzen | lokale Analyse |
| Formate | Encodings, binäre/textuelle Formulare, nicht lesbare Dateien | lokale Dateiprüfung |
| Nachweise | Spezifikationen, Tests, Risikodokumentation, bekannte Befunde | interne Dokumentationssichtung |
| Umgebung | freigegebene Werkzeuge, Versionen, Ressourcen, Netzgrenzen | interne Erhebung |

Pro Wert: Wert/Einheit, Status (Schätzung/Messung/Vorgabe/unbekannt), Quelle, Erhebungsmethode, Umfang, Ausschlüsse und Datum.

## Reproduzierbarkeit

Lesende Analyse auf einem freigegebenen Snapshot; Regeln für Dateiauswahl, Symlinks, generierten und fremden Code festhalten. Doppelte Dateien getrennt ausweisen statt still entfernen. Keine produktiven Daten für Tests. Logs und Fehlerausgaben intern halten. Physische LOC nicht als Maß für Prüftiefe interpretieren.

## Ergebnis

Ein dokumentierter Inventarstand mit bekannten Lücken, möglichem Pilotumfang und Ansatz zur späteren Skalierung. Unbekannte Werte bleiben unbekannt. Die Vorlage enthält absichtlich keine realen Bestandszahlen.
