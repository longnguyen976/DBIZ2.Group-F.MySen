# AD-UC-02C: View & Manage Ticket Wallet

## Header Table

| Attribute | Value |
| :---- | :---- |
| **Use Case ID** | UC-02 |
| **Use Case Name** | Purchase E-Tickets & Manage Wallet |
| **Feature ID & Name** | F-02: E-Ticketing & Park Operations |
| **Owner** | Nguyễn Phạm Nguyệt Minh |
| **Primary Actor** | Visitor / GenZ Customer |
| **Version** | v1.1 |
| **Inputs Used** | [W1 Function List](../function-list/w1-function-list.md), [SD-UC-02](../use-case/SD-UC-02.md) (v1.1, `SEQ-UC02-C`), [W0 Scope](../function-list/w0-scope.md), [Context Diagram](../context/context-diagram.md) |
| **FRs** | FR-02-03, FR-02-10, FR-02-12 |
| **Screens** | `S-F02-03` |

---

## 1. Mermaid Diagram

```mermaid
flowchart TD
    subgraph L_V ["Visitor / GenZ Customer"]
        c0((" "))
        c1("Open My Tickets (FR-02-03)")
        c6{" "}
        c7{"Visitor action?"}
        c8("Select owned ticket (FR-02-03)")
        c13("Open receipt or backup pass (FR-02-10)")
        c15("Open Order History (FR-02-12)")
        c17("Select eligible refund request entry (FR-02-04)")
        c18(((" ")))
    end
    subgraph L_S ["MySen App Platform"]
        c19{" "}
        c2("Verify session and ownership; retrieve ticket list (FR-02-03)")
        c3{"Wallet retrieval result? (FR-02-03)"}
        c4("Display ACTIVE, USED and EXPIRED ticket groups (FR-02-03)")
        c5("Show empty wallet or retrieval / access error (FR-02-03)")
        c9("Read ticket details, ownership, validity and QR eligibility (FR-02-03)")
        c10{"Owned ACTIVE ticket with usable QR? (FR-02-03)"}
        c11("Display usable QR and validity details (FR-02-03)")
        c12("Display permitted non-usable status or access error; hide QR (FR-02-03)")
        c14("Read owned receipt and backup reference; hide unusable QR (FR-02-10)")
        c16("Display owned Orders, payment and refund review statuses (FR-02-12)")
    end

    c0 --> c1
    c1 --> c19
    c19 --> c2
    c2 --> c3
    c3 -->|"[owned records]"| c4
    c3 -->|"[empty or error]"| c5
    c4 --> c6
    c5 --> c6
    c6 --> c7
    c7 -->|"[select owned ticket]"| c8
    c8 --> c9
    c9 --> c10
    c10 -->|"[yes]"| c11
    c10 -->|"[no]"| c12
    c11 --> c6
    c12 --> c6
    c7 -->|"[view owned receipt]"| c13
    c13 --> c14
    c14 --> c6
    c7 -->|"[open history]"| c15
    c15 --> c16
    c16 --> c6
    c7 -->|"[eligible refund entry]"| c17
    c17 --> c18
    c7 -->|"[refresh]"| c19
    c7 -->|"[exit]"| c18
```

---

## 2. Node Trace Table

