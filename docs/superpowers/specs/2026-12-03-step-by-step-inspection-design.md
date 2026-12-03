# Step-by-step inspection per item — design

Date: 03/12/2026. Status: approved by Dan, 03/12/2026.

## Why

Dan follows the IET order for each item: look at it, read its details, check the plug and fuse, and only then use the PAT tester. Today the app starts with the photo of the HPAT550 and has a single Visual PASS/FAIL, so the earlier checks aren't done in order or recorded. He needs every check recorded, as on the paper "Combined Inspection & Test Record" (columns: Unique ID, Item description, Voltage, Watts or Amps, Class, Plug OK?, Cable OK?, Casing OK?, Correct fuse? [__A], Earth, Insulation, Polarity (leads), Comments, OK to use?, Initials).

## Goals

- Each item is a series of short screens done in order, one item start to finish.
- Every step's answer is saved with the result (report, CSV, Google Sheet, label QR).
- **Any fail ends the item** (Dan: no exceptions; the training sheet's tested Dewalt charger would not be tested for real). The fail is recorded against its step, the outcome is "Not OK to use", the later steps are skipped and saved as "Not tested".
- The PAT test step offers **Take photo** (AI reads it, as today) and **Enter manually** (no photo, readings typed in).

## Non-goals

- Leakage current: left out entirely (the HPAT550 doesn't measure it — Dan).
- Batch mode (all visuals first, then all tests).
- An offline OCR reader (removed earlier, unreliable).

## Anti-goals

- Never guess a reading or an answer. A step not reached is "Not tested", never PASS.
- Don't make a busy engineer scroll a long form or hunt for small buttons.

## Approaches considered

- **A. Step-by-step screens per item — chosen by Dan.** One short screen at a time with big P/F buttons; a fail jumps to Outcome; step 4 reuses today's photo + AI read. Best fit for "in order, stop at a fail", one-handed use.
- B. One long form in the paper sheet's order, later sections locked after a fail. Simpler, but doesn't enforce the order and means scrolling on a phone.
- C. Keep photo-first and add the checks to today's check screen. Least work, but wrong order (test before inspect). Dropped.

## The flow (decided)

Scan tab: the big button becomes **START NEW ITEM** (locked until name, serial and calibration date are set, as Take Picture is today). The camera only runs on step 4.

1. **About the item**
   - Unique ID (auto +1, editable), Item description (quick chips as today), Location (sticky, as today).
   - **Voltage**: the rated voltage written on the item (e.g. 230). Typed number, V.
   - **Watts or Amps**: number plus W / A switch (paper shows "10A", "0.5A"). As soon as it's typed, show the fuse it should have, e.g. "Fuse should be 13 A" (Dan).
   - **Class**: Class I, Class II, Class II FE, Class III, Lead / Ext (Class I) (already built).
   - Retest period (already built, remembered).
2. **Visual inspection**: Plug OK?, Cable OK?, Casing OK? — each a big P / F. A single F ends the item.
3. **Fuse**: rating fitted (3, 5, 10, 13 A or N/A — builder may add others) and **Correct fuse?** P / F. F ends the item.
4. **PAT test**: Take photo or Enter manually. Then today's check of the readings: Earth (0.1 + R with cable size/length, Class I and Lead only), Insulation (≥ 1 MΩ, ≥ 2 MΩ for Class II / II FE), test voltage 250/500, Polarity (Lead only). Class III skips this step (visual only, as built today). **Dan decides PASS/FAIL at this step** (Dan, 03/12/2026): the HPAT550 judges earth against a fixed 0.1 Ω and simply fails long leads (no warning; e.g. a 45 m lead reads about 0.7 Ω and the tester shows FAIL). The app shows the tester's result, the reading and the 0.1 + R limit. When the tester says FAIL but earth is within 0.1 + R and every other reading passes, the check screen says so plainly, e.g. "Tester failed on its fixed 0.1 Ω; 0.70 Ω is within this cable's 0.80 Ω limit (1.25 mm², 45 m) — likely a pass". Dan's choice stands. Choosing FAIL ends the item.
5. **Outcome**: OK to use ✓ (everything passed) or ✗ (shows which step failed), Comments (required when ✗), Initials (from the tester name, automatic). Save, or Save & Print (label as built: PASS/FAIL bar, ID, T:, R:, QR).

## What gets stored (new record fields)

`ratedVoltage`, `rating` + `ratingUnit` (W/A), `plugOk`, `cableOk`, `casingOk` (PASS / FAIL / Not tested), `fuseRating`, `fuseOk`, `failedStep` (e.g. "Cable", or empty), `testMethod` (photo / manual). Existing `visualCheck` is derived (PASS only if plug, cable and casing all PASS) so older code and the existing Sheet column keep working. `status` stays PASS/FAIL (= OK to use). Old records without the new fields show "—".

## Builder's calls (Claude, for Dan to check)

- Back button on each step goes to the previous step; Android back does the same; leaving step 1 discards the item (with a confirm if anything was entered).
- Google Sheet: new columns are added on the end (Z onward) so existing Sheets keep their layout. The PDF report and CSV follow the paper sheet's column order.
- Fuse hint (not enforced; Dan still answers Correct fuse? himself). Dan's table (at 230 V): 500 W or below (2.18 A) → 3 A; 1000 W (4.3 A) → 5 A; 2000 W (8.7 A) → 10 A; 3000 W (13 A) → 13 A. Builder's call on the bands in between: ≤ 500 W → 3 A, 501–1000 W → 5 A, 1001–2000 W → 10 A, 2001–3000 W → 13 A; given in amps: ≤ 2.18 A → 3 A, ≤ 4.3 A → 5 A, ≤ 8.7 A → 10 A, ≤ 13 A → 13 A. Over 3000 W / 13 A: no hint, say "too big for a 13 A plug".
- Editing a saved result opens the same steps pre-filled, with the step names as tabs to jump between.
- Demo Scan stays (fills step 4 with sample readings).
- Class III skips step 4 but keeps the fuse step (it may have a plug top with a fuse); N/A is allowed.
- Enter manually works like today's check screen: Dan types the readings and picks PASS/FAIL himself; the app only warns when they disagree with the limits.
- Outcome is worked out (✓ only if every step passed), but Dan can still mark ✗ with a comment when everything passed (unsafe for another reason). A fail can never be overridden to ✓.
- Editing: changing a step from pass to fail marks the later steps "Not tested"; changing a fail to pass means the skipped steps must be answered before saving. Old records may leave plug/cable/casing blank.
- Google Sheet: the new Plug/Cable/Casing columns are the source of truth and sync both ways; the existing Visual column (H) is written from them and edits to H in the Sheet are ignored, like Earth Limit.

## Constraints

- Single `index.html`, vanilla JS, Tailwind CDN; preserve existing DOM IDs or update `dom` with them; no `window.alert`/`confirm`; big touch targets; UK dates.
- Existing records, Google Sheet sync (two-way) and labels must keep working.
