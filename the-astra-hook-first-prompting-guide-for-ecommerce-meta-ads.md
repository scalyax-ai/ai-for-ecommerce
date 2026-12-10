# The Astra Hook-First Prompting Guide for Ecommerce Meta Ads

**How to use this:** Fill in the product brief, then paste it into Astra with the hook prompt below.
Choose a hook, generate the body and Seedance prompt, then render and check the finished ad before testing it.

## 1. Set the structure before asking for a script

Use this 15-second structure as a starting template. These timings are creative instructions, not performance benchmarks.

| Time | Job | What the viewer sees |
|---|---|---|
| 0–3 seconds | Create a specific unanswered question | A recognizable product problem or unexpected product action |
| 3–6 seconds | Begin answering it | The product doing one useful thing |
| 6–11 seconds | Make the mechanism clear | A closer view or second stage of the same demonstration |
| 11–15 seconds | Resolve the question and offer a next step | The result, recognizable product and one CTA |

**The asymmetry rules:**

1. The opening gets the strongest visual contrast, not the longest explanation.
2. Start with action already happening. Remove introductions, logo animations and establishing shots.
3. Show the problem immediately. Delay only the explanation.
4. Give the opening one unresolved question. Answer it through the demonstration.
5. Make the body easier to follow than the opening. One action per shot.
6. Let the final shot settle long enough to recognize the product and read the CTA.
7. A loud hook can be visually surprising without shouting, flashing or making exaggerated claims.

Weak opening: “Introducing our versatile travel organizer.”

Stronger direction: Open on a charging cable caught beneath a packed bag. Show the familiar inconvenience before explaining the organizer.

## 2. Fill in this product brief

Attach actual product images. Use a front view, an alternate angle and a view of the feature being demonstrated.

```text
PRODUCT FACTS
Product:
Product page:
Product category:
Market and language:
Who uses it:
One specific use situation:
One visible problem in that situation:

Verified product features:
-
-
-

Primary benefit supported by those features:
What the product cannot do:
Claims we must not make:

SOURCE MATERIAL
Reference A: [attach image; describe what it establishes]
Reference B: [attach image; describe what it establishes]
Reference C: [attach image; describe what it establishes]
Real demonstration footage, if available:
Evidence supporting any performance claim:

PRODUCT IDENTITY LOCK
Exact color:
Material and finish:
Shape and proportions:
Visible parts and their positions:
Logo or label placement:
Details that must remain unchanged:
How it opens, closes or operates:

OFFER
Verified price, if used:
Verified promotion and conditions, if used:
Destination:
Single CTA:

CREATIVE DIRECTION
Placement: Meta Reels and Stories
Target edit: 15 seconds
Canvas: 9:16
Look: [natural tabletop demo / handheld home demo / clean studio]
Location:
Lighting:
Hands or presenter:
Available sound:
Forbidden visuals:
```

If a fact is missing, omit it from the ad. Do not let the model supply a discount, customer quote, certification, delivery promise or product capability.

## 3. Paste this hook prompt into Astra

Paste your completed brief beneath it.

```text
Act as an ecommerce direct-response creative director.

Develop opening concepts for a 15-second Meta ad using only the supplied product brief and references.

Write the opening first. Do not write the body yet.

OPENING CONSTRAINTS
- Start on a visible action or consequence in frame one.
- Make the use situation understandable without sound.
- Create one specific unanswered question by the end of second 3.
- The question must concern the actual product problem or mechanism.
- Show enough context to understand the problem immediately.
- Do not conceal the product category merely to create mystery.
- Do not resolve the question inside the hook.
- No greeting, brand introduction, logo animation or establishing shot.
- No generic “game changer,” “you need this” or “stop scrolling.”
- No invented claims, testimonials, urgency or demonstrations.
- No personal-attribute accusations directed at the viewer.
- Each opening must be physically simple enough to render.
- Use a maximum of 7 words for opening overlay text.
- A hook may use no text if the action communicates clearly.

Create 6 distinct concepts:
1. A familiar inconvenience already happening.
2. An interrupted product action.
3. A close view of a surprising but real mechanism.
4. A contrast within one scene.
5. An ordinary task approached differently.
6. A question answered by a visible product demonstration.

For each return:
- First frame.
- Visible action from 0 to 3 seconds.
- Optional overlay.
- Optional spoken line.
- The exact question left unanswered.
- The product demonstration that will answer it.
- Reference or brief fact supporting the concept.
- Most likely rendering failure.

Recommend 2 concepts based on clarity, relevance, curiosity and
renderability. Explain the tradeoff. Do not predict ad performance.

BRIEF:
[paste completed brief]
```

Choose the opening whose eventual answer demonstrates a reason to buy. Reject a striking opening that leads into an unrelated product pitch.

## 4. Build the body around the selected hook

