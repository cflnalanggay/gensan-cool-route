[README.md](https://github.com/user-attachments/files/35740711/README.md)
# Lilim (Shade) Route Finder


https://github.com/user-attachments/assets/f36021c3-785b-475b-9447-da38bc49cb3f


Heat-aware walking and running routes for **General Santos City**, by hour of day.

Pick an origin and a destination on the map, an hour (05:00–18:00), and a traveler profile. Lilim:

1. reads the hour's heat index and the traveler's profile and **infers how much heat should matter** (rule base, stage 1),
2. finds a **cool route** with our own A\* and a **shortest-route baseline** with our own Dijkstra,
3. compares the two routes and **infers advice** (take the cool route or the shortest one) from competing rules, with an explanation.

> **What is measured and what is modelled.** Landsat 8/9 land surface temperature (LST) is a snapshot at about 10:30. It shows *which streets* are hotter. How the area warms and cools through the day comes from ERA5-Land hourly reanalysis. How street-to-street contrasts change with the sun is an *assumption*. LST is a surface temperature, not perceived heat.

---

## Quick start (no login, no internet)

The repository includes the prepared data, so you do **not** need Google Earth Engine.

### Google Colab
1. Open `gensan_cool_route_v4.ipynb` in Colab (*File → Open notebook → GitHub*, enter `cflnalanggay` and pick this repo).
2. Choose *Runtime → Run all*.
3. When the load cell asks for the data file, upload `data/gensan_cache.json` from this repo.

### Jupyter / VS Code on your computer
```bash
git clone https://github.com/cflnalanggay/gensan-cool-route.git
cd gensan-cool-route
pip install -r requirements.txt
jupyter notebook gensan_cool_route_v4.ipynb
```
Then run all cells. The notebook finds `data/gensan_cache.json` on its own.

Keep `DATA_MODE = "cache"` in the configuration cell. Seeds are fixed (`SEED = 42`), so the evaluation tables are identical on every run.

---

## Repository layout

```
gensan-cool-route/
├── gensan_cool_route_v4.ipynb   # all code: search, thermal model, rules, planner, map, evaluation
├── data/
│   └── gensan_cache.json        # prepared street graph + temperatures + hourly climate
├── requirements.txt
└── README.md
```

## Data modes

Set `DATA_MODE` in the configuration cell:

| Mode | What it does | Needs |
|---|---|---|
| `"cache"` (default) | Loads everything from `data/gensan_cache.json` | Nothing extra |
| `"earthengine"` | Rebuilds the cache from OpenStreetMap, Landsat and ERA5-Land | Earth Engine account, `osmnx`, `earthengine-api` |
| `"synthetic"` | Uses a made-up city to smoke-test the code offline | Nothing. **Never report its numbers.** |

**Warning:** `"earthengine"` mode overwrites `data/gensan_cache.json`.

## Data sources

| Data | Source | Used for |
|---|---|---|
| Walking street network | OpenStreetMap (via osmnx) | Graph nodes (intersections) and edges (street segments) |
| Land surface temperature, NDVI | Landsat 8/9 Collection 2 Level-2, low-cloud median 2023–2025 | Which streets are hotter or greener at about 10:30 |
| Hourly skin temperature, air temperature, dew point | ERA5-Land hourly reanalysis | How the whole area warms and cools through the day; heat index |

Study area: about 6.1 km × 7.2 km, bounding box `(125.145, 6.085) – (125.200, 6.150)` (west, south, east, north), reaching the Sarangani Bay coast.

### Cache file format
```json
{
  "meta":     { "bbox": [...], ... },
  "nodes":    [[node_id, lat, lon], ...],
  "edges":    [{ "u": id, "v": id, "length": m, "lst": degC, "ndvi": 0-1, "coords": [[lat, lon], ...] }, ...],
  "climate":  { "source": "...", "hours": { "5": { "skin": degC, "t2m": degC, "td": degC }, ... } },
  "lst_grid": { "north": ..., "west": ..., "step": ..., "rows": [[...]] }
}
```
`lst_grid` is a coarse (about 100 m) Landsat grid used for the satellite layer on the map.

---

## How it works

### 1. Search: our own A\* and Dijkstra
- **Problem [N, A, S, GD]:** N = intersections, A = walk one street segment, S = start intersection, GD = destination intersection.
- **Cost of a segment:** `length × (1 + alpha × heat)`, where `heat` is 0 on the area's cooler streets and about 1 on its hotter ones, modelled for the chosen hour.
- **Heuristics:**
  - `plain`: straight-line distance (admissible).
  - `landmark` (ALT, Goldberg & Harrelson 2005): the larger of straight-line distance and a landmark lower bound from four landmarks.
- Consistency is checked on every edge, and optimality is cross-checked against networkx.
- **Baselines:** Dijkstra (A\* with h = 0) and the plain shortest path (alpha = 0).

### 2. Hour-of-day thermal model
```
T(segment, h) = mean_ref + [skin(h) − skin(10:30)] + (LST(segment) − mean_ref) × gain(h)
```
`gain(h)` is the sun elevation at hour h divided by the sun elevation at 10:30. Street contrasts are assumed to grow and shrink with sunlight. Set `GAIN_MODE = "none"` to keep contrasts constant as a sensitivity check.

### 3. Rule-based advisor (forward chaining)
- **Stage 1:** hour + heat index + traveler profile → heat level → **alpha** for A\*.
- **Stage 2:** facts about the cool and shortest routes (detour, temperature benefit, hot stretches) → **advice**: cool or short.
- Conflicts are settled by safety **vetoes**, then **certainty-factor** combination, then a **compromise** for near ties. Every answer comes with its reasons (`advice.explain()`).

**Traveler profiles:** `runner_easy`, `runner_tempo`, `runner_beginner`, `elderly_walker`, `student_late`, `vendor_loaded`.

### 4. Interactive map
Click an origin, then a destination. Change the hour or traveler and the routes update. *Auto alpha* lets the rule base choose the heat weight; untick it to set alpha yourself. Street colors show the modelled temperature at the selected hour.

### 5. Evaluation
Reproducible with a fixed seed and no internet:
- 12 seeded origin–destination pairs (short, medium and long trips)
- 12 hand-labelled rule cases and 10 edge/failure cases
- an alpha sweep across 14 hours and 6 traveler profiles
- a plausibility check (LST vs NDVI) and a model-sensitivity check

---

## Requirements
- Python 3.10+
- `numpy`, `pandas`, `matplotlib`, `networkx` (library cross-check only)
- `ipyleaflet`, `ipywidgets` (interactive map)
- Rebuilding data only: `osmnx>=2.0`, `earthengine-api`

## Limitations
- No tree shade, arcades or building shadows (30 m pixels, 100 m thermal band).
- No field validation of the temperatures.
- Climatological weather, not a forecast.
- Rule weights are set by hand. Alpha changes in steps at heat-index band edges, so advice can flip between neighbouring hours.
- Traveler profiles are design assumptions, not tested with real people.
- The system knows nothing about safety, traffic, lighting or crime. A "cool" detour may pass through an unsafe street.

## Team
- Chamierose Faith L. Nalanggay
- Kate M. Caro

BS Data Science, University of the Philippines Mindanao, 1st Semester 2026–2027
