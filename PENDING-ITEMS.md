# PENDING-ITEMS.md — hibiscus2.com (Task 1 build)

> Moved out of `hibiscus2-site/` on 20 Oct 2026: it was being served publicly at hibiscus2.com/PENDING-ITEMS.md. Internal notes never go inside `hibiscus2-site/`.

**Policy as of 2026-07-10:** facts sourced from approved-facts.md / the
grrmalaysia.com reference site are treated as correct by default and
published without a visible `[VERIFY]` marker — corrections happen only if
the developer contradicts something later. Items with **no value at all**
(nothing to publish, not even a provisional figure) are hidden from the live
site entirely rather than shown as bracketed placeholder text. This file is
the only remaining record of what's outstanding — the site itself no longer
shows any `[INSERT]`/`[VERIFY]` markers.

## 1. Business identity — RESOLVED 2026-07-10

Filled from the Summerfield official receipt letterhead, live in every
footer (8 pages) and the `/about/` bio:

- ✅ REN name — Wong See How
- ✅ REN number — REN 51947
- ✅ Agency/firm name — Summerfield Property (M) Sdn. Bhd., reg. 200401009891 (648394-W)
- ✅ Firm registration no. (LPPEH E-no.) — E (3) 1305
- ✅ Business WhatsApp number — confirmed correct as-is (`60122970362` in `js/site.js`)
- ✅ Consultant bio — live on `/about/`: "Joe Wong (Joe See How Wong) is the
  founder and director of Summerfield Property (M) Sdn. Bhd. ... operates
  primarily across the Klang Valley, Negeri Sembilan, Pahang, Penang and
  Johor, with services ranging from residential sales to MM2H consultation."
- ✅ Consultant photo — `hibiscus2-site/images/joe-wong.png` (820×912),
  live on `/about/` in the rounded photo frame, `object-cover` cropped,
  explicit width/height set, verified rendering correctly in-browser.

Still open:
- Developer advertising permit / licence number — not on the Summerfield
  receipt (this is a separate developer-issued number, not the agency's
  LPPEH licence). **Hidden from the footer** (the line was removed rather
  than shown empty) until this exists.
- Business email — deferred per instruction. **Hidden** from `/contact/`
  (Email card removed) and `/privacy-policy/` (rewritten to point to
  WhatsApp only). Receipt has two candidates on file if needed later:
  `summerfield21@gmail.com` and `info@summerfield.com.my`.

## 1a. CTA relabeling & venue details — RESOLVED 2026-07-10

