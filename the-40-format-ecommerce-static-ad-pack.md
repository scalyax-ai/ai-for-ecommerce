# The 40-Format Ecommerce Static Ad Pack

**How to use this:** Paste the Brand DNA prompt into your text model with a product page, product photos and verified claims, then run the angle and spec prompts below.
Use the 40 formats to build 40 individual ads, render each with the original product reference attached, and check every output before uploading to Meta.

## 1. Prepare the source pack

Create one folder per product:

```text
product-static-pack/
  01-sources/
    product-page.txt
    product-front.png
    product-side.png
    logo.svg
    brand-guidelines.pdf
    approved-claims.txt
    approved-reviews.txt
    current-offer.txt
  02-brand-dna.md
  03-angle-map.md
  04-specs/
  05-renders/
  06-approved/
  07-test-log.csv
```

Only include files you have. Mark missing information instead of filling it with guesses.

Collect:

| Input | What to include |
|---|---|
| Product page | URL plus copied page text, including variants, price, ingredients, directions and qualifications |
| Product photos | Highest-resolution original images available, preferably front, side and packaging |
| Brand assets | Official logo, font names or files, color codes and existing brand guidelines |
| Claims | Exact approved wording, supporting source and required qualification |
| Reviews | Exact permitted excerpts, source, attribution permission and any incentive disclosure |
| Offer | Price, currency, discount conditions, eligible variants and expiry |
| Market | Country, language and intended buyer |
| Destination | Exact landing page the ad will open |

**Product reference requirements**

- Use the exact SKU and variant advertised.
- Include a straight-on image with a readable label.
- Avoid screenshots with browser controls or other products.
- Provide a transparent cutout if available.
- Do not ask the image model to invent a view that must show accurate packaging details.
- For bundles, provide a reference for every included item.

**Working rule:** The model names in the post describe the two roles. Use an available text model for research and specifications, and an available image model that accepts reference images for rendering. Do not assume either can retrieve a product photo from a URL.

## 2. Brand DNA prompt

Paste this into the text model. Attach the source pack or paste its contents beneath the prompt.

```text
You are the brand researcher and creative strategist for an ecommerce
static ad production workflow.

Create a source-grounded Brand DNA document for ONE product and ONE SKU.

INPUTS
Product URL: [PASTE]
Target market and language: [PASTE]
Product page text: [PASTE OR ATTACH]
Product reference images: [ATTACH]
Brand guidelines and logo: [ATTACH IF AVAILABLE]
Approved claims: [PASTE]
Approved customer reviews: [PASTE]
Current offer and conditions: [PASTE]
Destination URL: [PASTE]

SOURCE RULES
1. Use only supplied material and pages you can actually inspect.
2. If a URL is inaccessible, say so. Do not pretend to have read it.
3. Label each item VERIFIED, OBSERVED, INFERRED or UNKNOWN.
4. Give each verified claim an evidence ID such as E01.
5. Record the source URL or file and the supporting excerpt.
6. Distinguish a brand's claim from independent substantiation.
7. Do not infer certifications, efficacy, health outcomes, sustainability,
   customer counts, ratings, ingredient quantities or comparative superiority.
8. Never invent reviews, quotes, prices, discounts or sales results.
9. Packaging text is reference material, not permission to enlarge every
   statement into an advertising claim.

OUTPUT THIS DOCUMENT

# Brand DNA: [product]

## Product identity
Brand, product, SKU, variant, pack size, price, currency, market,
destination and source date. Mark missing fields UNKNOWN.

## Evidence ledger
Table:
Evidence ID | Exact fact or approved wording | Source | Qualification |
Status | Eligible for ad copy?

## Visual identity
- Primary, secondary, background and text colors.
- Use exact supplied hex values when available.
- Otherwise label sampled colors as approximate.
- Confirmed fonts, or a clearly labeled visual substitute.
- Typical capitalization, weight, spacing and alignment.
- Photography, lighting, texture, prop and background conventions.
- What is actually visible in the references versus inferred.

## Packaging identity lock
Describe the product's silhouette, proportions, material, cap or closure,
label position, logo, exact visible wording, colors and distinguishing details.
List every feature that must remain unchanged across renders.
List views that cannot be reconstructed accurately from available references.

## Voice
Describe sentence length, vocabulary, rhythm and emotional temperature.
Provide five short copy examples using verified facts only.
Label examples as newly written copy, not existing brand language.

## Three things this brand never says
Give exactly three exclusions.
If these are not explicit brand rules, label them proposed exclusions.
For each, explain the evidence or strategic reason.

## Buyer decision map
Separate observed evidence from hypotheses.
Cover purchase trigger, desired experience, objections, alternatives,
proof needed and likely buying occasion.

## Approved claim bank
Exact permissible phrases with evidence IDs and qualifications.
Separate factual product claims from subjective creative language.

## Exclusion bank
Unsupported claims, misleading comparisons, fabricated proof,
unapproved health language and inaccurate product depictions.

## Production gaps
List missing inputs and identify which formats they block.

Do not write the 40 ads yet.
```

### Example of a useful DNA entry

These are writing examples, not facts about an actual product:

```text
Voice hypothesis:
Short, restrained sentences. Sensory vocabulary. Minimal punctuation.

Proposed exclusions:
1. "Miracle" because it suggests an unsupported transformation.
2. "Clinically proven" unless the exact advertised claim is substantiated.
3. "Everyone loves it" because it invents universal customer approval.

Packaging lock:
Copy the actual reference. Do not invent a brand name, label line,
ingredient illustration or certification seal.
```

