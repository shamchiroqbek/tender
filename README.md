# AHA Tenders — Telegram Mini App

Static page for the AHA tender-alerts Telegram bot. It shows all logged tenders, grouped by division and product group.

The data comes from a Google Apps Script web app (the `/exec` URL), which checks the Telegram login before returning anything. Set it in `index.html` (`API_URL`) or pass it in the link: `?api=<exec URL>`.
