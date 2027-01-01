# Clay recipe: OFAC & EU sanctions screening

**Free during launch.** The Actor `deepsilver/ofac-sanctions-screening` runs on pay-per-usage (only Apify platform usage). If paid pricing is added later, Apify gives at least 14 days' notice.

## Goal
Check company or person names in a Clay table against the official US Treasury OFAC SDN list (with aliases) and the EU Consolidated Financial Sanctions list, and flag possible matches with a 0-100 score.

## Steps
1. Open your Clay table of companies or people.
2. Add a column, then **Enrichments**, then **HTTP API**.
3. Configure:
   - **Method:** POST
   - **Endpoint:** `https://api.apify.com/v2/acts/deepsilver~ofac-sanctions-screening/run-sync-get-dataset-items?timeout=300`
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_APIFY_TOKEN>`
     - `Content-Type`: `application/json`
   - **Body (JSON):**
     ```json
     {
       "names": ["{{Company Name}}"],
       "minMatchScore": 80,
       "lists": ["OFAC", "EU"]
     }
     ```
     Replace `{{Company Name}}` with your name column.
4. Run the column on a few rows. The response is an array of result rows, best match first.
5. Add formula columns:
   - `{{HTTP API}}[0].matched` : true if there is a possible match
   - `{{HTTP API}}[0].matchScore` : 0-100 score
   - `{{HTTP API}}[0].listSource` : OFAC or EU
   - `{{HTTP API}}[0].listedName` : primary name on the list
   - `{{HTTP API}}[0].matchedName` : the name or alias that matched
   - `{{HTTP API}}[0].programs` : sanctions programs
   - `{{HTTP API}}[0].sourceUrl` : official record link
6. Add a text column `Sanctions review` with a formula such as `{{HTTP API}}[0].matched ? "Review" : "Clear"`.

## Screening several names in one call
To save runs, send several names at once from n8n or the API:
```json
{ "names": ["Rosneft", "Apple Inc.", "Vladimir Putin"], "minMatchScore": 80 }
```
Each input name gets its own rows (`queryName`), including a `matched: false` row when clear.

## Tips
- Raise `minMatchScore` to 90 to see only very close matches; lower it to 70 to review weaker candidates.
- Use `"lists": ["OFAC"]` or `"lists": ["EU"]` to screen one list only.
- A name match is not proof of a sanctions listing. Review the official record before acting.
