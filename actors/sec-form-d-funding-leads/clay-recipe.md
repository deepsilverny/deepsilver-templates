# Clay recipe: SEC Form D funding leads

Use this to pull companies that recently filed an SEC Form D (private fundraising) into a Clay table.

**Free during launch.** The Actor runs on pay-per-usage; if paid pricing is added later, Apify gives advance notice (currently 14 days).

## Option A: one HTTP API column

1. Create a new Clay table with one starter row.
2. Add a column: **Enrichments > HTTP API**.
3. Configure:
   - **Method:** POST
   - **Endpoint:** `https://api.apify.com/v2/acts/deepsilver~sec-form-d-funding-leads/run-sync-get-dataset-items?clean=true&format=json`
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_APIFY_TOKEN>`
     - `Content-Type`: `application/json`
   - **Body:**

```json
{
  "daysBack": 7,
  "maxFilings": 100,
  "excludePooledFunds": true,
  "minAmountSold": 100000
}
```

4. Run the column. The response is a JSON array of filings.

## Option B: turn each filing into a row

1. Use Clay's **Write to table** / list expansion on the HTTP API response array so each filing becomes its own row.
2. Map these fields:

| Clay column | Response field |
| --- | --- |
| Company | `companyName` |
| Amount sold (USD) | `totalAmountSold` |
| Offering amount (USD) | `totalOfferingAmount` |
| Industry | `industryGroup` |
| City / State | `city` / `state` |
| Phone | `phone` |
| Executives and titles | `executiveTitles` |
| Filing date | `filingDate` |
| SEC filing | `filingUrl` |

## Useful filters

- Only bigger raises: `"minAmountSold": 1000000`
- Only tech: `"industryGroups": ["Technology"]`
- Only certain states: `"states": ["CA", "NY"]`
- Include funds too: `"excludePooledFunds": false`

## Enrich next

- Find the company domain with Clay's company lookup using `companyName` plus `city`/`state`.
- Find emails for the people in `relatedPersons` (each has `name` and `title`).