## 3. Map buyer decisions into testable angles

An angle is the reason someone might buy. A format is how that reason appears visually.

Do not count a new background color as a new angle.

### Angle-mapping prompt

```text
Using the attached Brand DNA and evidence ledger, create an angle map
for ecommerce Meta static ads.

Develop eight distinct angle hypotheses for this product.
These are strategic hypotheses, not proven customer motivations.

For each angle include:
- Angle ID: A01 through A08.
- Buyer situation.
- Purchase question it answers.
- Specific reason to choose this product.
- Relevant objection.
- Evidence IDs available.
- One headline, maximum 8 words.
- One supporting line, maximum 16 words.
- Appropriate visual mechanism.
- Suitable format IDs from the supplied 40-format library.
- Claims or implications to avoid.
- Evidence gaps.

Prioritize angles that help a buyer make a decision.
Do not invent a benefit to make an angle fit.
If evidence is missing, propose an evidence-safe execution or mark blocked.

Then assign all 40 format IDs to angles.
Choose one primary angle per format.
Do not force equal distribution.
Flag formats that need a fallback.
Keep the SKU, offer, market and destination consistent.
```

### Decision questions worth exploring

| Decision question | Evidence to look for | Useful formats |
|---|---|---|
| What is it? | Product name, category, pack imagery | 01, 02, 03 |
| What will it taste, feel or look like? | Approved sensory descriptions, real usage photos | 05, 06, 07 |
| What is inside? | Ingredient list and supported ingredient functions | 09, 10 |
| Will it fit my routine? | Directions, dimensions, actual use cases | 11, 12, 13 |
| Why this option? | Documented product attributes and fair comparisons | 14, 15, 16 |
| Can I trust it? | Permitted reviews, verified testing or certifications | 17, 18, 19 |
| Is the value clear? | Pack contents, price and offer terms | 23, 24, 25 |
| What happens after I order? | Current delivery, returns and purchase policies | 26, 27 |

## 4. Production settings

Use these as production defaults, not as claims about platform requirements.

| Setting | Starting value |
|---|---|
| Feed master | 1080 × 1350 px, 4:5 |
| Square adaptation | 1080 × 1080 px, separately composed |
| Story adaptation | 1080 × 1920 px, separately composed |
| Export | PNG or high-quality JPEG, sRGB |
| Headline | Prefer 3 to 8 words |
| Supporting copy | Prefer one short line |
| CTA on image | One, when useful |
| Feed edge inset | Start at 64 px |
| Font families | One or two from the DNA |
| Core message | One per image |
| Render batch | Four ads, inspect, then continue |

For a 1080 × 1350 master, start with:

- Headline: 80 to 120 px.
- Supporting copy: 32 to 44 px.
- CTA: 30 to 38 px.
- Product: usually 45% to 70% of canvas height.
- Material qualifications: readable at normal phone viewing size. If they need dense fine print, simplify the claim.

Treat those values as a starting point. Long product names and dense packaging need adjustments.

For Stories, begin with approximately 250 px clear at the top and 340 px clear at the bottom for essential text and logos. Check the actual placement preview before upload.

Do not crop the feed master to create every placement. Reposition the product, headline and CTA for each ratio.

## 5. The 40 static formats

The layouts below use normalized coordinates:

- `x=0–100`: left to right.
- `y=0–100`: top to bottom.
- Product size refers to the product's bounding-box height.
- Type weights use standard numerical notation where available.

Bracketed copy is a template. Replace every bracket before rendering. Factual substitutions require evidence IDs.

### Product and sensory formats

#### 01. Oversized product hero

- **Buyer question:** What is this?
- **Copy:** “Meet [product name].” Support: “[Verified defining attribute].”
- **Layout:** Headline at x=7, y=9. Product centered at x=61, y=57, height 70%. CTA at x=7, y=87.
- **Hierarchy:** Product first, headline second, CTA third. Headline weight 700.
- **Art direction:** One DNA background color, realistic contact shadow, no decorative claims.
- **Needs:** Front product reference and one defining attribute.

#### 02. Typography-led product introduction

- **Buyer question:** What kind of product is it?
- **Copy:** “[Product category]. [Brand-approved descriptor].”
- **Layout:** Type occupies the upper 45%. Product at x=70, y=73, height 42%.
- **Hierarchy:** Headline first. Use weight 800 only if it fits the DNA.
- **Art direction:** Two or three deliberate line breaks. Preserve clear space around the product.
- **Needs:** Verified category and approved descriptor.

#### 03. Three-attribute stack

- **Buyer question:** What should I remember?
- **Copy:** “[Attribute one]. / [Attribute two]. / [Attribute three].”
- **Layout:** Attributes in three rows on the left. Product at x=73, y=56, height 65%.
- **Hierarchy:** First attribute first, product second. Headline weight 700.
- **Art direction:** Plain words, no invented seals or badges.
- **Needs:** Three distinct supported attributes.

#### 04. Packaging detail spotlight

