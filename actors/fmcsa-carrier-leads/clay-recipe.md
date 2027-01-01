# Clay recipe: FMCSA new trucking carrier leads

**Free during launch.** The Actor `deepsilver/fmcsa-carrier-leads` runs on pay-per-usage (only Apify platform usage).

## Goal
Pull newly registered US trucking carriers (last 30 days, 2+ power units) into a Clay table with phone, email, officer, fleet size, and SAFER link.

## Steps
1. Create a new Clay table.
2. Add a column, then **Enrichments**, then **HTTP API**.
3. Configure:
   - **Method:** POST
   - **Endpoint:** `https://api.apify.com/v2/acts/deepsilver~fmcsa-carrier-leads/run-sync-get-dataset-items?timeout=300`
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_APIFY_TOKEN>`
     - `Content-Type`: `application/json`
   - **Body (JSON):**
     ```json
     {
       "states": ["NJ"],
       "addedDaysBack": 30,
       "minPowerUnits": 2,
       "status": "active",
       "maxItems": 100
     }
     ```
4. Run the column on one row. The response is an array of carriers.
5. Pull fields out of the array with formula columns, for example for the first carrier:
   - `{{HTTP API}}[0].dotNumber`
   - `{{HTTP API}}[0].legalName`
   - `{{HTTP API}}[0].phone`
   - `{{HTTP API}}[0].emailAddress`
   - `{{HTTP API}}[0].companyOfficer1`
   - `{{HTTP API}}[0].powerUnits`
   - `{{HTTP API}}[0].addDate`
   - `{{HTTP API}}[0].saferSnapshotUrl`
6. To get one row per carrier, export the Apify dataset as CSV (**Dataset**, then **Export**, then **CSV**) and import that CSV into Clay.

## Tips
- Change `states` to target your territory, e.g. `["TX", "CA"]`. Remove it for all states.
- Use `carrierOperation`: `"interstate"` for interstate carriers.
- Use `hazmatOnly`: `true` for hazmat carriers.
- Use `searchName` to find carriers whose name contains a word, e.g. `"logistics"`.
- Keep `maxItems` modest (25 to 500) so the synchronous call finishes before Clay times out. For bigger pulls, run the Actor in Apify and import the CSV.
