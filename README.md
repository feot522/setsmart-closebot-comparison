# SetSmart vs CloseBot: which one fits your DMs, what the monthly bill actually adds up to, and when the CRM underneath decides it

CloseBot is the stronger buy if your leads already sit in GoHighLevel or HubSpot, or if you resell AI setting to clients under your own brand. SetSmart is the simpler buy if your pipeline is Instagram and WhatsApp DMs and you don't run a CRM at all.

The price gap is wider than the plan cards suggest. CloseBot's Core plan is $97 a month for 500 AI replies, and it needs a CRM underneath, which is another $97 a month on GoHighLevel's entry plan. SetSmart Pro is $97 a month for 1,000 messages with nothing underneath it. That single difference in architecture, not the feature lists, is what should decide your purchase.

> **The short version.** No CRM and your leads arrive as DMs: SetSmart Pro, $97/mo for 1,000 AI messages, 7-day trial. Already inside GoHighLevel or HubSpot, or selling AI setting to clients: go straight to CloseBot, test the free tier's 100 replies, then use the 7-day trial on a paid plan before your first charge.
>
> 👉 [Compare CloseBot's plans and start the 7-day trial on a paid tier](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, line by line

CloseBot sells three kinds of plan: Free, Business and Agency. Business plans are priced by a monthly ceiling on AI replies. The entry tier includes 500, the top tier goes to 100,000, and raising the ceiling buys you a lower per-message rate.

| Plan | AI replies included | Monthly | Billed yearly | Who it suits | Get it |
| --- | --- | --- | --- | --- | --- |
| Free | 100 | $0 | $0 | Testing an agent before you commit | [Start free with 100 replies](https://app.closebot.com/a?fpr=li87) |
| Business Core | 500 | $97 | $81/mo ($970/yr) | One account, low inbound volume | [Check Core's current rate](https://closebot.com/plans?fpr=li87) |
| Business, 5,000 tier | 5,000 | $297 | — | Steady inbound across several channels | [See the 5,000-reply tier](https://closebot.com/plans?fpr=li87) |
| Business, 100,000 tier | 100,000 | $997 | $9,970/yr | High volume or many client accounts | [See the top business tier](https://closebot.com/plans?fpr=li87) |
| Agency | Metered per message | Flat per-message rate, re-billed at your markup | — | Agencies reselling AI setting | [Open the Agency plan trial](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Five things the table doesn't show, all of them in CloseBot's own documentation:

- **One reply isn't always one billable unit.** A message counts as one segment, unless the Agent Node is switched on. With the Agent Node you're billed token costs instead, so a single message can consume several segments.
- **Business overage runs at a 2x rate** and is drawn from a prepaid wallet. The base per-message rate isn't printed on the plan cards, which makes a heavy month hard to price in advance.
- **The free tier has a hard cap** at 100 replies, then $0.08 per message past it.
- **There are no refunds.** The safety net is the free tier plus a 7-day trial on any paid plan.
- **The CRM is not included.** More on that below.

## The setup detail that explains everything else

CloseBot doesn't connect to Instagram or WhatsApp itself. It connects to a CRM, and the documented setup is two steps inside that CRM: connect the sub-account through LeadConnector, then build a workflow with a Customer Replied trigger and a webhook action pointing at CloseBot's endpoint. After that, every inbound message on a channel your CRM has connected gets an answer.

The channel list in CloseBot's setup docs (SMS, live chat, email, Instagram DM, WhatsApp, Messenger) is the CRM's channel list, not CloseBot's. It answers wherever your CRM is already listening. If your Instagram DMs aren't wired into GoHighLevel, CloseBot has nothing to answer on.

SetSmart takes the other route. It connects to Instagram, WhatsApp and Messenger through Meta's APIs directly, and the DM-side mechanics sit in the same product: comment-to-DM triggers, story replies, follow-ups, voice notes, in-chat booking to Calendly, Cal.com, GoHighLevel or iClosed.

What that means in practice:

- **No CRM:** CloseBot's free plan still costs you a GoHighLevel subscription before it answers a single message. The $0 tier is only free if you already pay for the platform.
- **With a CRM:** SetSmart becomes a second inbox in a second tab, with a second set of conversation history.

## What the monthly bill actually adds up to

At the entry tier, the two routes are not close, and the reason is the subscription sitting under CloseBot.

|  | CloseBot route | SetSmart route |
| --- | --- | --- |
| Software | Core $97 + GoHighLevel from $97 | Pro $97 |
| AI replies included | 500 | 1,000 |
| Month to month | $194/mo, about $2,328 in year one | $97/mo, $1,164 in year one |
| With annual billing on the AI tool | $81 + $97 = about $178/mo, $2,134 in year one | $970/yr for 12 months |

Two caveats that matter more than the totals. First, GoHighLevel is priced monthly in both rows because its annual discount isn't part of this comparison. Second, CloseBot's Core tier includes 500 replies, so at 1,000 replies a month you're either paying overage at the 2x rate or moving up a tier, and the bill climbs from there.

If you already pay for GoHighLevel, the arithmetic flips. Your marginal cost for CloseBot is $97 a month, the same as SetSmart Pro, and you get an agent that reuses channels, contacts and calendars you've already set up. That's the case CloseBot is genuinely built for, and it's why agencies running client sub-accounts tend to end up there rather than adding a DM-only tool alongside.

👉 [Check CloseBot's Core tier and the yearly rate before you compare totals](https://closebot.com/plans?fpr=li87)

## Where SetSmart is the better buy

SetSmart's advantage is that it's the whole stack. Its plans are priced per AI message, and a template or mini-model reply counts as half a message, which stretches the allowance further than the headline number suggests.

- **Light:** $25/mo for 250 AI messages, or $250 a year. It's a hard cap with no top-ups, billed the day you sign up, and there's no trial on this tier.
- **Pro:** $97/mo for 1,000 AI messages, or $970 a year, with a 7-day trial. Overage is $100 per 1,000.
- **Scale:** $297/mo for 4,000 messages, $2,970 a year, overage $70 per 1,000.
- **Enterprise:** $797/mo for 15,000 messages, overage $40 per 1,000.

White-label workspaces start at Pro. Comment-to-DM, voice notes and image understanding are in the product from the $25 tier. There's no free plan, so the cheapest way to test it is the 7-day trial on Pro or Scale.

The Light tier deserves a warning: 250 messages with no top-up option means a good month becomes a stalled inbox. If you're anywhere near that volume, Pro is the real entry point, and the $72 difference buys you four times the allowance and a trial.

## Pick by situation, not by feature count

- **You already run GoHighLevel or HubSpot.** CloseBot. The channels, contacts and calendars are already there, and the marginal cost is one subscription.
- **You sell AI setting to clients.** CloseBot's Agency plan. Per-message cost, white-label client portal, unlimited seats, and re-billing at your own markup is the product, not an add-on.
- **You need property data, drive-time checks, in-chat Stripe collection or HIPAA-ready configuration.** CloseBot. These are built in and no DM-native tool matches them.
- **You're a coach or creator with DMs only, around 1,000 replies a month.** SetSmart Pro at $97. One bill, one inbox, trial included.
- **You're under 250 replies and want the lowest entry price.** SetSmart Light at $25, if you can live with a hard cap and no trial.
- **You want to test CloseBot without a CRM.** Don't. The free tier answers nothing until a CRM is connected.

## FAQ

**Can CloseBot connect to Instagram directly?**
Not on its own. It replies on channels your CRM has connected, and Instagram DM is one of them if your CRM is listening there. Story-reply funnels, comment-to-DM and keyword triggers happen in the CRM or in another tool, not inside CloseBot.

**Is the free plan enough to run on?**
For a first test, yes: 100 AI replies a month at no cost, then $0.08 per message. For a live business, no. It's a trial with a longer shelf life, and it still requires the CRM underneath.

**What counts as one message?**
One segment per reply, unless the Agent Node is on, in which case token billing applies and a single message can cost several segments. If you plan to lean on the Agent Node with lots of tools and long instructions, model your costs on segments rather than messages.

**Is there a refund?**
No. CloseBot doesn't refund, so use the 7-day trial on a paid plan and the free tier to settle the question before you're charged. SetSmart has no refund policy listed either, and its Light tier is billed immediately with no trial, so the same advice applies there.

**Do I have to migrate contacts to switch?**
No. CloseBot works on the contacts and conversations already in your CRM, so there's nothing to import. Moving the other way, from a CRM setup to a DM-only tool, means rebuilding triggers and follow-ups in the new product.

👉 [Start on CloseBot's free tier, then use the 7-day trial to measure your real reply volume](https://app.closebot.com/a?fpr=li87)

## Before you pay

Confirm two numbers. What your CRM costs you today, because that decides whether CloseBot is a $97 decision or a $194 one. And what counts as a message on the plan you're buying, because a segment-based bill and a reply-based bill diverge fast once follow-ups and long instructions enter the picture.

If both answers point to a CRM you already run, the free tier and the 7-day trial will tell you more in a week than any comparison table can.

👉 [See CloseBot's full plan lineup and start the trial](https://closebot.com/plans?fpr=li87)
