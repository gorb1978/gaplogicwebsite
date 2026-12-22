# Human Tasks (Josh-facing)

Things only Josh can do — clicking through OAuth flows, external accounts, judgment
calls. Claude should check this file in and update it whenever a task here gets
resolved or a new one comes up.

## Open

- [ ] **GapPlant has no privacy.html section (D-067, 2026-12-22):** GapPlant is live on Play but privacy.html has no
      "GapPlant: What It Keeps and Where" box. Draft ready at GapPlant/design/website_privacy_draft.html (permissions,
      notifications, Android backup, purchases; facts checked against the manifest and the Play-APK check). A website run may
      add it only with Josh's OK for privacy.html in a directive. It can't join the D-067 deploy (that one is limited to
      three changes).
- [ ] **D-067 deploy (GapIncident card, GapPlant card, GapOwe lent items as Pro) is committed locally, waiting.** Cowork
      writes the push directive when Play shows GapIncident 1.0.8 live; it needs 50+ Netlify credits (estimated ~65 on
      2026-12-22, not readable from here) and no other deploy that day. If you check Netlify > Usage & billing, note the
      figure for that run.

- [ ] **privacy.html still has data-location wording (found by D-053, 2026-12-21):** "stored on your personal device",
      GapRegister "lives in a single database on this device, and we never receive it", GapSeizure / GapApprentice "kept in
      a database on your phone". A website run may change privacy.html only with Josh's OK in the directive; say yes in a
      Cowork directive (or have it go through the legal wording review) to fix them. Details in TODO.md.
