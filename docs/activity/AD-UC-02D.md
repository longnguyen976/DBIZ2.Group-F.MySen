# AD-UC-02D: Request Manual Ticket Refund

## Header Table

| Attribute | Value |
| :---- | :---- |
| **Use Case ID** | UC-02 |
| **Use Case Name** | Purchase E-Tickets & Manage Wallet |
| **Feature ID & Name** | F-02: E-Ticketing & Park Operations |
| **Owner** | Nguyễn Phạm Nguyệt Minh |
| **Primary Actor** | Visitor / GenZ Customer; Staff & Admin |
| **Version** | v1.1 |
| **Inputs Used** | [W1 Function List](../function-list/w1-function-list.md), [SD-UC-02](../use-case/SD-UC-02.md) (v1.1, `SEQ-UC02-D`), [W0 Scope](../function-list/w0-scope.md), [Context Diagram](../context/context-diagram.md) |
| **FRs** | FR-02-04, FR-02-17 |
| **Screens** | `S-F02-03`, `S-F06-01` |

---

## 1. Mermaid Diagram

### Refund request and manual decision

```mermaid
flowchart TD
    subgraph L_V ["Visitor / GenZ Customer"]
        d0((" "))
        d1("Submit request for paid unused ticket (FR-02-04)")
        d6(((" ")))
    end
    subgraph L_S ["MySen App Platform"]
        d2("Verify owner, paid status, unused ticket and duplicate request (FR-02-04)")
        d3{"Request eligible? (FR-02-04)"}
        d4("Reject invalid, ineligible or duplicate request (FR-02-04)")
        d5("Create REVIEWING request and show queued status (FR-02-04)")
        d9("Load authorized REVIEWING requests and details (FR-02-04)")
        d11{"Staff/Admin decision? (FR-02-04)"}
        d12("Record rejection and reason; no gateway refund (FR-02-04)")
        d14("Show rejected review status (FR-02-17)")
        d15("Record manual approval and refund reference (FR-02-04)")
        d17("Trigger refund through original payment gateway (FR-02-04)")
        d19(((" ")))
    end
    subgraph L_A ["Staff & Admin"]
        d7((" "))
        d8("Open refund review queue (FR-02-04)")
        d10("Manually recheck eligibility and approve or reject request (FR-02-04)")
    end
    subgraph L_M ["Messaging Providers (Email / Push)"]
        d13("Send rejection notice with reason (FR-02-17)")
        d16("Send approval notice with refund reference; not settlement confirmation (FR-02-17)")
    end
    subgraph L_P ["Payment Gateway (MoMo / VNPay)"]
        d18("Process refund and return result (FR-02-04)")
    end

    d0 --> d1
    d1 --> d2
    d2 --> d3
    d3 -->|"[no]"| d4
    d4 --> d6
    d3 -->|"[yes]"| d5
    d5 --> d6
    d7 --> d8
    d8 --> d9
    d9 --> d10
    d10 --> d11
    d11 -->|"[reject]"| d12
    d12 --> d13
    d13 --> d14
    d14 --> d19
    d11 -->|"[approve]"| d15
    d15 --> d16
    d16 --> d17
    d17 --> d18
    d18 --> d19
```

### Verified gateway refund result

```mermaid
flowchart TD
    subgraph L_P ["Payment Gateway (MoMo / VNPay)"]
        r0((" "))
    end
    subgraph L_S ["MySen App Platform"]
        r1("Verify refund processing result and approved request (FR-02-04)")
        r2{"Refund verified successful? (FR-02-04)"}
        r3("Record successful refund settlement (FR-02-04)")
        r4("Invalidate affected QR credentials and persist status (FR-02-04)")
        r5("Expose refunded status and hide usable QR (FR-02-04)")
        r6("Record failed or unresolved refund result (FR-02-04)")
        r10{"Failure or pending follow-up notification configured? (FR-02-17)"}
        r12("Show pending or failed refund status; no confirmed-refund claim (FR-02-04)")
        r7{"Settlement follow-up notification configured? (FR-02-17)"}
        r9(((" ")))
    end
    subgraph L_M ["Messaging Providers (Email / Push)"]
        r8("Send refund settlement success notification (FR-02-17)")
        r11("Send pending or failure follow-up notification (FR-02-17)")
    end

    r0 --> r1
    r1 --> r2
    r2 -->|"[yes]"| r3
    r3 --> r4
    r4 --> r7
    r7 -->|"[yes]"| r8
    r8 --> r5
    r7 -->|"[no]"| r5
    r5 --> r9
    r2 -->|"[failed or unverified]"| r6
    r6 --> r10
    r10 -->|"[yes]"| r11
    r11 --> r12
    r10 -->|"[no]"| r12
    r12 --> r9
```

---

## 2. Node Trace Table

