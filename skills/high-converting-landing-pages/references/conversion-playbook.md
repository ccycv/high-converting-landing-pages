# Conversion Landing Page Playbook

Use this playbook to decide what the page should say, show, and ask the visitor to do. It is a decision framework, not a fixed template.

## Diagnose the conversion path

Think of conversion pressure as:

`relevance x clarity x credibility x momentum / friction`

Do not calculate it as a score. Use it to find the weakest link:

- **Relevance:** Does the visitor recognize their situation and desired result?
- **Clarity:** Can they explain the offer and next step after one screen?
- **Credibility:** Is each meaningful claim supported by product or customer evidence?
- **Momentum:** Does each section create a reason to continue or act?
- **Friction:** What uncertainty, effort, risk, delay, or technical obstacle blocks action?

## Match page length to awareness and risk

- Use a shorter page when traffic is high-intent, the product is familiar, the offer is low-risk, and proof already exists elsewhere.
- Use a longer page when traffic is cold, the mechanism is novel, the price or consequence is meaningful, or objections require demonstration.
- Put pricing early when price is a primary qualifier or visitors arrive ready to compare. Put it later when the visitor must first understand a new category, believe the mechanism, or see proof.
- Page length is earned by useful evidence. Remove repeated claims that add no new proof or objection handling.

## Assemble the narrative

Select and order modules according to the visitor's questions. A common evidence-led sequence is:

| Visitor question | Useful module | Required job |
| --- | --- | --- |
| Is this for me? | Hero | Name the audience, outcome, mechanism, action, and strongest immediate proof. |
| Why should I care now? | Stakes or desired state | Make the cost of the current state or value of the outcome concrete without fearmongering. |
| Can I believe it? | Early proof strip | Show authentic output, a relevant metric, rating, customer artifact, or trusted process. |
| How does it work? | Three-step mechanism | Reduce complexity into a believable path and show the product doing it. |
| What will I get? | Outcome-led capabilities | Pair each feature with changed behavior, benefit, and visible evidence. |
| Will it work for my case? | Examples and use cases | Show varied but relevant outputs, personas, inputs, or scenarios. |
| Why this option? | Alternatives or comparison | Compare decision criteria honestly; do not build a straw-man competitor. |
| Has it worked for others? | Testimonials and results | Prefer named, permissioned, specific evidence with context and artifact proof. |
| What does it cost? | Pricing | Explain plan fit, billing, renewal, cancellation, inclusions, and risk reversal. |
| What could still stop me? | Objections and FAQ | Resolve material uncertainty; do not use FAQ as a dumping ground. |
| What should I do? | Final close | Restate the useful outcome, primary CTA, and immediate next step. |

Repeat the primary CTA after high-intent proof clusters, not after every paragraph. Each repetition should arrive when a new objection has been resolved.

## Write the hero

The first viewport should usually contain:

- A compact category or audience cue when the category is not obvious.
- A headline centered on the changed state, not the company description.
- A subheadline that explains the mechanism, audience, or constraint that makes the promise credible.
- One dominant CTA with concrete action language.
- Adjacent risk or effort microcopy such as billing cadence, setup time, guarantee, or no-card requirement, only when true.
- A real product outcome, transformation, interface, or short demonstration.
- One credible proof cue; do not crowd the hero with every trust element.

Use a split hero when the product visual needs room and the copy reads naturally left-aligned. Use a centered hero when the headline is the main spectacle and the proof video or output sits directly below it. On mobile, place the strongest comprehension aid immediately after the headline; that may be the visual before the body copy.

## Translate features into outcomes

Distinguish the terms:

- **Feature:** What the product contains or does.
- **Observable behavior:** What the visitor can now perform or see.
- **Outcome:** The valuable changed state or avoided cost.
- **Proof:** Evidence that the feature produces that behavior and outcome.

Example:

`Version history -> restore an earlier state in one click -> experiment without fear of losing work -> screen recording of a restore plus a verified user account.`

Use the feature name as a scan label only when the following line finishes the value story. Favor specific verbs, constraints, inputs, outputs, and time-to-value. Bold or color the few words that carry the outcome, mechanism, or contrast; avoid bolding whole paragraphs.

## Present the product with a proof ladder

Escalate evidence as the visitor scrolls:

