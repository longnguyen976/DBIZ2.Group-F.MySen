# MySen UC-02 — Sequence Diagrams (Rewritten from W1)

## 1. Scope and source of truth

This sequence-diagram set is fully rewritten from scratch and aligned to the current W1 Function List for `F-02 – E-Ticketing & Park Operations`.

### W1 is the source of truth

Covered functions:

- `FR-02-01` Browse E-Ticket Catalogue
- `FR-02-02` Ticket Checkout & Payment
- `FR-02-03` View & Manage Ticket Wallet
- `FR-02-04` Request Manual Ticket Refund
- `FR-02-05` Validate E-Ticket QR at Park Turnstile
- `FR-02-06` View Turnstile Entry Log & Daily Gate Count
- `FR-02-07` Synchronize Offline Turnstile Scans
- `FR-02-08` Manage Ticket Types and Pricing Rules
- `FR-02-09` Generate Combo & Group Ticket Packages
- `FR-02-10` Send E-Ticket Purchase Receipt & QR Backup
- `FR-02-11` Apply Promotion Code at Ticket Checkout
- `FR-02-12` View Personal Order & Refund History
- `FR-02-13` Export Daily Ticket Reconciliation Report
- `FR-02-14` Expire Unpaid Pending Ticket Orders
- `FR-02-15` Prevent Duplicate Payment Webhook Processing
- `FR-02-16` Handle Payment Reconciliation Timeout
- `FR-02-17` Notify Visitor on Refund Approval or Rejection

### Design rule

- W1 is authoritative for business scope.
- Sequence diagrams explain interaction flow, not redefine W1.
- If a detailed operational rule is not explicitly stated in W1, the diagram keeps it implementation-neutral.

---

## 2. Sequence set overview

| Sequence ID | Main business scope | W1 functions covered |
|---|---|---|
| `SEQ-UC02-A` | Browse ticket catalogue | `FR-02-01` |
| `SEQ-UC02-B` | Checkout, promo, payment, expiry, callback, reconciliation, receipt | `FR-02-02`, `FR-02-10`, `FR-02-11`, `FR-02-14`, `FR-02-15`, `FR-02-16` |
| `SEQ-UC02-C` | Ticket Wallet, QR display, order/refund history | `FR-02-03`, `FR-02-10`, `FR-02-12` |
| `SEQ-UC02-D` | Manual refund workflow and visitor notification | `FR-02-04`, `FR-02-17` |
| `SEQ-UC02-E` | Gate QR validation, entry log, offline sync | `FR-02-05`, `FR-02-06`, `FR-02-07` |
| `SEQ-UC02-F` | Ticket admin operations: SKU, combo, settlement export | `FR-02-08`, `FR-02-09`, `FR-02-13` |

---

## SEQ-UC02-A — Browse E-Ticket Catalogue

**Covers:** `FR-02-01`  
**Primary actor:** Visitor / GenZ Customer

```mermaid
sequenceDiagram
    accTitle: SEQ-UC02-A — Browse E-Ticket Catalogue
    participant Visitor as Visitor
    participant Catalogue_UI as Catalogue UI
    participant Ticketing_Service as Ticketing Service
    participant Ticket_Data as Ticket Catalogue Data

    Visitor->>Catalogue_UI: A01 Open Tickets feature
    Catalogue_UI->>Ticketing_Service: A02 Request active ticket catalogue
    Ticketing_Service->>Ticket_Data: A03 Read active ticket types, prices, validity conditions, stock state
    Ticket_Data-->>Ticketing_Service: A04 Return catalogue result

    alt Active tickets available
        Ticketing_Service-->>Catalogue_UI: A05 Return ticket cards and sellable metadata
        Catalogue_UI-->>Visitor: A06 Show available ticket types, prices, validity conditions
        Visitor->>Catalogue_UI: A07 Select ticket and quantity
        Catalogue_UI->>Catalogue_UI: A08 Validate quantity > 0 before checkout handoff
        alt Selection valid
            Catalogue_UI-->>Visitor: A09 Enable Continue to Checkout
        else Selection invalid or unavailable
            Catalogue_UI-->>Visitor: A10 Show selection error / unavailable notice
        end
    else No active ticket available
        Ticketing_Service-->>Catalogue_UI: A11 Return empty catalogue
        Catalogue_UI-->>Visitor: A12 Show empty state
    else Data unavailable / load error
        Ticketing_Service-->>Catalogue_UI: A13 Return load error
        Catalogue_UI-->>Visitor: A14 Show retry state
    end
```

