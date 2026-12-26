<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/momentum-dark.svg"><img src="https://raw.githubusercontent.com/MOHAMMED-GHANIM-SIDDIQUI/MOHAMMED-GHANIM-SIDDIQUI/main/assets/momentum-light.svg" width="100%" alt="Momentum Planner. A daily planner designed for people with ADHD."></picture>

# Momentum Planner

A daily planner for people with ADHD, built with Streamlit. It limits each day to a small number of priorities, tracks energy and focus time, and makes it easy to move unfinished tasks.

**[Open the app](https://momentum-adhd-planner-miss-u.streamlit.app/)** &nbsp; [![Tests](https://github.com/MOHAMMED-GHANIM-SIDDIQUI/momentum-adhd-planner/actions/workflows/ci.yml/badge.svg)](https://github.com/MOHAMMED-GHANIM-SIDDIQUI/momentum-adhd-planner/actions/workflows/ci.yml)

## Features

- **Daily plan** with three priority tasks, time blocks and a warning when too much is planned
- **Tasks** with priority, category, subtasks, recurrence, snooze and filters
- **Focus sessions** with a log of focus time
- **Brain dump** for quick notes that can be converted to tasks later
- **Habits, mood and energy** check-ins
- **Weekly view** for spreading and rescheduling work
- **Insights** on completed, postponed and overloaded days
- **Backup** as a JSON file that can be exported and imported

## How it works

```mermaid
flowchart LR
    User["User"] --> UI["Streamlit UI<br/>streamlit_app.py"]
    UI --> Services["Service Layer<br/>services.py"]
    Services --> Productivity["Productivity Engine<br/>productivity.py"]
    Services --> Models["Data Models<br/>models.py"]
    Services --> Storage["Storage Layer<br/>storage.py"]
    Storage --> State["Local JSON State<br/>data/momentum_state.json"]
    Tests["Functional QA Suite"] --> Services
    Tests --> Productivity
```

## Setup

```bash
git clone https://github.com/MOHAMMED-GHANIM-SIDDIQUI/momentum-adhd-planner.git
cd momentum-adhd-planner
pip install -r requirements.txt
streamlit run streamlit_app.py
```

To run the tests, use `python run_tests.py`.

## Project structure

```text
momentum-adhd-planner/
|
|-- README.md
|-- streamlit_app.py
|-- requirements.txt
|-- run_tests.py
|-- QA_REPORT.md
|-- FEATURES.md
|-- SETUP_GUIDE.md
|
|-- momentum_streamlit/
|   |-- __init__.py
|   |-- models.py
|   |-- productivity.py
|   |-- services.py
|   |-- storage.py
|
|-- tests/
|   |-- test_productivity.py
|   |-- test_services.py
|
|-- .streamlit/
|   |-- config.toml
|
|-- .github/
|   |-- workflows/
|       |-- ci.yml
|
|-- data/
|   |-- .gitkeep
|
|-- src/
|   |-- app/
|   |-- components/
|   |-- lib/
|   |-- store/
|
|-- public/
    |-- icon.svg
    |-- manifest.webmanifest
    |-- sw.js
```

The `src` and `public` folders contain the original Next.js version, which is kept for reference.

## Notes

- Data is stored in a local JSON file. On a hosted version it may be reset, so export a backup regularly.
- The planner is a productivity tool and does not provide medical advice.