| Node ID | Node Label / Action | Lane | Ref (FR ID / Business Rule) | Sequence step |
| :---- | :---- | :---- | :---- | :---- |
| `d0` | Start: refund request from Ticket Wallet | Visitor / GenZ Customer | — | D01 |
| `d1` | Submit request for paid unused ticket | Visitor / GenZ Customer | FR-02-04 | D01–D02 |
| `d2` | Verify owner, paid status, unused ticket and duplicate request | MySen App Platform | FR-02-04 | D03–D04 |
| `d3` | Request eligible? | MySen App Platform | FR-02-04 | D04–D07 |
| `d4` | Reject invalid, ineligible or duplicate request | MySen App Platform | FR-02-04 | D05–D06 |
| `d5` | Create REVIEWING request and show queued status | MySen App Platform | FR-02-04 | D07–D10 |
| `d6` | End: submitted or rejected | Visitor / GenZ Customer | — | D06, D10 |
| `d7` | Start: authorized reviewer opens queue | Staff & Admin | — | D11 |
| `d8` | Open refund review queue | Staff & Admin | FR-02-04 | D11 |
| `d9` | Load authorized REVIEWING requests and details | MySen App Platform | FR-02-04 | D12–D14 |
| `d10` | Manually recheck eligibility and approve or reject request | Staff & Admin | FR-02-04 | D15 |
| `d11` | Staff/Admin decision? | MySen App Platform | FR-02-04; BR-05 | D15; D16–D17; D15a–D15b |
| `d12` | Record rejection and reason; no gateway refund | MySen App Platform | FR-02-04 | D16–D17 |
| `d13` | Send rejection notice with reason | Messaging Providers (Email / Push) | FR-02-17 | D18–D19 |
| `d14` | Show rejected review status | MySen App Platform | FR-02-17 | D20–D21 |
| `d15` | Record manual approval and refund reference | MySen App Platform | FR-02-04 | D15a–D15b |
| `d16` | Send approval notice with refund reference; not settlement confirmation | Messaging Providers (Email / Push) | FR-02-17 | D15c–D15d |
| `d17` | Trigger refund through original payment gateway | MySen App Platform | FR-02-04 | D22 |
| `d18` | Process refund and return result | Payment Gateway (MoMo / VNPay) | FR-02-04 | D23 |
| `d19` | End: review outcome or gateway-result handoff | MySen App Platform | — | D21, D23 |
| `r0` | Start: original gateway result received | Payment Gateway (MoMo / VNPay) | — | D23 |
| `r1` | Verify refund processing result and approved request | MySen App Platform | FR-02-04 | D23–D24 |
| `r2` | Refund verified successful? | MySen App Platform | FR-02-04 | D24, D34 |
| `r3` | Record successful refund settlement | MySen App Platform | FR-02-04 | D24–D25 |
| `r4` | Invalidate affected QR credentials and persist status | MySen App Platform | FR-02-04 | D26–D29 |
| `r5` | Expose refunded status and hide usable QR | MySen App Platform | FR-02-04 | D32–D33 |
| `r6` | Record failed or unresolved refund result | MySen App Platform | FR-02-04 | D34–D35 |
| `r7` | Settlement follow-up notification configured? | MySen App Platform | FR-02-17 (optional follow-up, not decision notice) | D30–D31 |
| `r8` | Send refund settlement success notification | Messaging Providers (Email / Push) | FR-02-17 (optional follow-up) | D30–D31 |
| `r10` | Failure or pending follow-up notification configured? | MySen App Platform | FR-02-17 (optional follow-up) | D36–D37 |
| `r11` | Send pending or failure follow-up notification | Messaging Providers (Email / Push) | FR-02-17 (optional follow-up) | D36–D37 |
| `r12` | Show pending or failed refund status; no confirmed-refund claim | MySen App Platform | FR-02-04 | D38–D39 |
| `r9` | End: current refund result recorded | MySen App Platform | — | D33, D39 |

---

## 3. Branch Tests (Given / When / Then)

| Test ID | Branch / Condition | Given | When | Then |
| :---- | :---- | :---- | :---- | :---- |
| BT-D01 | d3 no | Ineligible, not-owned, used, unpaid or duplicate request | Submit | Reject; no provider refund. |
| BT-D02 | d3 yes | Owned eligible unused paid ticket | Submit | Create REVIEWING request only. |
| BT-D03 | d11 reject | Authorized Admin reviewing request | Reject | Record reason; notify visitor; no refund or QR invalidation. |
| BT-D04 | d11 approve | Eligible request and authorized reviewer | Approve | Record approval/reference (D15a–D15b), dispatch decision notice (D15c–D15d), then initiate original-gateway refund (D22); approval is not settlement. |
| BT-D05 | r2 yes | Original provider result verified successful | Process result | Record settlement and invalidate affected QR; show refunded. |
| BT-D06 | r2 failed or unverified | Provider response failed or not verified | Process result | Display pending/failed; do not claim refund completion. |
| BT-D07 | r7 yes/no | Verified settlement; follow-up configured or not | Record successful outcome | Send settlement notice only if configured (D30–D31); show refunded state in either case. |
| BT-D08 | r10 yes/no | Pending or failed outcome; follow-up configured or not | Record unresolved outcome | Send pending/failure notice only if configured (D36–D37); display pending/failed state in either case. |

---

## 4. Object States Used

* `Refund Request [REVIEWING]` (W1).
* `Refund Decision [Approved / Rejected]`; `Refund Outcome [Pending / Failed / Refunded]` (SD display labels).
* `E-Ticket QR [Invalidated]` after verified successful refund.

---

## 5. Verification Log & FR Coverage

* **FR Coverage Count:** 2 of 2 mapped W1 functions represented (FR-02-04, FR-02-17).
* **Structural audit:** all diagram nodes have trace entries; decision outputs have explicit guards; all nodes are reachable from a start and can reach a final node.
* **Review status:** structural checks completed; Mermaid rendering and implementation acceptance tests pending.
* **SD v1.1 alignment:** approval persistence (D15a–D15b) and approval notice (D15c–D15d) occur before gateway execution (D22). Rejection notice traces to D18–D19. Optional outcome follow-up (D30–D31 or D36–D37) is distinct from the mandatory decision notice and precedes the display of the current outcome.
* **Boundary:** this flow is a later independent request, not a compulsory step after purchase. Eligibility window, partial refund, refund amount, reason fields and authorization matrix remain TBD.
* **Concurrency / recovery:** eligibility should be rechecked before gateway execution to avoid refunding a USED ticket; QR/gateway failure recovery and any temporary gate lock require agreement. No new business policy or enum is asserted.
