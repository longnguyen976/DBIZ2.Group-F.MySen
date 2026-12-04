# AD-UC-02B: Ticket Checkout, Payment and Post-Payment Processing

## Header Table

| Attribute | Value |
| :---- | :---- |
| **Use Case ID** | UC-02 |
| **Use Case Name** | Purchase E-Tickets & Manage Wallet |
| **Feature ID & Name** | F-02: E-Ticketing & Park Operations |
| **Owner** | Nguyễn Phạm Nguyệt Minh |
| **Primary Actor** | Visitor / GenZ Customer; System |
| **Version** | v1.1 |
| **Inputs Used** | [W1 Function List](../function-list/w1-function-list.md), [SD-UC-02](../use-case/SD-UC-02.md) (v1.1, `SEQ-UC02-B`), [W0 Scope](../function-list/w0-scope.md), [Context Diagram](../context/context-diagram.md) |
| **FRs** | FR-02-02, FR-02-09, FR-02-10, FR-02-11, FR-02-14, FR-02-15, FR-02-16 |
| **Screens** | `S-F02-02` → `S-F02-03`; independent backend events |

---

## 1. Mermaid Diagram

### Checkout and payment initiation

```mermaid
flowchart TD
    subgraph L_V ["Visitor / GenZ Customer"]
        b0((" "))
        b1("Open checkout with selected ticket IDs and quantities (FR-02-02)")
        b6{" "}
        b7{"Apply promotion code? (FR-02-11)"}
        b8("Enter promotion code (FR-02-11)")
        b13("Confirm Order (FR-02-02)")
        b15("Select MoMo or VNPay and tap Pay (FR-02-02)")
        b19(((" ")))
    end
    subgraph L_S ["MySen App Platform"]
        b2("Verify signed-in session, price, sellability and stock (FR-02-02)")
        b3{"Checkout selection valid? (FR-02-02)"}
        b4("Show validation or sign-in error; do not create Order (FR-02-02)")
        b5("Show server-priced checkout summary (FR-02-02)")
        b9("Verify campaign, expiry and usage cap via FR-06-03 (FR-02-11)")
        b10{"Promotion valid? (FR-02-11)"}
        b11("Recalculate and display discounted total (FR-02-11)")
        b12("Show invalid, expired or exhausted code reason (FR-02-11)")
        b14("Create unique PENDING Order with final total and 15-minute expiry (FR-02-02)")
        b16("Initiate payment for existing Order ID (FR-02-02)")
        b18(((" ")))
    end
    subgraph L_P ["Payment Gateway (MoMo / VNPay)"]
        b17("Process payment request in provider session (FR-02-02)")
    end

    b0 --> b1
    b1 --> b2
    b2 --> b3
    b3 -->|"[no]"| b4
    b4 --> b19
    b3 -->|"[yes]"| b5
    b5 --> b6
    b6 --> b7
    b7 -->|"[yes]"| b8
    b8 --> b9
    b9 --> b10
    b10 -->|"[valid]"| b11
    b10 -->|"[invalid]"| b12
    b11 --> b6
    b12 --> b6
    b7 -->|"[no or finish promo]"| b13
    b13 --> b14
    b14 --> b15
    b15 --> b16
    b16 --> b17
    b17 --> b18
```

### Asynchronous payment result and reconciliation

