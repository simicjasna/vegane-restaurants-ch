# Density of Vegan Restaurants in Swiss Political Municipalities

<img src="docs/title-image.png" alt="Map of Switzerland with vegan restaurants and a close-up of a municipality" width="80%">

Project in the module **Data Analytics** (Bachelor Business Information Technology, ZHAW).

| | |
| :----- | :----- |
| **Group** | 31 |
| **Students** | Jasna Simic, Marija Radovanovic, Jaden Fisch |

# Table of Contents
- [Introduction](#introduction)
    - [Background and Problem Statement](#background-and-problem-statement)
    - [Goal and Research Question](#goal-and-research-question)
    - [Expected Results](#expected-results)
- [Project Management](#project-management)
    - [Iterative Process Model](#iterative-process-model)
    - [Git Structure](#git-structure)
- [Minimum Requirements](#minimum-requirements)
    - [Data Collection](#data-collection)
    - [Data Preparation and Integration](#data-preparation-and-integration)
    - [Data Storage](#data-storage)
    - [Exploratory Data Analysis](#exploratory-data-analysis)
    - [Modeling and Evaluation](#modeling-and-evaluation)
- [Additional Requirements](#additional-requirements)
    - [Creativity of the Implementation](#creativity-of-the-implementation)
    - [PostgreSQL Database](#postgresql-database)
    - [Geographic Data](#geographic-data)
    - [Statistical Tests (Chi-Square, ANOVA, Correlation)](#statistical-tests-chi-square-anova-correlation)
    - [k-Means Clustering](#k-means-clustering)
    - [GitHub Repository](#github-repository)
- [Results and Discussion](#results-and-discussion)
- [Conclusions](#conclusions)
- [Use of AI](#use-of-ai)
- [Appendix](#appendix)
    - [References](#references)

# Introduction

## Background and Problem Statement

Vegan food has become more visible in the restaurant sector in recent years. However, restaurants with a vegan offering are not evenly distributed across Switzerland. The choice is probably large in big cities and university towns, while many small and rural municipalities offer hardly anything.

Directories and maps show where vegan restaurants are, but they do not explain **why** the offering is denser in some municipalities than in others. It is unclear which characteristics of a municipality, for example its age structure, income or share of students, are related to a dense vegan offering.

This knowledge is useful for several groups:

- **Restaurateurs and founders:** for choosing the location of a new business.
- **Municipalities and tourism organizations:** to compare their own offering with others.
- **Consumers:** to see in which regions the choice is large or small.

## Goal and Research Question

We want to investigate where the vegan offering in Switzerland is largest and which characteristics of a political municipality explain this. For this purpose, we calculate the **density of vegan restaurants** (number per 1,000 inhabitants) for each municipality. A municipality is a political municipality according to the BFS municipality directory, including cities such as Zurich or Lucerne. We then investigate which municipality characteristics are related to this density and compare groups of municipalities (e.g. urban and rural municipalities).

> [!IMPORTANT]
> **Research question:** Which characteristics of a political municipality (e.g. age structure, income, share of students) explain the density of vegan restaurants (number per 1,000 inhabitants) in Switzerland?

## Expected Results

The following hypotheses are formulated before the analysis. The characteristics named are examples; we also examine further municipality characteristics from the BFS data (e.g. municipality type, language region or population size). Which characteristics we finally use is documented in the chapter [Data Preparation and Integration](#data-preparation-and-integration). Whether the hypotheses are confirmed is shown in the chapter [Results and Discussion](#results-and-discussion).

- **H1: More young adults and students lead to a higher density.** Reason: these groups ask for vegan food more often. Test: positive coefficient (share aged 20 to 29).
- **H2: Higher income leads to a higher density.** Reason: more purchasing power makes specialized offerings more feasible. Test: positive coefficient (taxable income).
- **H3: Urban municipalities have a higher density than rural ones.** Reason: a larger customer base can support niche offerings. Test: ANOVA urban vs. rural, p < 0.05.
- **H4: Tourism explains small resort outliers.** Reason: outliers in the pre-analysis (e.g. Bettmeralp), because tourists also eat out there. Test: positive coefficient (overnight stays).

Overall, we expect urbanity, age structure and tourism to explain most of the differences, while income matters less.

# Project Management

## Iterative Process Model

We work as a team of three following an iterative process model that covers the whole collaboration. Work packages are distributed per category and implemented in the corresponding branch. After the team discussion, a new iteration begins.

<img src="docs/iterative-process-model-da.png" alt="Iterative process model of the project" width="1000">

| Step | Description |
| :----- | :----- |
| **1. Extract requirements** | Read the project assignment and grading criteria and note what is required next. |
| **2. Planning** | Define goals, order and schedule for the next iteration. |
| **3. Distribute work packages** | Define tasks by category and split them among the three people. |
| **4. Implementation in the corresponding branch** | Each person works on their category in a separate branch. |
| **5. Check usefulness** | The result is checked against the requirements, the code is tested and the results are reviewed. |
| **6. Decision** | The team decides whether the branch is merged or reworked. |
| **7. Merge into main** | The reviewed branch is merged into `main`. |
| **8. Discuss status in the team** | Short meeting about the current status and the next tasks. Then the next iteration begins. |

## Git Structure

### Branches

The module is held in English, therefore branches, commit messages, code and file names are in English. Every branch starts with the **category** (first word, lowercase). It is followed by a short **extension** joined with hyphens that describes what the branch is about: `category-topic`.

| Category (first word) | Area | Examples |
| :----- | :----- | :----- |
| `readme` | README and documentation | `readme-introduction`, `readme-use-of-ai` |
| `presentation` | Presentation and video | `presentation-concept`, `presentation-video` |
| `data` | Data collection, preparation and integration (API, scraping, spatial join) | `data-overpass`, `data-spatial-join` |
| `database` | Database (SQLite, PostgreSQL) | `database-sqlite`, `database-postgresql` |
| `eda` | Exploratory data analysis, including maps | `eda-distributions`, `eda-maps` |
| `modeling` | Modeling and evaluation | `modeling-regression`, `modeling-evaluation` |
| `analysis` | Additional analyses (bonus) | `analysis-anova`, `analysis-kmeans` |

The examples only illustrate the scheme. The extension is chosen freely when a branch is created and is not fixed in advance.

**Rules**

- The first word is always the category, the extension describes the content (`category-topic`).
- Lowercase, separate words with hyphens, no umlauts, preferably 1 to 3 words for the extension.
- A branch belongs to exactly one category and one clearly defined topic.
- Because of the iterative process, a category is worked on several times. Each new round therefore gets a new branch with a different extension (e.g. `eda-distributions`, later `eda-distributions-2`).
- The branch is deleted after the merge.

> [!TIP]
> The prefix shows in the history at a glance which area a change belongs to. The extension shows what exactly it was about. This keeps branches unambiguous across several iterations.

### Commits

A commit message has the format `type(scope): what was done` and is written in English.

- **type**: kind of change (see table).
- **scope**: category from the branch convention (`readme`, `presentation`, `data`, `database`, `eda`, `modeling`, `analysis`). It matches the first word of the branch.
- **description**: short and concrete, in past tense, without a period at the end.

| Type | Usage |
| :----- | :----- |
| `feat` | New function, new analysis step, new notebook, data added or updated |
| `docs` | Documentation (README, comments) |
| `fix` | Bug fixed |
| `polish` | Improved, cleaned up, translated or restructured, without a new function |

Examples:

```
feat(data): created Overpass query for vegan restaurants
feat(data): added municipality boundaries and BFS directory
feat(data): assigned restaurants to municipalities with a spatial join
feat(database): created SQLite database with restaurants and municipalities
feat(eda): created histogram of the density
feat(modeling): evaluated regression model with R² and RMSE
feat(analysis): added k-means clustering of the municipalities
docs(readme): updated branch and commit conventions
fix(eda): corrected missing values in population
polish(presentation): restructured slides
```

For several related changes, the details are listed after a colon:

```
feat(data): created Overpass query, saved raw data as JSON, added retry over two endpoints
```

# Minimum Requirements

This chapter records the technical foundation of our investigation. It follows the path of the data, from collection through preparation and storage to analysis and model. In the paper it corresponds to the part "Materials and Methods". Each section explains what we did and why, so that the results remain traceable.

## Data Collection

> Description of how the data is collected by ourselves (web scraping and/or web API): which interface, which query, which scope. Ready-made datasets (e.g. from Kaggle) do not count as a primary source. With references to the relevant code locations.

## Data Preparation and Integration

The unit of analysis is the **political municipality** (status 1 January 2026, 2,110 municipalities). All sources are joined via the **BFS municipality number** (`bfs_number`). The following sources are combined:

| Source | Content | Access | Notebook |
| :----- | :----- | :----- | :----- |
| OpenStreetMap (Overpass API) | Vegan restaurants with coordinates (712 records) | API, own collection | [01](notebooks/01_vegan_restaurants_overpass.ipynb) |
| swisstopo, swissBOUNDARIES3D 2026 | Municipality boundaries, area and population | Download (GDB) | [02](notebooks/02_municipalities_and_assignment.ipynb) |
| BFS, official commune register | Municipality directory, correspondence table for mergers, municipality typology, language region | REST API (CSV) | [02](notebooks/02_municipalities_and_assignment.ipynb), [03](notebooks/03_municipality_features.ipynb) |
| BFS STAT-TAB, STATPOP (`px-x-0102010000_101`) | Permanent resident population in total and aged 20 to 29 | PxWeb API (JSON) | [03](notebooks/03_municipality_features.ipynb) |
| ESTV, direct federal tax, natural persons, municipalities (tax year 2022) | Number of taxpayers and taxable income | Download (XLSX) | [03](notebooks/03_municipality_features.ipynb) |
| BFS STAT-TAB, HESTA (`px-x-1003020000_201`) | Hotel overnight stays in 185 municipalities | PxWeb API (JSON) | [03](notebooks/03_municipality_features.ipynb) |

### Integration steps

1. **Restaurants to municipalities (spatial join).** The restaurant points are converted from WGS84 to LV95 and assigned to the municipality polygon that contains them (`within`). Place names from OSM are not used because they are missing for more than a third of the entries.
2. **Municipality set.** The BFS numbers of the boundary file are compared with the BFS municipality directory (0 differences).
3. **Municipal mergers.** The statistics refer to earlier years (STATPOP: latest year, ESTV: 2022, HESTA: latest complete year), when some of today's municipalities still existed as several smaller ones. With the official BFS correspondence table (old number → number on 1.1.2026), the **counts** of the old municipalities (persons, taxpayers, income, overnight stays) are summed up first, and only then are shares and averages calculated. This avoids averaging percentages.
4. **Left joins on the municipality table.** All features are joined to the 2,110 municipalities with left joins. A check ensures that the number of municipalities does not change.
5. **Missing values** are not imputed. They are counted in the integration log, and the models use complete cases.

Every step is logged with the number of records before and after (file [`integration_log.csv`](data/processed/integration_log.csv), also table `integration_log` in SQLite).

### Variables per municipality

| Variable | Description | Hypothesis |
| :----- | :----- | :----- |
| `n_restaurants`, `density_per_1000` | Number of vegan restaurants and restaurants per 1,000 inhabitants (target variable) | |
| `share_20_29` | Share of the permanent resident population aged 20 to 29, in % (proxy for young adults and students) | H1 |
| `income_per_taxpayer` | Taxable income per taxpayer in CHF (direct federal tax 2022) | H2 |
| `urban_rural`, `municipality_type_9` | Urban-rural typology (urban, intermediate, rural) and municipality typology with 9 categories (BFS) | H3 |
| `overnight_stays_per_inh`, `hotel_data_published` | Hotel overnight stays per inhabitant; flag whether the BFS publishes the municipality (185 municipalities, the others are set to 0) | H4 |
| `language_region`, `pop_density_km2`, `log_population` | Control variables | |
| `has_restaurant` | 1 if the municipality has at least one vegan restaurant (for the chi-square test) | |

> [!NOTE]
> The hotel statistics are only published for 185 municipalities for data protection reasons. For all other municipalities the value 0 means "few or no hotel overnight stays", not exactly 0. Holiday apartments and other forms of accommodation are not included.

## Data Storage

> Description of the SQLite database (tables, schema, relations) and of the SQL queries from Python. With references to the relevant code locations.

## Exploratory Data Analysis

The EDA is in [Notebook 04](notebooks/04_eda_and_statistical_tests.ipynb). The data is read from SQLite with an SQL query.

### Non-graphical EDA

| Variable | Mean | Median | Max | Share of zeros | Skewness |
| :----- | ----: | ----: | ----: | ----: | ----: |
| Vegan restaurants per 1,000 inhabitants | 0.030 | 0 | 8.0 | 92.5 % | 20.6 |
| Number of vegan restaurants | 0.34 | 0 | 190 | 92.5 % | 33.9 |
| Share aged 20-29 (%) | 10.0 | 10.0 | 27.1 | 0 % | 0.4 |
| Taxable income per taxpayer (CHF) | 61,033 | 58,492 | 226,671 | 0 % | 2.9 |
| Hotel overnight stays per inhabitant | 2.5 | 0 | 278.8 | 91.2 % | 10.2 |

- **No missing values** in the variables used (only `district_nr` is missing for cantons without districts and is not used).
- **Strong concentration:** only 158 of 2,110 municipalities (7.5 %) have at least one vegan restaurant. The 10 municipalities with the most restaurants account for 60.8 % of all 712 restaurants (Zurich alone: 190).
- **Small-number effect:** the highest densities are found in very small municipalities with one or two restaurants (e.g. Soubey with 125 inhabitants and 1 restaurant, Bettmeralp with 483 inhabitants and 2 restaurants). Among municipalities with at least 2,000 inhabitants, tourist resorts lead (Flims, Grindelwald, Zermatt).
- **Two views of the groups:** the *pooled* density (all restaurants of a group / all inhabitants) is highest in urban municipalities (0.110 vs. 0.036 rural and 0.012 intermediate). The *mean* density of the municipalities is highest in rural municipalities (0.048), because a few small resorts have very high values.

### Graphical EDA

| Figure | Content |
| :----- | :----- |
| <img src="figures/eda_target_distribution.png" width="600"> | Distribution of the target variable: 1,952 municipalities have no restaurant; among the others the density is roughly log-normal. |
| <img src="figures/eda_feature_distributions.png" width="600"> | Distributions of the explanatory variables. Income, population density and overnight stays are right-skewed. |
| <img src="figures/eda_density_by_type.png" width="600"> | Urban municipalities have the highest pooled density and much more often at least one restaurant (20.6 % vs. 2.3 % and 4.7 %). |
| <img src="figures/eda_relationships.png" width="600"> | Municipalities with a restaurant: the density rises clearly with overnight stays (H4), no clear trend for income (H2). |
| <img src="figures/eda_correlation_matrix.png" width="400"> | Spearman correlation matrix: population density and log population are strongly correlated (multicollinearity, relevant for the models). |

> [!NOTE]
> **Limitation H4:** Bettmeralp and Riederalp, the outliers that led to H4, are **not** among the 185 municipalities published in the hotel statistics (mainly holiday apartments). Their overnight stays are therefore 0 in our data, which underestimates the tourism effect.

## Modeling and Evaluation

> Description of the target variable, the explanatory variables and the chosen model (regression or classification) including the reasoning. Evaluation with suitable metrics (e.g. R², RMSE, accuracy, precision, recall) and correct interpretation of the results. Explanation of how the research question goes beyond pure prediction.

# Additional Requirements

The additional requirements make extra points possible. For each additional requirement, we document how it was implemented.

## Creativity of the Implementation

> Description of what goes beyond the content of the lectures and exercises (e.g. own data sources, special analyses or visualizations).

## PostgreSQL Database

> Description of the use of a PostgreSQL or similar database (not SQLite) with SQL joins and aggregations from Python. With references to the relevant code locations.

## Geographic Data

- **Integrated geodata:** municipality boundaries of swisstopo (swissBOUNDARIES3D 2026, LV95) and the coordinates of the restaurants from OpenStreetMap (WGS84).
- **Spatial join:** each restaurant point is assigned to the municipality polygon that contains it (`geopandas.sjoin`, predicate `within`), see [Notebook 02](notebooks/02_municipalities_and_assignment.ipynb). Result: 712 of 712 restaurants assigned, 0 outside Switzerland or in lakes.
- **Visualization:** point map of the restaurants and choropleth maps of the density and of the explanatory variables ([Notebook 04](notebooks/04_eda_and_statistical_tests.ipynb), section 3.6).

<img src="figures/eda_maps.png" alt="Maps of density, urban-rural type, share aged 20-29 and income" width="900">

## Statistical Tests (Chi-Square, ANOVA, Correlation)

All three types of tests are used, each with a p-value (α = 0.05), see [Notebook 04](notebooks/04_eda_and_statistical_tests.ipynb), section 4. The results are also saved in [`statistical_tests_summary.csv`](data/processed/statistical_tests_summary.csv).

**Spearman correlation (H1, H2, H4).** Rank correlation because all variables are skewed.

| Feature | Hypothesis | ρ (all 2,110 municipalities) | p-value | ρ (158 with restaurant) | p-value |
| :----- | :----- | ----: | ----: | ----: | ----: |
| Share aged 20-29 | H1 | 0.178 | < 0.001 | -0.257 | 0.001 |
| Taxable income per taxpayer | H2 | -0.006 | 0.794 | -0.028 | 0.727 |
| Hotel overnight stays per inhabitant | H4 | 0.421 | < 0.001 | 0.086 | 0.282 |
| Inhabitants per km² | control | 0.178 | < 0.001 | -0.552 | < 0.001 |

**ANOVA (H3): density by urban-rural type.** H0: equal mean density in urban, intermediate and rural municipalities.

| Test | Statistic | p-value |
| :----- | ----: | ----: |
| ANOVA (F test) | F = 3.36 | 0.035 |
| Welch ANOVA (unequal variances) | F = 4.76 | 0.009 |
| Kruskal-Wallis (rank-based) | H = 160.6 | < 0.001 |
| Levene (equal variances) | W = 12.74 | < 0.001 |
| Shapiro-Wilk (normal residuals) | W = 0.12 | < 0.001 |

The assumptions of the classic ANOVA (normality, equal variances) are clearly violated, therefore the robust Welch ANOVA and the Kruskal-Wallis test are reported as well; both are significant. The effect size is very small (η² = 0.003). The Tukey post-hoc test only finds a difference between rural and intermediate municipalities (p = 0.027).

**Chi-square test: "has at least one vegan restaurant".**

| Variables | χ² | df | p-value | Cramér's V |
| :----- | ----: | ----: | ----: | ----: |
| Urban-rural type × has restaurant | 170.4 | 2 | < 0.001 | 0.284 |
| Language region × has restaurant (without Romansh*) | 11.8 | 2 | 0.003 | 0.075 |

\* The Romansh group (15 municipalities, none with a restaurant) has an expected frequency below 5 and is excluded, as the test requires.

**First interpretation (bivariate).** Whether a municipality has a vegan offering at all depends clearly on its type: 20.6 % of the urban, but only 2.3 % of the intermediate and 4.7 % of the rural municipalities have one (medium effect). The density itself, however, is highest in small rural resorts, so the mean density does not follow the urban-rural order. Income shows no relationship (H2 not supported so far), overnight stays show the strongest correlation (H4). Because the variables are related to each other, these results are checked in multivariate models (Notebook 05).

## k-Means Clustering

> Description of the clustering in addition to the regression or classification model: features used, number of clusters, interpretation of the clusters.

## GitHub Repository

> Link to the public GitHub repository with the code: https://github.com/simicjasna/vegane-restaurants-ch. The URL must also be given in the presentation.

# Results and Discussion

> Presentation of the results of the data integration, the EDA and the models including interpretation of the metrics. In the discussion the results are put into context: relation to the research question and to the expected results as well as limitations of the analysis.

# Conclusions

> Answer to the research question in a few sentences, conclusion of the project and possible next steps.

# Use of AI

> Reflection on the use of AI for code and presentation: which tools were used for which tasks, which advantages and disadvantages were found, and where it did not work with the help of AI.

# Appendix

## References

| Source | Usage | Link |
| :----- | :----- | :----- |
| OpenStreetMap (Overpass API) | Vegan restaurants | https://www.openstreetmap.org |
| Federal Statistical Office (BFS) | Municipality data, municipality directory | https://www.bfs.admin.ch |
| swisstopo (swissBOUNDARIES3D) | Municipality boundaries and population | https://www.swisstopo.admin.ch/en/landscape-model-swissboundaries3d |
| BFS, official commune register (REST API) | Municipality typology, language region, correspondence table for mergers | https://www.agvchapp.bfs.admin.ch |
| BFS STAT-TAB, STATPOP (`px-x-0102010000_101`) | Population aged 20 to 29 | https://www.pxweb.bfs.admin.ch/pxweb/de/px-x-0102010000_101 |
| ESTV, direct federal tax, natural persons, municipalities | Taxable income (tax year 2022) | https://www.estv.admin.ch/de/statistiken-natuerliche-personen-gemeinden-1983-bis-heute |
| BFS STAT-TAB, HESTA (`px-x-1003020000_201`) | Hotel overnight stays | https://www.pxweb.bfs.admin.ch/pxweb/de/px-x-1003020000_201 |
