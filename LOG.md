# Project log

## 2026-12-29 · Weekly CTA check: all clear, email delivered
- **Done:** Live site checked at desktop and 375px. Nav anchors and the logo land on their sections, all 3 audit buttons open the popup, and ×, Escape and "Back to the site" close it. All outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, empty/bad-email and unticked-box validation work.
- **Done:** The CTA Test opt-in went through: Web3Forms and MailerLite both returned HTTP 200, the thank-you showed, and the "Free audit request: CTA Test" email reached team@scottmcfall.com at 2:38 PM ET. The browser didn't expose the Web3Forms response body, so `success: true` is inferred: the live code shows the thank-you only on that value.
- **Waiting on:** Nothing.
- **Next:** Next weekly check is Tuesday 2027-01-05.
- **Note:** Copy address showed its fallback ("Selected. Press copy") in the built-in browser, so the actual clipboard copy wasn't tested. Logged from the mcfallprod_website-cta worktree because the main checkout is still on the old history.

## 2026-12-28 · CTA Test emails confirmed; check moves to weekly
- **Done:** Lauren confirmed the CTA Test email arrived on 12-27 and each day before it, so the unconfirmed deliveries from 12-22 to 12-27 are closed. The site check now runs Tuesdays at about 2:10 PM instead of daily.
- **Done:** Gmail in Chrome is signed in to team@scottmcfall.com again. The 12-27 "Free audit request: CTA Test" email is in the inbox, so the check can confirm delivery itself.
- **Waiting on:** Nothing.
- **Next:** First weekly check is Tuesday 12-29.

## 2026-12-27 · Daily CTA check: site passes, email delivery unconfirmed (6th day)
- **Done:** Live site checked at desktop and 375px. Nav anchors and the logo land on their sections, all 3 audit buttons open the popup, and ×, Escape and "Back to the site" close it. All outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll. Empty-name, empty/bad-email and unticked-box validation work. The Web3Forms POST returned HTTP 200 with `success: true` (MailerLite also 200, `success: true`) and the thank-you showed (3:13 PM ET). Copy address showed its fallback ("Selected. Press copy") in the built-in browser, so the actual clipboard copy wasn't tested.
- **Waiting on:** Lauren to sign team@scottmcfall.com back into Gmail in Chrome. It still lands on Google's "Verify it's you" page, so today's "Free audit request: CTA Test" email couldn't be checked. 6th day running.
- **Next:** Confirm the CTA Test emails from 12-22 to 12-27 arrived once Gmail is signed in again.
- **Note:** Local checkout is still on the old history (ahead 16, behind 162), so this was logged from the mcfallprod_website-cta worktree.

## 2026-12-26 · Daily CTA check: site passes, email delivery unconfirmed (5th day)
- **Done:** Live site checked at desktop and 375px. Nav anchors and the logo land on their sections, all 3 audit buttons open the popup, and ×, Escape and "Back to the site" close it. All outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll. Empty-name, bad-email and unticked-box validation work. The Web3Forms POST returned HTTP 200 with `success: true` (MailerLite also 200, `success: true`) and the thank-you showed (3:55 PM ET). Copy address showed its fallback ("Selected. Press copy") because the browser pane was hidden, so the actual clipboard copy wasn't tested.
- **Waiting on:** Lauren to sign team@scottmcfall.com back into Gmail in Chrome. It still redirects to Google's "confirm identity" sign-in page, so today's "Free audit request: CTA Test" email couldn't be checked. 5th day running.
- **Next:** Confirm the CTA Test emails from 12-22 to 12-26 arrived once Gmail is signed in again.
- **Note:** Local checkout is still on the old history (ahead 16, behind 161), so this was logged from the mcfallprod_website-cta worktree.

## 2026-12-25 · Daily CTA check: site passes, email delivery unconfirmed (4th day)
- **Done:** Live site checked at desktop and 375px. Nav anchors land on their sections, all 3 audit buttons open the popup, and ×, Escape and "Back to the site" close it. Copy address responds, all outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll. Empty-name, bad-email and unticked-box validation work. The Web3Forms POST returned HTTP 200 with `success: true` (MailerLite also 200, `success: true`) and the thank-you showed (7:28 PM ET).
- **Waiting on:** Lauren to sign team@scottmcfall.com back into Gmail in Chrome. It still redirects to Google's "confirm identity" sign-in page, so today's "Free audit request: CTA Test" email couldn't be checked (tried twice). 4th day running.
- **Next:** Confirm the CTA Test emails from 12-22 to 12-25 arrived once Gmail is signed in again.
- **Note:** Local checkout is still on the old history (ahead 16, behind 160), so this was logged from the mcfallprod_website-cta worktree.

## 2026-12-24 · Daily CTA check: site passes, email delivery unconfirmed (3rd day)
- **Done:** Live site checked at desktop and 375px. Nav anchors and the logo land on their sections, all 3 audit buttons open the popup, and ×, Escape and "Back to the site" close it. Copy address responds, all outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll. Empty-name, bad-email and unticked-box validation work. The Web3Forms POST returned HTTP 200 with `success: true` (MailerLite also 200, `success: true`) and the thank-you showed (2:52 PM ET).
- **Waiting on:** Lauren to sign team@scottmcfall.com back into Gmail in Chrome. It still redirects to Google's "confirm identity" sign-in page, so today's "Free audit request: CTA Test" email couldn't be checked (tried twice). 3rd day running.
- **Next:** Confirm the CTA Test emails from 12-22 to 12-24 arrived once Gmail is signed in again.
- **Note:** Local checkout is still on the old history (ahead 16, behind 159), so this was logged from the mcfallprod_website-cta worktree.

## 2026-12-23 · Daily CTA check: site passes, email delivery unconfirmed (2nd day)
- **Done:** Live site checked at desktop and 375px. Nav anchors land on their sections, all 3 audit buttons open the popup, and ×, Escape and "Back to the site" close it. Copy address responds, all outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll. Empty-name, bad-email and unticked-box validation work. The Web3Forms POST returned HTTP 200 and the thank-you showed, which the page only does on `success: true` (MailerLite also 200) (4:00 PM ET).
- **Waiting on:** Lauren to sign team@scottmcfall.com back into Gmail in Chrome. It still redirects to Google's "Verify it's you" page, so today's "Free audit request: CTA Test" email couldn't be checked (tried twice). This is the 2nd day running.
- **Next:** Confirm the CTA Test emails from 12-22 and 12-23 arrived once Gmail is signed in again.
- **Note:** Local checkout is still on the old history (ahead 16, behind 158), so this was logged from the mcfallprod_website-cta worktree.

