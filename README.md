# Project Overview: Playing‑style clustering in European football

This project uses club‑season performance data to uncover distinct **playing‑style archetypes** across European football. The analysis is designed to cluster teams by **how** they play (tempo, directness, pressing, territory)rather than from **how well** they perform (points, wins, goal difference).

## Data sources (the original two datasets)
- **Performance Data on Football Teams (2009–2022)** — *Kaggle*. Season‑by‑season team statistics covering results and box‑score style metrics.  
- **Extended Football Stats for European Leagues (xG data)** — *Kaggle / Understat‑derived*. Advanced measures including expected goals and shot profiles.

These are merged on team/season to combine multiple different fields into one dataset.

---

## Workflow and Sections

### 1) Load Data
- Ingest the two datasets, standardise team and season keys, align coverage etc.
- Clean and harmonise: handle missing values, normalise column names/units, and remove any obvious irrelavant features.

### 2) Feature Selection — **style, not quality**
- **Aim:** engineer inputs that describe behavioural choices rather than squad strength or outcomes.  
- **Avoid:** outcome/quality indicators (points, wins, xGD) and features tightly coupled to overall quality.  
- **Keep/create:** per‑possession and per‑90 **process** features, for example:  
  - **Tempo & directness:** passes per possession, long‑ball share, speed to goal, sequence length.  
  - **Territory & progression:** final‑third entries per possession, carry vs pass progression mix, field tilt.  
  - **Pressing & defence:** defensive actions in the attacking third, pressures per opposition pass, high‑regain share.  
  - **Shot profile (xG context):** shots after high turnovers, set‑piece reliance, average shot distance.  
- Reduce redundancy via correlation checks; standardise features to comparable scales.

### 3) Model Building
- Scale features (e.g., StandardScaler) and apply **unsupervised clustering** (e.g., K‑means across candidate K).  
- Diagnostics (e.g., silhouette scores and centroid inspection) indicate the data naturally groups into **2–3 stable playing‑style clusters** rather than many finely split types.

### 4) Evaluation & Interpretation
- Profile each cluster with summary plots/tables and ranked feature contributions to make the archetypes human‑readable.  
- Typical patterns observed:  
  - **Possession‑dominant / positional:** high passes per possession, lower directness, strong territorial control.  
  - **Direct / transition‑oriented:** higher long‑ball share, quicker speed to goal, more shots from fast attacks.  
  - (Often) a **press‑heavy hybrid:** elevated high regains/pressures, shorter sequences, more turnovers created high up.  
- The modelling consistently **leans towards 2–3 distinct playing styles** rather than a quality‑driven continuum.

---

## Key challenge: Encode style without smuggling in quality
The crux is to **describe behaviour**, not quality. That means favouring rates, shares and location/context splits that reflect choices (build‑up vs direct, press intensity, progression method), and excluding or down‑weighting variables that simply mirror success (points, goal difference, raw xGD).

---

## Using the Results: Match players to playing styles
Although the clustering runs at team‑season level, running a similar, improved model could be useful for **recruitment and role fit**:
1. Derive **style vectors** from cluster centroids (the fingerprint of each archetype).  
2. Aggregate each **player’s features** into the same space (prefer per‑possession rates and role‑relevant subsets).  
3. Compute **similarities/distances** between a player’s vector and the style centroids to quantify fit.  
4. **Rank players by fit** for a target style, or identify those who enable a shift (e.g., towards a press‑heavy approach).  
5. Use **scenario testing** to see how replacing a player moves a team’s style vector towards a desired archetype.

---

## Next Steps

- **Model improvements:** Look into additional models such as using soft clustering (GMM/HDBSCAN) for probabilistic style clustering.
- **Improved Stats:** Explore other data sources covering more extensive granular details into progression, pressing, build‑up, shot‑creation etc. features, as well as data for additional seasons.
- **Game‑state & context:** Investigate whether it is possible to gets stats based on different contexts such as how a team plays when they are drawing vs. winning etc. 