# Intelligent University Timetable Scheduling (CCP)
## Genetic Algorithm (GA) vs Simulated Annealing (SA)

An intelligent university timetable scheduling system that uses two optimization techniques — Genetic Algorithm (GA) and Simulated Annealing (SA) — to generate, evaluate, and repair university timetables while minimizing scheduling conflicts and constraint violations.

## Features

- **Multiple Dataset Options:** Load the included sample dataset, generate datasets at 50%, 100%, or 150% scale, or upload custom CSV files.
- **Data Validation:** Validate and automatically repair uploaded datasets through the Data Checks tab.
- **Timetable Optimization:** Build timetables using GA or SA with configurable evaluation budgets, random seeds, and adjustable weights.
- **Timetable Visualization:** View schedules by section, teacher, or room.
- **Timetable Export:** Export timetable grids as CSV files.
- **Quality Evaluation:** Evaluate hard constraints (H1–H10) and soft penalties (S1–S10).
- **Convergence Analysis:** Visualize optimization progress and compare algorithm performance.
- **Conflict Explanations:** Use the "Why not here?" feature to understand scheduling decisions.
- **Timetable Rescheduling:** Handle unavailable teachers and closed rooms through minimal-change timetable repair.
- **Undo Support:** Restore the timetable after a rescheduling operation.

## Technologies

- Python
- Flask
- Genetic Algorithm (GA)
- Simulated Annealing (SA)
- HTML, CSS, JavaScript
- CSV-based dataset handling
- Matplotlib for experiment visualizations

## Installation

Clone the repository and navigate to the project directory.

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Run the Web Application

Start the Flask application:

```bash
python app.py
```

Open the application in your browser:

```text
http://localhost:5000
```

To use a different port:

```bash
PORT=8000 python app.py
```

## How to Use

1. **Load Data:** Select the sample dataset, generate a dataset at 50%, 100%, or 150% scale, or upload your own CSV files.
2. **Build a Timetable:** Choose GA or SA, configure the evaluation budget and random seed, and adjust optimization weights.
3. **Evaluate Results:** Examine timetable quality, hard constraint violations, soft penalties, and convergence graphs.
4. **View Schedules:** Explore timetable grids by section, teacher, or room and export them as CSV files.
5. **Reschedule:** Mark a teacher as unavailable or close a room for a whole week, a specific day, or selected time slots.
6. **Repair Timetable:** Run the repair process to move as few sessions as possible while addressing the scheduling changes.
7. **Undo Changes:** Restore the previous timetable when needed.

Supported cell notation example:

```text
Tue:0-2
```

## Reproducing the Experiments

The experiments take approximately 40 minutes on one CPU core, depending on the system and dataset.

### 1. Generate Dataset (Optional)

The base dataset is already included.

```bash
python -m timetabling.datagen data/base 1.0
```

### 2. Run Optimization Experiments

```bash
python -m timetabling.experiments run 200
```

Repeat the command until the output indicates:

```text
0 pending
```

The experiment process is resumable.

### 3. Run Rescheduling Experiments

```bash
python -m timetabling.experiments resched
```

### 4. Analyze Results

```bash
python -m timetabling.experiments analyze
```

Generated outputs include:

- `results/summary.json`
- `results/figs/*.png`

### 5. Run Sanity Tests

```bash
python -m tests.test_basic
```

## Project Structure

```text
.
├── app.py
├── requirements.txt
├── static/
│   └── index.html
├── timetabling/
│   ├── config.py
│   ├── datagen.py
│   ├── loader.py
│   ├── model.py
│   ├── ga.py
│   ├── sa.py
│   ├── reschedule.py
│   ├── experiments.py
│   └── analysis.py
├── tests/
│   └── test_basic.py
├── data/
│   └── base/
└── results/
    ├── summary.json
    └── figs/
```

## Optimization Algorithms

### Genetic Algorithm (GA)

Uses population-based optimization to search for high-quality timetable solutions through evolutionary operations.

### Simulated Annealing (SA)

Uses probabilistic search and an annealing schedule to explore timetable solutions and reduce scheduling penalties.

Both algorithms are implemented independently without relying on an external optimization solver library.

## Evaluation

The system evaluates generated timetables using:

- **Hard Constraints (H1–H10):** Rules that must be satisfied to produce a valid timetable.
- **Soft Constraints (S1–S10):** Preferences used to measure and improve timetable quality.
- **Convergence:** Tracks optimization progress.
- **Rescheduling Performance:** Examines how effectively the system repairs timetables while minimizing changes.

## Academic Project

Developed as a Complex Computing Problem (CCP) project for the evaluation and comparison of intelligent optimization algorithms in university timetable scheduling.

