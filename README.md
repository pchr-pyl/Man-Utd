# Man-Utd — Manchester United analytics dashboard

Season-by-season analytics dashboard for Manchester United: match logs, xG,
keeper stats, squad and manager views.

> The app lives in [`man-utd-dashboard/`](man-utd-dashboard/) — a Next.js 16
> (App Router) + React 19 + TypeScript + Tailwind CSS v4 project. See
> [`man-utd-dashboard/README.md`](man-utd-dashboard/README.md) for details.

This repo is the predecessor of [eplstats](https://github.com/pchr-pyl/eplstats),
which generalizes the same dashboard to every Premier League club.

## Layout

- `man-utd-dashboard/` — the Next.js app (deployed to Vercel, see `vercel.json`)
- `man-utd-seasons.csv` / `man-utd-seasons.json` — season summary data
- `data/` — raw scrapes and built data used by the dashboard
