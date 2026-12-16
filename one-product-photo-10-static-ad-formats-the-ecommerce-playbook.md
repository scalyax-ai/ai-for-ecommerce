# One Product Photo, 10 Static Ad Formats: The Ecommerce Playbook

**How to use this:** Fill in the product brief, attach your product photo, and paste one of the 10 prompts into your image tool.
Choose ideas from the 100 below, check every finished ad, then use the 30-day plan to test 20 creatives.

## 1. Prepare your source material

Use one clear product photo with the entire package visible. A front-facing photo gives you the simplest starting point.

You also need verified product information. A photo alone cannot establish ingredients, performance, reviews, delivery times, or offers.

Copy and complete this brief:

```text
PRODUCT BRIEF

Brand:
Product name:
Product page URL:
Destination URL for this campaign:
Country and language:
Currency:

Product photo: attached
Packaging details that must stay unchanged:
Brand colors:
Preferred font style:

Audience and use occasion:
Customer problem this product addresses:
Main supported benefit:

Approved product facts:
1.
2.
3.

Approved claims and their evidence:
1. Exact claim:
   Source:
2. Exact claim:
   Source:
3. Exact claim:
   Source:

Review evidence, if available:
Exact permitted quote:
Actual star rating attached to that review:
Approved attribution:
Source and permission record:
If unavailable, write NONE.

Best seller evidence, if available:
Exact ranking:
Category:
Sales channel:
Period:
Source:
If unavailable, write NONE.

Current offer:
Actual price:
Actual comparison price and basis, if applicable:
Discount code:
Offer conditions:
Offer end date, time, and time zone:
If unavailable, write NONE.

Shipping and returns:
Confirmed shipping terms:
Confirmed return terms:
Important exclusions:

Approved CTA:
Required disclosure:
Forbidden claims, words, and visual elements:
```

**Evidence rule:** If a field says `NONE`, omit it. Never ask the image model to fill missing facts.

For supplements, skincare, and other products with sensitive claims, use approved wording. Do not infer a health outcome from an ingredient list or copy claims from another brand.

## 2. Set up generation

