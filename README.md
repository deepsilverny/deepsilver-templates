# DeepSilver templates

Ready-to-import n8n workflows and Clay HTTP API recipes for DeepSilver's free public-data and B2B lead Actors on Apify Store.

Apify profile: [https://apify.com/deepsilver](https://apify.com/deepsilver)

Five Actors are **Live (Free during launch)**. Three more are **Coming soon** and queued for the next Apify Store publication slot. Templates for the coming-soon Actors are included so you can import them as soon as those Store pages go live.

## Actor catalog

| Actor | Store | Status | What it pulls | n8n | Clay |
|---|---|---|---|---|---|
| ATS Hiring Signals | [deepsilver/ats-hiring-signals](https://apify.com/deepsilver/ats-hiring-signals) | Live (Free during launch) | Live jobs and company hiring-intent signals from 17,056 Greenhouse, Ashby, Workable, Recruitee, Lever, and SmartRecruiters boards (726,030+ open roles) | [n8n-workflow.json](actors/ats-hiring-signals/n8n-workflow.json) | [clay-recipe.md](actors/ats-hiring-signals/clay-recipe.md) |
| UK Visa Sponsor Register | [deepsilver/uk-visa-sponsor-register](https://apify.com/deepsilver/uk-visa-sponsor-register) | Live (Free during launch) | Official UK Home Office licensed visa sponsor register, with delta tracking for newly added, removed, and rating-changed sponsors | [n8n-workflow.json](actors/uk-visa-sponsor-register/n8n-workflow.json) | [clay-recipe.md](actors/uk-visa-sponsor-register/clay-recipe.md) |
| SEC Form D Funding Leads | [deepsilver/sec-form-d-funding-leads](https://apify.com/deepsilver/sec-form-d-funding-leads) | Live (Free during launch) | Daily SEC EDGAR Form D startup funding filings, with pooled funds excluded by default | [n8n-workflow.json](actors/sec-form-d-funding-leads/n8n-workflow.json) | [clay-recipe.md](actors/sec-form-d-funding-leads/clay-recipe.md) |
| FMCSA Carrier Leads | [deepsilver/fmcsa-carrier-leads](https://apify.com/deepsilver/fmcsa-carrier-leads) | Live (Free during launch) | Newly registered US trucking and freight carriers, including phone, email, and officers | [n8n-workflow.json](actors/fmcsa-carrier-leads/n8n-workflow.json) | [clay-recipe.md](actors/fmcsa-carrier-leads/clay-recipe.md) |
| SAM.gov Contract Opportunities | [deepsilver/sam-gov-contract-opportunities](https://apify.com/deepsilver/sam-gov-contract-opportunities) | Live (Free during launch) | Active US federal contract opportunities and contracting officer contacts | [n8n-workflow.json](actors/sam-gov-contract-opportunities/n8n-workflow.json) | [clay-recipe.md](actors/sam-gov-contract-opportunities/clay-recipe.md) |
| NPI Provider Leads | — | Coming soon | US healthcare clinics and providers from the official CMS NPI Registry | [n8n-workflow.json](actors/npi-provider-leads/n8n-workflow.json) | [clay-recipe.md](actors/npi-provider-leads/clay-recipe.md) |
| EU TED Tenders | — | Coming soon | EU public procurement tenders from the official TED Search API | [n8n-workflow.json](actors/eu-ted-tenders/n8n-workflow.json) | [clay-recipe.md](actors/eu-ted-tenders/clay-recipe.md) |
| OFAC Sanctions Screening | — | Coming soon | OFAC SDN and EU Consolidated Sanctions list KYB/AML screening | [n8n-workflow.json](actors/ofac-sanctions-screening/n8n-workflow.json) | [clay-recipe.md](actors/ofac-sanctions-screening/clay-recipe.md) |

## Quick start

You need an Apify account and an API token. Find the token in **Apify Console → Settings → API & Integrations**. Keep it as the placeholder `<YOUR_APIFY_TOKEN>` until you paste it into n8n or Clay. Never commit a real token.

### Import an n8n workflow

1. Download the Actor's `n8n-workflow.json` from this repo.
2. In n8n, open **Workflows**, then **Import from File**, and select that JSON file.
3. Open the HTTP Request node that calls Apify.
4. Set **Authentication** to **Header Auth**:
   - **Name:** `Authorization`
   - **Value:** `Bearer <YOUR_APIFY_TOKEN>`
5. Save the credential, then run the workflow.

The HTTP Request node posts to `https://api.apify.com/v2/acts/deepsilver~<actor-slug>/run-sync-get-dataset-items` and returns the Actor dataset. Workflows that include a Code or Split Out node turn that array into one n8n item per row.

### Use a Clay recipe

1. Open the Actor's `clay-recipe.md` in this repo.
2. In your Clay table, add a column and choose **Enrichments → HTTP API**.
3. Paste the recipe's method, endpoint, headers, and JSON body:
   - **Method:** `POST`
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_APIFY_TOKEN>`
     - `Content-Type`: `application/json`
4. Replace any `{{Column Name}}` placeholders with your table columns.
5. Run the column on a few rows first, then map the listed output fields.

Clay HTTP API calls are synchronous. Keep `maxItems` modest so the request finishes before Clay times out. For larger pulls, run the Actor on Apify and import the dataset CSV into Clay.

## Repository layout

```text
actors/
  ats-hiring-signals/
  uk-visa-sponsor-register/
  sec-form-d-funding-leads/
  fmcsa-carrier-leads/
  sam-gov-contract-opportunities/
  npi-provider-leads/
  eu-ted-tenders/
  ofac-sanctions-screening/
```

Each folder contains `n8n-workflow.json` and `clay-recipe.md`.

## License

MIT. See [LICENSE](LICENSE).