---

## SEQ-UC02-B — Ticket Checkout, Payment and Post-Payment Processing

**Covers:**  
`FR-02-02`, `FR-02-10`, `FR-02-11`, `FR-02-14`, `FR-02-15`, `FR-02-16`  
**Primary actor:** Visitor / GenZ Customer  
**Supporting systems:** Payment Gateway, Promotion validation, Notification

```mermaid
sequenceDiagram
    accTitle: SEQ-UC02-B — Ticket Checkout, Payment and Post-Payment Processing
    participant Visitor as Visitor
    participant Checkout_UI as Checkout UI
    participant Ticketing_Service as Ticketing Service
    participant Promo_Service as Promotion Service
    participant Order_Data as Order / Ticket Data
    participant Payment_Gateway as MoMo / VNPay
    participant QR_Service as QR Ticket Service
    participant Notification_Service as Notification Service

    Visitor->>Checkout_UI: B01 Open checkout with selected ticket(s)
    Checkout_UI->>Ticketing_Service: B02 Submit selected ticket IDs and quantities
    Ticketing_Service->>Order_Data: B03 Revalidate price, sellability, and stock availability
    Order_Data-->>Ticketing_Service: B04 Return authoritative pricing and availability

    alt Invalid selection / unavailable ticket
        Ticketing_Service-->>Checkout_UI: B05 Reject checkout input
        Checkout_UI-->>Visitor: B06 Show checkout validation error
    else Valid selection
        Ticketing_Service-->>Checkout_UI: B07 Return checkout summary and payable amount

        opt Promotion code applied
            Visitor->>Checkout_UI: B08 Enter promotion code
            Checkout_UI->>Ticketing_Service: B09 Validate promotion request
            Ticketing_Service->>Promo_Service: B10 Verify promotion code via FR-06-03
            Promo_Service-->>Ticketing_Service: B11 Return valid / invalid / exhausted / expired
            alt Promotion valid
                Ticketing_Service-->>Checkout_UI: B12 Return discounted total
                Checkout_UI-->>Visitor: B13 Show recalculated payable amount
            else Promotion invalid
                Ticketing_Service-->>Checkout_UI: B14 Return rejection reason
                Checkout_UI-->>Visitor: B15 Show promotion error
            end
        end

        Visitor->>Checkout_UI: B16 Confirm order
        Checkout_UI->>Ticketing_Service: B17 Create pending order
        Ticketing_Service->>Order_Data: B18 Persist unique PENDING order with 15-minute expiry
        Order_Data-->>Ticketing_Service: B19 Return Order ID and final total
        Ticketing_Service-->>Checkout_UI: B20 Return pending order details

        Visitor->>Checkout_UI: B21 Select payment method and tap Pay
        Checkout_UI->>Ticketing_Service: B22 Initiate payment for Order ID
        Ticketing_Service->>Payment_Gateway: B23 Create payment request
        Payment_Gateway-->>Ticketing_Service: B24 Return payment session / redirect payload
        Ticketing_Service-->>Checkout_UI: B25 Return trusted payment handoff
        Checkout_UI-->>Visitor: B26 Redirect to MoMo / VNPay

        Payment_Gateway-->>Ticketing_Service: B27 Send payment callback / verified transaction result
        Ticketing_Service->>Order_Data: B28 Read current order and payment state
        Order_Data-->>Ticketing_Service: B29 Return current order state

        alt Duplicate callback or already settled order
            Ticketing_Service->>Order_Data: B30 Apply webhook idempotency guard
            Order_Data-->>Ticketing_Service: B31 Confirm duplicate / already processed
            Ticketing_Service-->>Checkout_UI: B32 Keep current verified state, no duplicate issuance
        else Verified successful payment on pending order
            Ticketing_Service->>Order_Data: B33 Mark order as PAID exactly once
            Order_Data-->>Ticketing_Service: B34 Confirm PAID update
            Ticketing_Service->>QR_Service: B35 Issue purchased single-use QR ticket(s)
            QR_Service->>Order_Data: B36 Persist ticket record(s), QR reference(s), ownership
            Order_Data-->>QR_Service: B37 Confirm ticket persistence
            QR_Service-->>Ticketing_Service: B38 Return issued ticket result

            Ticketing_Service->>Notification_Service: B39 Generate receipt and QR backup package
            Notification_Service-->>Ticketing_Service: B40 Confirm dispatch result
            Ticketing_Service-->>Checkout_UI: B41 Return payment success and ticket issued
            Checkout_UI-->>Visitor: B42 Show success and View My Tickets
        else Verified failed / cancelled payment
            Ticketing_Service->>Order_Data: B43 Record failed / cancelled payment attempt
            Ticketing_Service-->>Checkout_UI: B44 Return payment not completed
            Checkout_UI-->>Visitor: B45 Show failed / cancelled state
        else Payment status unknown or delayed
            Ticketing_Service->>Payment_Gateway: B46 Query authoritative payment status
            Payment_Gateway-->>Ticketing_Service: B47 Return queried payment state
            alt Queried result = PAID
                Ticketing_Service->>Order_Data: B48 Mark order PAID exactly once
                Ticketing_Service->>QR_Service: B49 Issue QR ticket(s) once
                QR_Service-->>Ticketing_Service: B50 Return issuance result
                Ticketing_Service->>Notification_Service: B51 Send receipt and QR backup
                Ticketing_Service-->>Checkout_UI: B52 Return reconciled success
                Checkout_UI-->>Visitor: B53 Show paid / ticket ready
            else Queried result = FAILED
                Ticketing_Service->>Order_Data: B54 Persist failed reconciliation result
                Ticketing_Service-->>Checkout_UI: B55 Return failed status
                Checkout_UI-->>Visitor: B56 Show payment failed
            else Still unknown / unresolved
                Ticketing_Service-->>Checkout_UI: B57 Return reconciling / pending status
                Checkout_UI-->>Visitor: B58 Show pending verification
            end
        end

        par Order expiry event
            Ticketing_Service->>Order_Data: B59 Check 15-minute timeout for unpaid pending orders
            Order_Data-->>Ticketing_Service: B60 Return timeout eligibility
            alt Pending order expired without successful payment
                Ticketing_Service->>Order_Data: B61 Mark order EXPIRED and release reserved inventory
                Order_Data-->>Ticketing_Service: B62 Confirm EXPIRED state
            else Order already paid / otherwise settled
                Ticketing_Service->>Order_Data: B63 Keep current state unchanged
            end
        and Visitor status refresh
            Visitor->>Checkout_UI: B64 Tap Check Status (optional)
            Checkout_UI->>Ticketing_Service: B65 Read latest order / payment / ticket state
            Ticketing_Service->>Order_Data: B66 Fetch authoritative current state
            Order_Data-->>Ticketing_Service: B67 Return current state
            Ticketing_Service-->>Checkout_UI: B68 Return latest verified state
            Checkout_UI-->>Visitor: B69 Show current result
        end
    end
```

