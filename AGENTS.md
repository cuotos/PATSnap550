AGENTS.md — PAT Snap 550 (Martindale HPAT550 Optical Screen Logger)

1. Project Overview

PAT Snap 550 is a mobile-first, offline-capable web application designed for UK Portable Appliance Testing (PAT) engineers using a Martindale HPAT550 tester. Each item is tested step by step in the IET order, like the paper "Combined Inspection & Test Record": 1 Item details, 2 Visual (plug, cable, casing), 3 Fuse, 4 PAT test (photograph the HPAT550 screen for the AI to read, or enter readings manually), 5 Result. Any fail ends the item (Dan: no exceptions); later steps are saved as "Not tested". Design: docs/superpowers/specs/2026-12-03-step-by-step-inspection-design.md.

Architecture: Single-file, zero-build-step web app (index.html).

Stack: Semantic HTML5, Tailwind CSS (via CDN), Vanilla ES6+ JavaScript (wrapped in an IIFE), and OpenAI vision (gpt-5-mini) to read the screen. There is no offline reader: it was removed as unreliable (Dan, Dec 2026).

Compliance Standard: UK IET Code of Practice for In-Service Inspection and Testing of Electrical Equipment (5th Edition) (DD/MM/YYYY dates, Class I / Class II / IEC Lead sequences, Earth Bond in Ω, Insulation Resistance in MΩ at 250V/500V, and Lead Polarity).

2. File & Code Architecture (index.html)

All markup, styling, and application logic live inside index.html:

CSS & Print Media (<style>):


@media print rules hiding .no-print UI chrome and rendering #printReportContainer as a formal white-background PAT Register Certificate (A4/Letter printable).

UI Views & Modals:

Header: Brand badge, IET CoP 5th Ed tag, and live Next PAT ID (#headerNextAssetId, e.g. DP-001).

Tab 1 — Test (#tabScan; bottom nav #navBtnScan reads "Test", since a test may be manual):

One big START NEW ITEM button (#btnStartItem, startNewItem) opens the item on step 1. Disabled until the tester setup is done.

RETEST ITEM (#btnRetestItem, openRetest; also locked until setup) opens #retestModal: its own camera preview (#retestVideo, asked for only on that tap) scanning every 300 ms for the label's QR (decodeQr: the browser's BarcodeDetector where available, else jsQR 1.4.0 loaded from jsdelivr on first use), plus a box to type the PAT ID (#inputRetestId, for a damaged label). patIdFromQr accepts only our "PAT ID|DDMMYY|DDMMYY" labels ("Not a PAT Snap label" otherwise). findAndRetest takes the newest result for that PAT ID (case-insensitive) from the phone, else from the Google Sheet (latestSheetRecord; if signed out it offers "Sign in & search the Sheet" or "Carry on without"). startRetestItem then opens a NEW item (a retest is a new result and a new Sheet row, Dan) titled "Retest <ID>", with the same PAT ID and the last result's asset tag, description, location, voltage, rating, class, retest period and cable size/length; the checks and readings start blank, and it opens on step 1 so the details can be checked (Dan: don't skip ahead). Nothing found: just the PAT ID, also on step 1. The scanner's history entry becomes the item's first, so Android back closes the scanner or steps back through the item.

Photographing (step 4 "Take photo" → beginCapture): the item is hidden and #captureArea shows "Photographing <ID>" (#captureForText), Cancel (#btnCancelCapture), the camera preview (#cameraVideo, #viewfinderGuide corner frame, #cameraPlaceholder / #cameraStatusText when blocked), the reader badge (#aiModeBadge), TAKE PICTURE (#btnCaptureFrame) and photo upload (#filePhotoInput). TAKE PICTURE captures from the preview (ImageCapture.takePhoto full-res still where supported, e.g. Android Chrome; otherwise the current video frame). If the preview isn't running it opens the phone's camera app via #filePhotoInput (capture="environment"). Cancel or Android back returns to step 4 unchanged; a late AI answer after a cancel is dropped (state.captureToken). A collapsed "More options" holds Demo Scan (#btnDemoScan + #demoPresetSelect, fills a whole sample item with no AI call) and the batch location card.

Sticky batch location card (#currentBatchLocationDisplay).

Tab 2 — Results Log (#tabLog):

4-card KPI strip (Tested, Passed, Failed, Pass %).

Actions: Export CSV, Print / PDF Report, Clear All.

Search input and status filter pills (ALL, PASS, FAIL), plus scrollable record cards with thumbnail lightboxes.

Item modal (#verifyModal, form #verifyForm): one short step at a time, section[data-step=about|visual|fuse|test|outcome]. State lives in state.item (blankItem). #stepBar shows the five steps; its tabs are clickable only when editing.

- about: PAT ID (#inputAssetId, record field assetId: ours, auto +1 with the prefix, required, printed on the label), Asset tag (#inputAssetTag, assetTag: the item's own tag, optional; in the log card, search, CSV, report and Sheet, not on the label or its QR — Dan), Item description (optional; START NEW ITEM focuses it so the phone keyboard opens, which only works synchronously inside the tap), Location (sticky), rated Voltage (#selectRatedVoltage: -, 230V, 115V, 415V, Other; 230 by default; Other shows #inputRatedVoltage to type the volts and is then required; saved as the number, '' for -), Watts or Amps (#inputRating + #btnRatingW / #btnRatingA), Class (none preselected), Retest in.
- visual: "✓ All pass" (#btnVisualAllPass), then Plug / Cable / Casing P/F (.pf-btn[data-check][data-value]). The Plug row shows the hint BS1363.
- fuse: Fuse fitted (hint BS1362; .fuse-btn: 3, 5, 10, 13 A, N/A) and Correct fuse? P/F (disabled until a rating is chosen). A "Fuse table" dropdown (#fuseGuide) next to the heading shows Dan's reference "The fuse protects the cable" (Watts ÷ Volts = Amps, BS1362; 3000 W → 13 A, 2000 W / 8.7 A → 10 A, 1000 W / 4.3 A → 5 A, 500 W & below / 2.18 A → 3 A, at 230V). Never suggest a fuse for the item (Dan: an IEC lead rated 10 A can rightly have a 3 A fuse).
- test: Take photo (#btnTakePhoto) or Enter manually (#btnEnterManually); then #testDetails: the photo and "Scanner read" tiles (#ocrFailBanner says why nothing was read; no re-read button, retake instead), the readings editor (cable size/length, Earth with a ">20" button #btnEarthOverRange (">20 Ω", hidden when the class has no earth), Insulation with a ">100" button #btnInsOverRange (">100 MΩ") — never add ">" automatically, Dan; number boxes use inputmode="decimal", whose keypad has no ">" — test voltage, polarity for Lead), the "No load" toggle (#btnNoLoad + #noLoadHint; set by the AI's no_load or by hand; setNoLoad writes "No load" into the Comments, no column of its own; PASS still allowed because some items can't be switched on, Dan), then PAT test result PASS/FAIL at the bottom (#outcomeBlock; Dan decides) and #longLeadHint (tester failed on its fixed 0.1 Ω but earth is within 0.1 + R). Class III skips this step.
- outcome: ✓ OK to use / ✗ with the failed step (#outcomeSummary), Initials, "Mark not OK" (#btnMarkNotOk, only when nothing failed), Comments (required when not OK), label preview.

Missing answers (missingFor / refreshRequired): Next and Save stay grey and every empty required box has an orange outline (.need-input) until filled, with a "Still needed: …" line (#stillNeeded). No toast or pop-up for missing fields (Dan). Back / Android back steps back through the item (state.stepHistory counts history entries); leaving step 1 discards the item, with a confirm if anything was entered. The camera is only asked for at Take photo.

JavaScript Module Structure (inside <script>):

state & dom: Central state object and cached DOM references.

Storage (loadFromStorage, saveToStorage, initPhotoStorage): record text in localStorage under pat_snap_550_records_v1 (sticky room location under pat_snap_550_last_location_v1). Photos live in IndexedDB (database pat_snap_550_photos_v1, store 'photos', record id → data URL) and are loaded into memory on start; old localStorage photos are migrated on first load. navigator.storage.persist() is requested and a warning shows above 80% of the storage estimate. If IndexedDB can't be opened, photos stay in localStorage with the old trimming (all but the newest 5 photos are dropped when full).

Capture (startCamera/stopCamera/syncCamera, takePicture, handleImageFileUpload, processCapturedImage): the camera runs only while photographing for an item (state.capturingForItem; cameraShouldRun), on the Test tab, while the page is visible. Never start it on load: that made the browser ask for camera access every time. processCapturedImage makes a 1600px copy, then reads once (the AI gets a 1024px copy via aiImageFor).

Screen facts (from real photos): the HPAT550 has a colour TFT screen, NOT a 7-segment LCD. Dark mixed-case text on white, e.g. "250V", "IEC lead test [interim] result" / "Class I test result", "Earth cont. RPE: 0.02Ω" (or ">20Ω", or "-" = not tested), "Insulation RISO: >100MΩ", "Polarity: Correct", a big green PASS / red FAIL (absent on interim screens), and a limits line "RPE ≤0.1Ω, RISO ≥1MΩ" that must never be read as a reading.

AI reading (readScreenWithOpenAI / mapOpenAiReading): when an OpenAI key is saved (More options; localStorage pat_snap_550_openai_key_v1, model in pat_snap_550_openai_model_v1, default gpt-5-mini with reasoning_effort minimal via reasoningEffortFor(); measured 18/18 correct and ~40% cheaper per photo than gpt-4.1-mini, which is deprecated; gpt-5-nano / gpt-5.4-nano / gpt-4o-mini made reading errors), the photo is sent to OpenAI Chat Completions with a strict JSON schema and a prompt describing the HPAT550 screen. It is the only reader. With no key, or if the AI fails, the check screen opens with every reading blank and "Not read" (runOcrOnCanvas → typeIn) so the engineer types them in; nothing is ever guessed. Demo Scan opens the check screen with its sample readings directly (no AI call). Never commit API keys: .env is gitignored.

AI image size (aiImageFor): the AI gets the whole photo scaled to max 1024px (was 1600px) for a faster, cheaper read. Do NOT crop it to findScreenBox: the voltage at the top of the screen sits outside the white area and was cut off (Dan, real tester).

Debug info (More options → "Debug info", pat_snap_550_debug_v1; renderDebugPanel / #debugPanel on the check screen): shows reader used (and why nothing was read), model, time, image size and the exact image sent, tokens and approx cost (OPENAI_PRICES), and the raw answer. When on, the AI request uses OPENAI_DEBUG_SCHEMA, which adds a per-field self-rated confidence (high/medium/low) and notes. That confidence is the model's own guess, not a measured value. state.lastDebug is cleared after showing so edits don't show stale details.

Photo pre-check (assessPhoto + photoLooksLikeScreen, in runOcrOnCanvas before any reading): free, on-device. Rejects photos that are too dark (brightness < 30), have no screen-shaped bright area (aspect 0.9–2.2, 4–97% of the frame), no text on the screen (ink < 2%) or are too blurry (sharpness < 50). Shows #photoCheckModal with Retake / Read anyway. Example photos measure brightness 89–108, aspect 1.33–1.51, ink 13–18%, sharpness 890–1400; re-check those ranges if changing the cut-offs.

Class I earth limit (LEAD_LIMIT_TABLE / earthLimitFor / updateEarthLimitUI): Class I shows Cable size (mm², #inputCableCsa) and Cable length (m, #inputCableLength) above the readings, and the limit 0.1 Ω + R (#earthLimitText). Values are copied exactly from Dan's quick reference table (0.5–4.0 mm², 1–50 m); lengths between columns are interpolated in a straight line, over 50 m is extrapolated and flagged. Both fields are optional; without them the limit stays 0.1 Ω. Saved as cableCsa / cableLength (Class I only) and shown as the limit on log cards, in the report and in CSV. In the Google Sheet (T–V), not the label QR. The check-screen labels use the tester's names: "Earth cont. RPE" and "Insulation RISO".

Sanity checks (findSanityIssues / refreshSanityBanner): readings that contradict the result are flagged in a red banner on step 4 and Next turns red and reads "Next anyway ›" (refreshRequired, NEXT_BTN_ANYWAY). No pop-up on Next or Save (Dan chose this over a confirm). Flagged when: PASS with Earth above the limit (0.1 Ω, or 0.1 + R for Class I with cable size and length), Insulation < 1 MΩ (2 MΩ Class II) or Polarity Incorrect; FAIL with every reading within limits; the tester screen showing a different class from step 1. These are usually misreads that a busy engineer would miss.

Screen finding (findScreenBox): thresholds relative to the whitest pixel, falling back to an Otsu threshold when that finds nothing (a glare spot, or the camera exposing for a screen that fills the frame, made the first method miss). The photo-check prompt shows a small measurements line (#photoCheckDetails) to diagnose wrongly rejected photos.

Tested by + tester serial: set once in #testerSetupModal (openTesterSetup). Until they are set, START NEW ITEM is disabled (updateTesterInfoUI) and the amber line under it opens the setup; it also opens from the "Testing as … · change" line (#btnTesterInfo) on the Scan tab. The setup also takes the date the tester is calibrated until (date input, YYYY-MM-DD). Remembered on the phone (pat_snap_550_tested_by_v1, pat_snap_550_tester_serial_v1, pat_snap_550_tester_cal_due_v1) and stamped on each new record as testedBy / testerSerial / testerCalDue. All three are required (testerIsSet). An expired date shows red on the Testing-as line but does not block. Calibrated-until is in the report header, CSV and Google Sheet (W), not the label QR. The check screen only shows them (#testerFieldsBlock) when editing an old result. Shown in the print report header (distinct values), a "Tested by" report column and the CSV. The setup also has the PAT ID prefix (#setupIdPrefix, pat_snap_550_id_prefix_v1): default is the tester's initials + "-" (defaultIdPrefix, e.g. DP-), stored as '' when it equals the default; generateNextAssetId counts only IDs with that prefix.

Label printer (Phomemo M120/M110 over Web Bluetooth; Chrome only): connectPrinter / printRecordLabel / drawLabel. Service 0xff00, write characteristic 0xff02; sequence ESC N 0x0D speed, ESC N 0x04 density, 1F 11 0A (gap labels), GS v 0 raster (48 bytes = 384-dot head), 128-byte chunks, footer 1F F0 05 00 1F F0 03 00 (from phomemo-tools / phomymo). Labels are 320 dots wide (40 mm) and right-aligned on the head (PRINTER.LABEL_X = 64), which was confirmed on Dan's M120; centring cut the left edge. Sizes 40×30 (240 rows) or 40×20 (160 rows), chosen on the Scan tab (pat_snap_550_label_size_v1). Only PASS items get a label (Dan: no FAIL stickers; printRecordLabel and PAT_LABEL_PREVIEW refuse FAIL records, and Save & Print is hidden when not OK). The label shows PASS in a black bar, Asset ID, "T: <test date>", "R: <retest date>" and a QR code (qrcode-generator 1.4.4 from cdnjs). The QR holds only PAT ID | tested | retest, dates as DDMMYY (labelQrText), e.g. "DP-012|031226|031227" (Dan, Dec 2026, modelled on another company's labels). Everything else (readings, tester, asset tag, description) is in the app and the Sheet, found by PAT ID: the sticker is on the item and only passes get labels. Highest error correction (QR_EC = 'H'): 29 squares, 5 dots each on 40×30 and 4 on 40×20 (about 18 / 14.5 mm). labelQr falls back to low only if H would make squares under 3 dots (a very long PAT ID). No name on the label itself (Dan). Retest: "Retest in" on the check screen (#inputRetestMonths: 3/6/12/24/48 months, remembered in pat_snap_550_retest_months_v1, 12 the first time); records get retestMonths and retestDate (dd/mm/yyyy, retestDateFrom clamps month ends, e.g. 31 Jan + 1 month = 28 Feb). Shown on log cards, report and CSV. Printing happens from "Save & Print" on the check screen (connects first if needed), "Label" in the Results Log (preview + Print) and "Test label". A plain Save never prints. The check screen shows a live label preview. Previews without a printer: window.PAT_LABEL_PREVIEW(record, size).

Google Sheet sync (initGoogleSync / syncNow / runSync; More options → "Google Sheet backup"): Google Identity Services token client (accounts.google.com/gsi/client), scope drive.file, client ID pasted by the user (pat_snap_550_gclient_id_v1). Creates or finds Drive folder "PAT Snap 550" with a "Photos" subfolder and a Sheet "PAT Snap 550 Register", tab "Register". Columns are GSHEET_COLUMNS (layout 2, Dec 2026), in the paper record's order with the technical ones last: PAT ID, Asset Tag, Description, Location, Voltage, Watts or Amps ("3000 W"), Class, Plug, Cable, Casing, Visual, Fuse (A), Correct Fuse, Earth, Earth Limit (worked out), Cable Size, Cable Length, Insulation, Test Voltage, Polarity, Comments, OK to Use, Failed Step, Tested By, Instrument Serial, Calibrated Until, Date, Time, Retest (months), Retest Due (worked out), Method, Photo, Record ID, Timestamp, Updated. Each column has out(record) and, unless worked out, read(cell) → the fields it sets; rows are matched by Record ID (GCOL lookups, never fixed positions). Written with valueInputOption RAW so readings stay as typed. Add new columns at the END and bump GSHEET_HEADER_VERSION (row 1 is rewritten). Reordering needs a new GSHEET_LAYOUT: ensureSheet never reads a Sheet whose first heading isn't "PAT ID" (layout 1 started with Record ID; reading it with the new columns would pull every row as an edit). It renames such a Sheet "PAT Snap 550 Register (old layout)", leaves it untouched, and finds or creates a fresh Sheet that gets every result from the phone. A Sheet deleted or binned in Drive is replaced the same way (liveSheetId). When a Sheet edit is pulled, Retest Due is recalculated and the worked-out cells rewritten. A result counts as from before the step flow when it has no plugOk answer (a pulled row may carry plugOk ''), so check !rec.plugOk, never 'plugOk' in rec. Records save locally first; each record has updatedAt, syncedAt and photoFileId. A sync uploads missing photos, pushes new rows (append) and edited rows (updatedAt > syncedAt), takes edits made in the Sheet for rows not changed locally, adds rows from other phones, and deletes rows deleted in the app (tombstones in pat_snap_550_gdeleted_v1; photos trashed). Rows deleted in the Sheet are re-added (never lose a result). Auto-syncs after save/edit/delete, on going online and on returning to the app, but only with a valid token; sign-in popups only come from a tap (Sign in & sync, or the ☁ pill on the Results Log). Tokens last ~1 hour. Clear All clears the phone only and disconnects sync. Test: tests/sheet-sync.js fakes Drive and Sheets in memory (old-layout Sheet set aside and replaced, new column order, idle sync writes nothing, Sheet edits pulled back, deleted Sheet recreated). Not done yet: the step fields are not in the CSV or print report.

Saving (handleSaveVerifiedRecord): every step up to the first fail must be answered; later steps save as 'Not tested'. Record fields added by the step flow: ratedVoltage, rating, ratingUnit, plugOk, cableOk, casingOk, fuseRating, fuseOk (PASS / FAIL / Not tested), failedStep (e.g. "Cable"), testMethod (photo / manual), markedNotOk. visualCheck is derived (PASS only if plug, cable and casing passed); status = OK to use (PASS/FAIL). No reading is ever defaulted. Log cards show the steps (recordStepsHtml) for records that have plugOk; older records show "—" / their Visual Check.

Editing: each Results Log card has Edit (openRecordForEdit), which opens the same steps pre-filled on step 1 with clickable step tabs; saving updates the record in place (state.editingRecordId). Changing a pass to a fail marks later steps 'Not tested'; a fail changed to a pass needs the skipped steps answered. Records saved before the step flow (no plugOk) are "legacy": their blank plug/cable/casing are allowed.

Tests: headless Playwright scripts (playwright-core driving the installed Chrome) in the session scratchpad tests/ folder; runall.sh runs every *.js except helpers.js. window.PAT_INTERNALS exposes labelQrText, fuseHint, initialsOf, itemOutcome, retestDateFrom, earthLimitFor, STEPS and item() for them. Example photos used to live in "example pictures/": run them through the real app via #filePhotoInput and compare the "Scanner read" tiles against each photo.

3. Coding Conventions & Guardrails for Agents

When modifying or extending this codebase, follow these rules:

Maintain Single-File Portability (unless explicitly asked to split):

Keep index.html runnable directly in a browser or Claude Artifact without requiring Node/npm bundlers, unless the user explicitly asks to migrate to Vite/React/PWA.

Preserve DOM ID Integrity:

Every element referenced in const dom = { ... } must exist in the HTML with the exact id. Never remove or rename an HTML id without updating dom and its event listeners.

Protect Reading Accuracy:

Never let a missed reading fall back to a fake value — leave it blank and flag it. Do not bring back an offline OCR reader without asking Dan.

Mobile Field Ergonomics:

Keep touch targets large (py-3 / py-3.5+), maintain high-contrast dark-mode slate/yellow styling for outdoor/plant-room visibility, and never use native window.alert() or window.confirm() (use showToast() and showConfirmDialog()).

UK PAT Domain Accuracy:

Default date formatting is en-GB (DD/MM/YYYY).

Class II appliances must default Earth Bond Continuity to N/A and Lead Polarity to N/A.

Any fail at any step (plug, cable, casing, fuse, PAT test) ends the item as not OK to use; a fail can never be overridden to OK. The engineer can still mark an all-pass item not OK, with a comment.

4. Suggested Next Enhancements

If the user asks what to build next, good high-value additions include:

PWA / Service Worker + IndexedDB: Cache the app for offline use (readings are typed in when there's no signal).

Configurable Pass/Fail Threshold Warnings: Highlight Earth Bond readings above 0.1 Ω + R_lead or Insulation below 1.0 MΩ (Class I) / 2.0 MΩ (Class II) per IET CoP 5th Edition limits.

Client / Site Metadata Header: Store Client Name, Site Address, Engineer Name, and Instrument Serial Number for the PDF/CSV register header.
