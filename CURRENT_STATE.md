# Current implementation and handoff — November 18, 2026

## Latest source override

On November 18, 2026, the user supplied the latest complete page and asked that it be saved for future edits. `index.html` and `review/hero-review.html` derive from the exact landing-page document extracted from that upload’s GHL custom-code container, with the subsequent user-requested Services selector described below. See [LATEST_SOURCE.md](review/LATEST_SOURCE.md) for checksums and archive provenance. This supplied version takes precedence over prior source and historical notes below. Do not automatically reapply older changes. Prior QA results require revalidation against this version; no design or content edits were made during this save.

This summary records the latest user instructions. Historical strategy/source notes remain in their original files; explicit later user decisions supersede earlier proposals. Source evidence and permissions are not interchangeable.

## Page and contact

- Repository: RK9207/HearCare-Inc.-and-Associates---Sherman; review branch codex/hero-redesign.
- Complete GHL copy-paste artifact: review/hero-review.html, identical to index.html.
- Services: hearing tests and hearing aids, Sherman, TX. Real campaign keywords/ad copy remain NOT PROVIDED; keyword candidates are unvalidated.
- Temporary approved Sherman phone: 903-206-2442; tel/sms +19032062442. Do not restore the original brief’s Gainesville number.
- Address: 1800 N. Travis St, Suite D, Sherman, TX 75092. Mon–Thu 9am–5pm; Friday by appointment only.
- One shared GHL appointment form: 8wW1RhQrj7egDZ93IJlJ. Request is not an instantly confirmed booking.

## Current sequence and approval record

On November 11, 2026 the user confirmed “everything looks good” and authorized technical QA. This is whole-page visual approval of the current layout; later changes require new user authorization. Technical corrections are documented in review/TECHNICAL_QA.md. Live integration verification remains separate.

| Section | State |
|---|---|
| Header | Approved. Two-row desktop header, 40px nav gaps, enlarged logo and mobile Explore menu. |
| Hero | Approved. Clean navy hero, enlarged lifestyle photo, current hearing-care/tests H1 and reduced top padding. |
| Listening difficulties | Explicitly approved |
| Services | Approved. Four core service groups; specialized device options live in the style comparison. |
| Owners and Google proof | Approved. Visible credentials and owner caption; verbatim reviews and historical 4.8 / 90+ proof preserved. |
| Process | Approved. Connected steps, phase headings, prominent test disclosure and navy contact strip. |
| Hearing-aid options | Approved. Labelled SmartRIC example, pill manufacturers and six-item style comparison. |
| Payment | Explicitly approved |
| FAQ | Approved. Eight topics and desktop sticky intro. |
| Location | Approved. Integrated storefront/details/OAP map panel; photo caption removed. |
| Final invitation | Explicitly approved |
| Footer | Approved. No logo, deep navy background and automatic year. |
| Appointment dialog | Centered shell passed technical checks; real GHL fields, consent, success and delivery require live QA. |

The current copy/layout is approved. This technical QA pass changes keyboard activation, accessible naming/semantics and functional link contrast only; it removes obsolete internal comments. Visible copy, testimonials, layout, iframe attributes and destinations are preserved.

## Current imagery

- Hero: original kitchen-conversation foreground photo enlarged to fill its column on the clean navy background. Clinic storefront moved to the location section.
- Owners: authentic user-hosted Kenneth/Jill joint portrait. No generated likeness.
- Product: user-hosted Widex SmartRIC example; sharper authorized real imagery remains requested.
- Header: original supplied logo. Footer: no logo at user request.
- Hero foreground URL: https://files.leadconnectorhq.com/file/6af3305fddcd97ce5aa8a0c8/hearcare-kitchen-conversation.webp
- Location storefront URL: https://files.leadconnectorhq.com/file/6af46ff41ca1c60e4d785638/clinic-image.webp
- Owners URL: https://files.leadconnectorhq.com/file/6af3642f512d2edab67fe078/hearcare-associates-kenneth-jill-sheppard.jpg
- Product URL: https://files.leadconnectorhq.com/file/6af44925fbdd54a827b67c4f/widexsmartric.jpg
- No image placeholders are intended as production content. Local blocked-image fallbacks do not establish live image failure.

## Current technical behavior

