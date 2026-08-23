# CLAUDE.md — Loyalty Pro Services LLC

---

## What This Is — FILL PER CLIENT (boilerplate frozen)

This is the **Loyalty Pro Services LLC** website, built on the Nexor AI template.
The generic template placeholders are resolved to this client's real identity below;
anything not yet confirmed is left `[NEEDS INPUT]` and must NOT be invented. Keep the
template's structure, section rhythm, nav pattern, dark sections, footer layout, and
design system intact — only content, brand, service area, colors, logo, photos, and copy
are client-specific.

Trade: **Financial Services** (Income Tax Preparation, Credit Repair, Insurance,
Certified Notary Public). This is NOT a home-services business — all home-services
template modules are deleted. See "Template Sections to DELETE."

Treat any remaining `[NEEDS INPUT]` field as fill-in-the-blank. Do not invent client
facts; confirm with the client / Juan before filling.

---

## Resolved token reference — FILL PER CLIENT

| Token | Resolved value |
|---|---|
| Business name (legal / schema / GBP) | Loyalty Pro Services LLC |
| Business name (display — nav, hero, copy) | Loyalty Pro Services |
| Short reference in copy | Loyalty Pro |
| Legal entity name (footer fine print only) | Loyalty Insurance, Credit Repair, Income Tax & Notary Public Services LLC |
| Service One | Income Tax Preparation |
| Service Two | Credit Repair |
| Service Three | Insurance |
| Service Four | Certified Notary Public |
| Service slugs | income-tax-preparation, credit-repair, insurance, notary-public |
| Primary city | San Juan, TX |
| City 2 | Pharr, TX |
| City 3 | Alamo, TX |
| City 4 | McAllen, TX |
| City 5 | Edinburg, TX |
| City 6 | Mission, TX |
| City 7 | Weslaco, TX |
| City slugs | pharr, alamo, mcallen, edinburg, mission, weslaco — no san-juan slug; see Site Architecture |
| Region | Rio Grande Valley (RGV), TX |
| Phone (site / GHL) | (956) 377-2061 — confirmed GHL tracking number |
| WhatsApp | (956) 377-9097 — Luciano's published number; separate from GHL; confirm before wiring |
| Email | loyaltycreditrepair@aol.com |
| Domain | www.loyaltyproservices.com — canonical host: www — set as Vercel Primary day one |

> ⚠️ **Phone numbers — do NOT confuse these two:**
> - **Site / GHL tracking number (publish this):** (956) 377-2061
> - **Luciano's personal / WhatsApp number (never publish as site number):** (956) 377-9097
> - **Other number seen in flyer (never publish):** (956) 337-9097
> Pre-deploy grep checks visible text only. Zero hits required for (956) 337-9097 and for
> any visible rendering of (956) 377-9097. wa.me/19563779097 in href attributes is
> explicitly exempt.

> ⚠️ **Email domain may differ from website domain.** loyaltycreditrepair@aol.com is the
> confirmed contact email — do NOT "fix" it to match the website domain, and never build
> a URL off the email domain. Confirm.

---

## Brand color system — FROZEN methodology, FILL the values

Palette is **derived from the client logo every build** — extract the hexes from
`brand_assets/logo.png`; never assume the template's colors. Define once via CSS custom
properties + Tailwind `theme.extend.colors`; reuse everywhere; never hardcode hexes per
page.

| Token | Hex | Role |
|---|---|---|
| `--color-primary` | `#111318` | Primary brand — dark hero/sections, footer, nav, primary buttons |
| `--color-primary-mid` | `#1C1F26` | Mid-tone — hover, secondary buttons, borders/dividers on dark |
| `--color-accent` | `#FFAC00` | THE logo amber — fill / on-LIGHT-section use only (1.88:1 on white, never small text on white) |
| `--color-accent-deep` | `#9A6600` | On-light fallback: small accent text/dividers on white (4.91:1) |
| `--color-accent-bright` | `#FFB929` | On-dark counterpart of the accent (10.82:1 on `--color-dark`) |
| `--color-silver` | `#9B9B9B` | Muted borders, secondary text on dark, chrome |
| `--color-dark` (canonical) | `#111318` | THE single dark-section background token (= primary) |
| `--color-dark-3` | `#252932` | Deepest dark-elevation surface |
| `--color-ink` | `#14161B` | Near-black headings/body (18.10:1 on bg) |
| `--color-bg` | `#FFFFFF` | Body/content backgrounds |
| `--color-muted` | `#5F6672` | Muted/secondary text (5.31:1 vs bg-2, 5.78:1 vs bg) |
| `--color-muted-light` | `#9CA3AF` | Lighter muted text — on dark only (7.32:1 vs dark) |

Derived from: `brand_assets/logo.png` — black near-wordmark + amber gold "PRO" / "LLC" /
divider line / dot. Hexes above are the contrast-tested values live in `brand.css` —
they are the source of truth.

**Logo file note:** Logo is transparent background, black + amber ink. Requires white-reversed variant for dark nav/footer. Temporary CSS filter applied — see index.html logo comments.
Export / treat as a transparent PNG for nav use on dark backgrounds. A white-reversed
version (white wordmark, gold "PRO" + "LLC", white handshake icon) is needed for the
dark nav and footer. Flag if client does not supply it — do not generate from memory.

**FROZEN rules:**
- **Accent-on-dark (NEVER correct this away):** Every accent use on a dark section must
  use `--color-accent-bright`. Raw `--color-accent` is for light sections only. This
  covers colored heading spans, dark-section eyebrows, step numbers, the footer tagline,
  and check strokes. `--color-accent-bright` holds 10.82:1 against `--color-dark`.
  Documented cross-build lesson — never ship raw `--color-accent` on a dark section.
- **Accent-on-light fallback:** a bright accent is fine as fill / text-on-dark; as small
  text or dividers on white it goes low-contrast — fall back to `--color-accent-deep`.
- **Recolor contrast check (every build):** verify `--color-accent-deep` vs `--color-bg`
  ≥4.5:1 · `--color-accent-bright` vs `--color-dark` ≥4.5:1 · `--color-muted` vs
  `--color-bg-2` ≥4.5:1. Fix the token, never the page.
