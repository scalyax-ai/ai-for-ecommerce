# GLOSS: The Beauty Video Ad Workflow and Prompt Pack

**How to use this**
Fill in the product brief, paste the storyboard prompt into Claude, then generate and animate the six shots below.
Assemble the clips into a 15-second Meta ad, approve one version, then use the variation system to build your library.

## 1. Set up the tools and files

Use:

- **Claude Opus 4.8:** storyboard, shot prompts and variation planning.
- **GPT Image 2:** reference-based still generation.
- **Seedance 2.0:** image-to-video animation.
- **CapCut, DaVinci Resolve or Premiere Pro:** editing, text, audio and export.

The guide and prompts are free. Model access, subscriptions and generation credits may cost money. Check availability before starting. OpenAI currently marks GPT Image 2 as deprecated, so use its available successor if your account no longer offers it. [GPT Image 2 documentation](https://developers.openai.com/api/docs/models/gpt-image-2?site_locale=en)

Seedance 2.0 supports image references and camera-motion direction. Controls vary by interface. The settings below are production starting points; descriptive instructions such as “slow push-in” belong in the prompt when no matching control exists. [Seedance 2.0 overview](https://seed.bytedance.com/en/seedance2_0)

Create this folder structure:

```text
beauty-ad/
  01-references/
  02-brief/
  03-stills/
  04-clips/
  05-edit/
  06-exports/
  manifest.csv
```

Collect these references:

| File | What to supply |
|---|---|
| `product-front.png` | Clear, straight-on photo of the actual SKU |
| `product-side.png` | Side view showing dimensions and cap shape |
| `applicator.png` | Actual wand, dropper or dispenser |
| `shade-reference.png` | Accurate product shade under neutral light |
| `label.png` | Clean packaging artwork, if available |
| `model-reference.png` | Optional authorized adult model reference |
| `approved-claims.txt` | Claims supported by the product page or evidence |

A phone photo is enough to establish packaging identity. Use the real product photo for the final offer card if generated packaging drifts.

**Generate one approved still per shot.** Seedance creates the intervening video frames. You do not need to generate every video frame separately.

## 2. Complete the product brief

Copy and fill this in:

```text
PRODUCT NAME:
SKU:
PRODUCT TYPE:
SHADE NAME:
SHADE DESCRIPTION:
PACKAGING:
APPLICATOR:
ACTUAL FINISH:
ACTUAL TEXTURE:

APPROVED CLAIMS:
List only claims supported by the product page or supplied evidence.

PROHIBITED CLAIMS:
List anything the ad must not imply.

AUDIENCE:
Describe the shopping context, not a personal flaw.

PRIMARY ANGLE:
Choose one: shade / shine / application / texture / packaging.

OFFER:
Include only a live, verified offer. Otherwise write NONE.

LANDING PAGE:
BRAND COLORS:
EXACT CTA:
REFERENCE FILES:
MODEL REQUIREMENTS:
ASSET OR LIKENESS RESTRICTIONS:

DELIVERABLE:
15-second vertical Meta video ad.
Six shots.
No generated text inside the footage.
Text and branding added in the editor.
```

### Worked example

The following is a fictional production brief, not a claim about an existing product:

```text
PRODUCT NAME: [Your gloss]
SKU: [Your SKU]
PRODUCT TYPE: Lip gloss
SHADE NAME: [Your shade]
SHADE DESCRIPTION: Sheer rose pink
PACKAGING: Use attached actual product references
APPLICATOR: Use attached actual applicator reference
ACTUAL FINISH: High shine
ACTUAL TEXTURE: Use supplied texture reference

APPROVED CLAIMS:
Product category and shade only.
Use shine as a visual angle only when faithful to the real product.

PROHIBITED CLAIMS:
Plumping, healing, hydration duration, wear duration, clinical results,
ingredient benefits, customer quotes and before-and-after results.

AUDIENCE:
Beauty shoppers comparing everyday gloss shades.

PRIMARY ANGLE: Shade and shine
OFFER: NONE
LANDING PAGE: [Actual product URL]
BRAND COLORS: [Actual colors]
EXACT CTA: Shop the shade
REFERENCE FILES: Actual product, applicator and shade images
MODEL REQUIREMENTS: Adult, natural skin texture
ASSET OR LIKENESS RESTRICTIONS: No celebrity resemblance

DELIVERABLE:
15-second vertical Meta video ad.
Six shots.
No generated text inside the footage.
Text and branding added in the editor.
```

## 3. Paste this storyboard prompt into Claude

Attach the brief and reference images. Select Opus 4.8 if available.

```text
You are a beauty ecommerce creative director and production planner.

Build a complete 15-second Meta video ad from the attached product brief
and references.

Use only facts supplied in the brief. Do not invent ingredients, benefits,
test results, prices, discounts, testimonials or performance claims.

If a material product fact is missing, identify it and avoid depending on it.
Do not stop for optional aesthetic choices.

Deliver:

1. A reference audit:
   - Which files establish packaging, applicator, shade and model identity.
   - Any uncertainty that could make the ad misrepresent the product.

2. A continuity sheet:
   - Exact product appearance from the references.
   - Shade and texture.
   - Adult model appearance, where applicable.
   - Background, lighting direction and color treatment.
   - Elements that must stay identical across shots.

3. A six-shot storyboard totaling exactly 15 seconds:
   - Shot ID.
   - Timeline in and out.
   - Purpose.
   - Composition.
   - Subject action.
   - Camera movement.
   - Editor-added text.
   - Transition.
   - Main generation risk.

4. One complete image prompt for each shot.
   Each prompt must independently include the necessary continuity details.
   Specify which references to attach.
   Generate a single still suitable for animation, not a storyboard collage.
   Keep text and logos out of generated scene elements.

5. One complete Seedance image-to-video prompt for each approved still.
   Use one main action and one camera movement per shot.
   Include timing, a stable opening, a stable ending and preservation rules.
   Describe slow-motion appearance without pretending it guarantees
   a particular capture frame rate.

6. An editor assembly table:
   - Exact clip order and trim duration.
   - Text.
   - Sound cue.
   - Transition.
   - Final CTA.

Production requirements:
- Vertical 9:16 composition.
- Product or relevant texture visible from the opening.
- First two seconds must make the product category understandable.
- Natural skin texture and plausible anatomy.
- Accurate product packaging and shade.
- No exaggerated cosmetic transformation.
- No fake customer or expert endorsement.
- Decorative liquid scenes must not imply an ingredient or product property.
- Final card uses the actual product photo when exact labeling matters.
- Avoid generated camera whips. Plan fast transitions in the editor.
- Make the ad understandable with sound muted.

Use this six-shot structure unless the brief makes a shot unsuitable:
S01: Gloss-on-lips macro hook.
S02: Applicator contact.
S03: Droplet and ripple on a decorative surface.
S04: Dewy cheek detail, only if relevant to the product.
S05: Product with decorative crystalline splash.
S06: Clean product end card.

For a lip-only product, replace S04 with a second lip finish angle.
Do not imply that lip gloss is a facial skincare product.

Output the finished production pack, not advice about how to make one.
```

## 4. Generate the six stills

Use the following prompts for the lip gloss example. Attach the listed references each time.

Set portrait orientation. Request 9:16 if available; otherwise use the closest portrait output and crop in the editor. Keep the subject away from crop edges.

Generate a draft first. Approve product identity and composition before spending credits on more versions.

### S01: Gloss macro hook

**Attach:** shade reference and authorized model reference, if used.

```text
Create one photorealistic beauty advertising still for a vertical 9:16
lip gloss video.

Extreme close-up of an adult model's relaxed, closed lips wearing the sheer
rose-pink gloss shown in the attached shade reference. Match the reference
shade and coverage. Preserve the same adult model identity as the attached
model reference, if supplied.

Show fine lip lines, natural surrounding skin texture and a controlled,
broad highlight across the lower lip. Soft directional light from upper
left, warm neutral background, restrained color grading. Macro-lens look
with the center of both lips in focus and gentle falloff toward the edges.

Frame the lips in the middle of the portrait composition. Leave uncluttered
space above for editor-added copy. The mouth is still and anatomically
plausible. No teeth visible.

No product-benefit transformation, exaggerated lip volume, glitter unless
present in the real product, airbrushed skin, text, watermark or collage.
Output a single still image.
```

### S02: Applicator contact

**Attach:** approved S01, applicator reference and shade reference.

```text
Create one photorealistic vertical beauty advertising still.

Use the attached approved lip image as the exact model, lighting, lip shape,
skin texture and shade reference. Use the attached actual applicator image
for the wand's shape, material and proportions.

Show the applicator entering from frame right, its tip gently touching
the right half of the lower lip. Capture the beginning of one short,
controlled application stroke. Keep the contact point clearly visible.
Crop the hand out of frame.

Match the sheer rose-pink gloss to the actual shade reference. Preserve
natural lip lines. Soft upper-left key light, warm neutral background,
macro detail, no dramatic change in lip size or coverage.

Leave breathing room around the wand so it can move slightly during
animation. No extra applicator, duplicated mouth, deformed contact point,
floating liquid strand, text, watermark or collage.
Output a single still image.
```

### S03: Droplet and ripple

**Attach:** approved S01 for palette only.

```text
Create one photorealistic vertical 9:16 beauty campaign still.

A single clear decorative water droplet hangs just above a shallow,
transparent water surface on a blush-colored studio set. The water is
a separate abstract visual element. Do not show it coming from the gloss,
its applicator or its packaging.

Use the attached approved image only to match the warm blush palette
and upper-left lighting direction.

Low viewpoint near the water surface. One small existing circular ripple,
crisp reflections, physically plausible water, minimal composition.
Leave room beneath the droplet for an impact and expanding ripple.

No product bottle, ingredient imagery, fruit, flowers, text, watermark,
multiple droplets or collage.
Output a single still image.
```

### S04: Second lip finish angle

**Attach:** approved S01 and shade reference.

```text
Create one photorealistic vertical beauty advertising still.

Show the same adult model and the same sheer rose-pink lip gloss as the
attached approved lip image. Preserve lip proportions, skin tone, shade,
coverage and natural skin texture.

Use a slightly oblique close-up angle, approximately a small turn from
the original frontal view. Lips remain relaxed and closed. A soft,
broad highlight defines the actual glossy finish. Upper-left studio
lighting, warm neutral background, restrained color treatment.

Keep the full lip outline visible with space around it for a subtle
camera slide during animation. No applicator in this shot.

No before-and-after comparison, increased lip volume, altered facial
identity, skin smoothing, invented glitter, text, watermark or collage.
Output a single still image.
```

**For a skincare product:** replace this with a dewy cheek macro only when it faithfully represents the product’s intended use. Use this alternative prompt:

```text
Create one photorealistic vertical beauty advertising still showing an
adult model's cheek and upper cheekbone after application of the skincare
product in the attached brief.

Match the authorized adult model reference if supplied. Preserve pores,
fine facial hair and natural skin texture. Show a restrained surface sheen
consistent with the actual product finish reference. Soft upper-left light,
warm neutral background, cheekbone in focus.

This is a cosmetic finish illustration. Do not depict treatment of acne,
pigmentation, wrinkles or another condition. Do not create a transformation
or imply a measured result.

No eye distortion, plastic skin, excessive wetness, text, watermark or collage.
Output a single still image.
```

### S05: Crystalline product splash

**Attach:** actual front and side product photos.

```text
Create one photorealistic vertical 9:16 product advertising still using
the exact product packaging in the attached front and side references.

The closed product stands upright on a dry blush-colored pedestal.
Preserve its silhouette, cap, proportions, materials and label placement.
Use soft upper-left lighting and a restrained warm blush palette.

Behind the pedestal, show one sculptural arc of clear decorative water
with crisp crystalline highlights. The water is a separate set element,
not an ingredient or the product formula. Keep all water behind the
product and away from the label.

The product is the dominant subject. Leave the upper part of the frame
uncluttered for editor-added copy. Keep the pedestal and bottle stable.

Do not invent lettering. If exact label reproduction is uncertain,
leave the label region suitable for replacement with the real artwork
in the editor. No additional products, floating cap, warped packaging,
text overlay, watermark or collage.
Output a single still image.
```

### S06: End-card background

**Attach:** actual product photo for scale and placement reference.

```text
Create a clean vertical 9:16 beauty advertising background plate.

Warm blush studio background with a subtle tonal gradient, soft upper-left
lighting and a simple low pedestal in the lower-middle portion.

Leave the center clear for an actual product photo to be composited in
the editor. Leave uncluttered space above for the product name and shade,
and below the product for a short call to action.

Use the attached product image only to judge how much space to reserve.
Do not generate the product, its packaging, any lettering, logos, badges,
prices or buttons.

Photorealistic studio surface, restrained shadows, minimal composition.
Output a single still image.
```

Composite the actual product photo over S06 in the editor. Add its shadow, product name, shade and CTA there.

## 5. Animate the approved stills in Seedance

Upload one approved still per generation. Assign it as the starting frame when your interface supports that control; otherwise use it as the primary image reference.

### Starting settings

These are suggested workflow settings, not universal Seedance menu labels.

| Setting | Starting choice |
|---|---|
| Model | Seedance 2.0, if available |
| Workflow | Image-to-video |
| Composition | Portrait 9:16 |
| Clip duration | 5 seconds if offered; otherwise nearest supported duration |
| Resolution | 1080p if offered; otherwise highest practical option |
| Motion | Low for lips and packaging; moderate for isolated water |
| Camera | One restrained movement |
| Audio | Disable if offered, or mute generated audio in the editor |
| Reference strength | Favor preservation if the interface exposes it |
| Seed | Record it if exposed; do not rely on it to preserve identity |

Five seconds gives trimming room. The final ad uses only selected portions of each clip.

### S01 motion prompt

```text
Animate the supplied lip macro as one continuous restrained beauty shot.

First second: hold the exact composition almost still.
Middle three seconds: a very slow camera push-in, with a soft studio
reflection moving slightly across the lower lip.
Final second: settle into a stable composition.

The adult model keeps the lips relaxed and closed. Preserve lip shape,
natural lines, skin texture, gloss shade and lighting. Slow-motion visual
feel. No talking, lip licking, teeth, volume change, face morphing,
new objects, text or cut.
```

### S02 motion prompt

```text
Animate the supplied applicator-contact image as one continuous shot.

First second: hold the existing contact.
Middle three seconds: the applicator makes one short, gentle stroke
toward the center of the lower lip, then stops.
Final second: hold still.

Keep the camera locked. Preserve the exact applicator shape, lip anatomy,
adult model identity, gloss shade and existing coverage. The lips remain
relaxed. No repeated application, large deposit of liquid, stretching,
extra wand, visible hand entering frame, new text or cut.
```

### S03 motion prompt

```text
Animate the supplied decorative water image as one continuous macro shot.

First second: the single suspended droplet begins descending.
Middle three seconds: it contacts the surface once, creating one small,
physically plausible crown and outward circular ripples.
Final second: ripples continue gently as the surface settles.

Locked low camera. Slow-motion visual feel. Preserve the blush set,
lighting direction and clear water appearance. Keep the splash modest.
No product entering frame, extra falling droplets, explosive water,
reverse motion, text or cut.
```

### S04 motion prompt

```text
Animate the supplied oblique lip close-up as one continuous beauty shot.

First second: hold the composition.
Middle three seconds: a subtle lateral camera slide reveals a small
change in the gloss reflection.
Final second: settle and hold.

The adult model remains still with closed, relaxed lips. Preserve identity,
lip proportions, shade, coverage, skin texture and lighting. No head turn,
smile, talking, plumping, skin smoothing, new objects, text or cut.
```

For the skincare alternative, replace “lip close-up” with “cheek close-up” and replace the lip-preservation instructions with “preserve facial anatomy, pores and the existing surface sheen.”

### S05 motion prompt

```text
Animate the supplied product and decorative water image as one continuous
studio advertising shot.

First second: hold the product and pedestal completely still.
Middle three seconds: the decorative water arc behind the product moves
gently downward under gravity, with a few small droplets separating.
Final second: water movement settles.

Camera remains locked. The product is rigid and unchanged throughout:
same silhouette, cap, dimensions, label position and materials.
Water stays behind the product and never obscures its label.

No bottle rotation, floating packaging, cap opening, label mutation,
water passing through objects, explosive splash, new text or cut.
```

### S06 movement

Build this in the editor for reliable product fidelity:

1. Place the generated background on the timeline.
2. Composite the actual product photo and approved artwork.
3. Group the background, product and shadow.
4. Animate the group from 100% to 103% scale over three seconds.
5. Keep text stationary.

## 6. Assemble the 15-second ad

Use a **1080 × 1920, 30 fps** editing timeline. These are editing choices, not claims about the source footage’s capture rate.

| Timeline | Shot | Duration | Editor text | Sound |
|---|---|---:|---|---|
| 00:00–00:02 | S01 | 2 seconds | Meet your next gloss | Soft opening accent |
| 00:02–00:04.5 | S02 | 2.5 seconds | `[Actual shade name]` | Subtle application sound |
| 00:04.5–00:06 | S03 | 1.5 seconds | None | Small water drop |
| 00:06–00:09 | S04 | 3 seconds | A closer look | Quiet music bed |
| 00:09–00:12 | S05 | 3 seconds | `[Actual product name]` | Restrained splash accent |
| 00:12–00:15 | S06 | 3 seconds | `[Shade name]` + Shop the shade | Music resolves |

### Editing steps

1. Import approved clips and choose the cleanest continuous section of each.
2. Trim to the durations above. Avoid sections with anatomy or packaging drift.
3. Start immediately on S01. Skip a separate logo intro.
4. Use hard cuts for the first version.
5. Match exposure and white balance between clips. Protect the actual product shade.
6. Add text in the editor. Begin around 60 px on a 1080-wide canvas and check readability on a phone.
7. Keep critical text within the central area. As a working guide, reserve the top 250 px, bottom 400 px and rightmost 150 px for placement UI. Verify in Meta’s placement preview.
8. Add music cleared for paid advertising and restrained sound effects.
9. Keep peak audio below clipping. If using voiceover, lower music until every word is clear.
10. Export and watch the entire file on a phone, both muted and with sound.

### Optional whip-pan transition

Create the whip in the editor between S04 and S05:

- Use a directional slide with motion blur lasting approximately 4 to 6 frames.
- Keep the movement direction consistent.
- Ensure the product is clear immediately after the transition.
- Remove it if it hides the product or interrupts comprehension.

### Optional voiceover

```text
Meet [product name] in [shade name].
Take a closer look at the finish.
Shop the shade.
```

Use the product’s real pronunciation. Do not add unsupported benefits to fill the runtime.

### Export starting point

```text
Container: MP4
Video codec: H.264
Dimensions: 1080 × 1920
Frame rate: 30 fps
Scan: Progressive
Color: SDR, Rec.709
Video bitrate: 12–20 Mbps
Audio: AAC, 48 kHz, 192 kbps
Duration: 15 seconds
```

Create a separate 4:5 version at **1080 × 1350** for feed placements. Reframe each shot and reposition text manually.

## 7. Repair problems without rebuilding everything

| Problem | Specific fix |
|---|---|
| Product label changes during animation | Use a locked product photo over the moving background |
| Wand merges into the lip | Shorten the stroke; regenerate only S02 |
| Lip shape changes | Remove mouth action and use camera movement only |
| Skin looks plastic | Regenerate the still with visible pores and restrained retouching |
| Shade changes between shots | Reattach the same neutral-light shade reference and correct white balance |
| Water resembles thick gel | Specify clear decorative water with low viscosity |
| Splash obscures packaging | Move it behind the product or composite it separately |
| Model identity changes | Derive the next still from the approved model image |
| Slow motion feels frozen | Add one small subject action; keep the camera locked |
| Clip needs extreme slowing | Regenerate with slower action; check any optical-flow retiming for distortions |
| Ad looks polished but product is unclear | Bring packaging or category text into the opening |
| Generated text is wrong | Remove it and add exact text in the editor |

Paste this repair prompt into Claude with the failed frame:

```text
Inspect this failed beauty advertising frame against the attached approved
references.

Identify the single most important visible defect affecting product truth,
anatomy or continuity.

Write:
1. A one-sentence diagnosis.
2. A replacement image prompt or motion prompt that changes only the
   necessary element.
3. The references to attach.
4. Whether compositing the actual product photo would be more reliable.

Preserve every approved element. Do not invent product details or claims.
```

## 8. Build hundreds of variations from approved components

Use a modular library:

- **10 openings**
- **5 middle sequences**
- **4 endings**

This creates **10 × 5 × 4 = 200 possible assemblies**. It does not mean 200 distinct concepts or 200 proven ads.

Keep each module the same duration:

| Module | Duration |
|---|---:|
| Opening | 2 seconds |
| Middle | 10 seconds |
| Ending | 3 seconds |
| Total | 15 seconds |

### Ten opening modules

Each includes its own two-second visual and editor-added hook.

| ID | Visual | Hook |
|---|---|---|
| H01 | Frontal lip macro | Meet your next gloss |
| H02 | Actual product close-up | Your next gloss shade? |
| H03 | Applicator contact | A closer look at application |
| H04 | Oblique lip macro | See the finish up close |
| H05 | Actual shade swatch | Meet `[shade name]` |
| H06 | Wand beside actual packaging | From wand to lips |
| H07 | Lip macro with moving highlight | Catch the light |
| H08 | Actual product and matching swatch | The shade, up close |
| H09 | Two approved finish angles | One shade. Two angles. |
| H10 | Product reveal on pedestal | Your gloss lineup starts here |

Use H09 only when both angles show the same shade accurately.

### Five middle modules

Each middle totals ten seconds.

| ID | Sequence |
|---|---|
| M01 | Applicator 2.5s → ripple 1.5s → finish 3s → product 3s |
| M02 | Product 3s → applicator 3s → finish 4s |
| M03 | Actual swatch 3s → finish 4s → product 3s |
| M04 | Applicator 3s → finish 3s → product splash 4s |
| M05 | Product 2s → finish 3s → applicator 2s → product 3s |

### Four ending modules

| ID | End-card content |
|---|---|
| E01 | Actual product + shade name + Shop the shade |
| E02 | Actual product + matching swatch + Find your shade |
| E03 | Actual product + product name + Shop lip gloss |
| E04 | Actual product + verified live offer + Shop now |

Use E02 only when the landing page supports shade selection. If there is no verified offer, make E04 an alternate product composition with “Explore the shade.”

### Batch planning prompt

```text
Create a production manifest for a modular beauty ecommerce video library.

Use the attached approved product brief, continuity sheet and asset list.

Available modules:
Openings H01 through H10, each 2 seconds.
Middles M01 through M05, each 10 seconds.
Endings E01 through E04, each 3 seconds.

Enumerate all 200 combinations exactly once.
Use IDs such as H01_M01_E01.

Return CSV with:
variant_id, hook_id, middle_id, ending_id, sku, shade,
opening_asset, middle_assets, ending_asset, overlay_copy,
claim_source, landing_page, production_status, compatibility_note

Rules:
- Do not invent missing assets or claim sources.
- Mark missing assets NEEDS_ASSET.
- Mark incompatible combinations HOLD and explain why.
- Keep each variant to one actual SKU and shade.
- Do not imply a decorative liquid is an ingredient.
- Check hook, visual, CTA and landing-page consistency.
- Flag combinations with repetitive adjacent shots.
- Do not describe any variant as a winner.

After the manifest, select a first review batch of 10 variants:
one per hook, with middle and ending held constant where compatible.
Explain which variable this batch tests.
```

### Add shades and models carefully

For each new shade:

1. Supply its actual shade reference.
2. Regenerate all visible lips, swatches and applicator deposits.
3. Use the correct packaging and landing-page selection.
4. Review shade accuracy before reusing the edit.

For each new adult model:

1. Approve one identity reference.
2. Regenerate all face shots for that model.
3. Reuse product-only and decorative shots where compatible.
4. Check that the edit does not imply the model is a customer or endorser.

Renaming a file does not create a valid shade or model variation.

## 9. Review and test in Meta

Before upload, confirm:

- Product, shade, applicator and packaging match the actual SKU.
- No label drift, extra anatomy, flicker or broken liquid physics.
- Generated visuals do not exaggerate the actual cosmetic finish.
- Every benefit, price and offer has a source.
- Decorative scenes do not imply ingredients.
- No synthetic testimonial, fake review or fabricated endorsement.
- Text is readable in the placement preview.
- The landing page matches the shade, offer and CTA.
- Music and reference assets are cleared for advertising.
- The ad works with sound muted.

For a useful first test:

1. Start with a small set of meaningfully different hooks.
2. Hold the middle, ending, audience, offer and landing page constant.
3. Use Meta’s experiment tools where available to isolate the comparison.
4. Assess attention alongside downstream purchases and acquisition cost.
5. Treat low-spend observations as directional.
6. Test middle sequences after identifying promising openings.
7. Test endings after the hook and middle are stable.

Creative volume supplies more hypotheses to test. It does not guarantee delivery or better performance.

## 10. Track assets, costs and results

Use this CSV header:

```csv
variant_id,sku,shade,model_id,hook_id,middle_id,ending_id,image_model,video_model,reference_files,prompt_version,image_attempts,video_attempts,generation_cost,editing_minutes,qa_status,export_file,landing_page,meta_ad_id,spend,impressions,link_clicks,landing_page_views,purchases,revenue,notes
```

Calculate production cost from your own invoices and time:

```text
Cost per approved ad =
(image generation costs
+ video generation costs
+ editing labor
+ paid assets
+ allocated tool fees)
÷ number of approved exports
```

Include failed generations. Log reused assets once in the production total.

Use consistent filenames:

```text
SKU_SHADE_MODEL_SHOT_PROMPTVERSION_TAKE.ext

Example:
LIP01_ROSE_M01_S02_P03_T02.mp4

Final assembly:
LIP01_ROSE_H01_M01_E01_9x16_V01.mp4
```

Save the brief, references, exact prompts and edit project alongside the approved exports. That package lets you reproduce an ad, replace one failed shot and expand the library without starting over.