## 2026-12-22 · Daily CTA check: site passes, email delivery unconfirmed
- **Done:** Live site checked at desktop and 375px. Nav anchors and the logo land on their sections, all 3 audit buttons open the popup, and ×, Escape and "Back to the site" close it. Copy address responds, outbound links and /privacy/ load, no console errors or 404s, no sideways scroll. Empty-name, bad-email and unticked-box validation work. The Web3Forms POST returned HTTP 200 with `success: true` (MailerLite also 200, `success: true`) and the thank-you showed (2:59 PM ET).
- **Waiting on:** Lauren to sign team@scottmcfall.com back into Gmail in Chrome. Gmail now redirects to Google's "confirm identity" sign-in page, so the "Free audit request: CTA Test" email couldn't be checked (tried twice).
- **Next:** Confirm today's CTA Test email arrived once Gmail is signed in again.
- **Note:** Local checkout is still on the old history (ahead 16, behind 157), so this was logged from the mcfallprod_website-cta worktree.

## 2026-12-21 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px. Nav anchors and the logo land on their sections, all 3 audit buttons open the popup, and ×, Escape and "Back to the site" close it. Copy address responds, outbound links and /privacy/ load, no console errors or 404s, no sideways scroll. Empty-name, bad-email and unticked-box validation work. The Web3Forms POST returned HTTP 200 with `success: true` (MailerLite also 200, `success: true`), the thank-you showed, and "Free audit request: CTA Test" arrived in team@scottmcfall.com at 7:42 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still on the old history (ahead 16, behind 156), so this was logged from the mcfallprod_website-cta worktree.

## 2026-12-20 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors, logo and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll. Empty-name, bad-email and unticked-box validation work. Web3Forms POST went through and the thank-you showed (it renders only on HTTP 200 with `success: true`; the browser pane didn't list fetch calls, so the body was confirmed through the page logic); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:41 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 155); logged from the mcfallprod_website-cta worktree.

## 2026-12-19 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors, logo and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 and the thank-you showed (it renders only on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 3:25 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 154); logged from the mcfallprod_website-cta worktree.

## 2026-12-18 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors, logo and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll. Empty-name and bad-email validation work. Web3Forms POST returned 200 and the thank-you showed (it renders only on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 4:28 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 153); logged from the mcfallprod_website-cta worktree.

## 2026-12-17 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors, logo and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 and the thank-you showed (it renders only on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:13 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 152); logged from the mcfallprod_website-cta worktree.

## 2026-12-16 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 `success: true` and the thank-you showed (MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:12 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 151); logged from the mcfallprod_website-cta worktree.

## 2026-12-15 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 and the thank-you showed (it renders only on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:12 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 150); logged from the mcfallprod_website-cta worktree.

## 2026-12-14 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200 (Apple gave one transient 500 on the Whitfield page, 200 on retry), no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 and the thank-you showed (it renders only on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:12 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 149); logged from the mcfallprod_website-cta worktree.

## 2026-12-13 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 and the thank-you showed (it renders only on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 3:37 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 148); logged from the mcfallprod_website-cta worktree.

## 2026-12-12 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 and the thank-you showed (it renders only on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 4:43 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 147); logged from the mcfallprod_website-cta worktree.

## 2026-12-11 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 and the thank-you showed (it renders only on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:30 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 146); logged from the mcfallprod_website-cta worktree.

## 2026-12-10 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 `success: true` (MailerLite 200 `success: true` too); thank-you showed; "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:12 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 145); logged from the mcfallprod_website-cta worktree.

## 2026-12-09 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections (mobile nav is logo + audit button by design), all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links and /privacy/ return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 `success: true` (MailerLite 200 `success: true` too); thank-you showed; "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:12 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 144); logged from the mcfallprod_website-cta worktree.

## 2026-12-08 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections (mobile nav is logo + audit button by design), all 3 audit buttons open the popup, ×, Escape and "Back to the site" close it, Copy address responds, outbound links return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 and the thank-you showed (shown only on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:13 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 143); logged from the mcfallprod_website-cta worktree.

## 2026-12-07 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors land on their sections (Shows/Team links hide under 720px by design), all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Web3Forms POST returned 200 `success: true` (MailerLite 200 too); thank-you showed; "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:12 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout is still the old history (ahead 16, behind 142); logged from a temp worktree.

## 2026-12-06 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, Copy address responds, outbound links return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Test opt-in POST to Web3Forms returned 200 and the thank-you showed (it only shows on `success: true`; MailerLite 200 too); "Free audit request: CTA Test" arrived in team@scottmcfall.com at 8:07 PM.
- **Waiting on:** Nothing.
- **Note:** Network pane didn't capture the POST body, so status came from Resource Timing and success from the thank-you gate. Local checkout is still the old history (ahead 16, behind 141); logged from a temp worktree.

## 2026-12-05 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, outbound links return 200, no console errors or 404s, no sideways scroll on mobile. Empty-name, bad-email and unticked-box validation work. Test opt-in POST returned 200 `success: true` (MailerLite 200 too); thank-you shows; "Free audit request: CTA Test" arrived in team@scottmcfall.com at 4:36 PM.
- **Waiting on:** Nothing.
- **Note:** Copy address showed the "Selected. Press copy" fallback (test pane denies clipboard). Test pane was hidden, so anchors were checked with instant scroll. Local checkout is still the old history; logged from a temp worktree.

## 2026-12-04 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors and hero cards land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, outbound links return 200, no console errors or 404s. Empty-name, bad-email and unticked-box validation work. Test opt-in POST returned 200 `success: true` (MailerLite 200 too); thank-you shows; "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:12 PM.
- **Waiting on:** Nothing.
- **Note:** Copy address showed the "Selected. Press copy" fallback (test pane denies clipboard). Local checkout is still the old history; logged from a temp worktree.

## 2026-12-03 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors land on their sections, all 3 audit buttons open the popup, × and "Back to the site" close it, outbound links return 200, no console errors or 404s. Empty-name and bad-email validation work. Test opt-in POST returned 200 `success: true` (MailerLite 200 too); thank-you shows; "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:11 PM.
- **Waiting on:** Nothing.
- **Note:** Copy address fell back to "Selected. Press copy" because the test browser pane denies clipboard permission; the fallback works as designed. Local checkout is still the old history, so this was logged from a temp worktree.

