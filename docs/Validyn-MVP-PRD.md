# Validyn MVP — Product Requirements Document

## 1. Problem Statement

Manufacturers selling packaged products into the six US states with active EPR packaging laws (California, Colorado, Oregon, Maine, Minnesota, Maryland) must file annual reports detailing packaging material weights sold per state. Filing requires cross-referencing SKU-level sales data with packaging bills of materials, then applying state-specific material categories, exemptions, and reporting structures.

Today, Validyn's consultants do this manually in spreadsheets at ~10 hours per client. The process doesn't scale, and manufacturers can't verify the numbers they're submitting under penalty of $5,000-$25,000/day.

The MVP takes two CSV uploads (sales + packaging), runs the calculations, and generates downloadable PDF reports per state. Each PDF mirrors that state's CAA Producer Portal data structure so consultants can cross-reference when entering data into the portal. The PDFs are verification and audit documents, not submission documents — all six states file through CAA's online portal.

## 2. Goals

- Reduce consultant time per client from 10 hours to 2-3 hours within the May 2026 filing cycle
- Generate accurate, state-specific PDF reports from two CSV inputs for all six states
- Retain 100% of current 5 clients through the first filing cycle
- Ship by May 1, 2026 (4-week build, starting April 7)

## 3. Non-Goals

- Direct submission to CAA portal
- Fee estimation or optimization recommendations
- Inline editing of calculated values
- ERP integrations (CSV upload only)
- Mobile interface
- Admin panel for exemption rules (backend file, maintained by Validyn)
- SSO (standard login + 2FA)
- Washington state (enacted, no May 2026 filing)
- Predictive analytics

## 4. Users & Use Cases

### Primary: Compliance Manager (Manufacturer)

Dana manages environmental compliance at a mid-size consumer goods company selling into five of six EPR states. She exports a sales file from the ERP and a packaging file from the engineering team. She uploads both, maps columns to the required fields, reviews material weights by state, checks the analysis tab for anomalies, and downloads five PDFs. Each mirrors the CAA portal for that state. Previously she paid $150K/year to a consultant and couldn't explain a single number to her VP of Sustainability.

### Secondary: Validyn Consultant

Elliot builds these calculations manually for five clients. With the tool, he uploads client files, reviews SKU matching and exemptions, drills into the numbers to QA, generates PDFs, then enters data into the CAA portal using the PDFs as reference. The tool replaces his spreadsheet workflow, not his expertise.

### Filing Cycle Workflow

Elliot uploads data per client, QAs in the tool, gives the client access to review and download. He enters data into the CAA portal using the PDFs. Over time, clients upload their own data; Elliot's role shifts to final review.

## 5. User Stories

### Must-Have

| ID | Story | Notes |
|----|-------|-------|
| US-1 | As a consultant, I want to upload a sales CSV and packaging CSV and map columns to required fields so I don't need to reformat files before uploading. | Manual dropdown mapping. Required sales fields: SKU, state, units sold. Required packaging fields: SKU, component name, material, weight, resin type, PCR content (resin and PCR required for California reporting). See Section 10 for format variability the mapper must handle. |
| US-2 | As a consultant, I want the system to match SKUs between files automatically and flag mismatches. | Unmatched SKUs must be acknowledged before calculations proceed. |
| US-3 | As a consultant, I want state-specific exemptions applied automatically so exempt materials are excluded. | Each rule specifies the state it applies in. Rules maintained in backend file by Validyn. |
| US-4 | As a compliance manager, I want a data table showing total weight per material per state so I can verify before filing. | Only states with sales appear. Pro-rated national sales flagged as such. |
| US-5 | As a compliance manager, I want to click any cell and see contributing SKUs, units, and weights. | Traceability chain: report category > mapped material > component > sale > SKU. |
| US-6 | As a consultant, I want to generate a PDF per state mirroring that state's CAA portal data structure. | Six templates required (all clients distribute nationally). See Section 9 for per-state structure and build order. |
| US-7 | As a compliance manager, I want a visual breakdown of material weights by state to spot anomalies. | Stacked bar chart: x-axis = state, y-axis = weight, segments = material type. |
| US-8 | As a consultant, I want to upload and generate reports on behalf of a client. | Consultant selects client from list, operates in that client's context. |
| US-9 | As a compliance manager, I want to log in, review calculations, and download reports. | Read-only. Client sees only their own data (data isolation enforced). |

### Should-Have

| ID | Story |
|----|-------|
| US-10 | Exemption audit trail: which rules applied, to which SKUs, under which state rule. |
| US-11 | SKU mismatch resolution: clear summary with ability to resolve gaps before calculations run. |

### Nice-to-Have

| ID | Story |
|----|-------|
| US-12 | Upload version history with ability to revert. |
| US-13 | Custom exemptions: manually mark SKUs/categories as exempt for specific states. |

### Cut line

