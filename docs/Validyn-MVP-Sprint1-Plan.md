# Validyn MVP — Sprint 1 Plan

**Sprint duration:** April 7 - May 1, 2026 (4 weeks, 20 working days)
**Team:** 1 full-time developer
**Source:** [Validyn-MVP-PRD.md](Validyn-MVP-PRD.md)
**Existing state:** Backend calculation engine working. Frontend prototype exists (auth, CSV upload, data display) but needs restructuring into a guided workflow. PDF generation exists for Colorado only.

---

## Sprint Goal

All 5 clients can log in, upload CSVs (or have Validyn upload on their behalf), review calculations with drill-down traceability, view the analysis tab, and download state-specific PDF reports for all six EPR states before May filing deadlines.

---

## Week 1 (April 7-11): Upload Flow + Column Mapping

The highest-risk new feature. Without this, no data gets into the system from variable ERP formats.

| Day | Task | Acceptance | Blocked By |
|-----|------|------------|------------|
| Mon 7 | Define required field schema for both CSVs. Sales: SKU, state, units. Packaging: SKU, component name, material, weight, resin type, PCR content. Document which fields are required vs. optional. | Written schema checked into repo | None |
| Mon 7 | Restructure app navigation into guided flow: Upload > Match > Review > Analysis > Reports | User can click through all steps in sequence with completion indicators | None |
| Tue 8 | Build column mapping UI for sales CSV. Manual dropdown: user assigns source columns to required fields. | User uploads a sales CSV, sees column headers, maps each to a required field via dropdown | Schema from Day 1 |
| Wed 9 | Build column mapping UI for packaging CSV. Handle both wide format (Packaging 1-4 columns) and long format (one row per component). | User uploads packaging CSV in either format, maps columns correctly | Schema from Day 1 |
| Thu 10 | Wire mapped data into backend. Validate mapped fields, confirm row counts, flag unmappable required fields. Handle format normalization (full state names, currency formatting, comma-separated numbers). | Upload with Larkin sample data produces correct prepared_sales output matching existing pipeline | Column mapping UI |
| Fri 11 | Test with Larkin sample data end-to-end. Fix edge cases. New upload replaces previous for same filing period. | Full upload-to-calculation pipeline works with sample data through the new mapping interface | Backend wiring |

**Done when:** A consultant can upload the Larkin sample CSVs, map columns, and the backend produces correct calculations.

**Risk:** Wide vs. long packaging format detection. If this is harder than expected, ship wide-only (matches all current client data) and add long format support in Week 4.

---

## Week 2 (April 14-18): Review Table, Drill-Down, SKU Matching

The core value screens. This is where clients verify their numbers.

| Day | Task | Acceptance | Blocked By |
|-----|------|------------|------------|
| Mon 14 | Build SKU matching screen. Auto-match SKUs between files, flag unmatched. User must acknowledge mismatches before proceeding. | Matched/unmatched counts displayed. User can acknowledge and proceed. | Upload flow (Week 1) |
| Tue 15 | Build review data table. Rows = material types (mapped to state categories). Columns = states with sales only. Exempted quantities excluded. | Table renders correctly with Larkin sample data for Colorado | SKU matching |
| Wed 16 | Add pro-rated national sales flagging to review table (tooltip or indicator showing pro-rata allocation and original units). | Pro-rated rows visually distinct from direct sales rows | Review table |
| Thu 17 | Build cell drill-down. Click any cell to see: contributing SKUs, units sold, weight per unit, total weight. For pro-rated sales, show original units and percentage. | Drill into 5+ cells on Larkin data, every number traces to source SKU | Review table |
| Fri 18 | Test review table and drill-down with real client data (at least 2 clients). Fix display bugs. | Two clients' data renders correctly in review table with accurate drill-down | Client data loaded |

**Done when:** A consultant can review a client's full calculation table and trace any number back to source SKUs.

**Dependency:** Open Question #1 (CAA portal field specs) must be resolved by start of Week 2 for PDF template work in Week 3. Elliot's deadline: April 14.

---

## Week 3 (April 21-25): PDF Templates + Analysis Tab

Six PDF templates, built in complexity order. Analysis tab ships this week.

