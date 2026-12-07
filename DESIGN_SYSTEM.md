> Current implementation and approval summary: [CURRENT_STATE.md](CURRENT_STATE.md). Earlier proposals and chronological notes below remain historical; later explicit user decisions take precedence.

# Design system — HearCare, Sherman

Direction approved November 10, 2026: warm editorial healthcare; everyday connection first, authentic owners early, clear testing pathway. This specification implements the approved strategy; it is not a claim that these dimensions or components were extracted from the existing website. Read PAGE_STRATEGY.md and CONTENT_DIRECTION.md before implementation.

## Approved Step 5 Hero pattern — November 10, 2026

User-selected Option A controls the Hero only. Implemented for rendered review; not locked. Preserve other section styling and mobile Call until independently approved. The header was subsequently independently approved as recorded below.

- Full-width navy/deep-navy Hero surface, with white primary copy, sky-blue headline emphasis and a substantial adjacent lifestyle photograph. A restrained offset outline frames the photograph; no background photograph behind text.
- Use the user-selected personalized/local H1 with the prominent service/location line and concise test-first explanation from CONTENT_DIRECTION.md.
- Desktop: approximately 51% content / 49% media within the existing container, a generous gap, and a white Google-proof panel overlapping the lower-left image boundary. Keep both subjects' faces inside the crop.
- Below 1,024px: one column with message, the same proof panel in normal flow, actions, address/hours, then photograph. No duplicated proof DOM. Photo is 4:3 on mobile/tablet; no fixed Hero height.
- Hero controls use the approved rounded/pill brand treatment, at least 48px high, with sky/Ink Call and a white-outline appointment action. This local pattern does not silently restyle controls elsewhere.
- Scope Hero-specific color, type, focus and responsive rules to its classes. Ensure the white proof panel's stars, values and keyboard focus remain legible on the dark surface.
- IMG-HERO-01 is a 4:5 generated source delivered as 1,122px and 960px WebP files, with explicit dimensions, responsive sizes, high fetch priority, no lazy loading, and a meaningful illustrative alt. Crop with CSS; never stretch faces.
- The generated scene is not a HearCare clinic, patient or outcome claim. Google aggregate evidence remains U1/RESEARCH §3A, separate from the illustrative image.

These approved details supersede older Hero guidance below, including the original white-first treatment and Hero button radius. They do not authorize applying the pattern to unreviewed sections.

## First-screen priorities

The visitor must identify hearing tests, hearing aids, Sherman, an understandable benefit, and contact actions without opening navigation or an accordion. Use one H1, a short supporting statement, compact practice/location details, and a clear CTA group. Do not let decorative imagery or a tall header push the service and first CTA below a typical mobile first screen. Let the hero image follow text/actions on mobile rather than shrinking everything to fit a fixed viewport.

Tone: professional, warm, respectful, and locally grounded. Avoid luxury-spa styling, dense medical dashboards, giant product catalogs, or a page composed entirely of cards.

## Color and functional usage

| Token | Value | Role |
|---|---|---|
| Brand sky | #78bbe9 | Main Call button, mobile sticky Call action, selective accents |
| Deep navy-teal | #004a69 | Major headings, footer/final CTA backgrounds, high-contrast surfaces |
| Mid blue | #1f6fa6 | Links and selected supporting emphasis; underline text links |
| White | #ffffff | Main canvas and text on verified dark surfaces |
| Ink | #2c2c2c | Body text and text/icons on sky-blue buttons |
| Light surface | #f2f8fc | Proposed low-intensity section tint; derived supporting neutral, not a supplied brand color |
| Border | #d5e2ea | Proposed decorative dividers; not sufficient alone for functional control boundaries |

Primary sky buttons use Ink, not white. Navy backgrounds use white body text with sky accents. Avoid mid-blue small text on sky/tinted backgrounds unless measured contrast passes. Target WCAG AA: 4.5:1 normal text, 3:1 large text and necessary UI graphics. Use a clearly visible control border where required; decorative borders need not act as the only boundary of an input. Validate actual combinations and hover/focus states during implementation.

## Typography

- Heading font: Montserrat, weights 600–700. Body/UI: Hind, weights 400–600. Fallbacks: Arial, sans-serif. Do not introduce a competing display face.
- Desktop H1: fluid 40–56px, line height 1.08–1.16; mobile 32–38px. Keep service and location readable with intentional wrapping, never nonbreaking text that causes overflow.
- H2: 30–38px desktop, 26–30px mobile, line height about 1.2. H3: 21–24px, line height about 1.3.
- Body: 18px minimum for main prose, line height 1.55–1.65. Supporting details may use 16px; avoid tiny credentials, legal text, or action labels.
- Buttons: 17–18px, medium/semibold. Eyebrows, if needed: 14–16px, restrained letter spacing; no full paragraphs in capitals.
- Prose width: approximately 55–70 characters; hero support narrower. Keep headings concise and descriptive. Use weight/spacing before adding more colors.
- Load only needed weights with font-display swap. Use approved official font sources or locally supplied licensed files; keep usable system fallbacks if fonts fail.

## Widths, grids, spacing, and breakpoints

- Main container: maximum 1,200px, centered; page gutters 20px mobile, 32px tablet, 40–48px desktop.
- Prose column: maximum roughly 680px. Hero text: around 560px. Do not stretch payment or FAQ answers across the full container.
- Desktop hero: approximately 55% text / 45% image with a generous gap. Owner group: portrait beside editorial text, with reviews below as a distinct subsection.
- Grid: flexible 12-column desktop arrangement when useful, two-column tablet, one-column mobile. Grid is a layout aid, not a reason to turn content into twelve cards.
- Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64, 80, 96px. Section padding typically 72–96px desktop and 44–64px mobile. Compact recognition passage uses less; proof and final invitation receive more breathing room.
- Working breakpoints: 640px and 1,024px. Below 1,024px, simplify the header if full navigation and actions collide; below 640px, single-column sections. Treat these as starting points; test actual content and zoom rather than relying only on device labels.
- No fixed section heights. Allow text enlargement, font fallback, long names, and review content to reflow.

## Components and behavior

### Header and navigation

