# 2026 World Cup: what the data says

**English** · [Español](README.es.md)

**104 matches · 48 teams · 1,248 players.** An end-to-end data project: from messy CSV files to interactive dashboards, hypothesis tests, a Power BI scorecard and API enrichment. Charts and code are in Spanish.

`Python` `pandas` `scikit-learn` `Plotly` `Streamlit` `Power BI` `REST APIs` `OpenStreetMap`

![Power BI](docs/img/powerbi_espana.png)

> **Dig deeper:** the [slides](#slides) explain every analysis without running anything; the code is in `bloque1/` to `bloque4/`; and the [Streamlit dashboard](#run-it) lets you explore any team, player or match.

## Index

- [At a glance](#at-a-glance)
- [Slides](#slides)
- [Squads beat stars](#squads-beat-stars)
- [Does your birth month matter?](#does-your-birth-month-matter)
- [When are goals scored?](#when-are-goals-scored)
- [A bigger World Cup, a wider map](#a-bigger-world-cup-a-wider-map)
- [Stadium map](#stadium-map)
- [More from the dashboard](#more-from-the-dashboard)
- [Born early: easier to be picked, not better](#born-early-easier-to-be-picked-not-better)
- [Leagues and age](#leagues-and-age)
- [Also analysed](#also-analysed)
- [Power BI](#power-bi)
- [Contents](#contents)
- [Run it](#run-it)
- [Data sources](#data-sources)
- [Authors](#authors)

## At a glance

These are **some** of the analyses, not all of them. There are more, in more detail, in the [slides](#slides).

| Question | Answer | Method |
|---|---|---|
| Does money win matches? | Squad value relates (r = 0.76), a player’s barely (r = 0.31) | Correlation |
| Does birth month matter? | For selection yes; no visible effect on performance | Chi-square test |
| Do referees change in knockouts? | No evidence (p = 0.95) | t-test |
| Do one-match referees intervene more? | Yes, on a small sample (p = 0.017) | t-test |
| Does age affect ratings? | No visible effect (p = 0.76) | Kruskal-Wallis |
| Do big-league squads go further? | They tend to (rho = 0.67) | Spearman |

**Data quality:** before any analysis we fixed penalties multiplied by 10, impossible minutes, duplicates, zeros that were missing values, truncated names and mixed date formats; gaps were imputed by mean, regression and interpolation.

Charts are labelled in Spanish: *valor* = value, *calificación* = rating, *goles* = goals, *jugadores* = players, *plantilla* = squad.

## Slides

They go into each part in more detail, with more charts and comments.

- [Data cleaning](bloque1/Slides_bloque_1_EN.pdf)
- [Visual analysis](bloque2/Slides_bloque_2_EN.pdf)
- [Power BI](bloque3/Slides_bloque_3_EN.pdf)
- [APIs](bloque4/Slides_bloque_4_EN.pdf)

## Squads beat stars

A player's market value says little about his rating (r = 0.31). r is Pearson’s linear correlation coefficient. A squad's total value is strongly related to points per match (r = 0.76, using the value of players who got on the pitch). This is correlation, not proof of cause.

![Squad value against points per match](docs/img/plantilla_puntos.png)

## Does your birth month matter?

Births are unevenly spread across the year, with more in the first half (p = 0.003).

![Players by birth month](docs/img/nacimiento.png)

## When are goals scored?

The 76-90' window, stoppage time included, holds 24% of all goals.

![Goals per 15-minute window](docs/img/goles.png)

## A bigger World Cup, a wider map

The percentage of World Cup players who play in the five big European leagues fell from 52.3% (2018) to 37.1% (2026). In number they rose from 385 to 463. The drop comes mostly from the expansion to 48 teams: the 26 teams that also played in 2022 have 48.9% of their players in the big five, against 23.1% for the other 22.

![Share of players in the big five leagues](docs/img/grandes_ligas.png)

| World Cup | Players | In the big five | % |
|---|---|---|---|
| 2018 | 736 | 385 | 52.3 |
| 2022 | 831 | 417 | 50.2 |
| 2026 | 1248 | 463 | 37.1 |

## Stadium map

The 16 venues located with OpenStreetMap; size shows matches played, colour shows goals. Group stage shown.

![Stadium map](docs/img/estadios.png)

## More from the dashboard

**Events for and against each team**

![Events for and against](docs/img/a_favor_en_contra.png)

**Minutes, rating and market value of forwards** (green: scored)

![Bubble chart of forwards](docs/img/burbujas.png)

**How much did referees intervene in Spain's matches?**

![Referee intervention index](docs/img/arbitros_espana.png)

**World Cup players in each of the big five leagues**

![Players per league](docs/img/ligas.png)

📊 [Full slides](bloque2/Slides_bloque_2_EN.pdf)

## Born early: easier to be picked, not better

More players are born early in the year, but once selected they are not rated higher or worth more.

![](docs/img/trimestres.png)

![Share by quarter](docs/img/trimestre_pct.png)

## Leagues and age

Teams with more big-five players tended to go further (Spearman rank correlation, which compares the order of both: 0.67 on a -1 to 1 scale; not proof of cause). Serie A is probably lower because Italy was not at the World Cup. LaLiga players have the highest average value and goal contributions. Ratings are almost identical across age groups (p = 0.76).

![](docs/img/valor_liga.png)

![](docs/img/ga_liga.png)

![Age groups](docs/img/edad.png)

## Also analysed

- Events of any match, minute by minute, and events for and against each team.
- Value against rating by position; top 15 by per-90 metrics; over- and under-performers.
- Cards by round: no evidence of a change in refereeing criteria (p = 0.95).
- Referee intervention index: one-match referees intervened more (p = 0.017, small sample).

## Power BI

One page per national team, built on a star schema.

![](docs/img/powerbi_argentina.png)

![](docs/img/powerbi_uruguay.png)

## Contents

| Folder | What it does |
|---|---|
| `bloque1/` | Cleaning, regex date parsing and imputation with pandas and scikit-learn |
| `bloque2/` | Streamlit + Plotly dashboard, notebook and slides |
| `bloque3/` | Power BI scorecard per national team |
| `bloque4/` | football-data.org and OpenStreetMap: birth dates, leagues and stadium map |

## Run it

From the repository root:

```bash
pip install -r requirements.txt
python bloque1/bloque1_limpieza_datos_grupo_15.py
streamlit run bloque2/bloque_2_streamlit.py
streamlit run bloque4/bloque4_api_estadios.py
```

Data downloaded from Football-Data is not included: running the API notebook needs a free token in `bloque4/.env` (`FD_TOKEN=your_token`), subject to what the API plan allows. Its saved outputs can be read without one.

The slides and the Power BI file were made with the data as delivered for grading; some second decimals differ from the current pipeline.

**Data notes:** events record 306 goals while scorelines add up to 308 (matches 8 and 16). In the referee index, "Desconocido" (unknown) counts as a referee and "Rafael Claus" and "Raphael Claus" are kept apart, as in the source data, so treat that comparison as indicative.

## Data sources

The 2018 and 2022 player figures come from the course assignment. The CSV files in `datasetsWC26/` were provided by the course. Football data provided by the Football-Data.org API (downloaded in December 2026). Map data © OpenStreetMap contributors.

## Authors

University group project (Data Acquisition and Visualisation, Mathematical Engineering and AI, Comillas ICAI) by **Antonio Díaz Ballesteros** and **Pablo Ibarrarán Olivares**. AI tools were used as support, including to prepare this repository.