- Native FAQ/style disclosures and existing dialog; owner qualifications remain visible.
- Mobile/tablet Explore this page menu closes on selection, Escape, outside click or desktop resize; measured header offsets keep section headings clear.
- Core contact/appointment behavior registers before third-party libraries.
- Map assets load near the map viewport; supplied proxy, center, zoom, gestures, navigation, marker and OAP tracking remain.
- OAP tracking invocation is not proof of GA4 call/SMS/form conversion tracking.
- Open in Maps opens a place search; Get Directions retains the existing route destination.
- Footer year updates using the browser’s current year, with 2026 fallback.

## Owner/GHL items

Confirm test fee/typical appointment duration and trial terms; provide better authentic product/owner images; supply real ads/keywords and campaign tracking numbers; refresh Google proof; verify real form fields, consent, validation, delivery and confirmation; verify qualified-call/form events without duplicate conversion reporting. No real lead submitted during local tests.


## Services selector, November 18, 2026

User requested four selectable services and a relevant image on the left, with the headline and supporting copy above. Implemented for rendered review. Desktop uses a left image/caption panel and four right-hand tabs. At 767px and below, a compact two-column selector precedes the image. Active controls use navy/white, with visible keyboard focus. Each service shows its own image and original description. Keyboard arrows, Home/End and roving tab focus are supported; selection survives responsive changes. Without JavaScript all four service panels remain available. Other sections retain the latest uploaded source.

Validation: eleven widths from 320px to 1920px; all four image/tab states, keyboard interaction, resize retention and no-JavaScript fallback passed. Services-scoped axe WCAG A/AA checks passed at 393px and 1440px. Both renders were visually inspected. Local exact image assets and cached fonts were used for browser tests; this is not live-device QA or form-submission testing. Artifacts: review/qa/services-selector-checks.json and review/services-selector-393.png / services-selector-1440.png.


## Services image hosting update, November 18, 2026

Replaced all four Services image sources with the user-supplied GHL Media Library URLs. Image content, dimensions, alt text, layout and selector behavior are unchanged. GitHub asset files remain archived; the current HTML loads these four images from files.leadconnectorhq.com.


## Hearing Aids visual rebuild, November 18, 2026

Hearing Aids now uses a navy product feature with a larger existing Widex photo (2px frame padding), three compact benefit lines, four visible style cards with consistent ear/device placement diagrams, a separate two-column Other options row, the eight-manufacturer strip and a closing contact group. Desktop uses four comparison columns; tablet uses two; mobile uses stacked image/text rows, with full-width visuals below 360px. Inline SVG diagrams are original schematic illustrations, labelled not to scale; they are not manufacturer product photos. Dark body text and visible suitability caveats remain.

User authorized the proposed image-led Hearing Aids restructuring and visual style comparison. Implement only the Hearing Aids section, leaving Services, page order and all other approved sections intact. Replace the expandable text guide with visible comparisons; use accurate, simplified placement diagrams rather than invented product photos. Close with the existing phone and shared appointment-form destinations. Implementation is ready for review; do not infer a new section lock or GHL deployment.

Responsive, scoped accessibility and appointment-dialog checks passed. See review/HEARING_AIDS_VISUAL_REVIEW.md for evidence and the existing Widex-image retrieval limitation.


## Realistic hearing-aid style images, November 18, 2026

User requested realistic close-ups similar to the two supplied ear/device photos, replacing the four graphical diagrams. Replaced all four inline SVGs with AI-generated illustrative photographs: BTE with a thick clear sound tube/custom earmold; RIC with slim behind-ear housing/thin receiver wire; ITE custom shell; a CIC example for the ITC/CIC/IIC family. Original PNGs remain in /workspace/generated_images; WebP copies retain 1448×1086 dimensions and use no retouching. New files: assets/hearing-aid-style-bte.webp, hearing-aid-style-ric.webp, hearing-aid-style-ite.webp, hearing-aid-style-canal.webp. Asset commit b9b32397ea0f4169c620c229f2a0278bacd3dedf provides immutable GitHub raw URLs. These are illustrative scenes, not manufacturer photographs, specific model representations or actual HearCare patients. Visible note: “Illustrative examples. Actual appearance varies.” The canal card identifies its image as a CIC example. Supplied reference photos informed generation; no third-party stock photos were copied into the page.

Cards now show full-width 4:3 photos above the copy at all sizes. Desktop retains four columns, tablet two, mobile one. Explicit dimensions, lazy loading, async decoding and descriptive alt text included. Existing Widex photo, descriptions, caveats, Other options, brands, contact destinations and all other sections are unchanged.


## BTE and RIC image revision, November 18, 2026

