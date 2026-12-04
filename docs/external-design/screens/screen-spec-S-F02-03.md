# Screen Spec: S-F02-03 View & Manage Ticket Wallet

| Field | Value |
| --- | --- |
| Screen ID | S-F02-03 |
| Screen name | View & Manage Ticket Wallet |
| Actor | Visitor / GenZ Customer |
| Priority | Must (screen-level; related FR priorities remain in W1/W4) |
| Feature | F-02 E-Ticketing & Park Operations |
| Activity diagrams | [AD-UC-02C](../../activity/AD-UC-02C.md), [AD-UC-02D](../../activity/AD-UC-02D.md) |
| Sequence diagram | [SD-UC-02 v1.1](../../use-case/SD-UC-02.md) — SEQ-UC02-C (C01–C26), SEQ-UC02-D (D01–D39, D15a–D15d) |
| Mockup images | `img/S-F02-03.png`, `img/S-F02-03-numbered.png`, state images (section 2) |
| Frame width | 390px (3x export: 1170px; minimum 375px) |
| Figma frame | `MySen App / F-02 Ticketing / S-F02-03` (target frame name) |
| Status | Revised specification — pending integration review |

## 1. Purpose

**Shown when:** the signed-in visitor opens My Tickets, or proceeds from Checkout after verified QR issuance. The screen shows visitor-owned tickets, receipt/order history and the manual refund request entry.

**The user leaves this screen when:** the visitor returns to `S-F02-01` to purchase more tickets, or returns to the previous screen. Receipt and refund interactions remain within `S-F02-03` as views/panels.

## 2. Mockup

![S-F02-03 default](img/S-F02-03.png)

