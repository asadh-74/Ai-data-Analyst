# AI Data Analyst demo — 90 seconds

1. Start `npm start` and open localhost:3000. Keep the Gemini key unset for a deterministic demo.
2. Upload `examples/sales.csv`. Show the data-quality findings rather than hiding the duplicate or invalid numeric value.
3. Open `/reports`; import this sample and generate a report. Expected valid business KPIs: 2 orders, revenue 2100, cost 1300, profit 800. One exact duplicate is removed and one invalid row is excluded.
4. Export clean CSV and report JSON. Explain that the business-report pipeline applies stricter validation than generic numeric summaries.
5. Create a 15-second demo schedule and show a generated snapshot report. Pause it afterwards.
6. Explain that schedules process the uploaded snapshot while the server is awake; they do not fetch new external data or email reports.
7. If separately configured and tested, demonstrate Gemini explanations and show the provider label. Otherwise clearly say computed-statistics mode.

Do not claim a live AI answer from a deterministic fallback. Use fictional data only.