- **One canonical dark token:** `--color-dark` is the only dark-section background. Never
  let a second near-identical dark hex drift in.
- **Strip the template's red.** The template ships red as de-facto primary — remove it.
  Red is semantic (emergency/urgency) only, and only if the brand actually uses it.
  `[DECIDE — does this brand's palette include red at all? Default: no.]` → **RESOLVED:
  No. This brand's palette is black + amber gold only. Red is stripped entirely.**
- **Never use default Tailwind blue/indigo/sky/cyan.** Drive every color from the brand
  tokens and derive shades from them.

**OPTIONAL MODULE accent sweep:** the commented-out OPTIONAL MODULE blocks (insurance
carrier row, review widget) sit on dark sections and use raw `--color-accent` internally
on their dark-card labels — any build that enables one must sweep those labels to
`--color-accent-bright` per the accent-on-dark rule.

---

## Nav & logo sizing — FROZEN methodology, FILL the values

Nav height is **sized off the client logo**. It is driven by three tokens in `brand.css`
(defaults are a starting point, not a fixed value — resize per client from the logo):

| Token | Value | Role |
|---|---|---|
| `--nav-height` | `88px` | Nav bar height — clears the lockup with breathing room. |
| `--nav-logo-height` | `36px` | Logo height in the nav (cropped 2.81:1 wordmark ⇒ ~101px wide). |
| `--footer-logo-height` | `56px` | Logo height in the footer (cropped 2.81:1 wordmark ⇒ ~157px wide). |

**FROZEN rules:**
- These tokens are the ONLY place nav/logo heights are set. Every page consumes them —
  the sticky + scrolled nav state, the mobile nav, and the desktop dropdowns all key off
  `--nav-height` — so per-client resizing is **one edit in `brand.css`, never a 15-file sweep.**
- Size `--nav-height` off the logo: it must clear `--nav-logo-height` with breathing room.
- Changing the token keeps the scrolled/solid nav, the transparent-at-top state, hero
  clearance, the mobile toggle, and the dropdown menus aligned — verify these after a resize.

---

## Integration placeholders — FROZEN insertion points, DECIDE per client

- `<!-- GHL CONTACT FORM EMBED -->` — **CONFIRMED.** Form name `Website Form (Trial)`,
  form id `YkTKSP93jcE4TaWoYM3P`. Code below. Use the GHL embed; never a custom form.
- `<!-- GHL CHAT WIDGET SCRIPT -->` — **CONFIRMED.** Widget id `6a6a030d4f917f065623bf84`.
  Code below (insert before `</body>`).
  Default greeting confirmed: *"Hello, Thank you for your interest in our services. We
  offer Insurance, Credit Repair, IncomeTax, and Certified Notary Public services. How
  can we help you today?"*
- `<!-- GHL EXTERNAL TRACKING SCRIPT -->` — [NEEDS INPUT] (insert in `<head>`). Still the
  one outstanding GHL item.
- `<!-- GHL REVIEW WIDGET EMBED -->` — **SKIP for now.** Build without it. No stars, no
  counts, no `aggregateRating` in schema. Add in a future pass when GHL widget is ready.
- `<!-- GOOGLE MAPS EMBED -->` — **CONFIRMED.** Physical address confirmed:
  200 W Expressway 83, Suite D, San Juan, TX 78589. Place id
  `0x6781a5b436430f1:0xfb7a3cf3c7b20e84` ("Loyalty Pro Services LLC"). Code below.
- `<!-- INSURANCE CARRIER LOGO ROW -->` — **DELETE.** No confirmed carrier partnerships.
  DO NOT wire. Cover insurance in copy only — no logo wall. Shipping a logo row means
  fabricating logos (burned prior builds).
- `<!-- FINANCING SECTION -->` — **DELETE.** Tax Refund Advance is a service product
  covered in copy on the Income Tax page — not a site financing option.
- `<!-- WHATSAPP CTA -->` — **WIRE.** WhatsApp confirmed: (956) 377-9097. Add as a
  secondary CTA button sitewide alongside (956) 377-2061.
- `<!-- TRANSLATION BUTTON -->` — **BACKFILL — homepage only.** Spanish translation
  toggle for the homepage. Not in this build — add in a future pass. Do not build
  translated pages; a button is a lightweight toggle on one page only.
- Social share image: `brand_assets/og-image.jpg` (1200×630) — [NEEDS INPUT — create before launch].

### Confirmed embed codes — LOCKED, paste verbatim

These are the client's real embeds. Do not retype, reformat, or "clean up" the ids.

**GHL CONTACT FORM EMBED — confirmed:**

```html
<iframe src="https://api.leadconnectorhq.com/widget/form/YkTKSP93jcE4TaWoYM3P"
  style="width:100%;height:100%;border:none;border-radius:10px"
  id="inline-YkTKSP93jcE4TaWoYM3P"
  data-layout="{'id':'INLINE'}"
  data-trigger-type="alwaysShow"
  data-trigger-value=""
  data-activation-type="alwaysActivated"
  data-activation-value=""
  data-deactivation-type="neverDeactivate"
  data-deactivation-value=""
  data-form-name="Website Form (Trial)"
  data-height="697"
  data-layout-iframe-id="inline-YkTKSP93jcE4TaWoYM3P"
  data-form-id="YkTKSP93jcE4TaWoYM3P"
  title="Website Form (Trial)">
</iframe>
<script src="https://link.msgsndr.com/js/form_embed.js"></script>
```

> ⚠️ The form is named **"Website Form (Trial)"**. Confirm with Luciano whether a
> non-trial form replaces it before launch — if the id changes, the embed changes.

**GHL CHAT WIDGET SCRIPT — confirmed (insert before `</body>`):**

```html
<script src="https://widgets.leadconnectorhq.com/loader.js"
  data-resources-url="https://widgets.leadconnectorhq.com/chat-widget/loader.js"
  data-widget-id="6a6a030d4f917f065623bf84"></script>
```

**GOOGLE MAPS EMBED — confirmed:**