1. **Hero outcome:** the finished result or transformation.
2. **Mechanism:** a short, sound-off sequence showing how the result is made.
3. **Interactive or detailed proof:** a real demo, annotated workflow, or before-and-after control.
4. **Breadth:** examples by use case, style, persona, or input.
5. **Customer evidence:** a result with context, identity or verification, and preferably the artifact produced.

Media rules:

- Keep autoplay loops short, muted, caption-independent, and visually legible without controls.
- Use a play-controlled video for a longer explanation. Supply captions or transcript, clear duration, and a meaningful poster.
- Show input, action, and output. A floating device mockup alone is not product proof.
- Avoid showing fabricated UI or outputs that the shipped product cannot reproduce.
- On mobile, replace unusable embedded tools with a focused preview and an explicit full-screen or new-page action.
- Reserve media dimensions to prevent layout shift. Compress aggressively and lazy-load below-fold media.

## Design hierarchy and spacing

Treat these as starting ranges, then tune to the brand and content:

- Desktop content width: 1120 to 1280 CSS pixels; readable text columns usually 50 to 75 characters.
- Desktop outer gutters: 24 to 40 pixels. Mobile outer gutters: 16 to 20 pixels.
- Desktop section padding: 72 to 112 pixels vertically. Mobile: 56 to 80 pixels.
- Major internal gaps: 24 to 48 pixels desktop and 16 to 24 pixels mobile.
- Card padding: commonly 24 to 40 pixels desktop and 20 to 24 pixels mobile.
- Hero H1: often 52 to 80 pixels desktop and 34 to 48 pixels mobile. Use `clamp()` and content-based line breaks; a display face may justify a different scale.
- Section heading: often 40 to 60 pixels desktop and 28 to 36 pixels mobile.
- Body: 18 to 20 pixels in prominent copy and at least 16 pixels on mobile, normally with 1.45 to 1.65 line height.

Use a consistent spacing rhythm, but preserve optical balance around large type and media. Separate sections more than elements within a section. Keep headings closer to the copy they introduce than to the preceding module. Use alignment consistently: left for reading-heavy split layouts, center for compact section introductions, and never center long paragraphs.

## Build CTA hierarchy

- Choose labels from one action family, such as `Start designing`, `Start free`, or `Get instant access`. Do not alternate among unrelated verbs unless the action truly changes.
- Make the primary button visually unmistakable and at least 44 pixels tall; 48 to 56 pixels is often appropriate.
- Align a desktop CTA with its copy column in split sections. Center it beneath centered copy. On mobile, use a full-width button when it improves tapability and commitment clarity.
- Place price, trial, guarantee, cancellation, setup, or card microcopy immediately next to the action when it resolves risk.
- Keep `Learn more`, login, sample viewing, and navigation visually subordinate to the conversion action.
- Confirm that every repeated CTA reaches the same correct destination and preserves campaign attribution.

## Choose a pricing strategy

Use one plan when the offer is intentionally simple, the audience is homogeneous, or a launch/lifetime deal needs one obvious decision. Use tiers when buyer roles, usage, collaboration, licensing, or service levels differ meaningfully.

For tiered pricing:

- Name the buyer or use case for each tier.
- Make the differences understandable without reading every row.
- Highlight a recommended plan only when its fit is defensible.
- Show billing cadence, taxes when material, renewal price, cancellation, usage limits, credit behavior, seats, license terms, and guarantee.
- Treat annual savings as arithmetic, not urgency. Explain what renews and at what price.
- Anchor against a real alternative or cost only when the comparison is supportable.

Place the guarantee near both pricing and the CTA. A guarantee reduces risk only when its duration, eligibility, and process are clear.

## Address the visitor

Write primarily in the visitor's language: their task, constraints, desired state, and objections. Use second person when natural. Replace vague adjectives with concrete results, inputs, time, scope, or proof. Avoid exaggerated certainty, invented urgency, insider jargon, and copy that attacks the visitor's competence.

## Recompose for mobile

Mobile is an editorial pass:

- Reorder the hero so the strongest proof appears before attention drops.
- Stack grids into a clear narrative, preserving the most persuasive item first.
- Shorten labels before shrinking type.
- Use one-column pricing cards or a deliberate horizontal comparison with a sticky first column and obvious scroll affordance.
- Ensure carousels expose that more content exists and remain keyboard/touch accessible.
- Keep fixed headers compact and prevent sticky CTAs, chat widgets, or proof popups from covering content.
- Test the longest real heading, price, CTA, localized string, and testimonial for overflow.
