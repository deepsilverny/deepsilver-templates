# Clay recipe: CMS NPI healthcare provider & clinic leads

**Free during launch.** The Actor `deepsilver/npi-provider-leads` runs on pay-per-usage (only Apify platform usage). If paid pricing is added later, Apify gives at least 14 days' notice.

## Goal
Pull healthcare providers and clinics from the official CMS NPI Registry into a Clay table, with NPI, specialty, practice phone, fax, address, and the authorized official (contact person) for organizations.

## Steps
1. Create a new Clay table.
2. Add a column, then **Enrichments**, then **HTTP API**.
3. Configure:
   - **Method:** POST
   - **Endpoint:** `https://api.apify.com/v2/acts/deepsilver~npi-provider-leads/run-sync-get-dataset-items?timeout=300`
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_APIFY_TOKEN>`
     - `Content-Type`: `application/json`
   - **Body (JSON):**
     ```json
     {
       "enumerationType": "NPI-2",
       "taxonomyDescription": "Dentist",
       "states": ["NJ"],
       "maxItems": 100
     }
     ```
4. Run the column on one row. The response is an array of providers.
5. Pull fields out of the array with formula columns, for example for the first provider:
   - `{{HTTP API}}[0].npi`
   - `{{HTTP API}}[0].organizationName`
   - `{{HTTP API}}[0].authorizedOfficialName`
   - `{{HTTP API}}[0].authorizedOfficialTitle`
   - `{{HTTP API}}[0].practicePhone`
   - `{{HTTP API}}[0].practiceCity`
   - `{{HTTP API}}[0].primaryTaxonomyDesc`
   - `{{HTTP API}}[0].npiRegistryUrl`
6. To get one row per provider, export the Apify dataset as CSV (**Dataset**, then **Export**, then **CSV**) and import that CSV into Clay.

## Tips
- Use `enumerationType`: `"NPI-1"` for individual doctors and therapists (fields `firstName`, `lastName`, `credential`), or `"NPI-2"` for clinics and practices.
- Change `taxonomyDescription` to target a specialty, e.g. `"Physical Therapist"`, `"Family Medicine"`, `"Chiropractor"`.
- Use `cities` (e.g. `["Newark"]`) or `postalCodes` (e.g. `["070*"]`) to narrow a territory.
- Keep `maxItems` modest (25 to 500) so the synchronous call finishes before Clay times out. For bigger pulls, run the Actor in Apify and import the CSV.