Paste this into the same conversation after choosing a concept.

```text
Use hook [NUMBER] from your previous answer.

Build a 15-second ecommerce Meta ad around that hook.

Preserve the selected opening's visual action and unanswered question.
Do not soften it into an introduction.

TIMELINE
0–3 seconds: selected hook.
3–6 seconds: begin the product action that answers the question.
6–11 seconds: make the mechanism and useful outcome clear.
11–15 seconds: resolve the opening and show one CTA.

ASYMMETRY
- Do not divide the ad into four equal beats.
- Put the strongest visual interruption in the first 3 seconds.
- Keep the body causally clear, with one action per shot.
- Resolve the opening through a visible demonstration.
- Do not introduce a second problem or a second product.
- End with a stable, recognizable product view.

CONTINUITY
Keep the exact product geometry, color, parts, logo placement,
location, lighting and hands consistent with the references.
Describe cuts explicitly. Avoid transformations and complex camera moves.

CLAIM CONTROL
Use only supplied facts.
Generated imagery is an illustration, not evidence of product performance.
If a demonstration requires physical validation or real footage, flag it.
Do not substitute generated footage for measured proof.

Return:
1. A shot table with time, visible action, framing and cut.
2. Voiceover, maximum 30 words total.
3. Editor-added overlays, maximum 7 words per card.
4. The opening question and the shot that answers it.
5. Product details that must stay fixed.
6. Any unsupported claim or unrenderable action to remove.

Keep voiceover and overlay instructions separate from the visual prompt.
```

## 5. Compile the Seedance 2.5 brief

