# Visualizing Global Earthquake Activity (1965–2016): Report

**Author:** Albert Bagdasarov
**Video:** https://youtu.be/M7dZS_Nne4Y · **Animation:** https://observablehq.com/d/edba6dd68e22c186

---

## 1. Question and Data

### The question
The main goal of this project is to to reveal patterns and insights hidden behind the data of earthquakes records. Many similar visualizations you can access through internet answers where earthquakes happen. I wanted to know whether earthquakes also cluster in time: whether large events trigger bursts of activity, and how those bursts unfold across the map and identify in what part of the world earthquakes are more likely to happen. 

### The data

I used the [Significant Earthquakes, 1965–2016](https://www.kaggle.com/datasets/usgs/earthquake-database) dataset from Kaggle, which comes from the U.S. Geological Survey's National Earthquake Information Center. It is released under CC0 (public domain). The raw file has 23,412 rows and 21 columns. Each row is one seismic event with its date, time, latitude, longitude, depth, magnitude, magnitude type and reporting source. Only events of magnitude 5.5 and above are included.

### Preparation

All preparation is in the Jupyter notebook in `altair/`, written in Python with pandas and GeoPandas:

1. **Fixed dates.** Three rows stored the date as a full ISO timestamp instead of `MM/DD/YYYY` plus a separate time. I parsed them separately so no events were silently dropped.
2. **Kept earthquakes only.** I removed nuclear explosions, other explosions and rock bursts, leaving **[N]** earthquakes.
3. **Dropped mostly empty columns.** The measurement-error and station-count columns were largely missing and not needed.
4. **Added derived columns:**
   - *Depth class:* shallow (< 70 km), intermediate (70–300 km) and deep (> 300 km), the standard seismological classes.
   - *Magnitude group:* below 6, 6–8 (strong) and 8+ (great).
   - *Country and continent:* each earthquake was matched to the Natural Earth country it falls in, or the nearest country if it occurred at sea.
5. **Exported a slim CSV** (`data/earthquakes_clean.csv`) with only the columns the animation needs, so it loads quickly in the browser.

---

## 2. The Insight
Earthquakes are concentrated in a small number of countries, and those countries sit side by side along the same plate boundaries. 
Between 1965 and 2016, Indonesia, Japan and Papua New Guinea recorded 2,996, 1,704 and 1,537 M5.5+ earthquakes, together 26.8% of all earthquakes in the dataset. 
The next two, Tonga (1,501) and Russia.  Where for Russia 88% of incidents happened in the Kamchatka Peninsula and Kuril Islands), which lies on the Pacific Ring of Fire.

---

## 3. Static vs. Animated