| Day | Task | Acceptance | Blocked By |
|-----|------|------------|------------|
| Mon 21 | Build PDF templates for Minnesota and Maryland (simplest: aggregate weight by material type). | Generated PDFs for MN and MD match CAA portal data structure. Include company name, filing period, date, material breakdown. | CAA field specs (OQ #1) |
| Tue 22 | Build PDF templates for Oregon and Colorado (medium: ~60 categories, weight by category, all categories listed including zero-weight rows). | Generated PDFs for OR and CO match CAA portal structure. CO includes all 61 categories. | CAA field specs |
| Wed 23 | Build PDF template for Maine (medium-high: ~50 types, UPC references, recycled content, toxics cert, methodology). | Generated PDF for ME matches CAA portal structure with all required fields populated | CAA field specs |
| Thu 24 | Build PDF template for California (high: 95 CMCs, 5 classes, component/sub-component nesting, resin type, PCR content, plastic component count). | Generated PDF for CA matches CAA portal structure. Component-level detail renders cleanly. | CAA field specs + resin/PCR data in packaging CSV |
| Fri 25 | Build analysis tab. Stacked bar chart: states on x-axis, weight on y-axis, material types as segments. Table summary alongside chart. | Analysis tab renders for Larkin data. Chart and table show correct totals per material per state. | Review table data |

**Done when:** All six PDF templates generate correctly from sample data. Analysis tab displays material weights by state graphically.

**Risk:** California template is the hardest single item in the sprint. If it slips, the other five PDFs and the analysis tab still ship. CA can be finished in Week 4 buffer time.

**Cut line reminder:** If behind schedule, analysis tab (US-7) drops before any PDF template.

---

## Week 4 (April 28 - May 1): QA, Client Validation, Launch

No new features. Stabilize, validate, ship.

| Day | Task | Acceptance | Blocked By |
|-----|------|------------|------------|
| Mon 28 | Load and validate data for all 5 clients. Upload via column mapping flow. Verify SKU matching and exemption application per client. | All 5 clients' data loaded and processed without errors | Upload + mapping flow |
| Tue 29 | Walk through each client's review table. Verify: numbers match what would have been delivered manually, exemptions correct, drill-down traces accurately. Fix bugs. | Elliot confirms each client's numbers match expected output | Client data loaded |
| Wed 30 | Generate all PDF reports for all 5 clients across all 6 states. Verify each PDF matches CAA portal structure. Fix formatting issues. | 30 PDFs generated (5 clients x 6 states), Elliot validates a sample from each state | PDF templates |
| Thu 1 | Deploy. Set up client accounts (consultant + client roles). Data isolation audit: verify no cross-client data leakage. Prepare client access instructions. | All 5 clients can log in. Automated + manual data isolation check passes. | All of the above |

**Done when:** All 5 clients can log in, review their data, view the analysis tab, and download their state-specific PDFs. Elliot has validated every client's numbers.

---

## Dependencies & Blockers

| Dependency | Owner | Needed By | Status |
|------------|-------|-----------|--------|
| CAA portal field-level specs for all 6 states | Elliot | April 14 (Week 2 start) | Open |
| Exemption rules validated for all 6 states in backend | Elliot | April 11 (end of Week 1) | Open |
| Material mapping master validated per state | Elliot | April 11 | Open |
| Real client data for at least 2 clients (testing) | Elliot | April 16 (Week 2 Wed) | Open |
| All 5 clients' data uploaded | Elliot | April 28 (Week 4 start) | Open |

---

## Daily Standup Checkpoints

At the end of each day, the developer should be able to answer:
1. Did today's task meet its acceptance criteria?
2. Is anything blocking tomorrow's task?
3. Are we on track for this week's "done when" milestone?

If two consecutive days slip, trigger a scope conversation. Use the cut line from the PRD (Section 5): US-13, US-12, US-11, US-10, US-7 — in that order.

---

## What's Not in Sprint 1

These items from the PRD are explicitly deferred:

| Item | Why | When |
|------|-----|------|
| Upload version history (US-12) | Consultants control uploads for this cycle | Sprint 2 |
| Custom exemptions (US-13) | Consultants configure via backend | Sprint 2 |
| Exemption audit trail (US-10) | Should-have; consultants verify exemptions during data prep | Sprint 2 |
| SKU mismatch resolution UI (US-11) | Should-have; consultants resolve mismatches before client sees data | Sprint 2 |
| SSO | Standard login + 2FA sufficient for 5 clients | Sprint 2+ |
| Consultant/client role separation in UI | Manage access directly for 5 clients | Sprint 2 |
