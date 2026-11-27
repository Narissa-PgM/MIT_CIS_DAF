# Latest edition: 30 targeted committee checks passed

See COMMITTEE_QA.md. Original treasury scenario results were identical to prior edition. Historical QA below.

---

# Prior-version smoke-test history

For the new treasury extension and fresh test results, see [TREASURY_QA.md](TREASURY_QA.md). Earlier results below were carried forward as historical evidence, not rerun in their entirety.

# Smoke test

Chromium headless; HTML loaded via set_content. Not a deployed GitHub test.

- PASS · Initial JS execution
- PASS · 360px overview no horizontal overflow
- PASS · 360px cis no horizontal overflow
- PASS · 360px model no horizontal overflow
- PASS · 360px areas no horizontal overflow
- PASS · 360px control no horizontal overflow
- PASS · 360px portfolio no horizontal overflow
- PASS · 360px projects no horizontal overflow
- PASS · 360px analytics no horizontal overflow
- PASS · 360px ninety no horizontal overflow
- PASS · 360px evidence no horizontal overflow
- PASS · 390px overview no horizontal overflow
- PASS · 390px cis no horizontal overflow
- PASS · 390px model no horizontal overflow
- PASS · 390px areas no horizontal overflow
- PASS · 390px control no horizontal overflow
- PASS · 390px portfolio no horizontal overflow
- PASS · 390px projects no horizontal overflow
- PASS · 390px analytics no horizontal overflow
- PASS · 390px ninety no horizontal overflow
- PASS · 390px evidence no horizontal overflow
- PASS · 768px overview no horizontal overflow
- PASS · 768px cis no horizontal overflow
- PASS · 768px model no horizontal overflow
- PASS · 768px areas no horizontal overflow
- PASS · 768px control no horizontal overflow
- PASS · 768px portfolio no horizontal overflow
- PASS · 768px projects no horizontal overflow
- PASS · 768px analytics no horizontal overflow
- PASS · 768px ninety no horizontal overflow
- PASS · 768px evidence no horizontal overflow
- PASS · 1024px overview no horizontal overflow
- PASS · 1024px cis no horizontal overflow
- PASS · 1024px model no horizontal overflow
- PASS · 1024px areas no horizontal overflow
- PASS · 1024px control no horizontal overflow
- PASS · 1024px portfolio no horizontal overflow
- PASS · 1024px projects no horizontal overflow
- PASS · 1024px analytics no horizontal overflow
- PASS · 1024px ninety no horizontal overflow
- PASS · 1024px evidence no horizontal overflow
- PASS · 1440px overview no horizontal overflow
- PASS · 1440px cis no horizontal overflow
- PASS · 1440px model no horizontal overflow
- PASS · 1440px areas no horizontal overflow
- PASS · 1440px control no horizontal overflow
- PASS · 1440px portfolio no horizontal overflow
- PASS · 1440px projects no horizontal overflow
- PASS · 1440px analytics no horizontal overflow
- PASS · 1440px ninety no horizontal overflow
- PASS · 1440px evidence no horizontal overflow
- PASS · Hover below navigation: overview
- PASS · Hover below navigation: cis
- PASS · Hover below navigation: model
- PASS · Hover below navigation: areas
- PASS · Hover below navigation: control
- PASS · Hover below navigation: portfolio
- PASS · Hover below navigation: projects
- PASS · Hover below navigation: analytics
- PASS · Hover below navigation: ninety
- PASS · Hover below navigation: evidence
- PASS · Full index search
- PASS · Index navigation to capacity
- PASS · Role popup 1
- PASS · Role popup 2
- PASS · Role popup 3
- PASS · Role popup 4
- PASS · Role popup 5
- PASS · Role popup 6
- PASS · Service action changes hours
- PASS · Enlargement preserves inputs
- PASS · Proposal cost and F&A arithmetic
- PASS · Proposal readiness checks
- PASS · Insufficient review buffer blocks proposal
- PASS · Fund-specific deficit despite surplus
- PASS · Award closed horizon
- PASS · Release default HOLD
- PASS · Release evidence gate ready
- PASS · Variance blocks release
- PASS · MC closed FY equals fund balance
- PASS · Sequential gate blocks
- PASS · Gate revocation
- PASS · Calendar updates capacity month
- PASS · Calendar jumps to capacity
- PASS · CSV download
- PASS · No runtime errors
- PASS · Profile 360px no overflow
- PASS · Profile 390px no overflow
- PASS · Profile 768px no overflow
- PASS · Profile 1024px no overflow
- PASS · Profile 1440px no overflow
- PASS · Career popup 1
- PASS · Career popup 2
- PASS · Career popup 3
- PASS · Career popup 4
- PASS · Career popup 5
- PASS · Career popup 6
- PASS · No profile runtime errors
- PASS · index.html no duplicate IDs
- PASS · career-profile.html no duplicate IDs