```mermaid
flowchart TD
    subgraph L_P ["Payment Gateway (MoMo / VNPay)"]
        p0((" "))
        p6("Return provider status query result (FR-02-16)")
    end
    subgraph L_S ["MySen App Platform"]
        p1((" "))
        p2("Verify provider callback authenticity and transaction reference (FR-02-02)")
        p3{"Callback authentic and matching? (FR-02-02)"}
        p4("Reject invalid callback; keep authoritative state (FR-02-02)")
        p24{"Callback status unknown or delayed? (FR-02-16)"}
        p25{" "}
        p5("Query authoritative payment status (FR-02-16)")
        p7{" "}
        p8("Check Order, payment event and idempotency guard (FR-02-15)")
        p9{"Duplicate or already settled event? (FR-02-15)"}
        p10("Acknowledge duplicate; no duplicate tickets (FR-02-15)")
        p11{"Authoritative payment outcome? (FR-02-02)"}
        p12{"Order still eligible for PAID transition? (FR-02-02)"}
        p13("Do not issue tickets for an ineligible Order; late settlement handling TBD (FR-02-14)")
        p14("Commit PAID exactly once; issue and persist single-use QR tickets once (FR-02-02)")
        p15{"Purchased SKU includes combo entitlements? (FR-02-09)"}
        p16("Issue and persist linked F&B / attraction entitlement vouchers once; reuse existing vouchers (FR-02-09)")
        p17{" "}
        p18("Generate digital receipt and QR backup (FR-02-10)")
        p20("Show paid and ticket-ready result; enable Wallet (FR-02-02)")
        p21("Record failed or cancelled payment result; no ticket issue (FR-02-02)")
        p22("Show reconciling status; poll until verified outcome (FR-02-16)")
        p23(((" ")))
    end
    subgraph L_M ["Messaging Providers (Email / Push)"]
        p19("Dispatch receipt and backup pass to buyer email / inbox (FR-02-10)")
    end

    p0 --> p2
    p2 --> p3
    p3 -->|"[no]"| p4
    p4 --> p23
    p3 -->|"[yes]"| p24
    p24 -->|"[yes]"| p25
    p24 -->|"[no]"| p7
    p1 --> p25
    p25 --> p5
    p5 --> p6
    p6 --> p7
    p7 --> p8
    p8 --> p9
    p9 -->|"[yes]"| p10
    p10 --> p23
    p9 -->|"[no]"| p11
    p11 -->|"[verified success]"| p12
    p12 -->|"[yes]"| p14
    p12 -->|"[no or expired]"| p13
    p13 --> p23
    p14 --> p15
    p15 -->|"[yes]"| p16
    p16 --> p17
    p15 -->|"[no]"| p17
    p17 --> p18
    p18 --> p19
    p19 --> p20
    p20 --> p23
    p11 -->|"[failed or cancelled]"| p21
    p21 --> p23
    p11 -->|"[unknown or delayed]"| p22
    p22 --> p23
```

### Independent order expiry and visitor status refresh

```mermaid
flowchart TD
    subgraph L_S ["MySen App Platform"]
        t0((" "))
        t1("Check current Order and verified payment state (FR-02-14)")
        t2{"Still PENDING and unpaid at deadline? (FR-02-14)"}
        t3("Atomically mark EXPIRED and release reserved inventory (FR-02-14)")
        t4("Retain already settled Order state (FR-02-14)")
        t5(((" ")))
        q2("Read authoritative Order, payment and ticket status (FR-02-16)")
        q3("Display current result; no new payment (FR-02-16)")
    end
    subgraph L_V ["Visitor / GenZ Customer"]
        q0((" "))
        q1("Tap Check Status (FR-02-16)")
        q4(((" ")))
    end

    t0 --> t1
    t1 --> t2
    t2 -->|"[yes]"| t3
    t2 -->|"[no]"| t4
    t3 --> t5
    t4 --> t5
    q0 --> q1
    q1 --> q2
    q2 --> q3
    q3 --> q4
```

---

## 2. Node Trace Table

