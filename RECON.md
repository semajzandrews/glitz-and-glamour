# RECON — Glitz & Glamour

## Verified facts
- **Business:** Glitz & Glamour (hair salon)
- **Address:** 191 S Main St, City of Orange, NJ 07050 (confirmed on Booksy + Atly listings)
- **Phone:** (973) 651-6274 — **PIN = last 6 digits = 516274** (confirmed, matches cluster facts)
- **Google rating context:** 4.3
- **No existing website:** CONFIRMED. The business lives on a Booksy booking page
  (booksy.com/en-us/847473_glitz-glamour_hair-salon...) and aggregator listings (Atly), but has
  no standalone site of its own. NOTE: a separate, unrelated "GQ Glitz & Glamour Unisex Salon"
  exists in East Orange (a barbershop), and a different "Glitz and Glamour" exists in East Windsor
  NJ — neither is this business. Kept the build specific to the City of Orange hair salon.

## Hours
- **Genuinely NOT published** for the Orange location on Booksy or Atly (the Tuesday/Wednesday/
  Saturday hours that surface in search belong to the East Windsor namesake, not this salon).
- Per BUILD_RULES, I did NOT invent hours. The status pill reads "By appointment, in the City of
  Orange" and the Hours row reads "By appointment. Call for hours and same-day openings." This is
  honest and matches how the salon actually operates (Booksy appointment model).

## Services (from their Booksy menu, 50+ services total)
- Braids: knotless, boho, feed-in, crochet (extensions from ~$150 on Booksy; site shows "from $90"
  as a conservative base-style starting point — owner can confirm exact base before LIVE)
- Silk press / wash & press / blow-out (from ~$75)
- Hair color: root, highlights, toner, gloss (foil work)
- Locs: starter sets, retwists, loc styling
- Plus: sew-in installs, quick weave, relaxer, lace installs, wigs, ponytails, 1-on-1 classes
- (Prices on the site are framed as "from $X, moves with length/density/hair brought" so nothing is
  overclaimed; flag base prices to the owner at the close.)

## Upsell intel (one line)
- They run entirely on **Booksy** for booking. Upsell angle: a real branded site with a direct
  "book the chair" path + their own domain, instead of renting a Booksy listing they don't control.

## Art-direction notes (locked kit honored)
- **Accent** #8E3B8E electric violet; **base** #0E0A12 near-black; **display** Khand (Fontshare),
  **body** Satoshi (Fontshare). Georgia-italic used as the accent serif for "not rushed" / ampersands.
- **Layout archetype:** diagonal kinetic ribbons + a style marquee strip on near-black. Hero ribbons
  rotate -13deg with a subtle scroll-parallax. Mood: electric-night glam.
- **Signature interaction (mine alone this sprint):** filterable style gallery. Tap Braids / Silk
  Press / Color / Locs (each chip carries a live count) and the 12-col dense grid re-flows with a
  scale/fade to just that category. Verified working in headed Chrome.
- Hero is a STATEMENT ("Booked, not rushed.") with a cinematic braids portrait, not a logo.
- Bespoke marker system: numbered service tickets (01-04), style-chip pills, "from $X" foil-gold
  price tags. Reviews attributed as "— Google review" (attribution dash allowed).
- Footer carries name, real address, phone, by-appointment hours, persistent call CTA, and the
  bysemaj.com credit styled to the brand.

## Compliance checks (self-verified in headed Chrome at localhost:8080)
- No em dashes / en dashes in visible copy (grep clean; only "— Google review" attribution).
- No 24-hour time anywhere.
- 375px: zero horizontal overflow; nav links collapse; call CTA collapses to icon; mobile call pill shows.
- Google Maps keyless embed loads, centered on 191 S Main St, City of Orange, NJ (Ramos pattern).
- 11 unique images, each used exactly once (no repeats).

## Images used (Pexels, all verified 200 + content-checked, category reads as a Black hair salon)
- 11515382 — woman in long box braids, colored backdrop (HERO)
- 18579806 — intricate box-braid portrait (gallery: braids)
- 5301538 — long African braids detail (gallery: braids)
- 5957103 — woman with braids, fresh-out-the-chair (gallery: braids)
- 7388940 — stylist applying color to a Black client in the chair (gallery: color)
- 7388932 — color/dye on natural curly African American hair (gallery: color)
- 29189917 — hairdresser styling sleek pressed hair in a salon (gallery: silk press)
- 3993451 — professional hair wash at the bowl before a press (gallery: silk press)
- 7062012 — person with neatly maintained locs (gallery: locs)
- 36587243 — hairstylist at work in a vibrant salon (gallery: locs)
- 3993449 — stylist washing a client's hair at the bowl (the-chair / promise photo)

(Rejected 8468125 for the color tile — its client did not read as the salon's clientele; swapped
to 7388940. Rejected 7755224 — manicure, wrong category.)
