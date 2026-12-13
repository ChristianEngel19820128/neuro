# Praktische Mensch-KI-Zusammenarbeit

## Ziel
Die tatsächliche Arbeitseffizienz im Entwicklungsalltag verbessern und die eigene Methode untersuchen. Nicht automatisch möglichst hohe Autonomie anstreben.

## Beobachtung
Der Anwender berichtet über erhebliche Effizienzsteigerungen durch die weiterentwickelte Zusammenarbeit. Das ist eine qualitative Eigenbeobachtung, keine kontrollierte Messung oder allgemeine Aussage.

## Bisher beschriebene Arbeitsweise
- Chat als Denk- und Diskussionsraum; GitHub als persistenter, versionierter Wissensraum.
- Konsolidierte Zwischenstände und selektive Kontextaktivierung für neue Chats.
- Anforderungen, Hypothesen, Entscheidungen und Ergebnisse unterscheiden.
- Komplexe Fragen schrittweise bearbeiten und voreilige Architekturentscheidungen vermeiden.
- Menschliche Zielsetzung und Entscheidungen; KI-gestützte Analyse und Synthese.

## Praktische Anwendungsfälle (zu vertiefen)
| Fall | Ansatz | Mögliche Messgröße |
|---|---|---|
| Neuer Chat | Index und relevante Dokumente lesen | Zeit bis Arbeitsfähigkeit, fehlender Kontext |
| Projekt nach Pause fortsetzen | Zustand und nächste offene Frage rekonstruieren | Wiedereinstiegszeit |
| Architekturentscheidung | Alternativen und Gründe versionieren | Wiederholte Diskussionen, Nacharbeit |
| Fehleranalyse | Relevante Zustände und Tests selektiv laden | Lösungszeit, Korrekturschleifen |
| Routineberechnung | Deterministisches Werkzeug statt Modell | Aufwand, Korrektheit |
| Veröffentlichung | Fertigstellungskriterien statt Commit-Menge | Erreichte Meilensteine, Releases |

## Autonomie und Effizienz
Autonomiegrad, Anzahl der Agenten, Qualität der Kontextorganisation, menschlicher Steuerungsaufwand, Ergebnisqualität und Projektkontinuität als getrennte Dimensionen untersuchen. Eine eindimensionale Level-Skala kann diese Unterschiede verdecken. Kein Agentennetzwerk als Voraussetzung oder Selbstzweck.

## Vergleichende Fallstudien

Siehe [C01–C03](cases/README.md). Zwei Entwicklungsprojekte mit unterschiedlichen Qualitätsprofilen und ein abstrahierter Legacy-Review erlauben den Vergleich aufgabenabhängiger Wissensstrukturen. Als weitere qualitative Beobachtung wurde der Nutzen eines externen Wissens- und Indexsystems bei lokaler Dokumentenanalyse und -kategorisierung berichtet; Details und Messwerte sind nicht erhoben.

## Untersuchungsideen
Vergleich ähnlich komplexer Aufgaben mit und ohne strukturierte Kontextübergabe; menschliche Zeit, Wiederholungen und Ergebnisqualität erfassen. Projektfertigstellung separat von Codevolumen, Commits oder Releases untersuchen. Keine Messpflicht für jede Alltagstätigkeit; Erhebungsaufwand selbst berücksichtigen.
