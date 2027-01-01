# Clay recipe: EU public tender leads from TED

Use this to pull fresh EU public procurement notices (tenders) into a Clay table, with the buyer, country, deadline, estimated value and TED link.

## Setup

1. In your Clay table, add a column and choose **Enrichments → HTTP API**.
2. Configure:
   - **Method:** `POST`
   - **Endpoint:** `https://api.apify.com/v2/acts/deepsilver~eu-ted-tenders/run-sync-get-dataset-items`
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
     - `Content-Type`: `application/json`
   - **Body (JSON):**

     ```json
     {
       "keywords": ["{{Keyword}}"],
       "buyerCountries": ["DEU", "FRA", "NLD"],
       "cpvCodes": ["72"],
       "noticeTypes": ["contract-notice"],
       "publishedDaysBack": 7,
       "maxItems": 25
     }
     ```

     Replace `{{Keyword}}` with a column value, or remove `keywords` to use only country, CPV and notice type filters.
3. Save and run on one row first. One run returns many notices, so you do not need one run per row: run it once, export the dataset, and import it into Clay as rows.

## Map the result

The response is a JSON array of notices, newest first. Useful fields:

| Clay column | Field |
|---|---|
| Tender | `title` |
| Publication number | `publicationNumber` |
| Buyer | `buyerName` |
| Buyer country | `buyerCountry` |
| Published | `publicationDate` |
| Deadline | `deadlineDate` |
| Notice type | `noticeType` |
| CPV codes | `cpvCodes` |
| Estimated value | `estimatedValue` |
| Currency | `currency` |
| TED link | `tedUrl` |
| PDF link | `pdfUrl` |

## Daily new-tender feed

Put the Actor on a daily Apify schedule with `publishedDaysBack: 1`, `noticeTypes: ["contract-notice"]` and `maxItems: 0`, then import each run's dataset into Clay.

## Cost

**Free during launch**: you only pay Apify platform usage for the runs. Prefer one scheduled run per day over many small runs.
