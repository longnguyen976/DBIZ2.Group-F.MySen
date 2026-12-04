# Screen Spec: S-F02-02 Ticket Checkout & Payment

| Field | Value |
| --- | --- |
| Screen ID | S-F02-02 |
| Screen name | Ticket Checkout & Payment |
| Actor | Visitor / GenZ Customer |
| Priority | Must (screen-level; related FR priorities remain in W1/W4) |
| Feature | F-02 E-Ticketing & Park Operations |
| Activity diagrams | [AD-UC-02B](../../activity/AD-UC-02B.md) |
| Sequence diagram | [SD-UC-02 v1.1](../../use-case/SD-UC-02.md) — SEQ-UC02-B (B01–B69, including B38a–B38b and B50a–B50b) |
| Mockup images | `img/S-F02-02.png`, `img/S-F02-02-numbered.png`, state images (section 2) |
| Frame width | 390px (3x export: 1170px; minimum 375px) |
| Figma frame | `MySen App / F-02 Ticketing / S-F02-02` (target frame name) |
| Status | Revised specification — pending integration review |

## 1. Purpose

**Shown when:** a visitor continues with a valid catalogue selection, or returns from the original payment provider to view the current order and payment status. A signed-in session is required to create the Order.

**The user leaves this screen when:** the visitor returns to `S-F02-01`, authenticates at `S-F00-01` if required, opens the chosen external payment provider, or opens `S-F02-03` only when issued ticket records are available.

## 2. Mockup

![S-F02-02 default](img/S-F02-02.png)

