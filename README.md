# MarketView

A live crypto market dashboard. Track real-time prices, explore interactive charts, and simulate a portfolio — all powered by the CoinGecko API with no backend required.

---

## Features

- **Market overview** — top 20 coins by market cap with live price, 24h change, and volume
- **Price charts** — interactive line charts with 1D / 7D / 30D / 1Y time ranges
- **Coin detail** — all-time high, circulating supply, 24h range, and full stats
- **Portfolio simulator** — enter holdings, see total value and P&L in real time
- **Live search** — filter coins by name or symbol instantly, client-side
- **Auto-refresh** — prices update every 60 seconds with a visible countdown
- **Loading skeletons** — clean placeholder UI while data is fetching
- **Error states** — API failures show a retry prompt, never a blank screen

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, React Router |
| Charts | Recharts |
| Data | CoinGecko API (free tier, no key required) |
| HTTP | Axios |
| State | React Context + useReducer |
| Persistence | localStorage (portfolio holdings) |

No backend. No API key. Clone and run.

---

## Getting Started

### Prerequisites
- Node.js 18+

### Installation

```bash
git clone git@github.com:UserD40/MarketView.git
cd MarketView
npm install
npm run dev
```

App runs at `http://localhost:5173`.

---

## Pages

| Route | Description |
|---|---|
| `/` | Market overview — top 20 coins, search, auto-refresh |
| `/coin/:id` | Coin detail — stats, price chart, time range selector |
| `/portfolio` | Portfolio simulator — holdings, total value, P&L |

---

## Project Structure

```
MarketView/
├── src/
│   ├── api/
│   │   └── coingecko.js        Axios instance + API functions
│   ├── context/
│   │   └── MarketContext.jsx   Global state with useReducer
│   ├── components/
│   │   ├── CoinTable.jsx
│   │   ├── PriceChart.jsx
│   │   ├── TimeSelector.jsx
│   │   ├── StatsGrid.jsx
│   │   ├── Portfolio.jsx
│   │   ├── SearchBar.jsx
│   │   └── Skeleton.jsx
│   ├── pages/
│   │   ├── MarketPage.jsx
│   │   ├── CoinPage.jsx
│   │   └── PortfolioPage.jsx
│   └── App.jsx
└── package.json
```

---

## Notes

- CoinGecko's free tier allows 30 calls per minute. The 60-second refresh interval and response caching in React state keep usage well within limits.
- Portfolio holdings are saved to `localStorage` — no account needed.
- Positive 24h changes are shown in green, negative in red — standard financial convention.
