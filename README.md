# hibiscus2.com

**Status (30 Nov 2026):** live. Footer "investment" wording removed, Malay pages link to Japanese, contact descriptions no longer offer email; starting price updated to RM860,000; internal PENDING-ITEMS.md moved out of the public site folder; new Events section at /events/ (October Fest showroom day and MAPEX 2026 Melaka posts, English only), Events in the top menu and a Latest News row on the home page (all deployed 20 Oct). Deepavali Property Open House post (13 Nov 2026) live 21 Oct. "The Lexis Track Record" series: index at /lexis-track-record/ and Part 1 on Lexis Hibiscus Port Dickson live 22 Oct (research in research/lexis-series/). Header menu now collapses below 1024 px. Menu item 'Events' is now 'News' (/news/ lists events and the Track Record series), live 22 Oct. Also live 22 Oct: hibiscus2.pages.dev noindex (_headers), RealEstateAgent/WebSite structured data, llms.txt, lead-form funnel events (h2_form_view/start/field/error/submit/abandon; GTM tag published 22 Oct as v4/v5, GA4 custom dimensions added; "Lead form funnel" report saved in GA4 Explore 25 Oct), optional 'When are you planning to buy?' on EN forms, and 'Who stays at Lexis resorts' in Track Record Part 1. Ads tracking (21 Oct): WhatsApp clicks and form submissions import from GA4 as Primary conversions (see PENDING-ITEMS §8). Homepage FAQ (6 answers, FAQ markup, EN + ZH) and new titles (ZH leads with 马来西亚大红花2.0) live 9 Nov (marketing-loop test h2-T01). Ads landing pages updated 10 Nov: WhatsApp messages end with a ref code (PAGE-LANG-AD/WEB, e.g. "Ref: VIL-EN-AD"), unconfirmed claims (1,734 rooms, largest ballroom, GDV, 80 acres, rental since 2006, 10.2m guests) removed in 4 languages, villas quick facts and a Deepavali strip that hides after 13 Nov. Ads plan for 11–30 Nov in ads/; new campaign "Search - Nov 2026 (RM1,000 total)" enabled 10 Nov, runs 11–30 Nov with a hard RM1,000 total (Search-1 and the PMax campaign paused). Track Record Part 1 live 10 Nov with an animated guest-ratings panel (Google 4.7 from 33,243 reviews, Agoda 8.4, Booking.com 8.7; read 10 Nov 2026, re-check quarterly) and a guest-numbers timeline; site.js has a count-up helper ([data-count]). /villas/ ratings card drafted for ~18 Nov (research/lexis-series/review-ratings-2026-11.md). Deepavali Open House moved to Fri 20 Nov, 1pm to 5pm, Imperial Lexis Kuala Lumpur 7F: event page (EventRescheduled schema, new poster), home, news, events and the EN/ZH landing-page strips (hide after 20 Nov) live 10 Nov; Ads sitelink updated to "Open House 20 Nov" with end date 20 Nov. Bukit Bintang Showroom closed: KL viewings now at Imperial Lexis Kuala Lumpur, Level 7, by appointment, sitewide in 4 languages (live 11 Nov; the 16 Oct October Fest post keeps its original venue) and in the Nov Ads (5 ads, sitelink, callout). Showroom hours "10am to 4pm, by appointment only" live 11 Nov. Open house page (13 Nov, live): registration form (Web3Forms, lp_variant open-house, redirects to /events/deepavali-open-house-2026/registered/, which fires lead_form_submit), Register buttons, and WhatsApp message with Ref OH20-LANG-AD/WEB (body data-wa-code overrides the page code in site.js). Open house page v2 LIVE 13 Nov with Keith's yes: villa hero, 2-field form (Name + WhatsApp, optional arrival incl. "can't come on Friday") near the top, host row, map, old-date note folded away; thank-you page adds Google/.ics calendar, directions and WhatsApp share (review: ads/reviews/2026-11-13-open-house-comparison.md). Open house page v4 LIVE 13 Nov evening with Keith's yes: banner-style hero from the original poster artwork plus a gold date/time/venue panel, Eventbrite-style sections (overview, good-to-know tiles, what to expect, villas, location with Google map and directions, organiser card); Display ads switched to Deepavali banners (ads/creative/2026-11-open-house-deepavali/). Favicon LIVE 13 Nov with Keith's yes: coral hibiscus on navy (favicon.svg/.ico, apple-touch-icon, site.webmanifest, theme-color) on all 44 pages. Lead forms show their own error messages under each field (all 13 form pages), LIVE 16 Nov with Keith's yes: Android in-app browsers hid the browser's bubble, so 11 open house visitors got no feedback; h2_form_submit now fires only when the form really sends. A 4-language stay/event note on the lead forms went live 17 Nov and was removed the same day at Keith's request (it confused hotel seekers). Private viewing page LIVE 30 Nov with Keith's yes: the ended open house page (/events/deepavali-open-house-2026/) now invites private viewings (form lp_variant private-viewing to /thank-you/, WhatsApp Ref PV-LANG-AD/WEB, Event schema removed); home, news and events cards say the open house ended; EN villas and rental-programme heroes add "Villas for sale, not hotel rooms" with a pointer for hotel guests; expired open-house strips removed (EN + ZH). Open: Search Console sitemap submission; unverified claims on the landing pages; mobile speed (~68). Full audit and plan: side-session notes `hibiscus2-audit-and-plan.md`.

