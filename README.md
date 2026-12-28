# Polywatch

Anomaly detection for Polymarket prediction markets, with a dashboard showing how alerts hit related markets and your portfolio. Built at NexHacks 2026 with [@IAmCheese1231](https://github.com/IAmCheese1231), [@DaruneChen](https://github.com/DaruneChen) and [@dichromat](https://github.com/dichromat).

**Stack:** PyTorch · scikit-learn · pandas · FastAPI · Next.js

## Models

Four layers blended into one anomaly score:

- **Stats:** price/liquidity z-scores, correlation breaks, CUSUM drift
- **Classical ML:** Isolation Forest, LOF, One-Class SVM
- **Deep:** autoencoder + GRU / Transformer forecasters
- **Hybrid:** Isolation Forest on autoencoder features

An alert needs 3 of the last 5 bars over threshold plus a confirming signal.

## Run the detector

```bash
pip install -r requirements.txt torch
python main.py   # sample data in data/ → scores.csv, alerts.csv
```

## Run the dashboard

```bash
pip install -r backend/requirements.txt
PORT=8002 python backend/main.py           # API on :8002
```

```bash
cd frontend && npm install && npm run dev  # portfolio dashboard on :5173
```

```bash
npm install && npm run dev                 # main app on :3000
```

The Vite proxy target is set by `VITE_API_PROXY_TARGET` in `frontend/.env.local`.