**Numbered:** each marker matches column `#` in section 3 and the [team numbering convention](../ui-conventions.md#7-component-numbering-rules-for-screen-id-numberedpng). The master map is preserved exactly: elements 1–5. The pending and result images show the same component IDs in their state-dependent roles.

| Default, numbered | Additional numbered state |
| --- | --- |
| ![S-F02-02 numbered](img/S-F02-02-numbered.png) | ![S-F02-02 pending payment numbered](img/S-F02-02-pending-numbered.png) |

| State | Image | Numbered reference |
| --- | --- | --- |
| Default / Review | [S-F02-02.png](img/S-F02-02.png) | [Numbered](img/S-F02-02-numbered.png) |
| Empty | [S-F02-02-empty.png](img/S-F02-02-empty.png) | [Numbered](img/S-F02-02-empty-numbered.png) |
| Loading / Verifying | [S-F02-02-loading.png](img/S-F02-02-loading.png) | Not required for this state; see default/conditional references |
| Error / Payment not completed | [S-F02-02-error.png](img/S-F02-02-error.png) | [Numbered](img/S-F02-02-error-numbered.png) |
| Success / confirmation | [S-F02-02-success.png](img/S-F02-02-success.png) | [Numbered](img/S-F02-02-success-numbered.png) |
| Promotion rejected | [S-F02-02-promo-error.png](img/S-F02-02-promo-error.png) | [Numbered](img/S-F02-02-promo-error-numbered.png) |
| Pending payment | [S-F02-02-pending.png](img/S-F02-02-pending.png) | [Numbered](img/S-F02-02-pending-numbered.png) |
| Unknown / Reconciliation | [S-F02-02-reconciling.png](img/S-F02-02-reconciling.png) | [Numbered](img/S-F02-02-reconciling-numbered.png) |
| Expired order | [S-F02-02-expired.png](img/S-F02-02-expired.png) | [Numbered](img/S-F02-02-expired-numbered.png) |

The images are rendered from self-contained HTML sources in `html/` with the same base filename. All prices, dates, balances, references and ticket IDs shown are illustrative fixtures, not verified park data. QR artwork is deliberately non-scannable. No mockup performs a payment, refund or gate operation.

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
| --- | --- | --- | --- | --- | --- |
| 1 | Back button | Navigation button | Back arrow; Checkout title and descriptive header | Yes | Before payment, return to catalogue; after initiation do not cancel or create another charge implicitly. |
| 2 | Order summary card | Summary / status card | Selected ticket names, quantity, authoritative unit/line amounts, visit/validity, discount, total, `order_id`, `order_status`, `payment_status`, remaining time and issuance/verification messages | Yes | Server-calculated totals; currency non-negative; server clock controls expiry; no QR until verified issuance. |
| 3 | Promo code input & Apply button | Input and secondary action | Promotion code; `FR-06-03` validation result; discount or reason | Optional before payment | Validate code against active campaign, expiry and remaining redemption cap; rejected code is not applied. |
| 4 | Payment method selector (MoMo / VNPay) | Radio selection | Supported provider; selected method; provider handoff when available | Yes to initiate payment | Exactly one supported provider selected; cannot initiate while an attempt is unresolved. |
| 5 | Confirm & Pay primary button | Contextual action group | Confirm & pay; Continue to payment, Check status, View my tickets, Browse tickets / Start new purchase according to state | Yes | Only enable payment for valid signed-in selection and eligible PENDING Order; status refresh is read-only; view tickets only after issuance. |

**Scope note:** gateway authorization happens outside MySen. The status banner, countdown and state-dependent actions are contained within the summary/action groups (#2/#5). Provider branding in mockups is text-only to follow the shared color palette.

## 4. States

| State | What the user sees | Trigger |
| --- | --- | --- |
| Default / Review | Order summary, code and Apply, method selector, Confirm & pay. | Valid selection revalidated; before order/payment creation (B01–B20). |
| Empty | No order selection; Browse tickets. | No valid selected tickets; no order is created. |
| Loading / Verifying | Summary, verification notice, skeletons and disabled action. | Creation or result verification in progress. |
| Error / Payment not completed | Failure notice; Check status or Back to tickets. No usable QR. | Verified failed/cancelled attempt or rejected checkout (B05–B06, B43–B45). |
| Success / confirmation | Paid summary, ticket-ready notice and View my tickets. | Verified payment and stored issuance (B33–B42 or B48–B53). |
| Promotion rejected | Rejected code reason, original total, payment options. | FR-06-03 rejects a code (B14–B15). |
| Pending payment | Order ID, PENDING label, remaining 15-minute window, provider options and status action. | Order created and awaiting provider confirmation (B16–B26). |
| Unknown / Reconciliation | Verification pending notice; Check status; no repeat payment action. | Unknown/delayed payment (B46–B58). |
| Expired order | Expired notice; inventory released; Start new purchase. | 15 minutes elapsed and order is still unpaid (B59–B63). |

## 5. Interactions and navigation

| # | Element | User action | System response | Goes to screen |
| --- | --- | --- | --- | --- |
| 1 | Back button (#1) | Tap Back | Return without creating a new transaction; keep existing server order state if already created. | S-F02-01 or stays per current transaction state |
| 2 | Order summary (#2) | Open checkout | Require signed-in session and revalidate selection, prices and stock (B01–B07). | Stays; S-F00-01 if sign-in required |
| 3 | Promo input & Apply (#3) | Enter code and Apply | Call FR-06-03; recalculate valid discount or show rejection reason (B08–B15). | Stays |
| 4 | Method selector (#4) | Choose MoMo/VNPay | Record chosen provider without treating selection as payment. | Stays |
| 5 | Confirm & Pay (#5) | Tap Confirm & pay | Create one unique PENDING Order, confirm total and initiate provider attempt (B16–B26). | External MoMo/VNPay provider; return to S-F02-02 |
| 6 | Payment result (#2, #5) | Return from provider or receive status update | Read verified server status; no ticket on redirect alone; duplicate callback does not duplicate issuance (B27–B42). | Stays |
| 7 | Check status (#5) | Tap Check status | Read existing Order, payment and ticket state only. Automatic reconciliation uses gateway query (B46–B69). | Stays |
| 8 | View my tickets (#5) | Tap after successful issuance | Open the visitor-owned issued records, receipt and applicable combo benefits. | S-F02-03 |
| 9 | Start new purchase / Browse tickets (#5) | Tap when eligible | Return to catalogue; do not revive expired Order or replay payment. | S-F02-01 |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| --- | --- | --- |
| SR-001 | A signed-in visitor with valid selection is required before creating an Order; final prices, stock and totals are determined by the server. | FR-02-02; B01–B20 |
| SR-002 | Create a unique PENDING Order with a 15-minute deadline from creation; reserve inventory consistently with the Order. | FR-02-02, FR-02-14; BR-05 |
| SR-003 | A promotion is applied only after FR-06-03 verifies active campaign, expiry and usage cap; show the resulting total or rejection reason before initiation. | FR-02-11, FR-06-03; B08–B15 |
| SR-004 | Only MoMo or VNPay can be selected; redirect or client-side success is not payment confirmation. Verify the original gateway result server-side. | FR-02-02; ADR-003; B22–B29 |
| SR-005 | Duplicate callbacks are acknowledged without duplicate payment transitions, E-Tickets or linked combo vouchers. | FR-02-15; B30–B32; B38a–B38b |
| SR-006 | On verified PAID, issue the purchased single-use QR tickets once; for a combo, issue linked F&B/attraction vouchers once after successful payment. | FR-02-02, FR-02-09; B33–B38b, B48–B50b |
| SR-007 | After verified payment and issuance, dispatch receipt and QR backup to the registered email/notification inbox; display ticket-ready only when issuance is confirmed. | FR-02-10; B39–B42, B51–B53 |
| SR-008 | If result is unknown or delayed, automatically query the gateway and reconcile verified PAID/FAILED; show pending until resolved, without starting another charge. | FR-02-16; B46–B58 |
| SR-009 | At the 15-minute deadline an unpaid PENDING Order becomes EXPIRED and reserved inventory is released; an already settled Order remains unchanged. | FR-02-14; BR-05; B59–B63 |
| SR-010 | Check status is read-only; never duplicate order creation or payment initiation. A late result for an expired order must not silently issue tickets; handling remains subject to agreed reconciliation design. | FR-02-14, FR-02-15, FR-02-16; B64–B69; AD-UC-02B |
| SR-011 | Failed/cancelled attempts do not produce a usable QR. A new attempt is allowed only under the agreed eligibility and retry policy, not automatically from an error screen. | FR-02-02; B43–B45 |
| SR-012 | Manual refunds are initiated in Ticket Wallet under FR-02-04 and AD-UC-02D, not in the checkout payment flow. | FR-02-04; SD-UC-02 v1.1 |

## 7. Linked requirements

| FR ID | What this screen does for it |
| --- | --- |
| FR-02-02 | Creates unique PENDING Order, offers payment method and displays verified payment/issuance. |
| FR-02-09 | Supports post-payment combo entitlement issuance (B38a–B38b, B50a–B50b). |
| FR-02-10 | Triggers receipt/backup dispatch after PAID and issuance; receipt viewing is in Wallet. |
| FR-02-11 | Promo input and recalculation of total before payment. |
| FR-02-14 | Displays server-controlled expiration and new purchase route. |
| FR-02-15 | Reflects unchanged current state after duplicate callback; no duplicate ticket. |
| FR-02-16 | Displays automatic reconciliation and read-only status refresh. |
| FR-06-03 | Related cross-feature validation for promotion code usage limits. |

## 8. Responsive and accessibility notes

- Mobile frame: 390 × 844 CSS pixels; minimum supported viewport: 375px. Export images at 3x (1170 × 2532 pixels). Use vertical scrolling on smaller or content-heavy runtime screens; preserve a visible, unobstructed primary action.
- Use the tokens in [UI Conventions, section 6](../ui-conventions.md#6-design-tokens): primary `#00875A`, pressed `#006644`, surface `#F8FAFC`, card `#FFFFFF`, body `#334155`, muted `#64748B`, error background `#FEE2E2` and text `#991B1B`. Font stack: Be Vietnam Pro, Inter, Arial. Primary buttons are 48px high with 12px corners; screen padding 16px; card gap 12px; cards/banners use 16px corners; inputs use 8px corners.
- Interactive controls have a minimum 44 × 44 CSS-pixel target; use clear focus indicators and accessible names. Body text meets the 4.5:1 contrast requirement; status uses text and an icon as well as color. Announce status changes and validation errors through accessible live regions.
- Mockups use the English locale (all UI copy and documentation are English). `Xu` remains the product's named loyalty unit; money is displayed with the `VND` suffix and the shared dot grouping convention. Dates are `dd/MM/yyyy` and times use 24-hour format.
- Blue annotation circles are separate reader guides, not product components: 24px diameter, `#2563EB` fill and bold white 12px number. Repeated components use one reference marker per group.

## 9. Open questions

| # | Question | Blocking? | Status |
| --- | --- | --- | --- |
| 1 | What are allowed payment retries and any per-order attempt limit? | No | No numeric limit is invented; reinitiation is subject to server eligibility. |
| 2 | How are late verified successes after expiry, reconciliation intervals and issuance recovery handled? | Yes for implementation | No automatic charge, reactivation or refund policy is assumed. |
| 3 | When are promo quota reservation and release committed? | Yes for implementation | FR-06-03 is authoritative; detailed concurrency policy requires team agreement. |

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