**Speed work (sitegen Stage 1), LIVE 18 Nov 2026 with Keith's yes** (built and checked on branch `sitegen-speed`, preview https://sitegen-speed.hibiscus2.pages.dev, first). Now on the site: compiled Tailwind CSS instead of the Play CDN script (`tools/build_css.py`, Tailwind CLI 3.4.17, Keith's yes 18 Nov, sitegen `TOOLS.md` row 27), self-hosted fonts (`tools/build_fonts.py`), AVIF/WebP images with srcset (`tools/optimise_images.py`, `tools/image-slots.json`), security headers with a report-only content-security policy (`tools/build_headers.py`), disallow-all robots.txt on pages.dev copies (`functions/robots.txt.js`). Measured on the preview: page weight 1.2-2.1 MB down to 0.28-0.53 MB, first paint 2.3 s down to about 1 s, mobile PageSpeed 72/73/64 (home/villas/open house) to a median of 80/96/87 over three runs, after the first-screen fade-in was also removed (`tools/first_screen_reveals.py`, Keith's yes 18 Nov); what is left is mostly the Google tag's script work. All 44 pages compared element by element at 3 widths: no visible change. Keith chose to go live during the November Ads test (18 Nov), so campaign numbers before and after 18 Nov are not like for like. **Any new Tailwind class now needs `python3 -I tools/build_css.py` re-run** (see "Speed build" below); branches cut before 18 Nov must merge `main` and re-run it.

Static HTML + Tailwind marketing site for Lexis Hibiscus 2 (Port Dickson),
deployed via Cloudflare Pages from `hibiscus2-site/`. See
`claude-code-prompt-multilingual.md` for the multilingual build spec and
`CLAUDE.md` / `approved-facts.md` for the compliance rules that govern all
copy on this domain.

## Checks to run

- `python3 tools/compliance_scan.py [page …]`: banned and watch terms in all 4 languages, read from the "BANNED AND WATCH TERMS" section of `approved-facts.md`. Run before every deploy. Photos and flyers still need checking by eye for banner text.
- `python3 tools/deploy_check.py --site https://hibiscus2.com --dir hibiscus2-site --wait 300`: after pushing `main`, waits for Cloudflare Pages, then confirms every live page matches the repo.

### Speed build

- `python3 -I tools/build_css.py --check`: fails if a page or script uses a Tailwind class the compiled CSS was not built with. Run before every deploy. To rebuild: `python3 -I tools/build_css.py` (needs the pinned Tailwind CLI in `tools/.bin/`; the script says how to fetch it and checks its SHA-256).
- `python3 -I tools/build_headers.py --check`: fails if `_headers` is out of date (an inline script or outside host changed).
- `python3 tools/optimise_images.py --check`: fails if an `<img>` has no AVIF/WebP versions. A new or moved image needs its slot sizes in `tools/image-slots.json` first (`tools/snapshot/slots.py`).
- `tools/snapshot/`: the before/after comparison tools.

Out of scope for this repo's `hibiscus2-site/`: `grr/` (grrmalaysia.com —
different compliance regime, never link between the two).

## Translation Status

Tracks each EN page's mirror status per language. Updated after every i18n
phase per `claude-code-prompt-multilingual.md` §9. `current` = matches the
listed EN commit; `stale` = EN has changed since; `live-review-pending` =
deployed, native-speaker review happening in production; `—` = phase not
started.

| Page | EN | ZH (`/zh/`) | MS (`/ms/`) | JA (`/ja/`) |
|---|---|---|---|---|
| `/` | current | live-review-pending | live-review-pending | live-review-pending |
| `/about/` | current | live-review-pending | live-review-pending | live-review-pending |
| `/contact/` | current | live-review-pending | live-review-pending | live-review-pending |
| `/villas/` | current | live-review-pending | live-review-pending | live-review-pending |
| `/rental-programme/` | current | live-review-pending | live-review-pending | live-review-pending |
| `/privacy-policy/` | current | live-review-pending | live-review-pending | live-review-pending |
| `/disclaimer/` | current | live-review-pending | live-review-pending | live-review-pending |
| `/thank-you/` | current | live-review-pending | live-review-pending | live-review-pending |
| `/404.html` | current | live-review-pending | live-review-pending | live-review-pending |

ZH built from the `i18n-phase0` EN baseline, merged `i18n-zh` → `main` and
deployed. MS and JA built together from `i18n/translation-workbook.csv`
(the full EN/ZH/MS/JA string inventory) and merged `i18n-ms-ja` → `main`.
Compliance audits clean for all three languages
(`i18n/compliance-audit-zh.md`, `-ms.md`, `-ja.md`). Per Keith's
instruction, native-speaker review for all three languages is happening on
the live site rather than pre-merge — see `i18n/review-queue-zh.md`,
`-ms.md`, `-ja.md` for the specific items still needing sign-off
(rental-programme page, the two full legal pages, and the "investment" →
"financial or legal advice" wording substitution in the disclaimer
boilerplate, consistent across all three languages since 投资/pelaburan/投資
are each independently banned compliance terms). EN and ZH pages now carry
the full `en`/`zh-Hans`/`ms`/`ja`/`x-default` hreflang set and the
switcher's 中文/BM/日本語 links site-wide. Note per master doc §9: no JA ad
traffic channel exists yet — Keith may hold JA deployment specifically even
after review clears, independent of ZH/MS status.

EN source baseline for future translation phases: the Phase 0 commit on
`i18n-phase0` (hreflang plumbing + language-switcher scaffold added,
RM774,000 price correction applied repo-wide). Run `git log -1 --format=%H
-- hibiscus2-site/` to get the exact commit hash a given translation phase
should diff against.
