# Landing Page Launch and Experiment Validation

Use this checklist for implementation, release, or audit work. Capture actual rendered and functional evidence; source inspection alone is insufficient.

## 1. Message and evidence integrity

- Confirm the hero identifies the offer, audience or situation, useful outcome, and primary action.
- Map every material claim to a source: shipped product behavior, approved customer evidence, verified metric, documented policy, or explicit user-provided fact.
- Remove placeholder logos, invented avatars, fake ratings, unsupported savings, fabricated output, and unverified superlatives.
- Confirm price, currency, cadence, tax treatment when material, renewal, cancellation, limits, guarantee, and eligibility against the real offer.
- Check that urgency and inventory language reflect real, time-bounded conditions.

## 2. Responsive visual QA

Inspect at minimum:

- 1440 by 900 desktop.
- 1280 by 800 compact desktop or laptop.
- 768 by 1024 tablet when the layout uses multi-column transitions.
- 390 by 844 current mobile.
- 360 by 800 narrow mobile.

At each width, inspect the entire page from top to bottom and record screenshots of the hero, product proof, pricing, and final conversion state. Check:

- No horizontal overflow, clipped CTA, hidden price, truncated heading, overlapping widget, or inaccessible carousel content.
- Logical reading order after responsive reflow.
- Consistent section rhythm, card padding, alignment, and heading proximity.
- Readable line length and body type of at least 16 CSS pixels on mobile.
- Buttons and form controls at least 44 by 44 CSS pixels with sufficient separation.
- Long real content: localized strings, customer names, prices, errors, and plan details.
- Sticky navigation or CTA does not obscure anchors, modals, cookie controls, or the browser keyboard.

## 3. Functional path

- Activate every primary and secondary CTA once from representative locations.
- Verify anchors land below fixed headers and external destinations are correct.
- Complete the lead, waitlist, signup, or checkout entry path with safe test data when authorized.
- Test success, validation, server error, slow network, duplicate submission, and back-navigation behavior proportionate to risk.
- Preserve campaign parameters and confirm links do not drop required attribution.
- Do not call a visible hosted checkout or a local success page end-to-end payment proof. Verify the exact boundary actually exercised.

## 4. Media proof

- Verify poster, load, play, pause, captions, transcript, controls, full-screen behavior, and error fallback.
- Confirm autoplay media is muted and meaningful without audio.
- Confirm spoken content has accurate captions and important text is not only inside the video.
- Inspect representative timestamps, not only the first frame.
- Use authentic current product footage and output. Check that desktop and mobile crop the important action safely.
- Reserve dimensions to prevent layout shift and lazy-load non-critical media.
- Offer a mobile alternative for an embedded demo that is too complex for the viewport.

## 5. Accessibility and resilience

- Use one H1, logical heading order, landmarks, real buttons/links, form labels, status messages, and descriptive media alternatives.
- Traverse the page by keyboard. Verify visible focus, sensible order, modal focus containment, and escape behavior.
- Check text, button, focus, and state contrast.
- Respect reduced motion and avoid essential information conveyed only through animation or color.
- Check zoom at 200 percent and text-only enlargement.
- Verify the primary value proposition, action, price, and form remain usable when optional scripts, analytics, chat, or video fail.

## 6. Performance and search basics

- Stabilize the hero's media and type to avoid layout shift.
- Serve correctly sized responsive images in modern formats and compress video.
- Preload only critical assets; defer non-critical embeds and third-party scripts.
- Measure mobile Core Web Vitals on a production-like build and investigate the actual LCP element and blocking work.
- Confirm title, description, canonical, social preview, indexability, structured data when applicable, and a single descriptive H1.
- Keep important copy in accessible HTML rather than only in images or video.

## 7. Measurement plan

Define one primary conversion before launch, such as qualified lead submitted, trial started, checkout created, purchase completed, or install activated. Add diagnostic events only when they answer a question.

Common funnel events:

- Landing view with source and campaign.
- Primary CTA click with placement.
- Product demo or video start and meaningful completion.
- Pricing viewed and plan selected.
- Form started, validation failed, and form submitted.
- Checkout started and purchase completed when the system can verify them.

For every event, verify its name, trigger, properties, consent behavior, deduplication, and production destination. Never expose private customer data in analytics.

## 8. Experiment discipline

Write the experiment before declaring an optimization:

`Because [evidence], changing [one main variable] for [audience/source] should improve [primary metric] by reducing/increasing [mechanism].`

Then define:

- Primary metric and denominator.
- Guardrails such as qualified rate, refund, cancellation, support load, or page performance.
- Audience and traffic allocation.
- Minimum runtime and sample requirement appropriate to baseline volume.
- Decision rule and what happens after an inconclusive result.

Change one major idea per variant when causal interpretation matters. Do not stop only because an early result looks favorable. Segment after the primary read, not until a preferred story appears.

## 9. Completion report

Report:

1. What changed and the intended conversion mechanism.
2. Evidence used and any unsupported claims removed or still blocked.
3. Desktop and mobile rendered checks.
4. Functional path actually exercised.
5. Accessibility, media, and performance checks.
6. Analytics or experiment readiness.
7. Remaining risks, clearly separated from verified success.
