# Muse for Meta Ads: Connection Prompt and Ecommerce Setup

**How to use this:** Connect your ad account, fill in the settings, then paste the prompts into Muse in order.
Run the verification at the end before relying on scheduled WhatsApp reports or approving account changes.

## 1. Connect your Meta ad account

Meta lists ad account connections as part of Muse for Small Business. You can connect services by asking Muse or opening **Settings → Connectors**. Availability depends on your account. [Meta announcement](https://about.fb.com/news/2026/09/introducing-muse-small-business/), [connector instructions](https://www.meta.com/en-gb/help/superintelligence/1687253048996149/)

Paste:

```text
Connect my Meta ad account using the official Meta connection available in Muse.

Start with reporting access. Show me the authorization flow and explain the permissions requested before I approve.

After connecting:
1. List accessible ad accounts by name and ID.
2. Ask me which single account to monitor.
3. Read its currency and reporting timezone.
4. Retrieve yesterday's spend and website purchases.
5. State the attribution setting and exact reporting dates.

Do not create, edit, pause, publish, or change budgets.

If the connection is unavailable, tell me exactly what is missing. Do not claim a connection succeeded without retrieving account data.
```

Then:

1. Complete the authorization screen using the Facebook login that has access to the business and ad account.
2. Select the intended account and review the requested permissions.
3. Confirm its ID against Ads Manager.
4. Keep reporting access wherever supported. A prompt alone does not restrict connector permissions.

**If using a custom MCP connection:** Meta publishes `https://mcp.facebook.com/ads` as its official remote ads MCP endpoint. Use it only if your Muse account supports custom connectors and accepts this server. The built-in connection is the first route to try. [Meta ads MCP server](https://ur-pk.facebook.com/business/tools/ads-mcp-server)

Do not paste your password, access token, or recovery codes into chat.

## 2. Give Muse your operating settings

Replace every bracketed field. These are your business inputs, not settings Muse should guess.

```text
Save this as my Meta ads monitoring brief. Read it back before creating any monitoring tasks.

BUSINESS
Store URL: [URL]
Products: [PRODUCTS]
Primary market: [COUNTRY]
Ad account name and ID: [NAME / ID]
Account currency: [CURRENCY]
Account reporting timezone: [TIMEZONE]
WhatsApp delivery timezone: [TIMEZONE]

ECONOMICS
Primary conversion: website Purchase
Target purchase CPA: [AMOUNT]
Break-even purchase CPA: [AMOUNT]
Monthly Meta spend plan: [AMOUNT]
Budget plan: [EVEN DAILY / PASTE DATE-BY-DATE PLAN]
Prospecting campaigns: [IDS]
Retargeting campaigns: [IDS]
Excluded campaigns or tests: [IDS / NONE]

MEASUREMENT
Attribution setting: [COPY FROM ADS MANAGER]
Conversion reporting basis: [MATCH ADS MANAGER]
Conversion maturity delay: [HOURS OR DAYS BASED ON OUR ORDER LAG]
CTR definition: link CTR
Revenue definition: Meta-attributed website purchase value
CPA definition: spend / website purchases
ROAS definition: website purchase value / spend

OPERATING RULES
Morning report: daily at 07:00 in my delivery timezone.
Monitoring checks: 07:00, 13:00, and 19:00.
Competitor scan: weekdays at 09:00.
Pacing alert: absolute deviation greater than 15%.
Quiet hours: 21:00 to 07:00.
Account changes: explicit approval required for each action.

Use account timezone boundaries for performance data.
Use delivery timezone for messages.
Never combine currencies.
Never combine incompatible attribution settings.
If a required input is blank, ask for it before activating the dependent task.

Remember the target CPA and monthly plan if persistent memory is available. Tell me if they apply only to this conversation.
```

**Set CPA from contribution margin.** Break-even CPA should reflect net order revenue minus product cost, fulfillment, shipping subsidy, payment fees, and expected refunds or failed deliveries. Target CPA should leave the profit you want.

For cash-on-delivery stores, keep Meta purchase CPA separate from delivered-order acquisition cost.

## 3. Set up WhatsApp and prove delivery

Use Muse’s available WhatsApp linking flow, if offered in your account. Then paste:

```text
Use my linked WhatsApp conversation as the destination for my Meta ads reports.

Send one test message now:
"Meta ads reporting test. Account: [ACCOUNT ID]."

Confirm:
- Whether proactive WhatsApp delivery is supported.
- Whether recurring tasks run without this chat being open.
- Which timezone each task will use.
- Any plan limits or usage costs that affect these tasks.

If WhatsApp delivery is unavailable, offer the supported notification destination and leave WhatsApp marked unconfigured.

Do not say monitoring is active until a task exists and its delivery destination has been tested.
```

Check that the message arrives on your phone. A generated message inside the setup chat is not a successful delivery test.

## 4. Install the 7am report

```text
Create a recurring task for 07:00 daily in my delivery timezone.

Read the selected Meta ad account and report yesterday versus the preceding complete day, using account timezone boundaries.

Retrieve:
- Spend
- Website purchases
- Purchase CPA
- Link CTR
- CPM
- Website purchase value
- Purchase ROAS

Calculate account ratios from totals. Do not average campaign CPAs, CTRs, or ROAS values.

For each metric, show current value and relative change.
For CTR, also show percentage-point change.
If the comparison denominator is zero, show "not comparable".
If purchases are zero, show CPA as "no purchases", not zero.

Include:
1. Account ID, dates, currency, attribution setting, and retrieval time.
2. Account totals.
3. CPA versus my target.
4. The three campaign or ad set changes that explain the largest spend or purchase movements.
5. One recommended next action, with evidence.
6. Any missing data or conversion maturity warning.

Keep the WhatsApp message under 250 words.
Label yesterday's conversion metrics provisional until the configured maturity delay has passed.
Do not change the account.

Create the task only if recurring execution is supported. Return its actual task identifier, next run, timezone, and destination. Otherwise give me this report on demand and explain the missing capability.
```

Use this message structure:

```text
META ADS | [date] | [currency]
Account: [ID] | Retrieved: [time]
Attribution: [setting]

Spend: [value] ([delta])
Purchases: [value] ([delta])
CPA: [value] ([delta]) | Target: [value]
Link CTR: [value] ([delta in pp])
CPM: [value] ([delta])
ROAS: [value] ([delta])

Main change: [evidence]
Action to review: [specific action]
Data note: [provisional / missing / complete]
```

## 5. Add creative fatigue monitoring

Frequency above 3 is a review trigger for this setup. It is not a universal failure threshold or proof that ROAS will fall.

```text
At each monitoring check, evaluate creative fatigue without making changes.

Compare the latest seven complete days with the preceding seven complete days. Evaluate prospecting and retargeting separately.

Flag a candidate when:
- Latest seven-day frequency exceeds 3.
- Link CTR has declined at least 20% relative to the previous period.
- Each period has at least 3,000 impressions.

These are initial review thresholds. Apply campaign-specific overrides only after I approve them.

For each candidate show:
- Campaign, ad set, ad name, and IDs.
- Frequency, link CTR, CPM, spend, purchases, and CPA in both periods.
- Relative CTR decline and percentage-point change.
- Whether CPA also worsened.
- Recent budget, audience, placement, offer, or creative changes if accessible.

Use frequency at the level returned by the platform. Do not sum reach or average frequency across ads.
If frequency is only available at ad set level, describe the finding as an ad set signal.

Call this "possible fatigue".
Check alternative explanations, including auction cost, audience changes, tracking problems, and landing-page problems.

Recommend one next creative test based on the affected ad's actual hook, format, or offer. If you cannot inspect the creative, say so.

Send an alert only for a new qualifying candidate or material deterioration. Do not promise advance warning before ROAS falls.
```

## 6. Find spend leaks

```text
At each monitoring check, find ad sets requiring a spend review.

Use the latest seven complete days whose conversion data has passed my configured maturity delay. Show the exact dates.

Flag:
A. Zero purchases with spend at least 3 times target CPA.
B. At least five purchases, spend at least 3 times target CPA, and CPA more than 30% above target.

Exclude my listed tests and excluded campaigns.
Separate prospecting from retargeting.

Before recommending a pause, inspect:
- Whether the object is active.
- Recent significant edits or learning status, where available.
- Conversion reporting delays.
- Tracking or checkout issues.
- Whether poor results are isolated or account-wide.

For each candidate return:
- Exact ad set ID and name.
- Spend, purchases, CPA, target CPA, and date range.
- Spend above target allowance:
  max(0, spend - purchases × target CPA).
- Evidence supporting review.
- Uncertainty and one proposed action.

Call the calculated amount "spend above target allowance". It is not proven wasted spend, financial loss, or recoverable savings.

Never describe an ad set as having "no way back".
Do not pause anything.
```

**Arithmetic example only:** At a target CPA of $25, $300 spend and six purchases produce a $50 CPA. Spend above target allowance is `$300 - (6 × $25) = $150`.

## 7. Add the 15% pacing alert

```text
At each monitoring check, evaluate month-to-date budget pacing.

Use spend from the first day of the month through the last complete account-timezone day. Exclude today's partial spend.

For an even daily plan:
Expected spend = monthly plan × completed days / days in month.

For a date-by-date plan:
Expected spend = sum of planned budgets through the last complete day.

Pacing deviation = (actual spend - expected spend) / expected spend.

Alert only when absolute deviation exceeds 15%.
If expected spend is zero, report that pacing cannot be calculated.

Include:
- Actual spend and expected spend.
- Currency gap and percentage deviation.
- Overpacing or underpacing.
- Remaining monthly budget.
- Required average daily spend for the remaining days.
- Linear projected month-end spend, labeled as a projection.
- The largest campaign contributors to the gap.

If the plan is already exhausted, state that clearly.
Do not change budgets.

Suppress repeated alerts in the same direction for 24 hours unless deviation worsens by at least five percentage points.
```

## 8. Track competitor ads

Open the [Meta Ad Library](https://www.facebook.com/ads/library/) yourself once. Select the target country, search each competitor, and copy the correct Page’s results URL.

```text
Create a weekday competitor scan at 09:00 in my delivery timezone, if browser access and recurring execution are supported.

Country: [COUNTRY]
Competitor Page names, Page IDs if available, and Ad Library URLs:
[PASTE LIST]

On the first run, save a dated baseline of accessible active ads.
On later runs, compare against that baseline.

For each observed ad record:
- Page name
- Ad Library ID and direct link
- Displayed start date
- First observed and last observed dates
- Format
- Opening hook
- Offer
- Landing-page URL
- Visible active status

Report:
1. Newly observed ad IDs.
2. Material creative or offer changes.
3. Previously observed ads no longer found.
4. Three original ecommerce test ideas derived from visible patterns.

Distinguish "newly observed" from "newly launched".
Distinguish "not found" from "confirmed inactive".
Only call an ad inactive when the library explicitly supports that conclusion.

Do not infer profitability, sales, spend, or targeting from an ad remaining active.
Do not treat duplicated placements or variants as separate strategic concepts without evidence.

If a page is blocked or results are incomplete, report the coverage gap. Do not replace inaccessible observations with guesses.

Send the digest only when there are changes. Preserve the baseline if storage is available; otherwise tell me what I need to retain for the next comparison.
```

## 9. Require approval before pausing

```text
All monitoring remains read-only.

When you recommend pausing an ad set, create an approval request containing:
- A unique request ID.
- Ad account ID.
- Ad set ID and name.
- Current status.
- Exact proposed change: ACTIVE to PAUSED.
- Evidence, dates, and retrieval time.
- Expected effect and uncertainty.
- Expiry: 60 minutes after the request.

Use an approval button if the product supports one. Otherwise ask me to reply:
APPROVE PAUSE [REQUEST ID] [AD SET ID]

Only that explicit approval authorizes that specific pause.
Approval does not authorize budget changes, deletion, publishing, or pausing other objects.

Immediately before execution:
1. Re-read the object's account, ID, status, and relevant performance.
2. Check whether the approval is still valid.
3. If the facts materially changed, request fresh approval.
4. Execute only if the connector supports the action.

After execution, read back the status and report success or failure with a timestamp.
Never claim success from an attempted tool call alone.

If write access is unavailable, give me the exact object ID and manual Ads Manager steps.
```

To reverse a pause manually, locate the exact ad set ID in Ads Manager and turn it back on after checking why it was paused.

## 10. Verify the setup

Paste:

```text
Audit this setup without changing any ads.

Return a table with:
Capability | Evidence | Status | Next step

Check:
1. Correct ad account ID, currency, and timezone.
2. Yesterday's spend and purchases against a fresh retrieval.
3. Attribution setting and reporting basis.
4. Saved target CPA, break-even CPA, and monthly plan.
5. Actual morning-report task and next execution.
6. Actual monitoring tasks and next executions.
7. Successful WhatsApp test delivery.
8. Competitor baseline and storage location.
9. Approval requirements for writes.
10. Plan limits that could interrupt execution.

Use only:
VERIFIED, UNAVAILABLE, or NEEDS INPUT.

Then dry-run the morning report, fatigue review, spend-leak review, and pacing calculation now. Label these as dry runs.

Do not describe unsupported background monitoring, persistent memory, or notifications as active.
```

Compare the dry-run spend and purchase counts with Ads Manager using identical dates and attribution settings. Resolve discrepancies before trusting CPA alerts.

## 11. Keep it useful

- **First three mornings:** Check delivery time, dates, account ID, and totals.
- **Weekly:** Review whether fatigue alerts identify useful creative tests. Adjust thresholds for your purchase volume and prospecting versus retargeting.
- **Before promotions:** Update the dated budget plan, offer calendar, and CPA targets.
- **After changing targets:** Ask Muse to read back the new values and confirm which existing tasks use them.
- **If reports stop:** Check task status, connector authorization, notification destination, and usage limits. Run the morning-report prompt manually while resolving the failure.

To stop:

```text
Disable every recurring Meta ads monitoring and competitor task created by this setup. List each disabled task and verify its status.

Keep account changes disabled.
Show me how to disconnect the Meta connector.

Tell me separately whether saved business settings and competitor baselines remain in memory or storage, and how to remove them.
```