Per `claude-code-prompt-cta-venue-update.md`. All WhatsApp CTA buttons
site-wide reframed to booking-intent (mapping table applied exactly, plus 4
additional buttons not in the table that the user confirmed should also
change: nav "WhatsApp Us", mobile sticky bar "WhatsApp", thank-you page
"WhatsApp Us Now", villas gallery "Arrange a Show Unit Viewing" — now all
read "Book a Viewing" / "Book a Viewing Now" / "Book a Show Unit Viewing").
WhatsApp pre-fill message text updated per page to match booking intent
(404 page intentionally left unchanged — its existing "couldn't find what I
was looking for" message is still contextually correct and wasn't covered
by the prompt's spec).

**Venue correction:** every "Pavilion KL" reference site-wide (11 instances
across hero copy, FAQ answers, `/about`, `/contact`, footer, CTA panels) is
now "Bukit Bintang Showroom." `approved-facts.md` §8 updated to match and
flag the correction.

**RESOLVED 2026-07-19:**
- ✅ Bukit Bintang Showroom address — L12, Pavilion Tower, 75 Jalan Raja
  Chulan, 50200 Kuala Lumpur — user-confirmed, live on `/contact/`,
  `/about/` and the footer.
- ✅ Phone number — `+60122970362`, same number as the business WhatsApp
  line (user confirmed this is intentional, single point of contact) —
  live wherever the venue phone is shown.
- ✅ **Second venue added** — Lexis Hibiscus Port Dickson Sales Gallery,
  Ground Floor, Lexis Hibiscus Port Dickson, Batu 12, Jalan Pantai, Pasir
  Panjang, 71250 Port Dickson. Not in scope of the original CTA/venue
  update prompt — added per direct user instruction 2026-07-19. "Sales
  Gallery" is Claude's descriptive label, not a confirmed official venue
  name — flag if the developer/Summerfield has a different preferred name.

Still open:
- Opening hours for the Port Dickson venue — not provided. Per the hidden-
  rather-than-placeholder policy above, hours are shown for Bukit Bintang
  Showroom only; the Port Dickson venue's hours line is simply omitted
  until confirmed (not shown as a bracketed placeholder).

## 2. Technical values — RESOLVED 2026-07-10

- ✅ Web3Forms access key — live (`94ad1e91-a32c-4338-b45d-9bc58ef6d385`) in
  all three forms (`/villas/`, `/rental-programme/`, `/contact/`)
- ✅ GTM container ID `GTM-P35VKVXV` — head script + body noscript on all 9 pages
- ✅ GA4 (`G-H1TQ1QRLTH`) and Google Ads conversion tracking — configured as
  tags inside the GTM container, triggered off the `whatsapp_click` /
  `lead_form_submit` / `programme_details_request` dataLayer events already
  pushed by `js/site.js`. Nothing further needed in the codebase.
- ✅ Deploy target — Cloudflare Pages, Build output directory `hibiscus2-site`

## 3. Facts from approved-facts.md — RESOLVED 2026-07-10 (published under default-trust policy)

All of the following are now stated plainly on the live site with no visible
`[VERIFY]` marker:

- Villa specs, unit count & completion (sourced from confirmed
  grrmalaysia.com/lp/villas copy): **Type A — Upper** (872 sq ft / 81.14 m²,
  elevated water outlook) and **Type A — Lower** (858 sq ft / 79.75 m²,
  direct water access level), each 2 bed/2 bath with balcony. Resort scale:
  **1,734 rooms total — 910 overwater villas offered for ownership, 800
  tower rooms, 24 aquarium rooms**, sunken aquarium restaurant, largest
  ballroom in Negeri Sembilan. **Completion targeted 2029.** This supersedes
  the earlier "1,710 units / 910 water homes + 800 sky pool suites" draft
  figure — flag if 1,734 turns out to be wrong, since the two don't reconcile.
- Site size — "80-acre 5-star resort development" (`/villas/`)
- Project GDV — "RM1.6 billion" (`/rental-programme/`)
- Distances — "KLIA 55 km · Kuala Lumpur 100 km · Malacca 80 km" (`/villas/`)
- Rental track record — "Rental honoured to owners across Lexis properties
  since 2006" (multiple pages)
- Tourism figure — "10.2 million guests... tourists from 186 countries...
  since 2006"
- Developer heritage — "Developer since 1996"
- Starting price — RM860,000 (updated 20 Oct 2026 by Keith; was RM774,000 until the lower-priced units sold out)
- Foreign buyer eligibility — your exact wording, live on both LPs

Still open (genuinely no value to publish — **hidden from the live site**,
not shown as placeholder text):
- **Phase 1 sales status** — card removed entirely from both LPs' track-record
  grids (no verified current figure exists, and the unverified "~60% sold"
  draft number was deliberately not published)
- **Booking fee terms** — card removed from `/rental-programme/`
  purchase-process section
- **Panel bank list** — card removed from the same section (also
  deliberately excludes the zero-down/cashback/rebate mechanics from
  approved-facts.md §5, which are GRR-only per the master prompt's hard
  compliance rules — that restriction is unaffected by the default-trust
  policy change, since those are compliance-banned, not merely unverified)

## 4. Assumptions made (no explicit instruction — flag for review)

- **Image classification.** Files named `Hibiscus2 av*`, `LHPD2 - Lanscape
  *`, `H2 Type A new ID *`, `View 9`, `_TA View11/12` were treated as CGI
  renders and captioned "Artist impression." Files named `A - Bath *` /
  `A - Bed *` were treated as real Type A show-unit photography, parallel to
  the `showunit-*.jpg` set reused from `grr/lp/images/`. Not confirmed by
  the developer.
- **URL structure.** Folder-per-page (`/villas/index.html` etc.) for pretty
  URLs — confirmed working on Cloudflare Pages.
- **Tech stack.** Tailwind CSS via CDN script, not a compiled/purged build —
  fine functionally, worth revisiting only if the Lighthouse performance
  target isn't met (not yet measured).
- **Sky Pool Villa naming — superseded.** The master prompt (§1.3–1.4)
  described two distinct villa products, "Water Villa" and "Sky Pool Villa."
  Confirmed data from grrmalaysia.com/lp/villas shows only one product
  ("Type A") in two floor variants. All copy now follows Type A Upper/Lower.
  Flag if a second, genuinely distinct villa type actually exists.

## 5. Not yet done (out of scope for "Task 1 only," or requires tooling/human review)

- No Lighthouse run performed — mobile Performance ≥85 / Accessibility ≥90
  targets unverified.
- No WebP conversion (JPGs used with explicit width/height + lazy loading
  instead — no image-conversion tool available in this environment).
- Task 2 (grrmalaysia.com cleanup: removing old LP pages, adding the organic
  `/projects/lexis-hibiscus-2-grr/` page, 301 redirects) not started.
- Task 3's full QA/acceptance checklist not formally run item-by-item beyond
  the banned-words grep (below) — GTM preview verification, cross-device
  Lighthouse, and redirect testing all require Task 2 completion and/or
  live deploy.

## 6. Compliance self-check performed

Grepped rendered copy across `hibiscus2-site/**/*.html` for the banned-term
list in master-prompt §1.5 (percentage return figures, "guarantee"/
"guaranteed", "GRR", "zero downpayment", "cashback", "rebate", "investment",
"investor", "yield", "passive income", "ROI", "break even", "capital
appreciation"). Zero matches in visible copy — re-run 2026-07-10 after the
placeholder cleanup, still clean.

## 7. Events section — open items (20 Oct 2026)

- MAPEX 2026 Melaka post (`/events/mapex-melaka-2026/`): publishing date set to 1 Aug 2026 per Keith (20 Oct). Body still says "In July 2026"; exact fair dates not supplied. Booth photos are dated 19–28 Jul; the organiser's stage-event poster is for 1 Aug.
- Booth photos used have the "guaranteed rental return" banner blurred (Keith's instruction 20 Oct). The 19 Jul photo (visitors' faces visible) and the 1 Aug video are not used; the video needs watching for banners before any YouTube upload.
- Event pages are English only so far.

## 8. Google Ads conversion tracking — 21 Oct 2026

Done (Keith approved the 6-step list; done in the browser pane signed in as keith@heydavid.io):
- GA4 property "hibiscus2" (544930042, account Benih): `lead_form_submit` marked as a key event. GA4 is linked to Ads 421-009-0766 (since 10 Jul).
- Ads 421-009-0766: new conversion "hibiscus2 (web) lead_form_submit", imported from GA4, Primary, in the Contacts goal (now an account-default goal used by both campaigns).
- Old `manual_event_SUBMIT_LEAD_FORM` (waited for a GA4 event the site never sends) set to Secondary; now Inactive. Not deleted.
- Auto-tagging confirmed on. No tag or website change was needed.
- Phone-call conversions were left unticked in the setup wizard on purpose.

WhatsApp step done 21 Oct (afternoon): `whatsapp_click` starred as a key event in GA4 and imported into Ads as "hibiscus2 (web) whatsapp_click", Primary, in the Contacts goal. Command Centre row `w-hibiscus2-deploy` ticked.

Still open:
- Ads account notes for Keith (not changed): account-level negative keywords: none; "Lead form ads terms: not accepted", so the Google-hosted "Lead form - Submit" action can't record until those are accepted.

## 9. Lead-form funnel tracking — 22 Oct 2026 (Keith approved the 7-step list)

Done in the browser pane (keith@heydavid.io):
- GTM-P35VKVXV: 7 Data Layer Variables (DLV - form_name, first_field, field_name, field_position, fields_filled, fields_total, last_field), trigger "CE - h2_form events" (Custom Event, regex ^h2_form_), tag "GA4 - H2 form funnel" (GA4 Event, G-H1TQ1QRLTH, event {{Event}}, the 7 parameters). Published as version 4 "Form funnel events"; version 5 fixed a doubled key on DLV - first_field. Workspace had 0 other pending changes; existing tags untouched.
- Checked live: the published gtm.js has all 7 keys; on hibiscus2.com/contact a field change sent en=h2_form_field to G-H1TQ1QRLTH with form_name, first_field and field_name. Test visit used ?h2test=1 on 22 Oct; the form was never submitted.
- GA4 property 544930042 (hibiscus2): event-scoped custom dimensions Form name, Field name, First field, Last field.

Done 25 Oct: GA4 Explore → "Lead form funnel" (funnel exploration, last 28 days, breakdown Form name). Steps: 1 Form seen (h2_form_view) → 2 Form started (h2_form_start) → 3 Form sent (lead_form_submit on the thank-you page). h2_form_submit was not yet selectable in the step picker (no data yet), so step 3 uses the thank-you page event. First data: the 22 Oct test visit (1 seen, 1 started, form name "(not set)" because the dimension was added after it).

Later, once real abandons arrive: add h2_form_submit as a step, and a free-form tab with rows Last field filtered to h2_form_abandon (shows which question people quit on).

## 10. Guest review ratings — 10 Nov 2026

- [x] Keith approved (10 Nov) the Google / Agoda / Booking.com ratings added to approved-facts §10a as [VERIFY] (read live 10 Nov 2026).
- [x] Track Record Part 1: animated ratings panel + guest timeline LIVE 10 Nov.
- [ ] /villas/ proof card (draft in `research/lexis-series/review-ratings-2026-11.md`) from ~18 Nov, after the first week of the h2-T02 Ads test. Staging first.
- [ ] Re-read all three ratings quarterly (next: Feb 2027) and update numbers + "read" date together.
- Not doing: weekend booking rates, occupancy, revenue on hibiscus2.com or in ads (GRR-only).

## 11. Deepavali Open House rescheduled — 10 Nov 2026

- [x] Site and Ads sitelink moved to Fri 20 Nov, 1pm to 5pm, Imperial Lexis Kuala Lumpur 7F (live 10 Nov).
- [ ] After 20 Nov: mark the event page and listings as past (or write the recap post, Keith's call).
- [x] Imperial Lexis KL showroom hours: 10am to 4pm, by appointment only (Keith, 11 Nov).
- [x] Google Ads copy moved to Imperial Lexis KL (11 Nov). Still says Bukit Bintang: "Contact Us" sitelink on the paused PMax Campaign #1 only.

## 12. Open house Display campaign checks (ID 24461928203), handed over 13 Nov 2026

- [x] **Mon 16 Nov evening** (checked 16 Nov, Ads "All time" to 16 Nov, GA4 9 to 16 Nov; Ads reporting lags a few hours):
  - Original 831439508058: 6,407 impressions, 451 clicks, 7.04% click rate, RM80.88, 38 WhatsApp-click conversions, 0 lead_form_submit. Challenger 831442878885: 5,270 impressions, 408 clicks, 7.74% click rate, RM64.44, 39 WhatsApp-click conversions, 1 lead_form_submit. Challenger leads on click rate by 0.7 points; not a meaningful gap yet (about 1.4 standard errors).
  - GA4 landing page /events/deepavali-open-house-2026/: 693 sessions (326 villa-price, 366 with no utm_content, which includes non-ad visits). Form starts on that page: 17 (8 villa-price, 9 none). lead_form_submit: 2 (1 villa-price, 1 none). Form errors: 29 events from 11 users (12 villa-price, 17 none); worth a look at the form.
  - lp_variant is not a registered custom dimension in GA4, so the split used page path + utm_content instead.
  - Spend RM145.32 of RM300 (campaign live since 13 Nov, about RM37 a day). On track for about RM293 by Fri 20 Nov.
  - Leads (Keith's corrected list, 16 Nov; in the lead-quality sheet rows 4 to 7): open house tally is 1 form + 1 OH20-EN-AD WhatsApp + 1 unknown, none responsive yet.
    - Fri 13 or Sat 14 Nov about 1am: WhatsApp, ref unknown (sender's messages disappear after 24 hours). Not responsive.
    - Sun 15 Nov 05:50: open house FORM registration (Web3Forms, lp_variant open-house, utm_campaign display-open-house-20nov, so Display ad). Not responsive.
    - Mon 16 Nov 5:48pm: WhatsApp Ref OH20-EN-AD (Display). Did not reply when asked for full name.
    - Not open house: Wed 11 Nov 5:47pm WhatsApp VIL-EN-AD (Search), junk, holiday-stay seeker (sheet row 4).
    - Second GA4 lead_form_submit (13 Nov 17:01, Cyberjaya): test submission, not a lead (Keith, 16 Nov). Closed.
  - Stop rule not triggered: 859 clicks but 2 registrations in GA4. Ages 55 to 64 left excluded; volume is not thin.
- [x] **Stop rule (Mon evening), not triggered 16 Nov** (1 confirmed form registration + 1 OH20-EN-AD WhatsApp): 150+ clicks with 0 registrations and 0 OH20-EN-AD → recommend pausing, and ask Keith first. Ages 55–64 are excluded; offer to add them back if volume is thin.
- Leads 19 Nov (Keith's Gmail + WhatsApp desktop, read 19 Nov; lead-quality sheet rows 9 to 13):
  - Open house: 1 form (3:08pm, Display villa-price) + 2 WhatsApp OH20-EN-AD (2:56pm, 3:19pm). None has replied to Keith's name request yet. Running open house tally: 2 forms + 3 OH20-EN-AD + 1 unknown.
  - Search VIL-EN-AD 3:49pm: **viewing booked**, Fri 20 Nov 10:30am, Imperial Lexis KL (business partner attends). First quality lead from Ads.
  - VIL-EN-WEB 9:55am (website, not an ad): honeymoon hotel seeker, junk.
  - WhatsApp showed "Syncing paused" on the Mac; messages Keith's phone hasn't synced may be missing.
- [x] **Mon 23 Nov: Search search-term review** (done 23 Nov, read-only, from the Ads export sheet and GA4 because Chrome was not connected; see ads/2026-11-campaign-plan.md "Search-term review (23 Nov 2026)". The 17 Nov junk lead came from the plain search "lexis hibiscus port dickson" matched to A's "hibiscus 2 port dickson". That hotel-name search took 59% of 16 to 22 Nov spend. Draft negatives wait for Keith's yes.) (Search - Nov 2026, 24444757086). Find which keyword brought the 17 Nov morning clicks to /rental-programme/ (junk lead RP-EN-AD, honeymoon hotel stay; see ads/2026-11-campaign-plan.md, 17 Nov). Both Search leads so far are holiday-stay seekers. Since then (17 Nov, Keith's yes): 52 more campaign negatives (list now 158, incl. "event"/"events") ; see campaign plan "Hotel-guest filter (17 Nov 2026)", c88ff7b. The stay/event note on the lead forms was removed the same day at Keith's request (5aef082), so judge leads after 17 Nov against the 158 negatives only. Draft negatives; Keith's yes before adding.
- [x] **Thu 19 Nov:** spend check against the RM300 total. RM37/day is an average, and Google can spend up to 2x on a day. Checked 19 Nov 6pm (Ads "All time" to 19 Nov, GA4 13 to 19 Nov, read-only):
  - Spend RM267.71 of RM300, RM32.29 left. By day: Sat 69.44, Sun 41.30, Mon 37.52, Tue 12.75, Wed 63.89, Thu 42.81 so far. **Likely to pass RM300**: the rest of Thu plus Fri to 2pm should land around RM300 to RM340 (ceiling about RM373 if Google spends 2x both days). Nothing changed; Keith to decide.
  - End date still 20 Nov 2026; ad schedule still Fridays 00:00 to 14:00, so ads stop Fri 2pm.
  - Per ad (which row is which ad is inferred from the 16 Nov figures, the ad ID column was not on screen): challenger 831442878885 villa-price 17,490 impressions, 1,090 clicks, 6.23%, RM127.61; original 831439508058 17,822 impressions, 1,085 clicks, 6.09%, RM140.10. A tie. Total 35,312 impressions, 2,175 clicks, 6.16%.
  - GA4 lead_form_submit on the open house page since 13 Nov: 5. 13 Nov (the known test), 15 Nov villa-price, **18 Nov x2 (one direct, one organic, not from the ad and not in Keith's lead list yet)**, 19 Nov villa-price. So 2 from the challenger ad, 0 traceable to the original, 2 non-ad. lp_variant is still not a registered GA4 dimension; split by page path + utm_content.
  - h2_form_error on that page: 302 events from 10 villa-price users (was 12 events on 16 Nov). A few people or a bot tapping Register repeatedly; look after the event.
  - Open: Keith's count of WhatsApp messages ending OH20-EN-AD (3 at the 19 Nov afternoon read).
  - Context for Thu 19 and Mon 23: Ads changes on 16 Nov (Keith's yes; see ads/2026-11-campaign-plan.md "Mid-run fixes (16 Nov 2026)"). 60 junk Display placements excluded (laifeed.com alone 153 clicks), so expect fewer, dearer Display clicks. Treat Display "conversions" as accidental WhatsApp taps; count only real WhatsApp messages and form registrations.
- [x] Open house form errors fixed, live 16 Nov (a56b6f7, Keith's yes). Cause: 9 of 11 users were in Android in-app browsers, which hide the "fill in this field" bubble, so empty Register taps did nothing visible. site.js now shows its own error under each field on all 13 lead-form pages; h2_form_submit fires only on a real send. For Thu 19: h2_form_error still counts Register taps with invalid fields.
- [x] Four event extras added to approved-facts.md §8 (13 Nov): organiser-arranged, source the organiser's 20 Nov poster.
