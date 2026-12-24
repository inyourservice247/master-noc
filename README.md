# Master NOC dashboard workflow

[GitHub repository](https://github.com/inyourservice247/master-noc) · [Dashboard prototype](https://inyourservice247.github.io/master-noc/) · [Editable Word workflow](https://inyourservice247.github.io/master-noc/Dashboard-Workflow.docx)

Open the dashboard prototype in your browser without signing in. For offline use, download Dashboard.html. The prototype runs offline with 44 fictional applications. It does not connect to CDSCO or office records.

![Expanded dashboard](Dashboard.png)

## 01   Open the dashboard
On launch, load accessible companies and saved application records. Calculate pending days, remaining quantities, counts and priorities. Open Needs attention and restore the previous sidebar preference. In production, display the time of the last successful portal check. Opening the dashboard should not initiate a portal session.

## 02   Navigate and search
Toggle the navy sidebar between labelled and icon-only views. Hover for names. Keep the current filters while resizing. The menu provides Dashboard, Applications, Tracking, Tools, Commercial and Settings.

![Collapsed dashboard](Dashboard-compact.png)

Choose All companies or an individual company. Search by product, company, case ID, file number or NOC number. Partial matches ignore case. Search includes completed cases. Add contract, invoice and Bill of Entry references when those fields are available.

## 03   Read the KPI cards
Count each Step 1 parent and Step 2 shipment once, even with multiple products. Each card shows the split by step. Click a card to filter the table. Company, step and date filters determine the card totals.

- Total cases — 44 applications, including drafts.
- Pending — 21 submitted applications awaiting a decision. Exclude drafts and rejections.
- Query raised — 5 pending applications requiring a reply.
- Query replied — 3 pending applications awaiting the authority’s response.
- Approved — 19 approvals, including downloaded NOCs.
- Rejected — 1 rejected application. Select the card to review rejections.

Both query counts are included in Pending. Three drafts remain outside these totals.

Step 2 rows identify their Step 1 parent. Select a shipment to see the linked cases and open either one in Applications.

## 04   Prioritize applications
Needs attention highlights work to act on. All applications includes historical and completed records. Show case ID, product, company, applied quantity, step, balance, pending days, reason and action. Selecting a row opens a preview. In production it should open the case workspace.

Prioritize unanswered queries, rejections, pending decisions and replies under review, incomplete documents, ready submissions, approvals awaiting download and Step 1 balances available for a shipment. Sort older cases first within each group.

- Query raised → Reply. Review the request, attach supporting documents and confirm the portal reply before recording Replied.
- Rejected → View reason. Inspect the rejection notice.
- Awaiting approval or query replied → Check status. Look up the exact application file number.
- Documents missing → Prepare. Open the case checklist.
- Ready to apply → Apply. Review the application before submission.
- Approved → Download. Save the NOC to the matching case.
- Downloaded → View NOC. Open the saved PDF.
- Approved parent with available balance → Create Step 2. Preselect the parent.
- Completed → View case. Show the application history.

## 05   Calculate pending days
Count calendar days from submission through today. A same-day submission shows zero. Replying to a query preserves the original submission date. Highlight delays over seven days. Show a dash for drafts and final decisions.

## 06   Calculate remaining quantity
Proposed default — use split view. For each product under an approved parent, subtract approved Step 2 quantities and quantities reserved by submitted Step 2 applications. Retain reservations during queries. Release them on rejection or cancellation. Drafts reserve nothing.

Case 29.1 — Citric Acid. The parent approval covers 6,000 kg. A shipment of 2,000 kg is under query. Split view shows 4,000 available, 2,000 pending and 6,000 total. Deduct on submission shows 4,000 / 6,000. Deduct on approval shows 6,000 / 6,000.

Confirm the reservation rule before implementation. Recheck the available balance before submitting a shipment. When a pending shipment is approved, move its quantity from pending to approved without deducting it twice.

## 07   Filter and act
Combine company, step, reason, age over 3, 7, 15 or 30 days, date period and available balance. Reset restores the default list. The prototype supports all dates, seven days and thirty days. Custom dates and broader column sorting are planned.

New case should offer Step 1 or Step 2. Check status should support all pending applications, selected records or a company. Tools should provide E-Waybill, Label Editor, Reconciliation, Stamping, Blur Text and Memo.

## 08   Refresh and verify
After creation, editing, submission, status changes, query replies, downloads or shipment changes, save the result and recompute affected cards, rows, actions and balances. Preserve existing information when a portal check fails.

Test with Case 29.1. Filter Query raised, search Citric Acid, compare the three balances and toggle the sidebar. Reload to confirm the sidebar preference. Reset and verify the original totals.

## Prototype scope
Search, filters, quantity comparisons, pagination, case previews and menu collapse work with sample records. Portal actions, case creation, tools and the other modules are previews. Financial and customs tracking are outside version 1.
