# Dhow Partners status

Public status page: https://samogera.github.io/dhow_status/ (also at https://dhowpartners.com/status)

It runs entirely on GitHub, so it stays up and keeps reporting when dhowpartners.com, Dhow OS, Vercel or Supabase are down.

- **Checks:** every 5 minutes from GitHub's servers (`scripts/check.mjs`, run by `.github/workflows/check.yml`). Each service is checked directly. A failed check is retried once after 20 seconds before it counts.
- **Incidents:** opened automatically when a service fails and closed when it recovers.
- **Pages:** `index.html` (current status, uptime, response times, past incidents) and `history.html` (incidents by month and a monthly uptime calendar).
- **Feed:** `feed.xml` (Atom).

## Post an update during an incident

Edit `data/incidents.json` on GitHub and add an entry at the top (leave out `"auto"` so the checker never changes it):

```json
{
  "id": "payments-2026-12-04",
  "title": "Card payments failing for some members",
  "impact": "minor",
  "components": ["paystack"],
  "status": "identified",
  "started_at": "2026-12-04T07:00:00Z",
  "resolved_at": null,
  "updates": [
    { "at": "2026-12-04T07:20:00Z", "status": "identified", "body": "Some card payments are failing. M-Pesa still works. We're working with Paystack." }
  ]
}
```

`impact`: minor, major, critical or maintenance. `status`: investigating, identified, monitoring or resolved. Newest update first; times in UTC (the page shows EAT). To close it, add a `resolved` update and set `resolved_at`.

## Change what is checked

`config.json` lists the checks (`probes`) and the services shown (`components`). The Supabase key in it is the public publishable key.