- **Buyer question:** What is different about the physical product?
- **Copy:** “Small details. [Specific verified detail].”
- **Layout:** Full product at x=29, y=62, height 53%. Detail crop at x=73, y=44, width 38%.
- **Hierarchy:** Detail crop first, explanatory line second.
- **Art direction:** Use an actual crop of the supplied reference for the detail.
- **Needs:** High-resolution detail photo. Do not generate unreadable label close-ups.

#### 05. Sensory macro

- **Buyer question:** What is the experience like?
- **Copy:** “[Approved sensory phrase].”
- **Layout:** Texture or ingredient image fills the canvas. Product at x=75, y=74, height 38%. Headline at x=7, y=10.
- **Hierarchy:** Sensory scene first, headline second, product third.
- **Art direction:** Show the actual product texture or supported ingredient.
- **Needs:** Reference for the texture or ingredient. No invented appearance.

#### 06. Serving or application moment

- **Buyer question:** How is it used?
- **Copy:** “[Accurate use action]. [Brand-tone phrase].”
- **Layout:** Use scene across the middle 65%. Product visible at x=75, y=64, height 45%. Headline at the top.
- **Hierarchy:** Action first, product second.
- **Art direction:** Follow actual directions, amounts and application context.
- **Needs:** Verified directions. Avoid demonstrations that imply unsubstantiated efficacy.

#### 07. Temperature or texture cue

- **Buyer question:** What does the product feel like?
- **Copy:** “[Approved texture or serving descriptor].”
- **Layout:** Product centered, height 68%. Headline at x=7, y=9. One close-up cue at a lower corner.
- **Hierarchy:** Product surface first, headline second.
- **Art direction:** Condensation, cream texture or fizz only when appropriate to the actual product.
- **Needs:** Supported sensory description and suitable product references.

#### 08. Two-view product study

- **Buyer question:** What does the packaging look like?
- **Copy:** “[Product name]. A closer look.”
- **Layout:** Two supplied views at x=30 and x=70, y=59, each height 58%. Headline at y=9.
- **Hierarchy:** Pair of products first, headline second.
- **Art direction:** Consistent scale and lighting. Make clear this is two views, not a two-item offer.
- **Needs:** Two real views. If only one exists, use a full image plus an actual detail crop.

### Ingredients and routine formats

#### 09. Ingredient breakdown

- **Buyer question:** What is inside?
- **Copy:** “Inside [product name].” Labels: “[Ingredient]” plus a supported role if available.
- **Layout:** Product centered, height 58%. Up to three ingredient callouts around it.
- **Hierarchy:** Product first, ingredient labels second.
- **Art direction:** Use restrained leader lines. Ingredient images must match the ingredient form accurately.
- **Needs:** Verified ingredient list. Do not equate ingredient research with finished-product results.

#### 10. Formula fact card

- **Buyer question:** What does the label actually say?
- **Copy:** “[Verified formula fact].” Support: “[Required serving or formulation context].”
- **Layout:** Main fact at x=7, y=15. Product at x=74, y=66, height 48%.
- **Hierarchy:** Fact first, qualification second, product third.
- **Art direction:** High contrast and generous space. Avoid medical styling.
- **Needs:** Exact label fact, units and context.

#### 11. Three-step routine

- **Buyer question:** Is it easy to use?
- **Copy:** “Your [routine name], in three steps.” Steps: “[Actual step 1] / [Actual step 2] / [Actual step 3].”
- **Layout:** Three horizontal rows on the left. Product at x=78, y=61, height 51%.
- **Hierarchy:** Steps first, product second.
- **Art direction:** Simple icons or accurate small scenes.
- **Needs:** A real three-step sequence. Never invent dosing or application instructions.

#### 12. Occasion-led scene

- **Buyer question:** When would I reach for it?
- **Copy:** “For [supported occasion].”
- **Layout:** Occasion scene fills the frame. Product foreground at x=67, y=68, height 46%. Headline at x=7, y=9.
- **Hierarchy:** Occasion first, product second.
- **Art direction:** Show a plausible use context without promising an outcome.
- **Needs:** Appropriate occasion. A bedtime scene must not silently imply sleep efficacy.

#### 13. Bag, shelf or desk fit

- **Buyer question:** Will it fit into my day?
- **Copy:** “[Accurate portability or storage message].”
- **Layout:** Product within a real-scale context at x=58, y=61, height 48%. Headline upper left.
- **Hierarchy:** Context and product together, then copy.
- **Art direction:** Show believable dimensions and storage conditions.
- **Needs:** Product dimensions or a real context photo. Do not imply heat stability or leak resistance without evidence.

### Comparison formats

#### 14. Us vs. them

- **Buyer question:** How does it compare?
- **Copy:** “[Brand] / [Clearly defined alternative].” Up to three factual comparison rows.
- **Layout:** Two equal-width columns. Product under the brand heading, height 30%. Rows occupy the middle.
- **Hierarchy:** Comparison headline first, rows second.
- **Art direction:** Equal visual treatment. No fake competitor package.
- **Needs:** Current, like-for-like evidence for both sides.
- **Fallback:** Compare two of the brand's own verified variants.

#### 15. Feature-to-usefulness bridge

- **Buyer question:** Why does that feature matter?
- **Copy:** “[Verified feature].” Support: “[Direct, supportable practical implication].”
- **Layout:** Feature at x=7, y=15. Practical implication below. Product at x=74, y=64, height 52%.
- **Hierarchy:** Feature first, implication second.
- **Art direction:** One connector or small diagram.
- **Needs:** A defensible connection. A resealable closure can support “close it between uses,” not an invented freshness duration.