---

## SEQ-UC02-C — View & Manage Ticket Wallet

**Covers:** `FR-02-03`, `FR-02-10`, `FR-02-12`  
**Primary actor:** Visitor / GenZ Customer

```mermaid
sequenceDiagram
    accTitle: SEQ-UC02-C — View & Manage Ticket Wallet
    participant Visitor as Visitor
    participant Wallet_UI as Ticket Wallet UI
    participant Ticketing_Service as Ticketing Service
    participant Ticket_Data as Order / Ticket Data

    Visitor->>Wallet_UI: C01 Open My Tickets / Ticket Wallet
    Wallet_UI->>Ticketing_Service: C02 Request visitor wallet data
    Ticketing_Service->>Ticket_Data: C03 Verify ownership and read visitor tickets
    Ticket_Data-->>Ticketing_Service: C04 Return owned tickets and statuses
    Ticketing_Service-->>Wallet_UI: C05 Return ACTIVE / USED / EXPIRED ticket list
    Wallet_UI-->>Visitor: C06 Show wallet tabs and ticket list

    Visitor->>Wallet_UI: C07 Select ticket
    Wallet_UI->>Ticketing_Service: C08 Request selected ticket details
    Ticketing_Service->>Ticket_Data: C09 Read ticket details, ownership, status, and QR eligibility
    Ticket_Data-->>Ticketing_Service: C10 Return selected ticket details

    alt Ticket is ACTIVE and QR display is allowed
        Ticketing_Service-->>Wallet_UI: C11 Return ticket detail and QR credential view data
        Wallet_UI-->>Visitor: C12 Show scannable QR and validity details
    else Ticket is USED / EXPIRED / invalidated
        Ticketing_Service-->>Wallet_UI: C13 Return ticket detail without usable QR
        Wallet_UI-->>Visitor: C14 Show non-usable ticket state
    end

    opt View receipt / backup QR context
        Visitor->>Wallet_UI: C15 Open purchase detail / receipt
        Wallet_UI->>Ticketing_Service: C16 Read receipt and backup ticket record
        Ticketing_Service->>Ticket_Data: C17 Fetch receipt / ticket package
        Ticket_Data-->>Ticketing_Service: C18 Return receipt / backup data
        Ticketing_Service-->>Wallet_UI: C19 Return receipt / backup result
        Wallet_UI-->>Visitor: C20 Show receipt or QR backup reference
    end

    opt View order and refund history
        Visitor->>Wallet_UI: C21 Open order history
        Wallet_UI->>Ticketing_Service: C22 Request personal order and refund history
        Ticketing_Service->>Ticket_Data: C23 Read visitor order history and refund statuses
        Ticket_Data-->>Ticketing_Service: C24 Return order / refund history
        Ticketing_Service-->>Wallet_UI: C25 Return history list
        Wallet_UI-->>Visitor: C26 Show order history, payment status, refund review status
    end
```