```html
<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d114589.4476279314!2d-98.2352344579699!3d26.166726998370063!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x6781a5b436430f1%3A0xfb7a3cf3c7b20e84!2sLoyalty%20Pro%20Services%20LLC!5e0!3m2!1sen!2sus!4v1785439672231!5m2!1sen!2sus"
  width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy"
  referrerpolicy="strict-origin-when-cross-origin"></iframe>
```

---

## Template Sections to DELETE for this client — FROZEN candidates, FILL the list

This is a financial services business, NOT a home-services trade. Delete ALL
home-services template artifacts:

- All home-services-specific modules, copy, and framing — **DELETE**
- Emergency / 24-7 / same-day service language — **DELETE** (not applicable)
- Financing block / CTA — **DELETE** (Tax Advance is a service; handled in Income Tax page copy)
- Insurance carrier-logo row — **DELETE** (no confirmed partnerships)
- Review widget / star rating / review-count blocks — **[DECIDE — item 4; default delete until GHL widget confirmed]**
- Inventory / gallery page — **DELETE** (not applicable to this trade)
- Trust-badge pill row in the hero — **DELETE** by default (redundant with the eyebrow)
- Any vehicle / equipment / job-site photo modules — **DELETE**

---

## Business Identity — FILL PER CLIENT (guardrails frozen)

Every field is confirmed from onboarding or flagged `[NEEDS INPUT]`. Nothing inferred.

- **Business name / short brand:** Loyalty Pro Services LLC (display: Loyalty Pro Services)
- **Industry / trade:** Financial Services — Income Tax Preparation, Credit Repair,
  Insurance, Certified Notary Public
- **Owner:** Luciano Bocanegra. **FROZEN rule:** owner name is referenced only in a
  dedicated "About the Owner" section or where genuinely required — never threaded through
  general body copy, headings, meta/OG, or CTAs.
- **Staff / team:** [NEEDS INPUT — names + roles beyond owner]. **Never infer staff or
  roles from social posts. Confirm directly with the client.**
- **Relationship claims:** **FROZEN** — no "family owned," "husband and wife," "couple,"
  or any relationship structure without explicit written confirmation. "Family-run" is a
  tone signal (safe); a relationship *claim* is a fact (needs confirmation). [NEEDS INPUT]
- **Differentiator / ownership signal (e.g. veteran-owned):** [NEEDS INPUT — confirmed only]
- **Owner background (for About page):** [NEEDS INPUT — Luciano Bocanegra; years in the
  industry, professional background, community ties. Do not infer from social posts.]
- **FROZEN framing rule:** an experience figure is a PERSONAL claim, not a business-age
  claim. Write "[N] years in the financial services industry" — never "[N] years serving
  [City]" (implies business age). Founding year is separate and [NEEDS INPUT] until confirmed.
- **Supplier / franchise / dealer relationship:** [NEEDS INPUT]
- **Physical address:** 200 W Expressway 83, Suite D, San Juan, TX 78589
  → **PostalAddress INCLUDED in schema.** Confirmed brick-and-mortar, walk-in traffic.
  This is the ONE canonical address. The alternate "1201 N. Raul Longoria Rd, Suite P-B"
  variant is disregarded — never published on this site.
- **Phone (site / GHL tracking number):** (956) 377-2061 — ONLY number published on site and in schema
- **Phone (personal — NOT FOR PUBLICATION):** (956) 377-9097 and (956) 337-9097 — personal/other numbers. Pre-deploy grep checks visible text only. Zero hits required for (956) 337-9097 and for any visible rendering of (956) 377-9097. wa.me/19563779097 in href attributes is explicitly exempt.
- **WhatsApp:** (956) 377-9097 — wire as secondary CTA button sitewide; separate from GHL number
- **Email:** loyaltycreditrepair@aol.com
- **Facebook:** https://www.facebook.com/profile.php?id=100063535204012
- **Other social:** [NEEDS INPUT]
- **Domain + canonical host:** www.loyaltyproservices.com — www is canonical; set as Vercel Primary day one
- **Founded year:** [NEEDS INPUT — do not state or compute until confirmed]
- **Licenses / certifications:** Certified Notary Public — confirmed. All others
  [NEEDS INPUT — publish none until confirmed].
- **Official tagline:** "Giving a hand to help YOU move forward!"
- **Review / reputation status:** 33 Facebook reviews at 100% recommend — confirmed and
  public. No verbatim testimonials published without attribution to a real named reviewer.
  Unattributed testimonials are never published. `aggregateRating` + on-site widget:
  [DECIDE — item 4].
- **Price range:** Credit Repair starting at $99 (client-published). Tax Refund Advance
  up to $9,000 with $0 up front (client-published; raised from $7,000 on 2026-08-23).
  Full JSON-LD `priceRange` [NEEDS INPUT — confirm with Luciano].

### Key operational facts — (must be accurate everywhere once filled)
- **Service model:** Walk-in + appointment + phone/remote — all three confirmed
- **Service-area / radius:** San Juan, TX based; serves broader RGV region — full city
  list in Site Architecture below
- **Intake method / primary CTA framing:** "Schedule your appointment" / "Book today" —
  walk-ins also welcome per client's own marketing
- **WhatsApp as CTA:** Confirmed primary contact channel for the RGV market. Include
  WhatsApp button as a secondary CTA sitewide alongside the primary phone/form CTA.
- **Bilingual market note:** RGV is heavily Spanish-speaking. [DECIDE — item 9]
- **Tax Refund Advance:** Up to $9,000 with $0 up front, approved in minutes, in-person.
  Promotional advance loans starting January 2; restrictions may apply (all
  client-published). Fold into the Income Tax Preparation page as a section — not a
  standalone page. No APR, fees, or approval criteria published beyond these until
  confirmed.
- **Credit Repair results claim:** "Results as little as 30–45 days" — client's own
  published claim. Safe to reference; always frame as "results as little as 30–45 days"
  and append "results may vary." Never write "guaranteed."
- **Confirmed differentiators:** Results in 30–45 days; starting at $99 for credit
  repair; walk-in + remote + WhatsApp access; Tax Refund Advance up to $9,000 with $0
  up front; e-file system for maximum refund; Certified Notary Public on staff