User requested a more realistic BTE fit and a visible RIC receiver. Regenerated only these two illustrative photos. BTE uses a rear three-quarter view, smaller partly occluded housing, clear sound tube and earmold. RIC shows a thin wire connected to a receiver and translucent dome at the canal entrance. Both remain 1448×1086 WebP. Originals preserved in /workspace/generated_images/hearing-aid-style-bte-remade.png and hearing-aid-style-ric-remade.png. New immutable image URLs use asset commit 1f43992f7cbddec5500f8e5ef1ccc2290086609e. ITE and canal images, layout, content and contact behavior are unchanged. These remain AI-generated illustrative examples, not verified manufacturer images.


## Hearing aid image hosting update, November 18, 2026

Replaced the four comparison image URLs with the user-supplied GHL Media Library links for BTE, RIC, ITE and the canal-style CIC example. Only image sources changed; existing alt text, layout, copy and all integrations are preserved. Canonical HTML and complete copy/paste artifact are byte-identical. Normalized comparison confirms no unrelated HTML changes.


## Call CTA shape, November 18, 2026

User requested pill-shaped Call CTA buttons. Set the shared .hc-btn--call radius to 999px so the Hearing Aids contact CTA and other Call CTAs use consistent pill ends. Existing colors, borders, sizing and phone destinations are preserved. The separate full-width mobile sticky call bar is unchanged.


## Reuse handoff

User requested retaining these changes for another page. The final Services, Hearing Aids, imagery and Call CTA specifications and GHL source URLs are consolidated in [REUSABLE_SECTION_CHANGES.md](review/REUSABLE_SECTION_CHANGES.md). Use this checklist with the next page’s current source and verified practice facts.


## Sherman section QA/QC, November 18, 2026

Applied the same verified section fixes as Gainesville: flexible Services choices/numbering for enlarged text, locally wrapped Hearing Aids contact controls, visible scrolling keyboard focus with sticky-area margins, and valid div-based tabpanel markup. Standard layout and extended text/spacing/accessibility checks passed. Sherman phone/form and all unrelated source are preserved. See review/SHERMAN_SECTIONS_QC.md for test evidence and live GHL image limitations. Future reuse should include these corrections.


## Mobile Menu label, November 23, 2026

User requested “Menu” with a hamburger icon instead of “Explore this page” with an arrow, for both mobile versions. The saved sources already used a hamburger-only header toggle; added the visible Menu text and adjusted its pill control to fit the label plus icon. The closed control shows the hamburger; the expanded control retains its close icon. Existing aria-expanded/controls, Escape focus return, section-link dismissal, contact links and desktop navigation are preserved. Both pages passed interaction/header-fit checks at 320, 393, 768, 1024 and 1440px. HTML artifact pairs match. No deployment to GHL.


## Requested text removals, November 27, 2026

Removed the “Here for someone you love?” family-support sentence from the listening-difficulties section and all four visible “Illustrative service image” captions from Services on both pages. Removed their unused CSS. Service photos, descriptive alt text, panel titles/descriptions, style-comparison image note, navigation, contact data and behavior are retained. This explicit user request supersedes earlier instructions to display those service-image captions. Both complete HTML pairs match.


## Services before team, December 1, 2026

User requested moving Services directly above the doctors/team section on both landing pages. Moved the complete existing Services section and its independent script immediately before #practice, leaving all content intact. Updated both desktop and mobile header menus to Services, Our Team, Hearing Aids, Payment, Your Visit, FAQs, Location. Section comments renumbered to Services 3 and Owners/Google reviews 4. Services selections, anchor destinations and mobile-menu dismissal passed at 393/1440px on both pages; exact inverse comparison confirms no changes beyond this reorder and navigation order. Complete HTML artifact pairs match.


## Your Visit follows patient reviews, December 1, 2026

User requested Your Visit immediately below What patients say on both pages. Moved the intact #care section immediately after #practice, which contains the patient reviews, before Hearing Aids and Payment. Header menu order now Services, Our Team, Your Visit, Hearing Aids, Payment, FAQs, Location in desktop and mobile versions. Updated numeric comments only. Exact inverse comparison confirms no other HTML changes. Section adjacency, navigation destinations, mobile dismissal and visit appointment-dialog opening/Escape close passed at 393/1440px on both pages. Complete HTML artifact pairs match.


## Services image loading, December 1, 2026

