# Clay recipe: federal contract leads from SAM.gov

Use this to pull fresh federal contract opportunities (govcon leads) into a Clay table, with the buyer contact and SAM.gov link.

## Setup

1. In your Clay table, add a column and choose **Enrichments → HTTP API**.
2. Configure:
   - **Method:** `POST`
   - **Endpoint:** `https://api.apify.com/v2/acts/deepsilver~sam-gov-contract-opportunities/run-sync-get-dataset-items`
   - **Headers:**
     - `Authorization`: `Bearer <YOUR_APIFY_TOKEN>` (Apify Console → Settings → API & Integrations)
     - `Content-Type`: `application/json`
   - **Body (JSON):**

     ```json
     {
       "keywords": ["{{Keyword}}"],
       "naicsCodes": ["541511", "541512"],
       "setAsides": ["SBA"],
       "noticeTypes": ["Solicitation", "Combined Synopsis/Solicitation", "Sources Sought", "Presolicitation"],
       "postedDaysBack": 7,
       "activeOnly": true,
       "maxItems": 25
     }
     ```

     Replace `{{Keyword}}` with a column value, or remove `keywords` to use only NAICS and set-aside filters.
3. Save and run on one row first. One run returns many opportunities, so you do not need one run per row: run it once, export the dataset, and import it into Clay as rows.

## Map the result

The response is a JSON array of opportunities, newest first. Useful fields:

| Clay column | Field |
|---|---|
| Opportunity | `title` |
| Agency | `department` / `subTier` / `office` |
| Solicitation # | `solicitationNumber` |
| Notice type | `noticeType` |
| NAICS | `naicsCode` |
| Set-aside | `setAsideCode` |
| Response deadline | `responseDeadline` |
| Buyer name | `primaryContactName` |
| Buyer email | `primaryContactEmail` |
| Buyer phone | `primaryContactPhone` |
| SAM.gov link | `samLink` |

## Daily new-opportunity feed

Put the Actor on a daily Apify schedule with `postedDaysBack: 1` and `maxItems: 0`, then import each run's dataset into Clay.

## Cost

**Free during launch**: you only pay Apify platform usage for the runs. Each run streams the full SAM.gov extract once, so prefer one scheduled run per day over many small runs.