### Hours — (for `openingHoursSpecification`)
- Monday–Saturday: 9:00 AM – 5:00 PM
- Sunday: Closed
- JSON-LD spec: `Mo,Tu,We,Th,Fr,Sa 09:00-17:00`

---

## Services — FROZEN methodology, FILL the six

**FROZEN:** select service pages for search volume + lead intent (broad high-intent
categories over narrow component terms). Minor/related services fold in as on-page
sections or FAQ, not their own pages. Default is six pages; flex only if the client
genuinely needs more/fewer.

**This client has 4 distinct service categories. Flexing to 4 service pages per FROZEN
rule. No cannibalization risk between these four — each targets a different search intent.**

- **Flagship (highest volume + call volume):** Income Tax Preparation — **SCOPE EXPANDED
  2026-08-23** (client-confirmed; page updated to match). Never trim the page back to
  personal/business-only.
  - Personal & business income tax prep via e-file system, maximum refund focus
  - **Full tax services list (all client-confirmed, all on the page):** Individual Income
    Taxes · Corporation Taxes · Partnership Taxes · Schedule C (Self-Employed) · K-1
    Forms · 1040X Amendments · ITIN Applications · Small Business Bookkeeping & Binder
    Structure · 1099-NEC & W-2 E-File Assistance · Prior Year Tax Filing · Year-Round
    Bond Assistance
  - ⚠️ **"Year-Round Bond Assistance" is name-only.** [NEEDS INPUT — descriptor from
    Luciano before any copy is written about what it is.] It appears on the page and in
    the offer catalog as a bare name; do not invent a description.
  - Tax Refund Advance (up to $9,000, $0 up front, in-person, approved in minutes;
    promotional advance loans starting January 2, restrictions may apply) — section
    within page
  - Taxpayer Document Checklist — section or FAQ within page
  - Page state: Service schema carries **17 offer-catalog sub-services**; FAQ has
    **11 Q&As**, visible accordion mirroring the FAQPage JSON-LD 1:1.
  - Slug: `income-tax-preparation`

- **Secondary push (differentiator / strongest market presence):** Credit Repair
  - Removes: Student Loans, Late Payments, Medical Bills, Repossessions, Evictions,
    Foreclosures, Child Support, Charge-Offs, Hard Inquiries, Bankruptcy, Collections
  - Positive credit building guidance included
  - Results as little as 30–45 days (client-published claim; always add "results may vary")
  - Starting at $99 (client-published price)
  - Slug: `credit-repair`

- **Standard:** Insurance
  - [NEEDS INPUT — type(s) of insurance, what's offered, any carrier relationships.
    DO NOT write coverage claims, carrier names, or outcome promises until confirmed.]
  - Slug: `insurance`

- **Standard:** Certified Notary Public — **SCOPE WIDENED 2026-08-23** (client-confirmed;
  page rebuilt to match). This is a full-service notary and DOCUMENT OFFICE, not a
  signatures-only desk. Never "correct" the page back to the old affidavits/wills-only scope.
  - **Document notarization & preparation:** affidavits, acknowledgements, jurats,
    certified copies, bills of sale, title transfer forms, warranty deeds, wills,
    guardianship authorizations, school letters, address verification forms,
    employment contracts
  - **Translations & apostilles:** document translations + apostille requests handled
    via the Texas Secretary of State, for documents used internationally
  - **Business services:** LLC & DBA formation, EIN registration, and sales tax setup
    with the Texas State Comptroller — ALWAYS framed as "we prepare and file the
    paperwork," never legal or tax advice; entity-structure choice is routed to an
    attorney or tax professional
  - **Mobile notary — THE page differentiator; hero leads with it:** appointments to
    homes, hospitals, nursing facilities, offices, and detention facilities across
    the RGV (all seven cities)
  - Page state: Service schema carries **13 offer-catalog sub-services**; FAQ has
    **11 Q&As**, visible accordion mirroring the FAQPage JSON-LD 1:1. The legal-role
    disclaimer (notary verifies identity and witnesses signatures; cannot advise which
    document you need — see an attorney) is preserved throughout — keep it.
  - Slug: `notary-public`

- **Folded-in sub-services (sections/FAQ, not their own pages):**
  - Tax Refund Advance → Income Tax Preparation page
  - Business Income Tax → Income Tax Preparation page (section)
  - Credit score building guidance → Credit Repair page (section)
  - Document checklist → Income Tax Preparation page (section)

> ⚠️ **FROZEN anti-cannibalization:** keep distinct search intents on distinct pages
> (e.g. repair vs replacement). Never introduce a broad umbrella page that cannibalizes
> two narrower ones.

---

## Site Architecture — FROZEN structure, FILL the slugs

> ⚠️ **FROZEN — VERIFY BEFORE WRITING PATHS.** After cloning the template and before
> finalizing any path here, run `find . -name "*.html"` and confirm the real tree matches.
> Prior builds shipped `CLAUDE.md` paths that didn't match the repo and paid for it every
> session. **Disk is the source of truth.**

- Homepage `index.html`
- About `about.html`
- Contact / Thank-You `thank-you.html` (noindex, nofollow)
- 4 service pages under `/services/`:
  - `/services/income-tax-preparation.html`
  - `/services/credit-repair.html`
  - `/services/insurance.html`
  - `/services/notary-public.html`
- City pages under `/areas/`:
  - `/areas/pharr.html`
  - `/areas/alamo.html`
  - `/areas/mcallen.html`
  - `/areas/edinburg.html`
  - `/areas/mission.html`
  - `/areas/weslaco.html`

> **San Juan is NOT a city page.** The homepage owns "Income Tax Preparation San Juan TX"
> — a city page would cannibalize it. San Juan appears as a geographic reference in copy
> and schema `areaServed` only.

- Inventory/gallery page: **DELETE** — not applicable to this trade

### City priority — FROZEN methodology, FILL the order
Home city anchors the homepage + NAP. Deepest city page = highest-volume target and
becomes the CITY-PAGE TEMPLATE. Order drives GSC indexing sequence.

1. **San Juan, TX** — primary city; anchors homepage, NAP, and schema only. No city page
   built. Homepage is the San Juan page.
