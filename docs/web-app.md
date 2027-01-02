# Web Application

An interactive web UI (FastAPI + a single-page frontend) lives in `server/` and
`web/`. It is **not part of the PyPI package** — run it from the container
image or a clone.

The pages come in six color themes (Violet Wizard by default), each light and dark,
picked from the palette button at the top right and kept in the browser. By default
the mode follows the system.

## Using Docker

```bash
docker run -p 8000:8000 ghcr.io/castle-suite/markowizard:latest
```

## From a clone

```bash
git clone https://github.com/castle-suite/MarkoWizard
cd MarkoWizard
uv run --with-requirements server/requirements.txt uvicorn server.main:app --port 8000
```

Open [http://localhost:8000](http://localhost:8000), add at least two tickers and run the
analysis. On a phone, there's also an [Android app](android.md).

## API

It exposes a single endpoint, `POST /api/analyze`:

```json
{
  "tickers": ["AAPL", "MSFT", "GOOGL", "SPY"],
  "period": "5y",
  "risk_free_rate": 0.005
}
```

which returns the efficient frontier, max-Sharpe portfolio, capital-allocation-line
points, and correlation matrix as JSON. The frontend renders the charts.
