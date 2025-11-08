> # Einsatz von Machine Learning zur Prädiktion der Kindersterblichkeitsrate und Identifikation relevanter Einflussfaktoren: Eine simulationsbasierte Analyse auf Länderebene

***

## Ziel der Arbeit:

Einsatz von Machine Learning Modellen zur retrospektiven Prädiktion des globalen Gesundheitsindikators ‚Kindersterblichkeitsrate‘ auf Länderebene in einem begrenzten Zeitraum. 

Es sollen spezifische Determinanten aus sozioökonomischen und gesundheitsbezogenen Bereichen identifiziert werden, die als Einflussfaktoren der Zielvariable dienen. 

Eine Simulation in Form einer webbasierten Demo ergänzt die Arbeit damit, wie sich hypothetische Änderungen einzelner Einflussfaktoren auf die Zielvariable auswirken könnten.

***

### Kapitel:

([Übersicht](https://github.com/HamzahFayad/master_thesis_child_mortality/wiki/%C3%9Cbersicht))

([Daten](https://github.com/HamzahFayad/master_thesis_child_mortality/wiki/Daten))

***

## Aktueller Status und nächste Schritte:

- Dateninspektion und Qualitätsanalyse + stichpunktartiger Bericht im Miro-Board
- raw merged Datensatz ist bereit (193 countries, 1158 rows)
- weitere Explorative Datenanalyse + begründbare Entscheidungen für Imputation und co.

- Train-Test-Split mit GroupShuffleSplit (Versuch 1 mit n_splits=1)
