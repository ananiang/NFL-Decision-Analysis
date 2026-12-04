# NFL Decision Making: Run/Pass Prediction and 4th-Down Analysis
DS 201 Final Project by Daniel Adefolarin and Gavin Ananian

We predict whether NFL offenses run or pass from the game situation, and we
compare real fourth-down decisions (go, punt, field goal) to a win-probability
model. Data: nflverse play-by-play, 2018-2024 regular seasons, loaded with
`nflreadpy`.

Streamlit app repository: https://github.com/ananiang/NFL-Decision-App
Live app: PASTE_STREAMLIT_URL_HERE

## Repository structure
| Path | Description |
|---|---|
| `01_data_cleaning.ipynb` | Downloads each season, keeps needed columns, builds the run/pass and fourth-down datasets (data cleaning) |
| `02_run_pass_model.ipynb` | Logistic regression (train 2018-2023, test 2024), baseline comparison, coefficients, heatmap data (modeling) |
| `03_fourth_down_model.ipynb` | Gradient-boosting win-probability model, compares coaches' choices to the best option, team summary (modeling) |
| `data/processed/run_pass_plays.csv.gz` | Cleaned run/pass plays |
| `data/processed/fourth_down_plays.csv.gz` | Cleaned fourth-down plays |

## How to reproduce
1. Install packages: `pip install nflreadpy pyarrow scikit-learn pandas polars joblib`
2. Run the notebooks in order (data cleaning, then run/pass model, then fourth-down model).
3. Notebooks 2 and 3 write their outputs to an `app_data/` folder, which are the files used in the app repository.

## Methods in brief
- **Run/pass:** logistic regression using down, distance, field position, score differential, time remaining, timeouts, quarter, and shotgun/no-huddle flags, compared to an "always guess pass" baseline.
- **Fourth down:** a gradient-boosting model estimates win probability added for each option in each situation; we compare the highest-rated option to the coach's actual choice.

## Limitations
Results cover 2018-2024 NFL regular seasons only. The models describe patterns in past decisions and cannot see injuries, matchups, or in-game context.