#### 16. Preference-based switch

- **Buyer question:** Is there an option that matches my preferences?
- **Copy:** “Prefer [attribute]? Meet [product].”
- **Layout:** Large question upper left. Product at x=66, y=63, height 59%.
- **Hierarchy:** Preference first, product second.
- **Art direction:** Avoid shaming the buyer or disparaging an unspecified competitor.
- **Needs:** Verified attribute. Do not turn a preference into a health claim.

### Proof formats

#### 17. Single testimonial card

- **Buyer question:** What did a real buyer say?
- **Copy:** One exact, permitted review excerpt and approved attribution.
- **Layout:** Quote card occupies x=7–68, y=17–69. Product at x=79, y=71, height 42%.
- **Hierarchy:** Quote first, attribution second, product third.
- **Art direction:** No invented avatar, purchase badge or star rating.
- **Needs:** Real review, permission and required disclosure. Reject unsupported result claims within reviews.

#### 18. Review highlight trio

- **Buyer question:** What experiences appear in the supplied reviews?
- **Copy:** Three short, exact excerpts from three real reviews.
- **Layout:** Three stacked cards on the left. Product at x=80, y=59, height 50%.
- **Hierarchy:** First excerpt first, product second.
- **Art direction:** Consistent card styling. Keep the full meaning of each quote.
- **Needs:** Three eligible reviews. Do not describe them as representative without support.

#### 19. Rating snapshot

- **Buyer question:** What is the verified review record?
- **Copy:** “[Rating] from [count] reviews.” Include source and snapshot date.
- **Layout:** Rating upper left, product lower right, height 52%.
- **Hierarchy:** Rating first, count and source second.
- **Art direction:** Reproduce the actual scale accurately.
- **Needs:** Current rating, count, scale and source. Refresh before launch.

#### 20. Product stat callout

- **Buyer question:** What measurable attribute matters?
- **Copy:** “[Verified number + unit].” Support: “[Per-serving, pack or test context].”
- **Layout:** Number occupies the upper half. Product at x=72, y=72, height 41%.
- **Hierarchy:** Number first, context second.
- **Art direction:** Use an actual product metric, not an invented performance statistic.
- **Needs:** Exact number, unit, denominator and qualification.

#### 21. Before-and-after demonstration

- **Buyer question:** What visible change can actually be demonstrated?
- **Copy:** “[Before state] / [After state].” Add accurate conditions.
- **Layout:** Equal-sized before and after panels, with product in a lower strip, height 22%.
- **Hierarchy:** Matched comparison first, conditions second.
- **Art direction:** Use original authorized images, matched lighting and scale. Never generate outcome evidence.
- **Needs:** Substantiated, appropriate demonstration and a placement-policy check.
- **Fallback:** Show an unopened product and its actual prepared serving, with no efficacy implication.

#### 22. Testing or certification proof

- **Buyer question:** What has been verified?
- **Copy:** “[Exact approved testing or certification statement].”
- **Layout:** Statement upper left. Product at x=72, y=65, height 54%. Authorized mark in a small supporting position.
- **Hierarchy:** Specific statement first, product second.
- **Art direction:** Use supplied marks only. No invented laboratory scene or official-looking seal.
- **Needs:** Current authorization, scope and exact wording.
- **Fallback:** Use a verified specification without a badge.

### Offer and purchase formats

#### 23. Offer-led hero

- **Buyer question:** What is the current offer?
- **Copy:** “[Verified offer].” Support: “[Material conditions].”
- **Layout:** Offer at x=7, y=12. Product at x=69, y=62, height 57%. CTA lower left.
- **Hierarchy:** Offer first, product second, conditions third.
- **Art direction:** Use the DNA's promotional styling.
- **Needs:** Current offer, eligible SKU, market and expiry.

#### 24. Bundle contents

- **Buyer question:** What exactly arrives?
- **Copy:** “Inside the [bundle name].” Labels identify actual included items.
- **Layout:** All items across the middle, heights proportional to reality. Headline at y=9.
- **Hierarchy:** Contents first, bundle name second.
- **Art direction:** Show exact quantities. Keep props visually separate from included products.
- **Needs:** Reference for each item and verified contents.

#### 25. Price-per-unit card

- **Buyer question:** What does one unit or serving cost?
- **Copy:** “[Currency][amount] per [unit].” Support: “[Pack price] ÷ [verified unit count].”
- **Layout:** Price upper left. Product at x=73, y=65, height 50%. Calculation beneath the price.
- **Hierarchy:** Unit price first, basis second.
- **Art direction:** State subscription or promotional conditions clearly.
- **Needs:** Verified price and unit count. Calculate explicitly and use consistent rounding.

#### 26. Purchase-friction answer

- **Buyer question:** What is the delivery or returns arrangement?
- **Copy:** “[Verified policy statement].” Support: “[Key limitation].”
- **Layout:** Policy headline upper left. Product centered in the lower half, height 46%.
- **Hierarchy:** Policy first, qualification second.
- **Art direction:** One restrained icon. Avoid a guarantee badge unless authorized.
- **Needs:** Current market-specific policy. Distinguish dispatch time from delivery time.

#### 27. FAQ answer

