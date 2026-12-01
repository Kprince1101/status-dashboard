# Status dashboard
This repository holds the live progress page of a code migration run.

- `main` holds the page: `index.html` and `vercel.json`. It is deployed once and does not change during the run.
- `data` holds `status.json`, which the run's dashboard updates at most once every 5 minutes. Vercel does not deploy this branch.

The page fetches `status.json` from the `data` branch every minute and renders it in the browser.

The repository is temporary and will be deleted after the run finishes.
