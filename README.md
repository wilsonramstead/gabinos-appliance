# Gabino's Appliance Company — demo site

Single-page, self-contained demo for **Gabino's Appliance Company**, a family-run **used-appliance
store + repair service** in West Tampa, FL. Built demo-first for the Wilson's Websites call-first pitch.

- **Business:** Gabino's Appliance Company
- **Category:** Appliance Sales & Repair (used washers, dryers, refrigerators, freezers, ranges/stoves)
- **Address:** 2501 W Main St, Tampa, FL 33607 (West Tampa storefront)
- **Phone / text:** (813) 876-0044 → `tel:+18138760044` / `sms:+18138760044`
- **Rating:** 4.7 ★ across **97** Google reviews (verified via Places API by phone + address)
- **Hours:** Mon–Fri 8 AM – 6 PM · Sat 8 AM – 5 PM · Sun Closed
- **Live URL (after deploy):** https://wilsoninnovations.net/gabinos-appliance/
- **No existing website.**

## Angle — the family used-appliance STORE (deliberately distinct from the two repair demos)

`affordable-appliance` (Spring Hill, same-day repair) and `bay-to-bay-appliance` (Tampa-Bay-wide
repair) are both **repair-first**. Gabino's is a **retail store**: quality used washers, dryers,
refrigerators and stoves, **cleaned up and tested**, at **honest prices**, **delivered and installed**
— often the **same day** — and **backed by warranty** plus their own repair service. The hook is the
"customers for life" family-business feel straight from the reviews (Laurel's fridge delivered that
same rainy afternoon; Katiria's multiple washer/dryer sets + stove; years-long returning customers).

Owner is referenced lightly — "Gabino stands behind them" once in body copy — no owner-shrine section.

## Design — TIER 1 CLEAN SLATE (finalized system)

- Bright warm-cream page, brushed-steel graphite ink, **friendly-red** CTAs, gold stars.
- Finalized Tier-1 polish: full above-the-fold hero stack (eyebrow → headline → sub → CTA pair →
  **glass trust chip** with 4.7★/97, same-day, warranty), slow **Ken Burns** hero settle,
  one-shot **blur+scale scroll reveals** (rootMargin bottom +12% pre-trigger + momentum safety sweep),
  layered soft shadows, hairline borders, sheen-sweep on the primary CTA, alternating
  white / cream-tint bands, dark feature band + dark testimonials-adjacent info card.
- **Fonts (pre-assigned, Google):** display **Sonsie One**, body **Smooch Sans** — both HTTP 200,
  used only via the assigned pair. Sonsie One's retro-bold slab = friendly family retail; Smooch Sans
  rounded/condensed body (set 500–700 for weight).
- **Palette "Brushed Steel + Friendly Red + Cream":** page `#f5efe4`, cream band `#faf6ee`,
  paper `#ffffff`, steel-graphite ink `#23282f` / near-black `#171a1f`, brushed steel `#4e5a67`,
  friendly red `#d83a2f` (CTA) / dark `#b12a20` / soft `#e8574c`, gold stars `#e6a021`.

## Images (Unsplash, hotlinked; all HTTP 200, viewed for fit, **globally unique**)

Dedup grep run immediately before deploy across `websites/*/index.html` **+** `websites/*/README.md`
**+** `templates/*/` (1,882 existing IDs) — **0 collisions**. Appliance-neighbor sites
`affordable-appliance` and `bay-to-bay-appliance` grepped explicitly. One candidate
(`photo-1484154218962-a197022b5858`) was dropped for colliding; laundromat coin-op shots were
rejected on visual review (wrong context for a home-appliance store).

| Slot | Photo ID | Subject (visually verified) |
| --- | --- | --- |
| Hero bg / og:image | `photo-1722859178634-ccc8ea5680d2` | Bright white kitchen w/ stainless French-door fridge + gas range |
| Washers & Dryers card | `photo-1646592474094-342fbc28736c` | Clean white washer + dryer set in a home laundry room |
| Refrigerators & Freezers card | `photo-1630459065645-549fe5a56db4` | Stainless refrigerator, door open, tidy lit shelves |
| Ranges, Stoves & Ovens card | `photo-1574377250314-360968d9d54a` | White gas range with sealed burners + control panel |

og:image uses the hero as an absolute Unsplash URL (1200×630) — the DM link-preview bait.

## Reviews used (real Google reviews — verified via Places API; first name + last initial in display)

- **Laurel G.** (Laurel Gonzalez) 5★ — fridge picked out, great price incl. delivery, brought same
  rainy afternoon and installed; "stands behind his warranties."
- **Katiria M.** 5★ — long-time return customers; washer/dryer sets + a stove; came right away to
  make a washer right; "customers for life."
- **Christina K.** (Christina Kincaid) 5★ — Maytag dryer delivered same day; buying used saves money.
- **Mercedes C.** (Mercedes Clarke-Wright) 5★ — used washer, extremely knowledgeable; excellent
  prices + delivery.
- **S. K.** 5★ — honest, helpful, reasonably priced; returning customer for years.

## Guardrails honored

- `noindex` meta + DEMO removal comment; single-page, self-contained (inline CSS/JS), runs from `file://`.
- Real phone in all display text + `tel:`/`sms:` + JSON-LD; absolute `og:image`; `og:url` →
  https://wilsoninnovations.net/gabinos-appliance/.
- `["Store","LocalBusiness"]` JSON-LD with `aggregateRating` 4.7 / 97 + 5 reviews + address + hours.
- Rating shown (≥ 4.4). Real hours presented as-is. No invented emails, license numbers, founding
  years, "licensed/insured," or 24/7 claims.
- **No fixed/sticky bottom mobile call bar.** Header call CTA flush right always; **icon-only ≤ 600px**;
  brand wraps ≤ 2 lines, never clipped.
- No owner-shrine section; no contact form. "Website by Wilson Innovations" footer credit.
- Verified with puppeteer-core + Edge at **390px + 1440px** (zero horizontal overflow) plus **1440×900
  and 1366×768 no-scroll fold shots** proving the hero-stack requirement.