Step 5 header direction explicitly approved in chat: integrated navy (#004a69) sticky header with the original supplied wordmark blending into its brand surface, white navigation, sky/Ink Call pill and white-outline Request Appointment pill. Preserve logo identity and original links. Align to the same 1,200px content container as the Hero; use a restrained sky-tinted bottom separator rather than a disconnected white band. Keep Care, Our Practice, FAQs and Location anchors; add subtle hover/focus underlines.

Working heights: 88px wide desktop, 80px below 1,200px, 76px below 640px, allowing content to grow where needed. Update the shared header-height offset for sticky anchors and existing sticky-content positioning. Hide full navigation below 1,200px before it crowds the logo/actions; hide header Call below 900px, preserving Hero Call and the existing mobile Call action. Below 640px, preserve full Request Appointment wording with natural two-line wrapping on the narrowest screens. Keep targets at least 44px; do not clip the logo or alter its colors. Header changes are implemented for rendered review, not locked.

Mobile: logo plus Request Appointment; do not squeeze desktop navigation into the row. Include a skip link and semantic navigation. Use the supplied logo linked to https://hearcareinc.com/. Verify its color variant and resolution before choosing the surface. Do not recolor or distort it arbitrarily; use the documented white variant only on a suitable dark surface.

### CTA hierarchy and contact data

Primary conversion is Call. Use a filled sky button with Ink text and phone icon; secondary Request Appointment uses a clear outline/navy treatment on light surfaces. Text is a distinct labelled action, not a hidden behavior of the phone button. On dark surfaces, maintain a readable outline or white secondary action.

Temporary user-approved contact: **903-206-2442**; Call → `tel:+19032062442`; Text → `sms:+19032062442`. Centralize the contact data in the eventual implementation so CSM tracking numbers can replace display and links consistently. Do not assume future call and SMS tracking destinations will be identical; verify both when supplied.

Controls: minimum 44×44px targets, preferably 48px high for major actions, 8px radius, 16–24px horizontal padding. Provide visible hover, active, and focus-visible states. Use a two-tone focus treatment where necessary against both navy and white surfaces. Icons supplement text. Avoid pulsing, bouncing, or urgency animations.

Place CTA groups in the hero, after trust, after the process, and in the final invitation. Payment has a contextual Call/Text prompt. Header and mobile sticky action stay available; do not add a large repeated button row after every paragraph.

### Hero

Follow the approved Step 5 Hero pattern above: navy split composition, generated kitchen-table scene, explicit service line and personalized/local H1. Desktop proof overlaps the photo; mobile proof precedes actions and imagery. Aggregate values are screenshot-supported 4.8/5 and 94 reviews (RESEARCH §3A/U1), not a fresh lookup. Use a fractional star fill and exact accessible aggregate label. Owner-operated/licensed microcopy supplies additional factual trust.

Show Sherman address and hours compactly near the first contact opportunity. Do not crowd the hero with eight brand logos, long credentials, symptoms, or financial disclaimers.

### Portrait and proof

Use the documented real joint owner portrait; retain both people in the crop. Pair with names and exact professional titles. Portrait should remain an identity image, not a huge background: the identified source is only 411×411px. Obtain a larger original if the intended display needs it.

Reviews have a dedicated heading within the early proof group. Display verified Google rating/count and up to six reviews desktop, three mobile, with Read all our Google reviews linking to the brief's exact destination. Recommend three strong authentic reviews for the initial layout; six is a cap, not a quota. If only three are supplied, show three at all sizes. If using six, retain the three most useful on mobile and keep the external all-reviews link accessible; avoid an autoplay carousel.

Use quotes as text when faithfully transcribed from supplied material, with clear attribution; preserve screenshots as appropriate. Allow expanded reading for long excerpts without changing meaning. Do not manufacture a Google UI, badge, reviewer photo, or star count. Pending reviews must be labelled in internal draft notes, never rendered as fake public proof.

### Process and benefit explanations

Four numbered stages in a connected editorial sequence; short text with subtle rules or icons. On desktop use columns only if each remains readable; on mobile use a vertical sequence. Clarify that recommendations and device fitting depend on suitability. No clinically decorative waveform, unexplained audiogram, or equipment illustration pretending to document the practice.

Options section uses one purposeful product visual and two or three benefit explanations. Brands are a compact text list or approved logos, not oversized trust badges. No repetitive image/text alternation simply to fill the page.

### Cards, borders, radius, and icons

Use cards selectively for genuine review units or a financial-help callout. Prefer flat editorial layouts elsewhere. Component radii: 8px controls, 12px review/callout surfaces, up to 16px photographic frames. Preserve logo/product proportions. Shadows are subtle and optional; borders and whitespace do most grouping.

Choose one simple icon family and consistent stroke weight. Use phone, message, direction, and process icons only where they clarify function or sequence. Label interactive icons; hide purely decorative SVGs from assistive technology.

### FAQ

Single-column accordion with visible questions and a clear expand affordance. Use native details/summary or equivalent button controls with correct expanded state and relationships. Keyboard operation must work. Allow more than one answer open. No answers essential to service/location recognition should be hidden here. Full-width click targets, clear focus, comfortable text size, and quiet dividers; no photos.

### Appointment popup / GHL form

- All Request Appointment buttons open the same supplied form, not competing inline and popup variants.
- Source: https://api.onspirepulse.com/widget/form/8wW1RhQrj7egDZ93IJlJ; script: https://api.onspirepulse.com/js/form_embed.js; form ID `8wW1RhQrj7egDZ93IJlJ`; original supplied iframe ID `popup-8wW1RhQrj7egDZ93IJlJ`; provider-declared height 647px, radius 8px. The original brief is the authoritative full embed, including consent attributes.
- Preserve destination, field behavior, consent attributes, and provider semantics. Assess the supplied POPUP/alwaysShow behavior before altering it. Use supported provider click-trigger behavior where available; make only technically necessary integration changes and explain them. Do not nest a provider popup inside another modal unnecessarily or disable consent to make the form render.
- No page-load auto-open. User click initiates the popup. Keep the supplied iframe hidden until activated using the chosen supported integration.
- Suggested modal maximum width 640–720px; viewport margins 16–24px; maximum height around 90dvh with internal scroll and visible close control. Adapt to keyboard and embedded content height; never crop the submit action behind fixed overlays.
- Heading Request an Appointment; brief text distinguishing request from confirmation. Do not promise response time. Include phone fallback for rendering/network failure.
- Accessible dialog name, initial focus in the dialog shell, trapped focus while open, Escape and close control, background inertness, body-scroll management, and focus return to the triggering button. If provider-managed, verify equivalent behavior rather than assuming it.
- Cross-origin iframe content cannot be restyled arbitrarily; do not promise host-level control of its fields or read its clinical content. Observe supported readiness/success signals, not simulated success states.
- Verify display, scrolling, close/reopen, and keyboard behavior without sending a real enquiry. Any actual submission requires separate authorization.

### Map, location, footer

Use the brief's exact Google map embed for the Sherman place, with a meaningful iframe title and responsive width. Suggested map height: 360px desktop, 280px mobile; lazy-load below the fold. Keep address/hours readable independently of the iframe. Place Get Directions with direction icon below the map and use the documented Sherman directions destination, not a generic search.

Location: 1800 N. Travis St, Suite D, Sherman, TX 75092. Hours: Monday–Thursday 9am–5pm; Friday by appointment only. No parking/accessibility claims without evidence.

Final invitation follows practical location details in a deep navy band, with sky Call button and a legible Request Appointment alternative. Footer stays quieter and includes Privacy Policy, Visit Our Website, local details, and copyright per CONTENT_DIRECTION.md. No second practice's number or address to dilute Sherman relevance.

### Mobile sticky Call action

Bottom Call button with phone icon, sky #78bbe9 background, Ink #2c2c2c text, `tel:+19032062442`. Account for `env(safe-area-inset-bottom)` and reserve enough page-bottom padding so footer links and content remain accessible. Layer below the modal; hide or deactivate it while the dialog is open. Prevent collisions with cookie/consent controls and the software keyboard. Mobile header retains Request Appointment; no competing sticky bars.

## Visual storytelling system

| Section | Visual job / image role | Rhythm and density |
|---|---|---|
| Hero | Lifestyle conversation shows why care matters; text gives service/location; trust badge only with evidence | First visual peak; one dominant image, concise message |
| Everyday difficulty | No image; short observations connect the promise to recognizable life | Brief, quiet transition; compact text |
| Owners and reviews | Real portrait establishes identity; authentic reviews add patient evidence | Second visual anchor; generous spacing, portrait then distinct proof subsection |
| What happens next | Numbered sequence explains the service; no decorative equipment scene | Calm informational stretch; moderate density, clear progression |
| Options | Authorized product image explains choice; benefit copy connects it to daily use | Selective detail and asymmetry; avoid catalog density |
| Payment | No image; financial-help message supplies reassurance | Quiet text-led relief on light tint or white |
| FAQ | No image; clear questions encourage private exploration | Compact progressive disclosure, easy scanning |
| Location and final invitation | Map establishes locality; strong CTA surface signals action | Practical details, then final contrast peak |
| Popup/footer | No image; clear request and policy access | Focused action, then a quiet ending |

Use whitespace, a subtle divider, or a change in composition for transitions before reaching for a new background color. White is the default canvas; light tint gives selected informational relief; deep navy anchors the approved Hero and final invitation/footer rather than every other section. Headings should carry a coherent story even if images do not load.

On mobile preserve the same persuasion order: service/action first, short recognition, real owners/proof, process, options, payment, FAQ, local action. Do not move all authentic proof beneath long explanations. Stack review and process units legibly, reduce decorative spacing before reducing font size, and preserve complete faces and product shapes in alternate crops.

## Image sourcing and treatment

- Real owners: documented image URL in RESEARCH.md section 9. Verify resolution, ownership/approved use, and actual appearance before implementation. Do not upscale aggressively or portray them as different people through generation.
- Clinic/GBP images: not supplied. Use only verified actual practice/location imagery once available; a future exterior photo belongs near location, a genuine testing image may support the process. Do not imply that stock or generated interiors document the Sherman clinic.
- Lifestyle: one warm, bright, credible adult conversation scene in the hero. Portray agency and engagement rather than frailty or isolation. An approved image may be stock, but do not imply the people are patients or that the scene demonstrates an outcome. Existing website availability alone does not establish a reusable stock license.
- AI imagery: not required. If used later with approval/appropriate rights, restrict it to clearly illustrative lifestyle context; no fabricated owners, patients, testimonials, equipment evidence, clinic exteriors, or clinical before/after proof. An AI image is never a source for a factual claim.
- Product: authorized actual model imagery, supplied manufacturer/source names kept accurate. No manufacturer banner with embedded competing text or contact details. Do not invent specific models/features from a generated device image.
- Logo: supplied filesafe.space PNG; documented white site variant for a dark footer where appropriate. Verify URLs and variants; do not assume staging paths work.
- Crops: hero about 4:3 or 5:4 desktop, responsive crop on mobile retaining the conversation; portrait 1:1; product image contained with whitespace. Existing 2560×400 hero banners and 300px thumbnails are not automatic substitutes for a tall high-resolution hero.
- Use image elements with meaningful alt text for informative assets, empty alt for decorative imagery, explicit dimensions to limit layout shift, responsive sizes, and efficient formats. Prioritize the hero; lazy-load below-fold assets. Do not embed essential words in images.

## Accessibility, motion, and validation

Use semantic landmarks, one H1, logical headings, visible keyboard focus, descriptive links, and labelled controls. Test 200% text zoom, narrow 320px layout, and representative 375/390px, 768px, 1,024px, and 1,440px viewports. Verify no horizontal scroll or inaccessible fixed overlays. Respect reduced-motion; any transitions should be brief and nonessential. No scroll hijacking, parallax, mandatory entrance animations, or autoplay media.

During Step 4/5, inspect actual rendering rather than relying on code or open ports. Verify contact links against the temporary number; confirm all appointment triggers, iframe behavior, Escape/focus return, FAQ keyboard access, real image resolution, Google/map links, contrast, and missing asset treatment. Do not interpret rendering as successful lead delivery or improved conversion performance. Public completion depends on verified review material, asset suitability, integration checks, and explicit publication authorization.

## Approved hierarchy and button refinement

The user requested improved visual hierarchy, removal of the break after “Personalized,” and button alignment fixes. Keep “Personalized Hearing” together, allow the remaining headline to wrap responsively, and make the local phrase smaller/lighter than the primary message. Place the existing conversation benefit before the longer test-first explanation, preserving all approved wording. Use equal-width/equal-height Hero action columns on desktop, a single column on mobile, and consistent centered icon/label groups in Hero/header buttons. These refinements remain pending rendered approval; no section is locked. Preserve all destinations and integration hooks.

## Subsequent headline correction

User requested uniform color and font size throughout the entire headline and TX after Sherman. The current H1 is “Personalized Hearing Care, Right Here in Sherman, TX.” Both lines inherit the same white color, responsive font size and weight; the earlier smaller/lighter location treatment is superseded. Keep Sherman and TX together when wrapping. Other layout, copy and actions remain unchanged. Pending rendered approval.

## Hero visual refinement

The user clarified that the current Hero should be made more beautiful. Apply visual styling only: restrained navy tonal depth, a fine-bordered service capsule, an accent rule beside the existing benefit, a larger sculpted photo corner with subtle offset frame/shadow, gentle CTA depth, and a contained translucent location/hours panel. Preserve every word, heading color/font size/weight, GHL-hosted image URL, proof placement, links and integration scripts. Mobile simplifies these treatments without additional imagery. Pending rendered approval; no other section is changed or locked.

## Approved restrained refinement

User authorized simplification and specifically requested no forced mobile break after “Care,”. On mobile, headline spans are inline with natural wrapping; headline wording, uniform white color, weight and responsive size remain unchanged. Remove the service capsule, benefit rule, trust dot and offset photo outline; retain the useful location panel and review proof. Tighten mobile spacing without reducing body text size or deleting content. Use a softer photo frame and centered mobile crop at 50% / 55%. Pending rendered approval; no section is locked.

## User-requested return to previous visual design

The user preferred the prior design and requested its restoration, plus a smaller mobile headline. Restore the visual implementation from b132802 (service capsule, benefit rule, trust dot, framed photograph and location panel). Supersede the subsequent restrained-refinement direction. Preserve the original uniform white headline, wording including Sherman, TX, hosted GHL image and all actions. Only mobile headline sizing differs from that prior design: clamp(1.375rem, 7.2vw, 2.125rem), approximately 28px at 390px versus the prior 32px. Desktop sizing remains unchanged. Still awaiting rendered approval.

Latest user correction: remove the forced mobile break after “Care,” by rendering H1 segments inline below 640px. Preserve the restored visual design, smaller mobile font size, desktop headline, all wording and integrations. Natural line wrapping remains responsive.

## Compact Google proof approved by reference

User requested the supplied screenshot badge style: inline Google icon, white 4.8 rating, gold fractional stars, and 90+ Google reviews, placed below Hero contact actions on desktop/mobile. Remove the floating white badge card, preserving the existing Google destination, accessible aggregate label and screenshot provenance. No other business details from the reference are adopted. Prior photo-overlay/proof-before-actions guidance is superseded. Pending rendered approval.

## Approved everyday-difficulty rebuild — implementation for review

The user approved the asymmetric editorial recommendation with headline 4: “Recognize any of these listening difficulties?” Current placement remains immediately after the locked Hero and before owners/patient proof. Visitor question: “Do these everyday experiences sound familiar?” The left column contains the chosen headline, brief introduction and family acknowledgement; the right column contains three purposeful icon-led rows (missing words, conversations in noise, TV volume). A full-width, restrained reassurance band states that these experiences do not automatically establish hearing loss or hearing-aid need, preserves the value of identifying unnoticed changes, and keeps the #care visit-explanation link. It is not a diagnostic checklist or a new primary conversion.

Mobile stacks introduction/family context, observations, then reassurance/link. Retain comfortable prose size and simplify spacing; no photo, AI generation, separate sales CTA, generic card grid, or section reorder. The remaining mobile closing area was inspected in an actual local current-state rendering before edits, using the code and the user's screenshots together. Hero/header markup, Hero styling, contact configuration and integration scripts remain unchanged. This section is implemented for rendered review, NOT LOCKED; final approval is still required. Owners/reviews and other remaining sections have not been individually assessed or changed.

## Space-utilization refinement requested by user

The user requested better use of the available section width. Supersede the asymmetric split with a full-width heading/introduction and one continuous white surface containing three aligned editorial columns on desktop. This is a shared panel with separators, not separate repeated cards. Consolidate family acknowledgement, diagnostic reassurance and visit link in the compact closing area. On mobile, stack the icon-led examples within the shared panel, followed by closing context. Preserve all section wording, existing service link, locked Hero, header and integrations; no section reorder or removal. Implementation remains pending rendered approval.

Latest user correction: normalize the section’s closing family acknowledgement, reassurance and visit link to 18px (1.125rem), matching the main body copy. Preserve wording, emphasis and layout; supersede the smaller 16/17px closing sizes. No Hero change.

## Approved owners and Google proof rebuild — Layout A

User selected “Layout A + Headline 1 on both as recommended.” Retain **Meet the people behind HearCare** and **What patients say on Google**. Owner introduction now precedes the portrait on all viewports. Preserve the real joint portrait at a modest 300px desktop / 280px mobile display, shared visible exact licensed status, both full names and Jill's B.S. Each owner has a native keyboard-operable View qualifications disclosure retaining the complete original education/licensing/coursework facts. This consolidates repetition without concealing the essential licensed credential or implying audiologist/doctor status, years of experience, appointment staffing or guaranteed outcomes.

Use a distinct softly tinted reviews area with Google icon, screenshot-supported 4.8 aggregate and user-approved 90+ display, gold fractional stars, and three full verbatim reviews: Karyn Feltner, garey gaston and Sandra Walker. The other transcriptions remain preserved in RESEARCH.md. The dedicated Google heading, all-reviews link, listing qualifier and individual-experience disclaimer remain. This approved selection supersedes the prior six-card desktop implementation. Closing contact invitation puts Call first and Request Appointment second, preserving existing destinations/data hooks and form integration.

Current section is implemented for rendered review, NOT LOCKED. The locked Hero and recognition section, header and all other sections are unchanged. Owner image URL is unchanged; the environment could not load that external image, so final actual-photo appearance must be reviewed in GHL. No new stock/AI image or generated provider likeness is authorized or used. No page-order change or new section is introduced.

## User-requested mobile optimization

Optimize the current owners/reviews group below 640px only. Use a compact authentic portrait beside visible licensing context from 380–639px, then full-width owner disclosures and values; below 380px, stack a smaller 160px portrait and full-width credentials. Hide only the duplicate photo caption on mobile, retaining both full names and authentic image alt. Reduce spacing, retain 18px principal prose/full quotations, use comfortable disclosure targets and full-width aligned contact actions. Desktop layout, all page markup/wording/quotes/links and both locked sections are unchanged. Real GHL portrait fetch remains blocked locally and is not substituted with another image. Final GHL photo/rendering review remains required; section is not locked.

## Mobile portrait layout correction

The user rejected the compact portrait-and-licensing row shown in the GHL screenshot. Replace it below 640px with a centered 220px authentic portrait (200px below 380px), followed by full-width licensing text and vertically stacked owner profiles. Use full-width outlined native qualification controls with a clear right-aligned chevron and at least 48px height. Preserve all wording, review quotations, source image, desktop styling and locked sections. This supersedes the prior side-by-side mobile optimization. Awaiting rendered approval.

User-requested mobile centering: center the owner heading/introduction, shared license, names, qualification controls and values below 640px. Portrait remains centered. Keep expanded qualification prose and review quotations readable; main review content remains left-aligned. Desktop and locked sections unchanged.

## Approved process rebuild — Layout A, headline 4

User selected “Layout A with headline 4.” Current process H2: **Know what to expect before your visit**. Replace the connected four-column timeline with two editorial phases: **At your hearing test** (test and explained results) and **If hearing aids are appropriate** (suitable options and fitting/education/support if the visitor proceeds). Retain four numbered stages but no connector suggesting automatic device purchase or same-visit fitting. Integrate practical benefits into the descriptions rather than repeating outcome bars. Keep the quiet/confidential setting, tones/speech, recorded responses, audiogram explanation, needs/lifestyle/budget fit, custom impressions when needed, device-care/conditional charging/connectivity instruction, and follow-up adjustments.

Keep the source-backed point that some hearing-loss causes may need medical treatment. Preserve the full original test-type disclosure and its not-every-visit qualification; make its expanded text readable and keyboard accessible. A compact navy contact band keeps Call primary, Request Appointment secondary and a separate Text action, with existing values, hooks and destinations. Main prose/disclosure copy is 18px; mobile descriptions use full width under each numbered heading. White section canvas provides a quieter transition after the preceding tinted Google-proof area. No photograph or new image slot is added.

The supplied desktop/mobile screenshots and current code were assessed before edits. Current section is implemented for review, NOT LOCKED. All three approved sections, header, other sections, shared disclosure styles and integration scripts remain byte-identical outside the process scope. No page-order change, unsupported medical/pricing/availability claim or new promotion. IMAGE_PROMPTS.md remains unchanged because no image role or asset was changed.


## Process visual refinement after GHL screenshot

User requested a better design of the current unlocked process section. Preserve Layout A, headline 4 and all copy/integrations. Strengthen phase hierarchy with a navy first-phase header and pale-blue conditional header, white equal-height panels, outlined step numbers and internal dividers. Use a restrained heading accent and a medical-note rule. Replace the heavy navy contact block with a lighter surface and align Call, Appointment and Text on one desktop row; stack at mobile widths. Keep 18px body text and full-width mobile descriptions. All previously locked sections remain unchanged. Pending rendered approval.


## Options rebuild — Layout A, headline 1

User approved Layout A and “Hearing aids chosen around your life.” Use an image-led introduction with heading/copy left and product visual right; three balanced benefits below cover appropriate discreet styles, personalized fit/settings, and compatible phone features. A compact eight-manufacturer list and original expandable style guide finish the section. Mobile reading order: headline, introduction, image, full-width stacked benefits, brands and style guide. Main text and qualifications remain 18px. A tinted canvas changes rhythm after the white process section; no extra large CTA is needed. Preserve suitability/compatibility qualifications and avoid promises of universal invisibility or outcomes. All other sections are unchanged. Process approval has not been explicitly recorded; preserve its latest implementation. Options implemented for review, not locked.

Imagery: authentic in-hand photo remains preferred but is not available. Use the research-recorded clinic-hosted Widex SmartRIC image at its native 232×253 dimensions as a labelled model example, not as a universal device or feature promise. Local network fetch is blocked, so actual image loading/appearance needs GHL review. No generated device or stock source with unverified licensing is used.


## Options revision after updated GHL screenshots

User requested stronger design and content. Keep the approved headline and conditional hearing-aid premise. Replace the low-contrast image-led opening with a compact navy introduction, white headline, and a modest labelled product frame sized to the existing asset. White canvas and three editorial benefit columns focus on appearance, comfort and connection; mobile stacks them with simple dividers. Shorten repeated prose and integrate compatibility/suitability qualifications. Keep the original style guide and all eight brands, now shown as plain text in a supporting strip rather than button-like chips. Main prose stays 18px. No CTA, other section or integration changes. Existing product URL remains; its actual appearance is supported by the user’s new GHL screenshots, while remote retrieval is blocked locally. No generated product imagery. Awaiting rendered review, not locked.


## User-requested border refinement

Use one consistent #b8cfdd border treatment for the product frame, shared three-benefit enclosure, manufacturer panel and style disclosure. Desktop benefit columns have matching internal vertical dividers; mobile stacks within the same rounded enclosure with horizontal separators and no stray left borders or double edges. Open style guide gains a clear separator below its summary and padded body. Navy intro has a subtle tonal outline. Copy, typography, other sections and integrations remain unchanged. Awaiting rendered review.


User requested restoring pill-shaped circular borders around all eight manufacturer names. Restore white-filled rounded outlines with consistent 8px gaps, preserving the existing panel, text sizes and section layout.


User requested a more noticeable hearing-aid style disclosure. Rename the summary “Compare hearing aid styles,” add explanatory copy and an explicit expand instruction, use a pale-blue surface with a stronger 2px outline and a navy circular chevron. Retain native keyboard-accessible details, all expanded style content, responsive layout and existing type sizes elsewhere. No other section or integration changes.


## Options final approval

User: “Looks good, i approve this and lets move to next section.” Hearing-aid options in b2d329e is APPROVED / LOCKED, including navy introduction, labelled authentic product image, bordered benefits, pill manufacturer names and prominent style-guide disclosure. Do not modify without user authorization. Next proposed section is payment and insurance help: it follows suitable device choices by addressing cost, benefits and payment questions. Request its current desktop/mobile screenshots and wait before individual review or editing. This approval records options only; no inferred final approval or lock of the preceding process section is added.


## Approved payment rebuild — Layout A, headline 1

User approved the recommendation with “Yes please.” H2: “Understand your benefits and payment options.” Desktop places heading/introduction/contact left and a prominent insurer-help panel plus compact payment-method rows right; full-width Good Faith Estimate note below. Mobile order: introduction, insurance assistance, CareCredit and credit-card/financing choices, estimate note, then Call/Text contact actions. Use a calm blue surface, bordered white panels, consistent rounded borders/buttons and full-width 18px descriptions. Insurance coverage varies by plan; no implication of test coverage, guaranteed benefits, pricing or credit approval. Preserve all original payment topics and contact destinations/hooks. No photo is needed. Other sections and integrations remain unchanged. Implemented for rendered review, not locked.


## Payment final approval

User: “Looks good, next move to the next one, i approve this section.” Payment section in 035c4e7 is APPROVED / LOCKED, including insurance assistance, payment methods, estimate note and responsive contact actions. Preserve without further user authorization. Next proposed section is the existing FAQ: resolve remaining practical objections before location and final contact. Request its complete current desktop/mobile screenshots, including at least one expanded answer, and wait before individual review or editing. No HTML/CSS changes accompany this approval record.


## Approved FAQ rebuild — Layout A, headline 1

User approved Layout A + “Questions before your visit?” after desktop/mobile and expanded-answer screenshot review. Desktop: short introduction left, wider bordered accordion right. Mobile: introduction then full-width question/answer panels. Keep all seven topics; distinguish signs that suggest testing from whether a test implies hearing aids. Tighten answers while retaining suitability, medical-treatment, coverage, connectivity, support/lifespan and accurate credentials/staffing limitations. Rounded borders, circular chevrons, pale-blue open headers and padded white answers; preserve native keyboard-operable details and visible inset focus. Main prose remains 18px. All items initially closed; allow independent expansion without custom scripts. No image or additional CTA needed. Other sections and integrations unchanged. Implemented for rendered review, NOT LOCKED.


## User-requested scroll-following left column

User requested that the FAQ left column slide downward with scroll like parallax. Use native CSS sticky positioning at widths >=768px and viewport heights >=600px, offset below the fixed header by 32px and constrained to the FAQ grid. The intro follows the questions and stops at the section boundary, without custom scroll listeners or moving accordion controls. Keep static positioning on mobile, short viewports and reduced-motion preferences. No wording, typography, other section or integration changes. Awaiting rendered review.


## FAQ final approval

User: “Looks good, I approve this section, let's move to next section.” FAQ implementation in b1017ee is APPROVED / LOCKED, including all eight topics, source-backed preparation answer, bordered native disclosures, responsive answer spacing and desktop scroll-following introduction with reduced-motion/static-mobile behavior. Preserve without further user authorization. Next proposed section: the existing Sherman location/map section, to turn answered concerns into practical visit planning before the final contact invitation. Request current desktop/mobile screenshots including map, address, hours and directions, and wait before individual review or editing. No HTML/CSS changes accompany this approval record.


## Approved location rebuild — Layout A, headline 2

User selected Layout A + “Find us in Sherman, TX.” Contain details and original map in one bordered, rounded white panel on the soft blue section background. Desktop aligns details left and map right; separated address/hours and rounded Call/Text actions improve scanning. Full-width Get Directions sits beneath the map. Mobile stacks details before a shorter 280px map and directions action. Preserve exact address, Mon–Thu 9–5 / Friday by appointment, phone hooks/destinations and full original map iframe/directions URL. Main details remain 18px. Do not add unverified parking, accessibility or travel-time claims. No new imagery needed; all other sections/integrations unchanged. Implemented for rendered review, NOT LOCKED.


## User-supplied OAP map replacement

User explicitly supplied a MapLibre GL v4 / OAP map to replace the Google iframe. This supersedes the original embed-preservation requirement for this map only. Insert supplied dependency URLs, proxy, center [-96.6151310,33.6542696], zoom 13, cooperative gestures, red marker, labelled popup, bottom-right navigation and OapMaps.initTracking. Scope card/popup CSS to the location map, preserve the bordered location panel and existing full-width directions action, and add the supplied map-card directions link. Mobile height is now 350px as supplied. Initialization handles normal DOM loading and already-ready documents, guards duplicate initialization, and resizes to layout changes. Keep directions usable with an explicit message if map initialization fails. No change to phone/form hooks, other sections or original appointment script. Local CDN access is blocked; distinguish real failure/layout checks from stubbed integration checks and require actual map/tracking review in GHL. Awaiting rendered review, not locked.


## User-requested larger map

Increase the desktop map minimum height to 520px, tablet minimum to 460px, and mobile height to 450px. Allocate a larger desktop map share (4fr details / 7fr map) and reduce map-column padding to 16px on desktop/tablet. Preserve mobile full-width map, marker coordinates, zoom, OAP tracking, map card including Open in Maps, all links and all other page content. Existing ResizeObserver continues to resize MapLibre with its container. Source-scope checks confirm only location CSS changed; index and complete HTML artifact match before publication. The execution environment failed startup, so no new browser rendering or live map test was possible for this sizing revision; GHL screenshot review remains required. Location section is not locked.


## Sherman location final approval

User: “looks good, lets move to the next section, I approve this section.” Location implementation as of 7d363a12eb3b9c2177a639ade734d3195287b46c is APPROVED / LOCKED, including the bordered details/map panel, supplied OAP/MapLibre integration, enlarged responsive map, Open in Maps card link and dark-blue Get Directions button. Preserve without further user authorization. Next proposed section: existing final contact invitation, to connect the completed visit-planning information to Call, Text and Request Appointment. Request current desktop/mobile screenshots showing the complete invitation and actions, and wait before individual review or editing. No HTML/CSS changes accompany this approval record.


## Approved final invitation rebuild — Layout A, headline 1

User approved Layout A + Headline 1 after desktop/mobile screenshot review. Retain “Take the first step toward clearer conversations.” Supporting copy: “Start with a hearing test and a clear explanation of your results. Contact our Sherman team to ask a question or request an appointment.” Use a compact centered navy closing band, equal rounded Call/Request Appointment buttons, distinct Text action beneath, and a subtle separator above the existing footer. Desktop padding 56px, mobile 44px; main prose 18px; full-width stacked buttons on mobile. Preserve all contact destinations/hooks and the shared appointment dialog. No new image, unsupported availability/purchase promise or repeated review badge is needed. Locked location/FAQ/payment/options and all other sections remain unchanged. Implemented for rendered review, NOT LOCKED.


## Final invitation approval

User: “I approve this section, lets move to next.” Final invitation in af13f94 is APPROVED / LOCKED, including the retained headline, revised supporting copy, compact navy band, rounded contact buttons and footer separator. Preserve without further user authorization. Next proposed section is the existing footer: complete the visible page with practice details, website access and policy links. Request its current complete desktop/mobile screenshots and wait before individual review or editing. The shared appointment dialog remains a separate later review checkpoint. No HTML/CSS changes accompany this approval record.


## Approved footer rebuild — Layout A and current year

User approved Layout A and explicitly requested replacing the year token with the current year. Render copyright as “© 2026 HearCare, Inc. and Associates. All rights reserved.” without unresolved GHL tokens or additional year JavaScript. Use a compact darker-navy footer: practice identity, Sherman details and useful links in three desktop columns; stacked identity/office and wrapping utility links on mobile. Remove the white logo frame while preserving the original source and image proportions. Retain exact address, hours, Call/Text hooks and website/privacy destinations. Use comfortable footer type/targets, a restrained bottom divider, and no extra promotional CTA. The approved final invitation and all other sections/integrations are unchanged. Implemented for rendered review, NOT LOCKED.


## Automatic copyright year

User clarified that the footer year should change automatically. Wrap the 2026 fallback in a dedicated data-copyright-year span and update its text with the browser’s current calendar year on page load. This supersedes the previous static-year instruction. No GHL merge token is required, and no other wording, styling or integration changes.


User-requested logo-background match: change only the footer background from deep navy to brand navy (#004a69), matching the logo background visible in the supplied GHL screenshot. Preserve the existing final-invitation separator, footer layout, text, links and automatic year.


User requested restoring the darker footer background. Restore deep navy (#003a53) while retaining the supplied transparent footer logo, automatic copyright year, current layout and all links. This supersedes the earlier logo-background color match.


## User-requested section navigation update

Replace generic Care/Our Practice labels and provide six meaningful header anchors in page order: Our Team → #practice; Your Visit → #care; Hearing Aids → #options; Payment → #payment; FAQs → #faq; Location → #location. Reuse existing section IDs and shared smooth-scroll/header offset, without modifying locked section content. Adjust only desktop header column allocation and nav gaps to fit the expanded link list. Preserve existing responsive collapse thresholds, logo source/home destination, contact values/hooks and appointment integration. No new page sections or unrelated links are added. Awaiting rendered review.


User requested removing the footer logo. Remove only its linked image, retain the practice/service description, office details, utility links and automatic year, and reset the description’s top margin so no logo gap remains. The header logo and all other images remain unchanged.


Authorized audit performance update: register existing contact/dialog handlers before third-party dependencies; defer the existing form embed loader; lazy-load unchanged OAP/MapLibre dependency URLs and stylesheet near the map with IntersectionObserver. Preserve marker/proxy/zoom/tracking, fallback directions and responsive map dimensions. Do not add speculative analytics events or an unrequested mobile menu.


## User-authorized refined hero hierarchy

User approved the refined split-hero recommendation with “okay make the changes.” Preserve H1 wording, original size/color/weight and mobile natural wrapping; retain every text statement and image URL. Quiet the eyebrow, reduce competing callout styling, group Google proof with the owner credential beneath aligned CTAs, and simplify address/hours without a tinted panel. Refine photo proportions/crop and corner treatment; preserve both faces. Explicit white-outline default and navy-on-white hover/focus fix the faded appointment button; add matching label wrapper. Desktop padding 52/56px and mobile 30/36px. No other section, header, integration, phone or review value changed. This user-authorized revision reopens only hero presentation; awaiting rendered approval.


User requested additional breathing space after the latest desktop screenshot. Increase only hero spacing: section padding, service-label-to-headline gap, benefit/body gaps, CTA spacing, trust divider spacing, credential separation and location-line spacing, with moderated mobile increases. Preserve font sizes, all wording, images, headline wrapping rules, button colors and other sections. Awaiting rendered review.


## User-authorized visible owner qualifications

User requested removing View qualifications dropdowns and filling the empty profile area so both providers can be understood immediately. Replace the two owner disclosures with permanently visible full source-backed backgrounds and individual Owner / Licensed Fitter and Dispenser of Hearing Instruments role lines. Do not call them audiologists or doctors; their documented credentials establish licensed hearing-instrument specialists. Remove the redundant shared license line and its empty mobile grid slot. Use two bordered profiles beside the authentic portrait on desktop; stack on mobile with the previously requested centering. Preserve all original biography facts, owner names, image, values and the entire Google-review group. Other sections and integrations unchanged. Awaiting rendered review of this revision.


User requested white hero icons. Set hero .hc-icon color to white, including phone, calendar, SMS, address and clock icons. Google brand paths and review stars retain their original colors. No icon or styling outside the hero changed.


User requested an “Explore this page” dropdown matching the reference. Add native details navigation beneath the existing header row below 1200px, using the same six desktop destinations. Show a full-width summary/chevron and a compact two-column overlay menu. Close on selection, Escape, outside click or desktop resize; transfer keyboard focus to the destination heading. Measure the real sticky-header height for anchor offsets and FAQ sticky-intro clearance; preserve desktop nav, other section designs and contact integrations. Awaiting rendered review.


## User-requested product image and frame update

Replace the previous clinic-hosted SmartRIC URL with the user-supplied https://files.leadconnectorhq.com/file/6af44925fbdd54a827b67c4f/widexsmartric.jpg. Keep the device uncropped and avoid enlarging beyond the prior native dimensions. Replace the tall white image-and-caption card with a separate rounded image stage, balanced padding and a restrained shadow; move the caption onto the navy background with a white product name and lighter supporting line. Preserve all other options copy, layout, providers, links and sections. Awaiting rendered review.


User requested less whitespace between the SmartRIC image and its frame. The frame now hugs the unchanged, uncropped image with 8px padding, automatic width, centered alignment and no minimum height at any breakpoint. Preserve the separate caption, image URL and all other content. Awaiting rendered review.


User refinement: reduce SmartRIC image-frame padding from 8px to 2px on all screen sizes. No other styling or content changes.


User requested more mobile headline line spacing. Increase hero H1 line-height from 1.13 to 1.25 below 640px; preserve wording, font size and desktop typography.


User requested a more visible “Which tests might be included?” disclosure. Add a pale-blue surface, stronger 2px blue border, larger title, explicit expansion hint and white chevron inside a navy circle. Preserve the native details behavior, original question and all existing test descriptions/qualifications. Style only this process disclosure; retain all other sections and integrations. Awaiting rendered review.


User requested reduced vertical padding on mobile Explore this page and sticky Call. Below 640px: summary uses 4px vertical padding with a 44px minimum tap target; dropdown panel uses 8px top/bottom padding. Sticky Call uses 2px top/bottom padding and a 44px tap target (48px total plus safe-area inset); body bottom clearance matches. Preserve tablet/desktop styles, safe-area support, contact links and measured header offsets.


User requested subtitles for the owner portrait. Show a clear caption on desktop and mobile identifying Kenneth (left) and Jill (right), full names, Jill’s B.S., and their verified roles as owners / Licensed Fitters and Dispensers of Hearing Instruments. Remove the former mobile caption hiding. Do not label them audiologists or doctors; preserve all biographies and portrait source. Awaiting rendered review.


Owner photo caption refinement: replace left/right labels with an ampersand between the full names. Keep the licensed-role subtitle visible on desktop and mobile.


User requested removal of forced headline/prompt breaks. Remove process CTA prompt’s 350px width cap and allow the contact row to wrap as a group when text/buttons need space. Hero heading spans flow inline with normal wrapping; remove nonbreaking location phrasing in hero and location heading. Retain semantic address/hours line breaks, wording, font sizes, contacts and integrations. Awaiting rendered review.


User requested darker text on colored backgrounds. Use ink #2c2c2c for supporting copy within pale-blue sections/panels (listening difficulties, Google proof, test disclosure, manufacturers/style guide, payment/location and map status). Scope the muted token to these containers so navy surfaces retain readable light text. No layout, wording, links or integration changes.


User requested a slight increase to sticky bottom Call padding: raise vertical padding from 2px to 4px, retain 44px link height and safe-area inset, and match body bottom clearance to the resulting 52px bar. Explore menu spacing unchanged.


## User-requested process visual redesign

Refine only the visit/process section following the supplied screenshot: replace heavy header bars with inset phase headings and small Start here / If you choose to proceed labels; use white and pale-blue phase surfaces, connected filled step markers, aligned descriptions, softer borders and restrained depth. Retain all original four-step copy, clinical caveat and prominent tests disclosure. Give the contact strip a navy gradient with light prompt, white appointment outline and existing sky Call action; preserve natural wrapping and all contact/form links. Mobile stacks the same content with comfortable spacing and dark body text on pale surfaces. Awaiting rendered review.


## User-requested services overview

User identified the missing services section. Add a concise overview after listening difficulties and before the owners: hearing tests, selection/fitting, hearing aid repairs, and ongoing care/adjustments. Base copy on RESEARCH S5/S6/S15/S16, including repairs for devices purchased elsewhere and many repairs in-office. Preserve suitability qualifications; no unsupported prices, guarantees or medical services. Keep this hearing-test/hearing-aid page focused rather than expand into brain training or tinnitus campaigns. Desktop intro beside a shared 2×2 pale-blue panel; stack on mobile, dark body text, no new imagery. Add Services #services to desktop and Explore menus; compact only desktop logo/gaps to fit seven links. Existing section wording/order relative to one another and integrations remain unchanged. Awaiting rendered review.


User requested black borders on blue Call CTAs. Use a consistent 2px #000 border for all hc-btn--call controls, retain black border on hover, and apply the same border to the mobile sticky Call link. Preserve blue backgrounds, current sizes, safe-area spacing and contact destinations.


## User-requested two-row desktop header

Follow supplied reference’s header structure while preserving HearCare navy branding: larger logo left and Call/Request Appointment actions right in top row; seven section links evenly distributed in a separate full-width lower row beneath a fine divider. Remove cramped desktop three-column layout and intermediate logo/button compression. Preserve existing mobile/tablet Explore disclosure, spacing, destinations, black Call borders and all contact behavior. Existing measured-header scroll offsets handle the taller desktop header; update no-JS fallback accordingly. Awaiting rendered review.


User refinement: center the desktop section-link group with a fixed 28px gap instead of distributing links across the entire second header row. Preserve two-row structure, mobile navigation and existing dimensions.


User refinement: set the centered desktop navigation-link gap to 35px, superseding the previous 28px gap.


User requested balanced desktop logo/action widths. Increase the desktop logo column to 430px, approximately matching the combined Call + Request Appointment group; allow the logo to reach 72px high while preserving its natural proportions. Apply only at 1200px and above. Preserve the two-row layout, 35px nav gaps, all mobile/tablet rules and contact behavior.


User approved adding middle-ear implants and extended-wear devices after availability caveats were explained. Add a clearly distinguished “Other options to ask about” group below the four core services. Middle-ear implants require specialist assessment; invite questions about options/next steps without implying HearCare performs implant surgery. Extended-wear wording asks about suitability and current Sherman availability. No confirmation of local provision has been supplied. Preserve original four services, other sections and contact integrations.


User requested relocating middle-ear implants and extended-wear devices into the existing Compare hearing aid styles disclosure. Move both qualified descriptions into its definition list and remove the separate Other options to ask about group and unused CSS from Services. Expand summary description to include other hearing options. Preserve all six entries, specialist/availability caveats and the four core services.


User refinement: remove the black border from the sticky mobile Call link only. Keep 2px black borders on all other blue Call CTAs and preserve sticky sizing/padding.


User-selected hero H1: “Personalized Hearing Care & Hearing Tests in Sherman, TX”. Preserve current white typography, font sizes, mobile 1.25 line-height and natural wrapping; no forced spans or line breaks. Other hero copy and imagery unchanged.


## User-supplied clinic hero image

User supplied https://files.leadconnectorhq.com/file/6af46ff41ca1c60e4d785638/clinic-image.webp and attached the visible 680×411 storefront photo. Replace the illustrative kitchen scene with this authentic image. Desktop: full hero background aligned to the top to preserve signage, with a strong left-to-right navy overlay and constrained readable copy/actions. Mobile/tablet: keep copy on solid navy and show the full uncropped storefront below it so the sign and entrance are not lost to a narrow background crop. Preserve headline, mobile line-height, icons, proof, all CTAs/URLs and other sections. No image retouching. Host retrieval remains blocked locally; the attached photo establishes composition, while actual hosted rendering needs GHL review. Awaiting rendered review.


User clarified that clinic image must be an additional background, not a replacement for the original foreground hero photograph. Restore kitchen-conversation.webp on the right. Reduce foreground photo to 90% of its desktop column (max 490px), align to the right, shift down 40px and retain existing rounded shape. Keep clinic-image.webp as a separate CSS background with a strong navy overlay at all widths. Tablet/mobile retain the original foreground photo after copy, centered and modestly reduced, with 36/32px spacing. Preserve all text, buttons, icons, proof, contact links and other sections. This supersedes the previous background-only hero treatment. Awaiting rendered review.


## User-approved separation of hero and clinic imagery

After reviewing the real GHL screenshot, user approved removing the competing clinic background and moving the authentic storefront photo to the location section, and requested a larger foreground hero image. Restore the clean navy hero background; foreground lifestyle photo fills its desktop column (previously 90%/490px cap) with 40px top offset retained. Mobile/tablet photo uses full content width and existing spacing. Add a separate uncropped storefront figure below the existing location/map panel, with “Look for the HearCare sign” and the verified address. Keep map dimensions, original location details/directions, headline, CTA links and all other content/integrations unchanged. Clinic photo loads lazily. Awaiting rendered review.


## User-requested location rebuild for desktop and mobile

Integrate the standalone clinic photograph with office details/map into one rounded panel. Move the unchanged Find us in Sherman, TX heading above the panel, add a brief visit-planning introduction, place full uncropped storefront plus sign caption/address/hours/Call/Text on the left and the large OAP map/dark Directions action on the right. Use dark body copy, balanced borders and full-width recognizable image. Desktop address/hours sit side by side; tablet combines image/details above the map; mobile stacks heading, full-width photo, office details, actions, 450px map and Directions. Compact map address card leaves more of the route visible; keep Open in Maps label. Preserve exact map DOM, ID, proxy/center/zoom/gestures/tracking initialization, destinations, hours, contact hooks and hero/other sections. Awaiting rendered review.


User refinement: set the centered desktop navigation-link spacing to 40px, superseding the previous 35px gap. Mobile Explore menu spacing is unchanged.


User requested centered form content. Center appointment-dialog heading/introduction and footer. Use symmetric header columns so the close button does not offset heading centering; center iframe element within its body. Keep every iframe attribute, form destination, consent setting and dialog behavior unchanged. Cross-origin GHL iframe contents cannot be styled by parent page CSS; actual field/label alignment requires a form-builder change and has not been altered.


User requested less whitespace above the hero. Reduce final hero top padding to 40px desktop, 32px tablet and 24px mobile (previously 64/48/36px). Preserve bottom padding, internal spacing, image offset and all typography/content.


Technical QA: darken functional link blue to #1f6fa6 so 18px links on #f2f8fc clear WCAG AA normal-text contrast. Keep layout and content unchanged. Appointment links styled as buttons now support Space as well as Enter; accessible link names include their visible wording and Google proof has a named region. Remove obsolete internal build-note comment from production HTML.


QA bug 1 (November 16, 2026): explicitly center-align mobile listening-difficulty grid items so icon circles and one-/multi-line headings share a vertical center. This overrides the tablet top-alignment rule only below 768px. All content and other layouts preserved. See review/qa/BUG_01.md.


## Services selector, November 18, 2026

User requested four selectable services and a relevant image on the left, with the headline and supporting copy above. Implemented for rendered review. Desktop uses a left image/caption panel and four right-hand tabs. At 767px and below, a compact two-column selector precedes the image. Active controls use navy/white, with visible keyboard focus. Each service shows its own image and original description. Keyboard arrows, Home/End and roving tab focus are supported; selection survives responsive changes. Without JavaScript all four service panels remain available. Other sections retain the latest uploaded source.


## Hearing Aids visual rebuild, November 18, 2026

Hearing Aids now uses a navy product feature with a larger existing Widex photo (2px frame padding), three compact benefit lines, four visible style cards with consistent ear/device placement diagrams, a separate two-column Other options row, the eight-manufacturer strip and a closing contact group. Desktop uses four comparison columns; tablet uses two; mobile uses stacked image/text rows, with full-width visuals below 360px. Inline SVG diagrams are original schematic illustrations, labelled not to scale; they are not manufacturer product photos. Dark body text and visible suitability caveats remain.


## Realistic hearing-aid style images, November 18, 2026

User requested realistic close-ups similar to the two supplied ear/device photos, replacing the four graphical diagrams. Replaced all four inline SVGs with AI-generated illustrative photographs: BTE with a thick clear sound tube/custom earmold; RIC with slim behind-ear housing/thin receiver wire; ITE custom shell; a CIC example for the ITC/CIC/IIC family. Original PNGs remain in /workspace/generated_images; WebP copies retain 1448×1086 dimensions and use no retouching. New files: assets/hearing-aid-style-bte.webp, hearing-aid-style-ric.webp, hearing-aid-style-ite.webp, hearing-aid-style-canal.webp. Asset commit b9b32397ea0f4169c620c229f2a0278bacd3dedf provides immutable GitHub raw URLs. These are illustrative scenes, not manufacturer photographs, specific model representations or actual HearCare patients. Visible note: “Illustrative examples. Actual appearance varies.” The canal card identifies its image as a CIC example. Supplied reference photos informed generation; no third-party stock photos were copied into the page.

Cards now show full-width 4:3 photos above the copy at all sizes. Desktop retains four columns, tablet two, mobile one. Explicit dimensions, lazy loading, async decoding and descriptive alt text included. Existing Widex photo, descriptions, caveats, Other options, brands, contact destinations and all other sections are unchanged.


## Call CTA shape, November 18, 2026

User requested pill-shaped Call CTA buttons. Set the shared .hc-btn--call radius to 999px so the Hearing Aids contact CTA and other Call CTAs use consistent pill ends. Existing colors, borders, sizing and phone destinations are preserved. The separate full-width mobile sticky call bar is unchanged.


## Sherman section QA/QC, November 18, 2026

Applied the same verified section fixes as Gainesville: flexible Services choices/numbering for enlarged text, locally wrapped Hearing Aids contact controls, visible scrolling keyboard focus with sticky-area margins, and valid div-based tabpanel markup. Standard layout and extended text/spacing/accessibility checks passed. Sherman phone/form and all unrelated source are preserved. See review/SHERMAN_SECTIONS_QC.md for test evidence and live GHL image limitations. Future reuse should include these corrections.


## Mobile Menu label, November 23, 2026

User requested “Menu” with a hamburger icon instead of “Explore this page” with an arrow, for both mobile versions. The saved sources already used a hamburger-only header toggle; added the visible Menu text and adjusted its pill control to fit the label plus icon. The closed control shows the hamburger; the expanded control retains its close icon. Existing aria-expanded/controls, Escape focus return, section-link dismissal, contact links and desktop navigation are preserved. Both pages passed interaction/header-fit checks at 320, 393, 768, 1024 and 1440px. HTML artifact pairs match. No deployment to GHL.


## Hero benefit emphasis, December 1, 2026

User requested more prominence for “Take the next step toward easier everyday conversations.” on both pages. Increased this line to 24px desktop/21px mobile, weight700, with comfortable 1.45 line height and a restrained 3px brand-sky left accent plus 16px inset. Wording and all other hero content remain unchanged. Checked computed style/no line overflow at 320/393/768/1440px for both pages; mobile Sherman text composition visually inspected.


## Header background, December 1, 2026

User requested #003b53. Set the header background to that exact color on both pages; other background tokens and sections are unchanged. Complete HTML pairs match.


## Header logo enlarged 40%, December 1, 2026

User requested 40% larger logo on both pages. Multiplied logo column/width limits and image max heights by1.4: desktop column430→602px and image72→100.8px; default/tablet columns280→392px and250→350px; image52→72.8px; mobile logo max212→296.8px. Flexible grid columns still shrink to available space on narrow screens so the logo does not collide with actions. Actual narrow-screen growth is constrained by the viewport. Existing logo URL, background, buttons and links are unchanged. Both pages passed header fit/noncollision checks at320/393/639/768/899/1024/1199/1200/1440/1920px using a4:1 image fixture; actual GHL logo pixels were not re-fetched. Complete HTML pairs match.


## Restore mobile logo size, December 1, 2026

User requested reverting only the mobile logo enlargement. At the existing mobile breakpoint (max639px), restored the previous212px logo width cap and52px image-height cap on both pages. The larger desktop/tablet sizes remain. Logo image, header colors, menu and contact controls are unchanged.


## Compact logo-row padding, December 1, 2026

User requested less top/bottom space in the top header containing the logo. Reduced logo-row padding to6px per side (previously12px desktop/tablet,10px mobile) on both pages, and reduced its minimum-height floor by16px so mobile whitespace actually contracts. Logo sizing, buttons and navigation-row spacing are unchanged. Compared before/after header row heights at320/393/768/1024/1440px on both pages using a4:1 logo fixture: row height decreased, logo size caps and navigation-row heights stayed unchanged. Both complete HTML pairs match.


## Call Us and split mobile contact bar, December 1, 2026

User requested “Call Us” instead of “Call” on CTA buttons and two equal sticky mobile actions: Call Us + number and Text Us + number, with respective phone/message icons. Applied to both pages. Header accessible call labels and contact-sync script now use Call Us. The bottom bar preserves each practice’s existing tel/sms destinations and number data hooks. Each half shows a label above the number beside an18px icon, with a subtle divider and no outer border. Target heights remain at least52px. The bar is still hidden on desktop and while the appointment dialog is open. Added ResizeObserver-based body clearance so enlarged text and safe-area padding do not cover the footer.

Both pages passed nine widths320/360/393/500/639/640/768/1024/1440px: visible labels, correct local tel/SMS links and icons, equal action widths, normal/200% text reflow, reserved footer clearance, header fit and modal hide/restore. Scoped full axe checks passed at320/393px. Sherman320px bar visually inspected. No actual calls or SMS were initiated. Exact external images were not needed for these scoped interaction checks; cached fonts used. Complete HTML pairs match.


## Distinct mobile Text Us styling, December 1, 2026

User requested visual distinction between mobile call/text halves. On both pages the sticky Text Us action now has a white background and #003b53 text/phone number/message icon, including hover. Call Us retains its existing blue treatment. Contact destinations, split layout, focus indication and reserved footer space remain unchanged. Computed background/text/SVG stroke checks passed at320/393/639px on both pages. Complete HTML pairs match.


## Edge-to-edge mobile contact bar, December 1, 2026

Removed outer container padding from the split sticky bar on both pages at the user’s request. Call Us and Text Us now fill equal halves from edge to edge, without a surrounding blue gutter. Moved bottom safe-area allowance into each action so its background extends to the bottom while keeping content above the home indicator. Updated no-JS/footer fallback height to52px plus safe area; existing ResizeObserver handles actual height. Retained internal button spacing, white/dark-blue Text Us styling and local links. Edge geometry, zero container padding/gaps and footer clearance verified at320/393/639px on both pages. Complete HTML pairs match.


## Remove hero address and hours, December 2, 2026

User requested removing address and timing from the hero and asked whether this helps. Removed the hero facts list on both pages to simplify the first-screen message; removed its unused CSS and named grid rows so no empty facts row remains. The practice-specific Location sections and footer details are unchanged. Hero city/headline, proof, contact actions and media remain. Desktop/mobile checks at393/1440px verify absent hero facts, retained local Location address/hours and visible hero contact actions. Complete HTML pairs match.


## Hero trust text beneath divider, December 2, 2026

User supplied screenshots showing the Owner-operated statement too low and requested it directly below the line on both pages. Found a combined selector accidentally applying hero-media styles (40px top margin, stretching and right alignment) to the trust paragraph. Removed only the trust selector from that media-style rule; left the other selectors unchanged. Made the proof group a compact start-aligned grid, placed the unchanged trust paragraph first, removed its obsolete mobile flex-basis and reset the nested Sherman rating to normal grid placement. The statement now starts16px beneath the divider, with Sherman’s existing Google rating below it. No review added to Gainesville. Copy, links and rating values are unchanged.

Verified trust is first, left-aligned,17px from the group top including its1px border, with no overflow and rating below, at320/393/768/1024/1440/1920px on both pages. Sherman desktop and Gainesville mobile proof captures visually inspected. Exact local image/font fixtures used; no external pixel verification or deployment. Complete HTML pairs match.


## Hero supporting paragraph left alignment, December 2, 2026

User supplied both live-page screenshots showing the supporting paragraph inset to the right. Removed the remaining .hc-hero__lead selector accidentally grouped with the hero-media rule. That rule now applies only to the photograph; supporting text resumes its own normal block flow and18px desktop/16px mobile top spacing. Both paragraphs align with the H1 left edge; image styling, text content, benefit accent, trust/rating placement and CTA links remain unchanged. Checks at320/393/768/1024/1440/1920px on both pages verify matching left edges, correct margins and no paragraph overflow. Sherman1440px text composition visually inspected. Exact local font fixtures used; complete HTML pairs match.


## Desktop header padding refinement, December 8, 2026

User requested less spacing above/below the desktop logo and CTA buttons. Reduced desktop logo-row padding from6px to2px per side at the existing1200px desktop breakpoint on both pages. Logo/button sizes, navigation-row spacing and all mobile/tablet rules remain unchanged. Complete HTML pairs match.


## Remove remaining desktop header padding, December 8, 2026

User requested a further reduction. Set the desktop logo/CTA row’s vertical padding to0 on both pages, replacing2px per side. Mobile/tablet rules, logo size and CTA/nav dimensions remain unchanged. Verified scoped desktop declaration and matching complete HTML pairs.
