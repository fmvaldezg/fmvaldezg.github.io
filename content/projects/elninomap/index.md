---
title: "El Niño 2026: mapping priorities for OSM Ecuador"
date: 2026-12-15
summary: "A weekly pipeline that ranks Ecuadorian parroquias by El Niño impact and OpenStreetMap data gaps, and produces mapping areas and briefs in Spanish for the OSM Ecuador community."
tags: ["OpenStreetMap", "Disaster risk", "Open data", "Ecuador", "El Niño", "Python"]
cover:
    image: "/projects/elninomap/el-nino-mapa-nacional.png"
    alt: "National map of candidate parroquias for OpenStreetMap mapping in Ecuador"
    relative: false
---

![National overview: 34 candidate parroquias colored by list, with totals for the 14 December 2026 cut](/projects/elninomap/el-nino-mapa-nacional.png)
*The public map: 34 candidate parroquias and 133,710 buildings left to map, updated every Monday.* <!-- Add the public map link here. -->

I built a weekly pipeline on open data that tells Ecuador's OpenStreetMap community where to map next during the 2026 El Niño season: it ranks parroquias by recent disaster impact and by how much is still missing from OSM, then produces ready-to-use mapping areas and briefs in Spanish. The 14 December 2026 run flagged 34 candidate parroquias, 14 of them high priority.

## The problem

When floods and landslides hit, responders need building and road data, and in much of rural coastal Ecuador that data is incomplete in OpenStreetMap. Humanitarian mapping campaigns, like the ones HOT runs after floods, can close the gap in days, but only if volunteers map the right places.

Choosing those places is usually ad hoc. Official event reports from Ecuador's risk agency (SNGR), press coverage and existing mapping projects live in separate systems, and nobody checks them together every week. The question I set out to answer: **which parroquias have both recent El Niño impact and a large OSM data gap, and are not already covered by a mapping project?**

## Data

Everything is open or public, and the full text of news articles is never stored or published.

| Source | What it contributes |
| --- | --- |
| SNGR event reports | Located events with people, housing, infrastructure and road impacts |
| Press coverage | Local events missed by official reports (2,201 local events; 255 name a parroquia) |
| HDX administrative boundaries | Parroquia polygons, matched to Ecuador's official DPA codes |
| Overture Maps buildings | 8.6 million buildings nationwide, about 20% of them from OSM, as the baseline of what exists |
| OpenStreetMap (Geofabrik extract) | Current buildings, roads, waterways, schools and health facilities |
| HOT Tasking Manager API | 152 Ecuador projects, to avoid duplicating recent campaigns |
| IGM orthophoto services | Which areas have recent official imagery to map from |

## Method

The parroquia is the unit of analysis, and the pipeline runs in four steps every week.

1. **Impact.** Events are placed in parroquias by coordinates, or by name when a point falls more than 20 km from its stated cantón. SNGR and press figures are combined by taking the maximum, never the sum, and a missing value is not treated as zero. Each impact component (events, weeks affected, people, housing, infrastructure, road km) is converted to a percentile rank and combined into a 0–100 index. Two time windows are computed: a reactive window (last 21 days) and the whole season since 1 September 2026.
2. **OSM gap.** Within 1 km of reported events, the pipeline compares Overture buildings with OSM buildings and checks road coverage, giving a 0–100 gap score (buildings weighted 0.7, roads 0.3).
3. **Prioritization.** Priority = impact × gap / 100. Two lists come out: a **reactive** list (impact ≥ 60, gap ≥ 50) for areas hit now, and a **preparedness** list (season impact ≥ 75, gap ≥ 50, at least 4 weeks affected). Areas already at least 50% mapped in a recent Tasking Manager project are dropped, and areas with more than 15,000 missing buildings are flagged as too large for a community campaign.
4. **Mapping areas and briefs.** For each candidate, the pipeline draws a mapping area and writes a one-page brief in Spanish: impact summary, buildings left to map, existing projects, and which IGM orthophotos cover it.

![Brief for Pedro Carbo, Guayas: proposed mapping area, buildings left to map per 1 km cell, and SNGR events](/projects/elninomap/el-nino-ficha-pedro-carbo.png)
*A brief (ficha) for Pedro Carbo, Guayas: buildings left to map per 1 km cell inside the proposed and priority areas, with SNGR events from the last 21 days and earlier.*

A GitHub Actions workflow runs the whole chain weekly, commits the results, and opens an issue listing new candidates and those that dropped off. **A person decides whether to launch a campaign;** the pipeline never creates Tasking Manager projects on its own. Thresholds were calibrated with the results in front of me, and the code has automated tests.

## Results: the 14 December 2026 run

The run took 25 minutes and produced 34 candidate parroquias (20 on the reactive list and 28 on the preparedness list, with overlap), of which 14 are high-priority mapping areas, each with its own brief. Recent official imagery is available for 30 of the 34 areas.

Compared with the 12 December run, five parroquias entered the list and six left it:

| Parroquia (cantón, province) | List | Buildings left to map | IGM orthophoto |
| --- | --- | --- | --- |
| El Salitre (Salitre, Guayas) | Preparedness | 5,889 | 2026, 100% coverage |
| Atuntaqui (Antonio Ante, Imbabura) | Reactive | 5,594 | 2020, 95% |
| Colimes (Colimes, Guayas) | Reactive and preparedness | 3,441 | 2025, 100% |
| Puerto López (Puerto López, Manabí) | Reactive | 3,323 | None |
| Chanduy (Santa Elena, Santa Elena) | Preparedness | 3,032 | 2019, 100% |

The run also checked 731 layers across 27 IGM imagery services and found 8 that touch candidate areas but fail to load on the IGM geoportal. Those are reported separately, which is useful feedback for the data provider.

![Detail panel for Pedro Carbo with scores, buildings to map, nearby Tasking Manager projects and an IGM orthophoto overlay](/projects/elninomap/el-nino-panel-pedro-carbo.png)
*Each area's panel gives organizers the numbers, nearby Tasking Manager projects, downloadable GeoJSON areas and an IGM orthophoto overlay.*

## Use and next steps

The briefs are written for the OpenStreetMap Ecuador community, which decides whether and when to open a campaign. Each brief gives what a campaign organizer needs in one page: where, why now, how much work, and what imagery to use.

Status: conversations with OSM Ecuador began in December 2026, and the first briefs have not yet been shared.

Next steps:

- Share the weekly list with OSM Ecuador and HOT's Latin America and Caribbean hub during the El Niño season.
- Add a public map of the candidate areas.
- Measure the effect: buildings added in each area after a brief was shared.
- Adapt the method to other hazards and countries; the only Ecuador-specific inputs are SNGR reports and IGM imagery.

## Skills and tools

- **Disaster-risk judgment:** choosing what counts as impact, how to combine official and press data, and when a place is too big for volunteers.
- **Geospatial data engineering:** Python, GeoPandas, DuckDB and osmium on national-scale open data (Overture, OSM, HDX), plus the HOT Tasking Manager API and OGC imagery services.
- **Reproducible, automated work:** a tested pipeline with versioned configuration, run weekly by GitHub Actions.
- **Community orientation:** outputs in Spanish, designed for volunteer organizers, with a person deciding every campaign.
