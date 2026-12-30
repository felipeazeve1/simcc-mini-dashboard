# SIMCC Mini Dashboard

A small React dashboard for exploring academic research indicators. I built this project to practice state management, filtering, and dynamic rendering.

## Features

- Search researchers by name and filter by department.
- Recalculate the researcher count, publication count, and average number of supervised students when filters change.
- Display researcher cards with a dark interface and lightweight transitions.

The prototype reads a local JSON dataset. It is not connected to a live institutional API; the example metrics should not be treated as verified university statistics.

## Stack

React, JavaScript, Vite, JSON.

## Run locally

Use a Node.js version supported by Vite 8 (Node.js 22.12+ or 20.19+).

```bash
git clone https://github.com/felipeazeve1/simcc-mini-dashboard.git
cd simcc-mini-dashboard
npm ci
npm run dev
```

Open the URL printed by Vite. To generate a production build, run `npm run build`. Use `npm run preview` to preview that build.

## Structure

- `src/App.jsx` — interface, filter state, and metric calculations.
- `src/dados.json` — local dataset.
- `src/main.jsx` — React entry point.

## Status

Learning prototype. Next steps include component extraction, automated tests, accessibility improvements, and a public demo.