If behind schedule, cut in this order: US-13, US-12, US-11, US-10, US-7. The analysis tab (US-7) is the first must-have to drop. PDF generation (US-6) and the review table (US-4/US-5) are non-negotiable.

## 6. Acceptance Criteria

### US-1: CSV Upload with Column Mapping
- User uploads two CSVs; system reads headers and presents dropdown mapping interface
- User assigns source columns to required fields (sales: SKU, state, units; packaging: SKU, component name, material, weight per unit)
- Packaging CSV supports both wide format (Packaging 1 Name / Packaging 1 Material / Packaging 1 Wgt, Packaging 2...) and long format (one row per component)
- System validates mapped data and confirms row counts
- Unmappable required fields are flagged before processing
- New upload replaces previous for same filing period

### US-2: SKU Matching
- SKUs in both files matched automatically
- SKUs in sales but not packaging flagged as unmatched (and vice versa)
- User must acknowledge unmatched SKUs before calculations proceed

### US-4: Review Table
- Rows: packaging material types (mapped to state-specific categories)
- Columns: states where manufacturer has sales (no zero-value states)
- Exempted quantities excluded from totals
- National/pro-rated sales visually flagged (e.g., indicator or tooltip showing pro-rata allocation)

### US-5: Drill-Down
- Click any cell to see: contributing SKUs, units sold per SKU, packaging weight per unit, total weight contribution
- For pro-rated national sales, show the original units and the pro-rata percentage applied

### US-6: State PDF Reports
- Each PDF includes: company name, filing period, date generated, state-specific material breakdown mirroring CAA portal structure
- Generated only for states where manufacturer has sales
- **California:** 95 CMCs across 5 material classes, component/sub-component detail for plastics, resin type and PCR content sourced from the packaging CSV, plastic component count
- **Oregon:** 60 categories across 8 classes, weight by category, methodology notes field
- **Colorado:** 61 categories, weight by category, all categories listed including zero-weight rows
- **Maine:** ~50 types by base material, UPC references, recycled content, toxics certification, methodology description
- **Minnesota:** Aggregate weight by material type (paper, plastic, metal, glass), brand info
- **Maryland:** Aggregate weight by material type

### US-7: Analysis Tab
- Stacked bar chart: states on x-axis, weight on y-axis, material types as segments
- Table summary alongside chart showing totals per material per state

### US-8/US-9: Roles and Data Isolation
- Consultant: selects client from list, uploads/generates within client context
- Client: read-only access to own data only
- Data isolation: enforced per-client at the database level (tenant ID on every query, no cross-client joins)
- Consultant uploads visible to client on login

## 7. Risks & Assumptions

| Risk | Mitigation |
|------|-----------|
| **One developer, four weeks.** Any scope expansion threatens the May filing deadline. | Cut line defined in Section 5. All six templates required (clients distribute nationally). Build order: MN/MD > OR/CO > ME > CA. |
| **California PDF is 3-5x the complexity of other states.** 95 CMCs with nested component/sub-component structure vs. flat weight-by-category for others. | Treat CA as a separate workstream. Build MN/MD (simplest) first, then OR/CO, then ME, then CA. If CA slips, the other five still ship. |
| **Column mapping scope ambiguity.** Ranges from manual dropdowns (days) to auto-mapping with fuzzy matching (weeks). | MVP: manual dropdown mapping only. No auto-detection. |
| **Data isolation failure is business-ending.** Multi-tenant app with sensitive manufacturer data. | Enforce at database level: tenant ID on every query. No application-layer-only isolation. |
| **Material mapping accuracy.** If the org-material-to-state-category mapping is wrong, every number in every report is wrong. | Material mapping master maintained alongside exemption rules by Validyn. Elliot validates per client before PDFs are generated. |

| Assumption | If Wrong |
|------------|----------|
| Backend calculation engine works without additional development. | Build window shrinks from 4 weeks to 2-3. Re-scope immediately. |
| Exemption rules are current for all six states. | Filing errors. Elliot must validate before May 1 launch. |
| CAA portal data structures are stable for May 2026 cycle. | PDF templates need rework mid-cycle. Low probability. |
| MN and MD simplified reports stay simple (aggregate weight by type). | Additional template complexity for these states. |

## 8. Open Questions

| # | Question | Owner | Deadline |
|---|----------|-------|----------|
| 1 | Exact field-level specs for each state's CAA portal. Gated behind CAA's Participant Producer Agreement. Elliot needs to extract these or attend the April 21 CAA workshop. | Elliot | April 14 (before dev starts PDF templates) |
| 2 | Are the exemption rules and material mapping master codified in the backend, and validated for all six states? | Elliot | April 11 |


## 9. State-Specific PDF Structures

Reports generated only for states with sales data. Each mirrors the CAA portal for that state.

