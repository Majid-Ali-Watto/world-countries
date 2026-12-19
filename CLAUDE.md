# CLAUDE.md

World Atlas: a React 18 + Vite single-page app that browses countries, states, cities, population and literacy data from REST Countries, CountriesNow and the World Bank. Deployed to Netlify.

## Commands

- `npm install`: install (`package-lock.json` is committed).
- `npm run dev`: Vite dev server with `--host`. Serves `dummy-response.json` instead of calling REST Countries, so no key is needed.
- `npm run build`: production build to `dist/`. Real data needs `VITE_RESTCOUNTRIES_API_KEY` in the environment, because the key is bundled into the client.
- `npm run preview`: serve `dist/` locally.
- `npm run lint`: `eslint .` (flat config in `eslint.config.js`). Currently 0 errors and 4 existing `react-refresh` warnings in `src/main.jsx`.

No test suite exists.

## Layout

- `src/main.jsx`, `src/App.jsx`: entry and routing. `App.jsx` keeps filters, sort and view in the URL query string.
- `src/components/`: `Country-List`, `Country`, `Country-Filters`, `Country-States`, `Country-Population`, `Country-Literacy`, `Population-Details`, `Flag`, `Page-Header`, `ErrorBoundry`.
- `src/api/`: one client per data source: `restcountries.js`, `countriesnow.js`, `worldbank.js`.
- `src/utils/`: `country-filters.js`, `format-population.js`.
- `dummy-response.json`: dev-only sample data, loaded only when `import.meta.env.DEV` is true.
- `public/_redirects`: SPA routing on Netlify.
- `.github/workflows/deploy.yml`: validates the REST Countries key, builds and deploys `dist` to Netlify on push to `master`.

## Rules

- Keep filter, sort and view state in URL search params so filtered views can be shared.
- `VITE_RESTCOUNTRIES_API_KEY` must allow the app's origin (CORS allow-list at restcountries.com). Never hard-code or commit a key. `.env` and `.env.local` are gitignored.
- Keep the hyphenated component file names (`Country-List.jsx`) used across `src/components`.
- Deploy only from `master` through the workflow. The workflow fails before building if the key is missing or rejected.

## Done means

- `npm run lint` passes with no errors.
- `npm run build` passes. CI's build step needs the key set, so a build without it fails there by design.
- For UI or routing changes, check the affected view in `npm run dev` (it uses the dummy data).
