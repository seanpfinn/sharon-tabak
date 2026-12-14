# Sharon Tabak — homepage redesign proposal

Live preview: https://sharon-tabak.vercel.app · Brand concepts: https://sharon-tabak.vercel.app/brand/

![OG preview](og/og-preview.gif)

## Concept: First Light
Sharon's own line is "Sadness can be for a moment, but it doesn't belong in your future," and her palette already runs night → dawn → day (black, coral, butter, sky). The page is built as that day: it opens at night with the diamond from her wordmark rising over the horizon like a sun, warms as you scroll, and closes on her line at dusk.

**Brand read and positioning.** Personal, lived-in coaching ("soulful, not superficial") in a category of interchangeable pastel coach sites with stock oceans. Position: steady and intimate. Lead with her promise and face, make the free 30-minute call the obvious first step, and let clients' own voices carry the proof. Right for this brand: her own words, real portraits and client videos, plain prices. Wrong: ocean stock, soft-focus flowers, fake urgency.

## Brand refinement (proposed refresh)
Scores (1–3): logo 2, distinctiveness 2, color 1, type 1, imagery 2, consistency 2, fit 2 → **Refine**.
Kept: the name, the diamond "O", black + coral + royal blue. Fixed: four type families → Josefin Sans 600 caps (display) + Figtree (body); five unrelated accents → one night-to-day palette with checked text pairings; hairline display at small sizes removed.
Concepts on the board (`/brand/`): **A · First Light** (used here) and **B · On Air** (studio on-air lamp, for the podcast/WFWT side). This is a proposed refresh, not Sharon's current brand; the wordmark is set in Josefin Sans as a stand-in for her master logo file. A trademark search is recommended before adopting a new mark.

## Composition
Hero archetype: **object-centered** (the rising diamond sun sits dead center on a full-width horizon, headline above it). Page structure: one long scroll that moves through a day. Chosen over a document/letter hero (strong but slower to the promise) and a portrait collage (her photos would carry the hero but the category already leads with a smiling coach headshot). Grid: 1200 wrap, 12 columns; one 5/7 portrait + letter split; everything else centered, full-width ledgers or offset heads.

Order: night hero → "You belong here if…" (each struggle rewrites into where coaching heads, in Sharon's own words) → "I've been where you are" (arched portrait + her 2-minute video) → philosophy + four values → coaching ledger with prices → client video voices → Jay Shetty endorsement → situation FAQ → WFWT coming soon → dusk close.

## Audit summary
1. **No social preview metadata.** No og:title/description/image anywhere, so shared links show nothing useful. No structured data.
2. **Same meta description on every page**, and the Services page reuses the home description.
3. **"Contact me here!" in the footer links to a Showit referral page** (showit.com/?ref=monstera), not to Sharon.
4. **Content rendered twice for desktop/mobile**: the packages, "You belong here if…" list and "Ready to Begin?" heading each appear twice in the HTML; duplicated FAQ answer ("I help you… We help you…").
5. **Dead links**: carousel arrows and FAQ toggles are `href="#/"`; About is an anchor on the homepage.
6. **Stock imagery**: Unsplash ocean and beach photos (filenames still carry the photographer names) stand in for the packages; Sharon's own strong portraits are underused.
7. **Type and color**: four font families (Modestic Display, Parkinsans, Livvic, Singlong script) and five accent colors; hairline display caps at small sizes.
8. **Copy hygiene**: testimonial transcripts with typos ("She remind me", "listen very tentatively"), "© 2025".
9. **Accessibility**: images with empty or filename alt text, no skip link, video testimonials without captions.

## What's in the redesign
- Single `index.html`, no build step. Sharon's portrait and client videos load from her existing Showit media CDN.
- "You belong here if…" rewrite set piece: toggle (and plays once on scroll) between where a visitor is now and where coaching heads, each "toward" line quoted from Sharon's own site copy with its source.
- Clear price ledger with session counts; free call repeated as the first step everywhere; mobile tab bar (Sharon / Coaching / Clients / Book a call).
- Situation-first FAQ as accessible tabs (arrow/Home/End keys, reserved height).
- Video dialog for Sharon's intro (Escape/backdrop close, focus returns).
- axe-core (WCAG 2.2 AA + best practice): 0 violations at 1440 and 390. No horizontal overflow at 1440/390/360.

## Imagery
- Sharon's portrait (dsc00668) and her videos are hotlinked from her own Showit CDN; move them to the new host at launch.
- No Flora imagery: the sandbox could not reach Flora's or Showit's media hosts to self-host files, so the horizon, sun and stars are drawn in CSS/SVG.
- No stock photos and no photo of Jay Shetty (his endorsement is quoted as text).

## Pattern references (Mobbin, structure only)
- Function — row of portrait video testimonials with name + one-line headline → client voices cards.
- Charma — ruled pricing rows instead of cards → coaching ledger.
- Mews — alternating quote and video blocks → text quotes beside video cards.
- Category default to beat: centered headline over a beige/pastel stock photo + three package cards.

## Spacing & performance
Spacing tokens 8/12/16/24/32/48/64 and one fluid section padding. One rAF-throttled scroll handler drives reveals, the tab bar scroll-spy and the hero dawn. Only transform/opacity/clip-path animate; reduced motion shows final states. Videos `preload="metadata"`.

## Notes before launch
- Confirm the "4 years" figure and that the testimonial transcripts (lightly cleaned of typos) are OK with each client.
- Replace the code-set wordmark with Sharon's master logo vector if she keeps the original.
- Calendly link is her existing 30-minute event for every CTA; package-specific booking links would help.
- Add captions to the testimonial videos.

## Files
`index.html`, `brand/index.html` (noindex), `logo.svg`, `logo-symbol.svg`, `favicon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`, `og/og-video.mp4` (8s, 60fps), `og/og-image.jpg`, `og/og-preview.gif`, `og/og-video.html` (deterministic render source).

## Social preview & metadata
Live URL: https://sharon-tabak.vercel.app. `og:url`, canonical and all absolute URLs point there until launch. **At launch, find-and-replace `https://sharon-tabak.vercel.app` with `https://sharontabak.com`.** JSON-LD @graph: WebSite, WebPage, ImageObject, VideoObject, ProfessionalService (offers), FAQPage matching the on-page FAQ. Run the URL through the Facebook Sharing Debugger to confirm the video preview.