2. **Pharr, TX** — ~1.8 miles west on Expressway 83; San Juan borders Pharr. The closest
   city page of all and the shortest drive; immediate service radius with strong local
   spillover volume.
3. **Alamo, TX** — the next city east of San Juan on Business 83; immediate service
   radius, second-shortest drive.
4. **McAllen, TX** — largest RGV metro; highest regional search volume; builds the
   CITY-PAGE TEMPLATE as the "deepest city."
5. **Edinburg, TX** — ~8 miles north; major RGV city; strong population and search volume
   for tax and credit services.
6. **Mission, TX** — ~12 miles west; solid RGV market; anchors westward coverage.
7. **Weslaco, TX** — ~20 miles east on the same Expressway 83 corridor; Mid-Valley hub;
   anchors eastward coverage.

> **Pharr status: REINSTATED 2026-07-30.** Pharr was briefly dropped as a city page
> earlier the same day and Alamo took the City 2 slot. That is reversed — Pharr is a
> full city page again at City 2, and the earlier "do not re-add Pharr to a service-area
> list" rule no longer applies. Pharr is back in the nav dropdown, footer, sitemap, and
> homepage `areaServed`. Its existing use as a *geographic waypoint* in copy ("San Juan
> borders Pharr", "with Pharr in between" on the McAllen page) was always factually
> correct and is unchanged.

> **Closest-city claim — one page only.** Pharr (~1.8 mi) is nearer than Alamo (~5 mi),
> so "closest / shortest drive" superlatives belong to the **Pharr** page. The Alamo page
> was written before Pharr existed and originally claimed them; its copy was corrected
> when Pharr was built. Never let two city pages both claim to be the closest.

---

## Always Do First — FROZEN
Invoke the frontend-design skill before writing frontend code **if available** in the
environment (it may not be installed in Claude Code — proceed without it if not).

## Content Writing Methodology — FROZEN
For all page copy, read and follow `SEO-CONTENT-PROMPT.md` in full as the PRIMARY writing
methodology before writing any content. If wording ever conflicts with the technical rules
below, `SEO-CONTENT-PROMPT.md` wins on wording; the rules below govern technical
implementation.

**GBP variables for SEO-CONTENT-PROMPT.md — fill before each page:**
- GBP primary category: Tax Preparation Service [NEEDS INPUT — confirm this matches what is currently set in GBP dashboard]
- GBP secondary categories (recommended; confirm what is currently set and add any missing):
  - Credit Counseling Service
  - Notary Public
  - Insurance Agency
  - [NEEDS INPUT — confirm all categories actually set in GBP; add recommended ones if missing]
- GBP services — CONFIRMED (currently set in GBP):
  - Business Tax Services
  - Income Tax Return Filing
  - Income Tax Return Preparation
  - IRS Audit Representation
  - Local Tax Return Preparation
- GBP services — RECOMMENDED TO ADD (not yet confirmed in GBP; add before launch for SEO coverage):
  - Personal Tax Preparation
  - Tax Refund Advance
  - E-File Tax Services
  - Credit Repair
  - Credit Restoration
  - Credit Building
  - Insurance Services
  - Certified Notary Public
  - Affidavits
  - Wills & Trusts Notarization
  - Court Document Notarization
  - Custody & Guardianship Agreements
  - Bill of Sale Notarization
  - Mobile Notary Service
  - Apostille Service
  - Document Translations
  - Document Preparation
  - Certified Copies
  - Warranty Deed Notarization
  - Title Transfer Notarization
  - LLC & DBA Formation Filing
  - EIN Registration
  - Sales Tax Permit Setup
- [NEEDS INPUT — confirm which recommended services Luciano adds to GBP before writing copy for those pages]

---

## Local SEO Requirements — FROZEN (fill only the title/description tokens)

**Per-page metadata (every page):** unique `<title>` <60 chars; unique
`<meta description>` <160 with a service + city + CTA; local `keywords`;
`robots` index/follow with max-image/snippet/video-preview; self-referential `canonical`;
`<html lang="en">` + viewport.

**Open Graph + Twitter (every page):** og:title/description/url/type/image/locale/site_name;
twitter summary_large_image + title/description/image; images → 1200×630 (flag if not created).

**Structured Data (JSON-LD) — FROZEN patterns:**
- Homepage: `@type: "FinancialService"` — locked. Include: name (`Loyalty Pro
  Services LLC`), telephone (`(956) 377-2061`), email
  (`loyaltycreditrepair@aol.com`), priceRange ([NEEDS INPUT]), `openingHoursSpecification`
  (Mo-Sa 09:00–17:00), `areaServed` (full city list), `hasOfferCatalog` (all 4 services).
- **PostalAddress:** **INCLUDE** — confirmed public physical address:
  200 W Expressway 83, Suite D, San Juan, TX 78589.
- **`aggregateRating`:** include ONLY when real reviews are confirmed AND displayed.
  [DECIDE — item 4; 33 Facebook reviews at 100% recommend are confirmed, but widget must
  be wired first]
- License numbers → `additionalProperty`. [NEEDS INPUT — no license numbers published
  until confirmed]
- **Service pages:** 3 blocks — `Service` + `FAQPage` (min 6 Q&As) + `BreadcrumbList`.
- **City pages:** 3 blocks — `LocalBusiness` ref (same `@id` as homepage, not a
  re-declaration) + `FAQPage` (min 4 city-scoped Q&As) + `BreadcrumbList`.
  `areaServed` = that city only, never the full list.
- **Inventory/gallery pages:** N/A — deleted for this client.
- **Thank-you trio (one atomic unit):** noindex/nofollow meta + excluded from `sitemap.xml`
  + Disallow in `robots.txt`.
- **Per-page title collision:** the Income Tax Preparation page title must lead with a
  different phrase than the homepage title even when they share a keyword.
- **Offer-catalog count == live service-page count.** This build has 4 service pages =
  4 offers in the catalog.
- Validate at `search.google.com/test/rich-results` before launch.

**Visible on-page SEO — FROZEN:** exactly one `<h1>`/page; H2/H3 hierarchy, no skipped
levels; city names in human-readable body text; service+city combos appear naturally;
descriptive alt text with service/location context.

**City pages — anti-duplicate — FROZEN:** each city page ≥30–40% unique content; never
just swap the city name (doorway-page penalty); reference real, VERIFIED local anchors
(highways/neighborhoods/landmarks/districts) — flag `[VERIFY]` rather than invent; unique
intro + unique "why [City] chooses us" per page.

**RGV-specific local anchors confirmed for copy:**
- San Juan: Expressway 83 / US-83 / I-2 (same road — use "Expressway 83" per address);
  borders Pharr to the west, Alamo to the east
- Alamo: **VERIFIED 2026-07-30** — next city east of San Juan on Business 83 (west→east
  order: Pharr → San Juan → Alamo → Donna); City of Alamo offices, 420 N Tower Rd 78516;
  Alamo Municipal Court, 502 E Duranta Ave; FM 907 runs south from Bus-83 toward Santa Ana
  National Wildlife Refuge (~7.5 mi south); Alamo H-E-B, 1211 E Frontage Rd.
- McAllen: **VERIFIED** — I-2 / US-83 (Expressway 83) east-west; La Plaza Mall,
  2200 S 10th St; 10th Street (SH 336), Ware Rd, Nolana Ave; McAllen Convention Center at
  S Ware Rd & W Expressway 83; 17th Street Entertainment District; McAllen Heritage
  Center, 301 S Main St. San Juan is ~5 mi / ~7 min east with Pharr between.
- Edinburg: **VERIFIED 2026-07-30** — county seat of Hidalgo County; Hidalgo County
  Courthouse, 100 N Closner Blvd 78539 (US-281 diverted around the downtown square);
  US-281 / I-69C runs north-south; UTRGV Edinburg campus, 1201 W University Dr 78539;
  Bert Ogden Arena, 4900 S I-69C. ~8 mi north of San Juan.
- Mission: **VERIFIED 2026-07-30** — Conway Avenue (main north-south, named for founder
  John J. Conway, 1907); Shary Road (John Shary, "Father of the Texas Citrus Industry");
  "home of the grapefruit"; Texas Citrus Fiesta, annual since 1932, held late January;
  Expressway 83 / Bus-83 runs through Mission. ~12 mi west of San Juan.
- Pharr: **VERIFIED 2026-07-30** — San Juan borders Pharr to the west; ~1.8 miles /
  ~2 miles by road between the two on Business 83. Pharr–Reynosa International Bridge,
  9901 S Cage Blvd 78577 (major commercial port of entry; northbound Reynosa trucks route
  here). Cage Boulevard (FM 1015) is the main north-south corridor. Las Milpas is the
  south-Pharr neighborhood by the bridge, at the 365 Toll Road / Las Milpas Rd junction.
  US-83 / Expressway 83 runs east-west.
- Weslaco: **VERIFIED 2026-07-30** — ~20 miles east of San Juan on the Expressway 83 /
  Business 83 corridor (Bus-83 order: San Juan → Alamo → Donna → Weslaco). Hub of the
  "Mid-Valley." Texas Boulevard meets Expressway 83 near Palm Plaza. Knapp Medical Center,
  1401 E Eighth St 78596 (227-bed acute care). Estero Llano Grande State Park,
  3301 S International Blvd (FM 1015). Mid Valley Airport (KTXW), 1909 Joe Stephens Ave.
  Texas A&amp;M AgriLife Extension, 2401 E Business 83.
- Flag every landmark as `[VERIFY]` until ground-truthed. Never invent local anchors.

**Technical SEO files — FROZEN:** `sitemap.xml` (all indexable pages; exclude thank-you);
`robots.txt` (allow crawl, disallow thank-you, point to sitemap).

**Title/description patterns — FILL:**
- Homepage: `Income Tax, Credit Repair & Notary in San Juan TX | Loyalty Pro Services`
  (58 chars) / `Loyalty Pro Services in San Juan, TX offers income tax preparation, credit
  repair, insurance, and certified notary public services. Walk-ins welcome. Call today.`
- Service page: `[Service Name] in San Juan, TX | Loyalty Pro Services` /
  `Need [service] in San Juan, TX? Loyalty Pro Services helps RGV residents get results.
  Walk-ins welcome. Call or WhatsApp to schedule.`
- City page: `Income Tax & Credit Repair in [City] TX | Loyalty Pro Services` /
  `Loyalty Pro Services helps [City] residents with income tax prep, credit repair,
  insurance, and notary services. Serving the RGV. Walk-ins welcome.`

---

## Hero & Asset Patterns — FROZEN

### Hero + Final-CTA backgrounds — dedicated named slots ONLY
- The hero background and the final-CTA background are **their own asset slots.** They are
  filled **only** by a purpose-made image named exactly `hero-background.*` and
  `cta-background.*` in `brand_assets/`.
- **They NEVER use a client content/job photo.** A client's section/gallery photos are
  never promoted into either background. Ever.
- Until the dedicated file exists, both stay on `https://placehold.co/1920x1080` at exact
  final dimensions. Flag as pending — never substitute another image to "fill" it.
- **Off-limits on every content-photo and layout pass** (also enforced in WORKFLOW.md).
  A photo/layout prompt must not touch these two backgrounds unless it is explicitly about
  them.
- Static full-bleed image is the default hero on every page including the homepage
  (`min-h-screen`, left-anchored text block, image + dark overlay ~0.7 + edge vignette +
  text-shadows).

### Hero video — enhancement, homepage only
Only when the client provides a usable clip. Replaces the static homepage hero; the
`hero-background` image becomes the poster/fallback. **FROZEN sequence, never skipped:**
trim only → save preview → client approves in/out → compress separately (H.264, strip
audio, ~2–3MB) → wire in last. `.gitignore` the raw source + trim preview; commit only the
final compressed clip.

### Uniform photo sizing — every section, every page
- **Every content photo uses the same-size aspect-ratio container** (`aspect-ratio` +
  `object-fit: cover`), never a fixed `h-[Npx]`. One ratio applied site-wide so no photo
  is a different size than another within or across sections.
- This is independent of the photo *tier* (which sets how MANY photos a page gets, below).
  Tiers govern count; this rule governs that every container is the same dimensions.

### Split-section layout — FROZEN
Interior page content is built from **alternating split sections**: two ~50/50 columns —
a text column and **one** uniform `.photo-frame` photo — stacking text-first on mobile.
The photo side alternates down the page (right, left, right…) and section backgrounds
alternate light/dark. **One photo per split; never a photo grid inside a split.** Text
column = optional eyebrow → H2 → 1–2 short paragraphs → optional 2×2 checklist → optional
inline `link-arrow`.

### Cards — icon-free, centered — FROZEN
Service / feature / value cards ship **without icons or emblems** (no icon squares, no
emblem circles) and with **centered text**. Card containers (border/shadow/radius) are
unchanged. **Numbered step cards keep their 01–04 numbers** — those aren't icons. Cards on
a dark section take a translucent dark-card treatment so text stays legible. The contact
block keeps its functional call/email/address icons (contact affordances, not card emblems).

### Gallery / inventory section — uniform grid, no dead space
**DELETE — not applicable to this client.**

### Photo Tier Allocation — FROZEN default (override per client at strategy lock)
| Page type | Body photos | Hero |
|---|---|---|
| Flagship service (Income Tax Preparation) | 5 | ✓ |
| Secondary push service (Credit Repair) | 3 | ✓ |
| Standard service (Insurance) | 2 | ✓ |
| Standard service (Certified Notary Public) | 2 | ✓ |
| City page | 1 | ✓ |
| About | 2 | ✓ |

**FROZEN rules:** one-photo-one-slot on all non-inventory pages (no photo twice on a
page); cross-page reuse minimized; excluded types everywhere — readable license plates,
strong tilt/rotation, stained/damaged subjects, anything privacy-sensitive; owner/people
slots use `aspect-[3/4]` + `object-position: center top` (portrait is the norm for
headshots); document EXACT asset filenames confirmed by `ls brand_assets/` — never assume
naming.

**Client photos currently available (confirm higher-res versions before placing):**
- Owner photo — Luciano Bocanegra in suit, from marketing flyer. Confirm if a higher-res
  standalone version exists for the About page. Use `aspect-[3/4]` + `object-position: center top`.
- Exterior / storefront night shot — visible in Facebook photos. Confirm if higher-res exists.
- Credit score result screenshots — [NEEDS INPUT — not available yet; backfillable]. When
  received: use as supporting visuals on Credit Repair page ONLY with "Results may vary —
  individual results not guaranteed" caption. Never use specific point-gain numbers as
  headline claims. No specific scores in copy or schema.
- All other content photos: [NEEDS INPUT]

### City-page clone zones — FROZEN
Four unique zones per city, everything else shared:
`<!-- CITY-SWAP: intro -->` · `<!-- CITY-SWAP: local-anchors -->` ·
`<!-- CITY-SWAP: why-city -->` · `<!-- CITY-SWAP: faq -->`
The Areas We Serve dropdown (desktop + mobile) is a protected shared zone — mark it and
never modify it during a city clone pass:
`<!-- SHARED ZONE: Areas We Serve dropdown — do NOT modify during city clone pass -->`

---

## Screenshot discipline — FROZEN (tiered)

Code MUST save real PNG files to `./temporary screenshots/` and report the exact path — a
prose description is never a substitute. **Number of rounds is tiered by page type:**

- **Gated template pages — homepage, flagship service (Income Tax Preparation), deepest
  city (McAllen): 2 comparison rounds.** These set the pattern everything inherits;
  iterate until right.
- **Clones and structural pages — remaining services/cities, about, thank-you: 1 round +
  a click-through.** They inherit an approved parent, so verify, don't re-iterate.
- More rounds only if the 1-round check surfaces a real problem.

(Serve on localhost first — never screenshot a `file:///` path.)

---

## Reference Images — FROZEN
Default: build ORIGINAL pages from this file with high craft — do NOT match a provided
reference. The match-exactly rules apply ONLY when a reference image is explicitly
provided (then: match layout/spacing/type/color, swap placeholder content, don't improve
the design, 2 comparison rounds).

## Local Server / Screenshot Workflow — FROZEN
`node serve.mjs` (root at `http://localhost:3000`, background, don't double-start).
`node screenshot.mjs http://localhost:3000 [label]` → `./temporary screenshots/screenshot-N[-label].png`
(auto-incremented). Read the PNG back and analyze specifics (px sizes, exact hexes,
spacing, alignment, radii, shadows).

## Output Defaults — FROZEN
Self-contained HTML; Tailwind via CDN; `https://placehold.co/WIDTHxHEIGHT` placeholders;
mobile-first responsive.

## Anti-Generic Guardrails — FROZEN
Brand tokens only (never default Tailwind palette). Layered color-tinted shadows (never
flat `shadow-md`). Distinct display + body fonts; tight tracking on large headings,
generous body line-height. Layered radial gradients + SVG-noise grain for depth. Animate
only `transform`/`opacity` (never `transition-all`), spring easing. Every clickable
element has hover + focus-visible + active states. Image overlays + a color-treatment
layer. Intentional spacing tokens. A base→elevated→floating depth system.

---

## Locked Language — FROZEN framework, FILL per client
Freeze anything that must never drift:
- **Insurance framing:** [NEEDS INPUT — pending insurance service details. FROZEN: never
  name a specific carrier, never promise coverage outcomes, never "$0 deductible." Route
  insurance inquiries to "let us help you find the right coverage" + CTA.]
- **Warranty / guarantee:** No warranty language until confirmed in writing. Credit repair
  results must always be framed as "results as little as 30–45 days" + "results may vary."
  Never write "guaranteed results" or "guaranteed removal."
- **Certification/quality claims:** "Certified Notary Public" — confirmed, use freely.
  All other certifications and license claims [NEEDS INPUT — publish none until confirmed].
- **Ownership signal:** [NEEDS INPUT — confirmed only. No veteran-owned, minority-owned,
  or other ownership designation without explicit written confirmation from Luciano.]
- **Experience framing:** "[N] years in the financial services industry" —
  [NEEDS INPUT — N is not confirmed]. Never write "[N] years serving [City]." Founding
  year [NEEDS INPUT] — do not state or compute until confirmed.
- **Testimonials/reviews:** 33 Facebook reviews at 100% recommend are confirmed and
  public. Reference the count and rating only if the GHL widget is wired. No verbatim
  quotes without attribution. No made-up testimonials ever.
- **Tax Refund Advance framing:** "Tax Refund Advance up to $9,000 with $0 up front —
  get approved in minutes" — client-published, safe to use. Promotional detail (locked
  wording, client-published): "Promotional advance loans starting January 2 · Approval
  in minutes · Restrictions may apply." No APR, fees, or approval conditions beyond
  these until confirmed.
- **Credit repair pricing:** "Starting at $99" — client-published, safe to use. No other
  pricing until confirmed.
- **Credit repair results:** Always "results as little as 30–45 days" + "results may
  vary." Never "guaranteed."
- **Bilingual / WhatsApp framing:** [DECIDE — item 9. At minimum, CTA copy should feel
  accessible to Spanish speakers: "Call or WhatsApp" as a paired CTA is recommended.]

---

## Hard Rules — FROZEN
- No invented facts; confirm before filling any `[NEEDS INPUT]`.
- No price / range / "starting at" unless explicitly confirmed here — route pricing intent
  to the quote CTA (applies to copy, FAQ, AND JSON-LD Offer blocks). **Exception:**
  "$99 credit repair starting price" and "Tax Refund Advance up to $9,000 with $0 up
  front" (plus its promotional-loans detail) are all client-published and may be used
  with the locked framing above.
- No insurance coverage-outcome claims.
- No relationship claim without written confirmation.
- No review widgets/stars/counts/`aggregateRating` until GHL widget is confirmed and wired.
- Never infer ownership/roles/relationships from social posts.
- Never publish the owner's personal number — GHL tracking number only. Pre-deploy grep
  checks visible text only. Zero hits required for (956) 337-9097 and for any visible
  rendering of (956) 377-9097. wa.me/19563779097 in href attributes is explicitly exempt.
- Never promote a client photo into the `hero-background` / `cta-background` slots.
- No readable license plates or privacy-sensitive photos.
- Strip the template's red; no default Tailwind blue/indigo as primary.
- No `transition-all`.
- Never publish credit repair score screenshots with specific point numbers without a
  "results may vary" disclaimer and resolution of item 8 (DECISIONS FOR JUAN).
- Never publish insurance carrier names, coverage details, or outcome promises until
  confirmed in writing by Luciano.
- Never use "guaranteed" in any context (results, refunds, approvals).
- Follow the tiered screenshot rule above — don't stop after one pass on a *gated template
  page*; a single round + click-through is correct for clones.

---

## Git Discipline — FROZEN
- Commit/push only when asked; branch first if on the default branch.
- Rename a service/city → update its filename, all hrefs, nav/footer labels, schema,
  title/meta, and breadcrumb together.
- Three-command pre-commit check, no exceptions: `git status`, `git branch`,
  `git remote -v` (the client repo, NOT nexor-template).
- Logical commit separation: CLAUDE.md → own commit; brand_assets → own commit; page
  builds grouped by phase. Never mix client-layer decisions with build work.
- Commit assets immediately on placement (their own commit).
- Set the canonical host as Vercel **Primary on day one**, not at launch.
- Submit the sitemap to GSC as the full canonical URL. Indexing order: services → primary
  city → remaining cities → about. ~10–12 URL inspections/day; spread across days. Re-check
  the homepage canonical in GSC 3–5 days post-launch.

---

## Active Blockers — summary

**Launch-blocking (must resolve before deploy):**
- GHL contact form embed code [NEEDS INPUT]
- GHL chat widget script [NEEDS INPUT]
- GHL external tracking script [NEEDS INPUT]
- og-image 1200×630 (`brand_assets/og-image.jpg`) — create before launch
- Pre-deploy grep check: visible text only. Zero hits required for (956) 337-9097 and for any visible rendering of (956) 377-9097. wa.me/19563779097 in href attributes is explicitly exempt.

**Backfillable (build against placeholders, swap in one pass):**
- Hero background image (`brand_assets/hero-background.*`)
- CTA background image (`brand_assets/cta-background.*`)
- White/reversed logo version for dark nav/footer
- Client content photos (walk-in office, team, service context images)
- Luciano's high-res standalone photo for About page
- Credit score result screenshots (for Credit Repair page; see locked framing above)
- Review widget (GHL setup pending)
- City 6 page (leave blank until Alamo or another city is confirmed)
- Founding year
- Owner background / bio copy for About page
- GBP primary category + secondary categories confirmation + recommended services added to GBP
- Insurance service details (type, scope, framing)
- Staff names and roles beyond owner
- Social media links beyond Facebook
- Certifications and license numbers beyond Certified Notary Public
- JSON-LD `priceRange`
- Ownership signal / differentiator (if any)

**Open decisions for Juan (resolve at strategy lock):**
- See DECISIONS FOR JUAN below

---

---

# OPEN ITEMS — backfill before launch

**Three things still needed from Luciano (all backfillable — build now, swap in later):**

1. **GHL scripts** — form embed code, chat widget script, external tracking script.
   Drop these in as the final step before go-live. Everything else builds around their
   placeholder comments.

2. **Insurance scope** — what type(s) of insurance Luciano offers. The Insurance page
   shell builds now; copy fills when confirmed. Do not write coverage claims or carrier
   names until Luciano confirms in writing.

3. **About page details** — Luciano's years in the industry, founding year, personal
   background. Build the About page structure now; drop in the real bio when received.
   Do not invent or compute founding year.

**One future-pass item (not now):**
- Reversed/white logo for dark nav/footer (white wordmark + gold accents). Build with
  CSS treatment as a placeholder; swap in the real file when Luciano provides it.
- Translation toggle on homepage only — add after launch in a single future pass.
- Review widget + `aggregateRating` — add in a future pass when GHL widget is configured.
- City 6 page — Alamo, TX is the next candidate; build when confirmed.
- GBP: Luciano should add recommended secondary categories (Credit Counseling Service,
  Notary Public, Insurance Agency) and additional services to GBP dashboard before launch.
  This is Luciano's task, not a build blocker.
