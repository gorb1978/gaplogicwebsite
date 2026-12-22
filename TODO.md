# TODO (Claude-facing)

Working list of things to pick up next session on this repo. Check this file at the
start of a session and update it (mark done / add new items) whenever you touch
`apps.html`, `privacy.html`, or `index.html` — don't leave it stale.

## Open

- [ ] **D-076 (2026-12-22 16:03, THE PUSH): IN PROGRESS, NOT PUSHED.** Done locally: the five privacy boxes (GapMed,
      GapCalc, GapFluid, GapWater, GapReintro) inserted word for word from drafts/privacy/final/ right after the GapPlant
      box (same legal-section), local commit after cece2c7. Checks: tags balance, local links resolve, no overflow at
      390px (iframe) and 1280px, no drafts/ or qa/ in the diff, "Last Updated: December 2026" kept. qa-reviewer second
      check: PASS, no MUST. That run had already finished its report, so it did not push. **Next run:** (a) confirm GapOwe 1.0.5 is really live
      (reviewer SHOULD: GapOwe/STATUS.md 12-22 14:58 still says "Production 1.0.4 vc7, waiting on Josh's Submit of 1.0.5",
      while D-067 says live at 10%); if it is not live, leave 9547065 out of the push; (b) push once with an estimated
      50+ credits (~65 estimated 12-22, origin/main still 6d4a2a4 from 12-21, so no deploy on 12-22); (c) live check:
      privacy.html should have 11 "What It Keeps and Where" boxes (5 live before); (d) record D-076 in
      COWORK_DIRECTIVES_DONE.md. Do not commit the uncommitted CLAUDE.md STOP note with it (not this run's change).
      Reviewer SHOULDs for a later batch (each needs Josh's OK for privacy.html): line ~325 "only ever copied off your
      phone" (banned absolute wording; it also contradicts GapFluid's PDF/CSV exports); lines ~316-317 "We deliberately
      exclude app settings" contradicts the GapMed/GapCalc boxes (settings in the backup), so add an exception line or narrow
      it to GapRegister. NITs: section 7's no-network list lacks GapMed, GapCalc and GapWater; GapLock is named in the
      section 1 list and the section 7 list although it is not live; the GapPlant card says "one-time Pro unlock" in the badge but
      "one-time purchase" in the Pro heading.

- [ ] **D-067 + D-068 BATCHED DEPLOY: ALL FOUR ITEMS READY, WAITING FOR THE PUSH (local commits only; do not push before
      Cowork's push directive).** Josh's yes (D-067, 2026-12-22 08:18 via Cowork) is for ONE deploy with exactly these
      changes; D-068 (2026-12-22 08:37, Josh: "you can add gaplant as part of that deploy") added item (4),
      pushed the day GapIncident 1.0.8 (vc9) shows live on Play. Cowork writes a short directive then. The push also needs
      50+ Netlify credits and no other deploy that day; if lower, hold and report. Nothing else goes into this deploy.
      (1) **GapIncident card** (apps.html; D-067 item 1, from GapIncident/design/website/apps_card_draft.html, Q-25 = A):
      badge "Free ($3.99 Pro IAP)" -> "Free (one-time Pro unlock)"; Pro heading "GapIncident Pro ($3.99)" -> "GapIncident Pro
      (one-time unlock)"; Free line "Up to 10 pictures, kept as they are, and your first evidence package." -> "Up to 5
      pictures, kept as they are."; Pro lines -> "More cases." / "More pictures." / "The evidence package: a ZIP ...". The
      longer live Core Philosophy (safety text) is kept, as the draft's own note says. Swept index.html, llms.txt, /press/,
      the 5 guides, /tools/, JSON-LD: no other "10 pictures" or free-first-package text anywhere (grep zero hits).
      NB: until 1.0.8 is live the Play listing still says "up to 10 pictures" and "Your first one is free" (checked
      2026-12-22), which is why this waits for 1.0.8.
      (2) **GapPlant card** (apps.html; D-067 item 2, from GapPlant/design/website_card_draft.html). GapPlant is live on
      Play (listing "Updated on Dec 21, 2026", checked 2026-12-22). Every line checked against the live listing: dropped
      "Dark, light or system theme, and text up to 200%." (not in the listing) and the "no internet permission" sentence (the
      live listing's PRIVATE BY DESIGN no longer carries it, although the D1(b) check on Play's vc4 passed:
      GapPlant/qa/evidence/d1b_vc4_2026-12-21/; it can come back once the listing says it). Added "no tracking" (in the
      listing) and "A single payment, never a subscription." No price anywhere. Play link with `&listing=website`, QR
      `tools/qr/gapplant.png` (node qrcode, `{margin:2, scale:5}`, the settings that reproduce gapincident.png byte for
      byte), icon `Gap Plant App Icon.png` (copied from GapPlant/design/store/icon_512.png, 512 px, 51 KB). No video embed:
      the draft's video was Unlisted until launch and D-052 replaces the Short on launch day; add one in a later batch
      once Cowork names the public video. Not added (outside D-067's "only these three changes"): GapPlant on the
      index.html home cards, apps.html JSON-LD, llms.txt, /press/, sitemap. Next batch.
      (The GapPlant privacy.html entry is now item (4), D-068.)
      (3) **GapOwe "Lent items" as Pro** (D-060, local commit 9547065; kept). apps.html GapOwe card: "Lent items" is the
      first Pro line; same move on `/guides/offline-iou-tracker-android/`. Condition met: GapOwe 1.0.5 is live at 10%
      (D-067). Other mentions only say GapOwe tracks lent items, so they stay.
      Checks 2026-12-22: tags balance (html.parser, 0 unclosed), all 62 local src/href in apps.html resolve, no "$" amount
      in either card, rendered at 1280px and in a 390px iframe in headless Edge. Netlify credits estimated ~65 now (~85
      before the 12-21 D-053 push, -15 for it, ~3/day traffic); not readable from here. Billing period ends the 28th.
      (4) **GapPlant privacy section** (privacy.html; D-068, Josh's OK for this one privacy.html change): the box from
      GapPlant/design/website_privacy_draft.html as written (comment block dropped), after the GapIncident box. Facts
      re-checked 2026-12-22: GapPlant AndroidManifest removes INTERNET/ACCESS_NETWORK_STATE; D1(b) on Play's vc4 PASS.
      Also added GapPlant to section 7's billing-library list ("In GapFluid, ..., GapIncident and GapPlant it has no
      network access"), the list the other no-internet apps use. The intro app list already named GapPlant. Not
      changed: GapPlant needs no "Android system backup" exception paragraph (its backup is on, the default rule), it is
      not an 18+ app (section 10), no other app's text. "Last Updated: December 2026" kept (month format): **if the push
      slips into January, change it to "January 2027" in the push run.** Checked 2026-12-22: tags balance, 5 local
      links resolve, rendered at 1280px and in a 390px iframe in headless Edge.
      **After the push:** fetch privacy.html (has "GapPlant: What It Keeps and Where"), apps.html (GapIncident Free list has "Up to 5 pictures", no "10 pictures"/"first";
      GapPlant card, icon and tools/qr/gapplant.png return 200; GapOwe Free list has no "Lent items") and the IOU guide.

- [x] **2026-12-21 (directive D-053, Josh's yes for this one deploy; launcher website run):** (1) apps.html wording:
      GapRegister "All data is kept in a local SQLite database on your device, and we never receive it." -> "GapRegister has
      no account, no bank login and no servers of its own." (backup caveat now says "your GapRegister records"; NOT "no
      internet permission": the directive's own rules say GapRegister's D1(b) is not on file yet). GapJournal "...no servers
      and no accounts of its own: your journal is stored on your phone, and nothing you log is sent to us..." -> "GapJournal
      has no account and no servers of its own." GapRegister Pro "Receipt photo attachments (stored locally)" -> without
      "(stored locally)". index, tools, sleep-diary: no other hits. (2) G-018A from Antigravity, every line re-checked:
      `/llms.txt` (rewritten: no prices, no personal email, no "1-star" story, "no internet permission" only for GapFluid,
      disclaimers on health/money apps); `/press/` (fact sheet, 12 live apps with icon/Play/details links, logo, YouTube,
      support@ only; no names, address, phone, promo-code offers or numbers); 5 answer-first guides under `/guides/<slug>/`
      (offline-cbti-sleep-diary, offline-iou-tracker-android, offline-fluid-restriction-tracker,
      offline-checkbook-register-no-bank-login, offline-woodworking-fraction-calculator), each with FAQPage JSON-LD matching
      the visible FAQ, no prices anywhere on them, paper-vs-app tables (no competitors, no made-up numbers), Play button with
      `&listing=website` + QR. Sitemap: 5 guides + /press/ added, apps.html lastmod 12-21. (2d) the corner QR on each
      /tools/ printable already exists (D-044 print footer, bottom-left of the sheet, `tools/qr/<pkg>.png` = the Play URL
      with `&listing=website`), so no change; sleep-efficiency-calculator has no printable sheet (its PDF is /sleep-diary/).
      Checked at 390px (iframes) and 1280px in headless Edge; tags balance; links resolve. Netlify credits estimated ~85
      (197 on 12-10, then deploys 12-10, 12-15, 12-18, 12-20 at 15 each, ~3/day traffic); not readable from here.
      Pages are generated by a scratch script; edit the HTML directly from now on.
      Pushed 2026-12-21 00:13 as 6d4a2a4 (one deploy); live at once: llms.txt, /press/, 5 guides, sitemap, apps.html all
      HTTP 200, new wording live, removed wording 0 hits live and in the repo. bridge_outbox line written (Cowork tells
      Antigravity to resubmit sitemap.xml). This TODO note is a local commit, not pushed (goes out with the next batch).
- [ ] **privacy.html data-location wording (D-053 item 1 sweep, cannot do without Josh's OK for privacy.html):** "All
      schedules, ledgers, notes, logs, and profiles you create are stored on your personal device" (section 1), GapRegister
      box "Every transaction, category and setting lives in a single database on this device, and we never receive it",
      GapSeizure / GapApprentice boxes "kept in a database on your phone". Needs a directive with Josh's (or the legal
      review's) OK for privacy.html.
- [ ] **D-071 (2026-12-22): privacy boxes DRAFTED for GapMed, GapCalc, GapJournal, GapFluid, GapWater, GapReintro** in
      `drafts/privacy/<app>.html`, request `qa/approvals/2026-12-22-privacy-drafts-d071.md` (both local only: drafts/ and qa/ are in
      .git/info/exclude so they never reach the public repo or a deploy). privacy.html NOT changed. "No internet permission" only for
      GapJournal vc51, GapFluid vc4, GapWater vc6/vc5 (live D1(b) PASS); missing for GapMed vc37, GapCalc vc24, GapReintro vc7. Also
      not backed for the live build: privacy.html section 7 "no network access" for GapReintro, apps.html GapCalc "zero network
      permissions". Next: Cowork/reviewer verdict, then a directive with Josh's OK to add the boxes.
- [ ] **Live Play apps with no own box in privacy.html (D-068 item 3, report only, nothing changed):** GapMed, GapCalc,
      GapJournal, GapFluid, GapWater, GapReintro (and GapRegister has only the "Example" box). Each is still covered by the
      general sections, and GapFluid/GapWater/GapReintro are named in the backup section and section 2. Adding boxes needs
      a directive with Josh's OK for privacy.html. (GapLock has a box but is not live on Play.)
- [ ] **Older apps.html permission wording to re-check against D1(b):** GapCalc card ("requests zero network
      permissions", "No network permissions required whatsoever") and GapOwe ("No internet permission: GapOwe can't send
      your data anywhere"). Not in D-053's scope; confirm each app's live-build D1(b) evidence or soften.
- [ ] **No site page links to /press/ or /guides/ yet** (only llms.txt, the sitemap and the press page itself). Consider a
      footer "Press" link and a guides list on /tools/ in the next batch.

- [x] **2026-12-20 (directive D-047 item 2, Josh's yes for this one deploy; launcher website run):** robots.txt + sitemap.xml
      (/, apps.html, /tools/, /sleep-diary/, the 12 tool pages, privacy.html; no unreleased apps); index.html head: Google
      site verification meta, meta description, canonical, Open Graph, Organization JSON-LD; apps.html head: description,
      canonical, Open Graph, SoftwareApplication JSON-LD for the 12 live apps (no prices, ratings or review counts).
      Mobile nav: under 768px the nav links now wrap into a visible row instead of `display:none`, on index, apps,
      /sleep-diary/, /tools/ and the 12 tool pages (checked in 390px iframes and at 1280px).
      Homepage: GapGarage and GapIncident cards added; GapBudget, GapLock and GapNotes cards removed from index.html and
      apps.html (approved 2026-12-18). GapMed/GapBudget/GapJournal icons resized to 256x256 (3.8 MB/4.6 MB/0.9 MB -> ~50-60 KB).
      apps.html prices: $5.99 GapFluid, GapJournal, GapApprentice, GapSeizure, GapReintro; $4.99 GapCalc, GapOwe; others
      unchanged. GapSeizure Pro line now "Local pill photos and a "questions for my doctor" notepad that goes into your PDF."
      Netlify credits could not be read from here (no CLI/API access); estimated well above 50 from the logged history
      (197 on 12-10, about three deploys since). After this push: Cowork tells Antigravity to verify Search Console and
      submit the sitemap (bridge_outbox.txt line written).
- [ ] **privacy.html mobile nav still hidden under 768px** (`.nav-links { display: none; }`). D-047 had no OK to change
      privacy.html, so it was left alone. Needs a directive that carries Josh's OK for privacy.html (one-line CSS fix, same as
      the other pages). privacy.html's policy text still names GapBudget and GapLock (app lists, GapLock permissions section);
      fine for a policy that covers future apps, but review when privacy.html is next opened.
- [ ] **Unused icons:** `Gap Budget App Icon.png` and `Gap Lock App Icon.png` are no longer referenced by any page (cards
      removed 2026-12-20). Keep for when those apps ship, or delete in a later batch.
- [ ] **/sleep-diary/ nav has no "Free Tools" link** (only Home, Applications, Privacy Policy). Add in the next batch.

- [x] **2026-12-18/19 (Josh approved the tools pages 29b0211 and one push):** Pinterest `p:domain_verify` meta in index.html head;
      footer social links (YouTube, TikTok, Instagram, Pinterest; new tab, rel=noopener) on every page incl. /sleep-diary/;
      QR code (110px, white padding, "Scan to get it on your phone", hidden under 700px) under every live-app Play button on
      apps.html, sleep-diary and the tool pages. The Play button URLs on apps.html and /sleep-diary/ now carry
      `&listing=website` too, so every QR decodes to exactly its button URL (36 QR images decoded with jsQR: all match).
      index.html has no Play buttons (only "View Details"), so no QR there. GapBudget/GapLock/GapNotes "Coming Soon" cards are
      unchanged (no QR). Pushed once; see the commit hash in the chat report. After D-043: if the real website listing name
      differs from `website`, change it in apps.html, sleep-diary, 12 tool pages and regenerate tools/qr/*.png.
- [x] **2026-12-18 (D-044 revisions; Josh approved them, pushed 2026-12-19 with the social/QR commit):** (1) 32px margin below every
      "Print or save as PDF" button; (2) "Only you can see what you type here. Nothing is saved; refresh to clear."
      on every tool with input boxes; (3) print footer (inside the sheet) with a static QR PNG (`tools/qr/<pkg>.png`,
      generated locally with the node `qrcode` package, same URL as the page's Play button incl. `&listing=website`;
      if the D-043 listing name changes, regenerate the PNGs) and "Tired of paper? Log this on your phone: <App>, free on
      Google Play."; (4) board-foot-calculator -> `fraction-decimal-chart` (1/64 chart, board foot formula kept);
      (5) water-intake-calculator -> `water-intake-tracker` (printable daily tracker, no formula); (6) iou-split-calculator ->
      `iou-log` (lent/borrowed tables); (7) apprenticeship sheet: supervisor initials column and both signature lines removed;
      (8) hub, canonical URLs, titles and meta descriptions updated. sleep-efficiency-calculator has no printable sheet
      (it links the /sleep-diary/ PDF), so it got the privacy line but no QR footer. Printed in headless Edge: every sheet is
      one page again (check register, seizure log and IOU log had their blank rows trimmed to make room; FODMAP calendar
      was already 3 pages). The old URLs (/tools/board-foot-calculator/ etc.) were never pushed, so no redirects are needed.
      Still to do: Josh preview, Cowork D-042 review, then a single push.
- [x] **2026-12-17 (directive D-044 item 1; pushed 2026-12-19):** 12 free tool and printable
      pages under `tools/<slug>/index.html` plus a hub `tools/index.html`, and a "Free Tools" nav link on
      `index.html` and `apps.html` (privacy.html not touched). Slugs: sleep-efficiency-calculator (Gap Journal,
      links /sleep-diary/), fluid-limit-converter (GapFluid, + daily fluid log), iou-log (GapOwe; renamed 12-18),
      mpg-calculator (GapGarage, + oil change log), fraction-decimal-chart (GapCalc; renamed 12-18),
      fodmap-reintroduction-schedule (GapReintro), medication-schedule (GapMed), seizure-log (GapSeizure),
      incident-log (GapIncident), check-register (GapRegister), apprenticeship-hours-log (GapApprentice),
      water-intake-tracker (GapWater; renamed 12-18, was a calculator with the same formula as the app's Pro goal calculator: 35 ml/kg + activity +
      climate + pregnancy/breastfeeding, rounded to 50 ml). Plain HTML + inline JS, no external requests, no
      storage, no cookies; printables print to PDF from the browser (landscape where wide; print shows only
      the sheet). Every page was rendered in headless Edge (results checked, one script bug fixed: a function
      named `top` clashed with window.top), tags balance, banned-claim grep clean.
      **Before the push:** (1) each "on Google Play" button uses
      `https://play.google.com/store/apps/details?id=<pkg>&listing=website`, the planned D-043 website source
      listing. Play Console issues the real URL when Cowork creates each app's "website" custom listing; if
      the name differs, change it in all 12 pages (one string per page; Play shows the default listing for an
      unknown name, so the link still works meanwhile). (2) Cowork reviews the page text under D-042.
      (3) Josh or Lee pushes once, with 50+ Netlify credits. After the push: fetch /tools/ and all 12 pages
      (HTTP 200), check the nav link, and point the GapJournal card's printable link at
      /tools/sleep-efficiency-calculator/ if wanted (not changed now).
- [ ] **2026-12-10 (pushed with Josh's OK; Netlify 197 credits before the push):**
      new page `/sleep-diary` (`sleep-diary/index.html` + the GapJournal printable PDF copied from
      sleepdraft/design/marketing/printable), linked from the GapJournal card; privacy section 7
      in-app rating sentence. GapOwe Play button was already live (`7a5ffd8`). After the push:
      check (done on push day, see below) /sleep-diary loads, the PDF downloads, and the privacy line is live.
- [ ] **2026-12-07 (daily push, Netlify 221 credits):** GapOwe switched to its Play link
      (Coming Soon removed) and its video changed to `lb7ptZOohkg`. GapGarage already matched
      its draft (live since `74d9bea`); no change. GapOwe's "no internet permission" rests on the
      Play-installed vc2 check (qa/p8_phone_checks.md); its STATUS.md plans the Production-APK
      check after vc6. This closes the GapOwe "swap # for the Play link" item below.
- [ ] **2026-12-01, second push (Josh approved as an exception):** GapIncident card switched
      to its Play link; privacy.html got the Q-15 corrections (GapIncident draft changes 1-5).
      Change 6 (18+ sentence) applied: Josh confirmed Play shows "18 and over". Card now has the
      listing's full safety warning; privacy date is December 2026. Q-19 answered A.
      GapApprentice "board-ready" wording was already fixed (`eeee611`, `131bc65`); no change.
      GapOwe card unchanged. This closes the GapIncident "Coming Soon" and billing-diagnostics
      parts of the item below. Still open: the "no internet permission" check on Play's own APK
      for the production build (so far: Play build 2 PASS).
- [ ] **2026-12-01 (Josh approved; one push, 262 credits):** GapGarage card switched to the
      Play link (live; Play-APK check on vc5 in its STATUS.md found no INTERNET, so the
      no-internet line is covered). GapOwe video now `EkejwuxPZvc` (still in review, button
      unchanged). GapIncident added (Coming Soon): card, icon, privacy box, written from its
      listing text, brief and manifests. When GapIncident goes live: Play link, and confirm a
      Play-APK check on the live build (so far: Play build 2 PASS, 1.0.2 AAB/APK PASS).
      No `index.html` home cards for GapGarage or GapIncident; GapIncident has no video on
      its card; neither is in the section 7 billing-diagnostics list.
- [ ] **GapGarage added 2026-11-30** (Josh approved in chat; one push, Netlify at 282
      credits): `apps.html` card (Coming Soon, video `-RsZt4OO3zg`), icon, `privacy.html`
      box. Permission wording checked against the 1.1.0+5 manifest (no INTERNET or
      ACCESS_NETWORK_STATE; no change needed). When it reaches Production: swap `#` for
      the Play link and remove "Coming Soon". Not done (not in the request): no
      `index.html` home card; GapGarage not added to the section 7 billing-diagnostics
      list; no GapGarage line in the Android backup section (its cloud backup is off,
      phone-to-phone transfer is on). "No internet permission" rests on the AAB and
      bundletool APK check, not D1(b) on Play's own APK: re-check before it goes live.
- [ ] GapOwe deploy: `Gap%20Owe%20App%20Icon.png` returned 200 on 2026-11-30, so the
      older deploy-check item below can be closed once D-030's records are updated.
- [ ] **DEPLOY CHECK, 2026-11-25:** `98cb338` (GapOwe) reached GitHub `main` at 00:04 but
      was not live 9 minutes later (apps.html still the old page, icon 404). See if it
      is live; if not, it is Josh's Netlify step in `HUMAN_TASKS.md`.
      Still not live at 00:41, also after a second push (`b82877c`). Once live: compare the
      pages, tell GapOwe (OWNER_NOTES) P9 is done and close D-030. Do NOT add the card again.
      **2026-11-26 05:00 (second D-030 run): still NOT live.** apps.html, privacy.html and
      index.html return 200 but hold 0 GapOwe hits (repo: 7 / 11 / 3), `Gap%20Owe%20App%20Icon.png`
      404, and GitHub shows no Netlify commit status for any push. D-030 was logged "cannot do"
      (Josh's Netlify step). Once live: compare pages, write GapOwe OWNER_NOTES "P9 done" and add a
      `done` row for D-030 to COWORK_DIRECTIVES_DONE.md.
- [ ] GapOwe: when Josh says it is on Production, swap `#` for
      `https://play.google.com/store/apps/details?id=com.gaplogic.gapowe` (404 on
      2026-11-25), remove "Coming Soon", and re-check the listing text.

- [ ] Live-list check 2026-11-18: live on Play = GapJournal, GapMed, GapCalc,
      GapRegister, GapFluid, GapApprentice, GapWater, GapSeizure, GapReintro (all nine
      cards carry a working Play link; the three newest return 200 with the right
      title). Coming Soon = GapLock (Internal testing), GapBudget (restarting),
      GapNotes. The GapVitals mismatch was fixed 2026-11-19 (removed, D-007).

- [ ] `GapApprentice/PRIVACY_POLICY_DRAFT.md` §4 (a refund paragraph for section 6)
      was not applied; the refund rule is already described inside the GapApprentice
      box in section 1, so it would be a duplicate. §3 (the hour-target disclaimer)
      is now in section 4, but with the shorter end-card wording rather than the
      draft's longer paragraph (see Recently resolved). If Josh wants the longer
      text, it adds the 4,000 to 16,000+ hour range, the federal 8,000-hour preset
      baseline and a "GapLogic is not responsible for a submission based on a preset
      you did not confirm" sentence.
- [ ] Swap the `splash_logo.png` placeholder for GapNotes once that app actually
      exists (no folder for it anywhere in `StudioProjects` as of 2026-08-12 — it's
      a pure "coming soon" placeholder card right now).
- [ ] Update "Download on Google Play" `#` placeholder links to real Play Store URLs
      as each remaining app (GapBudget, GapWater, GapSeizure, GapReintro,
      GapLock) actually goes live — and remove its "Coming Soon" `<p>` in the same
      edit. As of 2026-10-29, GapWater, GapSeizure, GapReintro and GapLock were on
      closed/internal testing only (per Josh); GapBudget has not been
      checked since 2026-08-15 (404 then). Check each folder's
      `LAUNCH_CHECKLIST.md`/`STATUS.md`, then verify the Play URL returns HTTP 200
      with the app's title before switching (curl with a browser User-Agent works;
      WebFetch can't read the page body). These six are exactly the cards carrying
      the "Coming Soon" label on the live site (GapNotes is separate: it has a
      "Coming Soon" badge and no Download button). GapFluid, GapMed, GapCalc,
      GapRegister, GapJournal and GapApprentice already have live links. GapSeizure: live link added 2026-11-15 (vc3 on Production; Play URL HTTP 200, title "GapSeizure: Seizure Diary").
- [ ] Periodically re-sweep each app folder's most recent .md docs (README, HANDOFF,
      TODO, HUMAN_TASKS, SPRINT_HISTORY, STORE_LISTING) against `apps.html` /
      `privacy.html` — app docs update faster than the site, so treat the site as
      the thing that's usually behind unless proven otherwise (verified 2026-08-12,
      found several apps had stale copy: GapCalc, GapRegister, GapJournal all had
      shipped features missing from their site cards).

## Recently resolved

- [x] **2026-11-25 (directive D-030, approved by Josh, privacy section included): GapOwe
      added to the site.** `98cb338`: `apps.html` `#gapowe` card (Coming Soon, `#` link,
      video `87Rsv8zc3Ks`, unlisted on YouTube, oEmbed 200), home card on `index.html`,
      `Gap Owe App Icon.png`, and in `privacy.html`: a GapOwe box in section 1, the app
      list, an Android backup exception (allowBackup=false, data extraction rules exclude
      all), the financial disclaimer, the section 7 network sentence, 18 and over in
      section 10, and "Last Updated: November 2026". "No internet permission" is backed by
      the Play-installed builds (vc1 `GapOwe/qa/p8_play_apk_check.md`, vc2
      `GapOwe/qa/p8_phone_checks.md`: 0 INTERNET lines). Text follows GapOwe's Play listing.

- [x] **2026-11-19 (directive D-007, approved by Josh, privacy.html included): GapVitals
      removed from the site.** `64de607`: the `apps.html` `#gapvitals` section, the
      `index.html` home card (and its `apps.html#gapvitals` link), `Body Log App Icon.png`
      (`git rm`; live URL now 404), and GapVitals from the two shared app lists in
      `privacy.html` (intro list in the opening paragraph, health-services disclaimer).
      `privacy.html` had no GapVitals-only box. Its "Last Updated: October 2026" line
      was left as is (not asked for). Live check: all three pages HTTP 200, zero hits for
      GapVitals / Body Log / bodylog, 12 app sections and 12 home cards. Remaining
      mentions are only in these docs and `ADMIN_AGENT_PROMPT.md` (history / "dropped").

- [x] **2026-11-06: GapApprentice card, "Board-ready PDF export" reworded to "A clean PDF you can share with your program or employer"** (Josh). No other "board-ready" wording exists on the site; never claim a board accepts the PDF.
- [x] **2026-11-04: all-site videos and text review against the app listings.
      PREPARED, NOT YET PUSHED (waiting for Josh's OK on the diff; add the commit
      hash here after the push).**
      Josh approved 2026-11-04 with one change: "no internet permission" stays only
      where STATUS.md shows a D1(b) PASS on that app's live/latest build. Kept: GapFluid
      (vc3 live), GapApprentice (vc2 live), GapWater (vc3), GapSeizure (vc2), GapReintro
      (vc4). Removed from the cards (and index/privacy where they appeared): GapMed (live
      1.1.0 predates automatic protection being off; only the 1.1.1 AAB proof exists),
      GapRegister (live 1.2.1 has an AAB manifest check but no D1(b) on Play's APK),
      GapBudget (no build), GapLock (AAB scan only, no D1(b)). Re-add each when its
      STATUS.md records a D1(b) PASS on the live build.
      - Closed the GapApprentice "no internet permission" item: the real-phone check
        passed on 2026-11-01 (Josh's S24 Ultra, vc2 from Closed testing; `dumpsys`
        shows only BILLING plus the app's own DYNAMIC_RECEIVER permission; D1(b) PASS
        on the delivered base.apk). So those lines on the site (privacy.html section
        1 box and section 7 sentence, and the card) are backed by all three checks:
        Play's APK for vc1 and vc2, and a real install. Re-run the claim for any
        later version.
      - Videos: GapMed `x3-u_7c9RuQ` (replaces the older `592kIqdtFIo`), GapCalc
        `YLdAAQJbgto` and GapJournal `Ko6yCz3mwCk` added; the other six embeds were
        already right. Every ID was checked against the app's STATUS.md and YouTube
        oEmbed (all HTTP 200 with the right titles).
      - Rules Josh set for this pass, to keep applying: no prices on a card unless
        that app's listing shows one (GapMed, GapWater, GapReintro now say "one-time
        unlock"); no "clinical"/"Consensus Sleep Diary"/"medical-grade"/"Smart Alarm"
        on GapJournal (it's the "Wake-up Alarm"); GapMed is a reminder tool, not a
        medical device, with no adherence or health-outcome claims; no "your data
        stays on your phone"-type absolute location claims; "no internet permission"
        or "the app itself can't send your data anywhere" only where that app's
        listing says so (GapVitals' listing doesn't, so its card no longer says it).
      - Where an app has no current `STORE_LISTING.md` (GapMed: retired as
        `STALE_STORE_LISTING.md`; GapLock: listing text is in
        `tools/play-publish/full_description.txt`), the live Play listing or that
        file was used instead. GapVitals' and GapBudget's `STORE_LISTING.md` are
        June-era (BodyLog / ClearBudget) and were used only for the rules above.
- [x] **2026-11-04 (Josh approved the push): GapApprentice is live on Google Play.**
      Its `apps.html` card lost the "Coming Soon" label and its button now points to
      `https://play.google.com/store/apps/details?id=com.gaplogic.gapapprentice`,
      same markup as GapRegister/GapJournal/GapCalc (`target="_blank"
      rel="noopener noreferrer"`). The Play URL was checked first: HTTP 200, title
      "GapApprentice: Hour Logbook - Apps on Google Play". `privacy.html` already
      listed GapApprentice (intro list, section 1 box, backup exception, section 4
      hour targets, section 7, children's privacy), so nothing changed there. Six
      cards still say "Coming Soon". The "no internet permission" check item at the
      top of Open is still open: going live on Play doesn't close it.
- [x] **2026-10-29 (approved by Josh in Cowork): hour-target disclaimer and root
      cleanup.** `56897fd`: `privacy.html` section 4 gained "**GapApprentice Hour
      Targets:** GapApprentice is a record-keeping tool. Confirm hour requirements
      with your program or licensing board." (the wording approved for its video end
      card, `GapApprentice/design/video/script.md`). The no-internet lines stay, as
      Josh said (D1(b) PASS on Play's APK for vc1 and vc2). Then the five unused
      root files were removed with `git rm` after re-checking that no site file
      referenced them (the only other hit anywhere in StudioProjects was a local
      Downloads path in a GapJournal QA note): `Gap Calc App Icon_old.png`,
      `Gap Med App Icon_old.png`, both `Gemini_Generated_Image_*.png`,
      `gemini-svg.svg`.
- [x] **2026-10-29 (approved by Josh in Cowork): GapApprentice on the site, new
      cards, videos, icons.** Commits `5caa043` (privacy, pushed first because it
      was urgent) and `3b12615` (everything else); both confirmed live on
      gaplogicsoftware.com the same day.
      - `privacy.html`: GapApprentice added to the intro list; a section 1 box
        (what it keeps, permissions = no internet permission and only Google Play
        billing, backups and exports, the refund rule); a backup-exception
        paragraph (allowBackup=false, every cloud-backup and device-transfer domain
        excluded, only the user's own backup file leaves the phone); the billing
        diagnostics sentence in section 7; "intended for people aged 18 and over" in
        children's privacy (the app's own draft said "unchanged", Josh's brief
        listed children's privacy, so this one sentence is the only addition there;
        it matches its Play target audience of 18+). Facts were checked against the
        app's manifest, backup rules, `STATUS.md` (D1(b) PASS 2026-10-23 on version
        1 and 2026-10-27 on version 2), `PLAY_CONSOLE_ANSWERS.md` and
        `lib/services/pro_ownership.dart`, not just the brief.
      - `apps.html` + `index.html`: new GapApprentice card (Pro $3.99, listing
        copy, includes the hour-targets-are-a-starting-point caution) and GapLock
        card (draft `ab47f6a` revalidated against GapLock's approved listing text:
        $2.99 Pro, no INTERNET, backup off; used its real icon instead of the
        placeholder; the local `gaplock-card` branch is now superseded). Both
        "Coming Soon", no Play link. Home-page cards added for both.
      - Videos (YouTube embeds, GapMed's markup): GapRegister replaced (the old id
        `Ie5pctdzmXk` went private, returns 403), plus GapFluid, GapWater,
        GapReintro, GapSeizure and GapApprentice added. All six ids returned 200 on
        YouTube oEmbed with the right titles, and the players were seen rendering
        on the live page.
      - Icons, resized to 256 px (web size, like GapFluid's): GapRegister and
        GapCalc (sparkle removed, from `design/store/*_no_sparkle.png`), GapWater
        (the newer clean store icon in `assets/images/app_icon_512.png`; it has no
        `design/store` icon), GapSeizure (replaces `splash_logo.png`; also fixed on
        its home card), GapApprentice and GapLock (new). GapReintro's home card
        also switched from `splash_logo.png` to its real icon. Left unchanged
        because they match or have no newer file: GapFluid (same image), GapReintro
        (identical), GapJournal (repo icon is byte-identical to the site copy),
        GapMed (no store icon file in its repo; its `assets/icon.png` is the old
        design, byte-identical to `Gap Med App Icon_old.png`, so the site's newer
        icon was kept).
      - Noticed then, since removed (see the entry above): five unreferenced
        files in the repo root. Still open: the GapMed (3.8 MB),
        GapBudget (4.6 MB), GapVitals (1.3 MB) and GapJournal (0.9 MB) card icons
        are still the old full-size originals; they could be web-sized like the rest.
- [x] 2026-10-17: GapLock added to `privacy.html` (intro list, permissions box in
      section 1, backup exception, section 5 app-locking limits line, section 7
      billing line, children's privacy). Approved by Josh in Cowork.
- [x] **GapCalc Download button is live — 2026-10-07 (app is on Play at 1.0.12).**
      Play URL verified HTTP 200 with the title "GapCalc - Apps on Google Play"
      before switching; "Coming Soon" removed, same markup as the other live
      buttons (commit `a30eadd`). Confirmed on the live `apps.html`: four Play links
      (GapMed, GapRegister, GapJournal, GapCalc), six cards still "Coming Soon".
      The GapCalc card's feature copy was not touched in this change.
- [x] **GapRegister and GapJournal Download buttons are live — 2026-10-07 (Josh
      approved the push).** Both Play URLs verified HTTP 200 with the right titles
      ("GapRegister – Income & Expense", "Gap Journal: Sleep Diary") before
      switching; "Coming Soon" removed from both cards, buttons use the same
      `target="_blank" rel="noopener noreferrer"` markup as GapMed. GapJournal's
      card also moved CSV export to Free and renamed the Pro item to "AI-Ready
      Summary Export" (commit `60b285e`); GapRegister is `9f3c159`. Confirmed on the
      live `gaplogicsoftware.com/apps.html`: three Play links (GapMed, GapRegister,
      GapJournal), seven cards still "Coming Soon". This supersedes the old
      "GapRegister is still 404ing" item from 2026-08-15, which was removed.
- [x] **GapFluid privacy wording (2026-10-06, approved by Josh).** `privacy.html`:
      "Last Updated" now October 2026; the Android-backup section says GapFluid is
      the exception (Auto Backup and device transfer off, only the user's own
      backup file leaves the phone); section 7 explains the Play Billing library's
      Google diagnostics component, which has no network access in GapFluid. Only
      GapFluid is named, since it's the only app whose merged manifest was checked.
      The GapFluid card's Free list gained "Free backup & restore" the same day
      (approved by Josh after seeing the diff).

- [x] **Fixed the 2 remaining unfixed instances + the heading, from the 2026-08-28
      sweep — same day.** `apps.html` GapJournal and GapWater Core Philosophy text
      now carry the same Android-backup caveat as GapVitals/GapRegister/GapBudget.
      `privacy.html`'s Section 1 heading reworded from "100% Local Architecture" to
      "Local-First Architecture" so it doesn't contradict the corrected body text
      right below it. Josh explicitly said to leave the borderline items alone —
      the "100% Offline"/"no internet permission" badges and GapCalc's "it cannot
      send your data anywhere" are a different, still-accurate claim (genuine lack
      of network access) and should NOT be qualified with the backup caveat; don't
      "fix" those in a future sweep.
- [x] **Fixed overstated "never uploaded / exclusively on-device" privacy claims —
      2026-08-28.** `privacy.html`'s GapRegister callout rewritten using the exact
      wording from `pocketledger/LAUNCH_CHECKLIST.md` (Josh's instruction — don't
      improvise). Same claim class also found and fixed in `apps.html`'s GapVitals,
      GapRegister, and GapBudget Core Philosophy text (all now note that Android's
      own system backup may include app data in the user's own Google Drive backup,
      and that this is Android's doing, not the app's). Confirmed live on
      `gaplogicsoftware.com` via direct fetch after the Netlify auto-deploy
      published (commit `9ea18b3`).
- [x] Deleted `Testapps.html` — an unlinked, stale draft of `apps.html` (6 apps,
      last touched only in the initial commit) that was still technically live at
      `gaplogicsoftware.com/Testapps.html` since the publish directory is repo
      root. It repeated the old internal "PocketLedger" codename and the same
      overstated privacy claims. Josh confirmed: delete entirely, don't just fix
      the wording.
- [x] **Netlify continuous deployment is fully working — 2026-08-15.** Linked
      successfully, but the first push-triggered deploy attempt (`dc0d43f`) failed
      with "Build blocked: Unrecognized Git contributor" (Netlify's free-plan
      private-repo contributor limit — site content was never affected since that
      deploy never published). Josh made the `gaplogicwebsite` repo public to fix
      it. Re-verified with two more real pushes (`24f0565`, reverted by `5057b91`)
      — both auto-deployed and published within seconds. Pushing to `main` is now
      sufficient; manual Netlify drag-and-drop is no longer needed going forward.
      If future pushes stop deploying, check `HUMAN_TASKS.md`'s resolved note for
      what the failure mode looks like and how it was fixed last time.
- [x] Added a "Coming Soon" label above the Download button for every app that
      still points to the `#` placeholder (GapVitals, GapCalc, GapRegister,
      GapJournal, GapBudget, GapFluid, GapWater, GapSeizure, GapReintro) — 2026-08-15,
      Josh's request. GapMed was untouched since it already has a real Play Store
      link. When any app's placeholder link gets swapped for a real URL, remove its
      "Coming Soon" `<p>` at the same time — don't leave both.

- [x] GapRegister's `apps.html` header ("Offline Checkbook" → "Income & Expense
      Tracker") and Free Features list (added home-screen widget + font scale
      100%–200%) brought up to date, 2026-08-15 — matches live Play Store listing
      and the app's own README.md/STORE_LISTING.md. privacy.html and the YouTube
      embed were already correct and untouched.
- [x] Checked GapRegister's Play Store URL for the Download-button update,
      2026-08-15 — still 404, so the button was intentionally left as `#` (see Open
      list above for the re-check task).

## Notes / decisions to remember

- App naming on the site follows the "every app starts with Gap" convention — even
  when an app's own project docs use a different internal/working name (e.g.
  `clearbudget` folder's own README calls it "ClearBudget," but the site correctly
  calls it **GapBudget** per Josh's explicit correction on 2026-08-12; don't rename
  it back based on that folder's internal docs).
- IAP product IDs in several apps intentionally keep legacy/old-name prefixes
  (e.g. GapJournal's IAPs use `com.gaplogic.sleepdraft.*`) — that's deliberate,
  not a bug, don't "fix" it.