Seedance 2.5 supports audio-video generation and clips up to 30 seconds. This workflow uses a shorter edit to keep the demonstration focused. See the [official Seedance 2.5 overview](https://seed.bytedance.com/en/seedance2_5/).

### Rendering setup

| Setting | Starting choice |
|---|---|
| Model | Seedance 2.5 |
| Aspect ratio | 9:16 |
| Duration | 15 seconds where supported |
| References | Actual product images with explicit roles |
| Preview | Draft mode if available |
| Final quality | Highest practical setting available in your interface |
| Sound | Product sounds or room tone; add final voiceover separately |
| Text | Add captions, prices, logos and CTA in the editor |
| Delivery export | 1080 × 1920, MP4, H.264, 30 fps |

Draft mode availability depends on the interface. BytePlus documents a 480p draft option for checking a generation before final rendering. See its [Seedance 2.5 documentation](https://docs.byteplus.com/en/docs/ModelArk/seedance-2-5).

Do not assume prompt timestamps will produce frame-accurate cuts. Trim the rendered footage in the editor. If a multi-shot generation drifts, generate the shots separately using the same references.

### Paste this compiler prompt into Astra

```text
Convert the approved shot table into a Seedance 2.5 visual prompt.

Use this exact order:

FORMAT
Duration, aspect ratio and intended visual style.

REFERENCE ROLES
Identify each attached reference by its actual attachment label.
State which reference controls product identity, alternate geometry
and feature operation. Do not invent reference syntax.

PRODUCT LOCK
Describe the exact product appearance and operating mechanism.
List details that must remain unchanged throughout.

SCENE LOCK
Location, surface, lighting, hands, wardrobe if visible and background.

TIMELINE
For each shot:
- Intended start and end time.
- Shot size and camera position.
- One main physical action.
- Product position at the start and finish.
- Explicit transition to the next shot.
Keep the first 3 seconds faithful to the approved hook.

AUDIO
Only required physical sounds and room tone.
Final voiceover will be added in editing.

EXCLUSIONS
No generated captions, prices, CTA text, additional logos,
product redesigns, extra parts, impossible motion or unapproved claims.

Then return a separate EDITOR SHEET containing:
- Exact overlay text and timing.
- Voiceover and timing.
- CTA and timing.
- Any real footage needed to substantiate the demonstration.

Return one renderer-ready prompt and one editor sheet.
Do not include alternative concepts or commentary inside the renderer prompt.
```

## 6. Worked example: a cable organizer

**Illustrative brief:** A charcoal fabric zip organizer with internal elastic loops. The supplied product photos must establish its actual layout. No price, offer, capacity or protection claim is assumed.

**Use situation:** Someone needs a charging cable from a packed tote.

**Opening question:** Can the cable come out without emptying the bag?

### Renderer-ready prompt

```text
FORMAT
Create a 15-second vertical 9:16 ecommerce product demonstration.
Natural tabletop look, restrained handheld movement, realistic materials.

REFERENCE ROLES
Use the attached front-view product image for exterior identity.
Use the attached open-product image for the exact interior layout.
Do not infer unseen compartments or add storage features.

PRODUCT LOCK
The organizer is the exact charcoal fabric zip organizer in the references.
Preserve its proportions, fabric texture, zipper path and internal loops.
It remains the same product in every shot.
Do not add a logo or alter any existing mark.

SCENE LOCK
Pale wooden table beside a window.
One beige canvas tote, one notebook and one charging cable.
One person's hands in plain grey sleeves.
Keep the same light direction, props and hands throughout.

TIMELINE

0–3 seconds
Tight overhead view inside the open tote.
Begin mid-action: a hand pulls gently on a loose charging cable.
The cable is caught beneath the notebook.
The notebook lifts slightly with it.
End before the cable is freed.
Keep the action immediately legible. No opening camera move.

3–6 seconds
Hard cut to the same tabletop.
The tote is open beside the referenced organizer.
The hand opens the organizer using its actual zipper mechanism.
The charging cable is visibly held beneath an existing elastic loop.
Match the interior reference exactly.

6–11 seconds
Cut closer to the open organizer.
The hand slides the cable from the elastic loop in one continuous action.
Keep the organizer stationary.
Show the cable fully removed and held beside it.
Do not stretch, multiply or transform the cable or the loops.

11–15 seconds
Hard cut to a stable product view on the same table.
The open organizer sits beside the tote with the cable alongside it.
Use framing that leaves clear space above the product for an editor-added CTA.
Hold this composition through the end.

AUDIO
Soft fabric movement, a zipper sound synchronized to opening,
and quiet room tone. No generated speech or music.

EXCLUSIONS
No text, captions, price, CTA, additional logos or watermarks.
No extra compartments, changing zipper positions, floating objects,
deformed hands or product transformations.
No speed, capacity, durability or protection claims.
```

### Editor sheet

| Time | Overlay | Voiceover |
|---|---|---|
| 0–3 seconds | “Need the cable. Got the notebook.” | “The cable’s under everything.” |
| 3–6 seconds | “Give it a place.” | “Give it a place.” |
| 6–11 seconds | None | “Open, take it out, pack it back.” |
| 11–15 seconds | “Shop the cable organizer” | None |

Check the removal action with the actual product before using the sequence. Replace it with real demonstration footage if the generated action misrepresents how the organizer works.

## 7. Repair a polished but weak opening

Use this when the body works but the ad starts slowly.

```text
Repair only the first 3 seconds of this ad.

Keep unchanged:
- Product identity and verified claims.
- The body from second 3 onward.
- Offer and CTA.
- Overall duration.

Diagnose whether the opening suffers from:
- Delayed action.
- Generic language.
- Too much explanation.
- A question answered too early.
- A visual unrelated to the buying reason.
- Excessive rendering complexity.

Return 3 replacement hooks.
For each provide:
1. First frame.
2. One action across seconds 0–3.
3. Overlay of no more than 7 words, or no overlay.
4. The unanswered question.
5. The exact cut into the existing body.
6. Why the existing demonstration pays it off.

Do not add claims or escalate the problem beyond the supplied facts.
Do not rewrite the body to accommodate a disconnected hook.

CURRENT AD:
[paste script and shot table]

PRODUCT FACTS:
[paste verified brief]
```

## 8. Review the render before spending on it

Watch once muted, then once with sound.

- **First frame:** Is the relevant action already happening?
- **First three seconds:** Can someone identify the situation and explain what they want to see next?
- **Payoff:** Does the body answer that exact question?
- **Identity:** Do color, proportions, zipper, label and visible parts match the product references?
- **Physics:** Do hands, product operation and object movement make sense?
- **Claims:** Does any image, caption or spoken line imply an unsupported capability?
- **Readability:** Are captions and CTA readable in the actual placement preview?
- **Ending:** Is there one clear next step?

Repair failures at the shot level. If the product changes shape in one shot, regenerate that shot with a tighter camera and simpler action.

## 9. Test the hook while holding the body fixed

1. Export three versions with different first three seconds.
2. Keep seconds 3–15 identical, including voiceover, offer and CTA.
3. Keep audience, destination, optimization event and placements consistent.
4. Use Meta’s available A/B testing workflow when you need a controlled comparison.
5. Decide your primary outcome before launch. For a sales test, use purchase CPA or ROAS according to your economics.
6. Use three-second video plays divided by impressions as an opening diagnostic. Check outbound CTR and landing-page views to see whether attention turns into shopping intent.
7. Do not declare a winner from a few purchases or uneven delivery. If evidence is thin, record the result as inconclusive.

Record each version in this format:

```text
Creative ID:
Hook:
Opening question:
Body version:
Product references:
Renderer settings:
Spend:
Impressions:
3-second video plays:
Outbound clicks:
Landing-page views:
Purchases:
Purchase value:
Purchase CPA:
ROAS:
Observed limitation:
Next decision:
```

Treat the hook-first structure as a testable creative method. A model’s preferred opening becomes useful only when the rendered product stays accurate and the ad earns the business outcome you need.
