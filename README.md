# Intelligent University Timetable Scheduling (CCP) - GA vs SA

## Setup
```
pip install -r requirements.txt
```
## Run the web GUI
```
python app.py            # http://localhost:5000   (PORT=8000 python app.py to change the port)
```
1. **Load data** - sample dataset, generate a 50/100/150 % dataset, or upload your own CSVs (validated and repaired, see *Data checks* tab).
2. **Build a timetable** - choose SA or GA, evaluation budget, seed; weights are editable.
3. **Re-schedule** - mark a teacher unavailable or a room closed (whole week, a day, or cells like `Tue:0-2`); *Repair timetable* moves as few sessions as possible. *Undo* restores.
Tabs: timetable grid per section / teacher / room (CSV export), quality (hard rules H1-H10, soft penalties S1-S10), convergence, "Why not here?" explanations.

## Reproduce the experiments (about 40 minutes on one core)
```
python -m timetabling.datagen data/base 1.0                 # optional: dataset already included
python -m timetabling.experiments run 200                   # repeat until it prints "0 pending" (resumable)
python -m timetabling.experiments resched                   # re-scheduling study
python -m timetabling.experiments analyze                   # results/summary.json + results/figs/*.png
python -m tests.test_basic                                  # sanity tests
```
## Layout
`timetabling/config.py` slot grid + weights - `datagen.py` dataset generator - `loader.py` validation - `model.py` encoding, domains, vectorised cost, independent validator, greedy constructor, repair - `ga.py`, `sa.py` solvers (own implementations, no solver library) - `reschedule.py` minimal-change repair and explanations - `experiments.py`, `analysis.py` - `app.py` + `static/index.html` GUI.
