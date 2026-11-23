# hibiscus2.com Google Ads plan: Wed 11 Nov to Mon 30 Nov 2026

Prepared 9 Nov 2026 by the hibiscus2 chat for Keith. Nothing has been changed in Google Ads, on the website or in any budget. Ad copy: `2026-11-ad-copy.json` (checked for length and banned words).

## The main point

Last time, the ads mostly reached people booking a hotel stay, not villa buyers. Search-1 ran 11 to 31 Jul and spent RM1,037 on 304 clicks. About 70% of that money (roughly RM720) went on searches for the **existing** Lexis Hibiscus hotel ("lexis hibiscus port dickson", "lexis hibiscus", "hibiscus pd", "hotel lexis hibiscus"…). Searches for **Lexis Hibiscus 2** itself got only about 24 clicks (RM92). The "generic" ad group mostly reached people looking for Port Dickson homestays. Google also recorded no conversions, because tracking wasn't connected in July, so its automatic bidding was working blind.

For this run: aim at buyers, filter out hotel guests, and make every WhatsApp lead traceable to the ad that brought it.

## 1. Fix the existing campaign before Wednesday (must do)

| # | Change | Why |
|---|---|---|
| 1 | **Replace "Villas from RM774,000" with "From RM860,000"** in all 4 ads | Price is out of date; a wrong price in an ad is a policy and trust problem |
| 2 | **Remove "Rental paid to owners since 2006"** and **"A new landmark resort"** from the ads | Both are unconfirmed in approved-facts.md; the first reads as an income claim under Google's financial-services rules |
| 3 | **Start 11 Nov, end 30 Nov** (the campaign still has the old 31 Jul end date) | It won't serve otherwise |
| 4 | **Bidding: switch from "Maximise conversions" to "Maximise clicks" with a RM4 max CPC** | Only about 15 to 30 conversions are likely in 20 days, too few for Google to learn from. Last summer's average click cost RM3.41 |
| 5 | **Locations: add Selangor, Negeri Sembilan and Melaka** to KL, Johor Bahru and Penang. Set "Presence: people in or regularly in". Singapore is your call | KL city alone leaves out Petaling Jaya, Shah Alam, Subang and Seremban, where many buyers live |
| 6 | **Languages: English and Chinese** (and Malay if you want) | Needed for the Chinese ad group below |
| 7 | **Leave the Performance Max draft ("Campaign #1", RM115/day) switched off** | With no conversion history it would spend mostly on display and YouTube placements that don't bring buyers |
| 8 | Ad schedule 9am to 10pm daily (now 9am to 9pm) | People browse property in the evening |

**Budget suggestion: RM50 a day, about RM1,000 for the 20 days**, the same rate as July. The new ad groups are narrower, so the campaign may not spend all of it. That's fine: unspent budget isn't charged.

## 2. Keywords: four ad groups instead of the old mix

| Ad group | Keywords (phrase and exact) | Landing page | Max CPC |
|---|---|---|---|
| **A. Lexis Hibiscus 2** | lexis hibiscus 2 · lexis hibiscus 2 port dickson · lexis hibiscus 2 price · lexis hibiscus 2 for sale · lexis hibiscus 2.0 · hibiscus 2 port dickson · lexis hibiscus 2 showroom · lexis hibiscus 2 villa | /villas/ and /rental-programme/ (the split test) | RM5 |
| **B. Existing-resort searches, buyers only** | lexis hibiscus for sale · lexis hibiscus price · lexis hibiscus port dickson for sale · lexis villa for sale · lexis hibiscus property · [lexis hibiscus port dickson] (exact only) | /villas/ | RM2.50 |
| **C. Rental programme** | lexis hibiscus rental programme · lexis leaseback · hotel managed villa malaysia · resort villa for sale malaysia · port dickson villa for sale | /rental-programme/ | RM4 |
| **D. Chinese** | 大红花2.0 · 马来西亚大红花 · 波德申大红花 · lexis hibiscus 2 价格 · 波德申 别墅 出售 | /zh/villas/ | RM4 |

Remove the old "Generic - Property Location" keywords (they mostly matched homestay searches), and keep "Foreign Buyer Intent" paused.

**Negative keywords for the whole campaign** (add on day 1): hotel, booking, book, room, room rate, stay, staycation, promo, promotion, voucher, package, rm380, buffet, breakfast, check in, wedding, activities, things to do, homestay, chalet, airbnb, agoda, booking.com, trip.com, traveloka, for rent, sewa, job, jobs, career, vacancy, grand lexis, avillion, tasik villa, suntai, five palms, bohejiwa, the shorea, millennia, oe resort, guaranteed, guarantee, return, returns, roi, yield, investment, invest, grr, cashback, rebate, 保证, 回报, 投资.

Ad group B only also blocks: review, reviews, photos, map, contact, phone number, email, address. (These are kept off the campaign-wide list so a "lexis hibiscus 2 contact" search still shows ad A.)

Ad group B also gets ad copy that turns hotel guests away ("Buying, not booking a stay?"). People wanting a room won't click, so we don't pay for them.

