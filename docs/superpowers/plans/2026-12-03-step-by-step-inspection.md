# Step-by-step inspection per item — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn each item into five short screens (About → Visual → Fuse → PAT test → Outcome) where any fail ends the item, and record every answer.

**Architecture:** The existing check screen (`#verifyModal` / `#verifyForm`) becomes the step container: its contents are split into five `<section data-step="…">` blocks shown one at a time, with a step bar and Back/Next footer. All answers live in `state.item` while the item is open. The Scan tab's main button becomes START NEW ITEM; the camera only runs while step 4 is taking a photo, and the AI result is written back into step 4 instead of opening a fresh check screen.

**Tech Stack:** Single `index.html` (vanilla JS in an IIFE, Tailwind CDN). Tests: Node + playwright-core 1.48.2 driving installed Chrome headless, scripts in the session scratchpad.

**Spec:** `docs/superpowers/specs/2026-12-03-step-by-step-inspection-design.md`

## Global Constraints

- Single file `index.html`; no build step; no new libraries.
- Every element in `const dom = {…}` must exist; when an element is removed or moved, update `dom` and its listeners. Keep existing IDs where the element survives.
- No `window.alert` / `window.confirm`: use `showToast()` and `showConfirmDialog()`.
- Touch targets `py-3` or larger; dark slate/yellow styling; UK dates (dd/mm/yyyy).
- Never guess an answer or reading. A step not reached is saved as `'Not tested'`, never PASS.
- Any fail at any step ends the item. No exceptions.
- Leakage is not recorded anywhere.
- Voltage on step 1 is the rated voltage written on the item.
- Existing records, two-way Google Sheet sync and labels must keep working.
- **Do not commit or push** until Dan says so (Dan, 03/12/2026). Replace each commit step with "run all tests".
- Scratchpad (tests live here): `SP=/private/tmp/claude-502/-Users-dan-repos-github-cuotos-PATSnap550/548d6957-d69c-4434-927d-a6c1234bc678/scratchpad`

## Review Focus

