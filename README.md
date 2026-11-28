# AI Learning Analytics Platform

The platform helps educators identify students who may need additional support. A Random Forest model estimates student risk, and the dashboard lets educators select a student and explore which factors influenced the prediction.

## Dashboard features

- **Class roster** — Browse the class overview and select a student to open their individual report.
- **Prediction explanations** — Read a SHAP waterfall chart to see which features pushed a student's predicted risk higher or lower.
- **Target setup** — When the dataset lacks a target label, use the setup wizard to define the risk criteria.
- **Visual analytics** — Explore student profiles with radar charts, view scores on gauges, and assess classifier performance with ROC curves.

## Project structure

| Directory | Purpose | Technologies |
| --- | --- | --- |
| `backend/` | Serves predictions and computes feature contributions | Python, FastAPI, scikit-learn, SHAP |
| `frontend/` | Displays the class roster, student reports, and interactive charts | React, Vite, Plotly.js |

## Run locally

Install Python with pip and Node.js with npm. Open two terminals in the repository root (the folder containing `backend/` and `frontend/`).

### 1. Start the API

In the first terminal, run the following commands.

```bash
cd backend
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

The API runs at `http://localhost:8000`. Leave this terminal running while using the dashboard.

### 2. Open the dashboard

In the second terminal, run the following commands.

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`. To stop the platform, press `Ctrl+C` in each terminal.
