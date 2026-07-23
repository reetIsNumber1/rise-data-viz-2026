# Intro to Data Visualization in R — RISE 2026

Participant environment for the 2-hour "Intro to Data Visualization in R"
session. It runs entirely in **GitHub Codespaces** — nothing to install. You
need only a web browser and a free GitHub account.

## Getting started

1. Click the green **"Use this template"** button → **"Create a new
   repository"** to make your own copy.
2. On your copy, click **"Code" → "Codespaces" → "Create codespace on main"**.
3. When the codespace finishes building, open `notebooks/00-hello.qmd` and click
   the green play button on the code cell. You should see a penguin chart.
4. Then open `notebooks/01-visualization.qmd` and work through it with the class.

## What's inside

- `.devcontainer/` — defines the Codespace: R, the tidyverse, and Quarto.
- `notebooks/00-hello.qmd` — a one-cell check that your environment works.
- `notebooks/01-visualization.qmd` — the worksheet for today's session, in three
  exercises: (1) the elements of a plot, (2) distributions, (3) tidy data.
- `data/qpcr_plate_wide.csv` — a small plate-reader dataset used in Part C to
  practice reshaping wide machine data. Most of the session uses the
  `palmerpenguins` dataset, which comes from an R package.
