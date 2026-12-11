# CapGainsIQ Frontend

A web app for calculating capital gains on Indian investments and finding tax-harvesting opportunities. It works with the [CapGainsIQ backend](https://github.com/AkshJain99/CapGainsIQBackend).

## Features

- Add assets with NSE stock and mutual fund search
- Enter transactions manually, or import a Zerodha CSV or the CapGainsIQ template
- Load demo data to try the app
- FIFO capital gains results from the backend
- Financial-year breakdown and loss carry-forward tracker
- Estimated tax on realised gains
- Tax-harvesting suggestions: use the LTCG exemption, book losses, or hold for long-term rates

## Tech stack

React 18, TypeScript, Vite, Recharts

## Getting started

You need Node.js 20.19+ or 22.12+, and the backend running on port 8000.

```bash
git clone https://github.com/AkshJain99/CapGainsIQfrontend.git
cd CapGainsIQfrontend
npm install
npm run dev
```

Open http://localhost:5173.

Set the backend address in `.env`:

```
VITE_API_URL=http://localhost:8000
```

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and build |
| `npm run preview` | Preview the build |
| `npm run lint` | Run ESLint |

## Project structure

```
src/
  api/          Backend requests
  components/   Landing page, transaction entry, results
  config/       Tax rules and thresholds
  data/         Demo data
  hooks/        Calculation and storage hooks
  types/        Shared types
  utils/        Formatting, dates, tax estimate
```

## Data and privacy

- Assets and transactions are saved in your browser's local storage.
- They are sent to the backend to calculate results.
- The app loads Microsoft Clarity analytics, which records how visitors use the page.

## Limitations

- Tax estimates exclude surcharge and cess.
- The tax estimate does not apply carried-forward losses.
- Tax rules are simplified, including the mid-year changes of 23 July 2024.
- Harvesting suggestions do not include trading costs.

## Disclaimer

This is not tax or investment advice. Check results with a qualified tax professional before acting or filing.

## License

MIT. See [LICENSE](LICENSE).