Both the static charts and the animation reveal the same insight, and both are useful. The difference is that the static version needs several separate charts to tell the full story, while the animation brings everything together in one place. (Both are shown in the video: https://youtu.be/M7dZS_Nne4Y)

### What the Altair charts show

- **World map of all earthquakes.** Every earthquake as a circle, sized and coloured by magnitude. It clearly shows *where* earthquakes happen: the Pacific Ring of Fire and the band from the Mediterranean through Iran to the Himalayas. But it shows nothing about *when*: 50 years of earthquakes are stacked on top of each other.
- **Top 15 countries (by magnitude and by depth).** Bar charts showing which countries have the most earthquakes (Indonesia, Japan, Papua New Guinea, Tonga, Russia) and how strong and deep they were. They confirm that the top countries all lie along the same plate boundaries.
- **Running total per country.** One line per country, growing over time. Steady slopes are normal activity; sudden steps are bursts after giant earthquakes, such as Indonesia in 2004 and Japan in 2011. This shows *when* the bursts happened, but not *where on the map*.
- **Heatmap of earthquakes per country per year.** Burst years stand out as dark squares. It is compact, but yearly blocks are too coarse to show that a burst lasted only weeks.
- **Month-by-month maps of the Indonesia (Sumatra) region.** Six small maps showing the 2004 burst appearing and fading. This shows *where* and *when* together, but only for one region, and the viewer has to compare six separate pictures.

Each chart answers one part of the question well. To get the full picture, though, the viewer has to look at several charts and connect them in their head.

### What the animation adds

The animation shows all of this in one view:

- **Where:** the map shows the same plate-boundary regions as the static map.
- **How much:** the column on each area grows with every earthquake, so the busiest regions become the tallest.
- **When:** the date, the timeline and the flashing circles show when each earthquake happens.
- **Bursts:** after a giant earthquake, the columns in that area shoot up and turn red within weeks, then calm down. This is easy to notice in motion, even without knowing where to look.
- **Ranking:** the bar race shows countries overtaking each other at the same time as the map shows where their earthquakes came from.

It is also more convenient to explore. The viewer can play, pause, change the speed, drag the timeline to any date, and hover over any area for exact numbers, all without switching between charts.

### Where the static charts are better

The static charts are better for precise comparison. The running-total chart lets you compare countries at any date at a glance, and the heatmap shows all 52 years at once, while in the animation you have to remember what you saw a few seconds earlier. For exact numbers the static charts win; for seeing the whole story in one place, the animation wins.
## 4. Design Decisions

### Encoding

- **Map:** a Mercator projection rotated to centre on the Pacific (150°E), so the Ring of Fire is not split across the left and right edges. It shows 75°N to 65°S, where almost all earthquakes occur.
- **Spatial bins:** the map is divided into hexagons about 14 pixels wide. Each hexagon is a "bin" that collects the earthquakes falling inside it.
- **Column height:** the number of earthquakes in that hexagon *so far*, on a linear scale, so a burst appears as an honest jump in height.
- **Column colour:** tan when quiet, orange to red when the area has had earthquakes in the last 60 days. Red means "active now".
- **Flashing circles:** each new earthquake appears as a circle that starts large and shrinks and fades over 90 days. Colour shows the magnitude group (grey, orange, red), matching the Altair charts.
- **Labels:** earthquakes of M8.3 and above are labelled with magnitude, country and date.
- **Bar race:** the 11 countries with the most earthquakes so far, re-ranked every step.

### Keys (object constancy)

Every animated element is bound to data with a key function, so each mark represents the same item throughout:

- columns are keyed by **hexagon ID**, so each column always belongs to the same area of the map;
- circles are keyed by **earthquake ID**, so each circle shrinks smoothly instead of jumping between events;
- bars are keyed by **country name**, so an overtake animates as two bars swapping places.

### Speed and easing

The animation moves forward **one week per step**. I first considered one year per step, but then an entire aftershock sequence would appear in a single frame, which hides exactly the burst I wanted to show. At the default speed each week takes 60 ms, so the full 52 years play in about 2.7 minutes. I used **linear easing** because time drives the animation, and time should move at a constant rate.

### Interaction

- **Play/pause and speed control (Slow, Normal, Fast):** viewers are never stuck waiting, and can slow down around interesting events.
- **Timeline scrubber:** a bar chart of earthquakes per month sits under the map. Its spikes show where to look, and clicking or dragging jumps straight to that date. This links the "when" overview with the "where" map.
- **Hover tooltip:** for any hexagon it shows the region, the earthquakes so far, those in the last 60 days, and the biggest earthquake so far, so viewers can check exact numbers.

---

## 5. Limitations

- **Invented in-between values.** Transitions animate columns smoothly between weekly steps, but the data consists of discrete events. The smooth growth within a week is not in the data.
- **Missed changes.** At Fast speed, short bursts can pass in under a second. The red colour and the timeline spikes help, but a viewer can still miss events.
- **Country assignment.** Earthquakes at sea are assigned to the nearest country, so "Japan" includes offshore earthquakes.
- **Map distortion.** Mercator makes regions far from the equator, such as Alaska and the Aleutians, look larger than they are. Column heights are not affected because they count events, not area.
- **Mixed magnitude methods.** Most magnitudes are moment magnitudes (Mw), but some use older methods (mb, Ms) that underestimate very large earthquakes, so magnitudes are not perfectly comparable.
- **Hexagon size.** Results depend somewhat on the hexagon size: larger hexagons merge neighbouring regions, smaller ones split a single aftershock zone.

**With more time,** I would add guided "story" stops that pause at each major burst with a short annotation, compare each region's burst with its own long-term average instead of raw counts, and offer an equal-area projection as an option.

---

## 6. References

- USGS National Earthquake Information Center, *Significant Earthquakes, 1965–2016*, via Kaggle: https://www.kaggle.com/datasets/usgs/earthquake-database (CC0)
- Mike Bostock, *Spike map*, D3 gallery on Observable (basis for the spike/column-on-map design)
- Course lectures 18–19: animation vs. static charts, object constancy, bar chart race, animated maps
- Natural Earth, *Admin 0 – Countries*, used for country and continent assignment
- world-atlas (TopoJSON land outlines) and d3-hexbin, used in the Observable notebook
