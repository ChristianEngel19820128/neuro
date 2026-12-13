# C03 – Vertrauliches Legacy-Code-Review (abstrahierter Fall)

Status: offene Untersuchung; kein realer Code analysiert. Öffentlich dokumentierter Anwendungstyp, keine Beschreibung eines identifizierbaren Unternehmens oder Produkts.

## Ausgangslage
Große, historisch gewachsene Object-Pascal/Delphi-Codebasis mit hohem Schutzbedarf und hohen Qualitätsanforderungen, wie sie etwa bei regulierungsnaher Software vorkommen. Ziel ist eine nachvollziehbare Bestandsanalyse und Prüfung. Sowohl große Einzelanwendungen als auch Portfolios kleinerer Anwendungen sollen als mögliche Varianten betrachtet werden.

## Informationsgrenze
C03 wird ausschließlich als generischer, nicht identifizierender Anwendungsfall in neuro und externen Chats bearbeitet. Konkrete Arbeitsgegenstände, Identitäten, Umfang, interne Kennzahlen, Befunde und Projektdokumentation verbleiben im freigegebenen Unternehmenssystem. Nur öffentliche, synthetische oder ausdrücklich zur Weitergabe freigegebene, nicht identifizierende Informationen verwenden. Die Freigabe und mögliche Rückschlüsse auch bei Kombination von Angaben beachten.

## Randbedingungen
- Quellcode, interne Metadaten, reale Daten, Befunde und abgeleitete Code-Modelle bleiben lokal; externe Verarbeitung nur bei ausdrücklicher Freigabe. Pseudonymisierung allein ist keine Freigabe.
- Lokale Git-Verwaltung und begrenzte Rechenressourcen als Ausgangspunkt.
- Keine automatische Änderung des Originalcodes. Reproduzierbarkeit und Prüfnachweise; fachliche Freigabe bleibt beim Menschen.
- Ein externer Agent mit direktem Zugriff auf geschützte Inhalte ist unter der strikten Lokalitätsannahme ausgeschlossen.

## Architekturhypothese
Externe leistungsfähige Modelle entwickeln generische Prüfstrategien, Skripte und Werkzeuge anhand öffentlicher Dokumentation und synthetischer Beispiele. Werkzeuge werden geprüft und lokal ohne unkontrollierten Netzwerkzugriff ausgeführt. Klassische Software erzeugt ein strukturelles Code-Modell, Indizes und Befunde. Ein optionales lokales Sprachmodell erhält nur den relevanten lokalen Kontext für konkrete Fragen, Klassifikation und Interpretation. Menschliche Prüfung und nachvollziehbare Nachweise bleiben notwendig.

Vergleiche: reine klassische Analyse; klassische Analyse plus lokales Modell; zusätzliche extern entwickelte Werkzeuge ohne geschützten Datenzugriff. Kein Modell oder Framework festgelegt.

## Nächster Schritt
[Lokale Code-Erschließung](code-model.md): Werkzeugkandidaten, Datenmodell, Pilot und Prüfgrenzen. Erst die Eignung der deterministischen Basis messen, dann lokale Modellanforderungen ableiten.

## Verbindung zu neuro
Selektive Aktivierung, externe Wissensspeicherung, Kontextrekonstruktion, wirtschaftliche Modellauswahl, Schnittstellenregulation. Sicherheitsgrenzen sind harte Bedingungen und nicht gegen erwarteten Grenznutzen aufrechenbar. Die Eignung des Hybrids ist noch nicht nachgewiesen.

## Entscheidungsgrundlage
[Varianten und Kostenmodell](options-and-costs.md): klassische Referenz, direkte und selektive Cloud-Ansätze, lokale und hybride Varianten, generische skalierbare API-Kostenszenarien und gemeinsamer Pilot.

## Übertragung in die betriebliche Untersuchung
[Evaluierungs- und Entscheidungsvorlage](evaluation-template.md): allgemeine Kennzahlen, interne Erhebungsfelder, zeitlich begrenzter Vergleich und regulatorische Quellen. Konkrete Produktdaten und Termine verbleiben in der geschützten betrieblichen Dokumentation.

## Praktischer Einstieg
- [Projektinitialisierung und Informationsgrenze](project-initialization.md)
- [Bestandsaufnahme (leere Vorlage)](inventory-template.md)
- [Pilotmethodik](pilot-methodology.md)

Vorlagen intern ausfüllen; keine ausgefüllten Fassungen nach neuro oder in externe Chats übertragen.

## Ergänzende Untersuchungshypothesen
- [Parametrisierte synthetische Benchmarks](benchmark-design.md): Aufwand und Qualität nach Größe, Struktur und Interaktionen abschätzen.
- [KI-gestützte Spezialwerkzeuge](targeted-tools.md): Prüffragen durch gezielt erzeugte und validierte lokale Werkzeuge beantworten; Bezug zu C01.
