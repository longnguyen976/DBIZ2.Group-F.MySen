# Screen Spec: S-F02-01 Browse E-Ticket Catalogue

| Field | Value |
| --- | --- |
| Screen ID | S-F02-01 |
| Screen name | Browse E-Ticket Catalogue |
| Actor | Visitor / GenZ Customer |
| Priority | Must (screen-level; related FR priorities remain in W1/W4) |
| Feature | F-02 E-Ticketing & Park Operations |
| Activity diagrams | [AD-UC-02A](../../activity/AD-UC-02A.md) |
| Sequence diagram | [SD-UC-02 v1.1](../../use-case/SD-UC-02.md) — SEQ-UC02-A (A01–A14) |
| Mockup images | `img/S-F02-01.png`, `img/S-F02-01-numbered.png`, state images (section 2) |
| Frame width | 390px (3x export: 1170px; minimum 375px) |
| Figma frame | `MySen App / F-02 Ticketing / S-F02-01` (target frame name) |
| Status | Revised specification — pending integration review |

## 1. Purpose

**Shown when:** the visitor opens Tickets or starts a new purchase from Checkout or Ticket Wallet. The catalogue displays server-supplied active ticket types, prices, validity conditions and availability.

**The user leaves this screen when:** a validated selection is carried to `S-F02-02` Checkout; no Order or payment is created on this screen.

## 2. Mockup

![S-F02-01 default](img/S-F02-01.png)

