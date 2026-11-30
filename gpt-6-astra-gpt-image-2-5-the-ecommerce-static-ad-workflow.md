# GPT-6 Astra + GPT-Image-2.5: The Ecommerce Static Ad Workflow

**How to use this:** Fill in the input pack, then paste the numbered prompts into your strategy session in order.
Move each approved spec into your image session with the original product photos, render a master, then produce six to ten controlled variations.

## 1. Setup

### Tools and roles

| Tool | Job | Setup |
|---|---|---|
| Meta Ad Library | Collect competitor creative and visible delivery dates | Select your target country, search advertisers, inspect active ads |
| GPT-6 Astra | Analyze creative, map buyer decisions, write concepts and specs | Use a session that accepts image inputs |
| GPT-Image-2.5 | Generate and edit static ads from approved specs | Attach original product references to every new concept |
| Canva or Photoshop | Correct typography, composite exact packaging, export | Load your actual fonts, logo and product cutouts |
| Meta Ads Manager | Preview and test finished assets | Use your store’s existing conversion tracking and purchase destination |

For API users, the strategist model is `gpt-6-astra`. The image family includes `gpt-image-2.5-sunburst` for generation and editing and `gpt-image-2.5-flare` for faster generation. See the official [Astra model documentation](https://developers.openai.com/api/docs/models/gpt-6-astra) and [image generation guide](https://developers.openai.com/api/docs/guides/image-generation).

In a graphical interface, check the model actually available in your account. Record it in your spec. A prompt cannot change the underlying model.

### Working defaults

These are production choices for this workflow, not platform requirements.

- Start with three distinct angles.
- Write one master concept per angle.
- Render and approve one master before making variants.
- Produce six versions per angle initially. Expand to ten only when each version tests a clear idea.
- Build a 1080 × 1350 feed composition.
- Create separate 1080 × 1920 and 1080 × 1080 adaptations where needed.
- Export PNG masters.
- Use one language per asset.
- Keep the image headline to roughly three to eight words.
- Use one main visual, one promise and one CTA.
- Keep a clean copy of every approved master.

If your image interface cannot output the exact dimensions, generate at a supported portrait size, then compose into the final canvas in your editor. Check the actual exported dimensions.

### Folder structure

```text
creative-session/
  01-inputs/
    product-front.jpg
    product-side.jpg
    product-detail.jpg
    logo.png
    brand-guide.pdf
    product-facts.md
    buyer-evidence.md
  02-research/
    competitor-ledger.csv
    creative-captures/
  03-strategy/
    angles.md
    concepts.md
  04-specs/
    A01-C01.md
  05-renders/
    masters/
    variants/
  06-approved/
  07-testing/
    launch-manifest.csv
    results.csv
```

## 2. Build the input pack

Fill this in before asking for strategy. Use `UNKNOWN` where information is missing.

```text
PRODUCT
Product name:
SKU and exact variant:
Product page URL:
Target country:
Ad language:
Price and currency:
Current offer:
Offer expiry:
Landing page:
Available inventory or restrictions:

PRODUCT FACTS
Verified materials or ingredients:
Verified features:
Verified benefits:
Usage instructions:
Dimensions or capacity:
Claims that require qualification:
Claims we cannot make:
Evidence source for each claim:

BUYER
Primary buying situation:
What triggers the purchase:
What they currently use:
What frustrates them:
Main hesitation:
What they need to see before buying:
Real review excerpts with source IDs:
Real support questions with source IDs:
Real return reasons with source IDs:

BRAND
Brand colors:
Fonts and fallback fonts:
Voice:
Approved logo file:
Visual references:
Visual styles to avoid:

PRODUCT REFERENCE LOCK
Reference filenames:
Exact variant shown:
Packaging text:
Shape and proportions:
Cap, lid, applicator or hardware:
Material and finish:
Color:
Details that must never change:

CAMPAIGN
Objective:
Conversion event:
Destination:
Intended placements:
Existing control ad:
Target CPA, if established:
Attribution setting:
Test budget:
Business decision this test should answer:
```

Use your own reviews, support records and product documentation. Remove personal information before uploading.

Do not treat competitor claims or generated ad headlines as evidence for your product.

## 3. Collect competitor creative

### Collection procedure

1. Open Meta Ad Library and select the country you sell in.
2. Search three to five relevant advertisers.
3. Collect a manageable first batch, such as 12 to 20 distinct creatives.
4. Save the visible ad ID, link, status, displayed start date and capture date.
5. Save the actual creative:
   - Static: capture the complete image at readable resolution.
   - Carousel: capture each card in order.
   - Video: retain a playable copy where permitted, or capture a sequence of frames.
6. For video frames, include the opening, hook reveal, demonstration, proof moment and end card. Record timestamps.
7. Deduplicate repeated assets before counting patterns.
8. Include some newer ads for comparison with older active ads.

A transcript does not show product scale, visual reveals, editing rhythm or the relationship between text and image. If you only have frames, label the analysis as frame based. Do not claim the model watched footage it could not access.

### Competitor ledger

```csv
capture_id,advertiser,ad_id,ad_url,country,captured_on,displayed_start_date,visible_status,asset_file,format,coverage,notes
```

### Interpret the 60-day signal correctly

Use these labels:

- **Active with displayed start date at least 60 days ago:** visible status and date support that limited observation.
- **Observed active across a 60-day window:** your dated captures show it active at multiple points.
- **Continuity unknown:** you cannot establish what happened between observations.

None of these establishes profitability, spend or uninterrupted delivery. Use longevity to prioritize analysis, then validate ideas with your own account data.

## 4. Prompt 1: Validate the inputs

Paste into Astra with your input pack and product files.

```text
Act as an ecommerce creative strategist preparing Meta static ads.

Audit the attached input pack and product references before writing concepts.

Create:
1. A product truth table: fact, evidence source, permitted wording,
   required qualification and unsupported extensions to avoid.
2. A product reference lock describing the exact SKU, shape, color,
   materials, packaging, logo and visible label text.
3. A buyer evidence table separating direct evidence from assumptions.
4. A missing-input list.

Rules:
- Use only supplied or directly verified facts.
- Do not infer product efficacy from ingredients alone.
- Do not invent reviews, sales, discounts, certifications or results.
- Competitor claims are not evidence for our product.
- Read the actual reference images. Flag anything too small to verify.
- Mark unsupported statements UNKNOWN.
- If a gap blocks truthful advertising, ask one consolidated question.
- Otherwise continue using explicit, conservative assumptions.

End with a compact APPROVED FACTS block and a DO NOT CLAIM block.
These blocks will govern every later prompt.
```

## 5. Prompt 2: Analyze the actual competitor creative

Attach the ledger and corresponding creative files in small, clearly named batches.

```text
Analyze the attached competitor creative for an ecommerce Meta campaign.

Inspect the actual images or accessible video, not just captions,
transcripts or filenames.

For each capture ID, return:
- What you could inspect: full static, full video, selected frames or partial.
- Visual hook and verbal hook, separately.
- For accessible video: opening action, hook timing and key timestamps.
- Buyer situation and objection addressed.
- Promise, mechanism and visible proof device.
- Composition, product size, headline weight, contrast and first focal point.
- Eye path through the creative.
- CTA and offer, if visible.
- Relationship between the words and the visual.
- What is directly observed versus inferred.
- Confidence and missing evidence.

Use ledger dates to identify ads active with displayed start dates
at least 60 days before capture. Do not call them winners or imply
continuous delivery, spend or profitability.

Then cluster the batch by strategic angle, not just visual similarity.
Deduplicate repeated assets.

Output:
1. Per-ad analysis.
2. Repeated category messages.
3. Underused buyer questions.
4. Five transferable creative principles, each tied to capture IDs.
5. What we should avoid copying.

Do not reproduce a competitor's wording, distinctive artwork or packaging.
If you cannot access a file, identify it and omit visual conclusions.
```

## 6. Prompt 3: Map angles to buyer decisions

Attach your buyer evidence if it is not already in the session.

```text
Use our approved facts, buyer evidence and competitor analysis to build
a buyer decision map for this product.

For each decision, show:
- Purchase trigger.
- Desired outcome.
- Current alternative.
- Main hesitation.
- Evidence source ID.
- What the buyer needs to see.
- A possible ad angle.
- The visual that could communicate it.
- Any claim or evidence limitation.

Generate six distinct angles. A new headline alone is not a new angle.

Rank them using:
- Relevance to the supplied buyer evidence.
- Strength of product proof.
- Ability to communicate visually.
- Difference from repeated category messaging.
- Match with the landing page and offer.

Use qualitative ratings with reasons. Do not invent precision or results.

Select three angles for the first batch. Label each as evidence supported
or hypothesis. Explain the purchase decision each angle should help resolve.

Reject angles that depend on unsupported efficacy, invented urgency,
fabricated social proof or an offer we do not have.
```

## 7. Prompt 4: Write full concepts and matching copy

```text
Develop one complete Meta static concept for each of the three selected angles.

For each concept provide:
- Angle ID and concept ID.
- Buyer situation.
- One-sentence strategic proposition.
- Objection addressed.
- Approved fact or proof supporting the proposition.
- Visual idea in one sentence.
- Composition and approximate element positions.
- Product size as a percentage of canvas height.
- First focal point and intended eye path.
- Headline size, weight, line breaks and contrast.
- Supporting copy, if necessary.
- CTA wording and location.
- Exact on-image text.
- Two primary-text options, each under 80 words.
- One Meta headline under 40 characters.
- Optional description under 30 characters.
- Landing-page match.
- Failure risk and how to detect it.

Copy must belong to its angle:
- A portability angle should show and discuss portability.
- A mechanism angle must explain a verified mechanism.
- An objection angle must address that specific objection.

Use approved facts only. Do not borrow competitor phrasing.
Do not invent testimonials, before-and-after results, superiority,
scarcity, pricing or guarantees.

Make each concept understandable at phone size without reading
the primary text. Avoid em dashes.

Finish with your recommended master concept for each angle and why.
Do not render yet.
```

## 8. The strategist-to-image spec sheet

Save one completed sheet per concept. All coordinates below use percentages, measured from the top-left corner.

```yaml
spec_version: "1.0"
status: "draft"
angle_id: ""
concept_id: ""
variant_id: "V01"
strategy_model_used: ""
image_model_used: ""

strategy:
  buyer_situation: ""
  decision_to_resolve: ""
  proposition: ""
  objection: ""
  evidence_ids: []
  hypothesis: ""
  success_metric: ""

product:
  name: ""
  sku_variant: ""
  reference_files: []
  exact_packaging_text: |
    ...
  immutable_details: []
  permitted_changes: []
  prohibited_changes: []

claims:
  approved:
    - wording: ""
      source_id: ""
      qualification: ""
  prohibited: []

canvas:
  final_width_px: 1080
  final_height_px: 1350
  placement: "Feed"
  background_color: ""
  text_safe_margin_pct: 6

composition:
  visual_description: ""
  first_focal_point: ""
  eye_path: []
  product_box_pct:
    x: 0
    y: 0
    width: 0
    height: 0
  product_orientation: ""
  product_crop: ""
  lighting: ""
  shadow: ""
  props: []
  forbidden_elements: []

typography:
  font: ""
  fallback_font: ""
  headline_weight: ""
  headline_size_px_at_final_canvas: 0
  support_size_px_at_final_canvas: 0
  cta_size_px_at_final_canvas: 0
  text_color: ""
  alignment: ""

on_image_text:
  headline_exact: |
    ...
  support_exact: ""
  cta_exact: ""
  qualification_exact: ""
  additional_text_allowed: false

text_positions:
  headline_box_pct: {x: 0, y: 0, width: 0, height: 0}
  support_box_pct: {x: 0, y: 0, width: 0, height: 0}
  cta_box_pct: {x: 0, y: 0, width: 0, height: 0}
  qualification_box_pct: {x: 0, y: 0, width: 0, height: 0}

brand:
  logo_file: ""
  logo_position: ""
  palette: []
  style: ""
  avoid: []

meta_copy:
  primary_text: ""
  headline: ""
  description: ""
  button: "Shop Now"
  destination_url: ""

variation_control:
  parent_master: ""
  variable_changed: "none"
  locked_elements: []
  reason_for_change: ""

delivery:
  filename: ""
  export_format: "PNG"
  editor_finishing_required: []
  acceptance_checks: []
```

A qualification must sit near the claim it qualifies and remain readable. If it cannot fit, simplify or remove the claim.

## 9. Prompt 5: Produce the render-ready sheets

Paste the template above with this prompt.

```text
Convert the approved concepts into completed spec sheets using the supplied
template. Produce one separate sheet per concept.

Resolve every visual choice:
- Exact on-image text and line breaks.
- Product scale and bounding box.
- Headline, support and CTA bounding boxes.
- Colors, lighting, props and hierarchy.
- Reference filenames and immutable product details.
- Approved claims and source IDs.
- Export name and acceptance checks.

Check that boxes fit inside the canvas and do not collide.
Keep text inside the specified margins.

Do not put strategy notes or source IDs into the visible artwork.
Use "none" for deliberately absent optional elements.
Do not leave alternative creative directions inside a render-ready spec.

If a missing fact prevents completion, mark the sheet BLOCKED and state
exactly what is needed. Do not silently invent a resolution.

End each completed sheet with:
READY TO RENDER
or
BLOCKED: [specific missing input]
```

## 10. Worked example: a lip tint portability angle

This is a fictional production exercise, not a real brand case or performance result.

Assume your supplied product documentation confirms that the photographed SKU is a tinted lip balm. The photograph shows a closed tube. No wear-duration, hydration-duration, plumping or clinical claims are supplied.

### Buyer decision

**Hypothesis:** A shopper wants color they can carry for touch-ups.

**Angle:** Everyday portability.

**Visual proof:** Show the actual closed product beside an open makeup pouch, with enough context to communicate the carry occasion. Do not alter its size to imply it fits.

### Completed creative direction

```yaml
concept_id: "A01-C01"
variant_id: "V01"
status: "READY TO RENDER"
evidence:
  F01: "Supplied product documentation identifies this SKU as tinted lip balm."
  R01: "product-front.jpg establishes packaging and appearance."
buyer_insight_status: "Hypothesis to test"

canvas: "1080 × 1350, Feed"
background: "Warm ivory, #F4EFE8"
style: "Clean tabletop product photography"

product:
  reference: "product-front.jpg"
  variant: "Exact SKU shown in the reference"
  placement: "x 53%, y 28%, width 28%, height 48%"
  orientation: "Upright, front label facing camera"
  lock: "Preserve proportions, label, cap, color and surface finish"
  crop: "Entire product visible"

scene:
  prop: "Plain unbranded makeup pouch behind and left of product"
  scale_rule: "Use verified dimensions or a supplied product-and-pouch photo"
  missing_scale_fallback: "Omit pouch and use a product-only composition"
  lighting: "Soft upper-left daylight"
  shadow: "Short, soft shadow to lower right"

hierarchy:
  first: "Headline"
  second: "Product"
  third: "CTA"

text:
  headline: |
    A little color.
    Ready to go.
  support: "Tinted lip balm"
  cta: "Shop lip tint"
  additional_text: "None"

type:
  font: "Brand sans serif, or Arial if none supplied"
  headline: "82 px, bold, dark brown #30251F"
  support: "32 px, regular"
  cta: "30 px, bold"

positions:
  headline: "x 7%, y 9%, width 86%, height 20%"
  support: "x 7%, y 34%, width 38%, height 10%"
  cta: "x 7%, y 83%, width 45%, height 8%"

meta_copy:
  primary_text: "A little color for your everyday routine. Explore the tinted lip balm and choose your shade."
  headline: "Your everyday lip tint"
  button: "Shop Now"
  destination: "Exact product page for the photographed SKU"

prohibited:
  - "Long-lasting"
  - "Plumps lips"
  - "All-day hydration"
  - "Healthier lips"
  - "Invented shade names"
  - "Changes to packaging"
```

Packaging text should remain faithful to the supplied product. It does not automatically authorize stronger promotional claims.

## 11. Prompt 6: Render the master

Open an image session. Attach the completed sheet, original product photos and approved logo.

```text
Create one finished ecommerce static ad from the attached READY TO RENDER spec.

Use the product reference as the source of product identity.
Use the spec as the source of layout and advertising copy.

Requirements:
- Match the exact SKU, proportions, color, packaging and visible label.
- Preserve the original logo and packaging text.
- Follow product scale, composition, lighting and hierarchy.
- Render on-image text exactly, including line breaks.
- Add no extra words, badges, claims, prices or decorative logos.
- Keep the product unobscured and the headline readable at phone size.
- Do not turn internal spec notes into visible text.
- Produce one full-canvas ad, not a mockup, contact sheet or framed poster.
- Follow the requested aspect ratio.

If exact logo or packaging reproduction fails, do not invent a substitute.
Use a background-and-layout render that can receive the original product
cutout in an editor.

Attached specification:
[PASTE THE COMPLETED SPEC]
```

Inspect the first render before requesting variants. Image instructions do not guarantee exact text, packaging or layout.

## 12. Prompt 7: Audit the actual render

Return to Astra. Attach the render, spec and original references.

```text
Audit the attached rendered ad against its spec and original product photos.

Inspect the actual image. Do not assume the render followed instructions.

Return a table with:
Check | Pass / Fail / Unclear | Visible evidence | Exact correction

Check:
1. Product SKU and variant.
2. Shape, proportions, cap, material, color and label.
3. Every on-image word, character, punctuation mark and line break.
4. Missing or invented text.
5. Claim support and qualifications.
6. Product scale and position.
7. First focal point and eye path.
8. Headline contrast and phone-size readability.
9. CTA visibility.
10. Logo fidelity.
11. Prop scale, shadows and physical plausibility.
12. Canvas, crop and placement fit.
13. Match between the ad promise and supplied landing-page information.

Transcribe all visible advertising text before comparing it with the spec.
Mark tiny or ambiguous packaging text Unclear.

Give one disposition:
- APPROVE FOR HUMAN REVIEW
- EDIT REQUIRED
- REBUILD REQUIRED

Then write the smallest correction prompt that resolves all failures
without changing approved elements.
```

Manually verify product identity, claims and exact text. View the ad at roughly phone-display width as well as full resolution.

## 13. Prompt 8: Make a controlled edit

Attach the approved parent image, original product reference and spec again.

```text
Edit the attached parent ad.

Parent file:
[EXACT FILENAME]

Required changes:
[NUMBERED LIST OF SPECIFIC CORRECTIONS]

Preserve:
- Exact product identity and original reference details.
- All approved wording outside the requested changes.
- Product scale, crop and position unless listed above.
- Background, lighting, props, colors and hierarchy unless listed above.
- Canvas dimensions and aspect ratio.

Do not introduce new claims, decorative elements, labels or copy.
Return one edited ad.

If the requested edit causes unrelated changes, return to the attached
parent rather than using the drifted version as the new baseline.
```

After two unsuccessful correction attempts, finish the affected element in Canva or Photoshop. Use the original product cutout for packaging fidelity and editable text for exact typography.

## 14. Prompt 9: Build six to ten variants per angle

Use Astra to plan the variants before generating them.

```text
Build a controlled variant plan for each approved angle.

Create six variants per angle:
V01: Approved master.
V02: Headline alternative addressing the same buyer decision.
V03: Second headline alternative addressing the same buyer decision.
V04: Product scale change only.
V05: Background treatment change only.
V06: Composition change only.

Optionally add:
V07: Evidence treatment, only if supported proof exists.
V08: Relevant usage-context treatment.
V09: CTA wording change only.
V10: Supported offer treatment, only if an actual offer exists.

For every variant provide:
- Parent master filename.
- Exact variable changed.
- Exact replacement text or visual instruction.
- Elements that remain locked.
- Buyer-response hypothesis.
- Claim evidence needed.
- Complete updated spec sheet.
- Export filename.

Compare every variant directly with V01.
Do not build a serial chain where each version inherits the previous edit.

Keep the strategic angle constant. If the buyer decision changes,
assign a new angle ID instead of calling it a variation.

Do not force unsupported V07-V10 treatments. Stop at six when appropriate.
```

### Example six-version batch

| Version | Change from master | Exact change |
|---|---|---|
| V01 | None | Approved lip tint portability master |
| V02 | Headline | “Your everyday / touch of color.” |
| V03 | Headline | “Color for / wherever next.” |
| V04 | Product scale | Increase product height from 48% to 55%, keeping it fully visible |
| V05 | Background | Replace ivory with pale pink, preserving adequate text contrast |
| V06 | Composition | Product left, headline right, preserving wording and product scale |

Render each variant with Prompt 6 or edit it from V01 with Prompt 8. Audit each with Prompt 7.

These are exploratory comparisons. If several elements change together, you cannot attribute the outcome to one element.

## 15. Prompt 10: Adapt placements and prepare the handoff

```text
Prepare the approved creative batch for Meta placement adaptation.

For each selected master, write separate specs for:
- 1080 × 1350 Feed.
- 1080 × 1920 Stories/Reels placement.
- 1080 × 1080 square where required.

Recompose each layout. Do not merely stretch or crop it.
Preserve product identity, exact approved claims and strategic angle.

Keep critical text, product details and CTA away from interface overlays.
For the vertical composition, use a conservative starting layout with
the top 14% and bottom 20% free of essential text, then require checking
in the actual Ads Manager placement preview. These are working margins,
not a guarantee for every placement.

Return:
1. A complete spec per adaptation.
2. Any copy that must be shortened, for approval before rendering.
3. A launch manifest with:
   filename, angle_id, concept_id, variant_id, parent_master,
   variable_changed, placement, primary_text, Meta headline,
   button, destination_url, claim_source_ids and approval_status.
4. A list of unresolved production issues.

Do not mark an unrendered adaptation visually approved.
Do not publish or launch ads.
```

## 16. Finish and test in Meta

### Export checklist

- Exact product and variant match the destination page.
- Headline, CTA, price and qualifications are correct.
- No generated claims slipped onto the package or background.
- Logo and product label match the originals.
- Final dimensions and filenames match the manifest.
- Text remains readable at phone size.
- Feed, Stories and Reels previews show the intended composition.
- Any automatic creative enhancements are inspected. Disable transformations that compromise a controlled comparison where the interface allows it.
- The click destination opens the correct product or offer.
- Tracking parameters identify angle, concept and variant.

Use a naming pattern such as:

```text
A01_C01_V03_FEED_1080x1350.png
```

Example tracking structure:

```text
utm_source=meta
utm_medium=paid_social
utm_campaign=static_angle_test
utm_content=A01_C01_V03
```

### Test the angles before expanding every variation

For a store optimizing ecommerce purchases:

1. Use a Sales campaign with the correct website destination and Purchase event.
2. Keep audience, offer, destination, attribution setting and schedule consistent across the comparison.
3. Start with the three approved angle masters and an existing control if available.
4. Use Meta’s A/B testing tools when you need a more controlled comparison.
5. Treat ordinary ad-set delivery as directional because allocation may be uneven.
6. Set the budget, evaluation window and acceptable loss before launch using your own economics.
7. Expand the promising angle into its planned variants.

No universal budget or purchase count makes every store’s result reliable.

### Read results in order

| Observation | What to inspect next |
|---|---|
| Weak outbound click response | Buyer relevance, hook clarity, product visibility |
| Clicks but few landing-page views | Load speed, destination errors, accidental clicks |
| Landing-page views but few purchases | Message match, offer, shipping, trust, checkout |
| Purchases at an acceptable cost | Contribution margin, returns and whether results persist |

Judge the campaign against its purchase economics. CTR alone does not establish a successful ecommerce ad.

### Results log

```csv
ad_id,filename,angle_id,variant_id,variable_changed,start_date,end_date,spend,impressions,outbound_clicks,landing_page_views,purchases,purchase_value,cpa,roas,attribution_setting,decision,limitations
```

Use `N/A` for CPA when purchases are zero. Record low delivery, small samples and overlapping changes before drawing conclusions.

## 17. Session completion checklist

- [ ] Product truth table and reference lock completed.
- [ ] Actual competitor assets inspected with coverage stated.
- [ ] Longevity observations separated from performance claims.
- [ ] Buyer decision map completed.
- [ ] Three distinct angles selected.
- [ ] Full concepts and matching copy written.
- [ ] One render-ready spec per concept.
- [ ] Masters rendered and inspected against original references.
- [ ] Six to ten planned versions per angle, with unsupported treatments omitted.
- [ ] Every generated version audited.
- [ ] Placement adaptations rendered and previewed.
- [ ] Editable finishing completed where exact text or packaging required it.
- [ ] Launch manifest, destination links and test plan ready.