| Node ID | Node Label / Action | Lane | Ref (FR ID / Business Rule) | Sequence step |
| :---- | :---- | :---- | :---- | :---- |
| `c0` | Start: open Wallet | Visitor / GenZ Customer | — | C01 |
| `c1` | Open My Tickets | Visitor / GenZ Customer | FR-02-03 | C01–C02 |
| `c19` | Merge initial wallet load and refresh | MySen App Platform | — | C02 |
| `c2` | Verify session and ownership; retrieve ticket list | MySen App Platform | FR-02-03 | C03–C05 |
| `c3` | Wallet retrieval result? | MySen App Platform | FR-02-03 | C04–C06; W1 ownership |
| `c4` | Display ACTIVE, USED and EXPIRED ticket groups | MySen App Platform | FR-02-03 | C05–C06 |
| `c5` | Show empty wallet or retrieval / access error | MySen App Platform | FR-02-03 | W1 ownership; empty/error UI not separately modeled in SD C |
| `c6` | Merge wallet display and completed actions | Visitor / GenZ Customer | — | C06, C14, C20, C26 |
| `c7` | Visitor action? | Visitor / GenZ Customer | — | C07, C15, C21 |
| `c8` | Select owned ticket | Visitor / GenZ Customer | FR-02-03 | C07–C08 |
| `c9` | Read ticket details, ownership, validity and QR eligibility | MySen App Platform | FR-02-03 | C09–C10 |
| `c10` | Owned ACTIVE ticket with usable QR? | MySen App Platform | FR-02-03 | C11–C14 |
| `c11` | Display usable QR and validity details | MySen App Platform | FR-02-03 | C11–C12 |
| `c12` | Display permitted non-usable status or access error; hide QR | MySen App Platform | FR-02-03 | C13–C14 |
| `c13` | Open receipt or backup pass | Visitor / GenZ Customer | FR-02-10 | C15–C16 |
| `c14` | Read owned receipt and backup reference; hide unusable QR | MySen App Platform | FR-02-10; FR-02-03 | C17–C20; W1 ownership and QR guard |
| `c15` | Open Order History | Visitor / GenZ Customer | FR-02-12 | C21–C22 |
| `c16` | Display owned Orders, payment and refund review statuses | MySen App Platform | FR-02-12 | C23–C26 |
| `c17` | Select eligible refund request entry | Visitor / GenZ Customer | FR-02-04 | Cross-sequence handoff: D01 (SEQ-UC02-D); FR-02-04 |
| `c18` | End: handoff to refund or leave Wallet | Visitor / GenZ Customer | — | D01 / navigation |

---

## 3. Branch Tests (Given / When / Then)

| Test ID | Branch / Condition | Given | When | Then |
| :---- | :---- | :---- | :---- | :---- |
| BT-C01 | c3 owned records | Signed-in ticket owner | Open Wallet | List only owned records by status. |
| BT-C02 | c3 empty or error | No tickets or access/retrieval failure | Open Wallet | Show appropriate empty or error state; no QR exposure. |
| BT-C03 | c10 yes | Owned valid ACTIVE ticket | Select ticket | Show usable QR and validity. |
| BT-C04 | c10 no | Used, expired, invalidated or not-owned ticket | Select ticket | No usable QR; reject unauthorized details. |
| BT-C05 | c7 receipt | Owned paid Order | Open receipt | Show receipt and appropriate backup reference; unusable QR not displayed in Wallet. |
| BT-C06 | c7 history | Signed-in visitor with past orders | Open history | Display personal orders, payment and refund statuses. |
| BT-C07 | c7 refund | Eligible paid unused ticket | Select refund entry | Hand off to AD-UC-02D; no refund executed by Wallet. |

---

## 4. Object States Used

* `E-Ticket [ACTIVE / USED / EXPIRED / Invalidated]`.
* `Order History [Loaded]`; `Receipt [Available]` (read-only UI labels).

---

## 5. Verification Log & FR Coverage

* **FR Coverage Count:** 3 of 3 mapped W1 functions represented (FR-02-03, FR-02-10, FR-02-12).
* **Structural audit:** all diagram nodes have trace entries; decision outputs have explicit guards; all nodes are reachable from a start and can reach a final node.
* **Review status:** structural checks completed; Mermaid rendering and implementation acceptance tests pending.
* **Boundary:** wallet actions do not consume a ticket or execute refunds; actual gate usage is handled by AD-UC-02E and refund by AD-UC-02D.
* **Source alignment:** refund handoff follows W1 FR-02-04 and SD D01. Empty/error handling and backup QR eligibility are design details of the W1 ownership/QR constraint.