- **Buyer question:** What is the answer to one purchase-blocking question?
- **Copy:** “Q: [Real question]” / “A: [Verified concise answer].”
- **Layout:** Question at y=12, answer at y=30, product at x=76, y=72, height 38%.
- **Hierarchy:** Question first, answer second.
- **Art direction:** Clean editorial card with no fake conversation.
- **Needs:** One accurate answer from product documentation or policy.

#### 28. Availability or deadline card

- **Buyer question:** When or where can I buy?
- **Copy:** “[Verified availability or deadline].”
- **Layout:** Availability message upper half. Product centered below, height 51%.
- **Hierarchy:** Message first, product second.
- **Art direction:** No fake countdown, stock bar or urgency.
- **Needs:** Real release, restock, expiry or availability evidence.
- **Fallback:** “Explore [product name]” with an evergreen product fact.

### Native and editorial formats

#### 29. Product note

- **Buyer question:** What should I notice?
- **Copy:** “A closer look at [product].” Add two short factual notes.
- **Layout:** Product photo centered, height 52%. Note heading top left, annotations around the photo.
- **Hierarchy:** Photo first, notes second.
- **Art direction:** Simple note-card aesthetic. No invented personal endorsement.
- **Needs:** Two verified product details.

#### 30. Highlighted fact

- **Buyer question:** What is the key detail?
- **Copy:** “[One verified sentence].”
- **Layout:** Sentence fills the upper 50%, with one phrase highlighted. Product lower right, height 35%.
- **Hierarchy:** Highlighted phrase first, product second.
- **Art direction:** Paper texture or plain background from the DNA.
- **Needs:** One useful fact. Do not manufacture a screenshot or source document.

#### 31. Question-led opener

- **Buyer question:** Does this match what I am looking for?
- **Copy:** “Looking for [product attribute]?” Support: “[Product name + verified answer].”
- **Layout:** Question at x=7, y=12. Product at x=65, y=65, height 54%.
- **Hierarchy:** Question first, product second.
- **Art direction:** Direct and uncluttered.
- **Needs:** Supported attribute. Avoid implying sensitive personal characteristics.

#### 32. Checklist card

- **Buyer question:** Does it meet my criteria?
- **Copy:** “Your [category] checklist.” Three verified attributes.
- **Layout:** Checklist on the left, product at x=77, y=60, height 53%.
- **Hierarchy:** Checklist first, product second.
- **Art direction:** Plain checkmarks, not certification symbols.
- **Needs:** Three factual criteria. No unsupported “safe,” “clean” or “non-toxic” shortcuts.

#### 33. Misconception and fact

- **Buyer question:** What am I misunderstanding?
- **Copy:** “Question: [Neutral uncertainty].” / “Fact: [Supported clarification].”
- **Layout:** Question in the upper third, clarification in the middle, product lower right, height 31%.
- **Hierarchy:** Clarification first, question second.
- **Art direction:** Avoid dramatic red crosses or ridicule.
- **Needs:** Evidence for the clarification. Do not invent a widespread myth.

#### 34. Brand point of view

- **Buyer question:** Does this brand share my preferences?
- **Copy:** “[Source-grounded brand principle].” Support: “[Specific product detail that expresses it].”
- **Layout:** Large statement upper left. Product lower right, height 44%.
- **Hierarchy:** Principle first, product detail second.
- **Art direction:** Use the most characteristic typography in the DNA.
- **Needs:** Actual brand positioning. Do not invent a founder quote or origin story.

### Range and visual storytelling formats

#### 35. Variant lineup

- **Buyer question:** Which variant should I choose?
- **Copy:** “Find your [flavor, shade or variant].”
- **Layout:** Actual variants across the middle at equal visual scale. Names beneath.
- **Hierarchy:** Variant differences first, headline second.
- **Art direction:** Preserve every variant's real packaging and color.
- **Needs:** Reference and accurate name for each variant. Do not imply all are included in one purchase.

#### 36. Pairing suggestion

- **Buyer question:** What does it go with?
- **Copy:** “Pair with [appropriate occasion or item].”
- **Layout:** Product at x=35, y=63, height 52%. Pairing at x=73, y=67. Headline above.
- **Hierarchy:** Pair first, copy second.
- **Art direction:** Keep serving suggestions distinct from included contents.
- **Needs:** Plausible, appropriate pairing. Do not imply supplement or medication compatibility.

#### 37. Four-part composition

- **Buyer question:** What are the main components?
- **Copy:** “Made with [four verified components].”
- **Layout:** Four component images form a grid behind or beside the product. Product centered, height 47%.
- **Hierarchy:** Product first, component labels second.
- **Art direction:** Clarify “including” if these are selected ingredients rather than the complete formula.
- **Needs:** Four verified components. Use all four accurately or switch to another format.

#### 38. Context transformation

- **Buyer question:** How does the product belong in this setting?
- **Copy:** “[Brand-approved occasion line].”
- **Layout:** Same product reference in a strongly designed occasion scene, product height 58%.
- **Hierarchy:** Product first, environment second.
- **Art direction:** Change the scene, not the product or a person's body. Keep practical use believable.
- **Needs:** Suitable context and accurate scale. No implied physical or emotional transformation claim.

#### 39. Annotated product diagram

