\# Cardiff Public Transport Accessibility Analysis



A geospatial data analysis project examining public transport accessibility across \*\*218 Lower Layer Super Output Areas (LSOAs) in Cardiff\*\*, combining Census 2021 population and car availability data with NaPTAN bus stop and railway station data.



The project uses \*\*Python, GeoPandas, Pandas, spatial analysis and Power BI\*\* to identify areas where weaker public transport proximity overlaps with potentially greater reliance on public transport.



!\[Dashboard Overview](outputs/figures/dashboard\_overview.png)



\## Key Findings



\- \*\*27.7% of Cardiff's population\*\* lives in areas classified as \*\*High or Very High transport accessibility priority\*\* under the custom indicator developed for this project.

\- \*\*26.0% of Cardiff households\*\* had no car or van available according to Census 2021 data.

\- Bus-stop proximity is substantially stronger across Cardiff than railway-station proximity.

\- Several areas with relatively high proportions of households without a car also have weaker multimodal transport proximity.

\- \*\*100,422 residents\*\* live within the High or Very High priority areas identified by the analysis.



> \\\*\\\*Important:\\\*\\\* The Transport Accessibility Priority score developed here is a custom analytical indicator for this project. It is not an official transport accessibility or deprivation index.



\---



\## Project Objective



Access to public transport can vary considerably within a city. Looking only at the number of bus stops or railway stations does not reveal which residential areas may experience weaker accessibility or where residents may have greater potential dependence on public transport.



This project therefore investigates:



1\. How close is each Cardiff LSOA to its nearest bus stop?

2\. How close is each LSOA to its nearest railway station?

3\. How does rail accessibility compare with bus accessibility?

4\. Which areas have weaker combined public transport proximity?

5\. Where does weaker transport proximity overlap with higher levels of households without access to a car or van?



\---



\## Dashboard



The Power BI dashboard provides an overview of transport accessibility across Cardiff, including:



\- Total population analysed

\- Number of LSOAs

\- Percentage of households without a car or van

\- Population within High/Very High priority areas

\- Geographic transport accessibility priority

\- Population by transport priority band

\- Rail accessibility distribution

\- Bus accessibility distribution

\- Highest-priority LSOAs

\- Relationship between car availability and multimodal accessibility



The Power BI file is available here:



`dashboard/Cardiff\\\_Transport\\\_Accessibility\\\_Dashboard.pbix`



\---



\## Geographic Analysis



The analysis covers \*\*218 Cardiff LSOAs\*\* using 2021 Census geography.



Public transport accessibility was calculated from a representative point within each LSOA to the nearest transport access point.



\### Rail Accessibility



Railway station access points were obtained from the Department for Transport's \*\*NaPTAN\*\* dataset.



Stations from surrounding local authorities were also included in the nearest-station analysis. This reduces boundary bias where a Cardiff LSOA may be closer to a railway station immediately outside the Cardiff local authority boundary.



\### Bus Accessibility



Cardiff NaPTAN bus stop records were cleaned and converted into spatial point data.



For each LSOA, the nearest bus stop and straight-line distance to that stop were calculated using GeoPandas spatial nearest-neighbour operations.



!\[Transport Priority Map](outputs/figures/cardiff\_transport\_priority\_map.png)



\---



\## Accessibility Scoring



Distances were converted into accessibility bands.



\### Rail



| Distance to station | Accessibility |

|---|---|

| ≤ 500 m | Very High |

| 501–1,000 m | High |

| 1,001–2,000 m | Moderate |

| 2,001–3,000 m | Low |

| > 3,000 m | Very Low |



\### Bus



| Distance to bus stop | Accessibility |

|---|---|

| ≤ 100 m | Very High |

| 101–250 m | High |

| 251–500 m | Moderate |

| 501–750 m | Low |

| > 750 m | Very Low |



Accessibility bands were converted to numerical scores:



`Very Low = 1 → Low = 2 → Moderate = 3 → High = 4 → Very High = 5`



Rail and bus scores were then combined into a \*\*multimodal accessibility score\*\*.



\---



\## Transport Accessibility Priority Indicator



Transport proximity alone does not indicate how strongly residents may depend on public transport.



Census 2021 \*\*Car or Van Availability\*\* data was therefore incorporated into the analysis.



The percentage of households without a car or van was calculated for each LSOA and converted into a need score.



A transport gap score was calculated from the multimodal accessibility score:



```text

Transport Gap Score = 6 - Multimodal Accessibility Score

```



