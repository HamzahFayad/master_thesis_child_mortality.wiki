# Datensätze
Verwendete Datensätze stammen aus [Our World in Data](https://ourworldindata.org/).

Anhand des Domänenwissens zur Kindersterblichkeit (aktueller Bericht 2024 von UN IGME [1], weitere Studien (siehe Kapitel 2), Mosley-Chen theoretisches Modell [2]) wurden sinnvolle, potenziell aussagekräftige Faktoren ausgewählt, die als Features zur Prädiktion der Zielvariable dienen. Da Our World in Data eine große Anzahl an Datensätzen verwaltet, wurden systematisch nach geeigneten Datensätzen in 6 Themenbereichen von OWID gesucht, zu Beginn wurden dabei 16 in Betracht gezogen. 

Nach genauerer Untersuchung der Datensätze (stichprobenartig über die Weltkartenvisualisierungen von Our World in Data) wurden schließlich 9 Datensätze (10 mit Datensatz "Kindersterblichkeitsrate") ausgewählt. Die Auswahl beschrönkte sich auf sozioökonomische, gesundheits- und bildungsbezogene Daten ('Makro' und 'Meso' Faktoren). 

Die restlichen Datensätze haben u.a. geringe Datenverfügbarkeit ("No Data" für viele Länder, zB. Armutsrate, Alphabetisierungrate), und/oder aber sie enthalten mehrere Informationen in einem, was auch ein Ausschlusskrierium war (zB Human Development Index).

***

Our World in Data sammelt, vereinheitlicht und visualisiert Daten zu diversen Themen (Health, Education, Environment, Demography, Economy ...).

Die Daten entnehmen sie primär aus Organisationen wie WHO, World Bank und den Vereinten Nationen.

Dieses Projekt nutzt folgende Datensätze aus Our World in Data:

- Zielvariable: [Child mortality rate (U5MR, per 100 live births)](https://ourworldindata.org/grapher/child-mortality-igme)
- [GDP per capita (international $, PPP)](https://ourworldindata.org/grapher/gdp-per-capita-worldbank)
- [Total health spending per person (international $)](https://ourworldindata.org/grapher/annual-healthcare-expenditure-per-capita)
- [Medical doctors (per 1,000 people)](https://ourworldindata.org/grapher/physicians-per-1000-people)
- [Nurses and midwives (per 1,000 people)](https://ourworldindata.org/grapher/nurses-and-midwives-per-1000-people)
- [Share of the population not using an improved water source (%)](https://ourworldindata.org/grapher/share-without-improved-water)
- [Share of people who are undernourished (%)](https://ourworldindata.org/grapher/prevalence-of-undernourishment)
- [Childhood vaccination coverage (%)](https://ourworldindata.org/grapher/vaccination-coverage-who-unicef?tab=map&metric=coverage&antigen=dtpcv3)
- [Share of the population living in urban areas (%)](https://ourworldindata.org/grapher/share-of-population-urban)
- [Years of schooling (Average years among women)](https://ourworldindata.org/grapher/years-of-schooling?metric_type=average_years_schooling&level=all&sex=girls)
- [World Regions](https://ourworldindata.org/grapher/world-regions-according-to-the-world-bank)
- [World Income Groups](https://ourworldindata.org/grapher/world-bank-income-groups)


Die Roh-Datensätze sind als csv Dateien im Ordner [00_data/](https://github.com/HamzahFayad/master_thesis_child_mortality/tree/main/00_data) zu finden.

_[1] UN IGME, Levels & Trends in Child Mortality, Report 2024, Estimates developed by the United Nations Inter-agency Group for Child Mortality Estimation, 2024._

_[2] Mosley W., Chen L., An Analytical Framework for the Study of Child Survival in Developing Countries,  https://pmc.ncbi.nlm.nih.gov/articles/PMC2572391/pdf/12756980.pdf._