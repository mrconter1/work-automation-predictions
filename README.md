# Work Automation Predictions

A small web page that lists professions in Sweden and tries to say when each could be automated.

## What it is

Each job card shows a short description and rates the job on how common it is in Sweden, its salary level and how much a human is needed for it. Clicking a card opens the details, and a search box filters jobs by title.

## Status

Early prototype. The data in `src/data/jobs.ts` holds 5 jobs (web developer, YouTuber, prosecutor, recycling worker, translator), and the automation timeframe and its justification are not filled in yet, so the page shows them as missing.

## How to run

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

Built with Next.js 15, Tailwind CSS and shadcn/ui components.

## Layout

- `src/app/page.tsx` - the page with search and job grid
- `src/components/` - header, footer, search bar, job card and grid
- `src/data/jobs.ts` - the job list and its fields
