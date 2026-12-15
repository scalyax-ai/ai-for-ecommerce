# Black Friday Meta Campaign Setup: One CBO, Three Ad Sets

**How to use this**  
Fill in the launch sheet, build the audiences, then copy the campaign structure into Ads Manager.  
Launch with existing customers capped at 25% of the campaign budget, then use the review rules below.

## 1. Complete your launch sheet

| Input | Your setting |
|---|---|
| Campaign name | `BF_[YEAR]_Sales_CBO` |
| Selling countries | `[Countries you can deliver to]` |
| Campaign start | `[Date, time, ad account timezone]` |
| Campaign end | `[Date, time, ad account timezone]` |
| Campaign daily budget | `[Amount in account currency]` |
| Existing customer daily maximum | `[Campaign daily budget × 0.25]` |
| Offer | `[Discount, eligible products, exclusions]` |
| Discount mechanism | `[Automatic discount or code]` |
| Destination | `[Live BF collection or product page URL]` |
| Shipping promise | `[Actual dispatch and delivery terms]` |
| New customer CPA ceiling | `[Maximum affordable acquisition cost]` |
| Existing customer CPA ceiling | `[Maximum affordable repeat purchase cost]` |

Calculate CPA ceilings using the discounted order economics:

```text
Net order revenue after discount, excluding tax
− product cost
− payment fees
− fulfilment cost
− shipping subsidy
− expected returns, cancellations and failed delivery costs
− required contribution after advertising
= maximum affordable CPA
```

Use separate inputs for new and existing customers if their order values or costs differ. For cash on delivery, account for failed deliveries and measure delivered order economics.

Highest volume optimizes purchase volume within your budget. Your CPA ceiling is a review threshold, not a bid control in this setup.

## 2. Build your customer audiences

In **Ads Manager → Audiences → Create audience → Custom audience**, create:

| Audience name | Source and rule | Purpose |
|---|---|---|
| `PUR_Web_730D` | Website dataset, Purchase event, 730-day retention if available | Identify past purchasers |
| `PUR_List_All` | Customer list containing actual purchasers from your store | Extend customer coverage beyond website tracking |
| `PUR_Web_30D` | Website dataset, Purchase event, last 30 days | Suppress recent buyers |
| `PUR_List_30D` | Store customers with a purchase in the last 30 days | Catch recent buyers missed by website tracking |

**Check the retention field in your account.** If 730 days is unavailable for Purchase, use the longest supported window and supplement it with your purchaser list. A longer retention setting cannot recover purchase events Meta never received.

For customer lists:

1. Export purchasers from Shopify or your store platform.
2. Include supported identifiers you legitimately hold, such as email and phone.
3. Deduplicate records and map the fields in Meta’s upload flow.
4. Use purchaser lists rather than a general newsletter subscriber list.
5. Refresh the lists before launch and during the sale. A static upload does not automatically add new buyers.

Use these audience combinations:

```text
ALL_CUSTOMERS =
PUR_Web_730D OR PUR_List_All

RECENT_CUSTOMERS =
PUR_Web_30D OR PUR_List_30D

EXISTING_CUSTOMERS_ELIGIBLE =
ALL_CUSTOMERS excluding RECENT_CUSTOMERS

NEW_CUSTOMER_ELIGIBLE =
Selling market excluding ALL_CUSTOMERS and RECENT_CUSTOMERS
```

Customer matching is incomplete. These exclusions reduce returning customer delivery, but they cannot guarantee every purchase is from a first-time buyer. Verify first purchase status in your store.

## 3. Create the campaign

Choose a Sales campaign setup that exposes three ad sets, customer exclusions and ad set spending limits.

| Setting | Selection |
|---|---|
| Objective | Sales |
| Buying type | Auction |
| Budget location | Campaign |
| Advantage+ campaign budget / CBO | On |
| Budget type | Daily |
| Campaign budget | Your launch-sheet amount |
| Bid strategy | Highest volume |
| Conversion location | Website |
| Dataset | The store’s active purchase dataset |
| Conversion event | Purchase |
| Performance goal | Maximize number of conversions |
| Attribution setting | The same supported setting across all three ad sets |
| Placements | Advantage+ placements, with suitable creative crops |
| Schedule | Your actual offer dates |

