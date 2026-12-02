# STARS — CI/CD Pipeline Dashboard

A publicly accessible CI/CD Pipeline Dashboard for the **STARS** capstone project ([FourDirections-Capstone-Organization/STARS](https://github.com/FourDirections-Capstone-Organization/STARS)), hosted via **GitHub Pages** and automatically synchronized with **GitHub Actions**.

## Live Dashboard

- **Public URL:** https://fourdirections-capstone-organization.github.io/stars-cicd-dashboard/

## What It Tracks

This dashboard aggregates workflow runs from the main `STARS` repository (up to 1,000 recent runs across all pages), including:

- **Continuous Integration (`CI`):** Automated builds and checks for the **.NET 9 Backend**, **React + Vite Frontend**, and **Docker Images** on pushes and pull requests.
- **Continuous Deployment (`Build and deploy ASP.Net Core app to Azure Web App - STARS`):** Automated build, unit testing (`dotnet test`), artifact publishing, and deployment to Azure Web App.

### Dashboard Views & Features

- **Overview (`CI/CD Observability`):** Color-coded KPI tiles (Total Runs, Active Branches, Success Rate, Avg Duration, CD Deployments, MTTR) paired with stepped run trends, outcome doughnut, min/max/avg duration chart, and contributor activity.
- **Pipeline Runs:** Full paginated history (`15 / 25 / 50` per page) with search and workflow/branch/status/time-range filters.
- **Deployments (CD):** Dedicated Azure Web App Continuous Deployment trends and duration tracking.
- **Failures & MTTR:** Breakdown of failed runs by pipeline, Change Failure Rate trend, and recent failures log.
- **Branches & Actors:** Top active branches, contributor run counts, and trigger event distribution.
- **Pipeline Run Detail Page (`run.html`):** Click any run to view its visual stage-by-stage pipeline graph (boxes & arrows), inspect individual job steps and durations, and jump directly to the GitHub Actions source logs.
- **Automatic Live Sync:** Polls the GitHub Actions API every 60 seconds in the browser (`Auto-Sync: ON`) on top of the 30-minute scheduled snapshot, so new runs appear automatically without manual refreshes.
- **Direct Traceability:** Each run links both to the internal detail view and to the corresponding GitHub Actions execution log.

## How It Works

1. The workflow in [`.github/workflows/sync-dashboard.yml`](.github/workflows/sync-dashboard.yml) runs on a 30-minute schedule (`cron`), on pushes to `main`, or on manual trigger (`workflow_dispatch`).
2. It queries the GitHub REST API (`/repos/FourDirections-Capstone-Organization/STARS/actions/runs?per_page=50`) and saves the snapshot with a `synced_at` timestamp into `runs.json`.
3. It packages `index.html` and `runs.json` as a GitHub Pages artifact and deploys the static dashboard to GitHub Pages.

## Manual Sync

To refresh the dashboard immediately without waiting for the 30-minute schedule:

1. Open the **Actions** tab in this repository.
2. Select **Sync & Deploy CI/CD Dashboard**.
3. Click **Run workflow**.
