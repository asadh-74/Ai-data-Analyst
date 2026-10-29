# Setup and demo

## Supported full application

Use Node.js 22 or newer. From the repository root:

```sh
npm ci
npm test
npm start
```

Open `http://localhost:3000`. The default demo computes real CSV statistics without a provider key. The Node server supplies analysis history, session cookies and business-report scheduling.

## Optional AI

Set `GEMINI_API_KEY` in your process environment and optionally `GEMINI_MODEL` to a model available to your account. The server does not automatically load a `.env` file. Restart after changing environment values. A model call sends the prompt, aggregate statistics and a representative sample to the provider. Use fictional data for demonstrations.

A failed or missing provider configuration is not evidence of a working AI response. Check the response provider/mode label. Generated SQL/Python is displayed as text; it is not executed.

## Hosting

Run the long-lived Node server with `npm ci --omit=dev` and `npm start`; `PORT` controls its port. `/health` is a liveness endpoint, not proof of provider availability. Serverless Vercel handlers do not provide the full server's history and background scheduling behavior; use the Node runtime for the complete demo.

The scheduler operates on uploaded snapshots while this process is awake. History and schedules are local files, not a durable multi-user database. Use an always-on worker and persistent storage before promising reliable production schedules. No email delivery or external data refresh is connected.

## Verification

`npm test` validates real data aggregation, invalid inputs, grouped charts, session isolation and scheduled snapshot reports. Live Gemini responses need a valid privately configured key and quota and are not covered by those tests.
