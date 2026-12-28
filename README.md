# NexHacksPolywatch (Polywatch)

Polywatch is a Polymarket risk dashboard that connects anomaly alerts → correlation simulation → portfolio impact.

Built at **NexHacks 2026** with [@IAmCheese1231](https://github.com/IAmCheese1231), [@DaruneChen](https://github.com/DaruneChen) and [@dichromat](https://github.com/dichromat).

**Stack:** Python · pandas · scikit-learn · PyTorch · statsmodels · NetworkX · FastAPI · PostgreSQL · Next.js · Vite

## How the anomaly detection works

Each market's price and liquidity time series (5-minute bars from the Polymarket CLOB API) is scored by four layers, and the layer scores are blended into one 0-1 anomaly score:

| Layer | Weight | Models / signals |
|---|---|---|
| Statistical baseline | 0.45 | Robust z-scores (rolling median / MAD) on price and liquidity, correlation breaks between historically linked markets, CUSUM drift |
| Classical ML | 0.20 | Isolation Forest, Local Outlier Factor, One-Class SVM |
| Deep learning | 0.25 | MLP autoencoder (reconstruction error) and GRU / Transformer sequence forecasters (prediction error) |
| Hybrid | 0.10 | Isolation Forest on the autoencoder's latent features |

To keep false positives down, an **alert** fires only when the score stays above the threshold for 3 of the last 5 bars **and** it is confirmed, either by a correlation break or by price and liquidity signals together with at least one model layer. A market graph built from title similarity (Jaccard) and shared event groups then shows which related markets, and which positions in your portfolio, are exposed.

## Run the detector

The repo includes a sample dataset (`data/`: 96 markets, about 193k time-series rows).

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt torch
python main.py                          # writes scores.csv, alerts.csv, alerts.json
python main.py --fetch --interval 1w    # pull fresh data from Polymarket first
```

## Run the dashboard locally

### 1) Python backend (portfolio + job runner)

From the repo root:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt

# Run on 8002 (this repo defaults to 8002 in dev)
PORT=8002 python backend/main.py
```

Backend should be available at:

```text
http://localhost:8002/docs
```

### 2) Vite portfolio dashboard (embedded)

In a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite dashboard:

```text
http://localhost:5173
```

### 3) Next.js app (main UI + API routes)

In a new terminal from the repo root:

```bash
npm install
npm run dev
```

Next app:

```text
http://localhost:3000
```

## Notes

- The Next.js Simulation “Add to Portfolio” calls `/api/portfolio/add`, which forwards to the Python backend.
	- Default dev backend: `http://127.0.0.1:8002`
- The Vite dashboard uses a dev proxy for `/api/*` to reach the backend.
	- Configured in `frontend/.env.local` via `VITE_API_PROXY_TARGET`.
