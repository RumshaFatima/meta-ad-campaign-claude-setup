# Building in Meta from Claude

The Meta Ads connector (MCP) lets Claude read and build in your ad account. Tool names can change, so check the list in your session first.

## Connect

1. In Claude's connector settings, connect Meta Ads and sign in.
2. Grant access only to the ad account and page you need.
3. Ask Claude to list your ad accounts, and confirm the right one by name.

## Look before you build

| Ask Claude for | Tool |
|---|---|
| Your ad accounts and pages | `ads_get_ad_accounts`, `ads_get_ad_account_pages` |
| What's already running | `ads_get_ad_entities` |
| Saved audiences | `ads_get_ad_account_custom_audiences` |
| Pixel health and events | `ads_get_datasets`, `ads_get_dataset_quality` |
| Competitor ads | `ads_library_search` |

## Build, everything paused

| Step | Tool | Decide |
|---|---|---|
| 1. Audiences | `ads_create_custom_audience` | Customers, leads, site visitors. Then a lookalike |
| 2. Campaign | `ads_create_campaign` | One objective. Leads or sales |
| 3. Ad sets | `ads_create_ad_set` | Audience, budget, dates, conversion event |
| 4. Media | `ads_creative_upload_media` | Videos and images |
| 5. Creatives | `ads_create_creative` | Text, headline, link, button |
| 6. Ads | `ads_create_ads` | One creative per ad |
| 7. Preview | `ads_get_ad_preview` | Check feed, stories and reels |

Launch only after a clear yes: `ads_activate_entity`.

## The example structure

| | Cold | Warm |
|---|---|---|
| **Who** | US, ages 30 to 65, 1% lookalike of clients | CRM contacts, qualified leads, site visitors |
| **Left out** | Existing clients and leads | |
| **Budget** | $50 a day | $10 a day |
| **Ads** | 2 videos, 2 statics | 1 video, 2 statics |
| **Goal** | Sign-up on the landing page | Same |

Treat these as an example, not a recommendation.

## Names you can read later

`GOAL | Offer | AUDIENCE | $ per day` for campaigns. `C1 | Video Hook Name | COLD` for ads.

## First review

Wait until each ad has had a fair share of the budget. Then ask:

```
Pull spend, link clicks, cost per click, sign-ups and cost per sign-up
for each ad since launch. Compare with my target cost per lead. Tell me
what the data can't tell us yet. Suggest one change and don't make it.
```

Check sign-ups against the CRM. Meta's count and yours rarely match exactly.

## Common problems

- **No conversions showing:** test the form and check the Pixel event fires once.
- **Rejected ad:** read the reason, fix the claim, resubmit. Don't duplicate the ad to get around it.
- **Two events firing:** keep one conversion event per form.
