# Meta Ad Campaign: Claude Setup

How I plan, build, launch and follow up on a Meta ad campaign with Claude. You get the skill, the ads, the videos and the GoHighLevel workflows behind it.

The live example is the **Staffing Audit 2027** campaign for RepStack: a free one-hour course for agency owners, CEOs and founders doing $1M+ a year.

**Created by Rumsha Fatima**, Director Marketing at RepStack

## Watch the full walkthrough

https://github.com/user-attachments/assets/40202480-1890-44da-85eb-a2743039d594

Six minutes: ads, landing page, sign-up form, lead scoring and follow-up. Shown with a test contact. Real company names are covered.

## How it fits together

```mermaid
flowchart LR
  A[Claude<br/>angles, hooks, copy] --> B[Creatives<br/>video and static]
  B --> C[Meta Ads connector<br/>paused campaign]
  C --> D{Your approval}
  D --> E[Landing page<br/>form and Pixel]
  E --> F[GoHighLevel<br/>contact, email, SMS]
  F --> G[Enrichment<br/>and lead score]
  G --> H[Slack alert<br/>and call task]
  H --> I[Booked call]
```

| | |
|---|---|
| **Tech stack** | Claude skill, Meta Ads connector (MCP), landing page with form, Meta Pixel, GoHighLevel workflows, webhooks |
| **Tools** | Meta Ads Manager, GoHighLevel, Apollo, Clay, Perplexity, Firecrawl, Slack |

## Use the skill

1. Download this repo and zip the folder [`skills/meta-ad-campaign`](skills/meta-ad-campaign).
2. Upload the zip to Claude as a skill.
3. Connect Meta Ads in Claude's connector settings.
4. Paste this:

```
Use the meta-ad-campaign skill. Interview me about my business first,
up to three questions at a time. Don't write ads until I've answered.
Create everything paused, and show me the plan before you touch my ad
account.
```

> **Customize it for your business.** The skill knows nothing about your offer, buyers or proof. Skip the interview and the ads come out generic.

| Part | What it covers |
|---|---|
| [SKILL.md](skills/meta-ad-campaign/SKILL.md) | The process and the approval gates |
| [Setup questions](skills/meta-ad-campaign/references/setup-questions.md) | The interview that makes it yours |
| [Creatives](skills/meta-ad-campaign/references/creatives.md) | Hooks, video scripts, static ads |
| [Meta Ads MCP](skills/meta-ad-campaign/references/meta-ads-mcp.md) | Building the campaign from Claude, step by step |
| [Workflows](skills/meta-ad-campaign/references/workflows.md) | What happens after someone signs up |

## The creatives

One message, three openings. Each video tests one idea.

**Hook A: Who's the red player on your team?**

https://github.com/user-attachments/assets/ab7fd71c-eccd-49cd-ad30-5cc75523f3a0

**Hook B: Would you rehire your whole team for 2027?**

https://github.com/user-attachments/assets/578d4b77-3f86-4a22-a6fc-0dd401834c3f

**Hook C: You audit your ad spend. Not your payroll?**

https://github.com/user-attachments/assets/c464b45d-6af0-48d4-b602-8c2c753fd499

| Would you rehire everyone? | Who are you overpaying? | The team that got you to $1M |
|---|---|---|
| ![Dark ad with the headline Would You Rehire Everyone](ads/would-you-rehire.jpg) | ![Blue ad with the headline Who Are You Overpaying](ads/who-are-you-overpaying.jpg) | ![White ad listing three audit steps](ads/three-steps.jpg) |

## The GoHighLevel workflows

Redrawn from the live workflows so every step is readable. Personal names and private values are left out.

### 1. New sign-up
![New sign-up workflow](workflows/campaign-1-new-contact.png)

### 2. Enrichment, Slack alert and routing
![Enrichment and routing workflow](workflows/campaign-2-enrichment-routing.png)

### 3. Booked call follow-up
![Booked call workflow](workflows/campaign-3-booked-call.png)

### The webinar version
The campaign also ran as a live webinar, with its own registration and reminder flow.

![Webinar registration and reminder workflow](workflows/webinar-1-registration.png)

![Webinar call task workflow](workflows/webinar-2-call-task.png)

## Use it, and give credit

The skill and its reference files are free to use and change under the [MIT License](LICENSE). Please credit:

> Based on [Meta Ad Campaign: Claude Setup](https://github.com/RumshaFatima/meta-ad-campaign-claude-setup) by Rumsha Fatima, Director Marketing at RepStack

The videos, ad designs, footage, RepStack name and logo are portfolio work and are not covered by the license. This project is not affiliated with Meta, GoHighLevel or any other vendor.
