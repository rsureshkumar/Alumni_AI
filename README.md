# Alumni360 AI — Gen Z Learners
MBA alumni intelligence and curriculum transformation dashboard

## Run locally
Unzip and open public/index.html in a modern browser, or serve the public directory:
```sh
python -m http.server 8000 --directory public
```
Open http://localhost:8000.

## Deploy to Vercel
Extract this archive into a folder. All project files are at its root.

Option A: Vercel CLI (requires Node.js and a Vercel account).
1. Open a terminal inside the extracted folder.
2. Run `npx vercel` and follow the account and project-linking prompts.
3. When ready, run `npx vercel --prod` for production deployment.

Option B: GitHub + Vercel dashboard.
1. Commit the extracted project to a new GitHub repository.
2. Import that repository into Vercel.
3. Set Framework Preset to Other. Use the project root, leave Build Command and Install Command blank, and set Output Directory to public.
4. Deploy. The included vercel.json sets the static configuration.

Official help: https://vercel.com/docs/builds/configure-a-build
CLI: https://vercel.com/docs/cli/deploying-from-cli

## Included
- 5,000 fictional alumni profiles covering five fictional institutions and cohorts from 2007–2026.
- Four global cohort filters, executive KPIs, career distributions, subject rankings, skill gaps, IPA, exploratory statistical metrics.
- Rule-based recommendations and management queries; academic workflow tracker.
- Guided text interview; keyword-based local feedback analysis.
- Synthetic internal benchmarking, KPI dictionary, CSV exports and printable reports.

## Data and limitations
The dataset is preserved from the original supplied HTML prototype and is entirely synthetic. All computed figures are demonstrations. Source is in public/data.js. The dashboard has no dependencies, API credentials, external datasets, live AI service, shared database, authentication, or production-grade institution isolation. Tracker changes and submitted demo interview answers are stored only in the current browser and persist only for that browser/origin. Local interviews do not update the synthetic cohort metrics. Do not use this public/static architecture to collect real confidential alumni information. A production version would require suitable authorization, consent, tenant isolation, verified data and validated statistical and AI services.

The Vercel ZIP is deployable as a static project. No Vercel account has been accessed or deployment performed.