| Node ID | Node Label / Action | Lane | Ref (FR ID / Business Rule) | Sequence step |
| :---- | :---- | :---- | :---- | :---- |
| `b0` | Start: enter Checkout | Visitor / GenZ Customer | — | B01 |
| `b1` | Open checkout with selected ticket IDs and quantities | Visitor / GenZ Customer | FR-02-02 | B01–B02 |
| `b2` | Verify signed-in session, price, sellability and stock | MySen App Platform | FR-02-02 | B03–B04; W1 session |
| `b3` | Checkout selection valid? | MySen App Platform | FR-02-02 | B05–B07 |
| `b4` | Show validation or sign-in error; do not create Order | MySen App Platform | FR-02-02 | B05–B06 |
| `b5` | Show server-priced checkout summary | MySen App Platform | FR-02-02 | B07 |
| `b6` | Merge checkout summary and promo result | Visitor / GenZ Customer | — | B07, B13, B15 |
| `b7` | Apply promotion code? | Visitor / GenZ Customer | FR-02-11 | B08 |
| `b8` | Enter promotion code | Visitor / GenZ Customer | FR-02-11 | B08–B09 |
| `b9` | Verify campaign, expiry and usage cap via FR-06-03 | MySen App Platform | FR-02-11; FR-06-03 | B10–B11 |
| `b10` | Promotion valid? | MySen App Platform | FR-02-11 | B11 |
| `b11` | Recalculate and display discounted total | MySen App Platform | FR-02-11 | B12–B13 |
| `b12` | Show invalid, expired or exhausted code reason | MySen App Platform | FR-02-11 | B14–B15 |
| `b13` | Confirm Order | Visitor / GenZ Customer | FR-02-02 | B16–B17 |
| `b14` | Create unique PENDING Order with final total and 15-minute expiry | MySen App Platform | FR-02-02; BR-05 | B18–B20 |
| `b15` | Select MoMo or VNPay and tap Pay | Visitor / GenZ Customer | FR-02-02 | B21–B22 |
| `b16` | Initiate payment for existing Order ID | MySen App Platform | FR-02-02 | B23–B25 |
| `b17` | Process payment request in provider session | Payment Gateway (MoMo / VNPay) | FR-02-02 | B23–B27 |
| `b18` | End: awaiting authoritative payment result | MySen App Platform | — | B26–B27 |
| `b19` | End: invalid checkout | Visitor / GenZ Customer | — | B06 |
| `p0` | Start: provider callback | Payment Gateway (MoMo / VNPay) | — | B27 |
| `p1` | Start: unknown or delayed payment status | MySen App Platform | — | B46 |
| `p2` | Verify provider callback authenticity and transaction reference | MySen App Platform | FR-02-02; ADR-003 | B27–B29; W1 verification |
| `p3` | Callback authentic and matching? | MySen App Platform | FR-02-02 | B27–B29; ADR-003 |
| `p4` | Reject invalid callback; keep authoritative state | MySen App Platform | FR-02-02 | W1 / ADR-003; SD detail missing |
| `p24` | Callback status unknown or delayed? | MySen App Platform | FR-02-16 | B27–B29, B46 |
| `p25` | Merge unknown/delayed callback and independent reconciliation trigger | MySen App Platform | — | B46 |
| `p5` | Query authoritative payment status | MySen App Platform | FR-02-16 | B46–B47 |
| `p6` | Return provider status query result | Payment Gateway (MoMo / VNPay) | FR-02-16 | B47 |
| `p7` | Merge verified callback and query result | MySen App Platform | — | B29, B47 |
| `p8` | Check Order, payment event and idempotency guard | MySen App Platform | FR-02-15; FR-02-02 | B28–B31, B48 |
| `p9` | Duplicate or already settled event? | MySen App Platform | FR-02-15 | B30–B32 |
| `p10` | Acknowledge duplicate; no duplicate tickets | MySen App Platform | FR-02-15 | B30–B32 |
| `p11` | Authoritative payment outcome? | MySen App Platform | FR-02-02; FR-02-16 | B33, B43, B46–B58 |
| `p12` | Order still eligible for PAID transition? | MySen App Platform | FR-02-02; FR-02-14 | B33–B34, B48, B59–B63 |
| `p13` | Do not issue tickets for an ineligible Order; late settlement handling TBD | MySen App Platform | FR-02-14; FR-02-16 | W1 boundary; SD detail missing |
| `p14` | Commit PAID exactly once; issue and persist single-use QR tickets once | MySen App Platform | FR-02-02; FR-02-15 | B33–B38, B48–B50 |
| `p15` | Purchased SKU includes combo entitlements? | MySen App Platform | FR-02-09 | B38a–B38b, B50a–B50b |
| `p16` | Issue and persist linked F&B / attraction entitlement vouchers once; reuse existing vouchers | MySen App Platform | FR-02-09 | B38a–B38b, B50a–B50b |
| `p17` | Merge normal and combo issuance | MySen App Platform | — | B38–B38b, B50–B50b |
| `p18` | Generate digital receipt and QR backup | MySen App Platform | FR-02-10 | B39, B51 |
| `p19` | Dispatch receipt and backup pass to buyer email / inbox | Messaging Providers (Email / Push) | FR-02-10 | B39–B40, B51; W1 delivery |
| `p20` | Show paid and ticket-ready result; enable Wallet | MySen App Platform | FR-02-02 | B41–B42, B52–B53 |
| `p21` | Record failed or cancelled payment result; no ticket issue | MySen App Platform | FR-02-02; FR-02-16 | B43–B45, B54–B56 |
| `p22` | Show reconciling status; poll until verified outcome | MySen App Platform | FR-02-16 | B46–B47, B57–B58 |
| `p23` | End: current authoritative result recorded | MySen App Platform | — | B32, B42, B45, B53, B56, B58 |
| `t0` | Start: 15 minutes after Order creation | MySen App Platform | — | B59 |
| `t1` | Check current Order and verified payment state | MySen App Platform | FR-02-14 | B59–B60 |
| `t2` | Still PENDING and unpaid at deadline? | MySen App Platform | FR-02-14; BR-05 | B60–B63 |
| `t3` | Atomically mark EXPIRED and release reserved inventory | MySen App Platform | FR-02-14 | B61–B62 |
| `t4` | Retain already settled Order state | MySen App Platform | FR-02-14 | B63 |
| `t5` | End: expiry job complete | MySen App Platform | — | B62–B63 |
| `q0` | Start: status refresh | Visitor / GenZ Customer | — | B64 |
| `q1` | Tap Check Status | Visitor / GenZ Customer | FR-02-16 | B64–B65 |
| `q2` | Read authoritative Order, payment and ticket status | MySen App Platform | FR-02-16 | B66–B68 |
| `q3` | Display current result; no new payment | MySen App Platform | FR-02-16 | B69 |
| `q4` | End: status displayed | Visitor / GenZ Customer | — | B69 |

