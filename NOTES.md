# Notes for the team

Context and intentional decisions behind the Verify Identity prototype, so nothing here
looks like an accident.

> See `DECISIONS.md` for the chronological log — the research and discussions that led to each
> change. This file is the current state; that one is the story.

## Admin: Impersonation Verification page (2026-11-30)

- New page `impersonation-verification.html` (live at `/impersonation-verification.html`). It is the all-in-one
  admin tile, with a left menu for the **Interview impersonation check** and the **Onboarding impersonation check**.
  The worklist Settings icon and the "Open settings" button on the Verify identity empty state both open
  this page (2026-11-30). The old `admin.html` is still in the repo but nothing links to it.
- Source of truth: `D:\Codebase\Joining day photo verification\identity-verification-onepage\index.html`, copied
  here as is. Edit there, then copy over. Settings save in the browser (localStorage `idvOnePage`).
- Interview: one toggle beside the heading, "Run the check with *" dropdown (RH Impersonation / Shield
  Impersonation, hidden when the company has no Shield), rounds, photo and video requirements, offer permissions
  and exceptions ("cleared" vocabulary), collapsed Advanced settings (match score, integrity score).
- Onboarding: rounds and access with live errors, photos to compare, review reasons, collapsed Advanced settings
  (photo and document match thresholds).
