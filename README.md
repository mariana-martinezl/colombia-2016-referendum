How geography shaped the 2016 Colombian Peace Referendum voting behavior


# Geographic Analysis of Colombia's 2016 Peace Referendum

## Overview

On October 2, 2016, Colombians voted in a national referendum on the peace agreement negotiated between the government of President Juan Manuel Santos and the Revolutionary Armed Forces of Colombia (FARC). In a closely contested result, 50.2% of voters rejected the agreement.

This project examines why referendum outcomes varied so substantially across Colombia's municipalities. I investigate whether differences in **conflict exposure, poverty, and access to education** were associated with municipal support for the peace agreement.

The central hypothesis is that geography shaped how Colombians experienced the state and the armed conflict. Municipalities farther from Colombia's political and economic center often faced greater exposure to conflict, higher poverty, and weaker access to public services, potentially producing very different incentives and priorities at the ballot box.

Using municipal-level electoral, socioeconomic, conflict, and geographic data, I combine **geospatial analysis, data cleaning, spatial joins, descriptive analysis, and regression methods** to examine these relationships across Colombia's 1,123 municipalities.

---

## Research Question

**How did differences in geography, conflict exposure, poverty, and education shape municipal support for Colombia's 2016 peace referendum?**

More specifically, the analysis examines whether municipalities with greater exposure to armed conflict and higher levels of poverty were more likely to support the peace agreement, and whether access to education was associated with referendum preferences.

## Research Motivation

This project was motivated by a broader interest in how economic conditions, political institutions, geography, and exposure to conflict interact to shape individual and collective decision-making.

The 2016 referendum provides a particularly useful setting for studying these relationships because municipalities across Colombia experienced the armed conflict and the Colombian state in fundamentally different ways. Examining these differences at the local level makes it possible to move beyond national-level voting patterns and investigate how variation in lived economic and political conditions corresponded with political preferences.
---

## Key Findings

The analysis identifies substantial geographic variation in referendum outcomes, with municipalities in Colombia's Pacific, Caribbean, and Amazonian regions generally showing greater support for the peace agreement, while many municipalities in the Andean region voted against it.

Three relationships stand out:

- **Conflict exposure:** Greater exposure to displacement associated with guerrilla conflict was positively associated with support for the "Yes" vote. An increase of 1,000 displaced people was associated with approximately a **1.16 percentage-point increase** in support for "Yes."

- **Poverty:** Municipalities with higher monetary poverty rates were also more likely to support the peace agreement. A one-percentage-point increase in monetary poverty was associated with approximately a **0.15 percentage-point increase** in support for "Yes."

- **Education:** Higher levels of access to education were negatively associated with support for "Yes." A one-percentage-point increase in education access was associated with approximately a **0.09 percentage-point decrease** in support for the peace agreement.

Together, these patterns suggest that municipalities did not approach the referendum from the same set of economic, political, or security conditions. Geographic differences in state capacity and exposure to the conflict were closely related to the factors associated with voting behavior.

> **Important:** These estimates describe statistical associations and should not be interpreted as causal effects.

---

## Methodology

### Data

The analysis combines four primary sources of municipal-level data:

1. **2016 Peace Referendum Results**
   - Percentage of votes for "Yes" and "No"
   - Voter turnout and abstention rates
   - Source: UN OCHA Humanitarian Data Exchange (HDX), based on electoral data from Colombia's Registraduría Nacional

2. **Poverty**
   - Municipal monetary poverty rates
   - Source: Departamento Nacional de Planeación (DNP)

3. **Education**
   - Municipal access to education
   - Source: Departamento Nacional de Planeación (DNP)

4. **Conflict Exposure**
   - Municipal-level measures of armed conflict, including displacement
   - Source: CEDE, Universidad de los Andes

5. **Geographic Boundaries**
   - Colombian municipality-level administrative boundaries
   - Source: Colombian administrative boundary shapefiles

### Data Preparation

The socioeconomic and conflict datasets were cleaned and aggregated to the municipal level before being merged with referendum outcomes using municipality identifiers.

For the pre-referendum socioeconomic and conflict measures, the analysis prioritizes information from the years preceding the 2016 vote in order to capture underlying municipal conditions rather than outcomes occurring after the referendum.

Conflict exposure is measured using the average number of people displaced by guerrilla conflict at the municipal level.

The poverty data presented a substantial coverage challenge: consistent municipality-level coverage was not available for most years. After evaluating the available observations, 2005 was selected as the most recent year providing complete municipal coverage in the poverty dataset. This measure is therefore interpreted as an indicator of longer-run structural economic conditions rather than a contemporaneous measure of poverty immediately before the referendum.

After merging the datasets using municipality codes, municipalities with missing information were removed when necessary. The final analytical sample retains broad geographic coverage across Colombia.

### Geographic Analysis

Municipal-level referendum outcomes are joined to administrative boundary shapefiles using municipality identifiers. This allows voting outcomes to be visualized geographically and compared with regional variation in poverty, education, and conflict exposure.

The project uses spatial visualization to identify geographic patterns that may not be apparent from regression estimates alone.

### Regression Analysis

I estimate regression models examining the relationship between municipal support for the "Yes" vote and the three primary explanatory variables:

- Conflict exposure
- Monetary poverty
- Education access

The models incorporate **department-level fixed effects** to account for persistent differences across Colombia's administrative regions, including geographic, political, demographic, and historical characteristics that may otherwise confound comparisons across municipalities.

The regression results are statistically significant for all three primary variables.

---

## Tools & Methods

### Programming & Analysis

R
R Markdown
tidyverse
sf
ggplot2
readxl

### Methods

Data cleaning and transformation
Municipal-level data integration
Geographic and spatial analysis
Spatial joins
Data visualization
Descriptive statistics
Regression analysis
Department fixed effects

---

## Reproducibility

The analysis is organized around relative file paths so that the project can be reproduced from the repository without relying on machine-specific file locations.

To reproduce the analysis:

Clone this repository.
Open code/code-and-analysis.Rmd in RStudio.
Ensure the required R packages are installed.
Confirm that the datasets are located in the data/ directory.
Knit the R Markdown file to reproduce the analysis and figures.

---

## Repository Structure

```text
colombia-2016-referendum/
│
├── data/
│   ├── col-administrative-divisions-shapefiles/
│   ├── resultados_plebiscito.xls
│   ├── TerriData_Poverty.xlsx
│   ├── TerriData_Educ.xlsx
│   └── CONFLICT FILES/
│
├── code-and-analysis.Rmd
│ 
│
├── figures/
│   └── [analysis figures and maps]
│
├── paper/
│   └── colombia-2016-referendum.pdf
│
└── README.md