# Lokale Code-Erschließung für Delphi

Stand: 2026-12-13. Kandidaten anhand öffentlicher Dokumentation geprüft, nicht am Zielsystem getestet.

## Werkzeugkandidaten
- [Peganza Pascal Analyzer](https://www.peganza.com/faq.html), [Berichte](https://www.peganza.com/PALHelp/reports2.htm): kommerzielles Werkzeug für Referenzen, Aufrufbeziehungen und Metriken. Automatisierung, Lizenz, Offlinebetrieb und Export am Pilot prüfen.
- [DelphiAST](https://github.com/romanyankovsky/delphiast): AST je Unit, laut Projekt ohne Symboltabelle; MPL-2.0. Kein vollständiger semantischer Graph.
- [tree-sitter-pascal](https://github.com/Isopod/tree-sitter-pascal): Syntaxbaum und Abfragen für Pascal-Dialekte. Abdeckung historischer Sprachvarianten prüfen.
- [tree-sitter-dfm](https://github.com/Alexl-git/tree-sitter-dfm): Text-DFM/FMX; binäre DFM nicht abgedeckt. Bei Bedarf lokale Konvertierung mit passenden Delphi-RTL-Funktionen (siehe [ObjectResourceToText](https://docwiki.embarcadero.com/Libraries/Athens/en/System.Classes.ObjectResourceToText)).
- SQLite als mögliche relationale Basis für Index und Beziehungen; keine Vektordatenbank vorausgesetzt.

## Schichten des Code-Modells
1. Inventar: Commit, Datei, Typ, Encoding, Hash; Projektdateien (.dpr, .dpk, .dproj, ggf. .bdsproj/.cfg/.dof), Units (.pas), Includes (.inc), Formulare (.dfm), Ressourcen.
2. Build-Varianten: Compiler, Suchpfade, Defines, Include- und Paketabhängigkeiten; unaufgelöste Referenzen sichtbar halten.
3. Syntax: Deklarationen, Klassen, Methoden, uses, Quellbereiche, Formularkomponenten und Ereigniszuordnungen.
4. Semantik: möglichst aufgelöste Symbolreferenzen, Aufrufe, Vererbung, Datenzugriffe; dynamische Aufrufe, RTTI, SQL und Drittkomponenten als mögliche Lücken.
5. Befunde: Prüfregel, Version, Build-Kontext, Commit, Quellstelle, Ergebnis, Evidenz, Unsicherheit, Validierungsstatus.

Fakten aus Parsern, abgeleitete Beziehungen und Modellinterpretationen getrennt speichern. Ungeklärte Zuordnungen nicht als gesicherte Kanten darstellen. Keine privaten Daten oder generierten Reports veröffentlichen.

## Pilot
Repräsentatives, lokal freigegebenes Teilprojekt wählen. Inventar und Build-Kontext erfassen, vorhandenen Analyzer gegen einen AST-Ansatz vergleichen. Stichproben mit Compiler/IDE und menschlicher Prüfung validieren. Erst danach konkrete lokale Modellfragen auf Basis des Index testen; Vergleich gegen dieselben Fragen ohne Index und ohne Modell.

Messgrößen: Parserabdeckung, ungelöste Referenzen, Nachvollziehbarkeit der Befunde, bestätigte Fehler, Fehlalarme, Zeit, RAM und menschlicher Prüfaufwand. Keine vollständige Sicherheit oder regulatorische Konformität aus einem statischen Review ableiten.

## Schutz
Werkzeuge und Abhängigkeiten vor Einsatz prüfen; lokale Ausführung ohne unkontrollierten Netzwerkzugriff, minimale Rechte, keine Produktionsdaten, keine beliebige Shell-Ausführung durch Modelle. Generische Testfälle außerhalb der Schutzgrenze synthetisch erstellen. Auch Ausgaben und Indexdaten sind vertraulich.