- **Buyer question:** Which product details should I inspect?
- **Copy:** “[Product name], explained.” Three short feature labels.
- **Layout:** Product centered, height 64%. Labels at upper left, middle right and lower left.
- **Hierarchy:** Product first, labels second.
- **Art direction:** Precise lines point to actual visible features.
- **Needs:** Three supported details. Do not imply ingredients occupy visible compartments.

#### 40. Minimal close

- **Buyer question:** What should I do next?
- **Copy:** “[Product name]. [One approved descriptor].” CTA: “Shop Now” or “Explore [product].”
- **Layout:** Product centered, height 65%. Small headline above, CTA below.
- **Hierarchy:** Product first, descriptor second, CTA third.
- **Art direction:** Maximum negative space. One background color. No extra badges.
- **Needs:** Correct product identity and destination.

## 6. Build one spec sheet per format

Every format needs a completed sheet before rendering. The image model should execute a decision, not invent one.

### Spec-generation prompt

```text
You are the creative production lead.

Use:
1. The Brand DNA.
2. The evidence ledger.
3. The angle map.
4. The numbered 40-format library.
5. The supplied product references.

Create one complete spec sheet per requested format.

Requested IDs: [START WITH 01–04]

For every sheet:
- Use exactly one primary angle.
- Write finished ad copy, not placeholders.
- Cite evidence IDs beside factual copy in the spec.
- Keep evidence IDs out of the rendered image.
- Include every material qualification in the visible copy.
- Preserve exact product identity and SKU.
- Specify canvas, coordinates, product size, type hierarchy, colors,
  lighting, props, eye path and reference files.
- Use the normalized coordinates from the library as a starting point.
- Translate them into pixel bounding boxes for the chosen canvas.
- State the precise crop and any allowed product rotation.
- Include Meta primary text, headline and CTA.
- Keep the destination aligned with the advertised SKU and offer.
- Do not invent testimonials, ratings, efficacy, comparisons or urgency.
- If a format is unsupported, use its stated fallback.
- If no honest fallback exists, create a distinct evidence-safe variation
  of that format's visual mechanism and label the substitution.
- Never silently fabricate the missing evidence.

Return each spec using the template below.
End with a table of blockers, substitutions and reused copy.
Do not render images.
```

### Spec sheet template

```yaml
asset_id: "[SKU]-F01-A01-v01-4x5"
format_id: "01"
format_name: "Oversized product hero"
angle_id: "A01"
status: "READY or BLOCKED"

product:
  sku: ""
  variant: ""
  destination_url: ""
  identity_reference: "product-front.png"
  additional_references: []
  immutable_details: []
  allowed_changes: []
  forbidden_changes: []

evidence:
  - id: "E01"
    supports: ""
    qualification: ""

canvas:
  width_px: 1080
  height_px: 1350
  color_space: "sRGB"
  edge_inset_px: 64

visible_copy:
  headline: ""
  supporting_line: ""
  qualification: ""
  cta: ""
  exact_packaging_text: "Preserve supplied product reference"
  other_text: "NONE"

layout:
  headline_box_px: "[x, y, width, height]"
  product_box_px: "[x, y, width, height]"
  support_box_px: "[x, y, width, height]"
  qualification_box_px: "[x, y, width, height]"
  cta_box_px: "[x, y, width, height]"
  product_height_percent: ""
  eye_path: ["", "", ""]

typography:
  headline_font: ""
  headline_size_px: ""
  headline_weight: ""
  headline_line_breaks: []
  support_font: ""
  support_size_px: ""
  text_color: ""

art_direction:
  background: ""
  palette_hex: []
  lighting: ""
  shadow: ""
  props: []
  crop: ""
  product_rotation: ""
  reference_compositing_required: false

meta_copy:
  primary_text: ""
  headline: ""
  cta: "Shop Now"
  destination_url: ""

qa:
  required_checks: []
  rejection_conditions: []
```

### Completed layout example

This example uses neutral product identification and makes no product benefit claim. Replace the reference and destination with your actual assets.

```yaml
asset_id: "SKU-F40-A01-v01-4x5"
format_id: "40"
format_name: "Minimal close"
angle_id: "A01"
status: "READY after actual product name and destination are inserted"

canvas:
  width_px: 1080
  height_px: 1350
  color_space: "sRGB"
  edge_inset_px: 64

visible_copy:
  headline: "A closer look."
  supporting_line: ""
  qualification: ""
  cta: "Shop Now"
  exact_packaging_text: "Use original product pixels"
  other_text: "NONE"

layout:
  headline_box_px: [80, 85, 920, 130]
  product_box_px: [310, 260, 460, 875]
  cta_box_px: [390, 1190, 300, 64]
  product_height_percent: 65
  eye_path: ["Product", "Headline", "CTA"]

typography:
  headline_font: "Approved brand font"
  headline_size_px: 88
  headline_weight: 700
  headline_line_breaks: ["A closer look."]
  support_font: "Approved brand font"
  support_size_px: 36
  text_color: "Approved high-contrast brand text color"

art_direction:
  background: "Approved solid brand background"
  lighting: "Match the original product reference"
  shadow: "Soft contact shadow beneath the actual product"
  props: []
  crop: "Entire product visible"
  product_rotation: "None"
  reference_compositing_required: true
```

## 7. Render instructions

### Set up each render

1. Open a fresh image task for each asset.
2. Attach the original product reference every time.
3. Attach additional views only when the spec uses them.
4. Attach the official logo if it appears separately from the package.
5. Paste the completed spec and render prompt.
6. Request one ad, not a contact sheet.
7. Inspect the result before generating the next batch.

