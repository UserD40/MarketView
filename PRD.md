# PRD — MarketView

**Tagline:** A live financial data dashboard — crypto prices, charts, and a portfolio simulator.

**Why it punches above its weight:** Data visualisation is one of the most requested frontend
skills in job postings. MarketView shows you can manage complex async state, render
professional charts, and turn raw API data into something genuinely useful — all without
a backend, which proves you know when you don't need one.

---

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Frontend | React 18 | Hooks-based state management |
| Charts | Recharts | Composable, React-native, good docs |
| Data source | CoinGecko API (free, no key required) | Reliable, generous free tier |
| HTTP | Axios | Clean interceptors for error handling |
| State | React Context + useReducer | No Redux overhead for this scope |
| Styling | CSS variables + plain CSS | Shows you can design without a framework |

No backend. No auth. No database. The complexity is all in the data management and UI.

---

## Core Features (MVP — build only these)

### Market Overview Page
- Top 20 coins by market cap
- Table columns: rank, name/logo, price, 24h change (green/red), market cap, 24h volume
- Click a coin → go to detail page
- Auto-refresh every 60 seconds with a visible countdown
- Loading skeleton while fetching

### Coin Detail Page (`/coin/:id`)
- Coin name, logo, current price, market cap rank
- Price chart: 7-day line chart (Recharts `LineChart`)
- Time range selector: 1D | 7D | 30D | 1Y
- Stats grid: all-time high, circulating supply, total supply, 24h range

### Portfolio Simulator
- User enters how many of each coin they "hold" (stored in `localStorage`)
- Shows total portfolio value in USD
- Shows each holding: coin, quantity, price, value, 24h change
- Total P&L displayed prominently (green/red)
- No auth — persistence via localStorage

### Search
- Search bar filters the coin list by name or symbol in real time (client-side, no extra API calls)

### What to cut
- Real trading / wallet integration — not appropriate
- News feed — scope creep
- Multiple currencies (USD only is fine)
- Dark/light toggle — keep it dark, it looks better

---

## API Usage (CoinGecko — free tier)

```
GET /coins/markets
  ?vs_currency=usd
  &order=market_cap_desc
  &per_page=20
  &page=1
  &sparkline=false
  → Top 20 coins, current price, 24h change, market cap

GET /coins/:id
  → Detailed coin info (ATH, supply, description)

GET /coins/:id/market_chart
  ?vs_currency=usd
  &days=7
  → Price history array for chart
```

Rate limit: 30 calls/min on free tier. 60-second auto-refresh + cache responses in React state to stay well within limits.

---

## State Shape

```js
// MarketContext
{
  coins: [],           // top 20 from /coins/markets
  loading: boolean,
  error: string | null,
  lastUpdated: Date,
  portfolio: {         // persisted to localStorage
    [coinId]: number   // quantity held
  }
}
```

---

## File Structure

```
MarketView/
├── src/
│   ├── api/
│   │   └── coingecko.js        Axios instance + API functions
│   ├── context/
│   │   └── MarketContext.jsx   Global state + useReducer
│   ├── components/
│   │   ├── CoinTable.jsx       Market overview table
│   │   ├── CoinRow.jsx         Single row with change colour
│   │   ├── PriceChart.jsx      Recharts line chart
│   │   ├── TimeSelector.jsx    1D/7D/30D/1Y buttons
│   │   ├── StatsGrid.jsx       ATH, supply, range
│   │   ├── Portfolio.jsx       Holdings table + total value
│   │   ├── SearchBar.jsx       Client-side filter
│   │   └── Skeleton.jsx        Loading placeholder
│   ├── pages/
│   │   ├── MarketPage.jsx
│   │   ├── CoinPage.jsx
│   │   └── PortfolioPage.jsx
│   ├── App.jsx                 React Router routes
│   └── main.jsx
├── package.json
└── README.md
```

---

## UI Design Notes

- Dark background (charcoal `#0f1117`) — financial dashboards are always dark
- Green `#00c896` for positive, red `#ff4d4d` for negative — universal convention
- Monospace font for numbers — cleaner alignment
- Subtle table row hover — no bold borders
- Chart: no grid lines, thin aqua line, area fill with low opacity gradient
- Mobile responsive — stack table columns on narrow screens

---

## What Makes This Impressive

1. **Real data** — live prices from a real API, not mock data.
2. **Recharts** — professional chart library used in real products.
3. **Auto-refresh with countdown** — shows UX thinking, not just data fetching.
4. **Portfolio simulator** — turns a display dashboard into an interactive tool.
5. **Loading skeletons** — polish that most portfolio projects skip.
6. **Error handling** — API failures show a retry state, not a blank screen.
7. **No backend** — shows architectural judgement: you knew you didn't need one.

---

## README Must Include

- Live demo link (deploy to Vercel or Netlify — static frontend, free and instant)
- Screenshot of the dashboard and portfolio page
- How to run locally (`npm install && npm run dev` — no env vars needed)
- Note about CoinGecko rate limits and how caching handles them
- What would be added in a v2 (alerts, more currencies, auth)

---

## Build Order

1. CoinGecko API module + Axios instance
2. MarketContext + useReducer
3. CoinTable + CoinRow with change colours
4. SearchBar (client-side filter)
5. Auto-refresh (60s interval + countdown display)
6. CoinPage: detail stats + PriceChart
7. TimeSelector wired to chart data
8. Portfolio page: add holdings, total value, P&L
9. Loading skeletons + error states
10. Polish, README, deploy
