# QualiFind

QualiFind is a web app that simplifies the search for subsidized housing in Chicago into a single, guided experience by matching users with their best housing fits for their needs.

Built for Claude Community.

**Live demo:** https://claude-hackathon.tractorbeamai.workers.dev

## Problem

Chicago residents who qualify for subsidized housing have a hard time finding it. Section 8, CHA, and IHDA all have different eligibility rules, different websites, and different application processes. Even after finding a unit, there's no easy way to tell if it's near your job, a decent school, or a park.

## What it does

- Enter household size and income to check eligibility based on AMI thresholds
- Browse listings on a map, matched to priorities like work, schools, parks, and transit
- Click a listing to see details and reviews pulled from public sources
- Get pointed to the right agency (CHA / IHDA) to actually apply 

## How it works

No database. A user's profile (household, income, priorities) is a JSON object validated with Zod, shared between the UI and an agent chat that can update it directly. Housing, school, and amenity data is fetched live from public APIs and normalized at runtime.

## Data sources

- [Affordable Rental Housing Developments](https://data.cityofchicago.org/resource/s6ha-ppgi.json) — Chicago Open Data
- [Grocery Store Status Map](https://data.cityofchicago.org/Health-Human-Services/Grocery-Store-Status-Map-Historical/rish-pa6g) — Chicago Open Data
- [Chicago Park District Properties](https://data.cityofchicago.org/Parks-Recreation/CPD_Parks/ejsh-fztr/about_data) — Chicago Open Data
- Chicago Public Schools — School Locations
- CTA GTFS (transit stops)
- [Chicago Data Portal](https://data.cityofchicago.org/browse?sortBy=relevance&pageSize=20) — full catalog

## Tech stack

TanStack Start, React 19, Tailwind v4, shadcn/ui, [Zod](https://zod.dev), [MapLibre](https://maplibre.org/) (via Mapcn), and Claude through Cloudflare AI Gateway, deployed on Cloudflare Workers behind Access.



## Isochrone map

Copy `.env.example` to `.env`, add a free Geoapify API key, and restrict the key
to your local and production origins. `AppMap` accepts an optional `isochrone`
prop with `mode` (`drive` or `transit`) and `minutes`.

# TanStack Start + shadcn/ui

This is a template for a new TanStack Start project with React, TypeScript, and shadcn/ui.

## Adding components

To add components to your app, run the following command:

```bash
npx shadcn@latest add button
```

This will place the ui components in the `components` directory.

## Using components

To use the components in your app, import them as follows:

```tsx
import { Button } from "@/components/ui/button";
```