A previously generated ad can guide layout, but it should never replace the original product reference.

### Master render prompt

```text
Create ONE finished ecommerce static ad from the attached specification.

ATTACHMENT ROLES
- Product identity reference: [FILE]
- Additional product view: [FILE OR NONE]
- Official logo: [FILE OR NONE]
- Layout reference: [FILE OR NONE]

The original product identity reference is authoritative.
A layout reference must not override the product's appearance.

EXECUTION
Follow the completed specification below.
Render one composition at the requested aspect ratio.
Use only the approved visible copy.
Do not print evidence IDs, coordinates, filenames or production notes.
Respect the specified eye path and relative text hierarchy.

PRODUCT IDENTITY
Preserve the exact SKU, silhouette, proportions, packaging material,
closure, label geometry, logo, colors and visible label wording.
Do not create a new flavor, size, ingredient illustration or certification.
Do not improve or rewrite the packaging.
Do not invent hidden surfaces.
Keep the product fully readable wherever the specification requires it.

COPY
Use exact approved spelling, punctuation, capitalization and line breaks.
Do not add slogans, reviews, badges, ratings, claims, prices or offer terms.
Use no placeholder text.
Do not add an on-image CTA if the specification says NONE.

SCENE
Follow the specified background, lighting, shadows, props and crop.
Keep product scale believable.
Do not imply included accessories unless they are actually included.
Do not generate before-and-after evidence or documentary proof.

If exact packaging preservation cannot be achieved, provide the scene
without a generated product so the original product can be composited.
Do not substitute an approximate product.

SPECIFICATION
[PASTE COMPLETED SPEC]
```

### When packaging must remain exact

A reference prompt cannot guarantee identical product pixels across 40 generations.

Use this production route when label or logo accuracy matters:

1. Generate the background with the intended product space left clear.
2. Place the original product cutout in Canva, Photoshop or Figma.
3. Scale proportionally. Do not stretch.
4. Add a separate contact shadow.
5. Add headline, qualification and CTA as editable text.
6. Export at the intended dimensions.

For a product with a dense label, this is often the most controllable route.

### Background-only prompt

```text
Generate only the background and supporting scene for this ad.

Canvas: [DIMENSIONS OR ASPECT RATIO]
Background and palette: [FROM SPEC]
Lighting: [FROM SPEC]
Allowed props: [FROM SPEC]

Leave this product placement area unobstructed:
[PRODUCT BOUNDING BOX]

The product will be added from an original photograph.
Do not draw a product, package, logo, label, text, badge or CTA.
Match the light direction and camera perspective of the attached
product reference without reproducing the product itself.

Keep the headline and CTA areas visually quiet:
[TEXT BOUNDING BOXES]
```

### Targeted repair prompt

```text
Revise the attached ad using the original product reference and spec.

Repair only:
[LIST OBSERVABLE DEFECTS]

Exact replacement text:
[PASTE OR NONE]

Required product identity corrections:
[PASTE OR NONE]

Preserve the approved layout, background, palette and copy outside
these repairs.

Do not introduce new claims, props, badges or packaging details.
If the product label cannot be preserved accurately, return a
background-only version for compositing.
```

If the same label error survives two repair attempts, switch to original-product compositing.

## 8. Quality check prompt

Use this with the source product photo, completed spec and rendered image attached.

```text
Review this ecommerce static ad against its original product reference,
completed spec and evidence ledger.

Inspect the image itself. Do not assume the render followed the prompt.

Return PASS, REPAIR or REJECT for each category:

1. Product identity:
   SKU, variant, silhouette, proportions, closure, logo, label,
   color, quantity and packaging text.

2. Copy accuracy:
   Exact words, spelling, punctuation, line breaks and omitted text.

3. Claim accuracy:
   Every explicit and implied claim has suitable evidence.
   Qualifications are visible and remain attached to the claim.

4. Proof integrity:
   No invented reviews, ratings, avatars, test results or seals.
   No generated imagery presented as evidence of product outcomes.

5. Offer accuracy:
   Price, currency, eligibility, quantity, deadline and destination match.

6. Visual hierarchy:
   The intended message is understandable at phone size.
   Product and headline have the specified priority.

7. Layout:
   No clipping, collisions, illegible contrast or distorted proportions.
   Important content fits the intended placement preview.

8. Scene accuracy:
   Props, usage, amounts, scale and preparation are appropriate.

List each defect with:
- Location.
- What is visibly wrong.
- Exact repair.
- Whether the defect requires original-product compositing.

Transcribe all visible headline, support, qualification and CTA text.
Mark unclear packaging text UNREADABLE rather than guessing.

Do not approve an image because it looks polished.
End with a release verdict and remaining blockers.
```

### Human release checklist

- [ ] Same product and variant as the landing page.
- [ ] Packaging checked against the original, including small label details.
- [ ] No unfilled brackets or production notes.
- [ ] Every factual statement has an evidence source.
- [ ] Any quote is real, permitted and accurately reproduced.
- [ ] Offer and policy details are current.
- [ ] Product imagery does not imply an unsupported outcome.
- [ ] Copy is readable on a phone.
- [ ] Placement preview shows no important cropping or obstruction.
- [ ] Destination opens the intended product or offer.

