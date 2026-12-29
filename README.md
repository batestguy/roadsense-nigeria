# RoadSense Nigeria

**Study complete · 29 December 2026** · [Read the final report](https://batestguy.github.io/roadsense-nigeria/publish/)

Can satellite imagery help road agencies decide where to inspect next? RoadSense tracked
**850 named federal highway corridors** covering **18,419 km** in Nigeria from September 2024
to June 2026. The proposed indicator failed its test against maintenance allocations.
We published the measurements and stopped before building a prediction or budget allocation tool.

[![Download the one-minute RoadSense film with music. Buses cross a flooded street in Lagos under the question “Which road is getting worse?”](docs/images/film-cover.jpg)](https://github.com/batestguy/roadsense-nigeria/releases/download/demo-v1/roadsense-nigeria.mp4)

<p align="center">
  <a href="https://batestguy.github.io/roadsense-nigeria/publish/">Report</a> ·
  <a href="https://doi.org/10.5281/zenodo.24081356">Paper</a> ·
  <a href="https://huggingface.co/datasets/JBZABC/roadsense-nigeria">Dataset</a> ·
  <a href="docs/article.md">Article</a> ·
  <a href="docs/findings.md">Findings register</a> ·
  <a href="https://github.com/batestguy/roadsense-nigeria/releases/download/demo-v1/roadsense-nigeria.mp4">Download the 60-second film with music</a>
</p>

---

## What can a satellite tell us about a road?

| Bogije, Lagos | Akara |
| --- | --- |
| ![Workers laying concrete on a street in Bogije](docs/publish/img/construction-lagos.jpg) | ![People and vehicles on an unpaved market road in Akara](docs/publish/img/akara-road.jpg) |
| Concrete works photographed by Ayodele Adeniji | Market road photographed by Okechukwu Iroegbu |

*Film cover adapted from a Lagos photograph by Tunde Olowookere. All three photographs are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).*

These photographs illustrate a problem. We can see the surface today, but which road has changed
most since last year? To investigate, we compared the greenness of each highway with the vegetation
alongside it, month by month.

We expected the gap to narrow faster on corridors with recorded maintenance allocations.
**The ranking went the other way.** A contract tells us where money was allocated.
Repeat pavement inspections would tell us whether the roads actually deteriorated.

### The result

| Instrument | Score | 95% interval | What it is |
|---|---:|---|---|
| **Primary — year-on-year change** (pre-specified) | **0.3901** | 0.3196 – 0.4671 | Is this road moving unusually badly against its own history? |
| Secondary — trend slope, ≥ 15 months | 0.4318 | 0.3544 – 0.5137 | Least-squares slope per corridor |
| Reference — raw unadjusted appearance | 0.3133 | 0.2461 – 0.3881 | How the road looks, no correction |

We set a minimum score of **0.60** before testing, with the lower confidence bound above 0.50.
The primary score was **0.3901**. In about 39% of comparisons, the indicator ranked the corridor
with a recorded allocation as more degraded. The comparison covered 66 corridors with a matching
record and 578 without one, matched by road class and length.

![All three ranking scores fell below 0.50. Only the secondary interval included 0.50.](docs/images/report-result.png)

<details>
<summary>Why the first score was discarded</summary>

The first score averaged readings already centred on each corridor’s own mean. That calculation
gave 726 of 850 corridors essentially the same score. Its apparent ranking reflected data coverage.
The validation code now checks that scores vary before comparing corridors.

</details>

## Where did the greenness gap change?

The map compares each corridor with itself in the same month a year earlier. Purple marks a
narrowing gap, blue a widening gap and grey little change. A grey road could have been in poor
condition throughout the study.

<p align="center">
  <a href="https://batestguy.github.io/roadsense-nigeria/publish/#map"><img src="docs/images/report-map.png" width="620" alt="Nigeria’s highway network. The gap narrowed on 69 corridors, widened on 347 and changed little on 434."></a>
</p>

<details>
<summary>Explore the seasonal pattern, the first score and the sources of variation</summary>

### Why compare the same month across years?

![The national greenness gap fell 38.3% from September to December 2024 and rose again the following year.](docs/images/report-seasonal.png)

### Why did the first score fail?

![726 of 850 corridors had essentially the same score, leaving little basis for ranking them.](docs/images/report-first-score.png)

### How much did location matter?

![Differences between corridors explained 81.2% of the variation after accounting for month.](docs/images/report-variance.png)

</details>

[Explore all five figures and their data tables in the report](https://batestguy.github.io/roadsense-nigeria/publish/).

## System architecture

RoadSense groups GRID3 road segments into named corridors and samples Sentinel-2 imagery along
each route. Procurement records enter at validation, after the monthly measurements are built.

<p align="center">
  <a href="docs/publish/img/architecture.svg"><img src="docs/publish/img/architecture.svg" width="520" alt="RoadSense maps highways, samples satellite images, checks the monthly dataset, tests the indicator and publishes the data and report."></a>
</p>

---

## Reuse the data

The [public dataset](https://huggingface.co/datasets/JBZABC/roadsense-nigeria) includes the following files.
Use the corridor identifier and month to join monthly observations. Aggregate imagery across tiles
before joining it to a monthly table.

| File | Rows | Contents |
|---|---:|---|
| `corridors.csv` | 850 | Road names, classes, lengths and procurement matches |
| `imagery_r10.parquet` | 69,212 | Satellite observations by corridor, tile and month |
| `condition.parquet` | 18,700 | Roadside vegetation contrast and adjusted values |
| `weather.parquet` | 18,700 | Monthly rainfall and temperature |
| `weather_daily_features.parquet` | 18,700 | Rolling rainfall totals and dry spells |

The tables retain missing observations. Of the satellite readings, 378 lack a usable contrast.
After aggregation, 183 corridor-months lack a reading. A blank does not mean zero change.

**What would justify another study?** Repeat inspections of the same stretches of pavement
would allow a direct test against measured damage. The current map alone cannot establish
road condition, maintenance effectiveness or repair priorities.

## Verify the project

Open [the saved report](docs/publish/index.html) locally in a browser after cloning the repository.
The page and its images work offline. To check the code, use Python 3.12 or 3.13 from the repository root.

```bash
python -m pip install -e ".[dev,geo]"
python -m pytest tests -q
python -m ruff check src tests scripts
```

The tests use local fixtures. Rebuilding the report also requires generated files under `data/`
that are excluded from Git. See the [reproduction notes](docs/handoff.md#how-to-run-it) for the
collection and validation steps. The monthly publishing schedule has ended. Manual rebuilds remain available.

| For more detail | Start here |
|---|---|
| Measurement, matching and uncertainty | [Methods and results](docs/paper.md) |
| Data quality and validation decisions | [Findings register](docs/findings.md) |
| Completed work and retired plans | [Final project status](docs/phases.md) |
| Implementation and checks | [Python package](src/roadsense/) · [Scripts](scripts/) · [Tests](tests/) |

## Licences

The [code is MIT licensed](LICENSE). Consult the [data terms](DATA_LICENSE.md) before reuse,
especially the non-commercial restriction on weather data. The [preprint](https://doi.org/10.5281/zenodo.24081356)
is available under CC BY 4.0.
