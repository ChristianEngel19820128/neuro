# Parametrisierte synthetische Benchmarks

Status: Untersuchungsvorschlag, keine Messwerte. Unabhängig von realen Projektdaten entwickeln.

## Ziel
Aufwand, Abdeckung und Befundqualität nach Codeumfang und strukturellen Eigenschaften modellieren. Nicht aus LOC allein auf Reviewkosten schließen.

## Testfamilien
- B01: modularer Referenzcode
- B02: dichte und zyklische Abhängigkeiten (Big Ball of Mud)
- B03: dynamische Erzeugung, Ereignisse und indirekte Aufrufe
- B04: Generics und Typabhängigkeiten
- B05: eng gekoppelte historische Datenbankanbindung (synthetische Schnittstellen, keine echten Daten)
- B06: Compiler-Direktiven, Buildvarianten und historische Syntax
- B07: duplizierte und variierte Codebestandteile
- B08: globale Zustände und Seiteneffekte

Je Familie reproduzierbare Generatorparameter und bekannte Referenzbefunde vorsehen. Umfang, Knoten/Kanten, Kopplung, Zyklen, mögliche dynamische Ziele, Typinstanziierungen und Buildvarianten je nach Prüfziel getrennt variieren. Generatoren mit Seeds und Versionen dokumentieren. Datenbankanbindung: analysierbare Abhängigkeiten und Aufwand der Änderung/Migration getrennt bewerten.

## Experiment
Zunächst Baseline und isolierte Faktoren bei mehreren Größen messen; anschließend ausgewählte Kombinationen, mittlere und größere unabhängige Testfälle. Wiederholungen und identische Ausführungsbedingungen; kalte/warme Caches, Zeitlimits und Speichergrenzen erfassen. Messen: Einrichtungszeit, Laufzeit, RAM/VRAM, Tokens/API, Abdeckung, bestätigte Befunde, Fehlalarme und menschliche Prüfzeit. Abbruch und nicht analysierbare Fälle nicht als Nullaufwand oder Erfolg behandeln.

Gesamtaufwand zunächst als Fixkosten plus Teilaufwände plus Kopplungs-/Interaktionseffekte modellieren. Gewichte und lokale Systemparameter ausschließlich intern erheben. Nicht unabhängige Teilmessungen nicht blind summieren. Lineare, überlineare und Schwellenmodelle mit unabhängigen größeren Testfällen vergleichen; Unsicherheitsband und Gültigkeitsbereich angeben. Künstliche Testfälle sind keine repräsentative Stichprobe realer Legacy-Systeme. Bei unzureichender Validierung nur Szenarien, keine belastbare Gesamtprognose.

Methodische Referenzen: [NIST – Experimental Design](https://www.itl.nist.gov/div898/handbook/pri/section3/pri33.htm), [Fractional Factorial Designs](https://www.itl.nist.gov/div898/handbook/pri/section3/pri3325.htm), [Response Surface Designs](https://www.itl.nist.gov/div898/handbook/pri/section3/pri336.htm). Erst relevante Einflussgrößen ermitteln, dann Interaktionen und Skalierung vertiefen.

Siehe [Pilotmethodik](pilot-methodology.md). Keine reale Projektkonfiguration oder Ergebnisse nach außen übertragen.
