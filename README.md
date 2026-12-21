# Visualizing Global Earthquake Activity (1965–2016)

**Video presentation:** https://youtu.be/M7dZS_Nne4Y
**Observable notebook (animation):** https://observablehq.com/d/edba6dd68e22c186

**Team:** Albert Bagdasarov

## Insight

Earthquakes cluster in time as well as in space: giant earthquakes such as Sumatra (December 2004), Chile (February 2010) and Japan (March 2011) set off bursts of hundreds of aftershocks within weeks, which spread along the fault and then fade. Static charts show either *where* or *when* these bursts happened; the animation shows both at once.

## Project overview

This project explores about 23,000 significant earthquakes (magnitude 5.5 and above) recorded worldwide between 1965 and 2016. It has two parts:

1. **Static charts (Altair):** where earthquakes happen, how big and deep they are, which countries have the most, and how activity changes over time. These are a genuine best effort to show the insight without animation.
2. **Animated visualization (D3 in Observable):** a world map divided into hexagons, where each hexagon has a 3D column that grows with every earthquake in that area and turns red while the area is active. New earthquakes flash and fade, giant ones (M8.3+) are labelled, and a bar race ranks countries by earthquakes so far.

### Animation features

- Week-by-week playback with linear transitions
- Play/pause button and speed control (Slow, Normal, Fast)
- Timeline scrubber: click or drag the monthly-count chart to jump to any date
- Hover tooltip for each area: earthquakes so far, in the last 60 days, and the biggest so far
- Key functions keep object constancy: columns keyed by hexagon, circles by earthquake ID, bars by country

## Data

- **Source:** [Significant Earthquakes, 1965–2016](https://www.kaggle.com/datasets/usgs/earthquake-database) on Kaggle, originally from the U.S. Geological Survey (USGS) National Earthquake Information Center
- **License:** CC0 (public domain)
- **Size:** 23,412 rows, 21 columns (raw)

### Preparation steps

1. Fixed three rows whose dates were stored in a different (ISO) format
2. Kept only earthquakes (removed nuclear explosions, explosions and rock bursts)
3. Dropped measurement-quality columns that were mostly empty
4. Added depth class (shallow < 70 km, intermediate 70–300 km, deep > 300 km), magnitude group, and the country and continent each earthquake is in or nearest to (using Natural Earth country boundaries)
5. Exported a slim CSV for Observable

## Repository structure

```
├── README.md
├── data/
│   └── earthquakes_clean.csv      # processed data used by both visualizations
├── altair/
│   └── earthquakes_altair.ipynb   # data preparation and static Altair charts
└── observable/
    └── earthquakes_animation.html # exported Observable notebook
```

## How to reproduce

1. Download `database.csv` from the Kaggle link above.
2. Open the notebook in `altair/` and run all cells. It cleans the data, builds the Altair charts and writes `earthquakes_clean.csv`.
   Requirements: `pandas`, `numpy`, `altair`, `geopandas`.
3. Open the Observable notebook link above, or attach `earthquakes_clean.csv` to a copy of it, to run the animation.

## Limitations

- Transitions between weekly steps invent in-between positions; the underlying data is per event.
- Earthquakes at sea are assigned to the nearest country, so country totals include offshore events.
- The Mercator projection makes regions far from the equator look larger than they are.
- Magnitudes come from several measurement methods (mostly moment magnitude), so they are not perfectly comparable.

## References

- USGS / Kaggle: Significant Earthquakes, 1965–2016
- Mike Bostock, *Spike map*, D3 gallery on Observable
- Course lectures 18–19: object constancy, bar chart race, animated maps
- Natural Earth (country boundaries), world-atlas (map outlines)
