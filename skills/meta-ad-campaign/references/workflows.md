# Workflows after the click

Built in GoHighLevel. The logic works in any CRM with triggers, tags and tasks.

## 1. New sign-up
**Trigger:** webhook from the landing page form.
Create the contact, add the opt-in tag, remove the "partial" tag, send the welcome email and SMS.

## 2. Enrichment and routing
**Trigger:** webhook from your enrichment step.
Save the research as a note, alert Slack, then branch:

| Lead | Next step |
|---|---|
| Opted in and hiring now | Assign, create opportunity, create call task |
| Opted in | Create opportunity |
| Half-finished form, phone verified | Assign, call task, wait 25 minutes, follow-up email if they haven't finished |
| Half-finished form | Wait 25 minutes, follow-up email if they haven't finished |

Enrich in order of cost: web search first, then Apollo for gaps, then Clay for what's still missing.

## 3. Booked call
**Trigger:** appointment booked.
Send confirmation email and SMS, then move the card to Call Booked.

## Lead score used in the example

| Signal | Points |
|---|---|
| Hiring now | 35 |
| Revenue | 30 |
| Team size | 15 |
| Decision maker | 10 |
| Business email and website | 10 |

Hot is 70 and up. Warm is 45 to 69. Cold is below 45. Tune it on your own closed deals.

## Pipeline stages
New Opt-in, Active Hiring: Call Now, Call in Progress, Call Booked, Long-term Nurture, Opted Out, Deal Closed.

## Ask Claude to plan yours

```
Map my follow-up as workflows. For each one give me the trigger, every
step in order, each branch with its condition, the tags and fields it
needs, and what stops it. Flag any step that texts or calls people and
say what consent it needs.
```

## Test before launch

1. Submit the form with your own details.
2. Check the contact, tags, email, SMS, Slack alert and task.
3. Submit half the form and wait for the follow-up.
4. Book a call and check the card moves.
5. Reply STOP and confirm everything stops.
6. Delete the test contact.