| State | Law | Categories | Structure | Unique Fields | Complexity |
|-------|-----|-----------|-----------|---------------|------------|
| **California** | SB 54 | 95 CMCs, 5 classes | Component/sub-component, nested by resin type and form | Plastic component count, PCR %, recyclability/compostability per CMC | High |
| **Oregon** | SB 582 | 60 categories, 8 classes | Weight by category (flat) | Methodology notes | Medium |
| **Colorado** | HB 22-1355 | 61 categories | Weight by category (flat), all categories listed | Eco-modulated fees (calculated by CAA, not tool) | Medium |
| **Maine** | LD 1541-A | ~50 types | Weight by base material type | UPCs, recycled content, toxics cert, methodology | Medium-High |
| **Minnesota** | HF 3911 | Aggregate | Weight by material type (4 types) | Brand info, methodology | Low |
| **Maryland** | SB 901 | Aggregate | Weight by material type | None beyond weight | Low |

All 5 clients distribute nationally, so all six templates are required. **Build order:** Minnesota/Maryland (low) > Oregon/Colorado (medium) > Maine (medium-high) > California (high).

## 10. Sample Data & Backend Pipeline

Reference implementation at `Context/Sample Validyn Data/` using fictional client "Larkin & Co" (DTC apparel, 102 SKUs, Colorado filing).

### Input Format Examples

**Sales CSV** (1,370 rows): `Invoice #, Item Code, Qty Shipped, Ship Date, Ship-To State, Revenue ($), Sales Channel, Customer Name`. Format quirks the column mapper must handle: full state names ("Colorado" not "CO"), currency formatting ("$96,628.24"), comma-separated quantities ("1,300"), national sales as "United States."

**Packaging CSV** (102 rows, wide format): `Item Code, Product Name, Category, ..., Packaging 1 Name, Packaging 1 Material, Packaging 1 Wgt (lbs), Packaging 2 Name, ...` up to 4 components. Org-specific material names (e.g., "LDPE Film", "Printed Poly Film").

### Pipeline (4 steps)

1. **Filter & pro-rate sales.** Direct state sales pass through. National sales pro-rated by population share (CO = 1.742%). Other states discarded. 1,370 rows > 885 in-scope.
2. **Apply exemptions.** Each sale checked against state rules. Larkin in CO: no exemptions (all consumer apparel packaging reportable). Tagged with is_exempt flag and reasoning.
3. **Map materials & explode components.** Each sale joined with packaging file, producing ~3.9 component rows per sale (885 > 3,480). Org materials mapped to jurisdiction-specific reporting categories. Same org material maps differently by state.
4. **Aggregate & report.** Component rows aggregated by reporting category. Weight = units x weight/unit. Fees = weight x rate. All state categories listed (zero-weight included). Audit trail preserved.

### Colorado Output Summary

| Category | Weight (lbs) | Fee | % of Fees |
|---|---|---|---|
| Plastic Laminates (poly mailers) | 35,920 | $26,581 | 53.7% |
| Corrugated Cardboard | 147,514 | $11,801 | 23.9% |
| HDPE/LDPE Flexible (polybags) | 16,915 | $8,119 | 16.4% |
| Other Paper (tissue) | 14,101 | $1,833 | 3.7% |
| Paperboard (hangtags, boxes) | 13,933 | $1,115 | 2.3% |
| Paper Small Format (stickers) | 34 | $8 | <0.1% |
| **Total** | **228,416** | **$49,456** | |

### Key Engineering Considerations from Sample Data

1. **Wide vs. long packaging formats.** Sample uses wide (Packaging 1-4 columns). Some ERPs export long (one row per component). Column mapper must handle both.
2. **National sales pro-rating.** Backend handles this, but the review table (US-4) and drill-down (US-5) must surface the pro-rata flag and original units.
3. **Per-jurisdiction material mapping.** "LDPE Film" maps to different categories and fee rates in CO vs. OR vs. CA. The mapping master is per-state.
4. **Zero-weight categories.** State reports include all reporting categories, not just those with data.
5. **Audit trail depth.** Every report number traces: category > mapped material > component > sale > SKU. This chain powers the drill-down (US-5).

## 11. Success Metrics

### Leading (first 2 weeks post-launch)

| Metric | Target | Measurement |
|--------|--------|-------------|
| Client access | All 5 clients log in and access data | Application logs |
| Consultant time per client | < 4 hours | Time tracked in tool (upload-to-PDF-download duration) |
| Data isolation | Zero incidents | Automated test suite + manual audit |
| PDF downloads | All 5 clients download at least one report | Application logs |

### Lagging (after May filing cycle)

| Metric | Target | Measurement |
|--------|--------|-------------|
| Client retention | 100% (5/5 renew) | Contract renewal |
| Consultant time per client | 2-3 hours by second cycle | Tool-tracked duration |
| Filing errors from tool | Zero | Post-filing audit |
| Client confidence in calculations | 4+ out of 5 | Post-filing survey (5 questions, administered by Elliot) |
| New client capacity | Track number onboarded without adding headcount | Operational metric |

---

**Before sharing with engineering:** Resolve open questions 1-2 in Section 8. Question 1 (CAA portal field-level specs) is blocking for PDF template development.