GPT Image 2.6 supports image generation and editing. Sunburst is intended for detailed visual work; Flare supports faster iteration. For an API workflow, the Sunburst model ID is `gpt-image-2.6-sunburst`. [Official OpenAI documentation](https://developers.openai.com/api/docs/models/gpt-image-2.6-sunburst)

Recommended starting configuration for this playbook:

| Setting | Starting choice |
|---|---|
| Input | Original product photo and completed brief |
| Operation | Image edit using the product photo |
| Model | GPT Image 2.6 Sunburst, where available |
| Quality | High for final assets |
| Complexity | Medium initially; compare high for dense layouts |
| Output | PNG |
| Working layout | Portrait, 4:5 |
| Final feed export | 1080 × 1350 |
| Optional square adaptation | 1080 × 1080 |
| Optional Stories adaptation | 1080 × 1920, separately composed |

Quality and complexity are separate controls. Higher complexity can help with text and layout, but can also introduce unwanted changes. These are starting choices to test, not guaranteed optimal settings. [Official OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation)

If your interface does not expose these controls, include the composition requirements in the prompt. Inspect and export the actual file dimensions afterward.

### Keep the product accurate

1. Start each format from the original photo.
2. Use one image per generation so you can inspect each result.
3. Compare packaging against the original at full size.
4. Check logo, spelling, package shape, color, quantity, and label language.
5. If the model keeps altering packaging, generate the layout with an empty product area. Place the original product cutout into that area in Canva or Photoshop.
6. If text keeps failing, generate the background and add the approved copy manually.

For initial comparison, keep the product, offer, destination, primary text, and CTA consistent. Give each format a distinct visual structure.

## 3. The 10 paste-ready prompts

Replace bracketed fields before generating. Paste your completed product brief beneath each prompt.

All example wording below is a creative suggestion, not a claim about a real product.

### 1. The Review Ad

**Use when:** You have a genuine, permitted review that addresses a buying objection.

```text
Create one finished ecommerce static ad using the attached original product photo and the PRODUCT BRIEF below.

FORMAT: THE REVIEW AD
Output: portrait 4:5 composition, intended for export at 1080 × 1350.

Preserve the product's exact package shape, logo, colors, label language, and visible wording. Do not invent hidden sides or additional products.

Layout:
- Upper third: one short, approved benefit headline.
- Middle: one genuine review quote in large, readable type.
- Beneath the quote: the actual star rating and approved attribution supplied in the brief.
- Lower third: a large product image and one CTA.
- Use a clean background and strong contrast.

Exact visible copy:
Headline: [APPROVED BENEFIT HEADLINE]
Quote: [EXACT PERMITTED REVIEW]
Attribution: [APPROVED ATTRIBUTION]
CTA: [CTA]
Disclosure: [REQUIRED DISCLOSURE OR NONE]

Use only the supplied rating. Never turn an individual review rating into an aggregate product rating. Do not invent review counts, verified-purchase badges, names, or results.

If no genuine permitted review and rating are supplied, stop and ask for them. Do not generate a testimonial substitute.

Render only the listed copy plus unchanged packaging text. Prioritize mobile readability. Return one image.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

### 2. The Callout Ad

**Use when:** Three concrete product features explain why someone should care.

```text
Create one finished ecommerce static ad from the attached original product photo and PRODUCT BRIEF.

FORMAT: THE CALLOUT AD
Output: portrait 4:5, intended for export at 1080 × 1350.

Keep the product's logo, package shape, colors, proportions, and visible label wording unchanged.

Layout:
- Product centered, occupying approximately half the canvas height.
- One short headline at the top.
- Three clearly separated callout bubbles around the product.
- Thin leader lines point to relevant visible features.
- One CTA at the bottom.
- Use generous empty space. No overlapping bubbles.

Exact visible copy:
Headline: [HEADLINE]
Callout 1: [APPROVED FEATURE OR BENEFIT]
Callout 2: [APPROVED FEATURE OR BENEFIT]
Callout 3: [APPROVED FEATURE OR BENEFIT]
CTA: [CTA]
Disclosure: [REQUIRED DISCLOSURE OR NONE]

Keep each callout brief. Use only supplied claims. Do not invent ingredient quantities, certifications, performance numbers, scientific diagrams, or internal product details.

If a claim concerns something not visible, place it in a nearby text bubble without a diagram implying visible proof.

Render no extra copy, badges, seals, or props that imply included accessories. Return one image.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

### 3. The Best Seller Ad

**Use when:** You can substantiate a specific best seller claim, or want a large product-led headline without a ranking.

```text
Create one finished ecommerce static ad using the attached original product photo and PRODUCT BRIEF.

FORMAT: THE BEST SELLER AD
Output: portrait 4:5, intended for export at 1080 × 1350.

Preserve the exact product packaging, logo, label, colors, and proportions.

Layout:
- One oversized headline in the upper half.
- Product prominently displayed in the lower half.
- A small evidence line directly below the headline when a ranking is used.
- One CTA.
- Bold typography, simple background, no decorative clutter.

Exact visible copy:
Headline: [VERIFIED BEST SELLER CLAIM OR NON-RANKING PRODUCT HEADLINE]
Evidence line: [CATEGORY, CHANNEL, AND PERIOD OR NONE]
CTA: [CTA]
Disclosure: [REQUIRED DISCLOSURE OR NONE]

A best seller or number-one claim is allowed only if the brief supplies evidence and its scope. Do not broaden a store-level ranking into a category-wide or market-wide ranking.

If ranking evidence is NONE, use this supplied fallback headline:
[FALLBACK HEADLINE WITH NO POPULARITY CLAIM]

Do not invent sales totals, awards, stock levels, or popularity badges. Render only approved copy and unchanged packaging text. Return one image.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

### 4. The Search Ad

**Use when:** You want to connect a shopper’s question to a clear product answer.

```text
Create one finished ecommerce static ad using the attached original product photo and PRODUCT BRIEF.

FORMAT: THE SEARCH AD
Output: portrait 4:5, intended for export at 1080 × 1350.

Preserve the original product packaging and logo exactly.

Build a search-inspired graphic owned by the advertiser. Do not reproduce Google, a retailer, a publisher, or another company's interface.

Layout:
- Top: a simple search field containing the supplied shopper question.
- Middle: one clearly branded answer card.
- Visible label on the card: "From [BRAND]".
- Card includes the product photo, answer headline, short supporting line, and CTA.
- Use readable type and clear spacing.

Exact visible copy:
Search question: [SHOPPER QUESTION]
Brand label: From [BRAND]
Answer headline: [APPROVED ANSWER]
Supporting line: [VERIFIED PRODUCT FACT]
CTA: [CTA]
Disclosure: [REQUIRED DISCLOSURE OR NONE]

Do not generate fake search rankings, external listings, URLs, reviews, timestamps, or third-party endorsements. Do not imply the image is an actual search screenshot.

The search field is a visual motif within an ad, not a functioning control. Return one image with no additional text.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

### 5. The Checkout Ad

**Use when:** You want to make the product, bundle, or offer easy to understand.

```text
Create one finished ecommerce static ad using the attached original product photo and PRODUCT BRIEF.

FORMAT: THE CHECKOUT AD
Output: portrait 4:5, intended for export at 1080 × 1350.

Keep the original product packaging and logo unchanged.

Layout:
- Top headline introduces the product or offer.
- Middle: a branded shopping-cart-style summary card.
- Show the supplied product photo, exact product name, actual quantity, and actual price.
- Show a subtotal only if it can be calculated from the supplied items and prices.
- Bottom: one CTA.
- Include a visible small label: "Product preview".

Exact visible copy:
Headline: [HEADLINE]
Product name: [EXACT PRODUCT NAME]
Quantity: [ACTUAL OFFER QUANTITY]
Price: [ACTUAL PRICE AND CURRENCY]
Offer conditions: [REQUIRED CONDITIONS OR NONE]
CTA: [CTA]
Label: Product preview

Do not imply that a visitor has an existing cart, completed order, reserved item, or active payment. Do not invent shipping, tax, discounts, savings, or order numbers.

Omit totals that depend on location or customer-specific charges. Never display a fake purchase confirmation. Return one image.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

### 6. The Text Message Ad

**Use when:** A common product question deserves a simple answer.

```text
Create one finished ecommerce static ad from the attached original product photo and PRODUCT BRIEF.

FORMAT: THE TEXT MESSAGE AD
Output: portrait 4:5, intended for export at 1080 × 1350.

Preserve the exact product packaging and logo.

Create a generic chat-inspired layout with a clearly readable label:
"Illustrative product Q&A"

Layout:
- Two or three large message bubbles.
- First bubble asks the supplied shopping question.
- Second bubble answers using only verified product information.
- Optional third bubble gives the supplied practical detail.
- Product photo below the bubbles.
- One CTA at the bottom.

Exact visible copy:
Label: Illustrative product Q&A
Question: [SHOPPER QUESTION]
Answer: [VERIFIED ANSWER]
Optional detail: [VERIFIED DETAIL OR NONE]
CTA: [CTA]

Use generic speaker labels "Question" and "[BRAND]". Do not invent a named contact, customer, profile photo, testimonial, timestamp, read receipt, or messaging-app branding.

Do not make the conversation look like evidence of a real customer exchange. Use no claims beyond the brief. Return one image.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

### 7. The Bad News Ad

**Use when:** You can dramatize a routine inconvenience without inventing a threat.

```text
Create one finished ecommerce static ad from the attached original product photo and PRODUCT BRIEF.

FORMAT: THE BAD NEWS AD
Output: portrait 4:5, intended for export at 1080 × 1350.

Preserve the product's package, logo, colors, and label exactly.

Layout:
- Upper half: oversized playful headline.
- Beneath it: one short line connecting the joke to a supported benefit.
- Lower half: original product photo as the hero.
- One CTA.
- Strong typography and a restrained background.

Exact visible copy:
Headline: [PLAYFUL BAD-NEWS HEADLINE]
Supporting line: [SUPPORTED BENEFIT]
CTA: [CTA]
Disclosure: [REQUIRED DISCLOSURE OR NONE]

The joke must concern an object, hassle, or routine. It must not imply a medical diagnosis, product recall, financial threat, official warning, or personal failure.

Do not add news-company logos, emergency symbols, fabricated research, or unsupported superiority claims.

Do not imply the product replaces medication or medical care. Render only approved copy and unchanged packaging text. Return one image.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

### 8. The Handwritten Ad

**Use when:** A practical reminder or product tip can carry the concept.

```text
Create one finished ecommerce static ad from the attached original product photo and PRODUCT BRIEF.

FORMAT: THE HANDWRITTEN AD
Output: portrait 4:5, intended for export at 1080 × 1350.

Preserve the original product photo's package shape, logo, colors, and label wording.

Layout:
- A simple paper note fills most of the background.
- A short handwritten-style headline.
- One or two concise supporting lines.
- Original product photo beside or overlapping the note without covering copy.
- One CTA in clean, readable type.
- Clearly visible small label: "A note from [BRAND]".

Exact visible copy:
Label: A note from [BRAND]
Note headline: [HEADLINE]
Note body: [APPROVED PRACTICAL MESSAGE]
CTA: [CTA]
Disclosure: [REQUIRED DISCLOSURE OR NONE]

Use legible handwriting, dark ink, and generous spacing. No invented signature, customer story, personal result, handwritten review, or fake founder statement.

Do not add decorative scribbles that resemble additional words. Render only approved copy and unchanged packaging text. Return one image.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

### 9. The Editorial Ad

**Use when:** Your product has an interesting, supportable explanation.

```text
Create one finished ecommerce static ad using the attached original product photo and PRODUCT BRIEF.

FORMAT: THE EDITORIAL AD
Output: portrait 4:5, intended for export at 1080 × 1350.

Preserve the exact product packaging, logo, colors, and label wording.

Create a brand-owned editorial composition.

Layout:
- Top: "[BRAND] PRODUCT NOTES".
- Large editorial headline.
- One short explanatory deck.
- Large product image.
- One CTA.
- Use clear typographic hierarchy and ample margins.

Exact visible copy:
Masthead: [BRAND] PRODUCT NOTES
Headline: [APPROVED EDITORIAL HEADLINE]
Deck: [FACTUAL EXPLANATION]
CTA: [CTA]
Disclosure: [REQUIRED DISCLOSURE OR NONE]

Do not use another publication's name, logo, visual identity, author, endorsement, or article excerpt.

Do not invent a trend, study, expert recommendation, award, or claim that the product is taking over a market. Frame the explanation around supplied product facts.

Render no additional paragraphs or decorative pseudo-text. Return one image.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

### 10. The Last Chance Ad

**Use when:** A real offer has a real deadline.

```text
Create one finished ecommerce static ad using the attached original product photo and PRODUCT BRIEF.

FORMAT: THE LAST CHANCE AD
Output: portrait 4:5, intended for export at 1080 × 1350.

Preserve the exact original product packaging, logo, colors, and label wording.

Layout:
- Large deadline-focused headline.
- Actual offer directly beneath it.
- Exact end date, time, and time zone in readable text.
- Product photo.
- Essential offer conditions.
- One CTA.
- Plain background with strong contrast.

Exact visible copy:
Headline: [TRUTHFUL URGENCY HEADLINE]
Offer: [ACTUAL OFFER]
Deadline: [DATE, TIME, TIME ZONE]
Conditions: [ESSENTIAL CONDITIONS]
CTA: [CTA]
Disclosure: [REQUIRED DISCLOSURE OR NONE]

Do not invent scarcity, remaining stock, demand, countdowns, discount percentages, or comparison prices.

If the brief contains no genuine deadline, stop and ask for one. Do not create fake urgency.

Never imply the product disappears permanently if only the offer ends. Render only approved copy and unchanged packaging text. Return one image.

PRODUCT BRIEF:
[PASTE COMPLETED BRIEF]
```

## 4. The 100-ad idea bank

These are concept directions. Bracketed statements require your own evidence. Each section contains 10 ideas.

### Review Ad: ideas 1–10

1. **Ease of use:** A permitted review describing the setup or preparation process.
2. **Daily routine:** A review about where the product fits into a normal day.
3. **Taste or texture:** The reviewer’s exact sensory description.
4. **Material quality:** A review naming a specific material or construction detail.
5. **Fit:** A review describing fit, paired with your actual sizing guidance.
6. **Portability:** A review about carrying or storing the product.
7. **Gift experience:** A genuine review about giving the product as a gift.
8. **Cleaning:** A review describing the actual cleaning experience.
9. **Repeat purchase:** A permitted review explicitly mentioning a reorder.
10. **Objection resolved:** A review answering a common concern without removing qualifying context.

### Callout Ad: ideas 11–20

11. **What’s inside:** Three verified ingredients or materials.
12. **What’s included:** Three actual components of the purchased set.
13. **Storage details:** Verified dimensions, closure, and storage instructions.
14. **Preparation:** Three steps from the product’s real instructions.
15. **Construction:** Three visible design features.
16. **Care:** Wash, dry, and store instructions from the care label.
17. **Compatibility:** Three specifically supported devices, surfaces, or uses.
18. **Fit details:** Verified cut, fastening, and adjustment features.
19. **Pack details:** Actual size, quantity, and format.
20. **Routine convenience:** Three supported features that make the use occasion easier.

### Best Seller Ad: ideas 21–30

Use ranking language only with evidence and scope. Otherwise use the supplied non-ranking direction.

21. **Category leader:** “[Verified ranking] in [specific store category].”
22. **Period leader:** “[Verified best seller] for [documented period].”
23. **Variant leader:** “Our best-selling [verified color or size].”
24. **Bundle leader:** “Our best-selling [verified bundle category].”
25. **Channel leader:** “[Verified ranking] on our [specific sales channel].”
26. **Hero product:** “Meet [product name].”
27. **One job:** “Made for [supported use occasion].”
28. **Signature feature:** “[Verified feature], front and center.”
29. **Clear category:** “Your next [product category] starts here.”
30. **Product introduction:** “A closer look at [product name].”

### Search Ad: ideas 31–40

31. **Selection:** “How do I choose a [category]?”
32. **Size:** “Which [product] size should I buy?”
33. **Preparation:** “How do I prepare [product]?”
34. **Contents:** “What comes with [product]?”
35. **Materials:** “What is [product] made from?”
36. **Compatibility:** “Does [product] work with [supported item]?”
37. **Care:** “How do I clean [product]?”
38. **Use occasion:** “What should I pack for [relevant occasion]?”
39. **Storage:** “How should I store [product]?”
40. **Variant choice:** “Which [verified variant] fits my needs?”

### Checkout Ad: ideas 41–50

41. **Single product:** One item, exact price, no distractions.
42. **Starter set:** Actual starter bundle with its included items.
43. **Refill purchase:** Refill SKU and exact quantity.
44. **Multipack:** Actual pack count and total price.
45. **Gift set:** Real gift bundle and included packaging.
46. **Size selection:** One advertised size with the correct price.
47. **Color selection:** One advertised color with the matching product photo.
48. **Subscription:** Actual recurring price, billing cadence, and essential terms.
49. **Documented bundle saving:** Real bundle price compared with the valid separate-item total.
50. **Shipping threshold:** Actual qualifying offer and threshold, with conditions.

### Text Message Ad: ideas 51–60

Label every execution “Illustrative product Q&A.”

51. **Instructions:** “How do I use it?” followed by the approved method.
52. **Size help:** “Which size should I choose?” followed by a sizing-guide answer.
53. **Included items:** “Does it include [accessory]?” followed by the actual answer.
54. **Care:** “Can I machine wash it?” followed by the care-label instruction.
55. **Storage:** “Does it need refrigeration?” followed by the label’s guidance.
56. **Compatibility:** “Will it fit [supported model]?” followed by verified compatibility.
57. **Refills:** “Can I buy a refill?” followed by the actual refill option.
58. **Subscription:** “Can I buy it once?” followed by your real purchase choices.
59. **Returns:** “What if it doesn’t fit?” followed by accurate return terms.
60. **Preparation:** “What do I need to prepare it?” followed by the actual requirements.

### Bad News Ad: ideas 61–70

Use these only where the joke matches a supported product benefit.

61. **Storage:** “Bad news for the clutter drawer.”
62. **Reusable product:** “The disposable version has competition.”
63. **Travel organizer:** “The tangled cable pile is being reorganized.”
64. **Easy-care product:** “Your laundry routine has one less argument.”
65. **Refill format:** “The empty container has a second act.”
66. **Simple preparation:** “The complicated routine has been overruled.”
67. **Compact product:** “The overstuffed bag wants a meeting.”
68. **Meal accessory:** “The lunch-bag chaos has been put on notice.”
69. **Desk accessory:** “The desk mess has a new supervisor.”
70. **Gift set:** “The last-minute gift panic has a challenger.”

### Handwritten Ad: ideas 71–80

71. **Reminder:** “Remember to pack [product] for [use occasion].”
72. **Preparation note:** The actual preparation steps written like a kitchen reminder.
73. **Care note:** “Keep this care tip.”
74. **Packing list:** A short list of real bundle contents.
75. **Selection note:** “Check [verified measurement] before choosing your size.”
76. **Refill reminder:** “Keep the container. Add the refill,” where accurate.
77. **Gift checklist:** Who the product suits by interest or use occasion.
78. **Storage reminder:** One practical instruction from the product label.
79. **Feature note:** “The detail to look at: [verified feature].”
80. **Routine note:** “A place for [product] in your [relevant routine].”

### Editorial Ad: ideas 81–90

81. **Material explanation:** “Why we chose [verified material].”
82. **Feature explanation:** “The thinking behind [actual design feature].”
83. **Preparation guide:** “How to prepare [product], step by step.”
84. **Size guide:** “The measurements that matter.”
85. **Bundle breakdown:** “Inside the [actual bundle name].”
86. **Care guide:** “How to look after [product].”
87. **Variant guide:** “Choosing between [actual variants].”
88. **Packaging explanation:** “How the [actual refill or closure] works.”
89. **Use occasion:** “Packing [product] for [relevant occasion].”
90. **Product anatomy:** “A closer look at [visible component].”

### Last Chance Ad: ideas 91–100

Use only when the named event and deadline are real.

91. **Sale ending:** Actual discount ends at the stated time.
92. **Code expiring:** Actual code and essential redemption terms.
93. **Bundle offer ending:** Temporary bundle price expires.
94. **Gift with purchase ending:** Genuine gift offer with qualifying conditions.
95. **Shipping promotion ending:** Actual shipping promotion expires.
96. **Seasonal order cutoff:** Verified order deadline for a stated delivery commitment.
97. **Preorder closing:** Real preorder window closes.
98. **Limited ordering window:** A documented production-run order window ends.
99. **Subscription promotion ending:** Introductory subscription offer expires, with recurring terms.
100. **Early-access window closing:** Genuine early-access period ends, without implying general availability ends.

## 5. Pre-launch checklist for every ad

Use the universal checklist and the format-specific check. Any failed item sends the ad back for correction.

### Universal check

- [ ] **Product:** Package shape, SKU, size, color, quantity, logo, and label match the source photo.
- [ ] **Text:** Every visible word has been read at full size, including small print and packaging.
- [ ] **Claims:** Each factual claim maps to a source in the product brief.
- [ ] **Numbers:** Prices, percentages, quantities, ratings, dates, and measurements are verified.
- [ ] **People:** No invented customer, contact, author, signature, or testimonial appears.
- [ ] **Affiliation:** No fake retailer listing, publication endorsement, certification, or platform branding appears.
- [ ] **Included items:** Props cannot reasonably be mistaken for items included in the order.
- [ ] **Offer:** The landing page shows the same product, price, conditions, and deadline.
- [ ] **Readability:** Headline, product, CTA, and essential conditions remain readable on a phone.
- [ ] **Placement:** Every selected placement has been previewed for cropping and interface overlap.
- [ ] **Destination:** The mobile product page loads and the advertised variant can be purchased.
- [ ] **Tracking:** Campaign parameters work; purchase tracking is checked; browser and server events are deduplicated if both are used.
- [ ] **Policy:** Copy and imagery have been reviewed against the applicable Meta advertising rules for the product.
- [ ] **Record:** Final file, exact copy, source evidence, prompt, and approval are saved together.

### Format-specific check

| Format | Required check |
|---|---|
| Review | Quote, rating, attribution, and permitted use match the source. |
| Callout | Every callout is supported; arrows do not imply nonexistent components. |
| Best Seller | Ranking includes its documented category, channel, and period. |
| Search | Brand-owned answer card; no fabricated external listing or ranking. |
| Checkout | Accurate item and price; no fake cart, reservation, or purchase confirmation. |
| Text Message | Clearly illustrative Q&A; no invented real conversation. |
| Bad News | Joke does not imply a diagnosis, recall, threat, or medication replacement. |
| Handwritten | Clearly from the brand; no fabricated personal note or testimonial. |
| Editorial | Brand-owned masthead; no fake publication, author, study, or trend. |
| Last Chance | Genuine deadline and conditions; scheduled pause matches offer expiry. |

### Fix the specific defect

When requesting a revision, name the exact error and correction. For example:

> Replace the misspelled headline with “[exact approved headline].” Keep the composition and product unchanged. Remove the invented rating badge entirely.

Recheck the whole image after every revision. Fixing one area can change another.

## 6. Build the 20-ad test

Create two versions of each format:

- **A:** Answers one main buying question.
- **B:** Answers a different buying question using the same format.

Changing background color alone does not create a new idea.

### The 20-ad production map

| Format | A concept | B concept |
|---|---|---|
| Review | Ease-of-use review | Review addressing a purchase objection |
| Callout | Product features | Actual contents or preparation |
| Best Seller | Verified scoped ranking | Large supported product headline |
| Search | Category selection question | Product-specific question |
| Checkout | Single-product purchase | Actual bundle or multipack |
| Text Message | How to use it | Compatibility, care, or contents |
| Bad News | Routine inconvenience | Storage or preparation inconvenience |
| Handwritten | Practical reminder | Care or preparation note |
| Editorial | Feature explanation | Material or variant explanation |
| Last Chance | Offer deadline | Same real deadline, different supported purchase reason |

If you lack reviews or a genuine deadline, obtain the evidence before production. Otherwise replace those slots with additional eligible concepts and record the substitution. Never fabricate the missing format.

### Name each ad

Use:

```text
[PRODUCT]_[FORMAT]_[ANGLE]_[A-OR-B]_[RATIO]_[VERSION]
```

Example structure:

```text
SKU_CALLOUT_CONTENTS_A_4x5_v1
```

Use the same identifier in your asset folder, Ads Manager ad name, and `utm_content`.

Suggested URL parameters:

```text
utm_source=meta&utm_medium=paid_social&utm_campaign=static_30day&utm_content=YOUR_AD_ID
```

## 7. Meta Ads Manager setup

The following is a suggested controlled screening setup. It does not guarantee equal delivery or a statistically conclusive comparison.

| Level | Setting |
|---|---|
| Campaign | Sales |
| Conversion location | Website |
| Dataset | Your verified store dataset |
| Conversion event | Purchase |
| Budget | Ad set budgets for the screening structure |
| Bid strategy | Highest volume, where available |
| Audience | Same eligible geography, age range, exclusions, and targeting approach |
| Placements | Same placements across every screening batch |
| Ad format | Single image |
| Destination | Same product or offer page |
| Primary text | Same across the first screening round |
| Headline and CTA | Same outside-image copy and button across the first round |
| Attribution | Same available attribution setting across the test |
| Creative changes | Disable optional automatic image or text changes that would obscure the comparison, where available |

For feed-only screening, select Facebook Feed and Instagram Feed and use the 4:5 asset. If using broader placements, supply suitable adaptations and inspect each preview.

Ads within one ad set can receive very different amounts of delivery. Treat low-delivery ads as **untested**, not losers.

For a more controlled comparison between finalists, use Meta’s A/B testing tools and choose creative as the variable. Keep the other settings constant. [Meta’s A/B testing guidance](https://business.facebook.com/business/measurement/ab-testing)

### Set a budget before launch

Calculate the maximum acquisition cost your economics can support:

```text
Break-even acquisition cost =
Net order revenue
− product cost
− fulfillment
− shipping subsidy
− payment fees
− expected returns and refunds
− other variable order costs
```

Use contribution before advertising, not revenue alone. For subscriptions, do not assume future renewals without reliable retention evidence.

Choose:

- **Target CPA:** Acquisition cost that leaves your required contribution.
- **Per-ad spending cap:** Maximum spend you accept before reviewing an ad.
- **Total test budget:** Amount you can afford to spend learning.
- **Attribution delay:** Time you will allow recent clicks to convert before judging them.

For this plan:

```text
T = target CPA
Screening allowance per ad = 3 × T
20-ad screening allowance = 60 × T
```

The `3 × T` allowance is a planning heuristic, not a statistical threshold. Actual spend will vary with delivery and early stops. Reserve a separate budget for finalist comparisons.

If the budget cannot support useful delivery to 20 ads in 30 days, extend the calendar or reduce the batch size. Do not claim a meaningful test merely because all 20 were switched on.

## 8. The 30-day plan to test 20 ads

This schedule launches 10 A concepts and 10 B concepts. Adjust duration if delivery, purchase volume, review delays, or attribution lag require more time.

| Days | Action | Ads |
|---|---|---|
| 1 | Complete the brief, verify tracking, calculate target CPA, set the spending cap. | Preparation |
| 2 | Produce and inspect A concepts for formats 1–5. | A01–A05 |
| 3 | Produce and inspect A concepts for formats 6–10. Prepare corresponding B concepts. | A06–A10 |
| 4–8 | Launch first batch. Log delivery and purchase outcomes daily. | A01–A05 |
| 9–13 | Launch second batch under the same settings. | A06–A10 |
| 14 | Review mature results. Finish and check all B assets. | Review |
| 15–19 | Launch third batch. | B01–B05 |
| 20–24 | Launch fourth batch. | B06–B10 |
| 25 | Consolidate results after the chosen attribution delay. Identify finalists and untested ads. | Review |
| 26–29 | Run a controlled comparison of eligible finalists, or give underdelivered ads more exposure. | Existing ads |
| 30 | Document decisions and next tests. Leave unresolved comparisons marked inconclusive. | Report |

On Day 3, rough out all B concepts. Finalize their copy and production before Day 15. Do not select B concepts solely to imitate an early click-through-rate leader.

**Deadline exception:** Last Chance ads run only during the genuine offer window. Move their slots to match that window and pause them at expiry. If A and B advertise different offers, record the offer difference as a confounding factor.

### Daily operating routine

1. Check spend, destination, stock, price, comments, and tracking.
2. Correct factual or technical defects immediately.
3. Record changes and the time they occurred.
4. Avoid routine edits to active test ads.
5. Review mature purchase results at the planned checkpoint.
6. Pause expired offers immediately.

Staggered batches face different auction conditions. Use the first round to screen concepts, then compare finalists concurrently under controlled conditions.

## 9. Decide what to keep

### Record these fields

```text
Ad ID:
Format:
Angle:
Launch date:
Review date:
Spend:
Impressions:
Outbound clicks:
Landing page views:
Add to carts:
Purchases:
Attributed purchase revenue:
CPA:
ROAS:
Target CPA:
Attribution setting:
Offer:
Delivery or tracking issues:
Decision:
Reason:
Next action:
```

### Use these calculations

```text
Outbound CTR = outbound clicks ÷ impressions × 100
Cost per landing page view = spend ÷ landing page views
Purchase conversion rate = purchases ÷ landing page views × 100
CPA = spend ÷ purchases
ROAS = attributed purchase revenue ÷ spend
```

With zero purchases, CPA is undefined. Report spend and zero purchases directly.

### Apply these decisions

| Observation | Decision |
|---|---|
| Packaging, price, claim, URL, or tracking is wrong | Pause and fix. Keep defective delivery separate from the clean test. |
| Very little delivery | Mark untested. Give it a controlled opportunity if budget permits. |
| Spending cap reached with no purchases after attribution delay | Pause under the preset rule. Record the limited evidence. |
| Clicks are strong but purchase results are weak | Inspect message match, mobile page, price, shipping, and checkout. |
| Purchases meet target CPA with useful volume | Shortlist for controlled comparison. |
| CPA is above break-even after adequate delivery | Pause or revise the concept, offer, or destination. |
| Results depend on one purchase | Treat as provisional. |
| Spend or conditions differ substantially | Avoid declaring a definitive winner. |

A high CTR is a diagnostic signal. Purchase economics determine whether the ad is useful for this sales test.

## 10. Finish with a reusable learning record

Complete one record for every tested concept:

```text
FORMAT:
ANGLE:
BUYING QUESTION:
SUPPORTED CLAIM:
EVIDENCE SOURCE:
WHAT THE IMAGE SHOWED:
WHAT STAYED CONSTANT:
WHAT CHANGED:
SPEND AND MATURE PURCHASE RESULTS:
DELIVERY LIMITATIONS:
DECISION: keep / revise / pause / untested / inconclusive
NEXT TEST:
```

A useful next test names a specific hypothesis:

- “Keep the callout format. Test preparation steps against included items.”
- “Keep the editorial format. Shorten the explanation and enlarge the product.”
- “Keep the review format. Test a different genuine objection-focused review.”
- “Keep the checkout format. Test the actual starter bundle against the single item.”

By Day 30, you should have 20 documented creative tests or a clear record of which remain underdelivered, plus evidence for the next production round. “Winning” is a result to establish with your store’s data.
