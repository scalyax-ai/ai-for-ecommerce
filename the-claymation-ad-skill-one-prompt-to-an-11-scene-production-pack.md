# The Claymation Ad Skill: One Prompt to an 11-Scene Production Pack

**How to use this:** Save the skill block below as `.claude/skills/clay-ad/SKILL.md` in your Claude Code project.
Add your product assets, connect image, video and voice tools, then paste the launch prompt to build your ad.

## 1. Set up your project

```text
your-project/
├── .claude/
│   └── skills/
│       └── clay-ad/
│           └── SKILL.md
├── inputs/
│   ├── product.md
│   ├── product-front.png
│   ├── product-side.png
│   └── logo.png
└── output/
```

Claude Code supports project skills in `.claude/skills/<skill-name>/SKILL.md`, invoked with `/skill-name`. [Claude Code skill documentation](https://code.claude.com/docs/en/skills)

Use this production stack:

| Job | Tool | Setup |
|---|---|---|
| Script and orchestration | Claude Code | Open the project containing the skill |
| Clay characters and stills | A connected image-generation tool | Must support reference images and image editing |
| Clip animation | Runway | Connect an authorized API integration supporting image-to-video |
| Narration | ElevenLabs | Connect an authorized integration and select a licensed voice |
| Final edit | CapCut | Import the generated clips, narration and captions |

The skill coordinates connected tools. It does not give Claude Code built-in media generation. API access, credits and rendering time are separate. With no media tools connected, it produces the full script and generation prompts for manual use.

### Product input

Save this as `inputs/product.md`, replacing the bracketed fields:

```markdown
# Product brief

Product: [Exact product name]
Category: [Supplement, skincare, wellness, other]
Market and language: [Country, English or another language]
Product page: [URL]
Landing page: [URL]

Audience situation:
[Describe the shopping situation without diagnosing the viewer.]

Angle:
[One tension the story should resolve.]

Verified product facts:
- [Fact supported by the product label or documentation]
- [Fact supported by the product label or documentation]
- [Fact supported by the product label or documentation]

Approved benefit wording:
- [Exact wording approved for this product and market]

Evidence:
- [Claim] | [Source URL or local document] | [Relevant excerpt]

Ingredients:
[Exact label list. Identify any ingredients that must appear visually.]

Directions:
[Exact label directions]

Offer:
[Exact offer, conditions and expiry, or "No offer"]

CTA:
[Shop now, explore the formula, see ingredients]

Assets:
- inputs/product-front.png
- inputs/product-side.png
- inputs/logo.png

Forbidden claims:
[Claims this product must not make]

Voice:
[Language, accent, tone, pronunciation]

Generation budget:
[Maximum spend or credits]
Maximum retries:
[Number per failed asset]
```

## 2. Ready-to-save SKILL.md

Copy everything inside this block into `.claude/skills/clay-ad/SKILL.md`.

```markdown
---
name: clay-ad
description: Create an 11-scene claymation ecommerce ad from a product and angle, including script, cast, reference images, scene stills, animated clips, voiceover, captions and a CapCut edit plan. Use for narrative product ads, not live-action testimonials.
---

# Claymation Ad Production

## Outcome

Build one coherent vertical claymation story for Meta ads.

Default target:
- Exactly 11 scenes.
- Approximately 60 seconds.
- One protagonist, one obstacle and one narrative payoff.
- Full narration, not disconnected scene slogans.
- 9:16 master composition.
- Separate narration and video tracks.
- Final polish in CapCut.

Treat the user's message and inputs/product.md as the brief.
Read available product images before designing the product shot.

## 1. Check inputs and production tools

Read the product brief, label, evidence and assets.

Create output/clay-ad/ with:
- brief.md
- claims.md
- script.md
- cast.md
- storyboard.md
- prompts/
- references/
- stills/
- clips/
- audio/
- captions.srt
- timeline.csv
- capcut-edit.md
- manifest.json

Use a new version folder if an existing output would be overwritten.

Discover the available image, image-to-video, speech and file tools.
Check their actual schemas, supported models, reference-image controls,
duration options, aspect ratios and authentication status.

Never invent tool names, endpoints, parameters or completed generations.

If a required tool is unavailable:
- Finish every independent writing and planning step.
- Save complete prompts and exact manual settings.
- Identify the unavailable production stage.
- Do not substitute a still image and call it an animated clip.

Check the user's generation budget before paid jobs.
If no spending limit exists, complete the production pack and ask for one
before starting billable generation.

Keep credentials in environment variables or the integration's secret store.
Never write credentials into prompts, logs or output files.

## 2. Establish the claim boundary

Create claims.md with:
Claim | Evidence | Allowed wording | Prohibited implication

Product-label facts can support statements about contents, format and directions.
They do not automatically substantiate a health benefit.

Do not invent:
- Clinical results.
- Customers, testimonials or endorsements.
- Discounts, guarantees or scarcity.
- Mechanism claims or timelines.
- Competitor failures.
- Performance statistics.

For health, supplement and skincare products:
- Use only substantiated, approved benefit language.
- Do not diagnose the viewer or imply knowledge of their health.
- Do not promise treatment, prevention, reversal or guaranteed results.
- Evaluate visual implications as carefully as spoken claims.
- Do not show ingredients rebuilding tissue or reversing a condition unless
  that exact implication is supported and approved.
- Do not turn a naturally occurring hormone into a "toxin."
- A disclaimer does not repair a misleading claim.

When evidence is absent, build the story around verifiable product facts,
label clarity, format, routine or shopping decisions.

## 3. Write the story

Use this 11-scene structure:
1. Unexpected visual hook.
2. Establish the protagonist's problem or goal.
3. Enter the miniature world.
4. Reveal the obstacle.
5. Escalate the obstacle.
6. Show why the current approach is frustrating.
7. Introduce the decision principle.
8. Reveal the product or ingredient world.
9. Demonstrate one verified product fact.
10. Resolve the story without inventing a biological outcome.
11. Product hero and clear CTA.

Target 115 to 135 narration words as an initial draft.
Render and measure the actual narration before locking the timeline.
The finished pacing matters more than the draft word count.

Write one continuous narration, then map it to scenes.

For each scene include:
- Scene number and intended time range.
- Narrative purpose.
- Exact voiceover.
- Optional overlay, no more than six words.
- Composition and camera.
- Starting pose.
- One primary action.
- Ending pose.
- Transition.
- Still-image prompt.
- Image-to-video prompt.
- Reference assets.
- Any claim or visual implication requiring review.

Keep the opening understandable with sound off.
Reveal enough product context before the ending to make the story relevant.

## 4. Lock the clay world and cast

Create cast.md before generating scene images.

Define:
- Protagonist: silhouette, clay color, face, hair, proportions and wardrobe.
- Obstacle: shape, color, scale and narrative role.
- Supporting cast: maximum two recurring designs.
- Sets: palette, materials, lighting and recurring props.
- Product: real packaging geometry and exact asset source.

Default visual style:
Handmade modeling clay miniature, visible thumbprints, rounded sculpted
forms, tactile fabric, tiny practical props, soft studio lighting,
shallow depth of field, restrained stop-motion movement.

Choose one palette with three main colors and one accent.

Generate a reference sheet containing:
- Protagonist front, three-quarter and profile views.
- Obstacle front and three-quarter views.
- Supporting character designs.
- One environment style frame.

Use the same approved references for every relevant scene.
Do not rely on a repeated seed alone to preserve identity.

Keep product packaging out of the character reference sheet.
Use the real product photo for the final label and pack shot.

## 5. Generate 11 scene stills

Use this prompt structure, replacing every field before submission:

"Vertical 9:16 handmade claymation miniature.
STYLE: [locked material, palette and lighting].
IDENTITY: Match [attached character reference] exactly, including
[wardrobe, silhouette and face].
SET: [specific miniature location].
COMPOSITION: [shot size, camera height, subject placement].
STARTING ACTION: [pose immediately before the scene's single action].
PROPS: [specific objects and positions].
CONTINUITY: [details inherited from the previous scene].
Leave the lower quarter visually simple for captions.
No generated lettering, subtitles, logos or watermarks.
Maintain sculpted clay texture rather than realistic human skin."

Generate scene-01.png through scene-11.png.

Inspect each still before animation:
- Character identity matches.
- Correct number of limbs and props.
- No unexpected text.
- No packaging distortion.
- Clear focal point at phone size.
- No unsupported medical outcome.

Repair a failed still before spending credits on its animation.

For pack shots, composite the original product image over a generated set
where possible. Do not regenerate a readable product label.

## 6. Animate each scene

Use image-to-video with the approved still as the first-frame reference.

Choose a supported portrait output, preferably 720x1280 or higher.
Use the provider's supported duration equal to or longer than the edit slot.
For a six-second slot, generate a supported longer duration if needed,
then trim the surplus.

Motion prompt structure:

"[Subject] performs [one simple action].
[Secondary environmental movement, if needed].
Camera [locked, slow push-in or gentle lateral move].
Movement has a handmade stop-motion cadence.
The character's sculpted face, clothing and proportions remain consistent.
End with [specific pose] and a brief settled hold."

Describe motion rather than repeating the entire still prompt.
Prefer one action and one camera movement per clip.
Use non-speaking characters and separate narration.
Keep generated audio muted in the edit.

For every submitted job:
- Record provider, model, job ID, duration and status in manifest.json.
- Poll the existing job rather than submitting a duplicate.
- Download the completed file.
- Confirm it opens and contains the intended movement.
- Record its local path and actual duration.
- Respect the retry and spending limits.

Save scene-01.mp4 through scene-11.mp4.

If a clip changes the character or melts a prop, simplify the action and
regenerate only that clip. Preserve accepted assets.

## 7. Generate the voiceover

Use one licensed narrator with consistent voice and model settings.

Direction:
Warm storyteller, curious opening, measured tension, clear product reveal,
calm CTA. No shouting, announcer voice or exaggerated medical authority.

Starting ElevenLabs settings, when supported:
- Stability: 0.5.
- Similarity boost: 0.75.
- Style: 0.
- Speaker boost: enabled.
- Output: MP3, 44.1 kHz, 128 kbps.

Use the selected account's actual voice ID.
Check supported settings before submission.
Generate the full narration as one take for continuity.

Listen for:
- Brand and ingredient pronunciation.
- Missing words.
- Unwanted pauses.
- Sudden emotional changes.
- Duration.

If the narration is too long, shorten copy before increasing speech speed.
Save the final narration and its exact transcript.
Create captions from the rendered audio, then correct their timing.
Do not fabricate word timestamps from the script.

## 8. Build the edit handoff

Create timeline.csv with:
scene,start,end,clip,in_point,out_point,voiceover,overlay,sfx

Use the measured narration to finalize timings.
Keep exactly 11 scenes.
Target approximately 60 seconds, allowing natural delivery.

Create captions.srt from the final narration.
Use short phrase groups, no more than two lines.
Keep captions clear of the product and Meta placement controls.

Create capcut-edit.md with:
- Import order.
- Exact clip cuts.
- Narration placement.
- Overlay text and timing.
- SFX suggestions.
- Music direction.
- Caption styling.
- Export settings.

Use original or commercially licensed music and sound effects.
Do not invent a music license.

Default finishing targets:
- Canvas: 1080x1920.
- Frame rate: 30 fps.
- Video: H.264 MP4.
- Export bitrate: approximately 12 to 20 Mbps.
- Audio: AAC, 48 kHz.
- Narration peak below -1 dBFS.
- Combined audio starting target near -14 LUFS integrated.
- Music approximately 18 to 24 dB below narration, adjusted by ear.

These are production starting points, not platform eligibility guarantees.

## 9. Final review

Inspect the first frame, every cut, product reveal and final CTA.
Watch once muted and once with sound.

Check:
- All 11 scenes exist.
- Story logic is clear.
- Voiceover and overlays agree.
- Packaging and offer match the source.
- No extra fingers, changing faces or melting props.
- No accidental treatment or before-and-after claim.
- Captions remain readable in placement previews.
- CTA destination matches the advertised product.
- Every asset has an accurate status.

Finish with:
- Completed asset paths.
- CapCut assembly instructions.
- Any failed or unavailable stage.
- Any unresolved product claim.
- Actual recorded usage where available.

Do not claim the ad is published, approved by Meta or proven to outperform.
```

ElevenLabs supports speech generation from text with a selected voice and configurable voice settings. Confirm the settings available to your selected model. [ElevenLabs speech API](https://elevenlabs.io/docs/api-reference/text-to-speech/convert)

Runway accepts image references for image-to-video generation and supports portrait output options. Check the chosen model’s supported durations before rendering. [Runway API reference](https://docs.dev.runwayml.com/api/)

## 3. The single launch prompt

Paste this after filling in `inputs/product.md`:

```text
/clay-ad

Build the complete claymation ad using inputs/product.md and the supplied
product assets.

Angle: A confusing product category becomes a miniature adventure.
The protagonist discovers a clearer way to choose.

Create exactly 11 scenes, targeting approximately 60 seconds.
Include the full narration, cast, environment references, scene stills,
animated clips, captions and CapCut edit handoff.

Use the connected image, Runway and ElevenLabs integrations.
Use the budget and retry limits in the brief.
Execute available production stages rather than stopping at a plan.
If an integration is missing, complete the independent stages and save
paste-ready prompts with manual settings for the unavailable stage.

Maintain one consistent clay protagonist across every scene.
Use real product packaging for readable product shots.
Use only supported product claims.
Do not publish anything.
```

## 4. Complete 11-scene example

**Demonstration brief:** An unbranded hair supplement. No product efficacy evidence has been supplied. This example sells a clearer shopping decision and label inspection, without promising hair growth.

The original post’s “DHT toxin,” follicle destruction and guaranteed regrowth language should not be reused as product claims. Evidence for saw palmetto in male-pattern hair loss remains limited. [NCCIH evidence summary](https://www.nccih.nih.gov/health/saw-palmetto)

### Locked cast and world

- **Protagonist:** Adult clay man, round face, short dark hair, teal towel in the bathroom and teal sweater elsewhere. His hair remains unchanged throughout.
- **Obstacle:** Purple clay whirlwind made of blank advertising cards. Represents conflicting marketing messages.
- **Guide:** Small clay worker wearing a mustard hard hat and teal overalls.
- **Palette:** Teal, warm cream, plum and mustard.
- **Lighting:** Soft warm key light, gentle shadows, miniature studio sets.
- **Packaging:** Insert the actual advertiser’s product image. The example does not invent a brand.

Apply this prefix to every still prompt:

```text
Vertical 9:16 handmade modeling-clay miniature. Visible fingerprints,
rounded sculpted forms, teal, cream, plum and mustard palette, warm soft
studio lighting, shallow depth of field. Match the attached cast reference.
Keep important subjects centrally framed and the lower quarter simple.
No lettering, watermarks or generated product labels.
```

### Scene 1: The drain

**Edit:** 00:00 to 00:04  
**Voiceover:** “A few strands in the shower. Suddenly, every bottle has an answer.”  
**Overlay:** “So many answers.”

**Still prompt:**

```text
Medium close-up of the clay protagonist in a teal towel, shoulders visible
behind a frosted shower partition. He looks down at three loose clay hair
strands beside a cream drain. Curious expression, no exaggerated distress.
His short dark hair is intact.
```

**Motion prompt:**

```text
The protagonist tilts his head toward the drain. Three loose strands drift
slightly with a thin stream of water. Slow camera push toward the drain.
End with the drain centered.
```

### Scene 2: The bottle crowd

**Edit:** 00:04 to 00:09  
**Voiceover:** “One promises strength. Another promises miracles. The bathroom starts looking like a crowded shelf.”  
**Overlay:** “Which one makes sense?”

**Still prompt:**

```text
The same protagonist in a teal sweater stands at a miniature bathroom
counter crowded with differently shaped, unlabeled clay bottles.
He holds one bottle in each hand. Eye-level medium shot.
```

**Motion prompt:**

```text
Three bottles slide gently into the already crowded counter.
The protagonist looks from one bottle to the other.
Locked camera. End on his puzzled expression.
```

### Scene 3: Into the miniature world

**Edit:** 00:09 to 00:14  
**Voiceover:** “So our tiny shopper takes a detour, into the world behind the label.”  
**Overlay:** “Behind the label.”

**Still prompt:**

```text
A cream bottle-shaped doorway opens onto a fantastical miniature landscape.
The protagonist stands at the threshold, viewed over his shoulder.
A winding teal path leads toward distant garden beds and a workshop.
```

**Motion prompt:**

```text
The protagonist takes two small steps through the doorway.
The camera follows with a gentle forward move.
The doorway remains behind him.
```

### Scene 4: The villain arrives

**Edit:** 00:14 to 00:19  
**Voiceover:** “The villain here? Confusion. It grows every time another big promise flies past.”  
**Overlay:** “Meet confusion.”

**Still prompt:**

```text
A rounded purple clay whirlwind made of blank cream cards blocks the path.
The protagonist stands in the foreground facing it.
Playful storybook tension, friendly miniature proportions.
```

**Motion prompt:**

```text
The blank cards orbit slowly around the purple whirlwind.
The protagonist leans back slightly.
Camera remains locked. End with the whirlwind filling the center.
```

### Scene 5: The oversized promise

**Edit:** 00:19 to 00:24  
**Voiceover:** “Louder claims make a bigger spectacle. They do not make choosing any easier.”  
**Overlay:** “Louder is not clearer.”

**Still prompt:**

```text
The purple card whirlwind towers over a tiny clay information desk.
The protagonist holds a small magnifying glass.
Wide shot emphasizing the oversized obstacle rather than human appearance.
```

**Motion prompt:**

```text
The whirlwind expands slightly as one more blank card joins it.
The protagonist raises the magnifying glass.
Slow camera pullback reveals the size difference.
```

### Scene 6: The cracked landscape

**Edit:** 00:24 to 00:30  
**Voiceover:** “And a pile of half-used bottles still leaves the same question: what is actually inside?”  
**Overlay:** “Start with what is inside.”

**Still prompt:**

```text
Wide miniature landscape of cracked cream clay.
A smooth head-shaped clay sculpture sits among unlabeled bottles.
The protagonist walks beside it holding a blank ingredient card.
This is a surreal shopping landscape, not a before-and-after image.
```

**Motion prompt:**

```text
The protagonist picks up one ingredient card beside the bottles.
A faint puff of clay dust moves across the ground.
Locked camera. The sculpture remains unchanged.
```

### Scene 7: The worker’s plan

**Edit:** 00:30 to 00:35  
**Voiceover:** “The next step is smaller. Read the ingredients. Read the directions. Check the evidence.”  
**Overlay:** “Ingredients. Directions. Evidence.”

**Still prompt:**

```text
The mustard-hard-hat guide stands at a workbench holding three blank
cream cards. The protagonist watches from the other side.
A decorative clay hair-follicle model sits behind a clear display case.
```

**Motion prompt:**

```text
The guide places the three cards in a neat row.
The protagonist nods once.
Slow lateral camera move reveals the organized workbench.
```

### Scene 8: The ingredient garden

**Edit:** 00:35 to 00:41  
**Voiceover:** “Explore the formula, ingredient by ingredient, without turning a garden into a miracle.”  
**Overlay:** “Explore the formula.”

**Still prompt:**

```text
A magical miniature ingredient garden with warm glowing stepping stones.
Use only plants confirmed in the supplied ingredient list.
If no ingredients are confirmed, use abstract clay shapes in plain trays.
The guide and protagonist stand beside the first tray.
```

**Motion prompt:**

```text
The guide gestures toward the first ingredient tray.
Small decorative lights brighten along the path.
Gentle forward camera move. The ingredients remain in their trays.
```

### Scene 9: Build understanding

**Edit:** 00:41 to 00:47  
**Voiceover:** “Our little crew builds a better way to compare products, one clear detail at a time.”  
**Overlay:** “Build a clearer comparison.”

**Still prompt:**

```text
Three miniature workers assemble a cream information display around the
glass case containing the unchanged clay follicle model.
They work on the display frame, not the follicle.
The protagonist holds an empty comparison card.
```

**Motion prompt:**

```text
One worker fits a small frame piece into the information display.
Another steadies a ladder.
Locked camera. The follicle model remains completely unchanged.
```

### Scene 10: The real product

**Edit:** 00:47 to 00:54  
**Voiceover:** “Then bring the real product into view. Check its label, and decide whether it belongs in the routine.”  
**Overlay:** “Read the label.”

**Still prompt:**

```text
Warm cream clay counter with a clean central space for the supplied real
product photograph. The protagonist stands to the left.
The guide holds a small magnifying glass beside the empty product space.
Soft plum background.
```

**Motion prompt:**

```text
The protagonist gestures toward the center of the counter.
The guide raises the magnifying glass.
Gentle camera push. Keep the central product area unobstructed.
```

**Edit instruction:** Composite the actual product image into the central space. Add only verified label facts as editable text.

### Scene 11: The payoff

**Edit:** 00:54 to 01:00  
**Voiceover:** “Less noise. A clearer choice. Explore the formula and see the full product details.”  
**Overlay:** “Explore the formula.”

**Still prompt:**

```text
The same cream product pedestal in the foreground.
The protagonist and guide stand beside it, relaxed.
In the background, the purple whirlwind has become a tidy stack of blank
cards. Leave space for the real product image and an editable CTA.
```

**Motion prompt:**

```text
The protagonist places the last blank card onto the tidy stack.
The guide gives one small nod.
Slow push toward the product pedestal.
End on a settled product composition.
```

**Edit instruction:** Hold the real product image, logo and CTA through the final frame. Resolve the confusion story through organized information, with no hair transformation.

## 5. CapCut finishing recipe

1. Create a 1080 × 1920 project at 30 fps.
2. Import the narration first. Use its actual delivery to adjust the example timings.
3. Place scenes 01 through 11 in sequence. Trim generated handles and awkward motion.
4. Use mostly hard cuts. Match the centered drain in scene 1 to a round bottle cap in scene 2 for a simple visual transition.
5. Add the real packaging over scenes 10 and 11. Keep its proportions intact.
6. Generate captions from the final narration, correct every word and keep them to two lines.
7. Start captions at approximately 64 px, white with a dark outline. Check readability on a phone.
8. Keep essential copy within a conservative central area, roughly x=100 to 900 and y=250 to 1450. Check each Meta placement preview.
9. Add restrained water, clay footsteps, card flutter and wooden construction taps. Duck effects and music beneath the narrator.
10. Export H.264 MP4, 1080 × 1920, 30 fps, approximately 12 to 20 Mbps. Watch the exported file before uploading.

For health and appearance categories, review both the wording and imagery. Meta restricts ads that imply personal health attributes or use negative appearance messaging. [Meta advertising guidance](https://business.secure.facebook.com/business/m/small-business/ad-policy-guidance)

## 6. Test the format in Meta ads

Build three versions by replacing scenes 1 and 2 while keeping scenes 3 through 11 identical:

| Version | Opening visual | Opening line |
|---|---|---|
| A | Shower drain | “A few strands in the shower. Suddenly, every bottle has an answer.” |
| B | Bottles crowding a counter | “The shelf kept getting fuller. The choice kept getting harder.” |
| C | Purple whirlwind of blank cards | “Every bottle brought a promise. Then the promises became the problem.” |

Use Meta’s A/B test workflow where available. Keep audience, offer, landing page, optimization event and attribution settings consistent. For ecommerce purchases, use the Sales objective and Purchase event when supported by your measurement setup.

Compare:

- Three-second video plays divided by impressions.
- ThruPlays and completion rates at comparable video lengths.
- Outbound click-through rate.
- Landing-page views.
- Purchases and cost per purchase.

Use your account’s purchase economics to judge success. High watch time makes a story interesting; profitable purchases make it a useful ad.
