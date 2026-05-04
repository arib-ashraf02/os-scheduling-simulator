<div align="center">

# 🖥️ Nexus Scheduler
### Predictive ML-Powered CPU Scheduling Simulator

[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**Nexus Scheduler** is a full-stack web application that simulates and compares classic CPU scheduling algorithms — enhanced with a Machine Learning–based predictive scheduler (ML-SJF) that uses Linear Regression to forecast process burst times for smarter, data-driven scheduling decisions.

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [Scheduling Algorithms](#-scheduling-algorithms)
- [ML Prediction Engine](#-ml-prediction-engine)
- [API Reference](#-api-reference)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup-python--fastapi)
  - [Frontend Setup](#frontend-setup-react--vite)
- [How to Use](#-how-to-use)
- [Performance Metrics](#-performance-metrics)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔍 Overview

**Nexus Scheduler** bridges Operating Systems theory and Machine Learning in a practical, visual way. Users can define a set of CPU processes with arrival times and burst sequences, then run all three scheduling algorithms simultaneously to compare their performance through:

- **Interactive Gantt Charts** — visual timelines for each algorithm
- **Performance Metrics Dashboard** — avg. waiting time, turnaround time, CPU utilization, throughput, and idle time
- **ML Prediction Analysis Table** — shows predicted vs. actual burst times, with MAE & MSE error metrics
- **JSON Export** — download full simulation results for offline analysis

This project was built as an **Operating Systems course project** to demonstrate deep understanding of CPU scheduling theory, enhanced with practical ML techniques.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔄 **Multi-Algorithm Simulation** | Run FCFS, SJF, and ML-SJF simultaneously with a single click |
| 📊 **Real-Time Gantt Charts** | Color-coded, interactive Gantt charts per algorithm |
| 🤖 **ML-SJF Algorithm** | Scikit-learn Linear Regression predicts next burst time for smarter scheduling |
| 📈 **Performance Comparison** | Side-by-side metrics comparison across all three algorithms |
| 🎯 **Prediction Error Analysis** | Per-process MAE & MSE error metrics for the ML model |
| 💾 **JSON Export** | Download all simulation results as a structured JSON file |
| ⚡ **FastAPI Backend** | High-performance async REST API with auto-generated Swagger docs |
| 🎨 **Modern UI** | Dark-themed, responsive dashboard with smooth animations |
| 🔔 **Toast Notifications** | Real-time feedback on simulation status and export actions |

---

## 🛠️ Tech Stack

### Backend
| Technology | Version | Purpose |
|---|---|---|
| **Python** | 3.10+ | Core backend language |
| **FastAPI** | Latest | REST API framework |
| **Uvicorn** | Latest | ASGI web server |
| **Pydantic** | v2 | Data validation & serialization |
| **scikit-learn** | Latest | Linear Regression ML model |
| **NumPy** | Latest | Numerical computations |
| **Pandas** | Latest | Data processing support |

### Frontend
| Technology | Version | Purpose |
|---|---|---|
| **React** | 19 | UI component library |
| **Vite** | 8.0 | Lightning-fast build tool |
| **Recharts** | 3.x | Gantt & metrics charts |
| **Axios** | 1.x | HTTP client for API calls |
| **Lucide React** | Latest | Icon library |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND (React + Vite)                  │
│  ┌───────────┐  ┌──────────────┐  ┌───────────────────────────┐ │
│  │ProcessForm│  │GanttChart    │  │AlgorithmComparison        │ │
│  │(Input UI) │  │(Timeline View│  │(Metrics Side-by-Side)     │ │
│  └─────┬─────┘  └──────────────┘  └───────────────────────────┘ │
│        │ axios HTTP POST /simulate                               │
└────────┼────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                     BACKEND (FastAPI + Uvicorn)                  │
│                                                                  │
│   POST /simulate                                                 │
│       │                                                          │
│       ▼                                                          │
│   ┌──────────────────────────────────────────────────────────┐   │
│   │              Simulation Engine (engine.py)               │   │
│   │                                                          │   │
│   │   ┌──────────┐   ┌──────────┐   ┌──────────────────┐    │   │
│   │   │   FCFS   │   │   SJF    │   │     ML-SJF       │    │   │
│   │   │(arrival  │   │(shortest │   │(LinearRegression │    │   │
│   │   │  order)  │   │  burst)  │   │ burst prediction)│    │   │
│   │   └──────────┘   └──────────┘   └────────┬─────────┘    │   │
│   │                                           │              │   │
│   │                               ┌───────────▼──────────┐  │   │
│   │                               │   BurstPredictor     │  │   │
│   │                               │   (predictor.py)     │  │   │
│   │                               │ - moving_average     │  │   │
│   │                               │ - exponential_avg    │  │   │
│   │                               │ - linear_regression  │  │   │
│   │                               └──────────────────────┘  │   │
│   └──────────────────────────────────────────────────────────┘   │
│       │                                                          │
│       ▼                                                          │
│   SimulationResponse: { metrics, gantt_chart, prediction_error } │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📐 Scheduling Algorithms

### 1. FCFS — First Come, First Served
The simplest non-preemptive scheduling algorithm. Processes are executed in the order they arrive in the ready queue.

- **Selection Rule:** Process with the earliest arrival time runs first.
- **Preemptive:** ❌ No
- **Starvation:** ❌ None
- **Best For:** Batch processing where all jobs are equally important.

### 2. SJF — Shortest Job First
A non-preemptive algorithm that always selects the process with the **shortest current burst time** from the ready queue.

- **Selection Rule:** Minimum `current_burst` from ready queue.
- **Preemptive:** ❌ No (Non-preemptive variant)
- **Starvation:** ⚠️ Possible for long processes
- **Best For:** Minimizing average waiting time when burst times are known.

### 3. ML-SJF — Machine Learning Enhanced Shortest Job First *(Novel)*
An enhanced version of SJF that uses **Linear Regression** to **predict** each process's next burst time based on its historical burst pattern — instead of using the actual burst time (which is not known in real systems).

- **Selection Rule:** Minimum **predicted** next burst time from ready queue.
- **Model:** `sklearn.LinearRegression` trained on per-process burst history.
- **Preemptive:** ❌ No
- **Advantage:** Mimics real-world scheduling where future burst times are unknown.
- **Metrics:** Reports MAE (Mean Absolute Error) and MSE (Mean Squared Error) per process.

---

## 🤖 ML Prediction Engine

The `BurstPredictor` class (`backend/app/ml_model/predictor.py`) implements three prediction strategies:

### Linear Regression *(Default — used by ML-SJF)*
```python
# Fits a linear trend line to burst history and extrapolates the next value
X = [1, 2, 3, ..., n]   # burst index
y = [b1, b2, b3, ..., bn]  # actual burst times
model = LinearRegression().fit(X, y)
predicted_next = max(1.0, model.predict([[n+1]])[0])  # clamped to avoid negatives
```

### Moving Average
```python
# Average of the last 'window' (default: 3) burst times
predicted = mean(history[-3:])
```

### Exponential Averaging
```python
# Weighted average giving more importance to recent bursts
predicted = α * actual + (1 - α) * previous_predicted   # α = 0.5
```

**Default initial guess** for processes with no history: `5.0` units.

---

## 📡 API Reference

Base URL: `http://localhost:8000`

### `GET /`
Health check endpoint.

**Response:**
```json
{
  "message": "CPU Scheduler ML Prediction API is running"
}
```

---

### `POST /simulate`
Runs the scheduling simulation for a given algorithm and set of processes.

**Request Body:**
```json
{
  "algorithm": "ML-SJF",
  "processes": [
    {
      "id": "P1",
      "arrival": 0,
      "bursts": [6.0, 4.0, 2.0]
    },
    {
      "id": "P2",
      "arrival": 2,
      "bursts": [8.0, 3.0]
    }
  ]
}
```

| Field | Type | Values | Description |
|---|---|---|---|
| `algorithm` | `string` | `"FCFS"`, `"SJF"`, `"ML-SJF"` | Scheduling algorithm to use |
| `processes[].id` | `string` | any | Unique process identifier |
| `processes[].arrival` | `int` | ≥ 0 | Arrival time of the process |
| `processes[].bursts` | `float[]` | > 0 | List of CPU burst durations |

**Response Body:**
```json
{
  "metrics": {
    "avg_waiting_time": 3.5,
    "avg_turnaround_time": 10.2,
    "cpu_utilization": 85.4,
    "throughput": 0.1667,
    "cpu_idle_time": 2.0,
    "total_execution_time": 24.0
  },
  "gantt_chart": [
    { "process": "P1", "start": 0.0, "end": 6.0 },
    { "process": "P2", "start": 6.0, "end": 14.0 }
  ],
  "prediction_error": {
    "mae": 1.25,
    "mse": 2.34,
    "details": [
      { "process": "P1", "actual": 4.0, "predicted": 5.2, "error": 1.2 }
    ]
  }
}
```

> `prediction_error` is `null` for FCFS and SJF algorithms — only present for `ML-SJF`.

**Interactive API Docs:** Visit `http://localhost:8000/docs` for the auto-generated Swagger UI.

---

## 📁 Project Structure

```
os project/
│
├── 📄 .gitignore                    # Root gitignore (covers both frontend & backend)
├── 📄 README.md                     # This file
│
├── 🐍 backend/
│   ├── requirements.txt             # Python dependencies
│   ├── venv/                        # Virtual environment (git-ignored)
│   └── app/
│       ├── main.py                  # FastAPI app entry point, CORS config, routes
│       ├── schemas/
│       │   └── schemas.py           # Pydantic request/response models
│       ├── simulation/
│       │   └── engine.py            # Core scheduling simulation logic (FCFS, SJF, ML-SJF)
│       └── ml_model/
│           └── predictor.py         # BurstPredictor: Linear Regression, Moving Avg, Exp Avg
│
└── ⚛️ frontend/
    ├── package.json                 # Node.js dependencies & scripts
    ├── vite.config.js               # Vite build configuration
    ├── index.html                   # HTML entry point
    ├── .gitignore                   # Frontend-specific gitignore
    ├── eslint.config.js             # ESLint configuration
    ├── public/
    │   ├── favicon.svg
    │   └── icons.svg
    └── src/
        ├── main.jsx                 # React app bootstrap
        ├── App.jsx                  # Root component
        ├── App.css                  # Global styles
        ├── index.css                # Base CSS (dark theme, design tokens)
        ├── pages/
        │   └── Dashboard.jsx        # Main page: layout, state, simulation trigger
        ├── components/
        │   ├── ProcessForm.jsx      # Process input form (add/remove processes)
        │   ├── GanttChart.jsx       # Recharts-powered Gantt chart visualization
        │   ├── AlgorithmComparison.jsx  # Side-by-side metrics comparison cards
        │   ├── PredictionTable.jsx  # ML prediction details table (MAE/MSE)
        │   └── Toast.jsx            # Notification toast component
        ├── services/
        │   └── api.js               # Axios API client for backend calls
        └── assets/
            └── hero.png
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

| Tool | Version | Download |
|---|---|---|
| **Python** | 3.10+ | [python.org](https://python.org) |
| **Node.js** | 18+ | [nodejs.org](https://nodejs.org) |
| **npm** | 9+ | (bundled with Node.js) |
| **Git** | Any | [git-scm.com](https://git-scm.com) |

---

### Backend Setup (Python + FastAPI)

Open a terminal and run:

```bash
# 1. Navigate to the backend directory
cd "os project/backend"

# 2. Create a Python virtual environment
python -m venv venv

# 3. Activate the virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# 4. Install all Python dependencies
pip install -r requirements.txt

# 5. Start the FastAPI development server
uvicorn app.main:app --reload --port 8000
```

✅ Backend will be running at: **`http://localhost:8000`**  
📖 Swagger API Docs: **`http://localhost:8000/docs`**

---

### Frontend Setup (React + Vite)

Open a **new terminal window** and run:

```bash
# 1. Navigate to the frontend directory
cd "os project/frontend"

# 2. Install Node.js dependencies
npm install

# 3. Start the Vite development server
npm run dev
```

✅ Frontend will be running at: **`http://localhost:5173`**

> ⚠️ **Important:** Both the backend (port 8000) and frontend (port 5173) must be running simultaneously for the application to work.

---

## 📖 How to Use

1. **Open the App** — Navigate to `http://localhost:5173` in your browser.

2. **Add Processes** — In the left sidebar (Process Form):
   - Enter a **Process ID** (e.g., `P1`, `P2`)
   - Set the **Arrival Time** (e.g., `0`, `2`, `4`)
   - Add one or more **CPU Burst durations** (e.g., `6`, `4`, `2` — representing multiple bursts for the same process)
   - Click **"Add Process"** to queue it

3. **Run Simulation** — Click the **"Run Simulation"** button. The system will automatically run **all three algorithms** (FCFS, SJF, ML-SJF) in parallel.

4. **View Results**:
   - **Comparison Cards** — See side-by-side metrics for all three algorithms
   - **Gantt Timeline** — Switch between FCFS, SJF, and ML-SJF tabs to view their execution timelines
   - **ML Prediction Table** — View per-process prediction accuracy when ML-SJF is selected

5. **Export Data** — Click **"Export JSON"** (top-right) to download all simulation results as a `.json` file.

---

## 📊 Performance Metrics

The simulator calculates and displays the following metrics for each algorithm:

| Metric | Formula | Description |
|---|---|---|
| **Avg. Waiting Time** | `(Turnaround - Burst) / n` | Average time processes spend waiting in the ready queue |
| **Avg. Turnaround Time** | `(Completion - Arrival) / n` | Average total time from arrival to completion |
| **CPU Utilization** | `(Total Burst / Total Time) × 100` | Percentage of time the CPU is actively executing processes |
| **Throughput** | `n / Total Execution Time` | Number of processes completed per unit time |
| **CPU Idle Time** | `Total Time - Total Burst` | Total time the CPU is idle (waiting for processes) |
| **Total Execution Time** | `last Gantt block end time` | Wall-clock time from first process start to last completion |

### ML-Specific Metrics (ML-SJF only)

| Metric | Formula | Description |
|---|---|---|
| **MAE** | `mean(│predicted - actual│)` | Mean Absolute Error of burst predictions |
| **MSE** | `mean((predicted - actual)²)` | Mean Squared Error of burst predictions |
| **Per-Process Error** | `│predicted - actual│` | Individual prediction error for each scheduling decision |

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. **Fork** the repository
2. **Create** your feature branch: `git checkout -b feature/my-new-feature`
3. **Commit** your changes: `git commit -m "Add: my new feature"`
4. **Push** to the branch: `git push origin feature/my-new-feature`
5. **Open** a Pull Request

### Ideas for Contribution
- [ ] Add **Round Robin** scheduling with configurable time quantum
- [ ] Add **Priority Scheduling** algorithm
- [ ] Support **Preemptive SJF (SRTF)**
- [ ] Persist process configurations with localStorage
- [ ] Add unit tests for the simulation engine
- [ ] Deploy to Vercel (frontend) + Railway/Render (backend)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ by **[arib-ashraf02](https://github.com/arib-ashraf02)**

⭐ **Star this repo** if you found it helpful!

</div>