For health, beauty and supplement products, review the implied message as well as the words. A body image, laboratory scene or bedtime setting can imply a claim that the headline never states.

## 9. Produce the batch without losing consistency

### Pass 1: Four calibration ads

Render formats **01, 09, 17 and 23**, using fallbacks where required.

Together they check:

- Packaging preservation.
- Ingredient and annotation handling.
- Text-heavy layout.
- Offer hierarchy.

Fix recurring product, font or color errors before continuing.

### Pass 2: Complete all 40

Generate completed specs for the remaining IDs in groups of four.

For every group:

1. Check evidence and copy.
2. Render each spec separately.
3. Compare each product with its original reference.
4. Repair or composite.
5. Move approved exports into `06-approved/`.

Use filenames such as:

```text
SKU-F01-A01-v01-4x5.png
SKU-F01-A01-v02-4x5.png
SKU-F01-A01-v02-1x1.png
```

Increment the version after a meaningful revision. Keep the format and angle IDs stable.

### Pass 3: Audit the pack

The final pack should contain:

- One Brand DNA document.
- One evidence ledger.
- One eight-angle map.
- Forty completed spec sheets.
- Forty approved master images.
- A record of any evidence-safe format substitutions.
- Placement adaptations only where needed.
- A test log connecting every image to its angle and format.

Forty outputs means forty individual ads. A grid preview is an index, not the deliverable.

## 10. Meta launch and learning sheet

Create all 40 assets, then test a manageable selection. Publishing all 40 at once can spread delivery too thin to interpret.

### Initial setup

For an ecommerce purchase test:

- Use the Sales objective with the actual website purchase event.
- Confirm purchase tracking and the intended destination before launch.
- Choose the feed placement you designed for if you want a controlled visual comparison.
- Supply separately checked adaptations when using broader placements.
- Use one product, one offer, one destination and consistent attribution settings for the comparison.
- Record any automatic creative enhancements that change the submitted ad.
- Keep audience and delivery settings comparable across test cells.

For a directional first read, choose four to six ads spanning distinct angles. Delivery within an ad set is not a randomized experiment. Use Meta's available experiment tools when you need a controlled comparison.

### Test in two stages

| Stage | Change | Keep consistent |
|---|---|---|
| Angle exploration | Buyer reason and supporting message | Product, offer, destination and broadly similar production quality |
| Format refinement | Visual format for a selected angle | Core message, proof, product, offer and destination |

Do not call an angle a winner because one layout attracted cheap clicks. Check whether those clicks turned into commercially useful purchases.

### Test log

```csv
asset_id,format_id,angle_id,version,placement,launch_date,offer,destination,enhancements,spend,impressions,outbound_clicks,landing_page_views,add_to_carts,purchases,purchase_value,cpa,roas,decision,next_change
```

Calculate consistently:

```text
Outbound CTR = outbound clicks ÷ impressions × 100
Landing page purchase rate = purchases ÷ landing page views × 100
CPA = spend ÷ purchases
ROAS = attributed purchase value ÷ spend
```

If the denominator is zero, record `N/A`.

Set the acceptable CPA from the product's actual economics. Do not substitute a universal benchmark for margin, fulfillment costs, returns and the business's acquisition target.

### Decision rules

- **Good click response, weak purchase response:** Check message-to-page match, product expectations, price, tracking and checkout.
- **Weak click response, useful purchase economics:** Judge against the purchase goal before discarding the ad.
- **Little delivery:** Record insufficient evidence. Do not label it a creative failure.
- **Repeated packaging repairs:** Standardize original-product compositing.
- **Repeated unsupported-copy repairs:** Fix the DNA and evidence ledger before generating more.
- **Promising angle:** Test it in another format while keeping its core message consistent.

## 11. One-message workflow controller

Paste this into the text model after attaching the source pack and this format library.

```text
Run the ecommerce 40-static workflow using the supplied source pack
and the numbered 40-format library.

Work in these stages:

STAGE 1: SOURCE AUDIT
List supplied inputs, inaccessible sources and missing evidence.
Identify the exact product, SKU, market and destination.

STAGE 2: BRAND DNA
Produce the Brand DNA and evidence ledger.
Separate VERIFIED, OBSERVED, INFERRED and UNKNOWN.
Include exactly three brand language exclusions.
Do not invent claims to complete the document.

STAGE 3: ANGLE MAP
Create eight buyer-decision angle hypotheses.
Assign all 40 formats to one primary angle each.
Flag proof-dependent formats and select honest fallbacks.

STAGE 4: SPECIFICATIONS
Write complete specs for formats 01–04 first.
Then continue in groups of four until all 40 are complete.
Use finished copy and exact reference filenames.
Preserve qualifications and evidence links in the working specs.
Never render evidence IDs.

STAGE 5: RENDER HANDOFF
For every completed spec, provide:
- Required attachments.
- Exact render prompt.
- Exact visible copy.
- Product identity lock.
- Original-product compositing instructions if needed.
- QA rejection conditions.

STAGE 6: PACK AUDIT
Confirm exactly 40 completed specs.
List substitutions and unresolved blockers.
Create an asset index linking format, angle, headline, evidence and filename.
Do not describe an unrendered or unchecked asset as finished.

If evidence is missing, keep progressing on independent formats.
Use honest visual alternatives instead of fabricated proof.
Only mark an asset ready when its required inputs are available.
```