---

## SEQ-UC02-D — Request Manual Ticket Refund

**Covers:** `FR-02-04`, `FR-02-17`  
**Primary actor:** Visitor / GenZ Customer  
**Supporting actor:** Staff & Admin

```mermaid
sequenceDiagram
    accTitle: SEQ-UC02-D — Request Manual Ticket Refund
    participant Visitor as Visitor
    participant Wallet_UI as Ticket Wallet UI
    participant Ticketing_Service as Ticketing Service
    participant Refund_Data as Refund / Order Data
    participant Staff_Admin as Staff / Admin
    participant Payment_Gateway as MoMo / VNPay
    participant QR_Service as QR Ticket Service
    participant Notification_Service as Notification Service

    Visitor->>Wallet_UI: D01 Submit refund request for owned paid unused ticket / order
    Wallet_UI->>Ticketing_Service: D02 Send refund request
    Ticketing_Service->>Refund_Data: D03 Verify ownership, paid status, unused ticket, and request uniqueness
    Refund_Data-->>Ticketing_Service: D04 Return refund eligibility result

    alt Not eligible / duplicate / invalid request
        Ticketing_Service-->>Wallet_UI: D05 Reject refund request
        Wallet_UI-->>Visitor: D06 Show refund request rejected
    else Eligible request
        Ticketing_Service->>Refund_Data: D07 Create refund request with REVIEWING status
        Refund_Data-->>Ticketing_Service: D08 Confirm queued refund request
        Ticketing_Service-->>Wallet_UI: D09 Return REVIEWING status
        Wallet_UI-->>Visitor: D10 Show refund request queued for review

        Staff_Admin->>Ticketing_Service: D11 Open refund review queue
        Ticketing_Service->>Refund_Data: D12 Read reviewing refund requests
        Refund_Data-->>Ticketing_Service: D13 Return review queue
        Ticketing_Service-->>Staff_Admin: D14 Show refund request details

        Staff_Admin->>Ticketing_Service: D15 Approve or reject refund request
        alt Staff/Admin rejects request
            Ticketing_Service->>Refund_Data: D16 Save rejected decision and reason
            Refund_Data-->>Ticketing_Service: D17 Confirm rejected result
            Ticketing_Service->>Notification_Service: D18 Send rejection notification
            Notification_Service-->>Ticketing_Service: D19 Confirm notification dispatch
            Ticketing_Service-->>Wallet_UI: D20 Make rejection visible to visitor
            Wallet_UI-->>Visitor: D21 Show rejected status and reason
        else Staff/Admin approves request
            Ticketing_Service->>Payment_Gateway: D22 Trigger refund through original gateway
            Payment_Gateway-->>Ticketing_Service: D23 Return refund processing result

            alt Refund successfully verified
                Ticketing_Service->>Refund_Data: D24 Record successful refund settlement
                Refund_Data-->>Ticketing_Service: D25 Confirm refund settlement record
                Ticketing_Service->>QR_Service: D26 Invalidate affected QR credential(s)
                QR_Service->>Refund_Data: D27 Persist invalidated ticket status
                Refund_Data-->>QR_Service: D28 Confirm QR invalidation persistence
                QR_Service-->>Ticketing_Service: D29 Return invalidation result
                Ticketing_Service->>Notification_Service: D30 Send refund approval / success notification
                Notification_Service-->>Ticketing_Service: D31 Confirm notification dispatch
                Ticketing_Service-->>Wallet_UI: D32 Return refunded status
                Wallet_UI-->>Visitor: D33 Show refunded status
            else Refund failed / not verified
                Ticketing_Service->>Refund_Data: D34 Record refund failure / unresolved result
                Refund_Data-->>Ticketing_Service: D35 Confirm failure record
                Ticketing_Service->>Notification_Service: D36 Send failure / follow-up notification if configured
                Notification_Service-->>Ticketing_Service: D37 Confirm notification dispatch
                Ticketing_Service-->>Wallet_UI: D38 Return pending / failed refund status
                Wallet_UI-->>Visitor: D39 Show current refund status
            end
        end
    end
```