Meta’s campaign budget distributes spend between ad sets. Ad set maximums let you constrain that allocation. [Meta campaign budget guidance](https://en-gb.facebook.com/business/ads/meta-advantage-plus/budget)

Do not set separate budgets for the two new customer ad sets.

## 4. Build exactly three ad sets

| Ad set | Audience | Creative | Spending rule |
|---|---|---|---|
| `01_Existing_BF_All` | Past purchasers plus purchaser lists, excluding last 30-day buyers | All approved BF creative | Maximum starts at 25% of campaign daily budget |
| `02_New_BF_Offer` | Selling market, excluding all known customers | Offer-led static ads | No ad set minimum or maximum |
| `03_New_BF_Proven` | Same prospecting audience and exclusions as ad set 02 | Top five evergreen winners with a BF banner | No ad set minimum or maximum |

### Ad set 01: Existing customers

1. Include `PUR_Web_730D` and `PUR_List_All` using **OR** logic.
2. Exclude `PUR_Web_30D` and `PUR_List_30D`.
3. Use customer inclusion as a firm audience restriction. If the interface treats custom audiences as suggestions, switch to an available setup that preserves customer-only delivery.
4. Add every approved BF asset from the offer and proven creative groups.
5. Open **Budget & schedule → Ad set spending limits**, or the equivalent control.
6. Set the maximum to `campaign daily budget × 25%`.
7. Leave the minimum unset.

If Meta asks for a currency amount, enter the calculated amount. Match the limit’s period to your daily budget.

The maximum is a ceiling. Meta may spend less. If you change the campaign budget, recalculate the customer maximum.

### Ad set 02: New customers, offer ads

1. Set the countries you serve and any genuine age or product restrictions.
2. Keep targeting broad within those boundaries.
3. Exclude all four purchaser audiences.
4. Apply exclusions as audience controls, not suggestions. If your account exposes customer acquisition controls elsewhere, verify the effective exclusions in the published setup.
5. Add only offer-led statics.
6. Leave ad set minimums and maximums unset.

Non-buying website visitors and social engagers remain eligible. “New customer” means someone who has not purchased, not necessarily someone who has never encountered your store.

### Ad set 03: New customers, proven ads

1. Duplicate ad set 02.
2. Keep its audience, exclusions, placements, attribution and optimization settings.
3. Replace the offer statics with five proven evergreen ads adapted for BF.
4. Leave ad set minimums and maximums unset.

The two prospecting ad sets intentionally share an audience. Their creative differs. This is an allocation structure, not a controlled creative experiment.

## 5. Prepare the creative

### Offer statics

Use real product photography and make the offer readable on a phone.

| Element | Fill-in copy |
|---|---|
| Main headline | `[Discount]% off [eligible products]` |
| Supporting line | `[Verified product benefit]` |
| Offer mechanic | `[Automatically applied at checkout / Use code CODE]` |
| Deadline | `Ends [date, time, timezone]` |
| CTA | `Shop Now` |

**Paste-ready primary text:**

```text
Black Friday: get [discount]% off [eligible products].

[One verified product benefit.]

[Automatic discount instructions or code.]
Offer ends [date, time, timezone]. [Material exclusions or minimum spend.]
```

Only use the post’s “25% off” example if that is your actual offer.

Check that the ad, landing page, cart and checkout all show the same terms. Keep essential text away from placement overlays and inspect every preview.

### Five evergreen winners with a BF banner

Select five ads using purchase performance from a consistent recent reporting window.

For each candidate, record:

```text
Ad name:
Reporting dates:
Spend:
Purchases:
CPA:
Purchase ROAS:
Product availability:
Reason to retain:
```

Favor ads with meaningful purchase evidence and acceptable economics. Click-through rate alone does not establish a winner.

For each selected ad:

1. Preserve its main hook, product demonstration and verified claims.
2. Add a readable banner: `BLACK FRIDAY | [Actual offer]`.
3. Update the primary text, headline and destination to match the sale.
4. Export suitable placement versions.
5. Preview the finished ad on mobile.

If you have fewer than five proven ads, use the proven ads you have. Do not label untested creative as a winner.

## 6. Run the launch checks

- [ ] Complete a test checkout and confirm the discount works.
- [ ] Check stock, product variants, shipping charges and sale eligibility.
- [ ] Verify Purchase events carry the correct value and currency.
- [ ] If Pixel and Conversions API both send purchases, verify deduplication.
- [ ] Confirm existing customer inclusion is restrictive.
- [ ] Confirm recent buyers are excluded from ad set 01.
- [ ] Confirm all known customers are excluded from ad sets 02 and 03.
- [ ] Confirm the customer maximum equals 25% of campaign daily budget.
- [ ] Confirm both prospecting ad sets have no spending limits.
- [ ] Check the end time against the ad account timezone.
- [ ] Preview all placements and test every destination.

Add tracking parameters to each ad:

```text
utm_source=meta&utm_medium=paid_social&utm_campaign=bf_[year]&utm_content=[adset_name]_[creative_name]
```

## 7. Review spend and customer acquisition

Use the same reporting period and attribution settings when comparing ad sets.

| Metric | What it tells you |
|---|---|
| Spend by ad set | Where Meta allocated budget |
| Purchases and CPA | Attributed purchase efficiency |
| Purchase value and ROAS | Attributed revenue efficiency |
| Existing customer spend ÷ campaign spend | Actual retention spend share |
| Store first-time customers | Whether the sale is acquiring customers |
| Spend across ad sets 02 and 03 ÷ attributed first-time customers | New customer CPA, where attribution is available |
| Contribution after advertising | Whether discounted orders remain worthwhile |
| Cancellations, returns and delivery success | Whether reported purchases become profitable orders |

Do not divide Meta spend by all store first-time customers and present it as Meta-attributed CPA. Label that calculation as blended if it includes other channels.

### When to raise the existing customer limit

Raise it only when all of these are true:

- The ad set is reaching its current maximum.
- CPA is below your existing customer ceiling after allowing for reporting delay.
- Results reflect enough purchases to support a decision.
- Discounted orders meet your contribution requirement.
- The additional retention allocation still fits your acquisition priority.

Choose and record the next cap before editing:

```text
Campaign daily budget:
Current customer maximum:
Proposed customer maximum:
Proposed maximum as % of campaign budget:
Reporting period reviewed:
Purchases:
CPA:
Contribution check:
Reason for change:
Next review time:
```

Make one change, log its time, then review delivery after it has had time to respond.

### When to hold or reduce it

| Situation | Action |
|---|---|
| Customer ad set is below its maximum | Keep the limit. Raising it will not create demand. |
| Customer ad set reaches its maximum but CPA is weak | Keep or reduce the limit. Review creative and economics. |
| CPA looks strong on very few purchases | Hold until the result is more reliable. |
| Revenue looks strong but contribution is poor | Reduce exposure or fix the offer economics. |
| Prospecting CPA is above its ceiling | Check exclusions, tracking, checkout and creative before increasing spend. |
| One prospecting ad set receives little spend | Check approval and delivery eligibility. Do not force an equal split just to make spend look balanced. |

Review at planned checkpoints and after material changes. Avoid repeated edits based on a few hours of noisy results.

## 8. Close the sale cleanly

1. Stop the campaign when the advertised offer ends.
2. Check scheduled ads and automated rules for anything that could restart it.
3. Remove expired BF banners before reusing the ads.
4. Reconcile first-time customers, repeat customers, refunds and delivered orders.
5. Record the final acquisition cost and contribution after advertising.

The starting rule stays simple: **one campaign budget, highest volume, three ad sets, with existing customers capped at 25% until performance justifies more.**
