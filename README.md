# STARS — CI/CD Pipeline Dashboard

A publicly accessible CI/CD Pipeline Dashboard for the **STARS** capstone project ([FourDirections-Capstone-Organization/STARS](https://github.com/FourDirections-Capstone-Organization/STARS)), hosted via **GitHub Pages** and automatically synchronized with **GitHub Actions**.

## Live Dashboard

- **Public URL:** https://fourdirections-capstone-organization.github.io/stars-cicd-dashboard/

## What It Tracks

This dashboard aggregates the latest 50 workflow runs from the main `STARS` repository, including:

- **Continuous Integration (`CI`):** Automated builds and checks for the **.NET 9 Backend**, **React + Vite Frontend**, and **Docker Images** on pushes and pull requests.
- **Continuous Deployment (`Build and deploy ASP.Net Core app to Azure Web App - STARS`):** Automated build, unit testing (`dotnet test`), artifact publishing, and deployment to Azure Web App.

### Dashboard Features

- **Summary Metrics:** Total recent runs, passed/failed counts, overall success rate, and average run duration.
- **Interactive Filters:** Filter pipeline history by workflow name and run status (`Success` / `Failure`).
- **Direct Traceability:** Each run number links directly to the corresponding GitHub Actions execution log.

## How It Works

1. The workflow in [`.github/workflows/sync-dashboard.yml`](.github/workflows/sync-dashboard.yml) runs on a 30-minute schedule (`cron`), on pushes to `main`, or on manual trigger (`workflow_dispatch`).
2. It queries the GitHub REST API (`/repos/FourDirections-Capstone-Organization/STARS/actions/runs?per_page=50`) and saves the snapshot with a `synced_at` timestamp into `runs.json`.
3. It packages `index.html` and `runs.json` as a GitHub Pages artifact and deploys the static dashboard to GitHub Pages.

## Manual Sync

To refresh the dashboard immediately without waiting for the 30-minute schedule:

1. Open the **Actions** tab in this repository.
2. Select **Sync & Deploy CI/CD Dashboard**.
3. Click **Run workflow**.