Limits: source URLs were researched, not exhaustively click-tested. Physical devices, print, real data, full model validation, end-to-end deployed relative links and missing JD page 1 remain outstanding.


## Program register and fund tracking extension

- PASS · New registry initialization
- PASS · 71 unique directory entries
- PASS · Regional umbrella plus 25 entries, ETT deduplicated
- PASS · Seed umbrella plus 21 categories
- PASS · Registry search
- PASS · Program detail dialog
- PASS · Program detail to SWOT
- PASS · Unknown fund account displayed as unknown
- PASS · Eight synthetic accounts
- PASS · No stress deficit $32,000
- PASS · 10% stress deficit $57,200
- PASS · Edited SSP budget removes SSP deficit
- PASS · Aggregate exposure updates
- PASS · Risk drilldown reflects live edits
- PASS · Risk to account editor
- PASS · Missing required owner/evidence blocked
- PASS · New unknown account flagged HOLD
- PASS · Delete removes account
- PASS · Executive report connected to ledger
- PASS · Ledger CSV download
- PASS · Registry CSV download
- PASS · Nested detail in enlarged registry
- PASS · Nested dialog closes independently
- PASS · Registry restored after enlargement
- PASS · GMAF source status preserved in SWOT
- PASS · 360px programs no overflow
- PASS · 360px program-funds no overflow
- PASS · 360px program-risk no overflow
- PASS · 360px program-swot no overflow
- PASS · 360px report no overflow
- PASS · 390px programs no overflow
- PASS · 390px program-funds no overflow
- PASS · 390px program-risk no overflow
- PASS · 390px program-swot no overflow
- PASS · 390px report no overflow
- PASS · 768px programs no overflow
- PASS · 768px program-funds no overflow
- PASS · 768px program-risk no overflow
- PASS · 768px program-swot no overflow
- PASS · 768px report no overflow
- PASS · 1024px programs no overflow
- PASS · 1024px program-funds no overflow
- PASS · 1024px program-risk no overflow
- PASS · 1024px program-swot no overflow
- PASS · 1024px report no overflow
- PASS · 1440px programs no overflow
- PASS · 1440px program-funds no overflow
- PASS · 1440px program-risk no overflow
- PASS · 1440px program-swot no overflow
- PASS · 1440px report no overflow
- PASS · No runtime errors in new workflow: []

- PASS · Default main-directory view shows eleven entries
- PASS · GSF restrictions guidance appears for a seed account
- PASS · Disallowed cost sets fund disposition to HOLD

## Latest DAF operations edition

See [DAF_OPS_QA.md](DAF_OPS_QA.md) for 119/119 targeted browser checks and the separately verified two-page print brief. Previous test history remains in this file and TREASURY_QA.md; it is not a count of newly rerun tests.


## Presentation edition

See `VISUAL_QA.md` for 103/103 current targeted checks. This supersedes earlier decision wording and chart layout checks. Earlier regression reports are retained as historical records.


## Dashboard-first edition
See `DASHBOARD_QA.md`: 94 targeted checks, 55 panel/viewport combinations, initial treasury results unchanged. Existing detailed workspaces remain available.

## Role framework edition
102 targeted Chromium checks passed, including all 24 shortcuts, four framework views per role, keyboard tabs, five responsive widths, ROI arithmetic/reset, working exhibit navigation and unchanged treasury case outputs. See FRAMEWORK_QA.md. Live GitHub and complete historical regression are not verified.


## Operating coverage revision

88 targeted browser checks passed. Existing treasury scenarios unchanged; six opening signals and existing navigation retained. See OPERATING_QA.md for actual checks and scope.


## Final review edition

The Faculty Director report opens the fixed two-page PDF (not a dynamic report); the current live recommendation is labeled Recommended action and sentence case in the dashboard and detailed treasury memo. The representation workspace specifies quarterly review with the Faculty Director. No navigation tabs or financial calculations added/changed. Prior dashboard text-export tests are historical and superseded. See FINAL_REVIEW_QA.md.


## Brief alignment edition

Page 2 of the two-page executive brief now explicitly includes communications and external representation, and public and interdisciplinary programs. The PDF remains two US Letter pages and retains synthetic warnings. The interactive hub and career profile are unchanged. See BRIEF_ALIGNMENT_QA.md. Private resume and cover letter are available in the complete application package, not in the website ZIP. Verify proposed live GitHub links before submission.


## Portrait career-profile edition

The career profile is cloned from the supplied MIT Sloan design and tailored to MIT CIS DAF job 26157. Portrait embedded in HTML; no separate image file needed. Existing executive dashboard and brief unchanged. See PORTRAIT_PROFILE_QA.md. Public website archive only; private application documents unchanged.
