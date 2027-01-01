# Clay recipe: ATS hiring signals

Use this to pull live jobs and company hiring-intent signals from public Greenhouse, Ashby, Workable, Recruitee, Lever, and SmartRecruiters career boards into a Clay table.

The Actor `deepsilver/ats-hiring-signals` ships a curated index of **17,056 live-verified company boards** across those six ATS platforms, covering **726,030+ open roles**. Leave company lists empty to run that index, or pass your own companies, domains, or career URLs.

**Free during launch.** You only pay Apify platform usage for the runs.

## Setup

1. In your Clay table, add a column and choose **Enrichments → HTTP API**.
2. Configure:
   - **Method:** `POST`
   - **Endpoint:** `https://api.apify.com/v2/acts/deepsilver~ats-hiring-signals/run-sync-get-dataset-items`
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_APIFY_TOKEN>` (find it in Apify Console → Settings → API & Integrations)
     - `Content-Type`: `application/json`
   - **Body (JSON):**

     ```json
     {
       "companies": ["{{Company Name}}"],
       "domains": ["{{Company Domain}}"],
       "outputMode": "company_signals",
       "maxCompanies": 10,
       "maxJobs": 100,
       "maxJobsPerCompany": 10,
       "includeJobDescription": false
     }
     ```

     Replace `{{Company Name}}` and `{{Company Domain}}` with your table columns. To scan the curated index instead of one account, omit `companies` and `domains`.
3. Save and run on a few rows first.

## Map the result

The response is a JSON array. Company-signal rows use `recordType = company_signal`. Job rows use `recordType = job`.

Useful company-signal fields:

| Clay column | Field |
|---|---|
| Company | `companyName` |
| ATS | `ats` |
| Open roles | `totalOpenRoles` |
| New roles in window | `newRolesInWindow` |
| Hiring surge departments | `hiringSurgeDepartments` |
| Detected tech stack | `detectedTechStack` |
| Leadership / first-hire roles | `leadershipAndFirstHireRoles` |
| Remote ratio | `remoteRatio` |
| Hiring intent score | `hiringIntentScore` |

Useful job fields:

| Clay column | Field |
|---|---|
| Job title | `title` |
| Department | `department` |
| Seniority | `seniority` |
| Location | `location` |
| Workplace type | `workplaceType` |
| Posted at | `postedAt` |
| Apply URL | `applyUrl` |
| Tech stack | `techStack` |
| First-hire signal | `isFirstHireSignal` |

Example formula columns for the first result:

- `{{HTTP API}}[0].companyName`
- `{{HTTP API}}[0].hiringIntentScore`
- `{{HTTP API}}[0].totalOpenRoles`
- `{{HTTP API}}[0].hiringSurgeDepartments`

## Useful filters

- Limit platforms: `"atsPlatforms": ["greenhouse", "ashby"]`
- Keyword match: `"keywords": ["sales", "revops"]`
- Location: `"locations": ["New York"]`
- Remote only: `"remoteOnly": true`
- Jobs only: `"outputMode": "jobs"`
- Jobs and signals: `"outputMode": "both"`
- Newly posted roles since the last run: `"onlyNewSinceLastRun": true`

## Daily hiring feed

Put the Actor on a daily Apify schedule with `onlyNewSinceLastRun: true` and `postedWithinDays: 1`, then import each run's dataset into Clay. One scheduled run is cheaper and faster than one HTTP call per row when you have a large account list.

## Cost

**Free during launch**: you only pay Apify platform usage for the runs. Keep `maxCompanies`, `maxJobs`, and `maxJobsPerCompany` modest so the synchronous Clay call finishes before timeout. For bigger pulls, run the Actor in Apify and import the CSV.
