# Gainesville page visual updates

The user's uploaded Gainesville HTML is the source of truth. The original is preserved at source/2026-11-18-user-upload.html.

Applied the reusable Services and Hearing Aids redesign from the Sherman reference at dc0a162e5d422ed259c7ce64aceaa9ee90888888. Complete HTML: index.html and review/gainesville-review.html, identical. These are separate Gainesville artifacts; the Sherman page remains unchanged.

Only Services CSS/markup/new independent selector script, Hearing Aids CSS/markup, and the shared Call CTA pill radius changed. All other uploaded content, integrations, map, office details, hero, reviews and header are preserved. New contact actions use Gainesville 903-206-1692, tel/sms +19032061692 and its existing form FVRo140VXNTnGQ3deRJi. Added wording refers to Gainesville, not Sherman.

Services: headline above, four selectable service images/descriptions, desktop left photo and right choices, mobile 2×2 choices above photo, keyboard navigation, resize retention and no-JavaScript fallback. Hearing Aids: larger Widex feature, concise benefits, four realistic style photos including revised BTE/RIC, separate Other options with local-availability/specialist caveats, existing eight brands and closing contact group. Shared Call CTAs use a 999px pill radius; the mobile sticky bar remains unchanged.

All eight new illustrative WebP photos use the user-supplied GHL URLs. They are AI-generated examples, not actual practice patients or manufacturer model photography. Image notes and accessibility labels remain in place.

Original upload SHA-256: 43923f2b5766e82f29ca1d854fdc35b55b19c6350e70917266abdec2696efcf8

For a full reusable design and asset specification, see ../review/REUSABLE_SECTION_CHANGES.md. This source change does not deploy to GHL.

Validation passed across eleven widths, all selector states, no-JavaScript fallback, photo decoding, Gainesville contact destinations, appointment dialog, scoped accessibility checks and desktop/mobile visual review. See review/QA.md for evidence and external-host limitations.

Follow-up QA/QC fixed enlarged-text reflow, wrapping CTA controls, keyboard focus visibility and valid Services tabpanel markup. See review/QA.md and review/qa/extended-qc-checks.json.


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


## Services introduction width, December 1, 2026

Removed the 820px maximum width from .hc-services__intro at the user’s request, allowing the Gainesville introduction to use the full section content width. Text and responsive margins are unchanged. Sherman remains unchanged.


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