**Numbered:** each marker matches column `#` in section 3 and the [team numbering convention](../ui-conventions.md#7-component-numbering-rules-for-screen-id-numberedpng). The master map is preserved exactly: elements 1–6. Repeated ticket cards and quantity steppers share the same inventory rows.

| Default, numbered | Additional numbered state |
| --- | --- |
| ![S-F02-01 numbered](img/S-F02-01-numbered.png) | ![S-F02-01 selection verified numbered](img/S-F02-01-success-numbered.png) |

| State | Image | Numbered reference |
| --- | --- | --- |
| Default | [S-F02-01.png](img/S-F02-01.png) | [Numbered](img/S-F02-01-numbered.png) |
| Empty | [S-F02-01-empty.png](img/S-F02-01-empty.png) | Not required for this state; see default/conditional references |
| Loading | [S-F02-01-loading.png](img/S-F02-01-loading.png) | Not required for this state; see default/conditional references |
| Error | [S-F02-01-error.png](img/S-F02-01-error.png) | [Numbered](img/S-F02-01-error-numbered.png) |
| Success / confirmation | [S-F02-01-success.png](img/S-F02-01-success.png) | [Numbered](img/S-F02-01-success-numbered.png) |
| Invalid selection | [S-F02-01-quantity-error.png](img/S-F02-01-quantity-error.png) | [Numbered](img/S-F02-01-quantity-error-numbered.png) |

The images are rendered from self-contained HTML sources in `html/` with the same base filename. All prices, dates, balances, references and ticket IDs shown are illustrative fixtures, not verified park data. QR artwork is deliberately non-scannable. No mockup performs a payment, refund or gate operation.

## 3. Element inventory

| # | Element | Type | Content / data source | Required | Validation |
| --- | --- | --- | --- | --- | --- |
| 1 | Header & Coin pill | Header | Screen title, park name; read-only `user.coin_balance` in Xu | Yes | Balance comes from F-04; never used to pay for an E-Ticket. |
| 2 | Visit date selector | Date input | Selected date; available dates/validity conditions from ticket catalogue | Conditional | Valid calendar date; selectable values follow catalogue availability; no new advance-booking policy is assumed. |
| 3 | Ticket category filter tabs | Filter tabs | All tickets / Admission / Combos; categories from catalogue | Yes | Select one category; update active results without changing order state. |
| 4 | Ticket card & price | Card list / status banner | `ticket_type.id`, `name`, `category`, `unit_price`, `validity_conditions`, `available_stock`, `active`; availability or load/selection feedback | Yes | Display only active types and server prices; status text plus icon; invalid/sold-out selections cannot continue. |
| 5 | Quantity stepper (- / +) | Stepper | Selected quantity for each ticket type; local selection | Yes when cards exist | Integer ≥ 0; selected purchase quantity > 0 and within available stock before handoff; disable decrement at zero. |
| 6 | Total amount & Continue primary button | Sticky action group | Indicative subtotal `sum(unit_price × selected_quantity)`; Continue / Try again as appropriate | Yes | Continue enabled only for positive, available selection; retry reloads; no Order created. |

**Scope note:** the shared header and device status bar are display chrome. Date selection is included because the team numbering map requires it; W1 does not define a new date-reservation function.

## 4. States

| State | What the user sees | Trigger |
| --- | --- | --- |
| Default | Active ticket cards, quantities, date/category controls, estimated total and Continue. | Catalogue loaded successfully (A05–A09). |
| Empty | No tickets available message, date/category filters, zero total and disabled Continue. | No active sellable tickets (A11–A12). |
| Loading | Skeleton cards and disabled Continue; no stale availability asserted. | Catalogue request in progress (A02–A04). |
| Error | Actionable load failure, Try again; no checkout handoff. | Catalogue service fails (A13–A14). |
| Success / confirmation | Selection verified, current estimated amount and enabled Continue. | Positive quantities and availability validated (A08–A09). |
| Invalid selection | Availability warning and disabled Continue; quantity can be adjusted. | Selection validation fails (A10). |

## 5. Interactions and navigation

| # | Element | User action | System response | Goes to screen |
| --- | --- | --- | --- | --- |
| 1 | Visit date selector (#2) | Choose a date | Refresh validity/availability for the chosen date without creating an Order. | Stays |
| 2 | Ticket category filter tabs (#3) | Tap a category | Filter the loaded active catalogue; preserve only valid selections. | Stays |
| 3 | Quantity stepper (#5) | Tap minus or plus | Update local quantity and estimated total; reject invalid quantities. | Stays |
| 4 | Continue (#6) | Tap Continue to checkout | Validate selected IDs, positive quantities and availability; pass selection only (A07–A10; AD-A). | S-F02-02 on valid; stays on error |
| 5 | Try again (#6) | Tap retry | Reload catalogue; display loading then result (A02–A04). | Stays |

## 6. Screen-level rules

| Rule ID | Rule | Source |
| --- | --- | --- |
| SR-001 | Only active ticket types are displayed, using current unit prices, availability and validity conditions from the catalogue. | FR-02-01; A02–A06 |
| SR-002 | The selector filters by catalogue-defined availability/validity; it does not introduce a separate reservation policy. | UI Conventions §7; FR-02-01 |
| SR-003 | Quantities must be non-negative integers during selection and strictly positive for each selected item at handoff; selected quantity must not exceed availability. | FR-02-01; A08–A10 |
| SR-004 | The displayed total is indicative. Checkout must revalidate availability, prices and payable amount before creating a PENDING Order. | FR-02-01, FR-02-02; B01–B04 |
| SR-005 | No Order, payment attempt or QR credential is created on the catalogue screen. | FR-02-01; AD-UC-02A |
| SR-006 | Empty, loading and load errors prevent continuation with unverified data; provide an actionable retry where appropriate. | FR-02-01; A11–A14 |
| SR-007 | Cash-priced tickets and combo entitlements are distinct from loyalty coin redemption; the coin pill is informational here. | README §2; UI Conventions §1; FR-02-09 |
| SR-008 | Availability status is indicated using an icon and text, not color alone. | UI Conventions §5 |

## 7. Linked requirements

| FR ID | What this screen does for it |
| --- | --- |
| FR-02-01 | Displays active catalogue records; validates positive quantities and availability before checkout handoff. |
| FR-02-02 | Related boundary: passes selection to checkout for authoritative revalidation; creates no Order here. |
| FR-02-08 | Consumes catalogue pricing/SKU data maintained by authorized staff; editing is not performed here. |
| FR-02-09 | Displays published combo products and entitlement descriptions; issuance occurs after verified payment. |

## 8. Responsive and accessibility notes

- Mobile frame: 390 × 844 CSS pixels; minimum supported viewport: 375px. Export images at 3x (1170 × 2532 pixels). Use vertical scrolling on smaller or content-heavy runtime screens; preserve a visible, unobstructed primary action.
- Use the tokens in [UI Conventions, section 6](../ui-conventions.md#6-design-tokens): primary `#00875A`, pressed `#006644`, surface `#F8FAFC`, card `#FFFFFF`, body `#334155`, muted `#64748B`, error background `#FEE2E2` and text `#991B1B`. Font stack: Be Vietnam Pro, Inter, Arial. Primary buttons are 48px high with 12px corners; screen padding 16px; card gap 12px; cards/banners use 16px corners; inputs use 8px corners.
- Interactive controls have a minimum 44 × 44 CSS-pixel target; use clear focus indicators and accessible names. Body text meets the 4.5:1 contrast requirement; status uses text and an icon as well as color. Announce status changes and validation errors through accessible live regions.
- Mockups use the English locale (all UI copy and documentation are English). `Xu` remains the product's named loyalty unit; money is displayed with the `VND` suffix and the shared dot grouping convention. Dates are `dd/MM/yyyy` and times use 24-hour format.
- Blue annotation circles are separate reader guides, not product components: 24px diameter, `#2563EB` fill and bold white 12px number. Repeated components use one reference marker per group.

## 9. Open questions

| # | Question | Blocking? | Status |
| --- | --- | --- | --- |
| 1 | Which ticket types are date-specific and what date range is selectable? | No | Catalogue validity and available dates govern the UI; policy remains to be confirmed. |
| 2 | What are the final ticket categories, prices and inventory limits? | No | Use server-supplied values; all fixture amounts are illustrative. |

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
