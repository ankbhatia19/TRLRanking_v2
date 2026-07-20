## Project Structure

```text
.
├── db/                 # SQLite databases (one per season)
├── results/            # Generated CSVs and outputs
├── requirements.txt
├── README.md
└── Ranking_v2.ipynb    # Main notebook
```

---

## Requirements

* Python 3.10 or newer
* SQLite databases containing the expected schema
* Jupyter Notebook (recommended)

---

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Create a virtual environment

#### Windows

```powershell
python -m venv .venv
```

Activate it:

```powershell
.venv\Scripts\activate
```

#### macOS / Linux

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

### 3. Install the required packages

```bash
pip install -r requirements.txt
```

---

## Running the Project

Start Jupyter Notebook:

```bash
jupyter notebook
```

or

```bash
jupyter lab
```

Open `Ranking_v2.ipynb` and execute the cells in order.

---

## Input Data

Place each season's SQLite database inside the `db/` directory.

Each database should contain the following tables:

* `players`
* `stats`
* `matches`
* `teams`
* `stats_raw`

Only matches with a valid `ballchasing_id` are included in the analysis.

---

## WAR Methodology

For each season:

1. Load all player statistics.
2. Remove matches without a Ballchasing replay.
3. Aggregate every player's statistics into season averages.
4. Exclude players with fewer than 10 games played.
5. Compute z-scores for each statistic.
6. Combine offensive, defensive, and support metrics into a single WAR score.
7. Rank players by WAR.

Current WAR categories include:

### Offensive

* Goals
* Assists
* Shooting efficiency

### Defensive

* Saves
* Shots against
* Goals against

### Support

* Demos inflicted
* Demos taken
* Boost stolen

The weighting system is intentionally modular and can be adjusted as the model evolves.

---

## Output

The notebook generates season leaderboards containing:

* Player ID
* Username
* Games Played
* Aggregated statistics
* WAR score

Additional CSV exports can be added as needed.

---

## Future Improvements

Potential enhancements include:

* Teammate-strength adjustments
* Opponent-strength adjustments
* Possession-based metrics
* Boost efficiency metrics
* Positioning metrics
* Career WAR across multiple seasons
* Interactive visualizations