## 2026-12-02 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors, 3 audit buttons, popup open/close/× and "Back to the site", Copy address, outbound links, no console errors. Empty and bad-email validation work. Test opt-in POST returned 200 `success: true` (MailerLite 200 too); thank-you shows; "Free audit request: CTA Test" arrived in team@scottmcfall.com at 2:11 PM.
- **Waiting on:** Nothing.
- **Note:** Local checkout in `~/Coding/mcfallprod_website` is still the old pre-rename history; `git pull` conflicts. Logged from a temp worktree.

## 2026-12-01 · Daily CTA check: all clear
- **Done:** Live site checked at desktop and 375px: nav anchors land on their sections, all 3 audit buttons open/close the popup, Copy address copies team@mcfallprod.com, outbound links return 200, no console errors. Validation messages work (empty name, bad email, unticked box). Test opt-in POST returned 200 `success: true` (MailerLite 200 too); thank-you, "Back to the site" and × work; "Free audit request: CTA Test" arrived in team@scottmcfall.com.
- **Waiting on:** Nothing.
- **Note:** Local `main` in `~/Coding/mcfallprod_website` is still the archived pre-rename React history (16 ahead, 133+ behind origin); logged from a temp worktree instead.

## 2026-11-23 · Audit popup consent by region, privacy page (PR #46)
- **Done:** Merged and live 2026-11-23 ([PR #46](https://github.com/mcfall-productions/mcfallprod_website/pull/46), `568fdfa`), checked on mcfallprod.com. US time zones keep the required audit + newsletter box; everyone else gets the audit with a separate optional unticked box. Box moved above the send button. Consent record now saves the exact wording and time zone. Added `/privacy/`, plus the Asheville mailing address and privacy link in the popup and footer. Tested US, Toronto, Paris and UTC with form sends blocked.
- **Done:** Google Analytics now loads only for US time zones (`live.mjs`), and the privacy page says so. Checked 3 US zones (loads) and Toronto, Paris, London, UTC (doesn't).
- **Decided:** Scott chose the automatic time-zone swap over a separate "EU and Canadian podcasts" link, and US-only Analytics. Non-US traffic will no longer show in Google Analytics after merge.
- **Next:** PR #44 (restore woman-owned) now conflicts with main in `live.mjs` and `LOG.md`; resolve before merging it. Every newsletter must carry the mailing address and an unsubscribe link. Only add people whose `newsletter_consent` starts with YES.

## 2026-11-19 · /portfolio/ page for Lauren is live (PR #43)
- **Done:** Static page at `public/portfolio/` in the homepage style: note on limited access to past client decks, A Mindful Emergence webinar (80-second excerpt + 10 slides), Bill Baren program Module 4 (12 slides), 4-step process (storyboard, style, build, animate), before/after redesign study (2 HTML slides, not client work), Back Catalog Goldmine overview video, 7 School of Greatness reels, testimonials from Bill Baren and JJ Virgin, link to mcfallprod.com, contact. Media about 37 MB. Checked desktop and 375px, no console errors. `noindex` set. Branch `feat/portfolio-page`.
- **Decided:** Lauren reordered it (explainer video, process, redesign, webinar, online program, reels, testimonials, contact) and said Scott's OK isn't needed for this page; merged on her word.
- **Waiting on:** Nothing. Lauren's resume and cover letter point to mcfallprod.com/portfolio.

## 2026-11-18 · "Woman-owned" removed from the site
- **Done:** Ownership is 50/50 (Lauren), so "woman-owned" doesn't apply. Removed it from the homepage team line and footer, /referral/ and /SOGreferral/ footers, both meta descriptions, and the JSON-LD description and keywords. Supersedes the entry below. Branch `fix/remove-woman-owned`.
- **Waiting on:** Merge to put it live.

## 2026-11-18 · New link-preview image is live
- **Done:** Merged PR #41 (https://github.com/mcfall-productions/mcfallprod_website/pull/41); new og.png is live and LinkedIn Post Inspector now shows it for mcfallprod.com and www.mcfallprod.com. Closes the "share image still from the old design" item and the earlier waiting-on.

## 2026-11-18 · New link-preview image (og.png)
- **Done:** Replaced the old ivory/navy share image with one matching the live hero ("We build every podcast episode to earn.", gold accent). Source in `mcfall-website/minimal/og/` (`og.html` + `render.mjs`). Share URL bumped to `og.png?v=2` so LinkedIn and others refetch. Branch `fix/og-image`, committed locally.
- **Waiting on:** Scott's OK to push, open the PR and merge (merge puts it live).
- **Next:** After it's live, run https://mcfallprod.com/ through LinkedIn Post Inspector. Posts already shared keep the old preview.

## 2026-11-18 · "Woman-owned" added to the site (branch, not pushed)
- **Done:** Branch `feat/woman-owned`: homepage team line ("a woman-owned, husband-and-wife business") and footer ("Woman-owned business"), footers on /referral/ and /SOGreferral/, meta description in `live.mjs` and root `index.html`, and new schema.org Organization JSON-LD in the live head. Homepage rebuilt; JSON-LD parses. Scott confirmed Lauren owns 51%+.
- **Waiting on:** Scott: OK to commit, push and open the PR (merging puts it live).
- **Ideas:** WBENC or SBA WOSB certification, once Lauren decides it's worth it.

## 2026-11-12 · "Theirs vs ours" comparison is live (PR #35)
- **Done:** Merged main into PR #35 (only LOG.md conflicted), preview checked, merged on Scott's OK. "Same episode. Two results." is live at https://mcfallprod.com/#compare; deploy succeeded and the section shows on the live page. Closes the 11-05 waits on Scott's and Lauren's review.
- **Next:** Chapter 2 (Robert Greene archive search) is still real SOG content; decide whether to anonymize it. Fix EP 1's "Unknown" Greene label if its lines get quoted.

## 2026-11-12 · Minimal site is now `main`
- **Done:** Old React `main` saved as tag `archive/old-react-main` and deleted; `GH` renamed to `main` (now the default branch; PR #35 retargeted automatically). Live site unchanged (same commit ff52e25). Branch `chore/main-is-minimal` drops `GH` from `deploy.yml` and updates CLAUDE.md.
- **Waiting on:** Scott: OK to push `chore/main-is-minimal` and merge it. Lauren: run `git fetch --prune` and `git branch -f main origin/main` once (her local `GH`/`main` are stale).
- **Note:** The Claude GitHub Actions workflows from PR #10 lived only on the old main; they're in the tag if ever wanted.

## 2026-11-17 · BCG explainer added to /referral/
- **Done:** Copied the "What you're introducing: Back Catalog Goldmine" section (with the full-offer link) from /SOGreferral/ to /referral/, right after the hero. Fee and terms unchanged. Merged live at Lauren's request.
- **Waiting on:** Nothing.
- **Next:** Send Lewis the /SOGreferral/ link if not sent.

## 2026-11-10 · Daily CTA check: all clear
- **Done:** Live site checked (anchors, audit buttons, popup, no console errors). Test opt-in POST returned 200 `success: true`; thank-you state showed; "Free audit request: CTA Test" email arrived in team@scottmcfall.com.
- **Waiting on:** Nothing.

## 2026-11-09 · Comparison section: anonymized chapters 1 and 3 (PR #35)
- **Done:** In the homepage draft's "Same episode. Two results." section (`mcfall-website/minimal/src/page.html`, rebuilt `index.html`): Chapter 1 now uses HOST and GUEST with reworded lines, a made-up episode title, and invented ad reads and intro on the Them page (no SOG names or text left). Chapter 3 uses made-up old titles ("Mindset", "Finding Your Why", "A Conversation with Sarah", "Q&A Friday #14") against specific, searchable rewrites. Intro line and footnote updated to say chapters 1 and 3 use made-up names. Checked in a local preview.
- **Waiting on:** Scott: OK to commit and push to PR #35 (not committed yet).
- **Next:** Chapter 2 (Robert Greene archive search) is still real SOG content; decide whether to anonymize it too. Older drafts in `comparison/` still have the SOG versions.

## 2026-11-09 · Daily CTA check: all clear
- **Done:** Live site checked (nav anchors, audit buttons, popup open/close, validation, mobile 375px, no console errors). Test opt-in POST returned 200 `success: true`; "Free audit request: CTA Test" email arrived in team@scottmcfall.com at 2:11 PM.
- **Waiting on:** Nothing.

## 2026-11-09 · /SOGreferral/ page for Kat (PR open, not merged)
- **Done:** Copy of the referral page for Lewis (not Kat) with 20% of first project, no cap, and the intro email in Lewis's voice. Rest of the terms unchanged. The 11-06 Kat call did not settle 20% or the cap (she only said Lewis's past standard was about 20%).
- **Waiting on:** OK on terms (first project only, or all sales?) and Scott's OK to merge.
- **Next:** Send Kat the link.

## 2026-11-06 · Referral page restyled to match the homepage
- **Done:** `/referral/` now uses the homepage look (white/grey/black tiles, one gold, pill buttons, sticky ribbon, dark proof panel) and its copy ("free audit" instead of "Buried Gold Report", titles/show notes/transcripts published on host, website and YouTube). Terms, fee and email address unchanged. Checked desktop and 375px, no overflow or console errors.
- **Waiting on:** Scott's OK to merge the PR (merging puts it live).
- **Next:** Review the preview at /pr-preview/pr-<n>/referral/.
## 2026-11-05 · Comparison chapter 2: real timestamps (PR #35)
- **Done:** Chapter 2 "Us" page now shows minutes on mastery plus timestamp ranges instead of downloads, pulled from the SOG transcripts: EP 1 (31 min, 4 ranges), EP 713 (5 min), EP 1024 (4 min). Dropped EP 750 and EP 1174 (no mastery talk in their transcripts) and EP 1193 (Scott's call). Check now reads "All appearances in the catalog". Footnote moved under the book and no longer mentions downloads. Pages scale down evenly on short screens so nothing is cut off. Pushed to PR #35.
- **Decided:** EP 1193 stays out (Scott, 5 Nov).
- **Waiting on:** Lauren: review PR #35 (Asana task in Goldmine launch, assigned 5 Nov: https://app.asana.com/1/1211366034618669/project/1218999910620926/task/1220288828575806).
- **Note:** Minutes are summed from the ranges where mastery comes up, not a full topic count.

## 2026-11-05 · Comparison section: Scott's round 1 changes (PR #35)
- **Done:** Bigger chapter labels; all three chapter titles upright (Chapter 1 was the only non-italic one, being an episode title, not a client quote); long titles run full width before wrapping; less space between the intro and the book; caption box keeps one size, only its text fades. THEM/US are now big pills; Them pages get a generic "AI tool" look (purple-blue gradient, sparkle, lavender background). Pushed to PR #35.
- **Waiting on:** Scott: review https://mcfallprod.com/pr-preview/pr-35/drafts/minimal/#compare

## 2026-11-05 · Them/Us book added to the homepage draft (PR #35)
- **Done:** Added the page-turn comparison as a homepage section, between "We did it for The School of Greatness first" and "Back Catalog Goldmine", heading "Same episode. Two results." Edited `mcfall-website/minimal/src/page.html`, rebuilt `index.html`, pushed to [PR #35](https://github.com/mcfall-productions/mcfallprod_website/pull/35). Preview: https://mcfallprod.com/pr-preview/pr-35/drafts/minimal/#compare
- **Waiting on:** Scott (and Lauren): review the preview. Merging puts it live, so not without Scott's OK.
- **Next:** OK to show archive results publicly; fix EP 1's "Unknown" Greene label before quoting its lines.

## 2026-11-04 · Book version: one spread per comparison
- **Done:** Rebuilt the page-turn book (https://claude.ai/artifact/U6Q3i9WkD1bJ5HcRW7juov) so each comparison is exactly two pages: Them on the left, Us on the right. Three spreads (transcript, Robert Greene search, old titles, the last one new). Chapter title sits in a band above the book and changes per spread; headline moved above the book; "scroll to turn" hint and filler pages removed. Checked on desktop and phone screenshots. Source: `comparison/theirs-vs-ours-book.html`.
- **Done:** Both pages (flat and book) on branch `feature/theirs-vs-ours` with a PR into `GH`; previews carry them at `/drafts/comparison/`. Live site unchanged.
- **Waiting on:** Scott: review the PR preview and pick flat or book.

## 2026-11-04 · "Theirs vs ours" comparison draft
- **Done:** Draft section `comparison/theirs-vs-ours.html` (artifact: https://claude.ai/artifact/411CtacQEkt1YQF2fuhkXX). Two tabs: a free AI transcript tool vs our Cal Newport transcript, and a free podcast chatbot vs our archive on Robert Greene. Competitors unnamed ("Typical AI tool"). Data from `mcfallProdBiz/research_notes/competitor-tests/`. Not on the live site.
- **Next:** Scott: feedback on the draft, then decide whether it goes on the homepage (PR into `GH`). Scott and Lauren: OK to show archive results publicly. Fix EP 1's "Unknown" Greene label before quoting its lines.

## 2026-11-03 · Daily CTA check: audit form endpoint down
- **Done:** Checked mcfallprod.com. Nav anchors, all 3 "Get my free audit" buttons, popup open/close (x), empty and invalid-email messages, "Back to the site" all work. No page errors.
- **Waiting on:** FormSubmit (formsubmit.co/ajax/team@mcfallprod.com) is returning Cloudflare 522 (down); the browser sees a CORS error. The test submission did not go through, but the popup still showed "thank you" after 4s, so real requests are being lost silently while it is down.
- **Next:** Retest tomorrow. If FormSubmit stays down, switch the form service (e.g. Web3Forms/Formspree) or show the failure note instead of the 4-second thank-you.

## 2026-11-04 · Audit form moved off FormSubmit (PR #34, not merged)
- **Done:** FormSubmit was down (Cloudflare 522) since 11-03, so audit requests were lost. [PR #34](https://github.com/mcfall-productions/mcfallprod_website/pull/34) switches to Web3Forms and shows the thank-you only when the send is confirmed. Tested on the preview: 200 in under 1s, thank-you and "Back to the site" work.
- **Waiting on:** Scott's OK to merge #34. Check team@mcfallprod.com got the "CTA Test" email.
- **Next:** After merge, rerun the daily CTA check against the live site.

## 2026-10-23 · "Great!" in the production-team heading (live)
- **Done:** On Scott's ask, "Already have a production team? Great. We work on different episodes." now reads "Great!". Edited `mcfall-website/minimal/src/page.html` and the built `index.html`, committed straight to `GH` and pushed.

## 2026-10-22 · New website is live
- **Done:** The new mcfallprod.com is live and final: minimal design with the discovery copy, gold "podcast episode" in the hero, gold pickaxe favicon, and the free audit popup (fixed in PR #28). `CLAUDE.md` updated so Lauren's Claude treats this as the baseline and never merges without Scott's OK.
- **Next:** Decide whether to retire the old `main` branch and the old React app in `src/`. Share image (og.png) is still from the old design.
- **Ideas:** Faster form service than FormSubmit; a real client before-and-after (with their OK) for the discovery section.

## 2026-10-22 · Audit form: no mail app, faster thank-you (PR #28, live)
- **Done:** Lauren reported the free audit form took ~60s on "Sending" and then opened her mail app, though the submission arrived. Cause: the form waited for FormSubmit's reply, and a slow or error reply triggered a mailto fallback. On branch `fix/audit-form-speed`: removed the mail-app fallback, the thank-you now shows as soon as FormSubmit answers or after 4 seconds at most (the request keeps going in the background), and a clear failure shows a note with team@mcfallprod.com. Tested locally with a fake form service (slow, quick, failure); no real emails sent.
- **Done:** Scott tested a real request from the preview (arrived), then merged PR #28; live on mcfallprod.com.
- **Ideas:** If FormSubmit stays slow, move to a faster form service (needs a free account Scott sets up).

## 2026-10-22 · Homepage back to the PR #21 version, with gold hero words (PR #27, live)
- **Done:** Scott picked the PR #21 preview (discovery copy, "findable" hero, gold favicon). On branch `restore-pr21-site`, restored the homepage, page head and favicon to that version and kept "podcast episode" in deeper gold (#b8892a). Rebuild matches.
- **Done:** Merged PR #27 on Scott's OK; live on mcfallprod.com (checked hero, discovery section, title, favicon).

## 2026-10-22 · Closed PR #24 (GH into main)
- **Done:** Closed PR #24 without merging on Scott's OK. It tried to merge `GH` into the old `main` branch and had conflicts; the live site deploys from `GH`, so it wasn't needed.
- **Next:** Decide whether to retire `main` (it still has the old React site and the Claude Actions setup).

## 2026-10-22 · Live site reset to end of 2026-10-21, gold hero words kept
- **Done:** On Scott's ask, the homepage and favicon are back to how they were after Lauren's PR #17 (d3e73ce), with only the gold "podcast episode" in the hero kept. This undoes today's gold favicon (#18), gold + signs (#19), layout/centering (#13), suite and team-card fix (#20), and all of the discovery rewrite. Lauren's 21 Oct edits stay. Everything undone is still in git history and PRs #13, #18, #19, #20 if any of it comes back.
- **Next:** Scott and Lauren: decide which of today's changes to bring back, and whether "findable" is the new line.

## 2026-10-22 · Discovery rewrite off the live site
- **Done:** On Scott's ask, back-catalog intro is back to "Your next untapped revenue stream is already recorded." with its original paragraph, and the "One episode. One strong title. Everywhere." section is removed. With the hero change below, the live page no longer leads with "findable". The discovery wording stays in git history (81aac1b) if it comes back.

## 2026-10-22 · Hero back to "earn" (live)
- **Done:** Scott: "findable" isn't settled. Hero heading is back to "We make every podcast episode earn." (gold "podcast episode" kept), the hero line under it is back to the original, and the page title, search description and link-share text are back to the "earn" versions in `live.mjs`.

## 2026-10-22 · Gold "podcast episode" in the hero heading (live)
- **Done:** "podcast episode" in the hero heading ("We make every podcast episode findable.") is now the deeper gold #b8892a, Scott's pick from the two previews. Closes the headline-gold question from the gold + signs entry below.

## 2026-10-22 · Discovery copy for the homepage (PR open, not merged)
- **Done:** On branch `review/discovery-copy`, reframed the homepage around discovery: hero "We make every podcast episode findable", new back-catalog intro, a new "One episode. One strong title. Everywhere." section (search matches words, same title everywhere, website carries the transcript, episodes add up, no #1 ranking promise), retitling/show notes/transcripts rewritten around being found, page title and share text updated. Checked desktop and phone.
- **Waiting on:** Scott and Lauren: review the PR preview. Merge only on Scott's say-so.
- **Next:** Decide whether YouTube belongs in the copy (only if we update YouTube titles too), and whether to ask JJ Virgin for a before-and-after example.

## 2026-10-22 · Fix merge damage on the live homepage (PR open, not merged)
- **Done:** PR #13's merge with Lauren's PR #16 broke two things live: the old "full suite" dropdown came back above Lauren's new suite panel (and wrapped it), and the production-team heading plus both cards ended up stacked inside the left card. On branch `fix/beside-and-suite`: removed the old dropdown and its gold haze, rebuilt the production-team section (two cards side by side, stacked on phones). Checked desktop and phone.
- **Waiting on:** Scott: review the PR preview. Merge only on Scott's say-so.

## 2026-10-21 · Homepage layout tweaks (PR #13, waiting on review)
- **Done:** PR #12 was merged by mistake before review (Claude's merge command ran though it showed as rejected) and went live; reverted on `GH` (845616a), live site back to before. Same changes reopened as PR #13 for review.
- **Done:** From Scott's six marked screenshots, on branch `review/layout-centering`: centered the "untapped revenue stream" intro, the production-team heading and closing paragraph, and the "Lauren & Scott McFall" intro; put "A real person reads every word" and "Days or weeks, not months" side by side (stacked on phones); "Not just rewrites" is now the same size as "We publish it for you", both a touch smaller than before; soft gold haze behind "The full suite, and its three bonuses". Checked at desktop and phone width.
- **Waiting on:** Scott/Lauren: review PR #13 preview. Merge only on Scott's say-so (merging puts it live).
- **Next:** Favicon: Scott to pick one of the six gold bar/nugget options shown in chat (B or E recommended).
## 2026-10-22 · Gold plus signs on the dropdowns (live)
- **Done:** The + signs on both dropdown lists (back catalog problems, production services) are now gold (#b8892a, the deeper gold that reads on the light background; the site's #e2bd57 if a dropdown ever sits on a dark section). Checked locally.

## 2026-10-22 · Gold favicon live
- **Done:** Scott and Lauren picked option C3 (pickaxe, stacked gold bars and shine on the site's black tile), built from Lauren's reference image. Replaced `public/favicon.svg`; merged into `GH` so mcfallprod.com uses it (also covers `/referral/` and PR previews).
- **Ideas:** No PNG or .ico fallback yet (only SVG); older browsers and iOS home-screen icons won't show it. The share image (og.png) is still from the old design.

## 2026-10-21 · Lauren's edits on the live minimal homepage (PR for preview)
- **Done:** On top of the current live page: full suite as a dark panel with three numbered bonuses; teaser header above the four dropdowns; producer line above "A complete podcast partner"; every audit button opens a show name + email popup (FormSubmit to team@ + eternallauren@gmail.com, spam trap, mailto fallback); phones show the title fix all at once; team blocks no longer animate.
- **Waiting on:** Merge to `GH`, then one test submission and a click on the FormSubmit activation link sent to team@mcfallprod.com. Earlier PRs #14 and #15 were built on the wrong base and are closed.

## 2026-10-21 · Minimal design is now the live homepage
- **Done:** On Scott's go, mcfallprod.com now serves the minimal design (popup removed) instead of the React site. `deploy.yml` swaps it in after the normal build via new `mcfall-website/minimal/live.mjs` (real title, share tags, Google Analytics). Removed the "Review copy… not the live site" footer line. Merged PR #11 into `GH`. `CLAUDE.md` updated so Lauren's Claude knows.
- **Next:** Scott: QC the buttons on https://mcfallprod.com/. Send a test email via the closing "Get my free audit" button. The share image (og.png) is still from the old design.
- **Ideas:** The old React app in `src/` could be retired once the new homepage settles.

## 2026-10-21 · Minimal draft: free audit popup removed (pushed to PR #11)
- **Done:** On Scott's ask, removed the free audit "Nugget" popup, its corner progress tab and its script from the minimal draft. The two top "Get my free audit" buttons now jump to the closing section; the closing one opens an email to team@mcfallprod.com. Calculator, Calendly and copy-address buttons unchanged. Checked locally: no popup, no script errors.
- **Next:** After the push, QC the buttons at https://mcfallprod.com/pr-preview/pr-11/drafts/minimal/ (about 2 minutes). The live homepage is still the old site; replacing it with the draft is a separate decision.

## 2026-10-20 · Minimal draft: title fix back on scroll ([PR #11](https://github.com/mcfall-productions/mcfallprod_website/pull/11))
- **Done:** On Scott's artifact comment, the red-pen title fix is scroll-driven again (pinned, `data-sc-span="1.8"`, was 2.8), so it takes about half the scrolling it did before the auto-play change. The 1,950 counter still auto-plays. Review link republished (Version 13): https://claude.ai/artifact/54grxFFPugQwNP1QGanWd3
- **Done:** Pushed and opened [PR #11](https://github.com/mcfall-productions/mcfallprod_website/pull/11) into `GH`. Draft preview: https://mcfallprod.com/pr-preview/pr-11/drafts/minimal/
- **Waiting on:** Review and merge of PR #11.

## 2026-10-20 · Minimal draft: Lauren's #4, #8, #15 (PR #9)
- **Done:** Checked the Claude GitHub app's second-batch fix (c871b45): rebuild matches, both animations auto-run, no console errors.
- **Done:** #4 example title is now episode 1656 from the retitle sheet: "The #1 Financial Freedom SECRET Rich People WON'T Tell You!" → "Saving Will Never Make You Rich. Earning Will | Codie Sanchez". Notes: no all caps, cut the clickbait, add the guest's name, placed so they never overlap.
- **Done:** #8 downloads figure 15.8M+ → 30.8M+ (Scott: 15M from The Daily Motivation, added on top). The live site's `src/App.tsx` still says 15.8M+.
- **Done:** #15 the sales page calculator (same inputs and math) is now in the "untapped revenue stream" section. Checked at desktop, 820px and phone width. Pushed to `review/minimal-homepage`.
- **Done:** Asana task "New McFallProd.com Website >> Review and lmk your feedback" marked complete, with an @Lauren comment that Scott has gone through all her feedback (closes the 2026-10-07 "Waiting on: Scott" item).
- **Done:** PR #9 merged into `GH` (0a0115a, 19:21), which removed its preview, so the link in the Asana comment went dead. Republished the claude.ai review link with the merged draft (Version 12): https://claude.ai/artifact/54grxFFPugQwNP1QGanWd3, and posted a follow-up @Lauren comment on the Asana task with it (the connector can't edit comments). Live site unchanged; every new PR preview now includes `/drafts/minimal/`.
- **Waiting on:** Lauren: look over the review link.
- **Next:** Update 15.8M+ on the live site too if Scott wants it.

## 2026-10-20 · Minimal draft: Scott's in-chat edits (pushed to PR #9)
- **Done:** Checked the Claude GitHub app's fix for Lauren's first-round #1 and #3 (a780938): `node build.mjs` gives the same `index.html`.
- **Done:** Hero chart is one row now: removed the light grey back layer, old and found-again bars sit in the left 62%, new-episode bars on the right with nothing behind them. Checked at desktop and phone width.
- **Done:** Pushed to `review/minimal-homepage` on Scott's OK; Lauren's preview updates from it.
- **Waiting on:** Lauren's 15 second-round notes still on hold until Scott or Lauren says fix.
- **Ideas:** With the audit note gone, "Start my free audit" does nothing outside Claude; decide what it does on the real site.

## 2026-10-20 · @claude GitHub Action setup
- **Done:** Claude Action live on the repo (PR #10 merged: `claude.yml`, `claude-code-review.yml`, `CLAUDE_CODE_OAUTH_TOKEN` secret). Test `@claude` comment on PR #9 got a reply in ~13s, no files changed.
- **Next:** Lauren and Scott can tag `@claude` in PR comments to get fixes. Scott to decide whether to keep `claude-code-review.yml` (auto-reviews every PR).
- **Ideas:** `deploy.yml` on `main` fails (403, `contents: read`); live deploys run from `GH`, so harmless, but worth fixing or limiting to `GH`.

## 2026-10-15 · Minimal draft reviewable in PR previews ([PR #9](https://github.com/mcfall-productions/mcfallprod_website/pull/9))
- **Done:** `.github/workflows/pr-preview.yml` now adds the minimal draft to every PR preview at `/pr-preview/pr-<number>/drafts/minimal/` (noindex). Checked locally: the page, red-pen title fix and images all load. `CLAUDE.md` explains how to review and fix it.
- **Done:** Pushed `review/minimal-homepage` and opened PR #9 into `GH`, Lauren as reviewer. Draft preview: https://mcfallprod.com/pr-preview/pr-9/drafts/minimal/ (checked live: page, red-pen title fix, images and script load; noindex).
- **Done:** Lauren commented 3 changes on PR #9. On Scott's "fix #2", audit step 3 now reads "Results will pop up in the bottom right in under 60 seconds" (pushed to the PR branch). The claude.ai review link is not republished.
- **Waiting on:** Scott: whether to do Lauren's #1 (remove the note under the audit button, the only fallback when the audit can't run) and #3 (more rise on the gold hero bars).
- **Next:** Merging #9 keeps the draft in every future preview.

## 2026-10-15 · Where the minimal site lives, and Lauren's access
- **Done:** Confirmed the minimal version with the red-pen title fix is on GitHub's `GH` branch (commit 7cd37d1) in `mcfall-website/minimal/`, matching https://claude.ai/artifact/54grxFFPugQwNP1QGanWd3. It is not on the live site.
- **Done:** Added a "Homepage drafts" section to `CLAUDE.md` so Lauren's Claude can find the drafts, the review link and the build requirement.
- **Done:** Committed and pushed to `GH` on Scott's OK (013ac16).

## 2026-10-14 · Preview links for pull requests (branch `pr-previews`, not pushed)
- **Done:** Fixed a LOG.md merge conflict after pulling (kept Lauren's "pushed live" entry and Scott's minimal-site entries).
- **Done:** On branch `pr-previews`: new `.github/workflows/pr-preview.yml` builds every pull request to https://mcfallprod.com/pr-preview/pr-<number>/ (noindex), posts the link on the PR, and removes it when the PR closes. `deploy.yml` now deploys with a step that leaves `pr-preview/` alone. `src/App.tsx` image paths follow the build's base path (live output unchanged). Typecheck, lint and both builds pass. Explainer: https://claude.ai/artifact/Vb9Zas9gdFbevBiH9Rkc5r
- **Done:** Pushed and opened [PR #8](https://github.com/mcfall-productions/mcfallprod_website/pull/8) into `GH`. Its preview https://mcfallprod.com/pr-preview/pr-8/ loads with all images.
- **Done:** CLAUDE.md now says feedback on a PR preview is posted as a PR comment, and Claude edits only when told "fix it" or "fix the PR comments".
- **Done:** Review SOP for Lauren written as a doc: https://claude.ai/code/artifact/59794d38-383a-4d11-9210-218af8011207. Lauren added as reviewer on PR #8; test comments deleted.
- **Done:** PR #8 merged into `GH` (0a48b2b). Live deploy passed with the new step; mcfallprod.com unchanged, `pr-preview/` kept on `gh-pages`. Branch `pr-previews` deleted. Previews and the comment rule now apply to every new PR.
- **Next:** After merging, a push to `main` still runs the old deploy from `main`'s own workflow, which would overwrite the live site and wipe previews. Decide whether to retire `main` or point it at `GH`.

## 2026-10-14 · Homepage rebuild pushed live
- **Done:** Lauren said to commit and push. The homepage rebuild (5–9 Oct entries below) is committed and pushed to `GH`, which deploys mcfallprod.com. Build passes.
- **Next:** Send a test email to team@mcfallprod.com. Close the Asana reminder task about pushing after Scott's review. Decide what to do with `main` and the Meta Pixel.

## 2026-10-14 · Minimal site: title fix section
- **Done:** On Scott's comment, replaced the "one title rewritten" section of the minimal version with a scroll sequence: an Outdated title (7 SECRETS To Start Long-Term WEALTH! EP 1194) gets red strike lines and three notes saying what changes and why (no all caps, remove the episode number, add the guest's name), then the Updated title appears (7 Secrets to Building Long Term Wealth | Lewis Howes). Added "using best practices" to that section and the Goldmine intro. Republished to https://claude.ai/artifact/54grxFFPugQwNP1QGanWd3.
- **Done (later):** "The School of Greatness" in the closing audit paragraph is now bold, italic and white, per Scott's comment. Title fix now uses hand-drawn red pen strokes, handwritten notes beside the words they mark (stacked under the title on phones), and a gold glint with sparks as the updated title fades in. "13-year back catalog" in the proof section is now white. Removed a stray red dot (pen-stroke cap) that showed before the strikes drew. Moved the "Add the guest's name" note above EP 1194. Sparkle on the updated title is smaller and lasts longer. Footer credit now reads "The School of Greatness with Lewis Howes and The Daily Motivation".
- **Waiting on:** Scott: which direction to carry forward (original or minimal), from 2026-10-13.
- **Next:** Nothing committed yet; `mcfall-website/` and `scrollcraft/` are still untracked on the `GH` branch.

## 2026-10-13 · Minimal, Apple-inspired site variant
- **Done:** Built a second review version of the site in `mcfall-website/minimal/`: white, grey and black tiles, system sans, one gold accent, details tucked into expanders, and a scroll moment where 1,950 dots turn gold. Published privately at https://claude.ai/artifact/54grxFFPugQwNP1QGanWd3. The original review page and its link are untouched. Checked by screenshot at desktop, phone width and reduced motion; not checked on a real phone.
- **Done (later, same day):** On Scott's comment, replaced the hero dot field with the bar graph from the original page, restyled grey, gold and black, growing as you scroll. Republished to the same link.
- **Done (later, same day):** Audit pop-up opens on load again in the minimal version, at Scott's request.
- **Waiting on:** Scott: which direction to carry forward (original scroll version or minimal).
- **Next:** Nothing is committed. `mcfall-website/` and `scrollcraft/` are untracked on the old `GH` branch; commit and push when ready.
- **Ideas:** A real phone pass; hooking the audit email box to a mail service (still unsent in both versions).

## 2026-10-09 · Referral partner page live at mcfallprod.com/referral
- **Done:** `public/referral/index.html` committed on its own and pushed to `GH` (commit 56e255b). It is a standalone copy of `mcfallProdBiz/sales-kit/referral-partner-page.html` wrapped in a full HTML document, marked noindex so search engines skip it. The homepage rebuild was not pushed: the live homepage is unchanged and those files are still uncommitted.
- **Next:** When the referral page changes, edit the sales-kit file, republish the artifact, copy it here again and push.

## 2026-10-09 · Back catalog copy brought in line with the 8 Oct offer (not live, not committed)
- **Done:** Three fixes in `src/App.tsx`. The website is no longer described as optional ("if you want it included" and "where you want updates made" are gone). Transcripts are named as published on the host and on each episode page. A new "The full suite" block in the Goldmine band lists the three free bonuses: three months of monthly tune-ups, the written style guide, the 60-day comparison. No prices. Typecheck, lint and build pass.
- **Done:** Review copy republished with these changes (Version 4): https://claude.ai/artifact/PuLBdxkkW7mANR1bdeTEvG. It was rebuilt by rendering `src/App.tsx` to static HTML with the built CSS inlined, image paths renamed to the lower-case hyphenated names already in the review copy, and the navy review bar kept.
- **Decided (Lauren, 2026-10-09):** Do not push yet. Push after Scott completes his Asana task "New McFallProd.com Website >> Review and lmk your feedback" (gid 1219235479029675).
- **Decided (Lauren, 2026-10-09):** Wayne stays on the site: a team makes us look more professional. Scott's trending guest idea goes on every relevant asset.
- **Done:** New block "When an old guest is suddenly everywhere" under the intro of the "why old episodes disappear" section in `src/App.tsx`. Review copy republished (Version 5). Lauren's reply posted as a comment on Scott's Asana task.
- **Waiting on:** Scott: finish the website review and mark the task complete. Since 2026-10-07.
- **Next:** A local scheduled task ("Remind Lauren to push the website once Scott's review is done", weekdays 9 AM and 2 PM) checks the Asana task and reminds Lauren. Then commit, push `GH` (this deploys), and send a test email to team@mcfallprod.com.

- 2026-10-08 · Buried Gold Report copy now says the report arrives within 48 hours (two sentences in `src/App.tsx`, from the sales-kit session). Needs rebuild and deploy. Not committed.

## 2026-10-05 · Homepage rebuilt: back catalog and production, new brand colors (not live yet)
- **Decided (Lauren, 2026-10-05):** The site leads with the back catalog work but stays about 60% back catalog, 40% podcast production. The School of Greatness catalog project can be named; Kat does not need to OK it. Contact address is team@mcfallprod.com.
- **Done:** Rewrote `src/App.tsx`. Back catalog (first five sections): headline with the SOG project numbers, why old episodes disappear, a Back Catalog Goldmine band (coal and gold), "Already have a team?", the free Buried Gold Report. Production (next three): "A complete podcast partner" with the four results numbers, the four services with pricing, and the nine shows. Then testimonials, the team and a final call to action. Back catalog copy comes from the approved sales page; no prices and no link to the sales page. Colors and fonts follow `mcfallProdBiz/brand/brand-colors.md` and are named in `tailwind.config.js`.
- **Done:** `index.html`: new title and description, link-preview image (`public/og.png`), tab icon (`public/favicon.svg`), Google Analytics tag `G-RJE415F7JT` (copied from `main`), fonts, and a duplicated root div and script removed. Company name is "McFall Productions" throughout. Typecheck, lint and build pass; checked at desktop and 390px width.
- **Done (later the same day):** The back catalog sections now say two things plainly: our own automation cleans up a big catalog in days or weeks depending on episode count, and we make the new titles, descriptions and show notes live ourselves on the client's podcast host and website. It is in the headline paragraph and in two new blocks inside the Goldmine band.
- **Done (later still):** New top of page: a one-line pitch for the whole company, "We make every episode earn.", with two blocks under it that jump to the back catalog half and the production half. The old headline, "Your next untapped revenue stream is already recorded.", now opens the back catalog half. Link-preview image updated to match. Lauren is reviewing in a local preview (`npx vite preview --port 4173`).
- **Done (review round, Lauren):** Headline is now "We make every podcast episode earn." A bar picture sits at the top, one bar per episode: old episodes, old episodes found again (teal) and new episodes (navy), standing on the two blocks they belong to and labelled as an illustration. The two block links read "See how we can transform your back catalog into a money-making machine" and "See how we can transform your raw recordings into a world-class show". Heading changed to "Already have a production team? Great. We work on different episodes." A review copy for comments is published at https://claude.ai/artifact/PuLBdxkkW7mANR1bdeTEvG (regenerate it from the built page after each change).
- **Removed from the page:** dark-mode toggle, "What sets us apart", the turnaround section (its "deliver early" line moved into pricing), the audio and video platform lists, and the long team bios (Wayne keeps a short credit). All of it is in git history.
- **Correction to the 30 Sep and 1 Oct entries:** the live site is built from the `GH` branch, not `main`. The last deploy (1 Jun 2026) is `GH` commit 038fdf8. `main` is older, still lists The Surgeon's Lounge, has uncompressed images, and has a Meta Pixel tag the live site never had. This work is on `GH`. Pushing either branch deploys.
- **Waiting on:** Lauren: OK to push `GH`, which puts this live. Since 2026-10-05.
- **Next:** Send a test email to team@mcfallprod.com before or right after going live. Decide what to do with `main`. Decide on the Meta Pixel.

## 2026-10-01 · Local copy caught up with GitHub
- **Done:** Fast-forwarded local `main` (21 commits) and `gh-pages` (11 commits) to match GitHub. Nothing was pushed and no site files were edited. Closes the 30 Sep "pull before the next site edit" item.
- **Next:** The checked-out branch is still the old `GH` branch. Switch to `main` before the next site edit. This LOG.md exists only on `GH`, so commit it there first or carry it over to `main`.

## 2026-09-30 · Old "Gh" pull request closed
- **Done:** Closed [PR #6](https://github.com/scottmcfalldev-bot/mcfallprod_website/pull/6) without merging. main already has the newer site (16 commits past the GH branch), and the PR would have brought back former-client images. The GH branch is kept on GitHub.
- **Next:** Local `main` is 21 commits behind GitHub and `gh-pages` 11 behind. Pull before the next site edit.