---

## 3. Branch Tests (Given / When / Then)

| Test ID | Branch / Condition | Given | When | Then |
| :---- | :---- | :---- | :---- | :---- |
| BT-B01 | b3 no | Session invalid or selection unavailable | Enter Checkout | Reject; no Order created. |
| BT-B02 | b10 valid | Active unexpired promotion with capacity | Apply code | Display recalculated total before payment. |
| BT-B03 | b10 invalid | Code expired, invalid or exhausted | Apply code | Display reason; do not apply discount. |
| BT-B04 | p3 no | Callback authenticity or reference fails | Receive callback | No payment confirmation or ticket issuance. |
| BT-B05 | p9 yes | Previously processed payment event | Receive duplicate | Acknowledge; no duplicate tickets. |
| BT-B06 | p11 success; p12 yes | Valid PENDING Order and verified successful result | Process callback or query | One PAID transition and one QR per purchased ticket; dispatch receipt. |
| BT-B07 | p15 yes (callback) | Combo order paid through verified callback | Complete issuance | Issue linked entitlements once (B38a–B38b) before receipt. |
| BT-B14 | p15 yes (reconciliation) | Combo order whose payment query confirms PAID | Complete reconciled issuance | Issue linked entitlements once (B50a–B50b); reuse any already issued vouchers. |
| BT-B15 | p15 no | Verified paid non-combo SKU | Complete issuance | Issue purchased tickets and receipt; no combo entitlement. |
| BT-B16 | p24 yes | Authentic callback with unknown or delayed status | Evaluate payment result | Query authoritative provider status (B46–B47); do not issue tickets while unresolved. |
| BT-B08 | p11 failed | Provider confirms failed or cancelled attempt | Process callback or query | Record failed attempt; no QR. |
| BT-B09 | p11 unknown | Callback delayed or status unclear | Run reconciliation | Query provider; show pending if unresolved, reconcile once final result is verified. |
| BT-B10 | p12 no | Order expired before verified success | Receive late success | Do not issue tickets on the ineligible Order; final financial recovery policy TBD. |
| BT-B11 | t2 yes | PENDING unpaid Order reaches 15 minutes | Scheduler checks | Mark EXPIRED and release stock. |
| BT-B12 | t2 no | Order already paid | Scheduler checks | Do not expire or release paid stock. |
| BT-B13 | q0 refresh | Visitor has existing Order | Tap Check Status | Read current status; no new charge. |

---

## 4. Object States Used

* `Order [PENDING / PAID / EXPIRED]` (W1).
* `Payment Attempt [Initiated / SUCCESS / FAILED / CANCELLED / Unknown]` (SD analysis labels).
* `E-Ticket [Not Issued / ACTIVE]`; `Receipt [Dispatched]`; `Combo Entitlement [Issued]`.

---

## 5. Verification Log & FR Coverage

* **FR Coverage Count:** 7 of 7 mapped W1 functions represented (FR-02-02, FR-02-09, FR-02-10, FR-02-11, FR-02-14, FR-02-15, FR-02-16).
* **Structural audit:** all diagram nodes have trace entries; decision outputs have explicit guards; all nodes are reachable from a start and can reach a final node.
* **Review status:** structural checks completed; Mermaid rendering and implementation acceptance tests pending.
* **Cross-reference:** W1 still cites AD-UC-02B for manual refund and notification. The dedicated flows are documented in [AD-UC-02D](AD-UC-02D.md) (FR-02-04 and FR-02-17); refund is not a payment continuation.
* **SD v1.1 alignment:** combo entitlement issuance is traced to B38a–B38b (verified callback) and B50a–B50b (verified reconciliation), before receipt dispatch in both paths. The two branches converge on one idempotent fulfillment flow.
* **Requirement boundaries:** callback authentication, registered-channel delivery and expiry checks follow W1/ADR-003. SD does not explicitly enumerate invalid-callback rejection or a late-success recovery policy; the AD prevents unauthorized ticket issuance and leaves financial recovery TBD.
* **Concurrency:** Expiry and payment settlement must check the current state atomically; timer and status refresh are independent of the callback. The query path must share issuance/idempotency guards. Provider query schedule and recovery for failed issuance are unspecified.