---

## SEQ-UC02-E — Gate QR Validation, Entry Log and Offline Synchronization

**Covers:** `FR-02-05`, `FR-02-06`, `FR-02-07`  
**Primary actor:** Staff & Admin  
**System role:** Turnstile terminal / gate scanner

```mermaid
sequenceDiagram
    accTitle: SEQ-UC02-E — Gate QR Validation, Entry Log and Offline Synchronization
    participant Gate_Staff as Gate Staff
    participant Gate_UI as Gate Scanner UI
    participant Ticketing_Service as Ticketing Service
    participant Ticket_Data as Ticket / Entry Log Data
    participant Local_Buffer as Local Offline Buffer

    Gate_Staff->>Gate_UI: E01 Scan visitor QR ticket
    Gate_UI->>Ticketing_Service: E02 Submit QR credential for validation
    Ticketing_Service->>Ticket_Data: E03 Verify QR authenticity, ticket status, validity date, ownership binding if applicable
    Ticket_Data-->>Ticketing_Service: E04 Return validation result

    alt QR is valid and ticket is ACTIVE
        Ticketing_Service->>Ticket_Data: E05 Atomically mark ticket as USED
        Ticket_Data-->>Ticketing_Service: E06 Confirm USED state update
        Ticketing_Service->>Ticket_Data: E07 Write entry log and update gate count
        Ticket_Data-->>Ticketing_Service: E08 Confirm entry log persistence
        Ticketing_Service-->>Gate_UI: E09 Return ALLOW ENTRY
        Gate_UI-->>Gate_Staff: E10 Show success / entry allowed
    else QR already used / expired / refunded / invalid
        Ticketing_Service-->>Gate_UI: E11 Return DENY ENTRY with reason
        Gate_UI-->>Gate_Staff: E12 Show rejection result
    else Network unavailable at gate
        Gate_UI->>Local_Buffer: E13 Store scan event locally for later synchronization
        Local_Buffer-->>Gate_UI: E14 Confirm local buffer write
        Gate_UI-->>Gate_Staff: E15 Show offline buffered state
    end

    opt View turnstile entry log and daily gate count
        Gate_Staff->>Gate_UI: E16 Open entry log / gate count view
        Gate_UI->>Ticketing_Service: E17 Request entry log and daily totals
        Ticketing_Service->>Ticket_Data: E18 Read timestamped scans and gate totals by ticket category
        Ticket_Data-->>Ticketing_Service: E19 Return entry log and totals
        Ticketing_Service-->>Gate_UI: E20 Return gate log view data
        Gate_UI-->>Gate_Staff: E21 Show entry log and real-time totals
    end

    opt Synchronize offline buffered scans
        Gate_UI->>Ticketing_Service: E22 Send buffered offline scan batch after reconnect
        Ticketing_Service->>Ticket_Data: E23 Reconcile buffered scans idempotently
        Ticket_Data-->>Ticketing_Service: E24 Return applied / duplicate / rejected sync result
        Ticketing_Service-->>Gate_UI: E25 Return synchronization outcome
        Gate_UI->>Local_Buffer: E26 Mark synced items as processed
        Local_Buffer-->>Gate_UI: E27 Confirm local cleanup
        Gate_UI-->>Gate_Staff: E28 Show sync completed / partial issues
    end
```

---

## SEQ-UC02-F — Ticket Operations Administration

**Covers:** `FR-02-08`, `FR-02-09`, `FR-02-13`  
**Primary actor:** Staff & Admin