## 3. New ad copy (ready to paste)

All of it is in `2026-11-ad-copy.json`: 15 headlines and 4 descriptions for each ad group, plus sitelinks and callouts. Every line is within Google's length limits. The banned-word check is clean; the only flag is "profit-sharing" in ad group C, which is approved wording for how the programme is structured.

Examples (ad group A):
- **Lexis Hibiscus 2 Port Dickson | Villas From RM860,000 | Private Pool in Every Villa**
- Own a 2-bedroom overwater villa with its own private pool. From RM860,000.
- Run day to day by Lexis Hotel Group under a 15-year rental programme. Ask for the terms.

Ad group B pins "Lexis Hibiscus 2: For Sale" in position 1 and "Buying, Not Booking a Stay?" in position 2, so every version of the ad says it.

Sitelinks: The Villas · Rental Programme · Book a Viewing · Open House 20 Nov (ends 20 Nov) · Lexis Track Record · 中文.
Callouts: Private Pool Every Villa · Run by Lexis Hotel Group · 15-Year Rental Programme · 10 Owner Nights a Year · Showroom Open 10am-4pm · Agent REN 51947.
Also add a price asset ("From RM860,000") and a call asset (+60 12-297 0362, 10am to 4pm).

No percentages, returns, "guaranteed" or "investment" anywhere, in the ads or the keywords.

## 4. Split testing: one test, kept simple

20 days at about RM50 a day buys roughly 250 to 300 clicks. That's enough for **one** test to point a direction, not to prove a winner. Copy tests (headline A vs B) need thousands of impressions per version, so let Google rotate the 15 headlines.

**The test: which landing page brings more buyers who message?**
- Ad group A gets two identical ads. Ad 1 goes to /villas/, Ad 2 to /rental-programme/.
- Set ad rotation to "Do not optimise: rotate ads indefinitely" so each gets half the traffic.
- Judge on WhatsApp messages actually received and their quality in the lead sheet, not clicks or click rate.
- Why this test: the one closed deal so far came from the rental-programme page (lesson L1). If the programme page wins again, that's the second sign, and it decides the next campaign's landing page.

The second comparison comes free: **cost per WhatsApp message by ad group** (A Lexis Hibiscus 2, B existing-resort buyers, D Chinese). It tells us whether the existing-resort traffic is worth paying for at all.

## 5. Landing page changes (staging first, your yes before live)

In order of value, all small:

1. **A reference code in each WhatsApp pre-fill message** (test h2-T04), for example "Hi, I'd like villa pricing for Lexis Hibiscus 2. (Ref: V-AD)". The code shows the page and whether the visitor came from an ad. Today a WhatsApp click is all we see; with the code, every message in your phone says where it came from. This is the most useful change for judging lead quality. About an hour of work, done before Wednesday.
2. **Remove the unconfirmed claims on /villas/ and /rental-programme/**: "1,734 rooms", "largest ballroom in Negeri Sembilan", "GDV RM1.6 billion", "80 acres", "rental paid since 2006". Google's ad review checks landing pages too, and approved-facts.md marks all of these as unconfirmed. Alternatively, confirm them and I'll keep them.
3. **Add the six-answer FAQ** (built today for the homepage) near the top of /villas/, with the price, the developer and the pool. Buyers from ads get the basics without scrolling.
4. **Deepavali Open House strip** on both landing pages until 13 Nov ("Visit us Friday 13 Nov, 1 to 4pm, Bukit Bintang Showroom"). It gives ad visitors a date to act on.
5. Optional, bigger: page speed. Mobile scores are about 67 because the styles load as a script. Fixing it takes 1 to 2 days, so leave it until after this run.

## 6. Measuring lead quality

- Google Ads counts "hibiscus2 (web) whatsapp_click" and "lead_form_submit" as conversions (set up 21 Oct). A WhatsApp click isn't a message, so the real measure is your lead sheet.
- 13 Nov (GA4 programme chat, Keith's yes): GTM-P35VKVXV version 6 adds one GA4 tag, `form_submit`, on the existing lead_form_submit trigger, for the common monthly report only. It is not imported into Ads. The Ads conversions, triggers and the h2_form_* funnel are unchanged. GA4 Enhanced measurement "Form interactions" was turned off on property 544930042, so Google's automatic form_start/form_submit no longer fire on submit clicks. No key event or Ads import used them. Removing GTM altogether: not before about 27 Nov (landing-page test), and only with identical event names.
- For every WhatsApp or form lead from 11 to 30 Nov, add a row with the Ref code and the stage it reached (Replied → Viewing booked → Booked).
- I check the search terms on Thu 12 Nov, Mon 16 Nov and Mon 23 Nov and add negatives. The Monday marketing-loop report covers the rest.
- Judge the run over 4 to 8 weeks (lesson L2): viewings booked by mid-January matter more than leads in November.

## 7. Who does what

| Step | Who |
|---|---|
| Approve this plan (or tell me what to change) | Keith |
| WhatsApp ref codes and the landing page fixes on staging; you approve, then live | hibiscus2 chat |
| Paste the new ads, keywords, negatives and assets into Search-1, left **paused** | hibiscus2 chat, if you say yes (or you do it from the JSON) |
| Set budget, dates and bidding, then switch the campaign on | Keith (budget and spend stay your decision) |
| Search-term checks 12, 16 and 23 Nov | hibiscus2 chat |

## Status, 10 Nov 2026 (loaded into Google Ads, campaign still paused)

Done in Search-1 by the hibiscus2 chat, with Keith's yes ("Yes, load paused"):
- 54 campaign-wide negative keywords (section 2), plus 8 on ad group B (review, reviews, photos, map, contact, phone number, email, address).
- New ad groups A (9 keywords; two ads: /villas/ and /rental-programme/ for the landing-page test), B (6 keywords; headlines 1 and 2 pinned), C (5 keywords), D (5 Chinese keywords; /zh/villas/). All copy as in `2026-11-ad-copy.json`. Google's AI-suggested headlines and sitelinks were replaced or removed.
- Old ad groups (Brand, Generic, Ownership, Foreign Buyer Intent) paused; their old ads with "RM774,000" no longer serve.
- 6 sitelinks and 6 callouts at campaign level. All new ads and assets were "under review" at the time of loading.

Still Keith's (not changed): start/end dates (old 11–31 Jul), budget (RM50/day), bidding (still "Maximise conversions"), locations (KL, JB, Penang, Kuching, Bintulu only), language (English only, so ad group D will not show to Chinese-language users until Chinese is added), ad rotation, ad schedule, campaign goal ("No goal selected"), and switching the campaign on.
Remove the "Open House 13 Nov" sitelink after 13 Nov (hibiscus2 chat, at the 16 Nov check).

## Status, 10 Nov 2026 (later): new campaign with a fixed RM1,000 total budget

Keith chose a campaign total budget (Google: "you will never be charged more than your total budget") instead of a daily budget, which can overshoot (up to 2x a day; monthly cap 30.4x daily). Total budgets only work on new campaigns, so a new campaign was built:

- **"Search - Nov 2026 (RM1,000 total)"** (campaign ID 24444757086): Search network only (no search partners, no Display), Maximise clicks with a RM4 max CPC, campaign total budget RM1,000, 11 to 30 Nov 2026, 9am to 10pm daily, ads rotate evenly, AI Max and its text/URL options off, conversion goal Contacts only (WhatsApp click + form), languages all.
- Locations: Kuala Lumpur, Selangor, Negeri Sembilan, Melaka, Johor, Penang (states), presence only.
- Ad groups A (two ads: /villas/ and /rental-programme/), B, C, D with the same keywords and copy as in Search-1; 54 campaign negatives plus B's 8; the 6 new sitelinks and 6 callouts. The old sitelinks (with RM774,000) were not attached.
- **Status: paused.** Search-1 and the Performance Max "Campaign #1" are also paused and should stay paused.

To start: Keith switches "Search - Nov 2026 (RM1,000 total)" on (campaign status: Enable). Remove the "Open House 13 Nov" sitelink after 13 Nov.

**Switched on 10 Nov 2026 with Keith's yes ("Yes, switch it on").** "Search - Nov 2026 (RM1,000 total)" is Enabled and starts serving 11 Nov; Search-1 and Campaign #1 remain paused. Checks: 12, 16 and 23 Nov search terms; remove the Open House sitelink after 13 Nov.


## Open House moved (10 Nov 2026)

The Deepavali Open House moved to Friday 20 Nov, 1pm to 5pm, Imperial Lexis Kuala Lumpur, 7th floor. With Keith's yes ("Yes, both"), the sitelink asset was edited for both campaigns: "Open House 20 Nov" / "Deepavali property open house" / "Fri 1pm-5pm, Imperial Lexis KL", same URL, with an asset end date of 20 Nov 2026, so it stops by itself and no longer needs removing at the 16 Nov check. Status after save: under review. The website strips on /villas/ and /rental-programme/ (EN and ZH) now hide after 20 Nov.

## Showroom moved (11 Nov 2026)

The Bukit Bintang Showroom is no longer available; the KL viewing venue is now Imperial Lexis Kuala Lumpur, Level 7, by appointment (hours not yet confirmed). With Keith's yes ("Yes, both"), in "Search - Nov 2026 (RM1,000 total)": the headline "Bukit Bintang Showroom Visit" became "Viewings at Imperial Lexis KL" in ads A (both), B and C; the showroom descriptions in A, B, C and D now name Imperial Lexis Kuala Lumpur; all 5 ads saved with "no policy issues". Sitelink "Book a Viewing" now reads "Imperial Lexis Kuala Lumpur" / "Level 7, by appointment"; callout "Showroom Open 10am-4pm" became "Viewings by Appointment" (both under review). Left as is: the "Contact Us" sitelink on the paused Performance Max campaign (Campaign #1), which still says Bukit Bintang; fix it before that campaign is ever re-enabled.

Update 11 Nov (Keith: no need to mention Level 7 in ads): the "Book a Viewing" sitelink line 2 is now "10am to 4pm, by appointment" (was "Level 7, by appointment"). No other ad text mentions Level 7.

## First lead check and draft negatives (11 Nov 2026)

**Lead:** first WhatsApp lead "Ref: VIL-EN-AD" (5:47pm, 11 Nov) was not qualified (Keith). The person used the /villas/ "book a viewing and get villa pricing" pre-fill but wanted a holiday stay; declined once told it is a villa for sale with a showroom viewing. Logged in the hibiscus2 lead-quality sheet (row 4): Google Ads, Junk, "Wrong project", note says holiday-stay seeker.

**Search terms, day 1 (11 Nov, campaign total):** 21 clicks, RM45.32, 2 conversions. 34 terms shown, 2 clicks hidden by Google.
- Biggest spender: "lexis hibiscus port dickson" (exact, ad group B): 9 clicks, RM21.30, both conversions. This is the existing hotel's name, so most of these searchers are hotel guests; the lead above probably came from here. Negatives cannot fix that; it is what the B ad copy ("Buying, Not Booking a Stay?") is for.
- Clearly hotel-guest terms that got clicks: "大 紅花 飯店" (Hibiscus hotel/restaurant, D, RM1.69), "lexis hibiscus port dickson restaurant" (A, RM1.55), the resort's street address (A, RM2.14).
- Hotel-guest terms with impressions only: room-type names ("executive pool villa", "water chalets", "tower block"), "facilities", "大红花酒店", "port dickson 大红花酒店".
- Already blocked and working: hotel, booking, room, stay, staycation, homestay, agoda and the rest of the 54 (none of them appear in the report).

**Draft negatives, campaign-wide, broad match (NOT added; waiting for Keith's yes):**
- English: restaurant, restaurants, dinner, lunch, food, holiday, vacation, getaway, honeymoon, family trip, per night, night, rooms, rates, chalets, water chalet, executive pool villa, tower block, facilities, kids, theme park, jalan pantai
- Malay: cuti, percutian, bercuti, bilik, menginap, penginapan, harga bilik, makan, kolam renang awam
- Chinese: 酒店, 饭店, 飯店, 住宿, 订房, 訂房, 房价, 餐厅, 度假, 自助餐

Not proposed: "price"/"prices" (buyers ask for villa prices too) and "resort" (part of the brand searches). Why "rooms", "chalets": Google negatives do not match plurals, so "room" and "chalet" already in the list miss them.

**Watch at the 16 Nov check:** if more ad-group-B leads turn out to be holiday seekers, consider pausing B (it took 47% of day-1 spend).

**Added 11 Nov 2026 with Keith's yes ("Yes, add them"):** all 41 draft negatives above, campaign level, broad match, on "Search - Nov 2026 (RM1,000 total)". Negative list now 103 (95 campaign + 8 on ad group B). Google confirmed "Your negative keywords were created."

## Ad copy rewrite (13 Nov 2026)

A four-reviewer review (CoS: ChatGPT, Fable, Sonnet, Haiku) is in `ads/reviews/`. The rewrites are Fable's, and the exact lines are in `ads/reviews/2026-11-13-change-sheet.md`. Keith approved "Yes, all four" in the CoS chat, then "Yes, apply them" in this chat. Every line was length-checked and scanned for banned words before saving. Google reviewed each saved ad and found "no policy issues".

- **Ads 2 and 3 (group A):** before the edit, they were already identical (same 15 headlines, 4 descriptions and sitelinks, no pins). Only the final URL and display path differed. Both now carry the same new "for sale" copy, with no pins. **The landing-page test restarts on 13 Nov 2026**; compare /villas/ and /rental-programme/ from this date only.
- **Ad 1 (group B):** rewritten. Pinned to position 1: "Lexis Hibiscus 2: For Sale" and "Lexis Hibiscus 2 Villa Sales". Pinned to position 2: "Buying, Not Booking a Stay?", "Villas to Buy, Not Hotel Rooms" and "For Buyers, Not Hotel Guests". "Book" became "Arrange". The operator and programme headlines were removed. The editor's Ad Strength estimate moved from Poor to Average.
- **Ad 5 (group C):** the keyword "hotel managed villa malaysia" was **paused**, not removed. The campaign-wide negative "hotel" blocked it, and a campaign negative can't be exempted for one ad group. Copy rewritten with "for sale" lines; "furnished" removed (not in approved-facts.md); description 1 uses "For villa owners: …" because the facts don't say whether joining the programme is automatic.
- **Ad 4 (Chinese):** not changed. The new lines wait for a native-speaker check (see the change sheet).
- Ad Strength in the list shows "Pending" for all four edited ads straight after saving; re-read it on the next check.
- Keith, 13 Nov, after this was applied: the word "booking" can draw hotel guests. With his yes ("Yes, apply both"), ad 1 headline "Buying, Not Booking a Stay?" became "For Villa Buyers Only" (still pinned to position 2), and description "Not hotel bookings. We sell villas at Lexis Hibiscus 2, run by Lexis Hotel Group." became "For villa buyers only. We sell new villas at Lexis Hibiscus 2, run by Lexis Hotel Group." Saved with no policy issues. No line in ad 1 now contains "book".

## Open house Display campaign (13 Nov 2026)

Keith, 13 Nov: the agent's Eventbrite and Eventsize listings got 17 registrations, so promote the open house with Display banners too. Keith approved **RM300 in total** ("Yes, RM300 total"), with the campaign ending 20 Nov.
- Banners: `ads/creative/2026-11-open-house/` (1200x1200 and 1200x628, built from the Lexis Hibiscus 2 render, labelled "Artist's impression", without the "change of date" notice).
- Landing page: /events/deepavali-open-house-2026/, live 13 Nov with Keith's yes. It has a registration form, and a registration counts as lead_form_submit with lp_variant open-house. WhatsApp messages carry Ref OH20-EN-AD/WEB.
- Eventbrite listing (agent's): it still says Pavilion Tower, Bukit Bintang, drop-in until 4pm, and "investment information". Flagged to Keith; the agent should fix it there.
- **Published 13 Nov 2026** (in Keith's Chrome; the in-app pane shows an ad-blocker wall for Display): "Display - Open House 20 Nov (RM300 total)", campaign ID 24461928203, objective Leads.
  - Dates 13 to 20 Nov. RM37/day, so at most about RM296 over 8 days. Bidding: Maximise clicks, because a new campaign has no conversion history.
  - Locations: Federal Territory of Kuala Lumpur and Selangor, presence only. Languages: English, Malay, Chinese (simplified).
  - Audiences: in-market Residential Properties (For Sale), Houses, Apartments and New Apartments (For Sale). Optimised targeting is OFF.
  - Excluded: All Apps (mobileappcategory::69500). The campaign is not otherwise limited to websites.
  - One responsive display ad: the two banners. Headlines: Property Open House, 20 Nov / Lexis Hibiscus 2 Open House / Free Entry, Imperial Lexis KL / Villas for Sale From RM860,000 / Fri 20 Nov, 1pm to 5pm. Long headline: "Lexis Hibiscus 2 Property Open House: Fri 20 Nov, 1pm to 5pm at Imperial Lexis KL". Two descriptions, as in the creative notes.
  - Status after publishing: Eligible (Learning); the ad is under Google review.
- **Changes 13 Nov 2026 evening** (Keith's yes in the review chat: "Go ahead with all three, staging first"; review in `ads/reviews/2026-11-13-open-house-comparison.md`). Each change below was made in Keith's Chrome and saved:
  - The original ad passed review: **Eligible**.
  - Bidding: Maximise clicks with a **max CPC bid limit of RM1.00**.
  - Ad rotation: **Do not optimise: rotate ads indefinitely** (for the banner test).
  - Frequency: **3 impressions per user per day**, whole campaign.
  - Final URL suffix: `utm_source=google&utm_medium=cpc&utm_campaign=display-open-house-20nov`. This marks iPhone clicks without a gclid (gbraid/wbraid) as ads, so their WhatsApp messages carry Ref OH20-EN-AD.
  - Content exclusions: **Below-the-fold**, **Content suitable for families**, Parked domains (already on). The Games type shows as inactive for this campaign, so it isn't set.
  - Ad schedule: Mon to Thu and Sat to Sun all day, **Fri 00:00 to 14:00** (schedules repeat weekly, so today, Fri 13 Nov, also stops at 2pm). Ads stop at 2pm on the event day.
  - Conversions checked, unchanged: the primary lead actions (Lead form - Submit, hibiscus2 (web) lead_form_submit, whatsapp_click) already count **One** per click, so thank-you page reloads can't inflate them.
  - **Second responsive display ad (challenger)**: images `ads/creative/2026-11-open-house-variants/villaprice-1200x1200.png` and `-1200x628.png` ("Private-Pool Villas From RM860,000", villa render, "Register Free"). Same 5 headlines and long headline as the original ad. Descriptions: "Free admission. Property presentation and one-to-one consultation at Imperial Lexis KL." and "Fri 20 Nov 2026, 1pm to 5pm. Imperial Lexis Kuala Lumpur, 7th floor. Free admission." (the second may differ from the original's). Final URL: /events/deepavali-open-house-2026/?utm_content=villa-price; the original ad has no utm_content and is the control. Status: under review.
  - Not changed: locations (KL + Selangor), audiences, languages, budget, end date. The Search sitelink was already "Open House 20 Nov" (10 Nov).
  - Read results: on Mon 16 Nov evening, compare CTR per ad, then form starts (GA4 h2_form_start by utm_content), then registrations. Stop rule: 150+ clicks with no registrations and no OH20-EN-AD WhatsApp messages means pause. Check total spend on Mon 16 and Thu 19 Nov (RM37 is an average, not a cap).
- **Landing page v2 on staging** (13 Nov): https://open-house-v2.hibiscus2.pages.dev/events/deepavali-open-house-2026/ (branch `open-house-v2`, noindex). It has a villa hero, a 2-field form near the top (Name + WhatsApp, optional arrival time including "can't come on Friday"), a host row (Joe Wong, REN 51947), a map link, and a fold-out note for the old date. The thank-you page adds calendar (Google + .ics), directions and share. **Not live:** it needs Keith's yes before merging to main.
- **Deepavali banners, 13 Nov 2026 evening** (Keith: banners should match the 20 Nov event flyer's Deepavali look; "Yes, swap both"). New pairs in `ads/creative/2026-11-open-house-deepavali/` (HTML source + PNG). Sunset sky and purple, gold date box, "Light Up Your Future", Deepavali Edition, and the hibiscus, lanterns, diyas and mandala cut from Keith's flyer. No LEXIS logo, no change-of-date wording, "Artist's impression" on every render. Scan clean.
  - Original ad (ID 831439508058): images replaced with `deepavali-event-1200x1200.png` / `-1200x628.png`.
  - Challenger (ID 831442878885): images replaced with `deepavali-villaprice-*`. Description 2 changed to match the original's ("Private-pool villas at Lexis Hibiscus 2, Port Dickson. Reserve a time on WhatsApp."), so the image is now the only difference.
  - After saving: one ad Eligible, one Pending / under review.
- **Landing page v3 on staging** (13 Nov evening): https://open-house-v3.hibiscus2.pages.dev/events/deepavali-open-house-2026/ (branch `open-house-v3`). Keith asked for better UI/UX, Eventbrite-like content and Deepavali elements in the hero. It has a festive hero in the flyer's style; overview ("Celebrate Deepavali with us", buyers or just curious); good-to-know tiles (4 hours, in person, free, villas from RM860,000); the 2-field form beside the overview (first on phones); what-to-expect cards; villas at a glance; location with a Google map and driving/transit/walking links; an organiser card (Joe Wong, REN 51947); a closing CTA. Hero reworked into a purple two-column design after Keith said the first version "looks very strange". **LIVE 13 Nov evening** with Keith's yes (main 51306d4, deploy_check 47/47).
- **Landing page v4 LIVE, 13 Nov evening** (Keith: base the hero on the Eventbrite banner; then "Yes, put it live"). The hero is the top half of the original poster artwork (`events/202611 Deepavali/`, 1254px), saved as `images/open-house-hero-art.jpg/.webp` (sunset, resort, lanterns, Lexis Hibiscus 2 logo, "Light Up Your Future"). Beside it, a purple panel with a gold-framed DATE / TIME / VENUE box, a FREE ADMISSION badge, Register Free and WhatsApp buttons. No change-of-date box. A screen-reader H1 carries the title. main 2f002e2, deploy_check 47/47.
- **Hero strip LIVE, 13 Nov evening** (Keith: put the 4 what-to-expect items in the hero if not too packed; "Yes, put it live"). A strip with gold-ring icons sits along the bottom of the poster artwork: Exclusive Property Presentation / One-to-One Consultation / Refreshments & Festive Treats / Complimentary Deepavali Sweet Gift. Desktop: over a purple fade. Phone: a band under the picture. main 5e3c003, deploy_check 47/47.
- **Ages, 13 Nov evening** (Keith: "exclude 18 - 24, and exclude age 55 and above"). Ad group 1 excludes **18–24, 55–64 and 65+**. Still on: 25–34, 35–44, 45–54 and Unknown. Gender and parental status are untouched (everyone). Remarketing isn't possible: the account's only hibiscus2 visitor lists are too small or incompatible for Display.

## Mid-run fixes (16 Nov 2026)

Review in the open house review chat (Ads "All time" to 16 Nov). Keith approved: "Yes, apply all four". Every change was made in Keith's Chrome and checked after saving.

**Open house Display (24461928203):** 948 clicks, RM149.95, 83 "conversions". Real results: 2 form registrations and 1 OH20-EN-AD WhatsApp message (plus 1 of unknown source). The conversions are mostly accidental WhatsApp-button taps. 98% of clicks came from phones, and the top placements were made-for-ads, game and kids' sites at about RM0.16 a click (laifeed.com alone had 153 clicks).
- **Excluded at campaign level: the 60 placements with 3+ clicks.** Together they had 540 of the 807 site clicks: laifeed.com, mojok.co, taboolanews.com, econozi.com, edujobly.com, vivoraclinic.com, poki.com, fflivegame.com, toysegg.com, gamecooo.com, easyjoyvideo.com, lsmagazineimg.com, mealsav.com, thekadiclinic.com, epiczoomer.com, pipajam.com, toh5.com, lakakids.com, babojoy.com, arcadenivo.com, lagged.com, nexorablogs.com, zombieknocksdoor3d.com, newssprint.cc, yeme.com, ulockpic.com, primeerpcrmfinance.com, beautylisher.com, beautyadvicehub.com, penginapan.net, rabigame.fun, 4d4d.co, cookingbyesha.com, littleyardgames.com, minigame.beer, maimai.pro, shyunduangame.com, xonxgame.com, therainbowhub.com, gamespeppa.com, myresipi.com, eatopiablog.com, yapigames.com, nikomu.com, topgamesoffline.com, yasobe.com, lemon-game.com, ieasygame.com, palminstant.com, minigame.com, goodnftgame.com, hkminih5game.com, motivation-letter.net, mzgen.com, sestalgames.com, mymobilesbd.com, myfunmax.com, ringtonethai.mobi, job3b.com, linktr.ee. The exclusion list now has 61 entries (with All Apps).
- The "Games" topic can't be excluded in this campaign (Google shows it greyed out), so it isn't set.
- Expect fewer and dearer clicks from here; that's intended. Not changed: budget, CPC cap, schedule, ads.
- Open: 29 h2_form_error events from 11 users on the open house form (GA4, 9–16 Nov). Check the form on staging.

**Search - Nov 2026 (24444757086):** RM302.40, 170 clicks, 17 WhatsApp-click conversions. One Search lead is logged in the lead sheet, and it was junk (a holiday-stay seeker). Ad group B took RM160 and A took RM135. C (rental programme) had 4 impressions and D (Chinese) RM7.
- **Paused** the keyword [lexis hibiscus port dickson] (ad group B, exact): RM135 and 77 clicks on the existing hotel's name. The other B keywords stay on.
- **Ad group A negatives (exact):** [lexis hibiscus], [hibiscus port dickson], [port dickson hibiscus]. The phrase keyword "lexis hibiscus 2.0" was matching these hotel searches as close variants, which cost about RM71.
- No change to C or D (too little search volume to act on). Compare the /villas/ and /rental-programme/ ads in group A at the Mon 23 Nov check.

## Second junk Search lead (17 Nov 2026)

WhatsApp "Ref: RP-EN-AD" at 10:56am on 17 Nov (the /rental-programme/ pre-fill, so a Search ad): wanted a honeymoon hotel stay 17 to 19 Nov "dalam bajet". Not qualified (Keith). Logged in the lead-quality sheet (row 8): Google Ads, Junk, Wrong project. This came after the 16 Nov mid-run fixes, and "honeymoon" is already a campaign negative, so the search was probably a hotel-name search that still matches. Both Search leads so far are holiday-stay seekers. Check at the 23 Nov search-term review which keyword brought the 17 Nov morning clicks to /rental-programme/.

## Hotel-guest filter (17 Nov 2026)

From the CoS chat (team-building and honeymoon enquiries from people who think the site is the Lexis Hibiscus hotel). Keith approved "Yes, both" in the open house review chat. No new site and no hotel content (Keith).
- **52 campaign-level broad negatives added** to "Search - Nov 2026" (the list went from 106 to 158): team building, teambuilding, corporate, company trip, retreat, family day, conference, meeting, seminar, function room, ballroom, annual dinner, gathering, birthday, anniversary, event, events, suite, suites, spa, premium pool villa, executive villa, activity, photos, pictures, review, reviews, official website, website; MS bina pasukan, hari keluarga, lawatan syarikat, percutian syarikat, majlis, mesyuarat, kenduri, bulan madu, acara; ZH 团建, 团队建设, 公司旅游, 会议, 蜜月, 婚礼, 活动, 水疗, 套房, 官网, 官網; JA ホテル, 宿泊, 予約. Hotel, booking, room, stay, package, staycation and honeymoon were already blocked. The search terms for 3–16 Nov had no literal team-building or honeymoon searches; hotel-guest terms seen there included imperial/presidential suite, premium pool villa, spa, photos and reviews.
- "event"/"events" may also block someone searching for the open house until 20 Nov. Keith approved the list as shown.
- **Website:** every lead form (13 pages, EN/MS/ZH/JA) now starts with "Looking to book a stay or event? Please contact the Lexis Hibiscus resort directly." There's no link, because approved-facts.md has no hotel contact. Live 17 Nov with Keith's yes (commit cf1afe9), after staging.
- **Note removed, 17 Nov** (Keith: the line confuses hotel seekers into thinking the form is for booking; "Yes, remove it live"). Removed on staging first, then live (commit 5aef082). The 52 negatives stay.

## Search-term review (23 Nov 2026)

Scheduled read-only check. Nothing was changed in Google Ads. **Source note:** Keith's Chrome extension was not connected, so the Ads screen could not be opened. Figures come from the weekly Ads export sheet (Google Ads script, run Mon 23 Nov 05:00, covers 16 to 22 Nov) and Google Analytics (GA4, read-only, Asia/Kuala_Lumpur time). Today's (23 Nov) spend is not included. GA4 counts visits, not clicks, so its numbers run a little under Ads.

**Main finding:** the plain hotel name "lexis hibiscus port dickson" is still the biggest cost. 16 to 22 Nov: 111 of 187 clicks and RM164 of RM278 (59%). Pausing the exact keyword in B on 16 Nov did not stop it; Google now matches the same search through other keywords:
- Ad group A: 63 clicks, RM95.07, through the phrase keywords "hibiscus 2 port dickson" and "lexis hibiscus 2.0" (Google treats the hotel name as a close variant).
- Ad group B: 48 clicks, RM68.99. About 9 were on 16 Nov before the pause; the rest came through "lexis hibiscus price".
- The three A exact negatives from 16 Nov ([lexis hibiscus], [hibiscus port dickson], [port dickson hibiscus]) work: no A visits on those terms after 16 Nov. The full name [lexis hibiscus port dickson] was not on that list.

**By ad group, 16 to 22 Nov (search-terms report):**

| Ad group | Impressions | Clicks | Cost | Conversions (WhatsApp taps) |
|---|---|---|---|---|
| A. Lexis Hibiscus 2 | 747 | 107 | RM161.51 | 14 |
| B. Existing resort, buyers only | 1,022 | 80 | RM116.14 | 3 |
| C. Rental programme | 6 | 0 | 0 | 0 |
| D. Chinese | 27 | 0 | 0 | 0 |

(The keyword report shows a little more: C had 3 clicks, RM5.39, on "port dickson villa for sale" with the search terms hidden by Google; campaign total for the 7 days RM309.48, 210 clicks, 19 conversions.)

Top terms with clicks: A "lexis hibiscus port dickson" 63 clicks RM95.07 (10 conv); B "lexis hibiscus port dickson" 48, RM68.99 (1); B "hibiscus port dickson" 15, RM21.94 (2); B "lexis hibiscus" 4, RM6.83; A "lexis hibiscus port dickson 2" 4, RM6.72; A "lexis hibiscus 2 port dickson" 5, RM6.21; B "port dickson hibiscus" 4, RM5.89; A "lexis hibiscus 2" 4, RM4.95. Real project-name searches (with "2") were only about 17 clicks, RM23.

**17 Nov junk lead (RP-EN-AD, 10:56am):** GA4 shows one ad visit landing on /rental-programme/ that morning, in the 10am hour, with a WhatsApp tap on that page. Search: **"lexis hibiscus port dickson"**. Keyword: "hibiscus 2 port dickson" (phrase, ad group A), rental-programme ad. So the honeymoon enquiry came from a plain hotel-name search matched to a project-name keyword.

**19 Nov good lead (VIL-EN-AD, 3:49pm, viewing booked):** probably the /villas/ WhatsApp tap in the 2pm hour, search "hibiscus port dickson", keyword "lexis hibiscus price" (B). Not certain: no /villas/ tap is recorded in the 3pm hour. So the one good lead may also have started from a hotel-name search.

**A's two ads, 16 to 22 Nov (GA4 visits):** /villas/ 77 visits, 5 contact taps; /rental-programme/ 56 visits, 8 taps. Real leads: villas ad 1 junk (11 Nov); rental ad 1 junk (17 Nov). Too few to pick a winner.

**Other hotel-guest terms that got clicks:** photos (2), premium pool villa (2), "no tel" (1), all on 16 Nov before the 17 Nov list of 52. After 17 Nov only one-offs: "lexis hibiscus port dickson beach" (21 Nov), "www lexishibiscus com" (22 Nov), "sky pool villa lexis hibiscus" (20 Nov), "lotus hibiscus port dickson" (22 Nov). The 158 negatives are doing their job; no hotel, booking, room, stay, honeymoon or team-building terms appear.

**Spend:** RM562.05 of RM1,000 to 22 Nov (12 days, about RM50 a day); RM437.95 left for 23 to 30 Nov, on pace to finish near RM960.

**Leads (lead-quality sheet, 12 rows, last entry 19 Nov):** 3 from Search ads: 2 junk holiday-stay seekers (11 and 17 Nov), 1 viewing booked (19 Nov). Ads counted 35 conversions over the same 12 days; they are WhatsApp taps, not messages.

**Recommendation:** block the plain hotel name across the whole campaign as exact negatives (set 1 below). It frees about RM23 a day. Expect daily spend to fall well under RM50 and the RM1,000 not to be fully used, because true "Lexis Hibiscus 2" searches are few. Trade-off: the 19 Nov viewing probably came from a short hotel-name search in B ("hibiscus port dickson"), so set 1 leaves B's short variants running.

**Draft negatives (NOT added; waiting for Keith's yes):**
1. Campaign level, exact match: [lexis hibiscus port dickson], [port dickson lexis hibiscus], [hibiscus lexis port dickson], [the lexis hibiscus port dickson], [lexis hibiscus pd], [pd lexis hibiscus], [hibiscus lexis pd]. (Negatives do not match word order or close variants, so each order is listed.)
2. Ad group A only, exact match: [hibiscus lexis], [hibiscus pd], [pd hibiscus], [lexis hibiscus resort], [hibiscus resort port dickson].
3. Campaign level, broad: beach, pantai, gym, wifi, menu, new year, rate, lokasi, location, www, http, lexishibiscus, lexishibiscuspd, 度假村, 渡假村. ("rates" is already there but not "rate"; "度假" is there but does not catch "度假村".)

Not proposed: "sky pool" (Lexis Hibiscus 2 has sky pool suites), "floor plan", "apartment", "private pool" (buyers may search these), and contact/tel/map at campaign level (kept off so "lexis hibiscus 2 contact" still shows ad A).
