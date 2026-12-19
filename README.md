# Density of Vegan Restaurants in Swiss Political Municipalities

<img src="docs/title-animation.gif" alt="Animated dot map of Switzerland: the 712 vegan restaurants appear on the map" width="100%">

Project in the module **Data Analytics** (Bachelor Business Information Technology, ZHAW).

| | |
| :----- | :----- |
| **Group** | 31 |
| **Students** | Jasna Simic, Marija Radovanovic, Jaden Fisch |
| **Presentation** | [Concept presentation, 01.12.2026 (PDF)](docs/presentation/presentation_group_31_concept.pdf) |

# Table of Contents
- [Introduction](#introduction)
    - [Background and Problem Statement](#background-and-problem-statement)
    - [Goal and Research Question](#goal-and-research-question)
    - [Expected Results](#expected-results)
- [Project Management](#project-management)
    - [Iterative Process Model](#iterative-process-model)
    - [Scrum Planning](#scrum-planning)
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
- [Submission](#submission)
    - [Deliverables](#deliverables)
    - [Key Questions for the Video](#key-questions-for-the-video)
- [Appendix](#appendix)
    - [Presentations](#presentations)
    - [Project Plan](#project-plan)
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

<img src="docs/process-model.gif" alt="Animated iterative process model: the eight steps are highlighted one after the other" width="800">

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

## Scrum Planning

Each iteration of the process model is a **sprint of two weeks** in the sense of Scrum. The work is kept in a product backlog; each item is estimated in **story points** (Fibonacci scale 1, 2, 3, 5, 8, 13) and linked to the grading criterion it serves. Sprint planning corresponds to steps 1 to 3, the sprint review to steps 5 to 7 and the retrospective to step 8. All three of us work as developers; there is no separate Product Owner or Scrum Master, and priorities are set together in sprint planning.

The complete plan with backlog, sprint overview and burndown chart is in the Excel file [`project_plan_scrum.xlsx`](docs/project_plan_scrum.xlsx).

| Sprint | Period | Sprint goal | Story points | Status |
| :----- | :----- | :----- | ----: | :----- |
| S0 | 20.10.-02.11.2026 | Project idea, research question, repository and README structure | 5 | done |
| S1 | 03.11.-16.11.2026 | Restaurants via Overpass API, municipalities, spatial join, SQLite | 15 | done |
| S2 | 17.11.-01.12.2026 | Concept presentation (01.12.2026) | 8 | done |
| S3 | 02.12.-15.12.2026 | Features (BFS, ESTV), EDA and tests, models, k-means, PostgreSQL, robustness checks, README results and AI chapter | 57 | done |
| S4 | 16.12.-29.12.2026 | Final presentation with appendix of evidence, speaking script, rehearsal | 14 | open |
| S5 | 30.12.2026-10.01.2027 | Video recording, materials ZIP, submission on Moodle | 8 | open |

**Retrospective S3.** Most of the work of sprint S3 was implemented and committed on 15.12.2026, as the commit history shows. For S4 and S5 we commit smaller steps more often and from all three accounts.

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

The main dataset, the vegan restaurants, is collected by ourselves from **OpenStreetMap via the Overpass API** ([Notebook 01](notebooks/01_vegan_restaurants_overpass.ipynb)). No ready-made dataset is used for it.

**Query.** The query covers the whole area of Switzerland (`ISO3166-1 = CH`) and returns all nodes, ways and relations (`nwr`) that
- are a restaurant, café or fast-food place (`amenity = restaurant | cafe | fast_food`) **and**
- are tagged as vegan, either with `diet:vegan = yes | only` or with `vegan` in the `cuisine` tag.

```
[out:json][timeout:180];
area["ISO3166-1"="CH"][admin_level=2]->.ch;
(
  nwr["amenity"~"^(restaurant|cafe|fast_food)$"]["diet:vegan"~"^(yes|only)$"](area.ch);
  nwr["amenity"~"^(restaurant|cafe|fast_food)$"]["cuisine"~"vegan"](area.ch);
);
out center tags;
```

For buildings (ways) and relations, `out center` returns the centre point, so every entry has one coordinate. The request is sent with a user agent and retried on a second Overpass server if the first one is overloaded.

**Result (retrieved on 12.11.2026).** The data status is printed at the end of Notebook 01; future retrievals store the time in the raw file (`retrieved_at`).

| Key figure | Value |
| :----- | ----: |
| Records | 712 (659 nodes, 51 ways, 2 relations) |
| Restaurants / fast food / cafés | 465 / 162 / 85 |
| Purely vegan (`diet:vegan = only` or `cuisine = vegan`) | 31 |
| With vegan options (`diet:vegan = yes`) | 681 |
| Entries without a place name (`addr:city`) | 36.5 % |

Because more than a third of the entries have no place name, the restaurants are assigned to municipalities by their coordinates (spatial join, see next chapter), not by the place name.

The raw response is saved unchanged as [`vegan_restaurants_ch_raw.json`](data/raw/vegan_restaurants_ch_raw.json), the cleaned table as [`vegan_restaurants_ch.csv`](data/processed/vegan_restaurants_ch.csv) and as table `restaurants` in SQLite.

**Further sources collected via code.** The explanatory variables are also retrieved with code from official interfaces ([Notebook 03](notebooks/03_municipality_features.ipynb)): the BFS REST API of the commune register (typology, language region, municipal mergers), the BFS STAT-TAB PxWeb API (STATPOP age structure, HESTA overnight stays) and the ESTV tax statistics (download of the Excel file). They are described in the next chapter.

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

All data of the project is stored in the SQLite database [`data/processed/vegan_project.db`](data/processed/vegan_project.db). The notebooks write to it and read from it with SQL via Python (`sqlite3` and `pandas.read_sql`). The geometries are stored separately in the GeoPackage [`municipalities_2026.gpkg`](data/processed/municipalities_2026.gpkg), because SQLite has no geometry type.

| Table / view | Rows | Key | Content | Written in |
| :----- | ----: | :----- | :----- | :----- |
| `restaurants` | 712 | `osm_type`, `osm_id`; `bfs_number` → `municipalities` | Vegan restaurants from OpenStreetMap with coordinates and assigned municipality | [01](notebooks/01_vegan_restaurants_overpass.ipynb), [02](notebooks/02_municipalities_and_assignment.ipynb) |
| `municipalities` | 2,110 | `bfs_number` | Municipalities with population, restaurant counts and all features | [02](notebooks/02_municipalities_and_assignment.ipynb), [03](notebooks/03_municipality_features.ipynb) |
| `integration_log` | 39 | `step` | Number of records before and after each integration step | [02](notebooks/02_municipalities_and_assignment.ipynb), [03](notebooks/03_municipality_features.ipynb) |
| `municipality_clusters` | 2,110 | `bfs_number` → `municipalities` | k-means cluster of each municipality | [05](notebooks/05_models_and_clustering.ipynb) |
| View `municipality_summary` | 3 | | Municipalities, population, restaurants and pooled density per urban-rural type (`GROUP BY`) | [03](notebooks/03_municipality_features.ipynb) |

SQL queries from Python:
- **Notebook 02, section 5:** `JOIN` of `restaurants` and `municipalities` and count per municipality.
- **Notebook 03:** creates the view `municipality_summary` with `GROUP BY` and `SUM`.
- **Notebooks 04 and 05:** load the analysis data with `SELECT ... FROM municipalities`; Notebook 05 checks the clusters with a `JOIN` of `municipality_clusters` and `municipalities` and an aggregation per cluster.
- **Notebook 07:** `JOIN` of `restaurants` and `municipalities`, to analyze every restaurant with the characteristics of its municipality (purely vegan vs. with vegan options).

In addition, the same data is loaded into a PostgreSQL database (chapter [PostgreSQL Database](#postgresql-database)).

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

The models are in [Notebook 05](notebooks/05_models_and_clustering.ipynb); the robustness checks and the analysis of the purely vegan restaurants are in [Notebook 07](notebooks/07_robustness_and_vegan_only.ipynb).

### Target, explanatory variables and models

- **Target:** number of vegan restaurants per municipality (count models) or density per 1,000 inhabitants (OLS).
- **Explanatory variables:** share aged 20-29 (H1), log taxable income per taxpayer (H2), urban-rural type with *rural* as reference (H3), log(1 + hotel overnight stays per inhabitant) (H4), language region as control. All variance inflation factors are below 2.2, so there is no problematic multicollinearity. Population density is not used together with the urban-rural type because it is part of its definition.

| Model | Why |
| :----- | :----- |
| **OLS on the density (baseline)** | Standard linear regression from the module, with heteroscedasticity-robust standard errors (HC3). |
| **Poisson regression with offset** | The target is a count with 92.5 % zeros. With `log(population)` as offset, the model explains the **rate per inhabitant**; `exp(coefficient)` is the factor by which the density changes (incidence rate ratio, IRR). |
| **Negative binomial regression with offset** | Like Poisson, but allows overdispersion (variance larger than the mean). |

### Evaluation

Train/test split 70/30, **stratified** by "has a restaurant" (111 and 47 municipalities with a restaurant), plus 5-fold cross-validation. All models are compared on the same scale (predicted number of restaurants).

| Model | RMSE test | MAE test | R² test | AIC | Fit on training |
| :----- | ----: | ----: | ----: | ----: | ----: |
| Naive (mean density × population) | 6.99 | 0.640 | 0.25 | | |
| OLS on density | 6.19 | 0.531 | 0.41 | | adj. R² = 0.007 |
| Poisson with offset | 4.16 | 0.422 | 0.73 | 825.8 | McFadden R² = 0.29 |
| Negative binomial with offset | 4.81 | 0.443 | 0.64 | 801.8 | McFadden R² = 0.13 |

5-fold cross-validation (mean RMSE ± SD): OLS 2.28 ± 2.60, Poisson 1.59 ± 1.42, negative binomial 1.83 ± 1.87.

**Interpretation of the metrics.**
- Both count models are clearly better than OLS and the naive model. OLS explains almost nothing (adj. R² = 0.007) and predicts a negative density for 74 training municipalities, which is impossible.
- The RMSE is dominated by a few large cities: Zurich is in the test set with 190 restaurants (predicted: Poisson 95, negative binomial 78, OLS 44). The MAE, which is less sensitive to these outliers, is almost the same for both count models.
- **Overdispersion:** the dispersion statistic of the Poisson model is 1.98, and the likelihood-ratio test against the negative binomial model is significant (LR = 26.0, p < 0.001). The negative binomial model has the lower AIC and reproduces the many zeros better (expected zeros in the test set: 574 vs. 565 Poisson, observed 586).
- **Choice:** because the goal is **explanation**, the negative binomial model is used for the interpretation. Under overdispersion, the Poisson model underestimates the standard errors, so its p-values would be too optimistic. The Poisson model would be the choice for pure prediction of the counts.

### Final model and hypotheses (negative binomial, all 2,110 municipalities)

| Hypothesis | Variable | IRR | 95 % CI | p-value | Result |
| :----- | :----- | ----: | :----: | ----: | :----- |
| H1 | Share aged 20-29 (+1 percentage point) | 1.19 | 1.10-1.30 | < 0.001 | supported |
| H2 | Log income (+1 log unit) | 1.07 | 0.48-2.38 | 0.874 | not supported |
| H3 | Urban vs. rural | 1.59 | 1.02-2.47 | 0.041 | supported, but sensitive (see robustness checks) |
| H3 | Intermediate vs. rural | 0.75 | 0.42-1.36 | 0.345 | no difference |
| H4 | Log(1 + overnight stays per inhabitant) (+1 log unit) | 1.80 | 1.61-2.00 | < 0.001 | supported |
| Control | French- vs. German-speaking | 0.45 | 0.30-0.67 | < 0.001 | |
| Control | Italian- vs. German-speaking | 0.81 | 0.40-1.63 | 0.560 | |

McFadden pseudo-R² = 0.135, AIC = 1163.0, α = 0.75 (p < 0.001).

**Reading example:** with all other characteristics held constant, one percentage point more inhabitants aged 20 to 29 goes together with a 19 % higher density of vegan restaurants. Urban municipalities have a 59 % higher density than rural municipalities with the same age structure, income, tourism and language region.

<img src="figures/model_effects.png" alt="Predicted density by share aged 20-29, urban-rural type and overnight stays" width="900">

<img src="figures/model_diagnostics.png" alt="Residuals of OLS and negative binomial model, observed vs. expected counts" width="900">

### Beyond pure prediction

The research question is explanatory: the models compare **groups** of municipalities (urban, intermediate, rural; German-, French-, Italian-speaking) while the other characteristics are held constant. Two results only become visible in the model and not in the simple group comparison of the EDA:

- In the EDA, rural municipalities had the highest mean density. Once tourism is controlled for, **urban municipalities have a significantly higher density than rural ones** (IRR 1.59). The high rural values are therefore explained by tourism (H4), not by the rural character.
- **French-speaking municipalities** have less than half the density of comparable German-speaking municipalities (IRR 0.45). The difference already seen in the EDA (pooled density 0.046 vs. 0.092) therefore remains when age structure, income, type and tourism are held constant; it is not explained by these characteristics.

### Robustness checks

In [Notebook 07](notebooks/07_robustness_and_vegan_only.ipynb) the final model is estimated again under six specifications, to check whether the conclusions depend on single decisions.

| Effect (IRR, * = p < 0.05) | A Baseline | B Without Zurich | C Without 10 largest | D Population ≥ 1,000 | E Tourism as dummy | F Poisson, SE clustered by canton |
| :----- | ----: | ----: | ----: | ----: | ----: | ----: |
| H1 share aged 20-29 | 1.19* | 1.18* | 1.16* | 1.22* | 1.23* | 1.27* |
| H2 log income | 1.07 | 1.01 | 1.05 | 1.22 | 1.34 | 2.08* |
| H3 urban vs. rural | 1.59* | 1.58* | 1.48 | 1.98* | 0.87 | 1.69* |
| H4 log overnight stays | 1.80* | 1.79* | 1.76* | 1.89* | (dummy: 4.59*) | 1.73* |
| French vs. German | 0.45* | 0.46* | 0.48* | 0.45* | 0.39* | 0.38* |

- **H1 and H4 are robust:** significant with almost the same size in all six specifications.
- **H2:** not significant in all five negative binomial specifications. Only the Poisson model (F), which gives the large cities more weight, finds an income effect. "Not supported" therefore holds for the preferred model, with this caveat.
- **H3 is sensitive:** without the 10 largest cities or with tourism as a dummy, the urban effect is no longer significant. It is mainly carried by the large cities.

<img src="figures/robustness_coefficients.png" alt="IRR with confidence intervals of H1 to H4 in six specifications" width="900">

### Purely vegan restaurants

The 31 purely vegan restaurants are analyzed separately (Notebook 07, section 3):
- All 31 are in **urban** municipalities (13 municipalities, 12 of them in Zurich), compared with 90 % of the restaurants with vegan options. Because only 67 restaurants lie outside urban municipalities, the difference is not significant (Fisher's exact test, p = 0.11).
- A logistic regression on restaurant level shows that a vegan restaurant is more likely to be **purely vegan in densely populated municipalities** (odds ratio 1.65 per log unit of population density, p = 0.02).
- The final model estimated only for the restaurants with vegan options gives almost identical IRRs. The main results therefore describe mostly the restaurants with vegan options (96 % of all entries).

# Additional Requirements

The additional requirements make extra points possible. For each additional requirement, we document how it was implemented.

## Creativity of the Implementation

The following elements go beyond the content of the lectures and exercises:

- **Count models with offset** (Poisson and negative binomial regression with `log(population)` as offset) instead of only a linear regression, including an overdispersion test, a comparison of observed and expected counts and the interpretation as incidence rate ratios ([Notebook 05](notebooks/05_models_and_clustering.ipynb)).
- **Harmonization of municipal mergers** with the official BFS correspondence table: the counts of old municipalities are summed up before shares are computed ([Notebook 03](notebooks/03_municipality_features.ipynb)).
- **Five sources collected via APIs**: Overpass API (OpenStreetMap), BFS REST API (commune register), BFS STAT-TAB PxWeb API (STATPOP and HESTA, with metadata-based selection of the values), plus the ESTV tax statistics.
- **Robust statistics** where the assumptions of the classic tests are violated: Welch ANOVA, Kruskal-Wallis test and Tukey post-hoc test in addition to the ANOVA ([Notebook 04](notebooks/04_eda_and_statistical_tests.ipynb)).
- **Effect plots** that translate the coefficients into predicted densities for a typical municipality.
- **Robustness checks** in six specifications (without the largest cities, different tourism measure, clustered standard errors) and a **separate analysis of the purely vegan restaurants** with Fisher's exact test and logistic regression ([Notebook 07](notebooks/07_robustness_and_vegan_only.ipynb)).

## PostgreSQL Database

In [Notebook 06](notebooks/06_postgresql_database.ipynb) the data is loaded into a **PostgreSQL 16** database and analyzed with SQL joins and aggregations from Python (`SQLAlchemy`, `psycopg`, `pandas.read_sql`).

**Setup without Docker.** Docker is not available on our laptops. We therefore use the Python package [`pgserver`](https://github.com/orm011/pgserver), which contains the official PostgreSQL server binaries and starts a local server without installation or admin rights. The database files are stored outside the OneDrive folder. If the environment variable `DATABASE_URL` is set, the notebook connects to an existing PostgreSQL server instead (e.g. in Docker). Because `pgserver` is only available for Python 3.12 on Windows, the notebook has its own environment:

```
uv venv .venv-pg --python 3.12
uv pip install --python .venv-pg -r requirements-postgres.txt
```

**Schema.** Unlike in SQLite, the foreign keys are enforced by PostgreSQL (a test insert of a restaurant with a non-existing municipality is rejected).

| Table | Rows | Primary key | Foreign key |
| :----- | ----: | :----- | :----- |
| `cantons` | 26 | `canton_nr` | |
| `municipalities` | 2,110 | `bfs_number` | `canton_nr` → `cantons` |
| `restaurants` | 712 | `osm_type`, `osm_id` | `bfs_number` → `municipalities` |
| `municipality_clusters` | 2,110 | `bfs_number` | `bfs_number` → `municipalities` |
| View `v_restaurants_full` | 712 | | joins restaurants, municipalities and cantons |

**Queries (joins and aggregations).**

| No. | Question | SQL elements |
| :----- | :----- | :----- |
| 4.1 | Density per canton | `JOIN`, `GROUP BY`, `SUM`, `COUNT`, `AVG` |
| 4.2 | Density by urban-rural type and language region | `GROUP BY` on two columns, `COUNT(*) FILTER (WHERE ...)` |
| 4.3 | Share of purely vegan restaurants by type | View with two joins, `CASE` |
| 4.4 | Municipality with the highest density in each canton | `WITH` (CTE), window function `RANK() OVER (PARTITION BY ...)` |
| 4.5 | Profile of the k-means clusters | `JOIN`, median with `percentile_cont` |
| 4.6 | Share of the 10 municipalities with most restaurants | Subquery |

Selected results:
- **Cantons:** the highest pooled density is in Appenzell Innerrhoden (0.30 per 1,000; only 5 restaurants), Basel-Stadt (0.25) and Zurich (0.16, 255 restaurants); the lowest in Basel-Landschaft (0.01).
- **Type and language region:** urban municipalities have the highest density in every language region (German 0.127, Italian 0.068, French 0.067).
- **Purely vegan restaurants:** all 31 are in urban municipalities (4.8 % of the urban restaurants).
- **Highest density per canton:** mostly tourist resorts (Morschach, Flims, Grindelwald, Zermatt), which confirms H4.
- **Consistency check:** the same aggregation gives identical results in SQLite and PostgreSQL.

<img src="figures/postgres_density_by_canton.png" alt="Density of vegan restaurants per canton" width="700">

Results: [`postgres_density_by_canton.csv`](data/processed/postgres_density_by_canton.csv), [`postgres_cluster_profile.csv`](data/processed/postgres_cluster_profile.csv).

## Geographic Data

- **Integrated geodata:** municipality boundaries of swisstopo (swissBOUNDARIES3D 2026, LV95) and the coordinates of the restaurants from OpenStreetMap (WGS84).
- **Spatial join:** each restaurant point is assigned to the municipality polygon that contains it (`geopandas.sjoin`, predicate `within`), see [Notebook 02](notebooks/02_municipalities_and_assignment.ipynb). Result: 712 of 712 restaurants assigned, 0 outside Switzerland or in lakes.
- **Visualization:** point map of the restaurants and choropleth maps of the density and of the explanatory variables ([Notebook 04](notebooks/04_eda_and_statistical_tests.ipynb), section 3.6).

<img src="figures/eda_maps.png" alt="Maps of density, urban-rural type, share aged 20-29 and income" width="900">

## Statistical Tests (Chi-Square, ANOVA, Correlation)

All three types of tests are used, each with a p-value (α = 0.05), see [Notebook 04](notebooks/04_eda_and_statistical_tests.ipynb), section 4. The results are also saved in [`statistical_tests_summary.csv`](data/processed/statistical_tests_summary.csv). In addition, [Notebook 07](notebooks/07_robustness_and_vegan_only.ipynb) uses Fisher's exact test (purely vegan restaurants by urban/not urban, p = 0.11), because the expected frequencies are too small for a chi-square test.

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

In addition to the regression, the municipalities are grouped into types **only by their characteristics** (without the target variable), see [Notebook 05](notebooks/05_models_and_clustering.ipynb), section 6.

- **Features (standardized):** share aged 20-29, log income, log population density, log overnight stays per inhabitant.
- **Number of clusters:** k = 4, chosen with the silhouette score (highest value 0.275 for k = 3 to 8) and checked with the elbow plot.

| Cluster | Municipalities | Share aged 20-29 | Median income (CHF) | Overnight stays per inh. | With restaurant | Density per 1,000 |
| :----- | ----: | ----: | ----: | ----: | ----: | ----: |
| Rural, touristic | 97 | 10.2 % | 54,043 | 51.3 | 32.0 % | 0.147 |
| Suburban, young | 749 | 11.8 % | 57,411 | 0.3 | 11.2 % | 0.100 |
| Rural | 680 | 9.0 % | 52,410 | 0.0 | 2.5 % | 0.023 |
| Suburban, high income | 584 | 8.9 % | 71,658 | 0.1 | 4.5 % | 0.021 |

The density differs significantly between the clusters (Kruskal-Wallis H = 133.5, p < 0.001; chi-square for "has restaurant" χ² = 131.1, p < 0.001). The clustering confirms the regression from a different angle: the **touristic** and the **young** municipalities have by far the densest vegan offering, while the **high-income** cluster has hardly more than the rural one (H2 not supported).

<img src="figures/kmeans_clusters.png" alt="Map of the k-means clusters and density per cluster" width="900">

## GitHub Repository

All code, data and documentation are in the public repository **https://github.com/simicjasna/vegane-restaurants-ch**. The URL is also given in the presentation.

| Folder | Content |
| :----- | :----- |
| [`notebooks/`](notebooks) | Seven notebooks in the order of the analysis: 01 data collection, 02 municipalities and spatial join, 03 features and integration, 04 EDA and tests, 05 models and k-means, 06 PostgreSQL, 07 robustness checks and purely vegan restaurants |
| [`data/raw/`](data/raw) | Raw data as retrieved (OpenStreetMap, BFS, ESTV, swisstopo) |
| [`data/processed/`](data/processed) | Cleaned tables, SQLite database, GeoPackage, integration log and result tables |
| [`figures/`](figures) | All figures of the notebooks |
| [`docs/`](docs) | Presentation, title animation, points checklist |

**Reproducibility.** The notebooks are run in order 01 to 07. Packages: [`requirements.txt`](requirements.txt) (notebooks 01 to 05 and 07) and [`requirements-postgres.txt`](requirements-postgres.txt) (notebook 06, Python 3.12). The work is organized with branches and pull requests as described in the chapter [Git Structure](#git-structure).

# Results and Discussion

## Results

**Data integration.** All 712 restaurants were assigned to one of the 2,110 municipalities (status 2026). Thanks to the harmonization of municipal mergers, all explanatory variables are available for every municipality (0 missing values).

**Distribution.** The vegan offering is very concentrated: only 158 municipalities (7.5 %) have at least one vegan restaurant, and the 10 municipalities with the most restaurants hold 60.8 % of all entries (Zurich alone 190). 92.5 % of the municipalities have none. This shape is why we used count models instead of a linear regression.

**Hypotheses.** The table summarizes the tests (Notebook 04) and the final negative binomial model (Notebook 05).

| Hypothesis | Expected | Test without control (Notebook 04) | Model with all variables (Notebook 05) | Result |
| :----- | :----- | :----- | :----- | :----- |
| H1 young adults | more young adults → higher density | Spearman ρ = 0.18, p < 0.001 | IRR 1.19 per percentage point, p < 0.001 | **supported** |
| H2 income | higher income → higher density | ρ = −0.01, p = 0.79 | IRR 1.07, p = 0.87 (significant only in one Poisson variant) | **not supported** |
| H3 urban vs. rural | urban higher than rural | ANOVA p = 0.035, Welch p = 0.009; χ² = 170.4, V = 0.28 | urban vs. rural IRR 1.59, p = 0.04; not significant without the 10 largest cities | **partly supported** (large cities) |
| H4 tourism | overnight stays explain resort outliers | ρ = 0.42, p < 0.001 | IRR 1.80 per log unit, p < 0.001 (strongest effect) | **supported** |

**Models.** Both count models predict clearly better than the linear baseline (RMSE on the test set: OLS 6.19, Poisson 4.16, negative binomial 4.81; OLS explains almost nothing, adjusted R² = 0.007). The data shows overdispersion (LR test p < 0.001), so the negative binomial model is used for the interpretation.

**k-means.** The four clusters confirm the model: "rural, touristic" (0.147 per 1,000) and "suburban, young" (0.100) have the densest offering, "suburban, high income" (0.021) hardly more than "rural" (0.023).

**PostgreSQL queries.** By canton, Basel-Stadt (0.25) and Zurich (0.16) have the highest density among the large cantons.

**Robustness and purely vegan restaurants.** H1 and H4 hold in all six model specifications, the urban effect (H3) depends on the large cities. All 31 purely vegan restaurants are in urban municipalities, more likely where the population density is high.

## Discussion

**Answer to the research question.** The density of vegan restaurants is mainly explained by **tourism** and the **share of young adults**; both effects are robust. The **urban character** also matters, but mainly in the form of the large cities. For income we find no significant effect once these characteristics are held constant (wide confidence interval). This matches our expectation from the concept presentation ("urbanity, age structure and tourism explain most differences; income matters less").

**What surprised us.**
- In the simple group comparison, *rural* municipalities had the highest mean density. The model shows that this comes from a few small tourist resorts (e.g. Zermatt, Grindelwald, Flims). With tourism held constant, urban municipalities have a 59 % higher density than rural ones.
- *Intermediate* municipalities (agglomeration) do not differ from rural ones, although they are more densely populated. The offering is concentrated in the city centres themselves.
- **French-speaking** municipalities have less than half the density of comparable German-speaking municipalities (IRR 0.45). Our variables do not explain this. Possible reasons are cultural differences in eating out or a different mapping intensity in OpenStreetMap; we cannot distinguish between them with our data.

**Quality of the models.** The models explain the differences only partly (McFadden pseudo-R² = 0.14). The RMSE is driven by a few large cities: Zurich is in the test set with 190 restaurants and is predicted with 78 to 95. The effects of H1 and H4 are stable across six specifications (Notebook 07), but exact predictions for single municipalities are not possible.

**Limitations.**
1. **Completeness of OpenStreetMap.** The data shows the *mapped* offering. Vegan tags are entered by volunteers and are probably more complete in cities. This could make the urban effect look larger than it is.
2. **Proxy variables.** The share aged 20 to 29 stands for students and young adults; there are no student numbers per municipality. Hotel overnight stays only cover 185 municipalities and no holiday apartments.
3. **Residents only.** The density counts residents, but commuters and day tourists also eat out. Municipalities with many jobs (e.g. city centres) therefore look denser than their own population would suggest.
4. **Association, not causation.** The data is a snapshot of municipalities. It shows relationships between characteristics and the offering, not what causes it, and it says nothing about individual people (ecological fallacy).
5. **Different reference years.** Restaurants 2026, population latest available year, income 2022. Since these characteristics change slowly, we do not expect a large effect.

# Conclusions

**Answer to the research question.** Two characteristics of a municipality robustly explain where vegan restaurants are: **tourism** (strongest effect) and the **share of young adults**. In addition, the **large cities** have a higher density than rural municipalities with the same characteristics. For income we find no significant effect. H1 and H4 are supported, H3 partly (large cities), H2 is not supported. Purely vegan restaurants exist only in urban municipalities.

**For the target groups from the introduction:**
- **Founders** find the densest demand in cities with many young adults and in tourist resorts. Wealthy suburban municipalities are not a promising location on their own.
- **Municipalities** can compare their offering with similar municipalities (same cluster or same type) instead of with the large cities.
- **Consumers** find the largest choice in the city centres of Zurich, Basel, Bern, Geneva and Lausanne and in the big tourist resorts.

**What we learned.** A simple group comparison can be misleading: rural municipalities seemed to have the highest density until tourism was taken into account. For counts with many zeros, a count model with population as offset is clearly better than a linear regression on the density. Robustness checks are worth the effort: they showed us which result is solid (tourism, young adults) and which one depends on a few large cities (urban effect).

**Next steps.**
- Check the completeness of OpenStreetMap with a second source (e.g. HappyCow or Google Places) for a sample of municipalities.
- Add commuter flows and holiday apartments, so that not only residents are counted.
- Investigate the difference between the language regions, for example with data on eating habits.
- Repeat the retrieval later to see how the offering develops over time.

# Use of AI

**Our rule:** the ideas, the decisions and the responsibility are ours. AI is a support. Nothing is taken over without checking: we run all code ourselves, compare the numbers with the sources and correct the output.

## Tools and tasks

| Tool | Tasks |
| :----- | :----- |
| Claude (Anthropic), in the Claude app | Feedback on the project idea, drafts of notebooks and SQL queries, explanation of statistical methods, translation of code and documentation into English, drafts of README chapters, slide design and speaking script |

## Log of important uses

| Date | Task | What worked | What did not work / what we had to correct |
| :----- | :----- | :----- | :----- |
| 25.10.2026 | Evaluation of the project idea, draft of the Overpass query (Notebook 01) | Useful query covering all of Switzerland | The AI could not run the notebook; we had to test it in our own environment |
| 10.11.2026 | Notebook 02 (boundaries, spatial join, SQLite) | Spatial join ran on the first attempt (712 of 712 assigned) | Some suggested data links were wrong (datasets only for one canton) and had to be checked in the browser |
| 12.11.2026 | Translation of notebooks, columns and files to English | Fast and consistent | SQLite file could not be written in the shared folder ("disk I/O error"); a `git rm` of the old files was missing |
| 15.12.2026 | Notebook 03 (STATPOP, ESTV, HESTA, mergers) | Merger harmonization and PxWeb queries worked | The ESTV Excel reader failed on the real file (header not recognized); we uploaded the file and the reader was rewritten |
| 15.12.2026 | Notebook 04 (EDA, tests) | Correct choice of robust tests (Welch, Kruskal-Wallis) | Levene with median gave a misleading result; the chi-square test by language region violated the minimum expected frequency and had to be adapted (Romansh excluded) |
| 15.12.2026 | Notebook 05 (models, k-means) | Count models, evaluation and effect plots | The negative binomial model did not converge with default settings (absurd values); fixed with start values from the Poisson model |
| 15.12.2026 | Notebook 06 (PostgreSQL) | Working solution without Docker (`pgserver`) | The first suggestion (Docker) was not possible on our laptops; `pgserver` only runs with Python 3.12, so a second environment was needed |
| 15.12.2026 | Notebook 07 (robustness checks, purely vegan restaurants) | Six model specifications and a separate analysis of the purely vegan restaurants in one notebook | The first interpretation texts were written before the code had run and were partly wrong (H2 "never significant", Fisher test "significant"); after running, both had to be corrected, and H3 was downgraded to "partly supported". The log-scale axis labels of the first plot were unreadable |
| 15.12.2026 | Title animation, animated process model, Scrum plan (Excel) | Visuals generated from our real data; plan with backlog and burndown | The first Scrum plan did not match the commit history (items in the wrong sprint) and contained roles we do not have; we corrected both |
| 15.12.2026 | Git workflow | Commands for branches, commits and conflict resolution | Merge conflict in the checklist and a locked database file during a branch switch; the AI could not see our local state, so we had to send the outputs |

## Advantages

- **Time:** drafts of code, queries and texts were available within minutes, so we had more time for checking and interpretation.
- **Methods:** the AI suggested methods beyond the lectures (count models with offset, overdispersion test, merger harmonization) and explained them, which helped us understand them.
- **Language:** help with English wording and consistent terms in code and documentation.

## Disadvantages and limits

- **Checking takes time:** every output had to be run and compared with the sources. Answers often sounded correct but contained errors (wrong links, wrong file structure, non-converging models).
- **No view of our environment:** the AI could not see our computer, data files or error messages unless we sent them. Problems with Python versions, kernels, OneDrive and Git could only be solved step by step.
- **Risk of over-reliance:** it is tempting to take over code without understanding it. We therefore went through every notebook and can explain each step ourselves.

## Conclusion on AI

AI made the project faster and allowed methods we would not have tried alone. It did not replace our own work: data checks, testing, decisions on methods and the interpretation were done by us.

# Submission

## Deliverables

Submission on Moodle by **one person** of the group, with the group number in the file name. Deadline: **10 January 2027, 23:59**.

| Deliverable | Content | Status |
| :----- | :----- | :----- |
| `presentation_group_31.pdf` | Title and full names, introduction, materials and methods, results and discussion, conclusions, reflection on AI, GitHub URL, appendix "What we did to earn the points" | open |
| `video_recording_group_31.mp4` | 15 minutes (3 students × 5 minutes), spoken freely, based on the PDF, including the reflection on AI | open |
| `materials_group_31.zip` | Data and Jupyter notebooks of this repository | open |
| Concept presentation (PDF) | [presentation_group_31_concept.pdf](docs/presentation/presentation_group_31_concept.pdf), presented on 01.12.2026 | done |

**Grading of the video (max. 7 points):** structure, topic presentation, content, free speech, quality of the slides, reflection on AI and time keeping. Code is only shown where it helps to understand a method or result.

## Key Questions for the Video

The grading focuses on whether we can explain and justify our data, methods and results ourselves. Every group member should be able to answer these questions without notes.

| Question | Short answer |
| :----- | :----- |
| **Why a negative binomial regression instead of OLS?** | The target is a count with 92.5 % zeros. OLS assumes a continuous, normally distributed target and predicted negative densities for 74 municipalities; adjusted R² was only 0.007. A count model with `log(population)` as offset models the rate per inhabitant directly. The negative binomial model also allows overdispersion (variance larger than the mean); the Poisson model was overdispersed (dispersion 1.98, LR test p < 0.001), so its standard errors would be too small. |
| **What does IRR 1.19 mean?** | IRR = incidence rate ratio = `exp(coefficient)`. One percentage point more inhabitants aged 20 to 29 goes together with a 19 % higher density of vegan restaurants, with all other variables held constant. An IRR below 1 means a lower density (French-speaking 0.45 = 55 % lower than German-speaking). |
| **Why did rural municipalities first seem to have the highest density?** | The mean of the municipality densities is driven by a few small tourist resorts (e.g. Zermatt, Grindelwald, Flims): one restaurant in a small municipality already gives a high density. Once tourism is held constant in the model, urban municipalities have a 59 % higher density than rural ones. |
| Why does Poisson have a lower RMSE but we still interpret the negative binomial model? | The RMSE is dominated by a few large cities (Zurich: 190 restaurants). For explanation, correct standard errors and p-values matter more; the negative binomial model has the lower AIC and fits the many zeros better. |
| Why pooled density instead of the mean density per group? | Pooled density (sum of restaurants / sum of population) weights each municipality by its size. The plain mean gives very small municipalities too much weight. |
| How did you handle municipal mergers? | With the official BFS correspondence table, the counts of old municipalities were summed first, and the shares were calculated afterwards. |
| How was k chosen in k-means? | With the silhouette score (highest value for k = 4 among k = 3 to 8), checked with the elbow plot. |
| How robust are the results? | Tourism and young adults are significant in all six specifications (without Zurich, without the 10 largest cities, without small municipalities, other tourism measure, Poisson with clustered SE). The urban effect is not significant without the 10 largest cities, so we call H3 only partly supported. |
| What are the main limitations? | OpenStreetMap is incomplete (probably more in rural areas), the share aged 20 to 29 is only a proxy for students, the density counts only residents, and the results show associations, not causes. |

# Appendix

## Presentations

| Presentation | Date | File |
| :----- | :----- | :----- |
| Project concept (background, research question, data, methods, hypotheses, limitations) | 01.12.2026 | [presentation_group_31_concept.pdf](docs/presentation/presentation_group_31_concept.pdf) |

The title animation at the top of this README is generated from our data: each green dot marks real restaurant locations (OpenStreetMap), and its size grows with the number of restaurants nearby.

## Project Plan

| File | Content |
| :----- | :----- |
| [project_plan_scrum.xlsx](docs/project_plan_scrum.xlsx) | Team, sprint overview, product backlog with story points and grading criteria, burndown chart |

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
| Overpass API | Query interface for OpenStreetMap | https://wiki.openstreetmap.org/wiki/Overpass_API |
| statsmodels | OLS, Poisson, negative binomial and logistic regression, ANOVA | https://www.statsmodels.org |
| scikit-learn | Train/test split, cross-validation, k-means, silhouette score | https://scikit-learn.org |
| SciPy | Spearman correlation, chi-square, Kruskal-Wallis and Fisher tests | https://scipy.org |
| GeoPandas | Spatial join and maps | https://geopandas.org |
| PostgreSQL and pgserver | PostgreSQL 16 database without installation | https://www.postgresql.org, https://github.com/orm011/pgserver |
| Claude (Anthropic) | AI support, see chapter [Use of AI](#use-of-ai) | https://claude.ai |