```mermaid
sequenceDiagram
    accTitle: SEQ-UC02-F — Ticket Operations Administration
    participant Staff_Admin as Staff / Admin
    participant Admin_UI as Ticket Operations Admin UI
    participant Ticketing_Service as Ticketing Service
    participant Ticket_Data as Ticket / Package / Settlement Data

    opt Manage ticket types and pricing rules
        Staff_Admin->>Admin_UI: F01 Open ticket SKU and pricing management
        Admin_UI->>Ticketing_Service: F02 Request current ticket SKU list
        Ticketing_Service->>Ticket_Data: F03 Read ticket types and pricing rules
        Ticket_Data-->>Ticketing_Service: F04 Return SKU list
        Ticketing_Service-->>Admin_UI: F05 Return editable SKU data
        Admin_UI-->>Staff_Admin: F06 Show ticket configuration form

        Staff_Admin->>Admin_UI: F07 Create or update ticket SKU
        Admin_UI->>Ticketing_Service: F08 Submit SKU and pricing rule change
        Ticketing_Service->>Ticket_Data: F09 Validate and persist ticket SKU / price / validity / active flag
        Ticket_Data-->>Ticketing_Service: F10 Confirm saved ticket rule
        Ticketing_Service-->>Admin_UI: F11 Return saved result
        Admin_UI-->>Staff_Admin: F12 Show saved configuration
    end

    opt Generate combo and group ticket packages
        Staff_Admin->>Admin_UI: F13 Open combo / group package builder
        Admin_UI->>Ticketing_Service: F14 Request available ticket and entitlement components
        Ticketing_Service->>Ticket_Data: F15 Read bundle components
        Ticket_Data-->>Ticketing_Service: F16 Return component list
        Ticketing_Service-->>Admin_UI: F17 Return builder data
        Admin_UI-->>Staff_Admin: F18 Show combo builder

        Staff_Admin->>Admin_UI: F19 Submit combo package definition
        Admin_UI->>Ticketing_Service: F20 Create / update combo package
        Ticketing_Service->>Ticket_Data: F21 Persist combo definition and linked entitlements
        Ticket_Data-->>Ticketing_Service: F22 Confirm combo package saved
        Ticketing_Service-->>Admin_UI: F23 Return saved combo result
        Admin_UI-->>Staff_Admin: F24 Show combo package published
    end

    opt Export daily ticket reconciliation report
        Staff_Admin->>Admin_UI: F25 Request daily settlement export
        Admin_UI->>Ticketing_Service: F26 Generate reconciliation report
        Ticketing_Service->>Ticket_Data: F27 Aggregate gross sales, gateway fees, and completed refunds by payment channel
        Ticket_Data-->>Ticketing_Service: F28 Return settlement dataset
        Ticketing_Service-->>Admin_UI: F29 Return export file
        Admin_UI-->>Staff_Admin: F30 Download daily reconciliation report
    end
```

---

## 3. Traceability summary

| W1 Function | Sequence coverage |
|---|---|
| `FR-02-01` | `SEQ-UC02-A` |
| `FR-02-02` | `SEQ-UC02-B` |
| `FR-02-03` | `SEQ-UC02-C` |
| `FR-02-04` | `SEQ-UC02-D` |
| `FR-02-05` | `SEQ-UC02-E` |
| `FR-02-06` | `SEQ-UC02-E` |
| `FR-02-07` | `SEQ-UC02-E` |
| `FR-02-08` | `SEQ-UC02-F` |
| `FR-02-09` | `SEQ-UC02-F` |
| `FR-02-10` | `SEQ-UC02-B`, `SEQ-UC02-C` |
| `FR-02-11` | `SEQ-UC02-B` |
| `FR-02-12` | `SEQ-UC02-C` |
| `FR-02-13` | `SEQ-UC02-F` |
| `FR-02-14` | `SEQ-UC02-B` |
| `FR-02-15` | `SEQ-UC02-B` |
| `FR-02-16` | `SEQ-UC02-B` |
| `FR-02-17` | `SEQ-UC02-D` |

---

## 4. Notes for next synchronization

This new sequence set intentionally separates business responsibilities as follows:

- Catalogue browsing is isolated in `SEQ-UC02-A`.
- Payment lifecycle and technical payment controls stay in `SEQ-UC02-B`.
- Wallet and personal viewing functions stay in `SEQ-UC02-C`.
- Refund becomes its own first-class sequence in `SEQ-UC02-D`, matching W1.
- Gate operation and offline scanning are grouped in `SEQ-UC02-E`.
- Admin ticket operations are grouped in `SEQ-UC02-F`.

This structure should now be used as the basis for:

1. Rewriting `AD-UC-02A/B/C` and adding new activity files if needed.
2. Updating `screen-list.md`.
3. Rewriting `screen-spec-S-F02-02.md`, `S-F02-03.md`.
4. Adding a new gate-operation screen and admin ticket-operations section.