User requested removing lazy loading from Services photos on both pages after reporting delays when switching tabs. All four #services images now use loading="eager", including initially hidden panels. Other images retain their previous loading settings; async decoding, GHL URLs, dimensions and selector behavior are unchanged. Browser checks with exact local image fixtures verified all four requests and image decodes completed before any tab selection on each page. Live GHL/CDN response speed is not measured by that fixture. Complete HTML pairs match. This supersedes earlier Services lazy-loading guidance.


## User-supplied style photo replacements, December 1, 2026

Replaced all four hearing-aid comparison photos on both pages with the user-supplied GHL URLs. BTE: 6b0de409bee3c6f17a0b3805/e-1-signia-bte.webp; RIC: 6b0de4094da0c7681a5df719/e-2-signia-ric.webp; ITE: 6b0de40931e916138b37fcd9/e-3-starkey-ite.webp (corrected by user after initial duplicate RIC link); ITC: 6b0de409927691569cd403ea/itc-hearing-aid-web-optimized.webp. Updated alt text to generic style-example descriptions, as replacement image details could not be inspected. Changed the old CIC-specific example tag to “Smaller custom designs” for the supplied ITC image. Kept style-family descriptions, shared image note, card layout, contact destinations and Services eager loading. These replacement URLs supersede the earlier generated photo URLs; provenance/appearance of the replacements is user-supplied, not independently verified.

Verified four unique mappings in the intended order, nonempty alt text, four eager Services images per page and identical complete HTML artifact pairs. Direct fetch of all four URLs was blocked by the environment proxy (CONNECT403), so live appearance, intrinsic dimensions and cropping need a GHL/browser check. No other images or scripts were edited.


## IIC example image, December 1, 2026

User supplied https://files.leadconnectorhq.com/file/6b0df59ebee3c6f17a0d735f/iic-hearing-aid-male-closeup-web.webp for IIC. Used it in the existing combined ITC/CIC/IIC style card on both pages, replacing the previous ITC example. The visible tag and alt text now identify the photo as an IIC example. The four-card structure, family heading, descriptions, layout and other images remain unchanged. Both HTML pairs match.


## Hero benefit emphasis, December 1, 2026

User requested more prominence for “Take the next step toward easier everyday conversations.” on both pages. Increased this line to 24px desktop/21px mobile, weight700, with comfortable 1.45 line height and a restrained 3px brand-sky left accent plus 16px inset. Wording and all other hero content remain unchanged. Checked computed style/no line overflow at 320/393/768/1440px for both pages; mobile Sherman text composition visually inspected.


## Header background, December 1, 2026

User requested #003b53. Set the header background to that exact color on both pages; other background tokens and sections are unchanged. Complete HTML pairs match.


## Header logo replacement, December 1, 2026

Replaced the header logo source on both pages with the user-supplied transparent PNG: https://files.leadconnectorhq.com/file/6af40cdbddcd97ce5ac404ec/logo-hearcare-transparent.png. Existing responsive contain sizing, home link and accessible name remain intact. Footer logo remains absent. Complete HTML pairs match.


## Updated header logo, December 1, 2026

User supplied https://files.leadconnectorhq.com/file/6b0e277631e916138b3faf8c/hearcare-white-lg-1.jpg to replace the previous transparent PNG. Updated the header image source on both pages. Responsive sizing, accessible name, home destination and #003b53 header background remain unchanged. Both complete HTML pairs match.


## Latest header logo, December 1, 2026

Replaced the header logo on both pages with the user-supplied https://files.leadconnectorhq.com/file/6b0e2a55ab9c968c9c29f016/hearcare-logo-4x1.png. This supersedes the prior JPG. Responsive contain sizing, home link, alt text and #003b53 header background are retained. Complete HTML pairs match.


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


## Find Us navigation label, December 2, 2026

Renamed Location to Find Us in both desktop and mobile header menus on both pages at the user’s request. Preserved the #location anchor destination and section. Verified two changed labels and one target per page; complete HTML pairs match.


## Desktop header padding refinement, December 8, 2026

User requested less spacing above/below the desktop logo and CTA buttons. Reduced desktop logo-row padding from6px to2px per side at the existing1200px desktop breakpoint on both pages. Logo/button sizes, navigation-row spacing and all mobile/tablet rules remain unchanged. Complete HTML pairs match.


## Remove remaining desktop header padding, December 8, 2026

User requested a further reduction. Set the desktop logo/CTA row’s vertical padding to0 on both pages, replacing2px per side. Mobile/tablet rules, logo size and CTA/nav dimensions remain unchanged. Verified scoped desktop declaration and matching complete HTML pairs.