- [ ] **Check Netlify > Usage & billing after the D-053 push (2026-12-21):** the run estimated ~85 credits before the
      push (it can't read Netlify). If it is lower than expected, pause website pushes until the 28th.

- [x] **Push the D-044 free tools pages (pushed 2026-12-19 with Josh's OK; Cowork D-043 website listing name still to confirm, see TODO.md):** 12 pages under
      /tools/ (revised 2026-12-18: three pages renamed, QR print footers, see TODO.md; Josh previews first) plus the hub and a "Free Tools" nav link. Needs Josh's (or Lee's) yes and push, once,
      after Netlify > Usage & billing shows 50+ credits. Ideally after Cowork has created the
      "website" custom store listings (D-043), so the Play buttons carry the real source-listing URL.
- [x] **Push the 2026-12-08 commit** (sleep diary page, privacy section 7 rating line): pushed
      2026-12-10 with Josh's OK (Netlify had 197 credits). Put https://gaplogicsoftware.com/sleep-diary/
      in the how-to video description.
- [ ] **GapIncident (2026-12-01):** the GapIncident session still has to check the Play-delivered APK
      of the production build.
- [ ] **GapIncident site follow-ups (2026-12-01):** home-page card and card video.
- [ ] **GapGarage follow-ups (2026-11-30)**, say yes to any: (a) add a home-page card on
      `index.html`; (b) add GapGarage to the privacy section 7 billing-diagnostics app
      list; (c) add a GapGarage paragraph to the Android backup section (no Google cloud
      backup; Android's phone-to-phone transfer can carry its data), because the
      section's general "records are included" line does not describe it.
- [ ] **Netlify did not publish the 2026-11-25 pushes** (`98cb338` GapOwe, `b82877c`
      TODO). GitHub `main` has them; 34 minutes after the first push the live site was
      still the 2026-11-19 version (icon 404). Netlify's and GitHub's status pages showed no
      incident. If it is still old: Netlify > the site > Deploys, see whether the two
      pushes are listed (blocked, failed, or missing) and press **Trigger deploy**
      (Deploy site). If builds are paused or out of credits, that is the reason.
      **Still not live on 2026-11-26 05:00** (more than a day later; Netlify posts no commit
      status on GitHub at all, so check that the site is still linked to `gorb1978/gaplogicwebsite`
      `main` and that auto-publishing is not locked/stopped).
- [ ] **When each app reaches production, tell Claude** so its card's "Coming Soon"
      label and `#` link can be switched to the Play link: GapWater, GapSeizure,
      GapReintro, GapLock (closed/internal testing as of 2026-10-29), plus
      GapBudget (GapVitals was dropped; its card was removed 2026-11-19). (GapApprentice went live 2026-11-04 and is done.)
- [ ] **Play Store and listing-file wording that now disagrees with the site** (you
      said you'd handle the Play listings yourself; this is just the list, found in the
      2026-11-04 review). The site was changed to follow your rules, the listings
      were not:
      - **GapMed** (live): says "premium medical scheduling utility", "peace of mind"
        and "perfect offline companion for managing chronic illness, post-surgery
        recovery, ADHD medication schedules". It has no current `STORE_LISTING.md`
        (retired as `STALE_STORE_LISTING.md`), so the live listing is the only copy.
      - **GapJournal** (live): says the diary uses "the standard sleep-diary questions
        used in CBT-I", calls the breathing tool "a guided breathing exercise to help
        you relax before sleep", and names an export "PDF Health Record".
      - **"Stays on your phone" wording**: GapSeizure ("Your diary stays on your
        phone."), GapReintro ("so your diary stays on your phone unless you export or
        back it up yourself") and GapApprentice (live: "kept in a database on your
        phone; a copy only goes somewhere else when you export or back up a file")
        still use it. GapVitals' and GapBudget's June `STORE_LISTING.md` files say
        "No data ever leaves your phone" / "it never leaves your phone". GapLock's
        listing says "Your PIN and your rules never leave your phone."
      - **Prices**: the GapWater and GapReintro listings show no Pro price, so their
        site cards now say "one-time unlock" instead of $3.99. If you want the price
        on the cards, add it to the listings first.
      - **"No internet permission" on the site**: removed for GapMed, GapRegister,
        GapBudget and GapLock until each has a D1(b) PASS on its live build in
        STATUS.md (run `tool/d1b_check.sh`-style check on Play's APK, then tell Claude).
      - **Stale listing files**: GapVitals' (BodyLog, June) and GapBudget's
        (ClearBudget, June) `STORE_LISTING.md` predate the Gap names and the current
        apps; GapRegister's is from August (its live text is in
        `tools/play-publish/full_description.txt`). Worth a refresh before those apps
        ship, since the site only has these to compare against.
- [ ] Decide what **GapNotes** actually is — there's a placeholder "Coming Soon"
      card/section for it on the site now, but no project folder or spec exists for
      it anywhere in `StudioProjects`.

## Resolved

- [x] 2026-10-29 (Josh in Cowork): GapApprentice's hour-target disclaimer added to
      `privacy.html` section 4 (`56897fd`), and the five unused root files deleted
      (below). The disclaimer uses the end-card wording ("GapApprentice is a
      record-keeping tool. Confirm hour requirements with your program or licensing
      board."), not the longer paragraph in the app's draft; say so if you want the
      longer one instead.
- [x] 2026-10-29: deleted the five unused files from the site's repo root (about
      15 MB, publicly reachable): `Gap Calc App Icon_old.png`,
      `Gap Med App Icon_old.png`, both `Gemini_Generated_Image_*.png` and
      `gemini-svg.svg`. They stay in git history if one is ever needed.
- [x] Real icons for **GapSeizure** and **GapReintro** now exist in their repos and
      are on the site (replacing the splash-logo placeholder) — 2026-10-29. GapLock
      and GapApprentice cards use their real icons too.
- [x] GapRegister's and GapJournal's Play Store listings are live and their
      `apps.html` Download buttons point to them — 2026-10-07 (supersedes the old
      "GapRegister is still 404ing" item).
- [x] GapBudget vs ClearBudget naming — confirmed 2026-08-12: site should say
      **GapBudget** (portfolio convention: every app name starts with "Gap"),
      regardless of what the `clearbudget` folder's own internal docs say.
- [x] GapRegister's `apps.html` naming/feature-list fixed for its 2026-08-14 launch —
      2026-08-15.
- [x] GitHub account flag lifted and Netlify successfully linked to
      `github.com/gorb1978/gaplogicwebsite` (branch `main`, no build command,
      publish directory `.`) — 2026-08-15.
- [x] **Push-triggered auto-deploy confirmed fully working — 2026-08-15.** First
      test (`main@dc0d43f`) failed with "unrecognized Git contributor" (Netlify's
      free-plan private-repo contributor limit). Josh made the repo public to fix
      it. Re-tested with two more real pushes (`main@24f0565`, then its revert
      `main@5057b91`) — both auto-deployed and published successfully within
      seconds. Continuous deployment is genuinely live now: pushing to `main` is
      enough, manual Netlify drag-and-drop is no longer needed.
