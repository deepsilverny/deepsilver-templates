# Clay recipe: check UK visa sponsor status

Use this to check whether companies in a Clay table are licensed UK visa sponsors, and to pull their rating and routes.

## Setup

1. In your Clay table, add a column and choose **Enrichments → HTTP API**.
2. Configure:
   - **Method:** `POST`
   - **Endpoint:** `https://api.apify.com/v2/acts/deepsilver~uk-visa-sponsor-register/run-sync-get-dataset-items`
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_APIFY_TOKEN>` (find it in Apify Console → Settings → API & Integrations)
     - `Content-Type`: `application/json`
   - **Body (JSON):**

     ```json
     {
       "searchQuery": "{{Company Name}}",
       "maxItems": 10
     }
     ```

     Replace `{{Company Name}}` with your company-name column.
3. Save and run on a few rows first.

## Read the result

The response is a JSON array of sponsor records. Add formula columns:

| New column | Formula idea |
|---|---|
| Is licensed sponsor | Response array length > 0, and one `organizationName` matches the company |
| Sponsor rating | First item's `rating` (e.g. `A rating`) |
| Sponsor routes | Unique `route` values joined with ", " |
| Sponsor town | First item's `townCity` |

`searchQuery` is a substring match, so "Acme" can also return "Acme Logistics Ltd". Compare `organizationName` with the company name before marking a match.

## Find newly licensed sponsors (lead list)

Run the Actor in Delta mode on a daily Apify schedule with:

```json
{ "deltaMode": true, "changeTypes": ["added"], "maxItems": 0 }
```

Then import the run's dataset into Clay (CSV export or the Apify integration) and filter `changeType = added` to get newly licensed sponsors.

## Cost

**Free during launch**: you only pay Apify platform usage for the runs. Each lookup downloads the register once, so batch lookups with a schedule rather than one run per row when you have thousands of rows.
