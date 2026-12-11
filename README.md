# Oregon Business Atlas

A no-build, static dashboard for Oregon's [Active Businesses-ALL dataset](https://data.oregon.gov/business/Active-Businesses-ALL/tckn-sxa6/about_data). It reads the live Socrata API directly in the browser; it does not bundle, copy, or store dataset records.

## Features

- Fetches dataset field metadata at page load, then requests only 25 records per page plus server-side counts and breakdowns.
- Automatically discovers business type and location fields where available.
- Search across key text fields, filter by the discovered type/location, sort table columns, and export matching results as CSV on demand.
- Switch between location and business-type charts, then click a bar to drill into matching businesses.
- Explore county-level counts in an interactive ArcGIS 3D scene; extruded columns are positioned at county seats and can filter the directory.
- Summarizes filtered results without downloading the full dataset.
- Responsive layout with no build step or API key. ArcGIS Maps SDK and OpenStreetMap tiles load from their public CDNs.

## Run locally

Open `index.html` in a browser with network access. The page fetches from `https://data.oregon.gov`; the browser must be able to reach that API. If the API or its CORS policy is unavailable, the page displays the error instead of showing sample data.

## Publish with GitHub Pages

1. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.
2. Push a change to `main` (or run the **Deploy to GitHub Pages** workflow manually from the Actions tab).
3. When the workflow completes, GitHub will show the published URL in **Settings → Pages**.

The repository is private. GitHub Pages availability for private repositories depends on the account's GitHub plan and organization policy. The Pages workflow needs the repository's Pages deployment permission; no application secret is required. If Pages is unavailable for this private repository, use an eligible plan or publish the static site from a public repository.

## Data source

- Dataset: [Active Businesses-ALL](https://data.oregon.gov/business/Active-Businesses-ALL/tckn-sxa6/about_data)
- Records API: `https://data.oregon.gov/resource/tckn-sxa6.json`
- Metadata API: `https://data.oregon.gov/api/views/tckn-sxa6.json`

The API is queried at runtime. Field names are inferred from the live metadata, so the dashboard can adapt to changes in the published schema. The dataset may change independently of this project.

The 3D view uses representative Oregon city-center or county-seat coordinates, not the precise location of each business. It requests grouped city/county counts from Socrata and does not geocode individual businesses.
