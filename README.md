# product-return-prediction
# Product Return Prediction

An end-to-end machine learning web app that predicts whether an e-commerce order is likely to be **returned**, before it ships.

## Features

- Return probability and risk level (Low, Medium, High) for any order
- Model performance and feature importance dashboard
- REST API built with FastAPI
- Notebook covering EDA, preprocessing and model comparison

## Tech stack

| Part | Tools |
|---|---|
| Machine learning | Python, pandas, scikit-learn, XGBoost |
| Backend | FastAPI, Uvicorn |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |

## Model results

Four models were compared: Logistic Regression, Decision Tree, Random Forest and XGBoost. **Logistic Regression** had the best F1 score.

| Accuracy | Precision | Recall | F1 |
|---|---|---|---|
| 85.6% | 71.9% | 86.2% | 78.4% |

The dataset has about 12,000 programmatically generated orders, so these results do not reflect real-world performance.

## Project structure

```
artifacts/    saved model
backend/      FastAPI app
dataset/      raw and cleaned data
frontend/     Next.js app
product_return_prediction.ipynb
```

## Getting started

### 1. Install

- [uv](https://docs.astral.sh/uv/getting-started/installation/). On Windows: `winget install --id=astral-sh.uv -e`
- [Node.js](https://nodejs.org) 20.9 or newer

Open new terminals after installing. The first run needs an internet connection.

### 2. Start the backend (terminal 1)

Start in this project folder:

```bash
uv sync
cd backend
uv run uvicorn main:app --reload --port 8000
```

Wait for `Model loaded successfully`.

### 3. Start the frontend (terminal 2)

Start in this project folder:

```bash
cd frontend
npm ci
npm run dev
```

### 4. Use the app

Open http://localhost:3000, fill in the order details and click **Predict**. Keep both terminals running. Press `Ctrl+C` in each to stop.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Could not read package.json` | Run `npm` commands inside `frontend`, not `backend`. |
| `uv` is not recognized | Install uv, then open a new terminal. |
| `npm` is not recognized | Install Node.js, then open a new terminal. |
| `Failed to fetch` in the web page | Start the backend and keep its terminal open. |

## API endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/model-info` | Metrics and feature importance |
| POST | `/predict` | Predict one order |

Interactive docs: http://localhost:8000/docs

## Notebook

```bash
uv run jupyter notebook product_return_prediction.ipynb
```

## Credits

Based on the capstone project from the ML Crash Course by **Codebasics Inc.**