The final custom priority indicator combines transport accessibility gaps with household car availability:



```text

Priority Score = Transport Gap Score + No-Car Need Score

```



Higher scores therefore represent areas with a combination of:



\- weaker public transport proximity; and

\- a higher proportion of households without access to a car or van.



This indicator is designed for exploratory analysis and prioritisation and should \*\*not\*\* be interpreted as an official deprivation measure.



\---



\## Data Sources



\### ONS Census 2021 / Nomis



Census data used:



\- \*\*TS001 – Number of usual residents\*\*

\- \*\*TS045 – Car or van availability\*\*



Population validation produced a Cardiff total of \*\*362,308 residents\*\*, consistent with Census 2021.



\### NaPTAN



The Department for Transport's \*\*National Public Transport Access Nodes (NaPTAN)\*\* dataset was used for:



\- Bus stops

\- Railway station access points



Regional railway access points were included to reduce local-authority boundary effects.



\### LSOA Boundaries



2021 Lower Layer Super Output Area boundaries were obtained through \*\*DataMapWales\*\*, based on official statistical geography.



\---



\## Technical Workflow



```text

Raw Geographic + Census + NaPTAN Data

\&#x20;                │

\&#x20;                ▼

\&#x20;       Data Cleaning \\\& Validation

\&#x20;                │

\&#x20;                ▼

\&#x20;      GeoPandas Spatial Processing

\&#x20;                │

\&#x20;                ▼

\&#x20;      LSOA Representative Points

\&#x20;                │

\&#x20;         ┌──────┴──────┐

\&#x20;         ▼             ▼

\&#x20;   Nearest Rail    Nearest Bus

\&#x20;      Station          Stop

\&#x20;         │             │

\&#x20;         └──────┬──────┘

\&#x20;                ▼

\&#x20;     Multimodal Accessibility

\&#x20;                │

\&#x20;                ▼

\&#x20;      Census Car Availability

\&#x20;                │

\&#x20;                ▼

\&#x20;   Transport Priority Indicator

\&#x20;                │

\&#x20;         ┌──────┴───────┐

\&#x20;         ▼              ▼

\&#x20;    GeoPandas         Power BI

\&#x20;      Maps            Dashboard

```



\---



\## Technologies Used



\- \*\*Python\*\*

\- \*\*Pandas\*\*

\- \*\*GeoPandas\*\*

\- \*\*Matplotlib\*\*

\- \*\*Jupyter Notebook\*\*

\- \*\*Power BI\*\*

\- \*\*DAX\*\*

\- \*\*Power Query\*\*

\- \*\*GeoJSON\*\*

\- \*\*Git / GitHub\*\*



\---



\## Repository Structure



```text

Cardiff-Transport-Accessibility/

│

├── dashboard/

│   └── Cardiff\\\_Transport\\\_Accessibility\\\_Dashboard.pbix

│

├── data/

│   └── processed/

│       ├── cardiff\\\_transport\\\_accessibility.csv

│       └── cardiff\\\_transport\\\_accessibility.geojson

│

├── notebooks/

│   └── 01\\\_geographic\\\_data.ipynb

│

├── outputs/

│   └── figures/

│       ├── dashboard\\\_overview.png

│       └── cardiff\\\_transport\\\_priority\\\_map.png

│

├── .gitignore

└── README.md

```



Raw source data is excluded from the repository to keep the project lightweight. The processed analytical datasets required to inspect the final results are included.



\---



\## Limitations



This analysis should be interpreted with several limitations in mind:



\- Distances represent \*\*straight-line proximity\*\*, not walking or road-network travel distance.

\- LSOA representative points do not represent the exact residential location of every person within an area.

\- Proximity to a bus stop does not measure \*\*service frequency, reliability, operating hours, destinations or capacity\*\*.

\- Car availability is measured at the \*\*household level\*\*.

\- Accessibility thresholds used in the scoring system are analytical choices made for this project.

\- The final Transport Accessibility Priority score is a \*\*custom indicator\*\*, not an official government accessibility or deprivation index.



Future work could incorporate public transport timetables, service frequency, walking-network travel times, employment accessibility and demographic characteristics.



\---



\## Author



\*\*Mamoon Zafar\*\*

MSc Data Science | Data Analytics \& Business Intelligence



GitHub: `Mamoon28`



\---



\*This project was developed as a portfolio case study demonstrating geospatial analysis, data integration, analytical modelling and business intelligence using real UK public-sector datasets.\*