1. **Editing an old record** (no plug/cable/casing/fuse fields): opens, saves without forcing those answers, keeps its photo and readings. → Task 5 test `edit-old-record`.
2. **Camera cancelled mid-item** (Take photo, then Android back or the photo pre-check's Retake): the item and steps 1–3 answers survive and step 4 shows again. → Task 4 test `photo-cancel-keeps-item`.
3. **AI reads a different class than step 1** (e.g. screen says Class II, item is Class I): step 1 class is kept and a sanity warning shows. → Task 4 test `ai-class-mismatch`.
4. **Sheet row from another phone / older app** with blank new columns: pulled without errors, shows "—". → Task 6 test `sheet-old-row`.
5. **Pass → fail while editing**: later steps become "Not tested" and the record saves as FAIL with `failedStep` set. → Task 5 test `edit-pass-to-fail`.

---

## Shared test helper

All tests: `node $SP/tests/<name>.js`, exit code 0 = pass, non-zero with a message = fail. Task 1 creates `$SP/tests/helpers.js` exporting:

- `openApp({ testerSet = true, openAiKey = '', fakeAi = null, records = null }) → { b, p, errs }` — launches Chrome, seeds localStorage (tester name `Dan Potepa`, serial `S1`, cal due `2027-03-01` when `testerSet`), routes `api.openai.com` to `fakeAi` JSON when given, opens `file:///Users/dan/repos/github/cuotos/PATSnap550/index.html`.
- `startItem(p, { id, desc, voltage, rating, unit, cls })` — taps START NEW ITEM and fills step 1, then Next.
- `passVisual(p)`, `fuse(p, amps, ok)` — answer steps 2 and 3.
- `lastRecord(p)` — newest record from `pat_snap_550_records_v1`.
- `check(cond, msg)` — throws with `msg` when false.

---

### Task 1: Pure helpers and test hook

**Files:**
- Modify: `index.html` (script, near `retestDateFrom`)
- Test: `$SP/tests/helpers.js`, `$SP/tests/pure.js`

**Interfaces:**
- Produces:
  - `fuseHint(rating: string|number, unit: 'W'|'A') → { amps: 3|5|10|13|null, text: string }`
  - `initialsOf(name: string) → string` ("Dan Potepa" → "DP", "dan" → "D", "" → "")
  - `itemOutcome(item) → { ok: boolean, failedStep: string }` — `ok` only when no step failed and `item.markedNotOk` is false; `failedStep` is the first failed step name: `'Plug'|'Cable'|'Casing'|'Fuse'|'PAT test'|''`.
  - `STEPS = ['about','visual','fuse','test','outcome']`
  - `window.PAT_INTERNALS = { fuseHint, initialsOf, itemOutcome, retestDateFrom, earthLimitFor }` (test hook).

- [ ] **Step 1: Write `$SP/tests/helpers.js` (as described above) and the failing test `$SP/tests/pure.js`**

```js
const { openApp, check } = require('./helpers');
(async () => {
  const { b, p } = await openApp();
  const r = await p.evaluate(() => {
    const I = window.PAT_INTERNALS;
    return {
      h: [[500,'W'],[501,'W'],[1000,'W'],[2000,'W'],[3000,'W'],[3001,'W'],[2.18,'A'],[4.3,'A'],[8.7,'A'],[13,'A'],[14,'A'],['', 'W']].map(([v,u]) => I.fuseHint(v,u).amps),
      big: I.fuseHint(3500,'W').text,
      ini: [I.initialsOf('Dan Potepa'), I.initialsOf('dan'), I.initialsOf('')],
      o1: I.itemOutcome({ plugOk:'PASS', cableOk:'PASS', casingOk:'PASS', fuseOk:'PASS', testResult:'PASS' }),
      o2: I.itemOutcome({ plugOk:'PASS', cableOk:'FAIL', casingOk:'Not tested', fuseOk:'Not tested', testResult:'Not tested' }),
      o3: I.itemOutcome({ plugOk:'PASS', cableOk:'PASS', casingOk:'PASS', fuseOk:'PASS', testResult:'PASS', markedNotOk: true })
    };
  });
  check(JSON.stringify(r.h) === JSON.stringify([3,5,5,10,13,null,3,5,10,13,null,null]), 'fuse bands ' + r.h);
  check(/too big for a 13 A plug/.test(r.big), 'over 3000 W text');
  check(r.ini.join(',') === 'DP,D,', 'initials');
  check(r.o1.ok && r.o1.failedStep === '', 'all pass');
  check(!r.o2.ok && r.o2.failedStep === 'Cable', 'cable fail');
  check(!r.o3.ok && r.o3.failedStep === '', 'marked not OK');
  await b.close();
})().catch(e => { console.error('FAIL', e.message); process.exit(1); });
```

- [ ] **Step 2: Run it — expect FAIL** (`PAT_INTERNALS` undefined). `node $SP/tests/pure.js`
- [ ] **Step 3: Implement the four helpers and `window.PAT_INTERNALS` in `index.html`.** Fuse bands (Dan's table at 230 V): ≤500 W→3, ≤1000→5, ≤2000→10, ≤3000→13; amps ≤2.18→3, ≤4.3→5, ≤8.7→10, ≤13→13; above → `{amps:null, text:'Too big for a 13 A plug'}`; blank/invalid → `{amps:null, text:''}`. Hint text e.g. `'500 W → 3 A fuse'`. `itemOutcome` checks in order plug, cable, casing, fuse, test (`testResult`).
- [ ] **Step 4: Run it — expect PASS.**
- [ ] **Step 5: Run all tests** (`for t in $SP/tests/*.js; do node $t || echo "FAILED $t"; done`, skipping `helpers.js`).

---

### Task 2: Step shell, START NEW ITEM and step 1 (About)

**Files:**
- Modify: `index.html` — Scan tab buttons (~line 142), `#verifyModal` markup (~334–580), `dom`, `openVerificationModal`, `closeVerificationModal`, popstate handler (~3034), `cameraShouldRun` (~1583), `updateTesterInfoUI`.
- Test: `$SP/tests/steps-about.js`

**Interfaces:**
- Consumes: `STEPS` (Task 1).
- Produces:
  - `state.item` — `{ id, editingRecordId, step, assetId, appliance, location, ratedVoltage, rating, ratingUnit, testType, retestMonths, plugOk, cableOk, casingOk, fuseRating, fuseOk, testResult, testMethod, markedNotOk, notes }`; `null` when no item is open.
  - `startNewItem()` — opens `#verifyModal` on step `about` with a fresh `state.item` (Asset ID = `generateNextAssetId()`, location = `state.lastLocation`, retest = `state.retestMonths`, no class selected).
  - `goToStep(name: string)` — shows only `section[data-step=name]`, updates `#stepBar`, footer buttons and `state.item.step`; validates nothing.
  - `nextStep()` — validates the current step (`validateStep(name) → string|''`, message shown with `showToast`), then goes to the next step (skipping `test` for Class III).
  - `prevStep()` — previous step; on `about` it asks `showConfirmDialog('Discard this item?', …)` when anything was entered, else closes.
  - New DOM: `#ratingFuseHint`, `#btnStartItem`, `#stepBar` (buttons `data-goto="<step>"`, clickable only when editing), `#btnStepBack`, `#btnStepNext`, `#inputRatedVoltage`, `#inputRating`, `#btnRatingW`, `#btnRatingA`.

- [ ] **Step 1: Write failing test `steps-about.js`:**
  - START NEW ITEM is disabled when the tester isn't set (`openApp({testerSet:false})`); enabled when it is.
  - After tapping it, `#verifyModal` is visible and only `section[data-step="about"]` is visible; `#inputAssetId` = `PAT-001`; no `.testtype-btn` has the selected class.
  - Next with an empty description → toast contains `Item description`, still on `about`.
  - Next with no class → toast contains `class`, still on `about`.
  - Fill description `Kettle`, voltage `230`, rating `3000` W, class `Class I`, Next → `visual` section visible.
  - Typing rating `3000` with W selected shows `#ratingFuseHint` = `Fuse should be 13 A`; switching to A with `4` shows `Fuse should be 5 A` (Dan: show the fuse it should have as soon as the power is typed).
  - Back → `about` again with the values kept.
  - Android back (`page.goBack()`) from `visual` → `about`.
  - Back on `about` → confirm dialog shows `Discard this item?`; confirm closes the modal.
- [ ] **Step 2: Run — expect FAIL.**
- [ ] **Step 3: Implement.**
  - Scan tab: add `#btnStartItem` ("START NEW ITEM", same style as `#btnCaptureFrame`) and hide `#btnCaptureFrame` unless `state.capturingForItem` (Task 4). The tester lock in `updateTesterInfoUI` now disables `#btnStartItem` (and the upload input).
  - Split `#verifyForm` into five sections:
    - `about`: Asset ID, description (`#inputAppliance`, label "Item description *"), location, tester fields block, rated voltage, Watts/Amps with W/A switch, the class buttons (moved out of `#readingsEditor`, no default selected), Retest in.
    - `visual` and `fuse`: empty placeholders for Task 3.
    - `test`: banners, photo, read summary, `#outcomeBlock` (PASS/FAIL half only; remove the Visual half and `btnVisualPass/Fail` from markup, `dom` and listeners), readings editor, debug panel.
    - `outcome`: notes, label preview, the existing Save buttons.
  - Footer: Back/Next shown on steps 1–4; on `outcome` the existing Discard/Save/Save & Print row.
  - The popstate handler calls `prevStep()` while an item is open (push one history entry per step).
  - Validation for `about`: description and class required; Asset ID required.
- [ ] **Step 4: Run — expect PASS.**
- [ ] **Step 5: Run all tests.**

---

### Task 3: Steps 2 (Visual) and 3 (Fuse), stop at a fail

**Files:**
- Modify: `index.html` — `visual` and `fuse` sections, step logic.
- Test: `$SP/tests/steps-visual-fuse.js`

**Interfaces:**
- Consumes: `state.item`, `goToStep`, `nextStep`, `fuseHint`, `itemOutcome`.
- Produces:
  - `failItem(stepName: 'Plug'|'Cable'|'Casing'|'Fuse'|'PAT test')` — sets that step's field to `'FAIL'`, every later field to `'Not tested'`, and calls `goToStep('outcome')`.
  - New DOM: buttons `.pf-btn[data-check="plug|cable|casing|fuse"][data-value="PASS|FAIL"]`, fuse rating buttons `.fuse-btn[data-amps="3|5|10|13|N/A"]`, `#fuseHintText`.

- [ ] **Step 1: Write failing test `steps-visual-fuse.js`:**
  - Item with rating `500` W: on the fuse step `#fuseHintText` contains `3 A`.
  - Visual: Next with Casing unanswered → toast, stays on `visual`.
  - All three PASS → Next → `fuse`.
  - Fuse: Next with no rating → toast; choose `13`, Correct fuse FAIL → goes straight to `outcome`; `state.item.fuseOk === 'FAIL'`, `testResult === 'Not tested'`.
  - New item: Cable FAIL → straight to `outcome`; `casingOk`, `fuseOk`, `testResult` all `'Not tested'`; outcome shows `Not OK to use` and `Cable`.
- [ ] **Step 2: Run — expect FAIL.**
- [ ] **Step 3: Implement.** Big P / F buttons (PASS green, FAIL red when chosen). Tapping F calls `failItem` immediately (no Next needed). On `fuse`, a rating must be picked and Correct fuse answered; F → `failItem('Fuse')`. After fuse PASS, Next goes to `test`, or to `outcome` for Class III.
- [ ] **Step 4: Run — expect PASS.**
- [ ] **Step 5: Run all tests.**

---

### Task 4: Step 4 (PAT test): Take photo, Enter manually, Demo Scan

**Files:**
- Modify: `index.html` — `test` section, `takePicture`, `processCapturedImage`/`runOcrOnCanvas` hand-off, `openVerificationModal` (becomes "fill the test step"), `cameraShouldRun`, `findSanityIssues`, `runSimulatedHpat550Scan`.
- Test: `$SP/tests/step-test.js`

**Interfaces:**
- Consumes: `state.item`, `goToStep`, `failItem`, `earthLimitFor`, `findSanityIssues`.
- Produces:
  - `state.capturingForItem: boolean` — true between Take photo and the photo being read or cancelled.
  - `fillTestStep(parsed, photoDataUrl, rawText)` — writes readings into the test section (the old `openVerificationModal` body minus the resets of step 1 fields), keeps `state.item.testType`, reopens the modal on `test`.
  - New DOM: `#btnTakePhoto`, `#btnEnterManually`, `#longLeadHint`.

- [ ] **Step 1: Write failing test `step-test.js`:**
  - `photo-flow`: fake AI (Lead, PASS, earth `0.03`, ins `>100`, 500V, Correct). Item Lead, visual/fuse pass, Take photo → modal hidden, `#btnCaptureFrame` visible; upload the HPAT550 photo via `#filePhotoInput` → modal back on `test`, `#inputEarth` = `0.03 Ω`, class still Lead; `state.item.testMethod === 'photo'`.
  - `manual-flow`: Enter manually → readings editor open, all readings blank, no photo shown, `testMethod === 'manual'`.
  - `ai-class-mismatch`: item Class I, fake AI says Class II → class stays Class I; `#sanityList` contains `Class II`.
  - `photo-cancel-keeps-item`: Take photo, then `page.goBack()` → modal on `test`, `state.item.appliance` unchanged.
  - `long-lead-hint`: Class I, cable 1.25 mm², 45 m, earth `0.70`, tester result FAIL, ins `>100` → `#longLeadHint` visible and contains `0.80`.
  - Choosing FAIL and Next → `outcome`, `failedStep` `PAT test`.
  - Class III item skips `test` (fuse → outcome).
  - Demo Scan (More options) → modal on `test` with the preset readings, steps 1–3 filled from the preset (all PASS, fuse 13 A).
- [ ] **Step 2: Run — expect FAIL.**
- [ ] **Step 3: Implement.**
  - Take photo: hide the modal, set `state.capturingForItem`, switch to the Scan tab with the camera running and only TAKE PICTURE + a "Photographing <ID> — Cancel" bar visible. The photo goes through the existing pre-check and AI read, then `fillTestStep`. Retake/cancel/back returns to `test` with nothing changed. `cameraShouldRun()` requires `state.capturingForItem`.
  - The step 1 class wins over the AI's `testType`; when they differ, `findSanityIssues` adds `Tester screen shows <AI class> but this item is <class>.`
  - `#longLeadHint`: shown when the tester result is FAIL, `earthLimitFor` gives a limit, earth ≤ limit and insulation/polarity pass. Copy: `Tester failed on its fixed 0.1 Ω; <earth> is within this cable's <limit> Ω limit (<csa> mm², <len> m) — likely a pass.` Dan's PASS/FAIL choice stands.
  - Next validates as today's save checks (earth/insulation/voltage/result), then PASS → `outcome`; FAIL → `failItem('PAT test')`.
  - Demo Scan: starts an item from the preset (description, class, voltage 230, visual PASS, fuse 13 PASS) and calls `fillTestStep` with the preset readings.
- [ ] **Step 4: Run — expect PASS.**
- [ ] **Step 5: Run all tests.**

---

### Task 5: Step 5 (Outcome), saving and editing

**Files:**
- Modify: `index.html` — `outcome` section, `handleSaveVerifiedRecord`, `openRecordForEdit`, `draftRecordFromForm`.
- Test: `$SP/tests/outcome-save.js`

**Interfaces:**
- Consumes: `itemOutcome`, `initialsOf`, `state.item`.
- Produces: saved record fields (new) `ratedVoltage, rating, ratingUnit, plugOk, cableOk, casingOk, fuseRating, fuseOk, failedStep, testMethod, markedNotOk`; `visualCheck` = `'PASS'` only when plug, cable and casing are all PASS, `'FAIL'` when any is FAIL, `'Not tested'` otherwise; `status` = `'PASS'` when `itemOutcome().ok`, else `'FAIL'`; readings for skipped steps = `'Not tested'`. New DOM: `#outcomeSummary`, `#btnMarkNotOk`.

- [ ] **Step 1: Write failing test `outcome-save.js`:**
  - All-pass item → `#outcomeSummary` contains `OK to use`; Save → record has the fields above with `status` `PASS`, `failedStep` `''`, initials `DP` shown on the log card.
  - Cable-fail item → Save with empty notes → toast contains `comment`; with notes `Damaged flex` → record `status` `FAIL`, `failedStep` `Cable`, `earth` `Not tested`.
  - All-pass, tap `#btnMarkNotOk`, notes `Unsafe` → `status` `FAIL`, `markedNotOk` true.
  - `edit-pass-to-fail`: edit the all-pass record, tab to Visual, set Casing FAIL → fuse and test fields `Not tested`, save → `FAIL`, `failedStep` `Casing`.
  - `edit-fail-to-pass`: edit the cable-fail record, set Cable PASS → Save is refused until Casing, Fuse and test are answered.
  - `edit-old-record`: seed a record without the new fields (as saved before this change) → Edit opens, Save works without answering plug/cable/casing, photo and readings unchanged.
- [ ] **Step 2: Run — expect FAIL.**
- [ ] **Step 3: Implement.** Outcome screen: big ✓ OK to use / ✗ Not OK to use (with `failedStep`), "Mark as not OK" toggle (only when everything passed), notes (required when not OK), label preview, Save / Save & Print. Editing opens `about` with `#stepBar` tabs clickable; changing a PASS to FAIL calls `failItem`; save walks every step's validation when the record has no `failedStep`. Old records (no `plugOk` key) skip the visual/fuse validation.
- [ ] **Step 4: Run — expect PASS.**
- [ ] **Step 5: Run all tests.**

---

### Task 6: Results Log, report, CSV, label QR and Google Sheet

**Files:**
- Modify: `index.html` — log card, `exportRecordsToCsv`, print report table + `<thead>`, `labelQrText`, `GSHEET_HEADER`/`GSHEET_EXTRA`/`GSHEET_LAST_COL`/`GSHEET_HEADER_VERSION`, `rowToFields`, `rowDiffers`.
- Test: `$SP/tests/outputs.js`, extend `$SP/sheettest.js` → move to `$SP/tests/sheet.js`.

**Interfaces:**
- Consumes: record fields from Task 5, `classLabel`, `initialsOf`.
- Produces: Sheet columns Z–AH: `Rated Voltage (V)`, `Watts or Amps`, `Plug`, `Cable`, `Casing`, `Fuse (A)`, `Correct Fuse`, `Failed Step`, `Test Method`; `GSHEET_LAST_COL = 'AH'`, `GSHEET_HEADER_VERSION = 3`.

- [ ] **Step 1: Write failing tests.**
  - `outputs.js`: CSV header starts `Unique ID,Item Description,Voltage (V),Watts or Amps,Class,Plug,Cable,Casing,Fuse (A),Correct Fuse,Earth (Ohms),Insulation (MOhms),Polarity,Comments,OK to Use,Initials`; a cable-fail row has `Not tested` in Earth; report `<thead>` follows the same order; label QR text contains `Plug PASS` and `Fuse 13A PASS`; log card shows `Plug ✓ Cable ✗` style marks for a cable fail.
  - `sheet.js` (from `sheettest.js`): header Z–AH as above after one sync of an A–Y Sheet; the new row's Z–AH values; `sheet-old-row`: a row with blank Z–AH from another phone is pulled with no errors and its card shows `—`; editing column H in the Sheet does not change `visualCheck` on the phone.
- [ ] **Step 2: Run — expect FAIL.**
- [ ] **Step 3: Implement.** Append the nine `GSHEET_EXTRA` entries (keys as Task 5; `rating` writes e.g. `3000 W`). In `rowToFields`, when the row has plug/cable/casing values, recompute `visualCheck` from them instead of taking column H; `rowDiffers` ignores column H for such rows. CSV/report columns in the paper order, then Date, Time, Retest Due, Location, Tested By, Instrument Serial, Calibrated Until, Cable Size, Cable Length, Earth Limit.
- [ ] **Step 4: Run — expect PASS.**
- [ ] **Step 5: Run all tests.**

---

### Task 7: Bring the older tests and AGENTS.md up to date

**Files:**
- Modify: `$SP/limittest.js`, `aionlytest.js`, `retesttest.js`, `setuptest.js`, `classtest.js` → move into `$SP/tests/` using `helpers.js` and the new flow; `AGENTS.md`.

- [ ] **Step 1: Port each old test to the step flow** (they used Demo Scan → check screen; now Demo Scan / START NEW ITEM → steps). Same assertions as before: 70/70 table limits, no-key/AI-fail banners, retest date + label previews, tester lock (now on `#btnStartItem`), class field visibility.
- [ ] **Step 2: Run all tests — expect PASS.**
- [ ] **Step 3: Update AGENTS.md**: replace the "Verification & Asset Tagging Modal" and "Capture" descriptions with the five-step flow, new record fields, stop-at-fail rule, fuse hint table, long-lead hint, Sheet columns Z–AH, and the test folder `$SP/tests/`.
- [ ] **Step 4: Screenshot each step at 412×900** and show Dan.