- Admin-style toggles (thin track, #008000 on), RH Select dropdowns, no off messages, error labels stay grey.
- Onboarding (2026-12-01): rounds are a multi-select dropdown (stages vary by company); "Photo sources for comparison"
  with an "Onboarding documents" toggle and a documents table where each row can be removed; Advanced settings has
  "Face match score" / "Document match score" as tables (Score from, Score to, Result, What happens): only the two
  starting scores can be edited, the rest follow; Reset to defaults under each table. Needs review = the recruiter
  decides (Match, Not a match or Can't confirm). Recruiters can override every result, Match included.
- Review reasons became "Configure reasons for recruiter's final decisions on photo comparisons": a blue info banner
  (Setup E-sign Document pattern) says AI marks Match / Needs review / Not a match and the recruiter can override to
  make the final decision; two tables in the RH Offer Rejection reasons pattern ("Recruiter decides candidate's face
  is not a match", "Recruiter can't confirm the candidate's face identity") with
  Add, click to edit, drag to reorder, delete with confirm, and Updated by (name, date and time). "Other" is always
  offered to recruiters, so it isn't a row or a checkbox.
- Interview: Face match score example ("...it will be marked as a breach") follows the set score; Reset to defaults sits
  under each score (Face match, and Integrity on Shield), not in the header; the override toggle
  is "Exception: Allow recruiters to override the impersonation report & make offer".
- Photo sources (2026-12-01): Application photo, Additional photo (new), Interview photos, Onboarding documents, each
  with a one-line subline. Interview photos stays visible but disabled when the Interview impersonation check is off
  (or runs with Shield), with a link to that check. Score tables list Score to before Score from; result text is
  coloured (Match green, Needs review amber, Not a match red).
- Application photo follows the application form (CAF), per Praveen (2026-12-02): mandatory in CAF = locked on;
  optional = normal toggle; not in CAF = shown disabled with "Add the Application photo field to the application
  form to compare it." At least one photo source must stay on: "Select at least one photo source." shows in the
  usual red error style under the section intro as soon as the last one is turned off, and Submit blocks on it
  (disabled sources don't count). Demo default is optional; open the page with `?caf=mandatory` or `?caf=none`
  to show the other states. Mock with a switcher for all three: https://claude.ai/artifact/HFdbghE3jkQLGFcEDbEtvb
- Decided 2026-12-01: keep the two vocabularies (Interview: cleared / breach; Onboarding: Match / Needs review / Not a match).

## Copy: photo-too-large message (2026-11-13)

- A photo of 5 MB or more now says "This image is 5 MB or larger. Please upload a photo under 5 MB." (was "This
  photo is 6.2 MB. Use a photo under 5 MB."). The unused `fileMB` helper was removed.

## Copy from the review sheet: comparison explanations and the no-photos note (2026-11-13)

Mocked before / after on the real page, then approved.
- **Match:** "The faces line up closely on the key facial features, so this looks like the same person." One line
  for every match (`matchReason`; it used to vary by score band, plus seeded per-photo text in the demo).
- **Needs review:** "The photos are a partial match and need a manual check before you confirm." (was "Low photo
  quality" / "Borderline similarity").
- **Not a match:** "The facial features are different, please confirm before submitting." (was "Looks like a
  different person"). Both via `causeText`; the short labels (badge, submit table) are unchanged.
- **Couldn't compare:** label "Couldn't compare:" (was "Why we couldn't compare:") and "No face detected in the
  photo." (was a longer "probably too dark, blurry or cropped" sentence).
- **No photos on the profile:** "No photos to compare. The identity check will be available once a photo is
  captured at any stage of the candidate's hiring." for a candidate who hasn't joined yet.
- **Kept as it was** (asked): "This photo was replaced after the check ran. It hasn't been compared yet. Run the
  check for this photo before you submit."
- Harness: 339 pass.

## Photo step: formats line, 5 MB / JPG / PNG, one layout for photo errors; worklist filter trimmed (2026-11-13)

- **Worklist filter (To verify):** the Stage group lists only Ready to check and Check in progress ("Not joined
  yet" removed; those candidates still show when no stage is ticked). "Clear filters" removed from the menu.
- **Photo step buttons:** first check = **Take photo · Upload photo** (was "Upload file"); when an earlier photo
  can be reused (reverify) they stay **Take new photo · Upload new photo**.
- **Supported formats line** under "Take a photo, or choose one from this device": "Supported formats: JPG, JPEG,
  PNG · File size: under 5 MB" (from the product screenshot). The rules now match it: the picker accepts only
  JPG / PNG, and files of 5 MB or more are rejected (was JPEG / PNG / HEIC / WEBP up to 10 MB).
- **One layout for every photo error** (option A of a mocked Today / A / B / C, then "single solution, no mix"):
  what was added stays on screen (the photo, or a grey file placeholder when it can't be shown), the file name,
  a red error, and **Change photo** as the only (primary, full-width) action. No consent checkbox, no Submit,
  no Crop. Multiple faces keeps Change photo + Crop.
  - File problems (`rejectFile`): wrong format "This file can't be used. Use a JPG, JPEG or PNG photo."; too
    large "This photo is 6.2 MB. Use a photo under 5 MB."; too small "…(W × H px). Use a photo at least 200 px
    wide and high."; unreadable "This photo couldn't be opened. Use a JPG, JPEG or PNG photo." These used to be a
    line under the upload box.
  - Quality problems (no face, blurry, not facing, face covered) use the same layout with their own message.
  - Rejected options: B (back to the upload box with the error inside it) and C (shrink oversized photos
    automatically).
- Harness: 338 pass.

## Admin: Documents compared as a table (2026-11-13)

Rohan: "This section ... we need to show in the table form" (reference: the "Add fields from other kits" pop-up), then "There won't be checkbox in the table ... other 2 columns i need are type and the kit", "There will only be 1 Aadhaar card entry, 1 driving licence and 1 PAN card entry and for Aadhaar the type is Aadhaar itself, rest type is identity documents", and "It will always be from 1 kit".

- Identity documents → Documents compared is now a table in the RH design system Table style (grey #EFEFEF header, #DDDDDD hairlines, hover #F9F9F9): **Document | Type | Kit**, one row per document.
- No checkbox and no kit line under the name: documents are picked and removed in the Add more pop-up.
- **Type** (grey tag): "Aadhaar" for any Aadhaar document, "Identity document" for the rest.
- **Kit**: the kit it is compared in. Demo defaults now pick one kit each (Aadhaar card · Onboarding kit, Driving licence · Joining formalities, PAN card · BGV kit).
- Open: the Add documents pop-up still allows several kits per document (and says "compare it in every kit that collects it"); making it one kit per document is a follow-up (option A: pick one kit per row; option B: one row per document and kit, like the reference).
- Patch `source/fix_docs_table.py` (admin.src.html); test `fix_tests_docs_table.py` (334 pass).

## Copy: "Captured photo" for a laptop-camera photo (2026-11-13)

- After a photo is taken with the laptop camera, the name shown next to it on the photo step is **Captured photo**
  (was "Laptop camera photo"). Activity wording is unchanged.

## Admin: hide rules move into the Add documents pop-up (2026-11-06)

Rohan: "move the hide documents regex inside the Identity documents + Add more pop up itself, there will be a button next to cross icon, on click of it a pop up will open where i can see the input field and add regex there, i should also be able to see the previous regex that i have added".

- The "Hide documents from the list" block is gone from the Identity documents settings (which now end with "+ Add more").
- Add documents header: **Hide documents (n)** (eye-off icon, n = rules) next to the ×.
- It opens a pop-up on top, "Hide documents from the list": the explanation, **Add a rule** (text, or .* for a regular expression, with the live "Matches n documents" preview), **Rules added (n)** (Text / Regex, pattern, hides n, × to remove), "17 of 141 documents hidden · Show list"; Cancel / Save.
- The pop-up works on a draft; Save writes `S.photos.hideRules` and the Add documents list and its "n hidden by rules" update. Cancel drops the changes.
- Patch `source/fix_hide_rules_popup.py` (admin.src.html); test `fix_tests_hide_rules_popup.py` (329 pass).

## Photo step: "Take new photo" and "Upload new photo" next to an existing photo (2026-11-06)

Rohan: "Here when we are show 3 options, Make it Take new photo, Upload new photo".

- When the photo step also offers an existing photo ("Use candidate photo (date)" or "Use the new application photo (date)"), the other buttons read **Take new photo** and **Upload new photo**.
- A first check, with no earlier photo, keeps **Take photo** and **Upload file**.
- Patch `source/fix_new_photo_buttons.py`; test `fix_tests_new_photo_buttons.py` (324 pass).

## One toaster from the RH design system; Reviewed line without the time (2026-11-06)

Rohan: "Use the toasters that we have in our design system, and they usually come from the top", then "Those are success and error toasters will come only when some action happens successfully or there is some thing fails like download fails, We dont want it for new check started", and "remove this" on the time after "Reviewed: Match".

- **One toaster, the DS Toast** (`components/feedback/Toast.jsx`): white, 325px, radius 6, 2px tone border with a 10px left border (success #44C25C, error #FF4B4B), outline status icon, title 15px/600, message 12px #828282, × close, shadow `0 0 5px #999`, top-centre. Success closes after 5s; errors stay until closed and announce as alerts.
- The old dark bottom message is gone. `toast(msg)` now uses the DS toaster: messages with "failed" are errors (`rhError`), the rest are successes (`rhSuccess`).
- **Toasters only report an action that succeeded or failed.** No toaster when a new check starts (both "Only the changed photos" and "All photos"). The print fallback is now an error: "Download failed / Use your browser’s print to save it as a PDF."
- **Reviewed line:** "Reviewed: Match" (or Not a match / Can’t confirm, plus the reason if given). The time is no longer shown, on all three reviewed lines (flagged row, overridden Match, overridden Not a match).
- Patches: `source/fix_ds_toaster.py`, `source/fix_reviewed_no_time.py`; tests `fix_tests_ds_toaster.py`, `fix_tests_reviewed_no_time.py` (322 pass).

## Run new check redesign, round 1: full dates, "Check 1 changed photo", split photo list (2026-11-06)

Start of the Run new check redesign (Rohan's priority). Patches: `source/fix_newcheck_step_v1.py`,
`source/fix_newcheck_list_v1.py`, tests `source/fix_tests_newcheck_v1.py`.

- **Pop-up:** the report is named with its full date: "1 photo has changed since the 14 Aug 2026 report." and
  "The 14 Aug 2026 report stays in Activity."
- **"Only the changed photos" step:** title "**Check 1 changed photo**" (was "Compare 1 new and changed photo");
  label "**Candidate photo · 14 Aug 2026**"; body "**This photo from the last report will be used again. The changed
  photo is checked against it, and the other 2 results stay the same.**" (plural / no-other-results forms handled).
- **Photo list under that step** (it said "Total 3 photos" and "Not compared yet" on all three): split into
  "**● Will be checked (1)**" (the changed photo with an Updated / Added tag, no badge) and "**● Results kept from the
  14 Aug 2026 report (2)**" (with the results they keep). A first check and an "All photos" check keep the normal
  list.

**Open:** the toast "New check: choose the candidate photo" is wrong in the changed-only mode (no photo is chosen).

## Activity: photo changed events without the source tag and "notified" (2026-11-05)

Rohan: remove the "Candidate profile" tag and "· notified Recruiter" from "Application photo replaced". Patch:
`source/fix_activity_photo_event.py`, test `source/fix_tests_activity_photo_event.py`.

- Photo changed after a report: "Application photo replaced / by Ananya Rao / 16:40 IST" (no "Candidate profile" or
  "Recruiter" tag, no "· notified ...").
- Photo changed during a check: same, no tag; keeps "· after the check ran".

## The worklist doesn't know a report is out of date (2026-11-05)

Developers' constraint (Rohan): for performance, changed or added photos are only checked when a candidate is
opened. So the worklist can't tell that a report is out of date. Patch: `source/fix_worklist_no_stale.py`, tests
`source/fix_tests_worklist_no_stale.py`.

- Completed rows always read "**Check completed · <result>**" (e.g. Ananya: "Check completed · Match"); no
  "Needs a new check · Application photo updated".
- No "1 needs a new check" hint by the tabs; no "Needs a new check" option in the Outcome filter (All, Match, Not a
  match, Inconclusive); out-of-date reports no longer float to the top of the Completed list. The Excel stage column
  follows ("Check completed").
- Opening the candidate still shows the out-of-date banner, the "Updated 16 Aug" tags and the blue "Run new check".

## Chevron on Couldn't compare and Removed cards; no worklist row menu (2026-11-05)

Rohan: "why is there no accordion to this?" and "remove this kebab menu". Patch: `source/fix_chevron_kebab.py`,
tests `source/fix_tests_chevron_kebab.py`.

- **Couldn't compare** and **Removed** photo cards now have the same chevron as every other photo card, on the check
  page and the completed report. They open by default (the photos and the reason show straight away) and
  collapse / expand like the rest. They used to be always open with no chevron (no recorded decision; the code
  only kept them open so the reason was visible).
- **Worklist:** the three-dot row menu on To verify rows is gone. Its actions, **Change joining date** and **Not
  joining**, are no longer reachable from the worklist (the functions are still in the code).

## One radio pattern: choice cards in all three choice pop-ups (2026-11-05)

Rohan: "design inconsistency, all 3 have radio buttons". The new-check pop-up used bordered choice cards; the two
reason pop-ups used a plain radio list with a different label and text size. Two options mocked (A cards
everywhere, B plain list everywhere); **A** chosen. Patch: `source/fix_radio_pattern.py A`, tests
`source/fix_tests_radio_pattern.py`.

- "Can't confirm this photo" and "Mark as not a match": each reason is a bordered card (15px semibold, 6px
  corners); the chosen one is outlined in blue on a light-blue fill, the same as the new-check choices.
- "Select reason:" -> "**Select a reason**", in the same small grey label style as "Which photos should be
  checked?".
- The note for "Other" is unchanged (appears under the cards, required).

## Consent shown on the candidate photo card (2026-11-05)

Rohan: show that consent was taken. Two options mocked (own line vs. appended to "Run by"); **A** chosen. Patch:
`source/fix_consent_line.py` (variant A), tests `fix_tests_consent_line.py` + `fix_tests_consent_line2.py`.

- On the check page, under "Run by A. Sharma · date": a green tick and "**Consent obtained from the candidate to use
  this photo for identity verification**" (Rohan's wording; "by" -> "from" the same day). A reused photo: "Consent carried over from the earlier
  check".
- Not on the completed report (it has no candidate photo card) and not for the automatic run (where its consent
  comes from is still open).

## Pop-up buttons look like every other button in Verify identity (2026-11-05)

Rohan: "Why are Cancel and Run check bold and not like other buttons? Keep it consistent across Verify identity."
The 2 Nov dialog pass gave pop-up buttons their own style (16px bold, 40px, lift shadow on hover). Now they use
the page button: **14px, semibold, 38px, the same border and hover** as "Run new check", "Upload file" or "Go to
photos". Applies to every pop-up on the check page, report and worklist. Patch: `source/fix_dialog_buttons.py`,
test `source/fix_tests_dialog_buttons.py`.

Not changed: the admin (16px bold buttons, per the RH design system) and the candidate page (13px). For reference,
the real RippleHire frontends use bold 16px buttons (Source-frontend `src/styles.css`, admin-angular
`src/styles.scss` `.btn-primary` / `.btn-light`).

## "Run new check" replaces "Recompare"; the new-check pop-up; reason pop-ups (2026-11-05)

Rohan's design for the pop-up; all changes approved on screens. Patches (in order): `fix_reason_popup_note.py`,
`fix_run_new_check.py`, `fix_new_check_wording.py`, `fix_popup_design_v3.py`; tests `fix_tests_new_check.py`.

- **Report button** "Recompare" -> "**Run new check**" (normal and out-of-date). The out-of-date banner ends "Run a
  new check to include it." (several changes: "...to include them.").
- **Pop-up "Run a new identity check"** (600 px wide):
  - "1 photo has changed since the 14 Aug report." / "No photos have been added or changed since the 15 Aug
    report." / "The application photo, used as the candidate photo in the 14 Aug report, has changed." No View
    changes list (each change is tagged on the report).
  - "**Which photos should be checked?**"
  - "Only the changed photos (n): Checks the n updated photos against the current candidate photo." (greyed:
    "Nothing has changed." / "Not possible: the candidate photo itself changed.")
  - "All photos (n): Starts a new check. You'll take or upload a new photo of the candidate." (candidate photo
    replaced: "...with the new application photo, or another photo of the candidate.")
  - Footer: history icon + "**The 14 Aug report stays in Activity.**" on the left; Cancel / **Run check** (was
    Next).
  - The optional reason field (admin setting, off by default) sits inside the body as an underlined field.
- **"Recompare" is gone everywhere:** worklist "Needs a new check" (row, Outcome filter, "1 needs a new check");
  Activity and toast "New check started"; "New check: choose the candidate photo"; "Leave this new check? ... You
  can continue the check from there."; admin "...submit reports and run new checks", hidden section "New checks",
  "Ask for a reason when running a new check".
- **Reason pop-ups:** titles "**Can't confirm this photo**" and "**Mark as not a match**"; reason "Appearance
  changed (age)" -> "**Appearance has changed**" (admin default too; saved admin lists keep their own text); the
  note field appears **only for Other** (required then); other reasons save no note.

## Recompare pop-up redesign: "What do you want to recompare?" (2026-11-05)

Rohan: "on file" must go everywhere; the pop-up "looks very bad"; "Compare with" and "Choose the candidate
photo next. Every photo is compared again." are confusing. Three redesigns were mocked (1 two clear choices,
2 choose and go, 3 changes first); **option 1** chosen and reviewed in a clickable preview. Patch:
`source/fix_recompare_popup_v2.py`, tests `source/fix_tests_recompare_popup_v2.py`.

- Summary: "n photo(s) changed since the 14 Aug report." + View changes; "No photos have changed since the 15 Aug
  report."; candidate photo replaced: "The application photo, which the 14 Aug report used as the candidate
  photo, has changed." (or "n photos changed since..., including the application photo that report used as the
  candidate photo."). The separate "Last report: ... candidate photo: ..." line is gone.
- Question: "**What do you want to recompare?**" (was "Compare with"), in the shared label style.
- "**Only the changed photos (n)**: Uses the same candidate photo as the 14 Aug report. The other n results stay
  as they are." Disabled with a reason: "Nothing has changed." / "Not possible: the candidate photo itself
  changed."
- "**All photos (n)**: Starts a new check. You'll take or upload a new photo of the candidate." (candidate photo
  replaced: "Starts a new check with the new application photo, or another photo of the candidate.")
- The choices are bordered cards; the chosen one is outlined in blue. Cancel / Next unchanged.
- The last visible "on file" went too: the fallback caption "On-file photo" -> "Photo".

## One pattern for labels: sentence case everywhere (2026-11-05)

Rohan: "in one page everything is in caps, in another page it's sentence case, there is no uniformity". RH design
system (`D:\Codebase\RH DEsign system\readme.md`, Casing): sentence case everywhere, headings, labels, buttons,
table headers. Approved on before/after screens. Patch: `source/fix_case_labels.py` (check page, admin, candidate
page), tests `source/fix_tests_case_labels.py`.

- **Section and group labels share one style:** 13px, semibold, `#667085`, sentence case, no letter-spacing.
  "Application & interview photos (n)" / "Identity documents (n)" (before and after the run, same words and
  style), "Photo comparisons" / "Photos compared on 14 Aug" / "Compared now" / "Carried over..." on the report,
  "Is this the same person?" and "Change the result" in the review panel, "Reports (n)" on the candidate page.
- **12px sentence case** for the submit table header ("Photo · Suggested result · Final result"), the Activity
  day ("15 Aug 2026"), the worklist filter groups ("Stage", "Joining") and the admin's "Regex" / "Text" tags.
- No `text-transform:uppercase` is left on any page.
- Photo list header: "Total n photos to compare" -> "**Total n photos**" (also for candidates who join later,
  which said "n photos to compare"). "Comparing with n photos..." while running is unchanged.

## Shorter photo frames (5:4) and no "replaced by / removed by" line (2026-11-05)

Rohan: the photos were too tall (one comparison didn't fit on a laptop screen). Mocked today vs square vs 5:4 on
a 1366 x 768 screen; option B approved. Patches: `source/fix_photo_height.py`, `source/fix_change_sublines.py`,
tests `source/fix_tests_change_height.py`.

- **Photo frames** on the check page and the completed report: 4:5 (510 x 638) -> **5:4 (510 x 408)** on
  desktop. A whole Needs review card (both photos, the reason, the Match / Not a match / Can't confirm choice) is
  about 707 px and fits a laptop screen; a report card is about 544 px (was 774). Photos still show whole inside
  the frame (headshots get grey bands at the sides instead of top and bottom). Phones keep the square frame; the
  PDF keeps its 16:10 rule. Not chosen: square (510 x 510, review card 809 px).
- **Changed and removed cards:** the line under the photo name ("Photo replaced / New photo added / Removed by X
  · time") is gone; the note and the photo caption below say what happened and when. Who did it is in Activity.

## Copy pass: small leftovers, Recompare wording and plain compare errors (2026-11-04)

Last batch from the terminology audit. Approved on before/after screens. Patch: `source/fix_copy_leftovers.py`
(check page, admin, `build_repo.js`, `api/compare.js`), tests `source/fix_tests_leftovers.py`.

- Worklist Completed tab hint: "n need(s) reverifying" -> "n need(s) recomparing" (same as the row stage).
- **No face found:** the server now says "No face found in this photo." (was "...in the reference photo", which
  meant the round's photo and clashed with "candidate photo"); the page shows "We couldn't find a face in this
  photo. It's probably too dark, blurry or cropped, so there's nothing to compare with the candidate photo."
- **Any other compare failure** (500, missing AWS credentials, raw errors) shows one sentence: "The comparison
  service isn't available. Try again later." (mapped in the browser proxy injected by `build_repo.js`; the
  detail stays in the server logs). Missing photo: "Both photos are required." Scoring is untouched.
- Admin: "...submit reports and recompare photos" (was "reverify candidates"); the hidden Reverify section is
  "Recompare" ("the recruiter recompares the photos", "Ask for a reason when recomparing").
- Unused code: "Photo taken today" -> "Candidate photo" (2), old Reverify sentence reworded. The full removal of
  the old unused screens (audit rows #90-100) is not done (no visible effect, many test changes).

## Check page photo cards: no photo date under the name (2026-11-04)

Same as the completed report (`b439dac`): on the check page before Submit, the photo date/time under each photo
name is gone; the badge stays on the right and the date stays in the caption under each photo. Notes that
followed the date stay on their own ("Replaced after the check ran, checked separately", "Carried over from the
X report"). Changed-photo cards keep "New photo added / Photo replaced by X · time" (who changed it, not when the
photo was taken). Patch: `source/fix_checkcard_nodate.py`, test `source/fix_tests_checkcard_nodate.py`.

## Changed-photos warning at the top of the check page (2026-11-04)

Rohan: keep the pattern of the out-of-date banner, important things at the top of the page. Approved on
before/after screens. Patch: `source/fix_midcheck_top.py`, tests `source/fix_tests_midcheck_top.py`.

- When photos change during a check (before Submit), the warning is no longer a card below the candidate photo
  card. It is an **amber band across the top of the candidate card** (`midChangeBand(s)`, same `.rpt-ood` look as
  the out-of-date band on a completed report): title "n photos changed after the check ran", then "Run the
  check for each one before you submit. The other comparisons are kept." and, if any, "n photo(s) removed. It
  stays in the report as removed and is left out of the result."; **Go to photos** on the right.
- Only removed photos: title "n photo(s) removed after the check ran", the removed sentence, no button.
- The note on each changed photo ("This photo was replaced / added after the check ran...") gets the same
  warning icon (amber triangle in its rounded box) before the text; Run check stays on the right.

## Completed report header: Overall status, candidate details back, no photo dates (2026-11-04)

Rohan marked up the completed report (manager review). Mocked in rounds, option A approved. Patch:
`source/fix_report_layout.py` (variant A; B = icon strip, not chosen), tests `source/fix_tests_report_layout.py`.

- **Candidate details are back** (manager: "where did email / phone / joining date go?"; dropped in the 25 Sep
  summary-first redesign): **Email / Phone / Joining date** as labelled fields under the name, the same as the
  candidate card on the check page ("Joined" once the date has passed; "-" when missing). The line under the
  name is now `RHID · role`. Not chosen: one plain contact line (looked tacked on); an icon strip (B).
- **Result panel:** left "**Overall status**" with "Submitted by X · time" under it (Inconclusive adds "Every
  photo was marked Can't confirm." / "No photo could be compared."); right: the result as bold text with its
  icon (green "✓ Match", red "✕ Not a match", grey when out of date or Inconclusive), lined up above the photo
  badges. A badge for the overall result was tried and dropped.
- The "**Candidate photo taken / uploaded / reused by X**" line under the panel is gone. "Run automatically ·
  candidate photo: Application photo" stays (open: remove it too?).
- **Photo comparison cards:** the photo date/time under the name is gone; the badge stays on the right (a badge
  under the name was tried and dropped). The date is still in the caption under each photo. Removed-photo cards
  keep "Removed by X · date".
- Demo data: the seeded candidates (Vikram, Priya, Imran, Ananya, Rohit, Sana, Dev) have email and phone now
  (they showed "-").

**Open:** the automatic line; whether the check-page photo cards (before Submit) also drop the date.

## Copy pass: the joining-date confirmation checkbox is removed; consent is the only box (2026-11-04)

Third batch from the terminology audit (Confirmation checkbox impact sheet). Approved on before/after screens.
Patches: `source/fix_copy_checkbox.py`, tests `source/fix_tests_checkbox.py`.

- **Photo step:** the second checkbox ("This photo was taken on the joining date, of the person who reported to
  join." / "This is a photo of {name}, taken in person today." / Recompare "...the person who reported to join on
  {date}.") is gone. Submit needs a photo and **consent** only (consent stays, decided 5 Sep).
- **Report in progress:** the green "Confirmed as the joining-day photo of the person who reported to join" line
  under the candidate photo is gone ("Run by A. Sharma · date" stays). The same line in the unused old review
  list is gone too.
- **Completed report:** the line under the result is shown on every manual report (it used to depend on the box),
  in grey without a tick (same style as "Run automatically · candidate photo: Application photo"):
  "Candidate photo taken by X · time" (camera or seeded), "Candidate photo uploaded by X · time" (file),
  "Candidate photo from {date} reused by X · taken {time}". "and confirmed" is gone. Still hidden in the PDF.
- The `attest` field is removed from state, new and saved checks, reuse, print and the demo data;
  `toggleAttest()` is deleted.

**Open:** consent for the automatic offer-accepted run (nobody is there to tick it; it has to come from the
application); whether the "Candidate photo taken by" line should show in the PDF.

## Copy pass: joining-day text, the check no longer assumes a joining day (2026-11-04)

Second batch from the terminology audit (Joining-day references sheet). The check also runs when an offer is
accepted, so the product stops assuming a joining day. Approved on before/after screens. Patches:
`source/fix_copy_joining_text.py`, tests `source/fix_tests_joining_text.py`.

- The photo everything is compared with is the **candidate photo**; the feature is the **Identity check**
  (worklist turned-off notice, admin title, tab, toggle and save toast, candidate page, PDF file name
  `<RHID>-IdentityCheck-<report id>.pdf`).
- Worklist and admin intro: "Run an identity check by comparing the candidate photo with every other photo on
  the candidate's profile."
- **"Previous photos" goes** (with the application photo as the candidate photo, interview and document photos
  come later): headers "Total n photos to compare", "Comparing with n photos...", step "Comparing with the other
  photos", reason "No photo for this round.", banner "Recompare to compare the candidate photo with the updated
  photos." Overrides the 3 Nov "on file" -> "previous photos" decision.
- "Today's photo" -> "the candidate photo" in the match explanations; "The scan is probably..." -> "The photo is
  probably ...".
- The **"Joins on {date} / here early" notice is removed** from the check page (it existed because the check was
  a joining-day step; copy deck #12 is reversed). The no-photos messages no longer mention joining.
- Use a different photo pop-up: "This deletes the current candidate photo and its results."
- The Recompare photo step always offers "Use candidate photo ({date})".
- **Stays (facts):** Joining date field, Joins/Joined, Change joining date, Not joining, Stage filter, Excel column.

**Not in this batch:** the confirmation checkbox and its "confirmed as the joining-day photo" lines (next batch);
the Gemini prompts still say "joining-day photo" (change separately, it shapes live results); the admin access
line still says "reverify candidates"; dead code.

## Copy pass: status words, one vocabulary (2026-11-04)

First batch from the terminology audit (`copy-review/terminology-and-joining-day-audit.xlsx`, Status terms
sheet). Approved on before/after screens. Patches: `source/fix_copy_status_terms.py`, tests
`source/fix_tests_status_terms.py`.

**Per-photo statuses are only:** Match, Not a match, Needs review, Can't confirm, Couldn't compare, Not compared
yet. **Overall result:** Match or Not a match; Inconclusive only when no photo counts (every photo Can't confirm,
or none could be compared).

- Chips: "Set aside" -> **Can't confirm** (reviewer's choice); a system failure now shows **Couldn't compare**
  (was also "Set aside"); "Not matched yet", "Not checked" (amber) and "-" -> **Not compared yet** (grey; amber
  is kept for Needs review). "Checking" -> "Comparing".
- Bottom bar: "x of y compared · n match · n needs review · n not a match · n can't confirm · n couldn't
  compare · n not compared yet".
- Review panel: "This needs a look:" -> "Needs review:"; "Set aside, leave out of the score" -> "Leave out of
  the result"; "Override the verdict" -> "Change the result".
- Recorded decisions use one pattern: "Reviewed: Match / Not a match / Can't confirm · reason"; completed-report
  notes: "Reviewed by X: Can't confirm. Reason: ...".
- Submit pop-up: columns "Photo | Suggested result | Final result"; error "Add a note. n photo(s) still
  need(s) review."
- Reason pop-up title: "Can't confirm identity" -> "Can't confirm" (matches the chip; overrides copy deck #10).
- Report header: "Identity confirmed" -> **Match**, "Can't confirm identity" -> **Not a match**; Inconclusive
  sub-text says "every photo was marked Can't confirm" or "no photo could be compared". The out-of-date line
  reads "Match / Not a match on {date}, before the photo changed".
- Activity: "Verification enabled" -> "Identity check enabled"; an Inconclusive report is now logged as
  "Report submitted: Inconclusive" (was "Match", a bug).
- Worklist "what changed" uses the banner verbs: updated / removed (was replaced / deleted).
- "in this reference" -> "in this photo"; removed-photo note "This photo was removed, so it's left out of the
  result."; default reason "The source photo is blurry" -> "The photo is blurry".
- Admin Review reasons: "Can't confirm (set aside)" -> "Can't confirm"; hint "Shown when the recruiter decides
  a photo can't be judged."

**Open:** overall result when every photo is Couldn't compare (kept Inconclusive; alternative is to block
Submit); Can't confirm and Couldn't compare share one grey chip. **Not in this batch:** joining-day text, the
confirmation checkbox, api/compare.js messages, old labels in unused code.

## Recompare: update (new and changed photos) or all photos; one candidate photo per report (2026-11-04)

Part of the scope expansion (automation at offer acceptance, reports in parts). Mocked over several rounds, then
approved. Patches: `source/fix_recompare_1_popup.py` … `fix_recompare_4_build.py`.

**Rule:** a report has **one candidate photo** (the photo every other photo is compared with). An update always
reuses the latest report's candidate photo; a different photo only comes with a full check.

- **"Reverify" is now "Recompare"** (it compares photos again): button, banner text, pop-up, Leave pop-up,
  reason field, Activity ("Recompare started"), worklist stage ("Needs recomparing"; flag for the copy pass).
- **Pop-up "Recompare photos"** (light; same size however many photos changed): one line "n photos on file
  changed since the report." + **View changes** (compact list, scrolls after five); **Compare with**:
  - **New and changed photos only (n)**: "Same candidate photo as the last report. The other n results are
    carried over." Default when something changed.
  - **All photos (n)**: "Choose the candidate photo next. Every photo is compared again."
  - Nothing changed: only All photos. Button: **Next**. The old bullets and "Start reverify" are gone.
- **Update path:** Next shows the last report's candidate photo read-only ("Candidate photo from 14 Aug", what is
  compared and carried over) and **Submit**; no "Choose a different photo", no taken line, no consent line.
  The run compares only the new or changed photos; the other results (and review decisions) are **carried over**
  (`r.carried`); removed photos become Removed rows. The new report therefore covers everything (cumulative), so
  the candidate's status is the latest report's result.
- **Report:** rows grouped "Compared now · n photos" and "Carried over from the 14 Aug report · n photos" (with
  "Same candidate photo; these results and review decisions are unchanged."); in-progress cards say "Carried over
  from the … report".
- **Candidate photo changed:** when the last report's candidate photo was the **application photo**
  (`photoSource:'application'`, e.g. an automatic report, `entry.auto`) and the application photo was replaced,
  the update is greyed out ("This report's candidate photo, the application photo, has been replaced. Compare all
  photos to use a new candidate photo."); the change list tags it "candidate photo"; the pop-up says "Last report:
  run automatically · candidate photo: Application photo". The photo step then offers **Use the new application
  photo (date)**, Take photo, Upload file (the old one isn't offered). A candidate photo is never compared with
  itself (the application photo is left out when it's the candidate photo).
- **Automation (not built, rules agreed):** offer accepted -> full check with the application photo; kit
  submitted -> update with the latest report's candidate photo; candidate photo replaced -> full check. No pop-up.
- **Copy:** "Joining-day photo" wording -> **"Candidate photo"** (captions, report line "Candidate photo taken by …",
  photo step "Add a candidate photo", "Use candidate photo (date)", Activity). Photos added since the report are put
  on file when a recompare starts (`applyPhotoChanges`).
- **Demo:** `?demo=auto` turns Ananya's report into an automatic one (candidate photo = her application photo,
  which was later replaced) to show the greyed-out update.
- Harness: 227 pass.

## Copy pass, batch 1, and checks before the joining date (2026-11-03)

Copy review asked for by the manager. Rohan flags text on screenshots; every change is approved in a live
preview first and logged in his copy deck (kept outside this repo). Patch: `source/fix_copy_batch1.py`.

**Term decisions**
- **"On file" is not used any more; it's "previous photos"** (application, interview screenshots and documents,
  so not "submitted" photos). Where the context is clear the qualifier is dropped ("Photo removed",
  "Removed by …").
- **"Joining-day photo" stays** (it is the source of truth). The person is not called a "joining candidate"
  any more (the scope now includes candidates in the onboarding round). Joining date, Joined, Not joined yet,
  Not joining stay.

**Changes**
1. Page header: "Verify identity" only (the "Joining-day identity check" sub-line is gone).
2. Worklist: the "4 ready to check" hint next to the tabs is gone (Completed keeps "1 needs reverifying").
3. Intro (worklist + admin Basic setup): "Run an identity check for each candidate by comparing their
   joining-day photo with their previous photos."
4–9. "On file" → previous photos: "Total 3 previous photos", "Comparing against 3 previous photos…", "No
   previous photos for this profile", "Photo removed" / "Removed by …" / "Application photo removed", "1 photo
   changed after the report was submitted. Reverifying starts a fresh check against the latest previous
   photos.", "It will be compared with every previous photo.", "No previous photo for this round.", admin
   "…when a previous photo is".
10–11. Reason pop-ups: titles "Can't confirm identity" and "Not a match", prompt "Select reason:", 560px wide.
12. **Checks before the joining date are allowed** (candidates walk in early, e.g. to finish documents). The
   "Joining day hasn't arrived yet" block is now a note, "Joins on 18 Aug 2026 · If Dev Patel is here early,
   for example to finish their documents, you can run the check now.", with the photo step below it. The
   confirmation reads "This is a photo of Dev Patel, taken in person today."
13. Worklist status for them: "Ready to check · joins 18 Aug" (was "Not joined yet"); the filter option "Not
   joined yet" still finds them.
14. Report for an early check: "Photo taken on 3 Nov" (the actual day), "Confirmed as a photo of Dev Patel,
   taken in person", "Photo taken and confirmed by …". A check stores `early` when it runs
   (`isEarlyCheck`), so this stays right after the joining date passes.
- Harness: 215 pass.
- Batch 2 (same day): the removed-photo notice reads "1 photo was removed. It stays in the report as removed and is left out of the result." (no "from the file"). `source/fix_copy_batch2.py`.
- Batch 3 (same day): **Reverify on an out-of-date report is the blue primary button next to Download and Activity** (the brown
  button in the amber banner was not in the RH design system; its CSS is gone). Banner text: one change = "Application photo
  updated after the report was submitted · Ananya Rao updated it on 16 Aug 2026, 16:40 IST. Reverify to run the check again.";
  several = "3 photos changed after the report was submitted · Application photo, Round 1: screening and 1 more. Each one is
  tagged in the list below. Reverify to run the check again." (always two lines; the Reverify pop-up lists every change). Row
  tags use the banner verbs: Updated / Removed / Added (were Replaced / Deleted). `source/fix_copy_batch3.py`. Harness: 219 pass.
- Batch 4 (same day): **photo captions moved off the photo.** Each photo and its caption are one card
  (`photoCard`, `.rpt-photo`): the image, a thin divider, then a white strip with the name and date in dark
  text (`.rpt-pcap`). Replaces the white text on a dark fade over the photo (from 28 Aug), everywhere: review
  screen, completed report, PDF, Activity preview, removed-photo pair (the "Photo removed" placeholder
  stretches to the card's height). Worklist status for candidates before their joining date is plain "Ready
  to check" with the same bar as other ready rows (the date is next to the name). Admin Review reasons intro
  drops "It's recorded against their name in the report." `source/fix_copy_batch4.py`. Harness: 220 pass.

## Admin: Review reasons, and the admin on the RH design system (2026-11-02)

Both mocked as a clickable prototype (admin + check page), then approved. Design system = `D:\Codebase\RH DEsign system`.

**Review reasons** (new section in the admin's left menu, after Match rules)
- Two lists: **Not a match** and **Can't confirm (set aside)**, starting with the old hard-coded reasons
  (now `reasons.notmatch` / `reasons.ignore` in the settings).
- Each reason is a bordered row: drag handle, editable text (max 60 characters), ✕ to remove; "+ Add reason"
  (up to 10). The order is the order recruiters see. **Other** is a fixed dashed row, always last, asks for a
  note; it's now offered under Can't confirm too (it had none).
- Submit flags an empty row, a duplicate (ignoring capitals) or a second "Other"; each list needs one reason
  besides Other. "Reset to defaults" restores the lists. Past reports keep the reason they were given.
- Check page: `reasonList(action)` builds the pop-up from `IDV.reasons`, in order, with Other last (the old
  `NOTMATCH_REASONS` / `IGNORE_REASONS` constants are gone).
- A version with design-system Input rows and up / down IconButtons was mocked and not chosen; the bordered
  rows with drag were kept.

**Admin page on the design system** (one CSS layer at the end of the admin styles, values from
`components/forms/{Switch,Checkbox,Radio,Input}.jsx`, `core/Button.jsx`, `data/Card`, `tokens/colors.css`)
- Toggles 46×28, `#41CE5E` on, white with a `#ddd` outline off.
- Checkboxes 16px, 2px `#747474`, blue when ticked (white bar when partly ticked); radios 16px ring, blue with an
  8px dot.
- Buttons 4px, bold, 16px (small 14px); colours don't change on hover, the lift shadow does; secondary `#CCC`
  border; disabled 65%.
- Fields: `#A5A5A5` underline, 2px blue on focus, 14px text; labels 14px `#555`; errors 12px `#F44336`.
- Hide-rule rows are cards: white, 4px, `#EFEFEF` hairline.
- Not changed: the top nav (86px, purple bar) and page header (70px); the design system says 64px + a 6px tenant
  accent bar and a 64px header. They mirror the admin screenshot this page was built from.
- Harness: 212 pass.

## Pop-ups on the RippleHire design system Dialog (2026-11-02)

Mocked (before / after for every pop-up), then approved. Source of truth: the `ripplehire-design` skill
(components/feedback/Dialog, forms/Radio, forms/Input, core/Button). One shared change, so all pop-ups follow it:
the 10 on the check page (reason, Submit report, Reverify, Use a different photo, Leave this reverify, Change
joining date, Not joining, Share report, Take photo, Crop) and the admin's Add documents.

- **Shell** (`.rh-scrim` / `.rh-dialog`; admin `.scrim` / `.dlg`): 50% black scrim, white surface with 6px radius
  and the mat-dialog shadow, 520px default width (wider dialogs keep theirs).
- **Title row:** 20px 24px, `#D8D8D8` divider, title 18px / 600; the close × is a 40px round icon button with
  the grey `#EBE8E8` hover.
- **Body:** 24px 24px 0, 16px / 1.6. Main copy in the dialogs moved from 13.5px to 16px, secondary grey text
  to 14px.
- **Actions:** bottom right with 32px 24px 24px padding, Cancel (secondary, `#CCC` border) then the primary.
  Buttons in dialogs are 4px, bold, 16px; on hover they lift (shadow) and keep their colour; disabled fades
  to 65%.
- **Fields:** every note / comment and the joining date are underlined inputs (`.rh-utext`: `#A5A5A5`, blue on
  focus); the reason note sits in `.rh-ufld` with a label ("Note (optional)" / "Note (required)" for Other) and
  turns red with the message under it.
- **Reason picker:** the stacked option buttons became a **radio list** (`.rh-radio`: 16px ring, blue with an
  8px dot when chosen). Copy: "Pick a reason. It's recorded against your name."
- Only pop-ups changed; buttons and fields on the pages keep their current style. Escape, × and clicking outside
  behave as before.
- Harness: 209 pass.

## Admin: identity documents by kit, and hide rules (2026-10-28)

The same document (e.g. Aadhaar) can be uploaded in several Candidate Portal kits, and document names are free
text, so one tenant can have 100-200 names with duplicates ("Aadhaar", "Aadhar card", "aadhaar upload") and
noise ("gg", bills, test uploads). Brainstormed (A: kit in brackets, B: group by kit, C: group by document),
chose **C**, mocked, then iterated on a clickable prototype before building.

- **Documents compared** (Photos to compare → Identity documents): each chosen document shows its kits, e.g.
  "Onboarding kit, Pre-joining kit · BGV kit left out" or "All 2 kits: Onboarding kit, BGV kit".
  Untick to remove. (A "Change kits" link and a hint about kits added later were removed.)
- **"+ Add more" pop-up** (720px wide, fixed search and counts, the list scrolls): one row per document;
  a document in one kit just names the kit, one in several shows "3 kits ▾" and opens to a checkbox per kit.
  Ticking a document ticks every kit that collects it, including kits added later; leaving a kit out shows
  the document as partly ticked and "2 of 3 kits". Already-chosen documents show ticked (the pop-up is also
  where kits are changed), so the button is **Save (n)**. Plain search over documents and kit names that
  ignores spelling ("aadhar" finds Aadhaar card, Aadhar card, aadhaar upload…); "Showing x of y · n hidden by
  rules"; **Selected only (n)**.
  - Removed during iteration: a Hide icon per row, a regex toggle in the pop-up search, hiding whole kits.
- **"Hide documents from the list"** (below): rules in plain text or, with the **.*** toggle, a regular
  expression; each rule shows how many documents it hides; adding one previews the matches as you type
  ("Matches 7 documents: …"); an invalid pattern can't be added; "17 of 141 documents hidden · Show list".
  Hidden documents never appear in Add more; documents already compared stay compared.
- **Settings:** `photos.docSel` ({name: {off:[kits left out]}}, `null` in the defaults so `idvMerge` passes
  the map through) and `photos.hideRules` ([{p, re}], defaults: `bill` and
  `^(gg|gh|12|dob|nda|abc|xyz|test|misc|others)$`). `photos.documentTypes` stays in sync with the chosen
  documents, so the check page is unchanged.
- **Demo data:** about 140 document names across 8 kits (`CP_DOCS` in the admin), including the messy names
  from a real tenant. The real list would come from CP (document name and kit per upload field).
- `color-scheme: light` on the admin, so native checkboxes don't turn dark in a dark-mode browser.
- **Not done yet:** the check page doesn't use kits (a document is compared wherever it is).
- **Decided 2026-10-29 (with the developer): one entry per kit upload.** An Aadhaar uploaded in the Onboarding
  kit and another in the Pre-joining kit are two separate CP records, so the check shows two entries,
  "Aadhaar card · Onboarding kit" and "Aadhaar card · Pre-joining kit", each compared and counted on its own.
  The kit name goes after the document name on the comparison card, submit dialog, report, PDF and Activity.
  - Known trade-off: the same image uploaded in both kits is compared and counted twice. CP doesn't store
    file hashes; a later option is to hash both files in memory at check time (they're read anyway to send to
    AWS), show "Same image as …" and not count it twice. Not a blocker.
  - To confirm with the developer: a ticked kit that wasn't filled in gives no entry; a re-upload inside the
    same kit replaces the earlier file (one entry).

## Reverify can reuse the joining-day photo (2026-10-28)

Raised in a stakeholder discussion: weeks after Submit the recruiter wants to reverify, but the candidate
isn't with them. Mocked on the real screens, iterated, then approved.

- **One flow for both Reverify paths** (a photo on file changed after Submit, or Reverify clicked by choice):
  Reverify → confirm → choose the photo → run.
- **Pop-up:** the first bullet is now "Next, you'll choose the photo to check: the joining-day photo again,
  or a new photo of the candidate. It will be compared against every photo on file."
- **Photo step** ("Choose the photo to check", was "Upload joining day photo" on a reverify): the same dashed
  box as the normal upload, with three buttons: **Use joining-day photo (14 Aug)**, Take photo, Upload file
  (`reuseSource`, `useReusedPhoto`). Enabled in both paths.
  - Iterations: a separate card with the photo + "or" + the upload box was merged into one box; the small
    thumbnail on the button was removed; a version that disabled the button when nothing on file had
    changed ("would give the same result") was dropped: it stays enabled in both.
  - The photo offered is the one from the current report. If that report used a later photo, the button
    says "Use photo from 30 Aug".
- **After choosing it:** no consent / "person who reported to join" checkboxes (confirmed for this photo
  on the joining day; "Consent and the joining-day confirmation carry over from that check."), no Crop,
  **Choose a different photo** goes back (`clearReusedPhoto`). It still goes through the quality check.
- **The report says which photo was used** (`photoSource:'reused'`, `photoTakenAt` on the entry;
  `reusedInfo`, `joinPhotoLabel`): header "Joining-day photo from 14 Aug (reused) · Taken 14 Aug 2026,
  09:41 IST · reused by A. Sharma"; comparison panes and the viewer use the same label; submitted report
  "Joining-day photo from 14 Aug reused by A. Sharma · taken …"; Activity "Joining-day photo from 14 Aug
  reused". `photoStamp` keeps the time the photo was taken.
- Toast after Start reverify: "Reverify: choose the photo to check".
- Harness: 206 pass.

## Reverify pop-up: a text list of what changed, no photos (2026-10-28)

Mocked on the real screens, then approved.

- The pop-up used to show a **Before / Updated photo pair** per change. Dropped: a removed photo still showed
  its old photo as "Before" (against the rule above), several changes made the pop-up scroll, and the pop-up
  is a confirm step, not a comparison.
- **Now one text row per change** (`reverifyChanges`, `.rv-list` / `.rv-row`): the photo name, then
  "Replaced by <who> · <date, time> IST", "Added by …" or "Removed from file by …".
  - A middle version showed a small thumbnail of the photo on file now; dropped too, because people would ask
    whether it was the new photo or the old one.
- **Opening line counts the changes** (`reverifyIntro`): "1 photo on file changed after the report was
  submitted. Reverifying starts a fresh check against all the current photos on file." / "3 photos …".
- The old photo isn't lost: the current report is kept as a previous version (open it from Activity).
- Unchanged: the three bullets, the optional reason field, Cancel / Start reverify, the out-of-date banner.
- The old `.rv-chg*` styles were removed.
- Harness: 201 pass.

## A photo removed from the file before Submit stays as a Removed row (2026-10-28)

Mocked on the real screens, then approved. **Replaces the "Deleted photo" bullet of the section below**
(the row used to disappear, with only a grey line in the notice).

- **The row stays in its place** (`applyMidChanges` turns it into `status:'removed'` instead of splicing it
  out; the photo still leaves `c.photos`). `removedCard`: the reference side is a dashed placeholder with
  "Photo removed from file" (`removedPanes`), the joining-day photo stays on the other side, a grey
  **Removed** badge, "Removed from file by <who> · <when>" under the name, no button. A grey note:
  "Removed after the check ran: … left out of the result and doesn't need checking. Its earlier result
  (Match) isn't counted." (`wasResult`).
  - The placeholder only says "Photo removed from file"; the label / who / when line inside it was dropped
    (already in the row header).
- **Left out of the result:** `photoState` is null for it, so the verdict and counts ignore it. Footers say
  "1 of 3 checked" (not "of 4") and add "1 removed" (`removedCount`, `reportSummary().removed`). It never
  blocks Submit.
- **Notice:** "1 photo was removed from the file. It stays in the report as removed and is left out of the
  result." Shown with the changed-photos line, or alone (bold, no button) once nothing else is pending.
- **Submit dialog and completed report:** "Removed" in both columns of the dialog, in the completed
  summary rows (`badgeInfo`) and the same placeholder card (`completedCard`).
- **Activity:** "Application photo removed from file · Recruiter · by A. Sharma · after the check ran".
- **After Submit:** unchanged, a removal still puts the whole report out of date and needs Reverify.
- **Demo seed:** Imran's Application photo is removed by A. Sharma at 11:45 (between the 11:20 replace and
  the 12:05 add).
- Harness: 198 pass.

## A photo changes after the check ran, before Submit: only that photo is checked (2026-10-28)

Mocked on the real screens, then approved. **Replaces the 2026-09-18 rule** that a photo change during an
in-progress check voids the whole check and restarts it.

| When a photo on file changes | What happens |
|---|---|
| Before Submit (check run, report not submitted) | Only that photo is flagged; the recruiter runs the check for just that photo. Submit waits for it. |
| After Submit | Unchanged: the whole report goes out of date ("Needs reverifying") and Reverify runs a fresh check. |

- **Replaced or added photo:** when the in-progress check is opened, the change is applied to it
  (`applyMidChanges`): the row shows the new photo next to the joining-day photo, a "Not checked" badge,
  "Photo replaced / New photo added by <who> · <when>", and a **Run check** button (`runOne`), which compares
  only that photo with the same joining-day photo. The other comparisons are kept. A replaced photo's
  earlier review is cleared. After the run it is a normal row, with "Replaced / Added after the check ran,
  checked separately" under its name.
- **Deleted photo:** dropped from the check with a note in the notice ("… was deleted by … It's left out of
  this check."); it doesn't block Submit.
- **Notice** at the top of the check: "N photos changed after the check ran. Run the check for each one
  before you submit. The other comparisons are kept." + Go to photos.
- **Bottom bar:** same rule as Needs review (no Submit until nothing is left). While a changed photo is
  unchecked the button is **Run check** (`runNextPending`: runs the next unchecked photo and scrolls to it;
  "Checking…" while the last one runs), then **Review photo** if anything needs review, then **Submit
  report**. Changed photos come first because a single run can itself come back as Needs review. The text
  counts the unchecked photos: "2 not checked yet · 2 of 4 checked · 1 matched · 1 left to review"
  (`pendingFooterText`). The submit dialog can't open while anything is unchecked.
  - CTA wording iterated: "Run check for N changed photos" (overpromised: it only jumped), then "Go to
    (next) changed photo" (disliked), then **Run check** (same action as the photo's own button).
  - The photo's own button was "Run check for this photo"; shortened to **Run check**.
- **Activity:** "Round 1: screening photo replaced · Candidate profile · after the check ran", "New photo
  added: Round 3: manager round · Recruiter", and "Comparison run: Round 1: screening only · photo replaced
  after the check ran". The original run keeps its own count ("Comparison run: 3 photos", `runCount`).
- **Demo seed:** Imran Shaikh now has a real in-progress check (run on his joining day, 13 Aug 09:42, not
  submitted; Round 2 needs review). After it ran, his Round 1 photo was replaced (11:20) and a Round 3 photo
  added (12:05); both are crops of his own photo. Before this, opening Imran showed the upload step.
- Harness: 196 pass (12 new checks, some after the single runs settle).

## Worklist: search first, To verify / Completed as tabs, actions in the page header (2026-10-27)

Mocked on the real screen, then chosen based on what was observed during the demo.
- **Settings** and **Export to Excel** moved out of the Candidates card into the page header, right of
  "Verify identity" (`wlHeadActions`, shown only on the worklist, not on a candidate). On phones they are
  icon-only.
- **Search** (with Filter / Outcome and Sort) is now the first thing in the card.
- **To verify** and **Completed** are underline tabs below the search (were the two stat cards above it):
  16px labels, active tab black and bold with a 3px `#0076FB` underline, inactive grey, a count badge in
  each tab (`wl-tab`, `.cnt`). The old cards' sub-line sits at the right end of the tab row: "N ready to
  check" on To verify, "N need(s) reverifying" (amber) on Completed; hidden on phones.
- Removed the stat-card code (`statCard`, `STAT_META`).
- **For the product (Angular):** build the tabs with `mat-tab-group` (`mat-stretch-tabs="false"`,
  `mat-align-tabs="start"`, count via `ng-template mat-tab-label`, like `deletion-avtivity.component.html`).
  admin-angular's Material theme shows the active label in the theme blue (`#005CBB`); to match this look,
  override `--mat-tab-header-active-label-text-color` (and the focus/hover variants) to `#2A2A2A`,
  `--mat-tab-header-inactive-label-text-color` to `#747474`, and set the active label to 600.
- Tried and not chosen: the tabs styled exactly as stock `mat-tab` (48px, blue active label).
- Trade-off accepted: the cards' big numbers are gone; counts live in the tab badges.
- Harness: 184 pass (5 new layout checks).

## Take photo on desktop: the laptop camera (2026-10-21)

The PM asked for a Take photo button next to Upload file on desktop. Three options were mocked on the real
screen (Upload file only / laptop camera / "Use your phone" with a QR hand-off) and Rohan chose the
**laptop camera** (option B).
- **Desktop:** Take photo asks the browser for camera access (`getUserMedia`) and opens a "Take photo"
  dialog: live preview (mirrored like a selfie; the saved photo is not mirrored), a face outline, and
  **Capture** / **Cancel** / **Upload a file instead**. Capture puts the photo in the usual card as "Laptop
  camera photo" (`photoSource:'webcam'`); consent, quality check and Submit are unchanged.
  - Change photo reopens the camera for a camera photo; the multiple-faces button reads "Take new photo".
  - Cancel, Esc or clicking outside closes the dialog and turns the camera off (`stopWebcam`).
  - Camera blocked: "Camera access is blocked. Allow the camera for this site in your browser settings, or
    upload a file instead." No camera: "We couldn't find a camera on this device." Capture stays disabled.
  - The button only shows when the browser supports the camera API and the admin camera setting is on
    (`camAvailable`). The camera needs HTTPS, which the Vercel site has.
  - `render()` rebuilds the page, so the live stream is re-attached after each render (`attachWebcam`).
- **Phones:** unchanged, they still use the phone's own camera (file input with `capture`).
- **Activity:** a camera photo reads "Joining-day photo taken with the laptop camera" ("Photo taken with the
  laptop camera" on a reverify); a file still reads "uploaded" (`photoEventText`, stored on the check as
  `photoSource`).
- **Concerns raised before the decision (kept for the record):** the joiner may have to sit in the
  recruiter's seat or the laptop gets turned round; in that seat the joiner can see other candidates' data;
  webcam photos are darker and lower resolution, so more may fail the quality check; asking consent with the
  camera already on feels backwards. Not chosen: "Use your phone" (QR code, photo taken on the recruiter's
  phone appears on the laptop), which avoided these but needs more to build.
- Harness: 179 pass (7 new checks); verified in a real browser with a simulated camera (capture, change
  photo, Esc, Activity wording).

## Leave-reverify pop-up, Inconclusive outcome, 2-line stage bar (2026-10-19)

Previewed on a canvas of real screens and approved by Rohan.

- **Back during a reverify asks first.** After Start reverify, the back arrow before Submit report opens
  "Leave this reverify?" (Stay / Leave): "<name> will move to Check in progress on the To verify tab. You
  can continue the reverify from there." It also says what's kept ("The comparisons so far are saved", or
  "The photo you added isn't saved yet"; the current report stays until the new one is submitted).
  - **Leave** sets `c.reverifying`: `wlStatus` = in review, so the candidate leaves Completed and shows on
    To verify as Check in progress. No Delayed badge for a reverify (`isOverdue`).
  - Opening them again continues the reverify: the upload step if nothing was compared (`resumeReverify`,
    no second Activity entry), or the in-progress comparisons if they ran. Submitting clears the flag.
  - The browser's own Back can't show a pop-up; it moves the candidate the same way without asking.
  - Before this, leaving a reverify before the comparison ran silently dropped it and the candidate stayed
    on Completed.
- **Every photo set aside = Inconclusive, not Match.** Bug: the report said "Can't confirm identity" (red)
  but the worklist showed Match, because anything that wasn't Not a match was shown as Match. Now, when
  nothing is left to compare (every photo set aside or couldn't be compared), `completedStatus` is
  `inconclusive`: "Check completed · Inconclusive" (grey), a new **Inconclusive** option in the Outcome
  filter, the report header "Inconclusive: no photo could be confirmed" (grey, info icon; also the PDF),
  and "Inconclusive" in the Excel export. If only some photos are set aside, the result still comes from
  the rest (Rohit's seed, one set aside, is now Match, as the worklist always showed).
  - Considered: blocking Submit when everything is set aside. Not chosen: Inconclusive keeps a record that
    the check was done and couldn't be confirmed.
  - Name kept as **Inconclusive**, not "Can't confirm identity" (decided 2026-10-19): that phrase is already
    the red header of a Not a match report, and "Can't confirm" is the button that sets one photo aside.
    Reusing it would make "we couldn't tell" read like a fraud flag. If plainer words are wanted later,
    "Couldn't confirm" works only if the Not a match header is renamed too (for example "Not the same person").
- **Stage bar: 2 lines on To verify, none on Completed.** People said the third line never fills on To
  verify, and on Completed it's always full. To verify: Not joined yet 0 of 2, Ready to check 1 of 2,
  Check in progress 2 of 2. Completed: status and result text only. (Noted: a full bar on Check in progress
  may read as "done"; light blue for the second line is the fallback if that confuses.)
- Harness: 172 pass (updated stage / completed-status checks; new checks for Inconclusive and the pop-up).

## Worklist stage bar = progress only, in blue (2026-10-12)

A developer reading the worklist was confused: the third segment never fills on To verify (a finished
check moves to Completed), "Check in progress" was blue while "Ready to check" was black, and on
Completed the green bars competed with the result (a "Not a match" row had three green bars).
Decision: the bar only shows how far along the check is; the result colour lives only in the text.
- To verify: all status text black; done stages blue (`#0076FB`), the rest grey. Ready to check = 1
  blue, Check in progress = 2 blue, Not joined yet = all grey. The third segment reads as "one step left".
- Completed: all 3 segments blue for every row; the text carries the result as before: "Check
  completed · Match" (green), "· Not a match" (red), "Needs reverifying · …" (amber).
- Tried and not chosen: green progress + bars in the result colour (green / red / amber); a neutral
  grey bar on To verify with no bar on Completed.

## "Couldn't compare" cards show the photos (2026-10-08)

- A "Couldn't compare" card now shows the reference (document) and the joining-day photo like every
  other comparison, with "Why we couldn't compare" underneath, so the recruiter can see why (scan too
  dark, cropped, no face on the document). Click either photo for the full-screen viewer. The header
  thumbnail is dropped (the photos are already shown). Applies to the review screen, completed
  report, PDF and Activity preview.
- Fixed the double full stop in the reason ("…reference photo.. The scan…").
- Viewer fix: it picked the photo by position in the candidate's full photo list; with the admin's
  "Photos to compare" able to skip photos that could open the wrong one. It now uses the check's own
  rows (`state.rows`), and the joining-day photo shows its real date and time.

## Admin screen: Joining-day Identity Check settings (2026-10-08)

`admin.html`, styled like the other RippleHire admin screens (AI Voice Interview, Interview & Review
Setup, Impersonation Verification): dark top nav, back arrow + title, left sub-nav, one white card,
green toggles, role checkboxes + "Allow specific users" chips, underlined inputs, Submit bottom right,
RH toaster top centre. Settings are saved in the browser (`localStorage` key `rhIdvSettings`, shared
with `index.html` on the same site) and the prototype reads them on load, so they really drive it.
The settings model + defaults live in one block (`IDV_DEFAULTS`, `idvLoad`, `idvSave`) copied into
both pages; anything missing falls back to the defaults. Worklist has a **Settings** button.

| Section | Configurable | Effect in the prototype |
|---|---|---|
| Basic setup | on/off; rounds (Offered, Onboarding, Hired); who can run checks, submit reports **and reverify** (one rule, same person; merged 2026-10-08; roles + specific users) | off shows a "turned off" card; worklist lists only candidates in the chosen rounds; no access hides the action or shows a note (`canDo`) |
| Photos to compare | application photo; interview photos (all or selected Round 1-4); identity documents (checkboxes, Aadhaar / PAN / Driving licence ticked by default, "+ Add more" pop-up for Passport, Voter ID, …) | `comparePhotos(c)` decides what each run compares and what the photo list shows |
| Match rules | Match / Needs review thresholds for photos (85/50) and documents (65/40); Reset to defaults (thresholds only, only here) | `photoBar` / `reviewFloor` |
| Photo upload | camera on/off, file upload on/off | Take photo / Upload file buttons |
| Reverify | out of date when a photo is replaced / deleted / added; ask for a reason; who is notified | `applyOutdatedRules`; reason box in the Reverify dialog, saved in Activity; Activity says who was notified |
| Report | company timezone | times converted (fixed offsets, no daylight saving) and labelled on the report and in Activity (`tz`, `tzTime`) |

**Hidden for now (2026-10-12):** the left menu shows only Basic setup, Photos to compare and Match
rules. Photo upload, Reverify and Report are hidden (`SECTIONS` in admin.html); their code stays and
their settings keep the defaults (camera + file on; out of date on replaced / deleted / added; no
reason; Recruiter notified; timezone IST). A browser that saved other values before keeps them until
the sections come back or the setting is cleared.

**Not configurable on purpose (always on):** photo quality checks (more than one face, blurry, too
dark, not facing, face covered; no face), crop, the confirmation checkbox wording, reverify on a
current report, the downloaded file name. A first version exposed these; removed on review.
Roles exclude Subsidiary Recruiter. No gating rule (for example "mark joined only when confirmed")
for now.

**Prototype limits:** settings are per browser (no backend); the signed-in user is fixed as
A. Sharma (Recruiter) for access rules; "notify" is shown in Activity, no email is sent.
Harness: checks for each setting; all pass with the defaults unchanged.

## Candidate page, report-only view, PDF trims (2026-10-07)

**Context (new track).** Customer Success wants the identity check to also run as an automation in
RippleHire's Agent Builder (no-code automations), for example when a candidate reaches the Offer
round. No photo is taken: one photo on file (application photo for now) is the reference and every
other photo on file is compared against it. Decisions so far:
- The automated check is kept **separate** from the joining-day flow: its own standalone report page,
  not in the worklist or Activity. In the product it is opened from a Collab entry on the RippleHire
  candidate page ("View report", new tab).
- No admin screen for the automation (the automation itself picks the reference and the photos).
  The joining-day check will need its own admin screen later.
- Open: whether an unattended run can produce "Needs review" or only Match / Not a match.
- Next: design the automated report (same look as the joining-day report).

**Candidate page** (`candidate.html`, standalone; the manager's idea). Layout A1 chosen from 6 options
(split view, profile + report cards, journey timeline; then 3 split-view variants):
- left: profile card (photo, name, RHID · role, stage pill, then Email, Phone, Joined, Location,
  Recruiter, Source) and the list of every report for the candidate, each with a result pill
- right: the selected report with Download
- trimmed on review: no Requisition, no "Open in new tab", no icons and no dots in the list, no dot on
  the stage pill, role shown once (under the name)
- the joining-day report on the right is the **real** finalized report (see below), loaded once in an
  iframe; Download prints it. Automated / Shield / Impersonation show placeholders until samples arrive.
- demo data: Rahul Deshmukh (c1)

**Report-only view.** `index.html?reportOnly=<candidate id>` renders just the report document
(`reportPrintDoc`, the same one Download and the Activity preview use) and nothing else
(`reportOnlyView`; `render` is frozen). If the candidate has no submitted report, `demoReportFor(c)`
builds one from the seeded scores (review band / poor quality confirmed as same person, below 50
marked not a match).

**Flag text is fixed, not AI-written.** AWS CompareFaces returns a similarity score, not an
explanation, so every flagged row shows fixed text from its score band: Needs review "Borderline
similarity" (or "Low photo quality"), Not a match "Looks like a different person", Couldn't compare
"No face detected". The hand-written per-photo explanations in the seed data (`cause`, `qreason`) are
removed; `causeText` = `aiReason`.
- **Open idea (likely next):** real hints from AWS. CompareFaces also returns each face's quality
  (sharpness, brightness) and pose, so we could say "The reference photo is blurry" or "Face turned
  away in the reference photo". Needs `api/compare.js` to return those fields plus wording rules.

**PDF / report document**
- photo captions in the completed report (page, PDF, Activity preview, candidate page) now match the
  review screen: left "<photo name> · <date>" ("Photo taken during Round 1: screening", "Identity
  document"), right "Photo taken on joining day · <time>" (reverify: "Photo uploaded · <time>").
  `completedCard` reuses `comparePanes`; `completedPanes` (the "Reference" / "Joining day" labels)
  is gone.
- the "Confirmation" section (consent + "taken on the joining date") is removed from the report
  document everywhere (PDF, Activity preview, candidate page). Together with the hidden "taken and
  confirmed by" line, the PDF no longer states consent or who confirmed the photo; the report page
  still shows the line.
- "Version 1" removed from the report header (2026-10-07, after the first real PDF download). Only
  an older, replaced report still says "Version N of M (superseded)" there.
- **Summary rows show photo name + result only.** The date next to each result read like the time of
  the match (all comparisons run at once, on joining day); the photo's own date stays in its card
  (title and caption). Removed `.s-date` (2026-10-07).
- **No "Downloaded by … on …" in the PDF; details go in the file name** (agreed with Kabir and Atharv,
  2026-10-07). The backend generates the PDF once when the report is submitted and stores it in the
  cloud, so opening/downloading is instant. A per-download line would force a re-render on every
  download. None of the other RippleHire reports (transcript, Impersonation, iCatch) have it either.
  - footer is now only "Confidential. Contains the candidate's personal data, including face images."
  - file name: `<RHID>-JoiningDayIdentityCheck-<report id>` (e.g. `RH49006-JoiningDayIdentityCheck-RHS-49006-0813`),
    `-v<N>` added only for an older, replaced version (`reportFileName`). In the prototype the page title
    is set to it for the print, since Save as PDF uses the title as the file name.
- **Timezone on every time.** Any date with a time gets the company timezone label ("18 Apr 2026, 10:30
  IST"): Submitted line, summary rows, card dates, photo captions, out-of-date banner, review screen.
  Date-only values stay plain. Application photos and documents now carry their upload time in the
  sample data too ("02 Apr 2026, 14:12 IST", "Uploaded 20 Jun 2026, 11:05 IST"), as the product records it;
  a replaced photo takes the replacement's date and time. One helper `tz()` with `COMPANY_TZ = 'IST'`; in the
  product, times are stored in UTC and shown in the tenant's timezone (same for everyone who opens or
  downloads the report), not the viewer's.
- Report header shows the RippleHire **logo** (`RH_LOGO`, a 163x33 PNG from the brand team, 24px tall)
  instead of the word. Open: swap in the SVG for a crisp print (the file is in OneDrive, not reachable yet).

## Reverify: what the recruiter confirms, "confirmed" wording, current photos (2026-10-06)

- **"Attest" is gone from the UI.** Report line "Joining-day photo taken and confirmed by …",
  PDF heading "Confirmation", upload flow "Confirmed as the joining-day photo of the person who
  reported to join". (Code names like `attest` / `rpt-attest` are unchanged.)
- **Reverify still asks for an upload.** Reverify opens the upload section; the recruiter uploads
  a photo of the candidate. We can't know if it's the joining-day photo or one taken today, so a
  reverify never claims a date:
  - second box: "This is a photo of <name>, the person who reported to join on <joining date>."
    (the consent box is unchanged)
  - report line: "Photo uploaded and confirmed by A. Sharma · <upload date, time>"
  - PDF Confirmation: "Consent was obtained from the candidate to use and compare this photo.
    The photo is of <name>, the person who reported to join on <joining date>."
  - in-progress card / pane caption / Activity: "Photo uploaded"
  - First checks keep the joining-day wording and the joining-date stamp.
  - Mechanics: `startReverify` sets `state.reverifyRun`; the run's entry gets `reverify:true`;
    `isReverifyCheck(hh)` drives the wording; `photoStamp(c, hh)` gives the time on record.
- **Reverify compares against the photos on file now.** Bug: after Ananya replaced her
  application photo, a reverify still compared against the old one. `applyPhotoChanges(c)` now
  applies replaced / deleted photos to the candidate before the run (old reports keep their own
  copies of the photos they compared).
- **Tried and dropped** (so nobody rebuilds them):
  - reusing the saved joining-day photo with no upload, plus a "Take a new photo instead" link
  - asking "When was this photo taken? On the joining day / Today"
- Resolves the "attestation date on reverified reports" open item below.
- Harness: new checks for each change; all pass.

## Downloaded report = the report page (2026-10-06)

- **Download prints the report page itself**, not a separate black-and-white layout. The same
  document shows in the Activity "View report" preview, so the two always match.
  `reportPrintDoc` renders `completedReport` for that version (state fields swapped in with
  `withState`, then restored), inside `.rpt-print`:
  - every control hidden (back, Reverify, download, activity, expand/collapse arrows, the banner's
    Reverify); `.rpt-print` has `pointer-events:none`
  - the "Joining-day photo taken and confirmed by …" line is hidden in the PDF (removed 2026-10-07);
    the Confirmation section at the end covers consent and who is in the photo
  - every comparison open; cards don't split across pages. Since 2026-10-07 the two photos fill the
    card width, cropped to head and shoulders (`.rpt-pane` 16:10, `object-fit:cover`, top 22%), with
    the result top-right and the reviewer note underneath; a 3-photo report is about 1.6 A4 pages.
    Tried and dropped: two cards per row, photos-left/result-right, a compact one-line row.
  - no page margin (`@page{margin:0}`), so Chrome has nowhere to print its own date / title / URL /
    page count; a repeating table header/footer (`.pp-frame`, `.pp-sp` 12mm) gives each page its
    top and bottom space
  - colours print as on screen (`print-color-adjust:exact`)
  - a print header (RippleHire, report ID, version, "of N (superseded)" for an older one; no
    sub-line under RippleHire, removed 2026-10-07) and at
    the end the attestation consent text and the confidentiality line ("Downloaded by … on …")
  - an older version printed after newer photo changes doesn't show the out-of-date banner
    (`state._noStale`)
- No page numbers: the old "Page 1 of 1" was fixed text and a browser print can't number pages
  reliably. The confidentiality line now appears once at the end.
- Removed the old PDF layout (`pdfTile`, `pdCol`, `pdfRowNote`, the `.pd-*` table/stamp styles).
- Harness: 3 new checks; all pass.

**Open items**
- Not yet checked as a saved PDF from a real print dialog.
- The out-of-date banner in a downloaded report still ends "Rerun the identity check again."

## Activity keeps every report, report preview, outcome on Completed rows, top toaster (2026-10-06)

- **Activity is append-only.** Bug: starting a reverify wiped Activity (the 14 Aug report and
  everything before it vanished, and "Verification enabled" moved under Today), because the
  timeline was rebuilt from the open check only. `activityLog` now builds from every check on file
  for the candidate (`state.history` never dropped old reports), every photo change (current
  `staleInfo` plus `c.pastChanges`, which `confirmSubmit` keeps when it clears the flag) and every
  reverify (`c.reverifyLog`, written by `startReverify`). Events sort newest first and group by day.
  A new run stamps `entry.ranAt` with the full date and time.
  - "Reverify started" says which version was kept ("version 1 report kept").
  - Once a candidate has 2+ reports, each "Report submitted" carries a Version N tag.
  - A review started and left unsubmitted shows "Review not submitted" with **Continue review**.
  - Events in the same minute keep the order of the flow (reverify, photo upload, quality check,
    comparison, submit). Before this fix, "Reverify started" sorted above the new report.
- **View report from Activity.** Every "Report submitted" event has a **View report** link. It opens
  that version as the A4 report document (the same layout as the PDF) in a full-screen preview
  with **Download** and **Close** (Esc or clicking outside also closes). The page underneath and
  the drawer stay as they were. Download prints the previewed version, not the page's report.
  An older version's PDF header reads "Version 1 of 2 (superseded)".
  - We tried opening old versions as the report page with an "Older report" banner; dropped it.
    The report page UI is not changed for versions.
  - The preview reuses the print styles: they are copied, scoped under `.rh-repview`, at screen
    size. State key is `repPreview` (`reportView` was already the report's row filter).
- **Completed rows: outcome after the stage**, no separate pill on the right.
  "Check completed · Match", "Check completed · Not a match",
  "Needs reverifying · Application photo replaced" (or "... deleted", "2 photos replaced",
  "1 photo replaced, 1 deleted"). The old "Matched on 14 Aug" pill is gone; the old result is
  still on the report page and in the export. The stage column is 340px on Completed rows.
- **Outcome filter:** out-of-date reports sit only under "Needs reverifying", not under Match /
  Not a match (their rows no longer show the old result). Counts add up to All.
- **Success toaster is top-centre.** The real product shows toasters top-centre (the RH UI skill
  says bottom-right; that is wrong for us). Mobile: full width, 16px gutters, top.
- Harness: new checks for each change above; all pass.

**Open items**
- ~~Attestation line on a reverified report still uses the joining date.~~ Resolved 2026-10-06:
  a reverified report shows "Photo uploaded and confirmed by … · <upload time>" (see above).
- The small dark toasts ("Reverify started", "Photo downloaded", "Exported") are still bottom-centre.

## Worklist: "To verify" tab and one Filter dropdown (2026-10-05)

- **"Pending" is now "To verify".** "Pending" sounded like the check was stuck, and "Open" sounded like
  it had already started. The tab holds Not joined yet, Ready to check and Check in progress, so the
  label is the recruiter's to-do list. Changed on the stat card, the old pill and the export Status
  column. The internal key is still `pending` (`?v=pending` links keep working).
- **Stat card sub-line: "N ready to check".** Was "N checks in review". It counts only joined
  candidates with no check started, the work a recruiter can pick up now. We chose one line over
  all three stage counts so the card stays small and doesn't wrap on mobile.
- **One Filter dropdown on To verify** (replaces Timing). Tick boxes in two groups:
  Stage (Not joined yet, Ready to check, Check in progress) and Joining (Today, Delayed).
  Ticks in one group add up (OR); the two groups narrow each other (AND); nothing ticked = everyone.
  So "Ready to check + Delayed" = late joiners nobody has started, and "Delayed" alone still spans
  every stage. Each option's count is within the other group's ticks. The menu stays open while
  ticking; "Clear filters" shows once anything is ticked. Label: "Filter: All (7)", the picked
  names when 1 or 2 are ticked, "3 selected" beyond that.
  - **Upcoming is gone.** It was always the same candidates as Not joined yet, so that tick covers it.
  - We tried a separate Joining + Stage pair first; it felt like two filters doing the same job.
  - Completed keeps its own Outcome dropdown; stage/joining ticks are ignored there and reset on tab switch.
  - URL: `st=ready,inprogress&j=delayed`. Old `w=today|delayed|upcoming` links open with the matching tick.
- Harness: 6 new filter checks; all pass.

## Walkthrough-video display fixes (2026-10-01)

Found while recording the walkthrough video. Display only; no logic changes.

- **Reviewer record line, no space before the comma.** After Match on a Needs-review row the line read
  "Same person , confirmed by review · 10:14": the line is an `inline-flex` with `gap:8px`, so the gap
  also landed between the bold label and the ", confirmed by review" text. The label and the rest of the
  text now sit in one inner `<span>`, so the gap is only after the coloured dot. Fixed in all three places
  that draw this line (`reasonCodes`, `matchOverride`, `nomatchOverride`).
- **Reviewed time is 24-hour.** `nowTime()` used `toLocaleTimeString`, which gave "01:53 PM" on a 12-hour
  locale. It now builds `HH:MM` by hand, the same way `nowStamp()` does ("13:53").
- **Joining-day stamps come from the candidate.** The in-progress report (`reportFeed`) said
  "Run by A. Sharma · 12 Aug 2026, 09:41 IST", and the joining-day pane caption in `comparePanes` said
  "15 Aug 2026, 09:41", for every candidate. Both now use `joinStamp(c)` (= the candidate's joining date +
  ", 09:41"), the same rule as the completed report (see "Date bug fix" under Completed report redesign).
  `comparePanes` now takes the candidate as a 4th argument. The unused legacy "Photo taken today" branch in
  `render()` had the same two strings and got the same fix.
- **Data: Rahul's PAN card shows a faceless document.** It is seeded "Couldn't compare: no face detected",
  but its sample image clearly had a face. Any on-file document seeded `cant:true` now uses `FACELESS_DOC`
  (the image the seeded joiners already use for this case), set after the real images are attached.
- Harness (`verify_report.js`) has 5 new checks for these fixes; 80 pass.

## Re-crop from the original photo, "Matched on" pill (2026-10-01)

- **Out-of-date result pill in the past tense.** On a "Needs reverifying" row the greyed old-result pill
  reads **"Matched on 14 Aug"** (or "Not matched on <date>"); it was "Match on 14 Aug". Current results on
  Completed keep "Match" / "Not a match".

- **Problem found in testing:** "Apply crop" replaced the photo, so after an over-tight crop (only an eye)
  the tool could only re-crop that small piece; the rest of the face was gone. And the Crop chip was hidden
  on every failed check, so after a self-inflicted "face partly covered" error only Change photo was left.
- **Fix:** the first crop keeps the original upload (`state.photoOriginal`) and every crop stores its box in
  original-image pixels (`state.cropRect`). The crop tool always opens on the **original** with the last box
  in place, so the box can be widened back out. **Reset to original** (crop tool footer, shown once a crop
  exists, `resetCrop()`) undoes the crop; nothing is submitted. Change photo / a new upload / leaving the
  candidate clears both.
- **Crop chip** now shows whenever a photo is chosen and nothing is running, including after a failed check;
  the only exception is the multiple-faces error, which keeps its own Crop photo button. The label stays
  **"Crop"** (we kept "Crop" over "Edit": it says exactly what the tool does, and "edited" photos would raise
  questions in an identity check; if rotate is ever added, label it "Crop & rotate").

## Worklist: no In progress tab, stage bar per candidate (2026-09-30)

- **Two stat cards: Pending and Completed.** The In progress tab/card is gone. Pending now holds every
  unfinished check, both not started and in review (`wlStatusRows('pending') = !isCompleted`). Its sub-line
  reads "N check(s) in review" when any exist, else "Awaiting a check". Progress is never lost: a started,
  unsubmitted check stays saved and shows on Pending. Old `?v=inprogress` links (and `setWlView('inprogress')`)
  land on Pending.
- **Name line:** name, full joining date ("3 Aug 2026", `fmtLong`) and a timing badge, **Delayed** or
  **Today** only (`timingBadge`); no Upcoming badge, and no badge once a check is complete. The line under
  the name is just RHID · role (the old "12 days ago, 3 Aug" text is gone). The Timing filter keeps its
  All / Today / Upcoming / Delayed options (Upcoming is still useful to find future joiners).
- **Stage bar** (`stageInfo`, `stageBar`), on both tabs: one label over a 3-segment bar (green done, blue
  current, light blue ready, grey not reached, amber attention):
  Not joined yet (grey ×3) · Ready to check (green, light blue, grey) · Check in progress (green, blue, grey)
  · Check completed (green ×3) · Needs reverifying (green, green, amber). Completed rows also keep the result
  pill (Match / Not a match / greyed "Matched on <date>" / "Not matched on <date>") in its own column. On phone the date + badge wrap
  under the name and the bar sits below.
- Chosen from a Claude Design canvas: a full three-step timeline (too heavy), a slim bar (picked) and a
  label-only version. Stage names replaced the placeholders "Joining / Identity check / Check complete".
- **Submit toaster links to the result.** After Submit the candidate leaves Pending, which can feel like they
  vanished, so the success toaster now has a **View in Completed** link (`viewCompleted()`: closes the
  toaster, returns to the worklist on the Completed tab). Auto-dismiss is 5s (top of the DS 4-5s range) to
  leave time to click it.
- Export to Excel: Status is Pending / Completed, plus a new **Stage** column. Tests updated (in-review
  check on Pending, stage labels, no In progress view).
- **Decided in discussion (2026-09-30):**
  - A check is **never discarded** when the recruiter leaves before submitting. We considered "one sitting,
    leaving loses your progress" and rejected it (review work is lost, exits like a crash or timeout cannot
    be warned about, and there is no pause or hand-off).
  - A reverify that has run but is not submitted shows on **Pending** as "Check in progress" (the In progress
    tab no longer exists); it returns to Completed as the next version once submitted.
- **Open items:**
  - **Previous report versions can't be opened on screen.** The Reverify dialog says the current report is
    kept "as a previous version, open it any time from Activity", and it is kept and numbered (Version 2 in
    the PDF), but the Activity drawer only lists events and has no link to open an older report. Either
    build a versions list in Activity or reword the dialog.
  - Manual Reverify still asks for a **new** joining-day photo vs reusing the original (see below).

## Reverify, re-run, crop-before-submit and toaster (2026-09-29 to 2026-09-30)

- **Submit success toaster.** Submit report now shows the RippleHire success toaster (bottom-right,
  420px, radius 12px, 2px green `#12B76A` left border, check on `#D1FAE5`, close ×, auto-dismiss 4.5s):
  "Report submitted" / "<candidate>'s identity check has been submitted." (`rhSuccess` / `closeRhToast`).
  Before this nothing confirmed the submit. Other messages (Photo downloaded, Exported, etc.) still use the
  old dark pill `toast()`; switching them is open.
- **Submit timestamp format.** A live submit now stamps "29 Sep 2026, 16:54" (day-first, 24h, via
  `nowStamp()`), matching the seeded reports; it was the locale format "Sep 29, 2026, 04:11 PM".
- **Reverify button colours.** The out-of-date banner's Reverify stays **amber** (`.rpt-reverify-amber`,
  a deliberate exception to the RH button palette, product call: blue looked wrong on the amber banner).
  "Start reverify" in the dialog is standard RH **Primary** blue, text only (icon removed).
- **Out-of-date banner copy.** Title "<Photo> updated after report was submitted" (or "Photos updated…"
  for several); body "<Actor> updated the <photo> on <date>, <time>. Rerun the identity check again."
  A replaced photo reads as "updated"; added/deleted keep their verb (`staleTitle`, `staleSentence`).
- **Reverify dialog shows what changed** (`reverifyIntro`, `reverifyChanges`). Intro: "<Photo> on the
  file was changed, after the report was submitted. Reverifying starts a fresh check against all the
  current photos on file." Then a block per change: photo name, "Replaced by <actor> on <date>, <time>",
  and **Before / Updated** thumbnails (Before opens the viewer). Added = Updated only; deleted = "No
  photo". Dialog 560px. Demo seed: the candidate has one image, so Ananya's "updated" photo is a mirrored,
  tighter crop of her own photo (`staleInfo.newImg`, built at init).
- **Any photo / several changes.** `staleInfo` may carry a `changes` list (`staleList`, `changeFor`).
  Every changed row gets its own tag, amber "compared on" note and PDF note; banner, PDF stamp and
  Activity list each change with its own actor. Photo names read naturally mid-sentence (`photoPhrase`):
  "the application photo", "the Round 1: screening photo", "the Aadhaar card". Verdict says "before the
  photos changed" when more than one.
- **Manual Reverify** (replaces "Reopen review" on a current completed report). Nothing changed, but
  someone wants a fresh check days or weeks later. Briefly named "Run check again", then renamed to
  **Reverify** so the same flow has one name. It is a **secondary** button (refresh icon) next to
  Download report and Activity; the out-of-date banner keeps its amber Reverify. It opens the Reverify
  dialog in a no-change mode (`openRerun`, `state.rerunMode`): same title "Reverify this candidate?" and
  button "Start reverify", intro "This starts a fresh check against all the current photos on file.",
  and no Before/Updated block. We dropped an earlier "Nothing has changed since this report was
  submitted" line: the person who chose to re-run did not need it. Then the same upload flow; the old
  report stays as a previous version. Hidden while out of date (the banner's Reverify covers that).
  **Open decision:** it currently asks for a **new** joining-day photo (option a). Option b would re-run
  with the original joining-day photo, which keeps the "taken on the joining date" attestation true.
- **Crop before Submit (option A).** Experienced recruiters know multi-face photos are rejected, so they
  should not have to submit and wait for the error to reach Crop. Once a photo is chosen a **"Crop" chip**
  sits on the photo thumbnail (`.rh-cropchip`; hidden while checks run and in the multi-face error state,
  which has its own Crop photo button). It opens the same crop tool in `cropMode:'pre'`: intro "…then
  apply the crop. You can check the photo before you submit.", button **Apply crop**; the cropped photo
  replaces the upload, consent/attestation stay ticked, nothing is submitted. After-error crop is
  unchanged (`'fix'` mode, "Crop & submit", re-runs the checks). Option B (a third button in the row) was
  wireframed and rejected: three equal buttons dilute Submit and squeeze on phone.
- **Multi-face error, final copy and order.** Message (UI + `api/quality.js`): "We found multiple faces in
  this photo. Please upload a new photo or crop it so that only the candidate's face is visible."
  **Upload new photo** is the primary button, **Crop photo** the secondary (swapped on review).
- **Wireframes** for this prototype are drawn in the real screen's own design (candidate card, upload
  card, real photo, RH buttons), not grey low-fi boxes; the new element is marked with a dashed blue ring.
- **Reference: what Rekognition returns.** `DetectFaces` gives per-face Quality.Sharpness/Brightness
  (0-100), Pose (degrees), FaceOccluded and the face count; our rules turn those into blurry / dark /
  not facing / covered / no face / multiple faces. `CompareFaces` gives only a Similarity score per face
  (no reason); our bands turn it into Match / Needs review / Not a match, and a reference with no face is
  "Couldn't compare" (HTTP 422).

## Multi-face crop, photo viewer and report polish (2026-09-25 to 2026-09-29)

- **Quality gate copy is reason-specific** (`qualityErrorText(q)`, mirrored in `api/quality.js`). Each
  failure says what is wrong and what to do (no face, not facing, covered, blurry/dark). The quality gate
  itself is AWS Rekognition `DetectFaces`; 0 faces = `no_face`, more than 1 = `multiple_faces`.
- **Multiple faces -> crop-to-fix.** Background: a recruiter uploaded an interview screenshot of the
  candidate holding a PAN card; the card's printed photo counted as a second face. Agreed with the
  manager (Pravin): keep the one-face rule (two faces cannot be verified reliably, and "face + ID card"
  looks the same as a stand-in holding the real candidate's ID), but never leave the user stuck.
  - The check still runs **on Submit, after consent + attestation** (no ordering change).
  - On `multiple_faces` the upload card shows: "We found more than one face in this photo. Crop the photo
    so only the candidate's face is visible, or upload a new photo." with **Crop photo** / **Upload new
    photo**. Crop is offered **only** for this reason; other failures still ask for a retake.
  - **Crop tool** (`openCrop` / `initCrop` / `applyCrop`): our own lightweight dialog, no library. Freeform
    box with four corner handles, dimmed surround; "Crop & submit" draws the crop to a canvas, replaces the
    photo (filename gets "(cropped)") and re-runs the checks in order: face count, quality, comparison.
    Consent and attestation carry over. `initCrop` re-runs on every render while the modal is open, and
    drag updates the DOM directly (no `setState` per move).
- **Processing state:** removed the "Reading the uploaded photo / Matching against photos on file" caption;
  the two step indicators already say it.
- **Completed report:** summary table date and badge columns have fixed widths so they line up; the
  "Replaced 16 Aug" tag sits next to the source name (summary row and card header). **Reverify** now opens a
  confirm dialog first (fresh joining-day photo needed, current report kept as a previous version, new run
  becomes current once submitted); "Start reverify" opens the upload flow.
- **Completed tab:** "Needs reverifying" rows always sort to the top, keeping the chosen sort within each
  group. Out-of-date candidates stay on Completed (decided in the Variant B spec; the 2026-09-23 note said
  "Pending", superseded).
- **Report header buttons:** Download report is icon-only, styled like the Activity button (tooltip
  "Download report"); Activity tooltip reads **"View activity"**.
- **Full-screen photo viewer** (replaces the small white lightbox; matches the RippleHire document
  preview): dark top bar with back arrow, photo name + date, download icon that saves the photo as
  `<rhid>-<label>.<ext>`; dimmed page; photo fills the height, tall documents scroll. Closes on back arrow,
  Esc or clicking the dark area. Opens from the photos-on-file list and from both panes (reference +
  joining day) of every report comparison card (`openLightbox(i)` / `openLightbox('join')`).
- **References with 2+ faces** are not gated: `CompareFaces` compares the joining face against every face
  in the reference and we take the best match. Parked option: flag such rows as Needs review if it shows up
  in real data.
- **In-progress footer (B2):** "{matched} of {total} photos match" + only non-zero details (reviewed by you,
  set aside, doesn't match, couldn't be compared, left to review); button Submit report / Review photo /
  Review next photo.

## Completed report redesign - Variant B, summary-first (2026-09-25)

The completed (submitted) report was rebuilt as one consolidated view (`completedReport(s,c)`),
replacing the old candidate card + green Match banner + joining-photo card + "Report submitted" footer.

- **Header card** (one card): avatar + name + one line `RHID · role · Joins/Joined <date>`; right side
  **Reopen review** link + **Download report** + the **Activity** clock icon. Inside it a neutral-grey
  **verdict panel** ("Identity confirmed" / "Can't confirm identity") with "Submitted by ... · date" and a
  **summary table** (one link-row per reference photo: source, capture date, result badge; click scrolls to
  the card). Below: "Joining-day photo taken and attested by ... · <date>, 09:41 IST". Empty Email/Phone are
  gone. Per-row "Change" links removed (single Reopen review in the header).
- **Photo cards** (section "PHOTO COMPARISONS"): source + date left; badge (Match green / Not a match red /
  Set aside grey) + chevron right; captions are just **Reference** / **Joining day**; the repeated
  "Match: ..." sentence is gone. A grey reviewer note shows **only** when a row was set aside or overridden.
- **Out of date** (`c.staleInfo`): amber banner "A photo changed after this check" + a filled amber
  **Reverify** (opens the upload flow via `startReverify()`); verdict panel + all badges turn grey; the
  changed row gets an amber **"Replaced 16 Aug"** tag (summary + card) and an amber note "This is the photo
  compared on 14 Aug ..."; section label becomes "PHOTOS COMPARED ON 14 AUG"; Reopen review is hidden.
  Triggers = reference photo replaced/deleted/added, new interview screenshots, or moved out of Joined (NOT
  joining-date / job changes). A fresh submit clears `staleInfo` (becomes the next version).
- **Worklist:** status name **"Needs reverifying"** everywhere; a stale completed row shows an amber
  "Needs reverifying" pill + a greyed "Matched on 14 Aug" pill (renamed from "Match on" 2026-10-01); the grey "Completed" pill was dropped from
  rows; the Completed stat sub-line shows "N needs reverifying" when any report is stale. Out-of-date
  candidates stay on the **Completed** tab (the old reverify -> In progress two-stage was removed).
- **Downloaded PDF** (`reportPrintDoc`, browser print-to-PDF, A4 B&W): header (RippleHire / tagline / report
  id `RHS-<rhid>-<MMDD>` / Version N), candidate, bordered Result box, Comparisons table (ref+joining
  thumbnails ~54x66, source/date/note, result badge), "Each photo was compared ..." line, Attestation (both
  statements + attested by), footer ("Confidential ... Downloaded by <user> on <now>" + Page x of y). No
  activity log. Out-of-date adds a black-bordered **OUT OF DATE** stamp, dashed Result box, "RESULT AS OF
  <date>", and the changed-row note "Replaced by the candidate on 16 Aug; new photo not checked".
- **Activity log:** the change event now reads "Application photo replaced · Candidate profile · by
  <actor>" (the old "external" tag became "Candidate profile").
- **Date bug fix:** all completed-report timestamps derive from the candidate's joining date (photo taken /
  run / attested at 09:41 on the joining day; submit time seeded per candidate). Fixes the earlier mismatch
  where joining/run/caption/activity showed different days. Seeded submit times: Ananya 14 Aug 14:35,
  Rohit 15 Aug 15:42, Sana 13 Aug 10:20.
- **Set-aside bug fix:** a set-aside row now shows one state only (Set aside badge + grey note), not a
  "Match" callout. Rohit's application-photo set-aside reason is seeded "old photo, low resolution".
- Out of scope (parked): email notification when a report goes out of date; similarity-score pills on the
  completed tab.

## Activity (audit) drawer + stale-photo reverify (seeded mock, 2026-09-21)

Front-end mock of the finalized report pieces (see DECISIONS 2026-09-21, stories IV-34 / IV-36).
There is no real audit backend or report versioning yet; this demonstrates the flows with seeded data.

- **Activity icon** (clock/history) sits at the **top-right of the candidate card** (moved there
  2026-09-23 for discoverability; was in the page header), class `.rh-actbtn`, shown whenever a
  candidate is open so it appears on in-progress and completed views; hover tooltip "Activity". Opens a
  right-slide drawer (`.rh-drawer`, `state.activityOpen`).
- **"Not a match" now behaves like "Match" (2026-09-23, per Pravin/Rohan review).** A Not a match is an
  accepted AI verdict: the row is **collapsed by default** (not the expanded action cards), and expands to
  show the reason (**"Not a match: <cause>"**, `notMatchBand`) + a **Change** link (`nomatchOverride`) that
  offers **Match / Can't confirm**. It **does not block Submit** (`rowUnresolved`/`reportSummary.unresolved`
  count only Needs-review rows now); it still drives the overall **mismatch** tier. Only **Needs review**
  rows stay expanded and require a decision. The submit-table "Decision" shows an un-overridden Not a match
  as "Not a match". (Supersedes the earlier "AI Not-a-match rows show all three verdicts" change.)
- **Upload buttons:** **Submit** (primary) sits next to the photo, **Change photo** to its right (swapped
  2026-09-23). Reason label wording: **"Not a match:"** (was "Why this may not match:").
- **Activity drawer** = read-only, day-grouped timeline built by `activityLog(s, c)`: it adapts to how far
  the check has got, verification enabled always, then joining-day photo uploaded / quality check /
  comparison run once those happen, a "Review in progress" line when rows exist but nothing is submitted,
  and "Report submitted" only once `s.decision` is set, plus the external photo change and any reverify.
  Each event has an actor + server timestamp and a typed marker (human / system / external / verify).
  Full-width on mobile; hidden in print.
- **Stale banner** (`.rh-stale`) renders at the top of `reportFeed` when `s.decision && c.staleInfo`
  (and not `c.reverifying`): names what changed / who / when + a **Reverify** button (`openReverify`).
- **Reverify** confirm dialog (`state.reverifyOpen`) -> `confirmReverify()` sets `c.reverifying=true`
  (keeps `c.staleInfo` so the change stays in Activity) and shows the blue "moved back to In progress"
  note (`.rh-reverifying`) + a toast. Versioning is conceptual only in the mock; no v-chip on the report
  (dropped by decision - versions live in Activity).
- **Seed:** `init()` marks the first completed **match** candidate (Ananya Rao) as out-of-date
  (`staleInfo = {what:'Application photo', date:'16 Aug 2026', by:'A. Rao'}`, after her 14 Aug submit).
- **Worklist two-stage (built 2026-09-21):** the stale/reverify state now shows on the main list too.
  - **Stage 1 (Out of date):** a stale completed candidate keeps its Completed row but gains an amber
    **Out of date** pill (`rowPills` appends it when `c.staleInfo && !c.reverifying`), plus an
    **"Out of date (N)"** sub-filter chip on the Completed tab (`inWhen` handles `w==='stale'`; SEG adds it).
  - **Stage 2 (Reverifying):** `c.reverifying` makes `isCompleted(c)` return false and `wlStatusRows('inprogress')`
    include the candidate, so a reverify moves the row off Completed onto In progress (counts update via the
    stat cards, which read `wlStatusRows`). The row shows **In progress + Reverifying** pills. Hiring round
    is never touched. Returns to Completed when the new version is submitted (not wired in the mock).

## Worklist aligned to the Agents page (2026-09-22)

The worklist (`worklistView()`) was restyled to use the same UI building blocks as the product's
**Agents setup** page, so it reads as the same product (content is ours; the pieces match). Kept at the
prototype's **compact sizing** (the DS 2.0 spec sizes looked too large). All existing behaviour preserved
(search, stat-card status filter, sub-filter, sort, Excel export, row kebab actions, infinite scroll).

- **One white content card** (`.wl-content`) wraps the whole worklist (was separate cards on the canvas).
- **Section header** (`.wl-sec`): "Candidates" title + info line + an **Export to Excel** button on the right
  (mirrors the Agents "Agents" title + description + Create).
- **Stat cards** (`.wl-stat`): number + colored status dot + label + sub-line (Pending "Awaiting a check" /
  In progress "Being reviewed" / Completed "Report submitted"); still the clickable status filter with the
  blue selected state.
- **Single unified filter bar** (`.wlf-bar`): search input, then divided segments for a **Timing/Outcome
  dropdown** and a **Sort dropdown**, then a trailing search icon, all in one bordered bar (was chips + a
  native select). The status dropdown is contextual: **Timing** (All/Today/Upcoming/Delayed) for open views,
  **Outcome** (All/Match/Not a match/Out of date) on Completed; its label shows the selected value + count
  (e.g. "Timing: All (6)").
- **Dropdown menus** (`.wlf-menu`, `fmenu()`): full-width rows, count in parentheses, grey-highlight
  selection (Agents style). Opened via `wlToggleMenu('flt-when' | 'flt-sort')` and closed by a fixed
  `.wlf-backdrop`; `setWlWhen`/`wlSetSort` also clear `wlMenu` on select.
- **List** (`.wl-list`): the candidate rows unchanged, wrapped in a bordered list container.
- Page header text left as "Verify identity / Joining-day identity check" (unchanged).

## v2 card-style UI (implemented in source; light mode)

The three screens (worklist → setup → report) were redesigned into a card-style system and
implemented directly in `verify-identity.html` (the source that builds `index.html`). Light
mode only for now — dark mode / the nav sun-moon toggle are deferred (the standalone R&D mocks
carry the dark theme). What changed:

- **Shared visual tokens** aligned to the mocks: page ground `#F7F8FA` (the RippleHire DS page
  background; was `#EEF1F5`, changed 2026-09-09 to match the DS — white cards stay defined by their
  border+shadow); every `.rh-card` at
  16px radius with the soft lifted shadow (`0 1px 2px … , 0 8px 22px …`) and `#E5E9F0` border;
  nav slimmed to 54px on `#0C1016`; the thinner 3px multi-stop rainbow bar.

- **Report** is a per-round **card feed** (`reportFeed` / `reportCard`): a candidate header
  card, a "Photo taken on joining day" card, an **All rounds / Needs review** toggle (`state.reportView`,
  `setReportView`, `_seg`) — styled as **underline tabs matching the worklist tabs** (2026-09-08): active =
  dark/bold `#2A2A2A` text + a 2px `#0076FB` underline on a full-width `#E5E7EB` divider, grey `#667085`
  inactive, grey count badges. (A first underline attempt with blue active text + short divider was
  reverted 2026-09-07; the dark-text / full-width-divider variant is the one that stuck, applied to both
  the worklist tabs and this toggle.) Then one card per round grouped by type. Matched / Couldn't-compare rounds
  are calm collapsible strips; Needs-review / Not-a-match are full cards. Thumbnails show only
  when a card is collapsed; a collapsed flagged card keeps its verdict in the header chip.
  Verdict actions sit side by side with semantic icons. The **Submit report** control is a bar
  **docked at the end of the report** (a normal card after the last round — it was a sticky
  floating bar, un-floated 2026-09-02 as distracting);
  once a report is submitted it becomes a normal "Report submitted" confirmation card instead.
  The bar shows the **count breakdown** ("N still need your review" while pending, the resolved
  tally once done) beside the button. The overall **verdict pill was removed from the bar**
  (2026-09-02, manager) — per-round status pills still convey Match/Needs review/etc, and the
  post-submit confirmation card shows the final status. The old standalone verdict banner card was
  also removed earlier.
  **Review gate — now HARD (changed 2026-09-08, manager).** While any flagged comparison is unresolved,
  the bar's **only** action is **"Review flagged (N)"** (`jumpToFlagged` — smooth-scrolls to the next one
  still needing a verdict). There is **no "Submit anyway"** — the recruiter must give every flagged
  comparison a verdict (Match / Not a match / **Can't confirm**) before the bar flips to **"Submit
  report"**. Rationale: "Can't confirm" already covers *"I genuinely can't tell,"* so leaving a comparison
  totally unreviewed only meant skipping the work — and it produced the contradictory "Incomplete inside
  Completed" status (now removed). Unfinished work simply stays **In progress** (don't submit). While
  anything is pending the verdict pill reads **"Not reviewed"** (amber) with a "N still need your review"
  line; the real verdict + breakdown appear once everything is resolved. (Reverses the earlier soft-gate
  decision — justified because it predated the "Can't confirm" action, which makes the soft gate
  redundant. The submit dialog keeps the "I've reviewed all the comparisons" checkbox; the note is now
  always optional.)
- **Review overrides + verdict rules — A-block (2026-09-15, manager backlog A1-A5).**
  - **A1 — override every row.** Flagged rows (needs review / not a match) still show the action cards
    inline. **Matched rows** now also carry a **Change** link (`matchOverride`/`toggleOverride`,
    `state.overrideOpen`) under "Why this is a match"; clicking it reveals **Match / Not a match**
    override cards (`overrideCard`). Once overridden, the row shows the recorded verdict + Change (reuses
    `clearRowVerdict`).
  - **A2 — Can't confirm is gated.** It appears only on flagged rows (`reasonCodes`); a confident Match
    row's override is Match / Not a match only, so the recruiter can't dodge the call.
  - **A3 — three can't-confirm reasons** (`IGNORE_REASONS`): "The source photo is blurry" ·
    "Appearance changed (age)" · "The document photo isn't clear" (was an 8-item list incl. Other).
  - **A4 — verdict rules** (already in `reportSummary`, re-verified): any single **Not a match**
    (`vouchNeg`/`openNoMatch`) → overall **Not verified**; a **Can't confirm** row is **excluded** and the
    verdict falls to the rest; Matches count in. No **Inconclusive** at submit except the parked
    all-can't-confirm edge (`Y===0`).
  - **A5 — submit confirmation table** (`submitReviewTable`/`aiVerdictLabel`/`reviewedVerdictLabel`/
    `minipill`): the Submit dialog now lists every comparison with **AI verdict vs Your review** before
    the "I've reviewed all comparisons" checkbox. Dialog width **680px** (widened from 560px on
    2026-09-21 for more room in the three-column table); clamps to the viewport on mobile. Names truncate.
- **Reference caption (2026-09-07, manager):** primary line **"Photo taken during {round}"** (e.g.
  "Photo taken during Round 2 — technical", from `r.label`; documents show "Identity document", the
  application photo shows its label) + the photo's own **date & time** (`r.date`, e.g. "02 Jun 2026,
  15:20"). Deliberately parallels the joining-day pane **"Photo taken on joining day · 15 Aug 2026,
  09:41"** — both start "Photo taken …". History: was "Interviewed by {name}" + a relative age ("74
  days earlier", `reportRelAge`); the manager swapped the age for date & time, then replaced
  "Interviewed by {name}" with the round context. The interviewer name is no longer shown here. Repeats
  the round-header label/date — accepted for pane symmetry.
- **"Photo taken on joining day"** replaced **"Photo taken today"** everywhere it labels the uploaded
  joining-day photo (2026-09-07, manager): the compare pane, the report header card, and the image alt.
- **Copy convention (2026-09-09, manager): no em dashes (—) anywhere in the build.** All product copy
  uses commas / colons / periods / parentheses instead; round labels read "Round 2: technical" (was
  "Round 2 — technical"); empty-value placeholders are "-". Code comments were hyphenated too so the
  shipped `index.html` contains zero em dashes. Keep new copy em-dash-free.
- **Copy:** "Face-match score" (was "Model similarity"); "Match line · 85/65%" (was "Photos/
  Documents match at N%"); "Why this needs a look:" / "Why this may not match:" (was "Likely
  cause…"); the action prompt is "Is this the same person?"; recorded verdicts read "Same
  person, confirmed by review" / "Marked not a match" / "Set aside — couldn't confirm …".
- **Setup:** the pre-run preview chip reads **"Not matched yet"**. The idle list header reads
  **"Total N photos on file"** (2026-09-09; was "Comparing against N photos on file" — that phrasing
  now stays only on the running header while the check is in flight; the future-joiner header is still
  just "N photos on file"). Each group header carries its own count: **"Application & interview photos
  (5)"** and **"Identity documents (3)"** (the "scored more leniently (older, lower-quality scans)"
  sub-label was dropped 2026-09-09). The same count-in-title convention is applied to the report feed's
  group headers.
- **Worklist: 3 status cards + a sub-filter segment group (2026-09-13, prototyped in a wireframe artifact,
  then ported).** The main list has **3 clickable status cards** — **Pending · In progress · Completed**
  (`state.wlView`, `setWlView`, `.wl-stats`); the Delayed card was **removed** (delayed is no longer a
  top-level view). Directly under them, one line: **search · a segment group · Sort** (`.wl-bar`, wraps on
  mobile). The **segment group** (`.wl-seg`, `state.wlWhen`, `setWlWhen`) is context-sensitive with live
  counts: for Pending/In progress it filters by **timing — All · Today · Upcoming · Delayed**; for Completed
  it filters by **outcome — All · Match · Not a match**. `inWhen(c,w,v)` is the predicate (today =
  `dayDiff===0`, upcoming = `isFuture`, delayed = `isOverdue`; match = `completedStatus!=='notmatch'`);
  `wlStatusRows(v)` gives a view's rows before the sub-filter (used for both counts and `wlList`). Rationale:
  Pending always mixed the delayed ones in, so Today/Upcoming isolate the non-delayed slices and Delayed
  isolates the overdue ones (an at-a-glance overall delayed total is intentionally not shown — parked). The
  **row status is two separate pills** (no dot, via `pill2`/`rowPills`): **Pending** (grey) + **Delayed**
  (amber) when overdue; **In progress** (blue) + Delayed; **Completed** (grey) + **Match** (green) / **Not a
  match** (red). Completed rows have **no kebab**. The global "anyone hired" search (`searchHits`/`onQuery`,
  `#rh-q`) lives in the bar with a typed-results dropdown. **Mobile (≤680px):** the 3 cards stay in a row,
  the segment group wraps to its own row and scrolls horizontally, and each list row drops its pills to a
  line under the name (`.wl-row`/`.wl-grow`/`.wl-pills`/`.wl-kebab` + a media block). Behavior rules noted
  for later logic work: **search clears the active filter**, and a **Today** candidate becomes **Delayed at
  end of the joining day**. The bullets that follow describe the older 2-tab / All-Today-Delayed model and are
  kept only as history.
- *(historical)* **Worklist:** **two tabs** — **To verify** (active: to-verify + in-review + upcoming) and
  **Completed** (verified / not verified / needs review), each with a count (`state.wlTab`,
  `isCompleted`, `setWlTab`, `tabBtn`). **Underline tabs** (2026-09-08, from a manager reference): active =
  **dark/bold text (`#2A2A2A`) + a 2px `#0076FB` underline** on a full-width `#E5E7EB` divider; inactive =
  grey `#667085`; grey count badges (`#EFF1F5`/`#667085`) both states. (An earlier underline attempt with
  *blue* active text + a short divider was reverted 2026-09-07; this cleaner dark-text / full-width-divider
  variant is the one that stuck.) **Every** row uses the **same template** (changed 2026-09-04, manager):
  candidate photo avatar (`candAvatar`, initials fallback), name, sub-line, status pill, kebab — and
  every row is clickable. **Upcoming (future-joiner) rows are no longer a separate "Coming up"
  section** — they sit inline in the To-verify list with the same photo thumbnail, a small blue
  **"Upcoming"** tag next to the name, their joining date in the sub-line ("RHID · Job · Joining
  16 Aug"), and the normal **To verify** status pill. They sort to the **bottom** under the default
  "Oldest first" sort (`isFuture` → future-last); on an explicit Newest/Name sort they intermix, but
  the "Upcoming" tag travels with the row so they stay identifiable. Overdue candidates fold to the
  **top** of the To-verify tab (red/amber "N days ago, 3 Aug") — no separate attention block.
- **Filters (simplified again 2026-09-05, manager).** The active **To verify** tab no longer has a
  status dropdown; it has a single light **button group — All / Today / Delayed** (`inDateRange` now
  returns All / Today=`dayDiff===0` / Delayed=`isOverdue`; `state.dateRange` holds the choice). It's
  styled lighter than the tabs (active = blue *tint* `#EAF2FE`/`#185FA5`, tabs = solid `#0076FB`) so it
  reads as a filter, not navigation. **Delayed** carries a count badge that matches its segment state
  (blue when the segment is active, neutral grey when not — was amber, changed 2026-09-07 as it clashed
  with the blue active segment; the amber "Delayed" treatment stays on the row pills). Rationale: on a tab
  that's already "everything to verify", a To-verify status filter barely narrows, and it overlapped
  with Overdue — so status filtering was dropped here in favour of triaging by *timing*. The
  **Completed** tab keeps its **status dropdown**, with two options (see the Completed-statuses note
  below). `wlList` is tab-aware (active → when-filter, completed → status filter); `setWlTab` resets both.
  A **Sort** dropdown stays on both tabs.
- **Completed-tab statuses — Reviewed · Match / Reviewed · Not a match / Inconclusive** (evolved
  2026-09-07 → 08). A **traffic light** of how the review concluded, set by `completedStatus(c)` from the
  submitted rows (`reportSummary`), falling back to seeded `wl.completed`:
  - **Reviewed · Match** (green, `#1a8a3a`/`#E7F4EC`) — every comparison confirmed the same person.
  - **Reviewed · Not a match** (red, `#B42318`/`#FDECEC`) — a confirmed *different person* (`tier==='mismatch'`).
    Takes precedence over inconclusive: one confirmed mismatch is the headline (a fraud flag).
  - **Inconclusive** (amber, `#8a6414`/`#FBF1DE`) — ≥1 comparison marked **"Can't confirm"** and no
    mismatch (`ignored > 0`).
  Precedence: **mismatch → inconclusive → match.** These are the pills **and** the completed-tab filter
  options (`scnt` / `wlList` filter by `completedStatus`; `wlStatus`/`isCompleted` unchanged — they still
  drive the active/completed split). **"Incomplete" was removed 2026-09-08** with the "Submit anyway" gate:
  submit is hard-gated on a verdict for every flagged comparison, so a completed candidate can't have an
  unreviewed one. History: started as a flat neutral "Reviewed" (manager wanted match/not-match hidden),
  then split back into Match / Not a match 2026-09-08 so a confirmed mismatch is visible at the list level.
- **Delayed status pill.** An overdue active row's pill reads **"To verify · Delayed"** or **"In progress
  · Delayed"** in amber (`#8a6414`/`#FBF1DE`) — "delayed" is a *modifier* on the existing status, not a
  new status value; on-time rows keep the plain grey/amber pill. Same word ("Delayed") as the filter,
  on purpose. This is a deliberate 4th overdue cue (sort-to-top + Delayed filter + red/amber date +
  pill) — the pill spells the word so overdue doesn't rely on colour alone (accessibility).
- Kebab: "Change joining date" + "Not joining" (overdue/upcoming) — **active tab only**; the Completed
  tab shows no kebab (2026-09-07, manager: changing a joining date makes no sense once a candidate is
  reviewed) and **drops the kebab slot entirely** (2026-09-08) so the pill sits flush at the card's right
  edge — no empty band. The active tab keeps a 30px spacer for rows without a kebab, so pills stay aligned.
  Mobile row sub-lines wrap
  (`.wl-sub`). Search hint reworded.
- **Upload / verification animation — AI-scan motif:** the joining-day photo gets a face-scan
  overlay (corner reticle, faint grid, vignette, sweeping laser line) and the loader is a
  radar-sweep (cyan conic sweep + pulsing core), shown during **both** the quality pre-flight and
  Run verification (row thumbnails get a matching cyan scan-sweep). The card heading is a stable
  **"Upload joining day photo"**; the transient status ("Checking your photo…" / "Running
  verification…", each with the radar) lives in the **right column beside the photo**, not in the
  heading — so no heading ever contradicts the status line. `prefers-reduced-motion` disables the
  sweeping motion.
- **Upload/setup card layout + flow (reworked 2026-09-05, manager):** once a photo is chosen the body
  is a **two-column row** — the photo preview on the **left** (stretches to the row height), and on the
  **right** the **file name** (top), the **two consent/attestation checkboxes** (vertically centred
  against the photo), and **Change photo / Submit** side by side pinned to the **bottom** (aligned with
  the photo's bottom edge). (The explanatory helper line under the buttons was removed 2026-09-07 —
  manager — leaving the buttons flush at the photo's bottom.) **Change photo** opens the file picker
  **directly** (`openPicker`, 2026-09-07) — it no longer clears the photo back to the upload step; the
  current photo stays until a new file is chosen (`handleFile` then swaps it and re-resets consent).
  The old top-right "Use a different photo" button is gone
  (its job is now the bottom **Change photo**), and the hint paragraph hides once a photo is chosen.
- **Consent-first ordering + quality as a hard gate (changed 2026-09-05, manager).** The order was
  flipped. **Before:** picking a photo *immediately* ran the quality check, then showed the consent
  boxes, then "Run verification" ran the comparison. **Now:** picking a photo just shows it (no
  processing yet) → the recruiter ticks both consent boxes → **Submit** (`submitPhoto()`, disabled
  until both are ticked) runs the **quality check first** → if it **passes**, the face comparison
  **runs automatically** (no second click); if it **fails**, the card shows a **red blocking error**
  ("The photo isn't clear enough to run the checks. Please upload a new photo." — kept generic, no
  per-reason detail, 2026-09-05) and Submit stays disabled until the recruiter picks a different photo
  via **Change photo**. This makes
  quality a **hard gate** (it used to be a soft warning you could run past) and ensures **no image
  processing happens before consent is given**. A quality-service *error* (couldn't check) is treated
  as a pass so it can't trap the recruiter. While the quality check or the comparison is running, the
  right column shows a **two-step staged-progress loader** (2026-09-09, from a manager reference):
  **1. Checking photo quality** then **2. Comparing against photos on file**, each with its own count
  sub-line ("5 interview photos, 3 identity documents"). The two steps map 1:1 to the two real calls —
  step 1 is `/api/quality` (active while `qualityChecking`), step 2 is `/api/compare` (active while
  `running`); step 1 flips to a green check with "Sharp, front facing, face fills the frame" once the
  comparison starts. A live caption tracks the active phase ("Reading the uploaded photo" → "Matching
  against photos on file") with an animated ellipsis. The photo carries a phase-specific overlay — the
  bracket/scan-line (`scanOverlay`) during quality, a face-landmark **mesh** (`faceMesh`: 11 dots + 16
  connecting lines) during compare. Helpers: `procStep(state,title,sub)` for a step row; step states are
  derived from `qualityChecking`/`running`. If quality **fails**, the loader is replaced by the red
  blocking error (stops at step 1). The photos-on-file list **stays visible while busy, dimmed and inert**
  (2026-09-22, Option A): the loader card is the focus, and below it the on-file list keeps its place at
  ~0.6 opacity with `pointer-events:none`, so context does not disappear and the layout does not collapse.
  Its header reads "Comparing against N photos on file..." during compare (radar) or "Total N photos on
  file" during the quality step; each row shows the shimmer badge. (Earlier this list was fully suppressed
  while busy.) The old radar status line
  "Checking photo…" / "Running verification…" was retired.) The buttons stay hidden during processing;
  on mobile the row wraps (checkboxes/buttons drop below the photo).
- **Completed candidates open straight to their finished report, not the upload flow (2026-09-09).**
  Clicking a Completed row must show the **read-only submitted report**, never the "Upload joining day
  photo" card. Routing already works via `pick()` → `openHistory` when a stored check exists; the gap was
  that the completed **seeds** (Ananya, Rohit, Sana) only carried a worklist status with no stored report,
  so they fell through to `select()` (the upload flow). Fixed by `synthCompletedEntry(c)` — at init we
  reconstruct a consistent submitted report (rows + `decision`) for every seed with `wl.completed` and push
  it into `state.history`, so `pick()` routes it through `openHistory` (done + `viewingHistory`, so no
  reshoot / resubmit). The synthesized rows derive to the same worklist pill the seed intended: **match** →
  all rows match (pill Match, chip Verified); **notmatch** → rows scored low + `review:'notmatch'` (pill Not
  a match, chip Not verified); **inconclusive** → one comparable row set aside `review:'ignore'` with the
  rest matching (pill Inconclusive, chip Verified with "1 set aside" — the same conservative pill/banner
  split a real inconclusive submission produces). The joining-day photo uses the candidate's own on-file
  face as a stand-in. To-verify candidates are unaffected — they still open the upload flow.
- **Future joiners can be opened, but the joining-day upload is blocked (added 2026-09-04, manager).**
  Clicking an upcoming candidate opens their profile like anyone else — header (email / phone / joining
  date) and the on-file **application / interview / document photos** are all visible. But because the
  joining day hasn't happened, the **upload/Run card is replaced by a calm blue notice** ("Joining day
  hasn't arrived yet — <name> joins on <date>. You can take the joining-day photo and run the identity
  check once they've reported to join. Until then, their … photos are below for reference.") — gated on
  `isFuture(c)`, so there is no way to upload or run a comparison for a not-yet-joined candidate. The
  on-file list header also drops "Comparing against" for future joiners (just "N photos on file"),
  since no comparison is happening.
- **No-photos profiles stay clickable, with a clear empty state (2026-09-04, Rohan).** A candidate with
  **zero photos on file** (common for a future joiner whose application/interview photos aren't in yet)
  is still openable — we deliberately did **not** make those rows non-clickable. Opening the profile
  shows the header details plus a plain **"No photos on file for this profile"** note, worded by state:
  for a future joiner it also names the joining date and says a check can run once photos are on file
  and they've joined; otherwise it explains there's nothing to compare a joining-day photo against yet.
- **Scroll-on-complete:** when the verification run finishes, the page eases (a
  `requestAnimationFrame` tween, `smoothScrollToEl`) up to the top of the report (`#rpt-top`,
  the "Photo taken today" card) after a ~240ms beat, so it doesn't snap you mid-report onto a
  flagged round — you glide to the top and read down. (Native `behavior:'smooth'` is unreliable in
  some webviews, hence the manual tween.)
- The `~52`-assertion harness (`verify_report.js`) still passes — all logic functions are
  unchanged; only render/markup/copy moved.
- **Revert baseline:** `D:\Codebase\identity-verify-rnd\snapshot-2026-08-31\v1-original-ui\`
  holds the pre-v2 source ("v1"). Standalone R&D mocks + this whole design system live in
  `…\v2-card-ui\` with a README.

## Mobile (≤560px)

The v2 report adapts on narrow screens: the flagged-round **action buttons** stack one-per-row
(`.rpt-acts`); the **floating Submit bar** stacks (verdict pill + breakdown on top, full-width
Submit below, `.rpt-subbar`); the **two compare photos** stack full-width at a 1/1 crop for face
scrutiny (`.rpt-panes` / `.rpt-pane`). Candidate cards render "—" for missing Email/Phone. Worklist
role text truncates with "…" in tight rows (accepted).

## Accessibility (WCAG 2.1 AA — partial, 2026-09-03)

A focused a11y pass has been done; **not fully AA yet** — known gaps listed at the end.
- **Keyboard:** clickable `role="button"` divs (candidate rows) are activated by Enter/Space via a
  global `keydown` listener in `init()`. Native buttons/selects/inputs work as usual.
- **Focus:** global `:focus-visible` outline (2px `#0076FB`) on all interactive elements.
- **Contrast (text):** muted greys are AA-passing — `#667085` (was `#8A94A4`, now 4.97:1) and
  `#6E6E6E` (was `#9a9a9a`, 5.10:1). Status uses dot **+** label (not colour alone).
- **Motion:** `prefers-reduced-motion` disables all CSS animation/transition and makes the
  completion-scroll jump instead of animate.
- **ARIA:** the segmented controls (worklist tabs, report All/Needs-review) use the toggle-button
  pattern — `aria-pressed` + a `role="group"` label. Icon-only buttons have `aria-label`;
  `<html lang="en">` is set.
- **KNOWN GAPS (not yet addressed):** brand blue `#0076FB` white-on-blue button + blue-as-text are
  ~4.21:1 (kept per brand decision); non-text/border contrast (1.4.11) — some `#C6C6C6`/`#A5A5A5`
  borders < 3:1; no full ARIA tab pattern (arrow-key nav); most section titles are styled `<div>`s
  rather than real headings.

## Hidden behind feature flags (in `index.html`)

These are built and working but intentionally hidden for now. To bring one back, flip its
flag to `true` in `index.html` (search for the flag name) and redeploy.

| Flag | Default | What it controls |
|------|---------|------------------|
| `SHOW_STAGE_BADGE` | `false` | The candidate "stage" pill (e.g. "Onboarding") on the candidate card. |
| `SHOW_REPORT_ACTIONS` | `false` | The **Download PDF** and **Share report** buttons in the report header. |

Notes on those:
- **Download PDF** (`downloadPdf`) is currently a stub — it just shows a toast. A real PDF
  export still needs to be built before this is switched on.
- **Share report** (`openShare` + the share dialog) is fully functional (in-page only, no
  backend) and can be switched on any time.

## Per-photo state — pills, not percentages

- Each photo row shows **one badge**, not a number: **Match / Needs review / Not a match /
  Couldn't compare**. As of 2026-09-02 the raw **% is not shown anywhere** in the report (the
  "Face-match score" bar / match-line was removed from the expanded card, and the "N% · matches"
  from the compact rows, on the manager's call) — the badge carries the state; the recruiter judges
  from the two photos + the "Why this needs a look" cause. The score still exists in the data
  (`r.score`) for tuning/disputes, just not surfaced.
- **Source-aware thresholds** (in `photoBar()` / `reviewFloor()`):
  - Photos (application/interview): Match **≥85**, Needs review **50–84**, Not a match **<50**.
  - Identity documents: Match **≥65**, Needs review **40–64**, Not a match **<40** (older,
    lower-resolution, so a lower bar).
- **"Couldn't compare"** is a distinct fourth state (no face detected, glare, unreadable scan).
  It is **grey, never red** — a bad scan must not look like a genuine mismatch — and it is
  **excluded from the denominator** (`reportSummary` counts it separately: "N documents couldn't
  be read"). It never gates anything. The row prints the reason ("No face detected in this
  document"). See `photoState()`.

## Overall verdict banner — reports state, never a fresh verdict

`reportSummary()` drives the banner. Its job is to **report the current state, not invent a new
verdict**, and to keep **model-matched vs human-vouched legible forever** (never collapse them
into one number). Tiers:

- **Match** (green) — every comparable photo matched *by the model*, nothing flagged. Unread
  documents don't stop this; the banner just footnotes "· N document couldn't be read".
- **Needs review** (amber) — open review rows, or anything a human marked **Can't tell**.
- **Possible mismatch** (red) — any **Not a match** still open, or anything a human marked
  **Different person**. Suggests *Can't confirm*.
- **Reviewed by A. Sharma** (neutral grey, **not green**) — every flagged row was resolved
  positively by a human ("N matched · M confirmed by your review"). Deliberately **not green**:
  green would launder human judgment into a machine match, so someone reading the report next
  month can still tell which rows the model matched and which a person vouched for.
- **Couldn't run the check** (neutral) — nothing comparable (no photos, or all unreadable). Not
  a pass, not a fail; never red — the candidate did nothing wrong, our intake did.

The banner **reacts** as the recruiter records reasons (amber/red → neutral once resolved), but
never flips to a clean "Match" off human vouching.

## Report row layout

- No column headers at all (the old **Captured** / **Similarity** labels are gone). Each row is:
  thumbnail (~10% larger than before), then **name with the captured date/time directly under
  it**, then the single state badge, then a chevron.
- The **interviewer's name is not on the row** — it moved into the expanded panel (see below),
  because on a fail the person who ran that round is who you'd call, and that belongs next to the
  comparison, not cluttering the list.

## Per-photo review — the expanded row (redesigned 2026-08-28)

- **Flagged rows are open by default.** Unresolved **Needs review** / **Not a match** rows expand
  automatically (the accordion allows multiple open at once, `effectiveOpen()` / `openRows`), so the
  work needing the recruiter's judgment is front and centre. **Match** rows stay collapsed but
  **expand to show why** (see below). Recording a verdict (Match / Not a match / Can't confirm)
  **leaves the row open** (showing the recorded action + audit) — no abrupt auto-collapse; the
  recruiter collapses it by clicking the row. (Changed 2026-08-28 — auto-collapse-on-resolve felt
  jarring.)
- **Every state carries a reason, not just the flagged ones (added 2026-09-04, manager).** A
  **Match** row, when expanded, ends with a **green "Why this is a match:"** note (`reasonNote('match',…)`
  + `matchReason()`) explaining the match — e.g. "the eyes, nose and jaw all line up with today's photo,
  with nothing that looks off." (Kept inside/on-expand — briefly made always-visible on 2026-09-04, then
  reverted the same day: Rohan preferred it to stay inside the expanded card as it was.) A
  **Couldn't-compare** row shows an **always-visible neutral "Why we couldn't compare:"** note
  (`reasonNote('cant',…)` + `cantReason()`) — e.g. "No face detected in this document. The scan is
  probably too dark, blurry or cropped to pick out a face…" — instead of burying the reason as grey text
  on the date line.
  Both are **seeded for the demo** (`matchReason` by score band; `cantReason` from `r.err`); the
  **live versions come from the model**, same pattern as the flagged-row `causeText()`.

Each expanded row (`reasonCodes()` + the expanded panel in `render()`) shows:

- **Two photos side by side, captions overlaid on each** (bottom, over a dark scrim): **reference
  on the left**, **"Photo taken today" on the right** (deliberately swapped). The reference caption
  carries a **relative age** ("02 Jun 2026 · 74 days earlier", `reportRelAge()` vs the demo today).
- A **model-similarity bar** (`similarityBar()`): the score filled in, coloured by state
  (green/amber/red), with the **match threshold marked** — "Photos match at 85%" / "Documents match
  at 65%".
- A full-sentence **likely-cause callout**, labelled **"Likely cause for review:"** or
  **"Likely cause for not match:"** by state. The sentence is seeded per flagged photo (`cause`
  field), falling back to the short `aiReason()`; the live version comes from the model.
- **"Interviewed by &lt;name&gt;"** as context (an "Ask … to confirm" button was prototyped here
  and removed).
- **Three action cards** under "IS THIS THE SAME PERSON?": **Match** (Same person) / **Not a match**
  (Different person) / **Can't confirm** (Set aside, leave out of the score). All three show on every
  flagged row, including AI "Not a match" rows (changed 2026-09-18: previously an AI no-match row
  hid the redundant "Not a match" card, which meant a recruiter looking at a flagged no-match could
  only pick Match or Can't confirm and could never actively *confirm* the mismatch; now they can
  agree it is Not a match, which sets the verdict to `mismatch` and unlocks Submit). No "reason
  required" label.
- **Can't confirm** is deliberately dual-purpose (settled 2026-09-03, manager): it covers **both**
  "the recruiter genuinely can't call it match or no-match and wants to keep it out of the score"
  **and** "the reference photo itself is unusable". Either way the photo is **set aside** — the same
  `excluded` outcome as the old Ignore. It is NOT a "hold the verdict open" state (that option was
  considered and rejected — see DECISIONS): the recruiter can still submit, and the report is
  computed over the remaining photos.
- **Match** applies immediately (toggle). **Not a match** and **Can't confirm** open a **reason
  popup** (`openReasonModal` → `confirmReason`, titled *"Why set this photo aside?"* for Can't
  confirm): pick a reason (Not-a-match: *Clearly a different person / Facial features don't match /
  Other*; Can't confirm: the `IGNORE_REASONS` list — now led by ***Can't tell — too close to call***,
  then the unusable-reference reasons — **plus Other**) + a note. Confirm needs a reason, Cancel
  leaves the row unresolved. **Picking "Other" makes the note mandatory** — Confirm is blocked with
  an inline error until it's filled (otherwise the note is optional).
- **"Can't confirm" = set that whole comparison aside from the verdict.** Setting the Round 2 photo
  aside drops Round 2 out of the calculation; the identity confirmation is computed over the
  remaining rounds only. The row stays visible with a **"Set aside"** badge + reason (audit), the
  banner notes "N set aside", and the denominator drops (5 of 7 → 5 of 6). If every row is set aside →
  "Couldn't run the check".
- Actions are **non-binding on the verdict**; they change the row to a single combined badge
  (*Reviewed · same person* green / *Reviewed · different person* red / *Set aside* grey).
- Once reviewed, the three action cards collapse into a **clean one-line record** (changed
  2026-08-28) — a coloured dot + *"Same person, confirmed by review · time"* (or *"Not a match,
  &lt;reason&gt; · time"* / *"Ignored · &lt;reason&gt; · time"*, note beneath) + a **Change** link
  that re-shows the cards. The AI's original finding stays visible just above in the **likely-cause
  callout**, so the model-vs-human context isn't lost even though the line is clean. The full record
  (AI tag + scores + human action + reason + note + who/when) is still kept in the row data for the
  audit trail. **Structured reasons, not free text** — searchable, defensible, tuning data for v2.

## The end of the report — Submit (recruiter does not confirm/deny identity) — changed 2026-08-28

- **The recruiter does not personally confirm or deny the candidate's identity.** The *system*
  carries the verdict (the Verified / Needs review / Not verified banner); the recruiter's real
  input is the **per-row review** (Same person / Not a match / Ignore, each with a reason), and at
  the end they **Submit the report**. Earlier this was a Confirm identity / Can't-confirm decision;
  that was pulled back to a plain **Submit** on the user's call — the recruiter shouldn't be the one
  declaring an identity confirmed or denied.
- **Still legally sound.** The concern behind the old Confirm/Can't-confirm was GDPR Art 22 /
  SCHUFA (a human who merely rubber-stamps an automated output is still "solely automated"). Here
  the human genuinely shapes the outcome via the per-row review, so it isn't a rubber stamp — and
  submitting **never auto-executes an adverse action**; the hire/no-hire call stays downstream.
- **Submit takes a confirmation.** Clicking **Submit report** opens a popup requiring a **mandatory
  checkbox — "I've reviewed all the comparisons for this candidate before submitting"** — plus an
  optional note (**required if any comparison is still unreviewed**, and the popup says how many).
  Submit is disabled until the checkbox is ticked. The record reads *"Report submitted by A. Sharma
  · time"* with the system status chip and, if any, "N unreviewed". Reopen re-opens it.
- No "fraud"/"reject" language anywhere; the escalation is carried by the **status itself** (a
  submitted "Not verified" / "Needs review" report *is* the flag; a real routing/queue is future).
- **Layout is evidence → verdict → submit** (scored rows, then the banner, then Submit).
- The "by A. Sharma" name and timestamps are **hard-coded placeholders**.

## Landing screen — tabbed worklist (SUPERSEDED — see the "Landing worklist rebuild" section)

> This describes the original tabbed landing, which was **replaced** by the single-list worklist
> (§ "D. Landing worklist rebuild"). Kept for history only.

- Two tabs: **Joining today** (default) and **Checks you ran today**.
- **Joining today** is a worklist: candidates split into **To verify** and **Done** (sentence-
  case group headers). A candidate is only **Done once a recruiter has decided** (Confirmed /
  Can't confirm). Running the check alone does **not** move them off the list. Row badge by state:
  **To verify** (never run) → **Decision pending** (run, but no decision yet — stays in
  the To-verify group) → **Confirmed / Can't confirm** (decided → Done).
- The whole row is clickable, no separate "Verify" button: a never-run row starts a fresh
  check; a row that's already been run reopens its report (to decide or review).
- **Checks you ran today** = "Your checks today" (your run history). (A "Shared with you"
  section was prototyped and removed — bring it back only with a real backend.)
- **Badge is consistent across both tabs** (`entryBadge`): a run-but-undecided check shows
  **Decision pending** in *both* the worklist and the checks list; a decided one shows
  **Confirmed / Can't confirm** in both. The raw verdict (Match/Review/No match) lives in the
  report, not in the list badges.
- **Tab style** is the **segmented control** (the beige pill with a white active tab), kept on
  purpose — an underline-tab variant was tried and reverted. Don't "fix" it back to underline.
- Kept small for the demo; at real-company volume this is where you'd add filtering / paging.

## What is mocked / in-session only (needs a backend)

Nothing here persists to a server — it lives in the browser session and resets on reload:

- **Decisions** (Confirm/Can't confirm), reason codes, and their audit trail — stored in-session
  on the check record.
- **Per-photo scores** — seeded, not from a live model (see the scoring-engine note above).
- **"Can't confirm" flag destination** — no real escalation owner is notified yet.
- **Share report** — in-page only (no real recipients/notifications). Currently hidden behind
  `SHOW_REPORT_ACTIONS`. (The earlier "Shared with you" mock list was removed.)
- **Run history** ("Checks you ran today") — resets on reload.

## Copy / microcopy

- The UI copy went through a light "humanize" pass — plainer, more direct, active voice.
  Notable wording: the search intro ("Compare the person who showed up today…"), the empty /
  no-round notes say what to do ("Ask your RippleHire admin to add one"), the decision hint
  ("Suggested: Confirm / Can't confirm", "Your call"), and the report footer.
- The **consent + attestation lines** are kept precise on purpose — consent copy favours clarity
  over brevity. Current wording (reworded 2026-09-03): "I have obtained consent from the candidate
  to use this photo for identity verification." and "This photo was taken on the joining date, of the
  person who reported to join."
- **Editing copy — watch the quotes.** Most strings are built as single-quoted JavaScript, so
  any apostrophe inside copy must be escaped: write `candidate\'s`, not `candidate's`. An
  unescaped apostrophe breaks the whole script (blank page). After changing copy, sanity-check
  by loading the page or running the render smoke-test in the scratchpad.

## Sample identity documents

- The Aadhaar / PAN / driving-licence entries are **composited SAMPLE mock cards**, not real
  documents. Each carries a "SAMPLE · FOR DEMO ONLY" watermark and the candidate's own face
  in the photo box (so the face match still works for the demo).
- In the real product these would come from the candidate-portal document uploads, and the
  face would be detected/cropped from the actual document image.

## Scoring engine — now AWS Rekognition (switched 2026-09-09, manager)

- **Why we moved off Gemini.** `gemini-2.5-flash` is not a face-recognition model — with live scoring
  on it returned a near-constant score per image *type* (~92 interviews, ~96 documents) regardless of
  the actual faces: a confabulated number, not a measurement. So the demo ran on **seeded scores**.
- **Now: AWS Rekognition, single provider (2026-09-09).** Both serverless functions call Rekognition:
  - `api/compare.js` → **`CompareFaces`** — real per-pair similarity (0–100). similarity ≥ **80** ⇒
    same person; a face that doesn't match ⇒ low score (different person); **no face in the reference**
    ⇒ HTTP 422 ⇒ the browser proxy throws ⇒ the report renders **"Couldn't compare"**.
  - `api/quality.js` → **`DetectFaces`** (ALL attrs) — the quality gate: `no_face` / `multiple_faces` /
    `face_obscured` / `blurry` (sharpness/brightness) / `not_facing` (pose) / `ok`.
  - Gemini fully unplugged (old code in git history); one provider, no fallback (see DECISIONS for why).
- **Credentials:** IAM user with `rekognition:CompareFaces` + `DetectFaces`; keys in the Vercel env vars
  **`AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_REGION`** (`ap-south-1`) — server-side only,
  never in the repo or browser. `package.json` pulls in `@aws-sdk/client-rekognition`.
- **`USE_LIVE_SCORING = true`** now (was `false`). Real Rekognition scores replace the old seeded
  outcomes for any comparison that is *run*. Local preview can't reach AWS (creds are server-side), so
  it stays effectively mock; **real testing happens on the deployed Vercel URL**.
- **Test candidates / scenarios (2026-09-09):** Rahul (`c1`, 8 photos) and Arjun (`c2`, 6) keep their
  real sets; every seed now has **3 on-file photos** (their one face reused, so a same-person upload
  matches). Designed scenarios: **fraud / poor-quality are tested live** by uploading a different person
  or a bad/object photo; **"Couldn't compare" is pre-wired** — **Vikram (`s1`)** carries a **faceless
  document** reference (`FACELESS_DOC`, a generated no-face PNG) so one comparison always returns no-face.

## Demo tips

- Deep links: `/?candidateId=RH48213` (Rahul), `/?candidateId=RH47980` (Arjun).
- Scores are **seeded** (see the scoring-engine note): **Rahul (`RH48213`)** shows all four
  states in one report — a **Needs review** (Round 2), a **Not a match** (driving licence), and
  an unreadable **PAN** ("Couldn't compare"). **Arjun (`RH47980`)** is a clean all-**Match**.
- Open the **Needs review** / **Not a match** rows to compare side by side and record a reason
  code — watch the banner move from red to neutral (never to green) as you resolve them.
- Full loop to demo: **Joining today** → open a candidate → upload a photo → run → resolve the
  flagged rows → **Confirm** or **Can't confirm** → go back; the candidate moves to **Done** with
  the decision badge, and also appears under **Checks you ran today**.

---

# Design decisions in progress — DISCUSSED, NOT YET BUILT

Everything above describes what is actually in the code. Everything **below** is design
discussion that has **not been built** — do not read it as current behaviour. Status per item:
**[agreed]** settled in discussion · **[rec]** my recommendation, awaiting sign-off · **[open]**
undecided.

## A. Overall verdict — vocabulary and logic

- **[BUILT 2026-08-27]** The banner tiers are now **Verified / Needs review / Not verified** —
  reads as the status of the *check*, not a judgment of the *person* (same reason we dropped
  "reject"). Note: a human-vouched result still shows **Verified** but in **neutral grey, not
  green** (green is reserved for a pure model match) — so model-matched vs human-vouched stays
  legible. "Couldn't run the check" (nothing comparable) is a separate neutral state.
- **[agreed]** The overall status is **computed by the system** from the resolved per-row states —
  the recruiter never types the verdict. Not a single **%** (vague, blends heterogeneous
  references and unreliable scores).
- **[rec]** Status turns on **confident contradiction, not the count.** A single *high-confidence*
  "not a match" holds the status at **Needs review** until a human resolves that row; a
  *low-confidence* dissenter (old/poor reference) folds into **Verified**. **No unanimity
  requirement** — multi-reference verification fuses evidence (NIST FRVT); requiring every
  reference to agree would false-reject legitimate hires, and error rates skew by demographic.
  (This is already how `reportSummary()` behaves; the change is mainly the tier names.)

## B. Legal / compliance posture (India + EU)

- **[agreed]** The tool **must never auto-reject** a candidate. It outputs *status + "reviewed by
  [name]"*; the hire/no-hire decision is a separate, human, downstream call.
- **[agreed]** The recruiter **must keep genuine override authority.** GDPR Art 22 + the CJEU
  *SCHUFA* ruling: a human who merely records/forwards the system's output is a rubber stamp, and
  the decision still counts as "solely automated" — unlawful for decisions with significant
  effect. So "the recruiter just submits" is only safe *because* they can override per row.
- **[agreed]** Stay **verification-only** (1:1 "is this the same person"), never database search
  / identification — this keeps the EU AI Act's **verification-purpose exemption** from the
  high-risk track (high-risk obligations took full effect Aug 2026).
- **[rec]** Add a **retention schedule** for the joining-day photo and keep purpose limited to
  this check (India DPDP Act 2023: biometric = sensitive personal data; consent + notice +
  purpose limitation + retention). Consent line already exists.
- **Not legal advice** — run the final decision flow past counsel before shipping anything that
  can affect employment. Key sources: GDPR Art 22 / SCHUFA; EU AI Act Annex III verification
  exemption; NIST FRVT demographic report (IR 8429); India DPDP Act 2023.

## C. AI quality gate + per-row review (report surface) — BUILT 2026-08-27 (five questions locked)

All five locked; seeded quality flags approved for the prototype.

- **Confidence gates the score** (`photoState`): a poor-quality photo (`quality:'poor'`) is
  **Needs review** whatever the number says; high confidence + high similarity → **Match**; high
  confidence + low similarity → **Not a match**; no usable face → **Couldn't compare**. A number
  you can't trust never reads as a match or a mismatch.
- The **AI reason is surfaced** (`aiReason`): shown under the row for Needs-review ("Not facing
  the camera", "Borderline similarity") and inside the expanded panel ("AI flagged this: …").
- **Headgear → facial-occlusion rule.** The AI must **never** classify "religious vs
  non-religious" headwear (technically unreliable, discrimination/DPDP risk). Flag only when the
  **face itself is occluded**. (Enforced at the seeding/spec level — reasons are occlusion-based,
  never garment-type.)
- **No-photo / no-face is NOT "Not a match"** — stays **Couldn't compare** (a data problem, not an
  accusation). "Not a match" means only: confidently a different person.
- **Recruiter actions replaced the four reason codes** from `261c9e9`: on **Needs review** →
  `Same person` / `Not a match` / `Ignore this photo (+reason)`; on **Not a match** →
  `Same person` / `Ignore this photo (+reason)`. "Can't tell" dropped. Mapping: Same person =
  positive vouch, Not a match = negative, **Ignore = excluded from the denominator** (like
  Couldn't-compare; noted in the banner sub as "N ignored"). Ignore reasons: not this candidate /
  too blurry-dark-lowres / face not visible / too old / document unreadable / duplicate.
- **Audit stores both layers** per row: AI tag + reason + score, and the recruiter's action +
  reason + note + who + when. The expanded panel shows a clean one-line record (dot + *"Same
  person, confirmed by review · time"* etc.) with the AI's finding still in the likely-cause callout
  above; the full both-layers record is retained in the row data.
- **Per-evidence quality is seeded** (`quality`/`qreason` per on-file photo, like the scores under
  `USE_LIVE_SCORING`) so the states/reasons are demonstrable.
- **Source-photo pre-flight (#4) is LIVE, via Rekognition `DetectFaces`** (`USE_LIVE_QUALITY = true`;
  moved off Gemini 2026-09-09). When the recruiter adds the joining-day photo, `geminiQuality()` (name
  kept; → `api/quality.js`, same key-safe proxy) returns `{usable, reason, message}` from Rekognition's
  face attributes — sharpness/brightness (blurry/dark), pose (not_facing), `FaceOccluded` (face_obscured),
  face count (no_face / multiple_faces). Thresholds are tunable at the top of `api/quality.js`. Quality
  runs **on Submit, after consent** (not
  on photo-select — changed 2026-09-05), and is a **hard gate**: a **fail blocks** with a red error and
  the recruiter must pick a different photo; a **pass auto-runs** the comparison. A call failure falls
  back to usable so it can't trap the recruiter. Flip `USE_LIVE_QUALITY` off to mock it (assumed-pass →
  Submit goes straight to the comparison). See the "Consent-first ordering + quality as a hard gate"
  note in section B for the full flow.
- **Consent is taken before any processing.** The consent + attestation checkboxes sit on the
  photo-chosen screen and **Submit is disabled until both are ticked**; only then does Submit run the
  quality check, so no image processing happens before consent. While the check (or the comparison)
  runs, the right column shows the radar status and the buttons are hidden.
- **Provenance attestation checkbox** (a second checkbox, distinct from the consent one) gates Submit:
  *"This photo was taken on the joining date, of the person who reported to join."* Together with the
  consent checkbox this is a **hard gate** (Submit stays disabled until both are ticked) — a deliberate
  statement of authenticity. Stored on the check record and shown in the report header ("Attested as a
  joining-day photo…") for audit.

## D. Landing worklist rebuild (driver: stale joining-date → unverified joiner) — BUILT 2026-08-27

Driver: a candidate's joining date changes, nobody updates the system, and on the real day the row
doesn't surface anywhere → the person joins **unverified**. The worklist must make an overdue,
unverified person impossible to lose. All items **[agreed]** unless marked otherwise.

- Kill the tabs → **one list**. Five row states (updated 2026-08-28 with the Submit model):
  **To verify** / **In progress** (amber, check run but not submitted) / **Verified** (green) /
  **Needs review** (amber) / **Not verified** (red) — the last three come from the submitted
  report's system status. Pills are all
  **filled** — colour carries the meaning, no outlined/filled mix.
- Status is a **dropdown** (not chips), sitting inline with the date-range and sort dropdowns — a
  tidier, consistent control row. The per-status **counts are kept inside each option** ("Needs
  attention (8)", "To verify (21)"). This is a deliberate UX trade: chips showed every count at a
  glance, the dropdown hides them behind one click; the tidier look was chosen over the
  always-visible dashboard (2026-08-27, with the trade acknowledged).
- **No Mine-only toggle** — removed 2026-08-27. There's no ownership concept yet, so the list shows
  **all** candidates; a per-recruiter scope only becomes meaningful once row assignment exists.
- **Counts follow the active date range** — EXCEPT **Needs attention, which
  ignores the date filter entirely** (that is its safety property; it must never be filtered away).
  Because the attention count can then exceed what's visible in the range, the block header says so:
  *"Includes N outside your selected dates."*
- The main list **groups by date within the range** (a "Joining today" group, then a dimmed
  "Coming up") — so "Joining today" is a group header, not the whole list.
- Pinned **"Needs your attention"** block for overdue checks (joining date passed and check
  unfinished — both *no check run* and *run-but-undecided*): **never paginates, ignores the date
  filter, persists until verified or dismissed, always sorted oldest-first (NOT wired to the sort
  dropdown), hidden whenever a single status OR the Needs-attention chip is selected** (rows would
  otherwise show twice). Age line amber, **red past ~7 days**.
- **Dismissal is demoted** (a **vertical kebab `⋮`** on the row, not a full-weight button — the
  row's primary action is opening the check, with a chevron). The kebab menu has two items, each
  opening a **popup**: **Not joining** → a comment dialog (optional note) → dismisses the row;
  **Joining date changed** → the same date-picker dialog as the list kebab (new date + optional
  comment), which updates the joining date (moving them out of attention when the new date isn't
  overdue). An outside-click closes the menu. The bulk **Dismiss all** was **removed** (2026-08-27)
  — dismissal is per-row and attributed, never a one-tap way to empty the safety block.
- Main list flat; header + work summary phrased as remaining work ("6 to verify, 1 in review"),
  never "0 done". Rows show **just name + RHID · role** (the old submission/status sub-line was
  removed 2026-08-28 — the status pill on the right already carries it). **Future joiners** are
  inert (dimmed name, no status pill, no chevron, neutral "Joining Mon 18 Aug").
- Rows carry a **kebab `⋮`** with **"Change joining date"** (opens a date-picker dialog with a new
  date + optional comment; e.g. a candidate calls to reschedule) — shown on **To verify / Not
  verified / Coming-up** rows, where a date change is most likely. Distinct from the attention-block
  kebab (menu keys are `l`+id vs `a`+id so the same candidate in both places doesn't open both
  menus). Changing the date updates `joiningISO`/`joining` and re-sorts/re-buckets the row
  (in-session only).
- **Row alignment:** the status pill sits in a **fixed-width slot** (right-aligned) and the kebab
  in a reserved fixed slot (empty when a row has no kebab), so every pill and every kebab lines up
  in its own column regardless of pill width or kebab presence. **The row chevron was removed**
  (2026-08-28) and the status + kebab now sit at the right edge — the whole row is still clickable
  to open the check.
- **Infinite scroll, not pagination (changed 2026-09-05, manager).** The Prev/Next/page-number bar and
  the "N / page" selector are gone. The list shows an initial batch (`WL_PAGE = 20`, `state.wlShown`) and
  appends the next batch as the recruiter scrolls near the bottom — via an `IntersectionObserver` on a
  `#wl-more` sentinel (re-attached each render in `wlObserveMore()`), with a `window` scroll listener as
  a fallback for webviews where IO doesn't fire. `wlShown` resets to `WL_PAGE` whenever the tab, status,
  date or sort changes. With the small demo set everything fits the first batch, so no sentinel shows.
  **URL state** (filter/sort) still round-trips so opening a check and hitting Back returns to the view.
- Keep the **candidate search** ("Find a candidate", onboarding/hired rounds scope note) — demoted
  but important: it's how you reach someone who isn't where the system says they are, which is the
  whole point of the redesign.
- Page renamed to **"Identity checks"** (plural — it's a list now).
- **Demo data:** seed ~30–40 candidates covering all four states, varied joining dates, ≥2 overdue
  at different ages (one ~3d amber, one ~11d red), one overdue-because-undecided, one future joiner,
  one with no photos on file, and enough **Confirmed** that filtering to it pages (pagination must
  be demonstrable inside a single status, not just on All). Labelled as demo data.
- **[open]** With Mine-only removed, the worklist (and the attention block) now shows **everyone's**
  candidates. Once row ownership exists, the real question returns: should a recruiter see only her
  own overdue rows, or the whole team's? (A shared view risks "someone else has it"; a scoped view
  risks the silent gap.) Parked until assignment is built.
- **[open, out of scope]** **Row ownership / assignment does not exist today** — it is the
  prerequisite for a shared team attention queue. Noted so it isn't lost; not in this change.
- **Demo limitation:** a small set — **7 seeded candidates + the 3 real ones = 10 total** (in
  `buildSeeds()`), covering every state, the attention block, and a "Coming up" future joiner
  (kept small on purpose, so it fits one page — pagination still works but won't trigger here).
  **Every candidate now has an on-file photo except Meera** (kept deliberately empty as the
  "no photos on file" case). Each of the 7 seeds has **one AI-generated application headshot**
  (distinct synthetic person, matched to the name), embedded via `_inject2.js` under keys `s1`–`s7`
  and given a seeded score so its report works if opened. Rahul (`c1`) and Arjun (`c2`) keep their
  fuller real sets (application + interview + documents). The **"Needs your attention" block holds
  exactly three** (per the demo): **Rahul** (12 days overdue "To verify", a real interactive
  candidate — top of the block and page 1), **Priya** (3 days), and **Imran** (2 days, "In progress").
  Arjun and Vikram sit at "joining today" so they stay in the list but out of attention. Clicking
  Rahul runs the real check. Meera is a future joiner with no photos (the empty-
  state case; reach her via search or `?candidateId=RH48466`). URL routing (`?f`/`?d`/`?s`/`?p`,
  and `?candidateId` when a check is open) drives filter/sort/page and the Back button.

## E. Status

§A (banner rename), §D (worklist), and §C (quality gate + per-row review, incl. the live source
pre-flight and the attestation checkbox) are all **built**. Still pending a real model/engine, not
sign-off:
- the **real scoring engine** (Rekognition / Azure Face / ArcFace) behind `USE_LIVE_SCORING` — the
  similarity number is still seeded; Gemini can't measure it. (The quality pre-flight already runs
  live because that task suits Gemini.)
- **row ownership / assignment** (prerequisite for a per-recruiter or shared attention queue).

## Illustrations (marketing assets, not used by the app)
- `assets/joining-day-identity-check-illustrations/` — 6 Ian/Xiaohei-style explainer drawings of the feature (generated in ChatGPT from Claude-written prompts).
- `assets/life-of-zack-illustrations/` — 8 drawings for the "Life of Zack" story video (before: proxy-interview story; after: the joining-day check). Prompts: `D:\Codebase\Joining day photo verification\videos\life-of-zack\image-prompts.md`. The video itself is built outside this repo in `D:\Codebase\Joining day photo verification\videos\life-of-zack\`.

## Pravin's feedback pass (26 Nov 2026)

Source: the "Onboarding Impersonation Check - Feedback" sheet (rows 3 to 26). Each change was mocked and approved
one at a time. Tracker (outside the repo): `D:\Codebase\Joining day photo verification\pravin-feedback-tracker.md`.

**Shipped**
- **Heading:** "Verify identity" is now **Onboarding impersonation check** (page heading and tab title).
- **Header actions:** Settings and Export to Excel are icon-only buttons; the name shows in a tooltip on hover and
  keyboard focus (`.tip` / `data-tip`).
- **Export pop-up:** Export to Excel opens a dialog first: "Exports the candidates on the <tab> tab that match your
  search and filters." Joining date: Last 30 days (default) / Last 3 months / Last 6 months / Custom range (From, To,
  with errors for a missing or reversed range). Presets count back from today with no end date, so upcoming joiners
  are included. The export keeps using `wlList()`, filtered by `joiningISO`.
- **Subtext (Rohan's wording):** "Run a photo identity check by comparing the candidate's photo available on the
  profile."
- **Filter and sort:** no "Filter:", "Outcome:" or "Sort:" words and no icons, e.g. `All (7)` and `Oldest first`.
  The label keeps its colour when a filter is picked or the menu is open. One pick shows its name; two or more show
  "2 selected (n)". The To verify menu starts with **All**, which clears the ticks.
- **Joining group removed** from the To verify filter (Today, Delayed): rows no longer show those tags. An old
  `?j=` link no longer narrows the list.
- **Bigger dot separator everywhere:** after each render `bigDots()` wraps every on-screen "·" in `.dot-sep`, a
  4px round dot in the text colour at 55% (the character stays for screen readers).
- **Worklist row:** "Name · Joining date: 3 Aug 2026" (no Today / Delayed pills), the date in the RHID line's font
  and colour (#667085), 4px between the two lines.
- **No photos to compare:** a candidate with nothing to compare reads "No photos to compare" (grey, no bar) instead
  of Ready to check, with a matching Stage filter option. `stageKey` is now label-based, so future joiners count
  as Ready to check (the old count left them out).
- **Back to top:** a round button bottom right, shown after 400px of scrolling.
- **Completed rows:** only the result (Match / Not a match / Inconclusive), right-aligned; no "Check completed ·".
- **Status pills without the dot** (`_pill`, the overall verdict and the Report submitted pill).
- **"Can't confirm" is now "Unverifiable"** on the check page (review option, pills, notes, counts, the
  Inconclusive note; the reason pop-up title is "Mark as unverifiable") and in the admin Review reasons section.
  The stored value is still `ignore`, so saved reports and reason lists carry over.

**Skipped for now (Rohan will come back to them):** removing the search icon button, pastel colours for initials
avatars (Rohan to send colours), a quieter stage label with a smaller bar, and the changed-photo banner copy (row 24).
Dropped: a tooltip on Delayed (the pill is gone).

**Developer build only** (the prototype already does these): filters kept after opening a candidate (row 15), no
salutations (18), no Delayed pill on Completed (22), no duplicate thumbnail (25), email on one line (26).

**Set aside:** the two-checks admin (Interview check + Onboarding check toggles, 19 Nov) was never pushed and is
superseded by the all-in-one admin page. Copies are in `D:\Codebase\Joining day photo verification\set-aside\`.

Tests: 347 pass.

### Follow-ups (26 Nov 2026, same day)
- **No dot before "Reviewed: ..."** under a reviewed photo pair (all 3 places).
- **Submit report table:** the "Suggested result" column is now **AI suggestion** (Photo | AI suggestion | Final result).
- **Overall status list:** each photo's result is coloured text (13px semi-bold, `resultText()`), not a pill. The
  photo cards further down keep their pills.
- **Overall status** uses the same 13px semi-bold text as the rows, with no tick / cross / info icon, lined up with
  the rows' right edge. The two older verdict banners (`verdictBanner`, the submitted card) lost their icon too.
- **An out-of-date report keeps its colours** (Match green, Not a match red) in the overall status, the list and
  the photo card pills; the amber banner and the "Updated" tag say what changed.

Tests: 348 pass.

### Labels and the candidate header (26 Nov 2026, later)
- **Rename corrected:** the reviewer's choice stays **Can't confirm** (as before 22eb92d), on the check page and in
  the admin Review reasons. It's the engine's **Couldn't compare** (no face found) that becomes **Unverifiable**:
  the pill, the Overall status list, the AI suggestion column, the card note ("Unverifiable: No face detected in
  the photo.") and the counts ("1 unverifiable"). Stored states (`cant` / `ignore`) are unchanged.
- **Header inside a candidate:** "← Verify Rahul Deshmukh" (RH PageHeader pattern: task + person); the tab title
  follows (`pageTitle()`). The worklist keeps "Onboarding impersonation check".

Tests: 349 pass.

### Stage pills, Yet to start, and RHID · DOJ · email (27 to 30 Nov 2026)
- **Ready to check is now "Yet to start".** Developers can't know on the list whether a candidate has photos (that is
  only worked out when a candidate is opened), so "Ready to check" sometimes promised a check that had nothing to
  compare. The label now only says what the list knows. The "No photos to compare" stage and filter option (26 Nov)
  are removed for the same reason. The filter offers Yet to start / Check in progress.
- **Stage as filled pills, no bar.** To verify: grey **Yet to start**, blue **Check in progress**. A check has only
  two states before it moves to Completed, so a bar either suggested progress that hadn't happened or had a part
  that never filled. Completed: green **Match**, red **Not a match**, grey **Inconclusive** pills, so both tabs
  match. (The Overall status summary inside a report keeps plain text.)
- **No job title in the list.** People search by name, RHID or email, so the row reads the name alone, then
  "RH48213 · DOJ: 3 Aug 2026 · rahul.deshmukh@gmail.com" (email last, so a long one is cut, never the RHID or date).
  Search results show RHID · email. On the candidate page the header is the name with the RHID under it, and **Job**
  is the last field after Email, Phone and Joining date. The Excel export keeps its Role column.
- Options explored for the stage and DOJ are in a private artifact (stage pills / text / status line / only in
  progress; DOJ on line two, next to the name, or RHID · DOJ · email; Completed as text or pills).

Tests: 350 pass.

### Yet to compare (30 Nov 2026)
- The per-photo status **"Not compared yet" is now "Yet to compare"**, to pair with "Yet to start" on the list (no
  "not" in status copy). The check bar count and the timeline line follow: "2 yet to compare",
  "A. Sharma · yet to compare". Saved data is unchanged (the photo state is still `pending`).

Tests: 350 pass.

### Downloaded report in the interview report's style (3 Dec 2026)
The downloaded report and the View report preview (`reportPrintDoc`) now match the Interview Impersonation report. They are built from the saved rows. The Completed tab page (`completedReport`) is a separate screen and is not changed.
- **Header:** black band with the white RippleHire logo. An older version shows "Version n of m (superseded)" on the right of the band.
- **Under the name:** "RH48213 · Senior Backend Engineer · DOJ: 3 Aug 2026". Candidate details sit with the candidate; Email and Phone are not in the document.
- **Report details row:** **Report submitted** ("A. Sharma · 3 Aug 2026, 04:50 UTC", name first) and **Report ID** only.
- **Overall status:** one row per photo with its result as coloured text.
  - On screen, more than 6 results scroll inside the box (6 rows of 36px show, thin grey scroll bar, full-width hover).
  - A printout or PDF lists every row, because paper can't scroll.
- **Each comparison:** the photo name and "Interviewer: …" for a round, with the result pill on the right. Under the photos is a text-only result bar (no icons):
  - green **Match:** why, or "Reviewed by A. Sharma"
  - red **Not a match:** "Reviewed by A. Sharma · reason"
  - grey **Unverifiable:** / **Can't confirm:** with the reason
  - amber **Needs review:**
- **Times:** every time in the document is in **UTC** (`utc()`, and `tz()` reads UTC while the document is built). The app's screens keep the company timezone.
- **Removed:**
  - the "Overall status / What it means" legend
  - the thin rule under the header
  - the "Photo comparisons" label
- **Footer:** the interview report's legal footer.
- **Mocks:**
  - https://claude.ai/artifact/EpVMKcsvJ57mvFJuRFYkAQ (final)
  - https://claude.ai/artifact/STQqmsbMxfToiPAqPSZ1gH
  - https://claude.ai/artifact/B7sYQWeeYr9S7bXYwgANpa
- **Source changes:** made by `source/fix_report_iv_style.py`. Tests by `source/fix_tests_report_iv.py` (357 pass).

### Completed page: Overall status box and "Joining date" (3 Dec 2026)
- **Overall status box on the Completed candidate page:**
  - Only the header ("Overall status", the Submitted by line and the result) is grey. The list of photos under it is white.
  - With more than 5 results, the list shows 5 rows and scrolls, with the same thin grey scroll bar as the downloaded report.
  - The hover highlight runs edge to edge, and clicking a row still jumps to that comparison.
  - In the code: `rpt-vpanel cp`, with `rpt-stable sc` when there are more than 5 rows.
- **"Joining date" always, never "Joined":** a joining date that has passed doesn't mean the candidate actually joined. The unused `metaJoinLine` now says "DOJ:".
- **Source changes:** made by `source/fix_completed_status_box.py`. Tests: 358 pass.

### Candidate details popover and a single-choice To verify filter (3 Dec 2026)
- **Worklist row:** reads "RH48213 · DOJ: 3 Aug 2026 ⌄", and the email is no longer in the row.
  - The arrow after the DOJ opens a **Candidate details** popover with Job, Email and Phone. This is the RH candidate card's "Job board ⌄ / Sourcing details" pattern: white popover, grey semibold title with a divider under it, grey labels and dark values.
  - Hovering over the arrow, or focusing it with the keyboard, shows the tooltip "Candidate details" (the existing `.tip` pattern). The tooltip hides while the popover is open.
  - Clicking the arrow does not open the candidate.
  - The popover closes on an outside click, on Esc or on a second click. Only one is open at a time, and a missing value shows "-".
  - Search still matches by email, and the search results still show "RHID · email".
  - The DOJ stays in the row because the list is sorted and worked by joining date.
- **To verify filter:** with only two stages, ticking both used to jump back to All.
  - It is now the same single-choice list as the Completed filter: All / Yet to start / Check in progress, with counts.
  - There is no "Stage" heading, divider or tick boxes.
  - Picking an option closes the menu, and All clears the filter (`wlSetStage`).
- **Step scripts:** `feedback-steps-pravin/step31.py` and `step32.py`.
- **Tests:** `source/fix_tests_details_popover.py`. 361 pass.

### "Result: <name>" and no "Other" reason (3 Dec 2026)
- **Header inside a candidate:**
  - "Verify <name>" while the check is to do or in progress.
  - **"Result: <name>"** once the report is submitted (`state.done && state.decision`). This also applies to an older version and to the browser tab title.
  - It goes back to "Verify <name>" once Run new check starts. While the Run new check pop-up is only open, it still says Result.
  - We avoided "Report", because the downloaded report looks different from this page.
- **No "Other" reason, decided on purpose:**
  - The Not a match and Can't confirm pop-ups list only the reasons the admin set up. There is no "Other" and no note field.
  - The check page now matches the Impersonation Verification admin, which never showed "Other".
  - Admin leftover, still to change, and only through a separate mock first: the add-reason error "'Other' is always offered to recruiters…" is no longer true.
- **Step scripts:** `feedback-steps-pravin/step33.py` and `step34.py`.
- **Tests:** `source/fix_tests_result_no_other.py`. 360 pass, with the Other-note tests replaced.

### Downloaded report: heading, legend, footer page numbers (7 Dec 2026)
Lined up with the interview impersonation report (mock: `interview-report-mock/`), after a side-by-side review with the manager.
- **Heading:** "Impersonation Report", centred under the black bar. The name, "RHID · Job" and the Report submitted / Report ID fields are centred under it. The initials circle is gone.
- **No DOJ** in the line under the name. The candidate photo date and Report submitted already carry the joining day, and the interview report has no DOJ.
- **Overall status never scrolls** in the report (View report or PDF). All rows are listed. The in-app Completed page still scrolls after 5, as before.
- **"What overall status means:"** at the end, as an unboxed key: Match (No evidence of impersonation found), Not a match (Evidence of impersonation found), Inconclusive (No photo could be compared). It replaces nothing; the onboarding report had no key before. The bordered table look was dropped because it read like a new report starting.
- **Footer and page number on every PDF page:** `@page` margin boxes (`@bottom-left` the confidentiality note, `@bottom-right` "Page n of N"). The in-flow footer at the end is hidden when printing. The margin-box footer cannot mix weights, so the "In the absence of such permission…" sentence is no longer bold in the PDF.
- **Open:** the onboarding report says "Inconclusive" where the interview report says "Unverifiable" for the same meaning (nothing could be compared). One word should win.
- **Source changes:** made directly in `source/verify-identity.html` (report builder near `rpt-print pd2`, CSS near `.pd2 .pp-foot`). Backup: `old-versions/verify-identity-pre-report-heading-2026-12-07.html`. Version copy: `old-versions/verify-identity-v84.html`.
- **Tests:** `source/fix_tests_report_heading.py`. 362 pass.

### Downloaded report: Report submitted left, Report ID right (10 Dec 2026)
- The two fields under the candidate name now sit at the two ends of the row, lined up with the Overall status text (18px in): **Report submitted** left aligned on the left, **Report ID** right aligned on the right. The heading, name and RHID · Job line stay centred.
- Same layout in the interview impersonation report mock (Report created / Report ID). The PDF footer (confidentiality note left, "Page n of N" right) is the same in both reports.
- **Source change:** `.pd2 .rpt-fields` in `source/verify-identity.html`. Version copy: `old-versions/verify-identity-v85.html`. Tests: 362 pass.

### Downloaded report says Unverifiable, not Inconclusive (10 Dec 2026)
- When nothing could be compared, the downloaded report's Overall status and its "What overall status means:" key now say **Unverifiable** (grey), the same word the interview impersonation report uses. The in-app worklist, filters, Completed pills and activity log still say Inconclusive: not changed yet.
- **Source change:** `vword` and the legend list in the report builder (`source/verify-identity.html`). Version copy: `old-versions/verify-identity-v86.html`. Tests: 362 pass (legend test now checks Unverifiable and that the report never says Inconclusive).
- **Stand-alone review copies with a Download PDF button:** `onboarding-report-download/` and `interview-report-download/` in the project folder (outside this repo). Each has Result buttons and saved PDFs per result; opened from disk, the button opens the print dialog.

### Key wording: Unverifiable (10 Dec 2026)
- "What overall status means:" now reads **Unverifiable: None of the photos could be compared or confirmed.** (was "No photo could be compared."). Rohan's wording. Version copy: `old-versions/verify-identity-v87.html`. Tests: 362 pass.

### Report footer: "Important:" on every PDF page, page number centred (10 Dec 2026)
- The footer now reads **Important:** (bold, own line) followed by the confidentiality note, with no bold sentence. Same wording in the interview impersonation report.
- In the PDF it repeats at the bottom of **every page** above a thin grey rule, with **"Page n of N" centred** under it (`@page @bottom-center`). How: a print-only `.pp-fix` block fixed to the page bottom; the table's `tfoot` spacer (22mm) keeps the cards clear of it. The in-flow footer at the end shows on screen only.
- Page 1: `@page` top margin is now 0 on every page (so the fixed footer sits the same on each), the `thead` spacer gives 12mm on later pages, and the black band is pulled up on page 1.
- **Source change:** `source/verify-identity.html` (print CSS near `@page`, footer markup at the end of the report builder). Backup: `old-versions/verify-identity-pre-footer-2026-12-10.html`. Version copy: `old-versions/verify-identity-v88.html`. Tests: 362 pass.