**Numbered:** each marker matches column `#` in section 3 and the [team numbering convention](../ui-conventions.md#7-component-numbering-rules-for-screen-id-numberedpng). Elements 1–5 match the team map. Supplemental markers #6–#9 are documented in section 3 and illustrated in conditional numbered images; they do not change existing marker IDs.

| Default, numbered | Additional numbered state |
| --- | --- |
| ![S-F02-03 numbered](img/S-F02-03-numbered.png) | ![S-F02-03 refund review numbered](img/S-F02-03-refund-numbered.png) |

| State | Image | Numbered reference |
| --- | --- | --- |
| Default | [S-F02-03.png](img/S-F02-03.png) | [Numbered](img/S-F02-03-numbered.png) |
| Empty | [S-F02-03-empty.png](img/S-F02-03-empty.png) | Not required for this state; see default/conditional references |
| Loading | [S-F02-03-loading.png](img/S-F02-03-loading.png) | Not required for this state; see default/conditional references |
| Error | [S-F02-03-error.png](img/S-F02-03-error.png) | [Numbered](img/S-F02-03-error-numbered.png) |
| Success / confirmation | [S-F02-03-success.png](img/S-F02-03-success.png) | [Numbered](img/S-F02-03-success-numbered.png) |
| Used ticket | [S-F02-03-used.png](img/S-F02-03-used.png) | [Numbered](img/S-F02-03-used-numbered.png) |
| Expired ticket | [S-F02-03-expired.png](img/S-F02-03-expired.png) | [Numbered](img/S-F02-03-expired-numbered.png) |
| Order history & receipt entry | [S-F02-03-history.png](img/S-F02-03-history.png) | [Numbered](img/S-F02-03-history-numbered.png) |
| Purchase receipt | [S-F02-03-receipt.png](img/S-F02-03-receipt.png) | [Numbered](img/S-F02-03-receipt-numbered.png) |
| Refund request panel | [S-F02-03-refund.png](img/S-F02-03-refund.png) | [Numbered](img/S-F02-03-refund-numbered.png) |
| Refund reviewing | [S-F02-03-reviewing.png](img/S-F02-03-reviewing.png) | [Numbered](img/S-F02-03-reviewing-numbered.png) |
| Refund approved / provider pending | [S-F02-03-approved.png](img/S-F02-03-approved.png) | [Numbered](img/S-F02-03-approved-numbered.png) |
| Refund rejected | [S-F02-03-rejected.png](img/S-F02-03-rejected.png) | [Numbered](img/S-F02-03-rejected-numbered.png) |
| Refund not completed | [S-F02-03-refund-failed.png](img/S-F02-03-refund-failed.png) | [Numbered](img/S-F02-03-refund-failed-numbered.png) |
| Refund completed | [S-F02-03-refunded.png](img/S-F02-03-refunded.png) | [Numbered](img/S-F02-03-refunded-numbered.png) |
| Combo entitlement | [S-F02-03-combo.png](img/S-F02-03-combo.png) | [Numbered](img/S-F02-03-combo-numbered.png) |

The images are rendered from self-contained HTML sources in `html/` with the same base filename. All prices, dates, balances, references and ticket IDs shown are illustrative fixtures, not verified park data. QR artwork is deliberately non-scannable. No mockup performs a payment, refund or gate operation.

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
| --- | --- | --- | --- | --- | --- |
| 1 | Ticket status filter (Active / Used / Expired) | Filter tabs | Owned ticket grouping and current selected tab | Yes | Reflect authoritative ticket state; invalidated/refunded records are non-usable and may be shown in history or inactive grouping. |
| 2 | E-Ticket card | Card / details / state banner | `ticket.name`, `ticket.status`, park, order relation; linked combo entitlement description/reference when applicable | Yes when owned ticket exists | Only owner records; distinguish real-money purchased combo benefits from loyalty redemption. |
| 3 | Dynamic gate QR code | QR view | Backend-issued credential for selected ticket | Conditional | Render only issued, owned, valid ACTIVE ticket; do not expose usable QR for USED/EXPIRED/refunded/invalidated ticket. |
| 4 | Ticket ID & validity date | Text fields | `ticket.id` (TKT- plus six alphanumeric characters); validity date/window | Yes for ticket | Server-provided values; date dd/MM/yyyy; never invent validity from a mockup. |
| 5 | Brightness boost / Download ticket button | Secondary action | Download ticket/QR backup; brightness boost is optional only if device support is agreed | Conditional | Download only authorized record; usable QR restricted by current status; gate must verify server state. |
| 6 | Order history & receipts | Secondary action / history panel | Owned order ID, payment status, date, amount, refund review status, View receipt | Optional (FR-02-12; FR-02-10) | Ownership checked on every read; receipt data comes from stored PAID order. |
| 7 | Request refund review / Check refund status | Action / review panel | Owned eligible paid unused ticket, confirmation, review status refresh | Conditional | Eligibility and duplicate check performed by server; submit review only, not automatic refund; status refresh is read-only. |
| 8 | Refund decision & settlement status banner | State banner | Reviewing, approved/pending, rejected reason, verified refunded/failed; refund reference | Conditional | Approval and settlement are distinct; display only authoritative current state and no completion without verified refund. |
| 9 | Wallet header & back / browse navigation | Header / navigation | Wallet title, Back, Browse more tickets / Try again / Back to tickets | Yes | Navigate to existing route; retry loads wallet only; navigation does not alter tickets or refund state. |

**Numbering scope:** `#1–#5` follow the master map. `#6–#9` are proposed additions needed to document history/receipt, refund review, notification status and navigation without renumbering the existing map. Receipt download uses #5 or #6 as appropriate. The header is a shell; the #9 marker identifies its navigation group. The refunded fixture shows a non-usable record under the inactive group, not an ACTIVE ticket.

## 4. States

| State | What the user sees | Trigger |
| --- | --- | --- |
| Default | Owned active ticket, demo QR, validity, download, order history and eligible refund entry. | Owned active valid ticket loaded (C01–C12). |
| Empty | No tickets; order history entry and Browse tickets. | No owned tickets returned. |
| Loading | Skeletons, filter tabs, disabled loading action. | Wallet query in progress. |
| Error | Load failure with retry; no usable QR. | Ownership/data query fails or data unavailable. |
| Success / confirmation | Ticket available notice, valid issued QR and download. | Verified issuance and active/valid ticket confirmed. |
| Used ticket | Used tab, ticket details, QR unavailable. | Gate validation recorded USED (FR-02-05; SEQ-UC02-E). |
| Expired ticket | Expired tab, ticket details, QR unavailable. | Validity expired or credential is invalid. |
| Order history & receipt entry | Order summary, payment and refund review status; View receipt. | Visitor requests personal history (C21–C26). |
| Purchase receipt | Owned verified paid order, line items, discount, total, payment method and download action. | Visitor opens the receipt for a paid order (C15–C20). |
| Refund request panel | Ticket reference, manual-review notice, Send refund request and Keep ticket. | Visitor requests review for eligible owned paid unused ticket (D01–D04). |
| Refund reviewing | Request received with reference; Check refund status. | Request created in REVIEWING (D07–D10). |
| Refund approved / provider pending | Approval notice, reference and pending provider state; no claim that money was returned. | Manual approval persisted and notified (D15a–D15d; D22–D23). |
| Refund rejected | Rejection reason and current status; no refund initiated. | Manual rejection recorded and notified (D16–D21). |
| Refund not completed | Reference and non-completion message; status refresh without repeating the transaction. | Gateway failure or unresolved result (D34–D39). |
| Refund completed | Verified settlement and invalidated QR. | Verified gateway success and QR invalidation (D24–D33). |
| Combo entitlement | Active E-Ticket card and linked purchased meal entitlement. | Purchased combo vouchers issued once (B38a–B38b or B50a–B50b). |

## 5. Interactions and navigation

| # | Element | User action | System response | Goes to screen |
| --- | --- | --- | --- | --- |
| 1 | Wallet / header (#9) | Open My Tickets | Verify authenticated owner and retrieve ticket list (C01–C06). | S-F02-03; S-F00-01 if sign-in needed |
| 2 | Ticket status filter (#1) | Select Active, Used or Expired | Show records by authoritative state; invalidated records never appear usable. | Stays |
| 3 | E-Ticket card and QR (#2–#4) | Select ticket | Check ownership and current validity; return usable QR only when eligible (C07–C14). | Stays |
| 4 | Download ticket (#5) | Tap Download ticket | Read authorized receipt/backup data and current credential eligibility (C15–C20). | Stays |
| 5 | Order history & receipts (#6) | Tap history or View receipt | Fetch owned orders, payment and refund statuses; view receipt for verified paid order (C15–C26). | Stays |
| 6 | Request refund review (#7) | Open panel | Validate owner, paid and unused ticket eligibility; show review terms without guaranteeing approval. | Stays (panel) |
| 7 | Send refund request (#7) | Confirm request | Check duplicate/eligibility, persist REVIEWING and return reference (D01–D10). | Stays; reviewing or validation error |
| 8 | Keep ticket / Close panel (#7) | Cancel request confirmation | Close panel without submitting any transaction. | Stays |
| 9 | Check refund status (#7/#8) | Tap or reopen after notification | Read current server refund and ticket state. Approved is not Refunded; show rejection reason or reference as applicable. | Stays |
| 10 | Refund decision notification (#8) | Open notification or refresh Wallet | Retrieve recorded approval/rejection from FR-02-17; settlement updates are separate. | S-F02-03 |
| 11 | Browse more tickets / Back (#9) | Tap navigation | Navigate without changing records. | S-F02-01 or previous existing screen |
| 12 | Try again (#9) | Tap retry after load error | Fetch wallet again; do not initiate refund or payment. | Stays |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| --- | --- | --- |
| SR-001 | Authenticate and enforce ticket/order ownership on every list, detail, receipt, history and refund request. | FR-02-03, FR-02-12, FR-02-04; C01–C10, D01–D04 |
| SR-002 | Display ACTIVE, USED and EXPIRED ticket states and hide usable QR for invalidated/refunded, used or expired records. | FR-02-03; C11–C14 |
| SR-003 | Gate scanning—not viewing or downloading a QR—performs atomic ACTIVE-to-USED transition; UI status follows the authoritative backend. | FR-02-05; SEQ-UC02-E; AD-UC-02E |
| SR-004 | A receipt/QR backup is a record of verified purchase; any copied QR remains subject to central one-use validation. No new independent ticket is generated by download. | FR-02-10, FR-02-05; C15–C20 |
| SR-005 | A combo entitlement is tied to the paid order and issued once after successful payment; it is not a loyalty voucher exchanged for Xu. | FR-02-09; B38a–B38b, B50a–B50b; README §2 |
| SR-006 | Order History is read-only and displays only owned orders, payment status and refund review status. | FR-02-12; C21–C26 |
| SR-007 | Only eligible paid unused tickets may request manual refund review; reject duplicates; save REVIEWING, never promise automatic cash refund. | FR-02-04; BR-05; D01–D10 |
| SR-008 | Refund approval or rejection is a manual Staff/Admin decision; notification includes approval reference or rejection reason, independent of gateway settlement. | FR-02-17; D15a–D15d, D16–D21 |
| SR-009 | Trigger the refund only after authorized manual approval, via the original payment gateway; do not display completed/refunded until verified successful settlement and affected QR invalidation. | FR-02-04; D22–D33 |
| SR-010 | Pending, failed or unverifiable refund outcomes must not be represented as completed; status refresh does not initiate another financial operation. | FR-02-04, FR-02-17; D34–D39 |
| SR-011 | All ticket and refund status labels use explicit text and icon; empty/loading/error UI never displays a plausible usable credential. | UI Conventions §5; FR-02-03 |

## 7. Linked requirements

| FR ID | What this screen does for it |
| --- | --- |
| FR-02-03 | Owned ticket list, status filter and valid active QR display. |
| FR-02-04 | Visitor request and manual refund status entry; Staff/Admin review is performed in S-F06-01, outside this screen. |
| FR-02-05 | Related read-only boundary: displays USED after atomic gate validation; this is not the staff scanner. |
| FR-02-09 | Displays linked purchased entitlement when the owned ticket is a combo. |
| FR-02-10 | Displays receipt and authorized QR backup/download. |
| FR-02-12 | Displays personal order and refund history. |
| FR-02-17 | Shows refund decision, reference or rejection reason; delivery via push/email is backend-driven. |

## 8. Responsive and accessibility notes

- Mobile frame: 390 × 844 CSS pixels; minimum supported viewport: 375px. Export images at 3x (1170 × 2532 pixels). Use vertical scrolling on smaller or content-heavy runtime screens; preserve a visible, unobstructed primary action.
- Use the tokens in [UI Conventions, section 6](../ui-conventions.md#6-design-tokens): primary `#00875A`, pressed `#006644`, surface `#F8FAFC`, card `#FFFFFF`, body `#334155`, muted `#64748B`, error background `#FEE2E2` and text `#991B1B`. Font stack: Be Vietnam Pro, Inter, Arial. Primary buttons are 48px high with 12px corners; screen padding 16px; card gap 12px; cards/banners use 16px corners; inputs use 8px corners.
- Interactive controls have a minimum 44 × 44 CSS-pixel target; use clear focus indicators and accessible names. Body text meets the 4.5:1 contrast requirement; status uses text and an icon as well as color. Announce status changes and validation errors through accessible live regions.
- Mockups use the English locale (all UI copy and documentation are English). `Xu` remains the product's named loyalty unit; money is displayed with the `VND` suffix and the shared dot grouping convention. Dates are `dd/MM/yyyy` and times use 24-hour format.
- Blue annotation circles are separate reader guides, not product components: 24px diameter, `#2563EB` fill and bold white 12px number. Repeated components use one reference marker per group.

## 9. Open questions

| # | Question | Blocking? | Status |
| --- | --- | --- | --- |
| 1 | What are refund request window, partial/full refund conditions and required reason fields? | Yes for implementation | W1 requires eligibility and manual approval; no additional policy is introduced. |
| 2 | What is the final UI grouping for refunded/invalidated tickets? | No | Use explicit non-usable status and history/inactive group; never return valid QR. |
| 3 | Should brightness boost be implemented on supported devices? | No | The master row permits Download ticket; no device brightness permission is assumed. |
| 4 | Can supplemental inventory markers #6–#9 be added to the team numbering map? | No | Proposed additions after #1–#5 preserve the master IDs and cover W1/SD/AD actions; Integrator approval pending. |

---

## Completion checklist

- [x] Default and state mockups are separate PNG files at the specified frame width and 3x scale.
- [x] Default annotated image exists; numbered elements map to the inventory and conditional states have separate numbered references where needed.
- [x] Each displayed control/data group is documented; system chrome is not a functional control.
- [x] Design colors use the shared token palette (annotation blue is the documented exception).
- [x] Input/control validation and all five required UI states are defined.
- [x] Navigation uses existing screen IDs or a documented external provider handoff.
- [x] Linked requirements and message ranges are checked against W1 and SD-UC-02 v1.1; actions are traced to the relevant AD.
- [ ] Team Figma import and review completed.
- [ ] Repository integration reviewed (including shared screen inventory and numbering additions, where applicable).
