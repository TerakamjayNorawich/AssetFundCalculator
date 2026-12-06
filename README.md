# Asset Fund Calculator

A Node.js web app for displaying fund NAV data, fund analysis, market trends, and entry scores.

The app serves static files and JSON API endpoints from `server.js`:

- `/` - main calculator UI
- `/api/nav?fund=scbnk225` - Finnomena NAV and NAV history, with SEC fallback
- `/api/fund-analysis?fund=scbnk225` - SEC fund data, Yahoo market data, and optional Google Sheets data
- `/api/google-sheets` - Google Sheets values

There is no separate frontend build step.

## Project structure

```text
.
├── server.js
├── index.html
├── service-worker.js
├── manifest.webmanifest
├── icon-180.png
├── icon-192.png
├── icon-512.png
├── google-sheets.md
└── plan.md
```

## Deploy to Render

### 1. Push the project to GitHub

Commit and push this repository to GitHub. Do not commit `.env.local` or any API credentials.

### 2. Create a Render Web Service

In the Render Dashboard:

1. Select **New > Web Service**.
2. Connect the GitHub repository.
3. Configure the service:
   - **Runtime:** `Node`
   - **Build Command:** `npm install` or leave the build command empty
   - **Start Command:** `node server.js`
   - **Health Check Path:** `/` (optional)

This project has no npm dependencies. `npm install` is therefore not required, but it is harmless.

Render provides `PORT` automatically. The server listens on `0.0.0.0` unless `HOST` is configured.

### 3. Configure environment variables

Open **Environment** in the Render service and add the required variables.

#### SEC Open Data API

```text
SEC_API_SUBSCRIPTION_KEY=<your-sec-subscription-key>
```

`OCP_APIM_SUBSCRIPTION_KEY` is also accepted as an alias.

The SEC key is required for NAV and fund-analysis data. The app returns `503` for `/api/nav` when no key is configured. Without the key, fund analysis cannot retrieve profile, statistics, fee, benchmark, holdings, or NAV data.

Keep the key on the server. Do not add it to `index.html` or a `NEXT_PUBLIC_*`, `VITE_*`, or other browser-visible variable.

#### Google Sheets integration

Google Sheets is optional. Add these variables only if the Google Sheets fallback is needed:

```text
GOOGLE_CLIENT_ID=<google-oob-or-web-oauth-client-id>
GOOGLE_CLIENT_SECRET=<google-oauth-client-secret>
GOOGLE_REFRESH_TOKEN=<google-oauth-refresh-token>
GOOGLE_SHEETS_SPREADSHEET_ID=<spreadsheet-id>
GOOGLE_SHEETS_RANGE=SCBS&P500A_Metrics!A7:K
GOOGLE_SHEETS_RANGE_SCBNK225=SCBNK225_Metrics!A7:K
```

The server accepts `CLIENT_ID`, `CLIENT_SECRET`, and `REFRESH_TOKEN` as aliases, but the `GOOGLE_*` names are recommended on Render.

The refresh token must allow:

```text
https://www.googleapis.com/auth/spreadsheets.readonly
```

The Google account that created the refresh token must have access to the spreadsheet.

See [google-sheets.md](google-sheets.md) for the expected spreadsheet columns and range format.

#### Optional server settings

```text
HOST=0.0.0.0
```

Do not set `PORT` manually on Render. Render injects it automatically.

### 4. Deploy

Select **Manual Deploy > Deploy latest commit** or push a new commit to the configured branch.

Render will run the start command and provide a public HTTPS URL similar to:

```text
https://asset-fund-calculator.onrender.com
```

## Verify the deployment

Open these URLs after deployment:

```text
https://your-service.onrender.com/
https://your-service.onrender.com/api/nav?fund=scbnk225
https://your-service.onrender.com/api/fund-analysis?fund=scbnk225
https://your-service.onrender.com/api/google-sheets
```

Example NAV response:

```json
{
  "fundId": "scbnk225",
  "nav": 44.8679,
  "navDate": "2026-11-26",
  "previousNav": 44.5362,
  "previousNavDate": "2026-11-25",
  "history": [],
  "lastUpdated": "2026-11-27T00:01:29.963",
  "fundClassName": "SCBNK225"
}
```

The `history` array will contain the records returned for the queried 30-day period.

## Supported fund IDs

| Fund ID | Share class |
|---|---|
| `scbnk225` | `SCBNK225` |
| `kjpx-aa` | `K-JPX-A(A)` |
| `scbsp500a` | `SCBS&P500A` |
| `scbrmdigi-a` | `SCBRMDIGI(A)` |
| `k-usxndq-aa` | `K-USXNDQ-A(A)` |
| `b-innotechrmf` | `main` |

Use a fund ID as the `fund` query parameter:

```text
/api/nav?fund=scbsp500a
/api/fund-analysis?fund=scbsp500a
```

## Run locally

Create `.env.local` in the project root:

```dotenv
SEC_API_SUBSCRIPTION_KEY=your-sec-subscription-key

GOOGLE_CLIENT_ID=your-google-oauth-client-id
GOOGLE_CLIENT_SECRET=your-google-oauth-client-secret
GOOGLE_REFRESH_TOKEN=your-google-oauth-refresh-token
GOOGLE_SHEETS_SPREADSHEET_ID=your-spreadsheet-id
GOOGLE_SHEETS_RANGE=SCBS&P500A_Metrics!A7:K
GOOGLE_SHEETS_RANGE_SCBNK225=SCBNK225_Metrics!A7:K
```

Start the server:

```bash
node server.js
```

Open:

```text
http://localhost:3000
```

The server overrides `.env.local` values only when the corresponding environment variable is not already set.

## Render troubleshooting

### `503 ไม่พบ API key ใน .env.local`

Add `SEC_API_SUBSCRIPTION_KEY` or `OCP_APIM_SUBSCRIPTION_KEY` to Render Environment, then redeploy or restart the service.

### `SEC API ตอบกลับสถานะ 401`

The key is missing or invalid. Regenerate or copy the key in the SEC API portal and update the Render environment variable.

### `SEC API ตอบกลับสถานะ 429`

SEC API rate limiting is active. Add caching or reduce repeated requests to `/api/fund-analysis` and `/api/nav`.

### Google Sheets is unavailable

Check all four required Google variables:

- `GOOGLE_CLIENT_ID`
- `GOOGLE_CLIENT_SECRET`
- `GOOGLE_REFRESH_TOKEN`
- `GOOGLE_SHEETS_SPREADSHEET_ID`
- the applicable `GOOGLE_SHEETS_RANGE*` variable

Google Sheets is optional; fund analysis can continue with Yahoo and SEC data when it is not configured.

### Yahoo or SEC data is stale

SEC NAV is published after the NAV valuation date. Yahoo market data may be for a different date. The app exposes each source's own `asOfDate` or NAV date in the JSON and UI.

## Security notes

- `.env.local` is ignored by Git and must not be committed.
- Never put a SEC or Google OAuth secret in `index.html`.
- The Google Sheets endpoint is publicly accessible when the app is public. Restrict the deployed sheet range or add authentication before exposing private data.
- Render environment variables should be marked as secret values.
