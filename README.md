# 🏀 NBA Player Statistics Dashboard (2022–2023 Season)

A data-driven Power BI dashboard analyzing player performance, positional trends, and efficiency across the 2022–2023 NBA season.

This project transforms raw NBA player statistics into actionable insights using **Power BI, Power Query, and DAX**, focusing on scoring distribution, playmaking, efficiency, and positional impact.

![Dashboard Page 1](https://github.com/iyanusol/NBA-Player-Statistics--2022-2023-Season/blob/main/NBA%20Player%20Statistics-2022-2023%20Season-Project/images/dashboard_1.png)
---

## 📂 Data Source

The dataset contains per-player statistics from the **2022–2023 NBA regular season**, including:
- Points, assists, rebounds, blocks
- Shooting metrics (FG%, free throws, three-pointers)
- Games played and minutes
- Player position, age, and team

**Source format:** CSV  
**Grain:** One row per player for the season

---

## 🧹 Data Cleaning & Preparation (Power Query)

Data preparation was handled in **Power Query** to ensure consistency and analytical accuracy.

### Key Cleaning Steps:
- Promoted headers and standardized column names
- Converted data types (numeric, percentage, whole numbers)
- Removed unused or duplicate columns
- Handled missing and invalid values (nulls, NaNs)
- Created derived columns (e.g., bins for point distributions)
- Validated relationships across metrics

This step ensured all visuals and DAX measures were built on a clean, reliable dataset.

---

## 📐 DAX Measures & Modeling

Custom **DAX measures** were created to support KPI cards and visuals:

### Examples:
- Average Points Per Game  
- Average Rebounds Per Game  
- Average Assists Per Game  
- Field Goal Percentage  
- Total Players  
- Games Played & Shot Counts  

### DAX Measures (Snapshots):

![DAX Measures 1](https://github.com/iyanusol/NBA-Player-Statistics--2022-2023-Season/blob/main/NBA%20Player%20Statistics-2022-2023%20Season-Project/images/DAX_measures_1.png)
![DAX Measures 2](https://github.com/iyanusol/NBA-Player-Statistics--2022-2023-Season/blob/main/NBA%20Player%20Statistics-2022-2023%20Season-Project/images/DAX_measures_2.png)
![DAX Measures 3](https://github.com/iyanusol/NBA-Player-Statistics--2022-2023-Season/blob/main/NBA%20Player%20Statistics-2022-2023%20Season-Project/images/DAX_measures_3.png)
![DAX Measures 4](https://github.com/iyanusol/NBA-Player-Statistics--2022-2023-Season/blob/main/NBA%20Player%20Statistics-2022-2023%20Season-Project/images/DAX_measures_4.png)

---

## 📊 Dashboard Design & Highlights

The dashboard is split into **two analytical pages**, each answering a different business question.

---

## 📄 Page 1 — Scoring, Playmaking & Position Analysis

**Purpose:** Understand how scoring and playmaking vary by player role and position.

### Visuals Included:
- **Points Distribution (Histogram):**  
  Shows most players cluster around low scoring, with a long right tail of elite scorers.
- **Points vs Assists (Scatter Plot):**  
  Separates primary scorers from playmakers and highlights positional tendencies.
- **Average Points by Position (Bar Chart):**  
  Guards lead scoring, while bigs contribute fewer points.
- **Player Distribution by Position (Donut Chart):**  
  Shows roster balance across positions.
- **Age Distribution (Treemap):**  
  Highlights age concentration across the league.

### Page 1 Snapshot:
![Dashboard Page 1](https://github.com/iyanusol/NBA-Player-Statistics--2022-2023-Season/blob/main/NBA%20Player%20Statistics-2022-2023%20Season-Project/images/dashboard_1.png)

---

## 📄 Page 2 — Efficiency, Defense & Shot Selection

**Purpose:** Analyze efficiency and defensive impact beyond raw scoring.

### Visuals Included:
- **Field Goal Percentage (Gauge):**  
  Highlights overall shooting efficiency across the league.
- **Rebounds vs Blocks by Position (Scatter):**  
  Identifies defensive anchors and clear PF/C clustering.
- **Top Scorers (Bar Chart):**  
  Compares elite players by average points.
- **Shot & Foul Breakdown (Decomposition Tree):**  
  Explores how games played, shot types, and fouls influence output.

### Page 2 Snapshot:
![Dashboard Page 2](https://github.com/iyanusol/NBA-Player-Statistics--2022-2023-Season/blob/main/NBA%20Player%20Statistics-2022-2023%20Season-Project/images/dashboard_2.png)

---

## 🔍 Key Insights

- Scoring is **highly skewed** — a small group of players drives offensive output.
- Guards dominate **points and assists**, reinforcing modern NBA playmaking trends.
- Big men contribute fewer points but anchor **rebounds and blocks**.
- Most players shoot **under 50% FG**, making efficiency a stronger differentiator than volume.
- Defensive value clusters clearly by position rather than individual scoring.

---

## 🚀 Opportunities for Future Improvement

With additional data, this analysis could be expanded by:
- Adding **game-level data** to analyze consistency and trends
- Introducing **advanced metrics** (PER, TS%, usage rate)
- Comparing **season-over-season performance**
- Including **team success metrics** (wins, net rating)
- Building player similarity or clustering models
- Adding playoff vs regular season comparisons

---

## 🛠 Tools Used

- **Power BI**
- **Power Query**
- **DAX**
- **GitHub (version control & documentation)**

---

## 📌 Conclusion

This project demonstrates a full analytics workflow — from raw data ingestion to insight-driven storytelling — showcasing how NBA performance varies by role, efficiency, and position across the 2022–2023 season.
