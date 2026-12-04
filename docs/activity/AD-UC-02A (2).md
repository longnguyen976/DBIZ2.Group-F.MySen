# AD-UC-02A: Browse E-Ticket Catalogue

## Header Table

| Attribute | Value |
| :---- | :---- |
| **Use Case ID** | UC-02 |
| **Use Case Name** | Purchase E-Tickets & Manage Wallet |
| **Feature ID & Name** | F-02: E-Ticketing & Park Operations |
| **Owner** | Nguyễn Phạm Nguyệt Minh |
| **Primary Actor** | Visitor / GenZ Customer |
| **Version** | v1.1 |
| **Inputs Used** | [W1 Function List](../function-list/w1-function-list.md), [SD-UC-02](../use-case/SD-UC-02.md) (v1.1, `SEQ-UC02-A`), [W0 Scope](../function-list/w0-scope.md), [Context Diagram](../context/context-diagram.md) |
| **FRs** | FR-02-01 |
| **Screens** | `S-F02-01` → `S-F02-02` |

---

## 1. Mermaid Diagram

```mermaid
flowchart TD
    subgraph L_V ["Visitor / GenZ Customer"]
        a0((" "))
        a1("Open E-Ticket Catalogue (FR-02-01)")
        a15{" "}
        a8{"Visitor action?"}
        a9("Select ticket type and quantity; continue (FR-02-01)")
        a14(((" ")))
    end
    subgraph L_S ["MySen App Platform"]
        a2{" "}
        a3("Load active ticket types, unit prices, validity and available stock (FR-02-01)")
        a4{"Catalogue result? (FR-02-01)"}
        a5("Display ticket cards, prices and validity conditions (FR-02-01)")
        a6("Display empty state; disable Continue (FR-02-01)")
        a7("Display load error and Retry (FR-02-01)")
        a10("Validate sellable selection, positive quantity and available stock (FR-02-01)")
        a11{"Selection valid? (FR-02-01)"}
        a12("Show selection or stock error (FR-02-01)")
        a13("Pass selection to Checkout; no Order created (FR-02-01)")
    end

    a0 --> a1
    a1 --> a2
    a2 --> a3
    a3 --> a4
    a4 -->|"[available]"| a5
    a4 -->|"[empty]"| a6
    a4 -->|"[load error]"| a7
    a5 --> a15
    a6 --> a15
    a7 --> a15
    a15 --> a8
    a8 -->|"[select available ticket]"| a9
    a8 -->|"[retry or reload]"| a2
    a8 -->|"[exit]"| a14
    a9 --> a10
    a10 --> a11
    a11 -->|"[yes]"| a13
    a11 -->|"[no]"| a12
    a12 --> a15
    a13 --> a14
```

---

## 2. Node Trace Table

| Node ID | Node Label / Action | Lane | Ref (FR ID / Business Rule) | Sequence step |
| :---- | :---- | :---- | :---- | :---- |
| `a0` | Start: open Tickets | Visitor / GenZ Customer | — | A01 |
| `a1` | Open E-Ticket Catalogue | Visitor / GenZ Customer | FR-02-01 | A01 |
| `a2` | Merge initial load and retry | MySen App Platform | — | A02 |
| `a3` | Load active ticket types, unit prices, validity and available stock | MySen App Platform | FR-02-01 | A02–A05 |
| `a4` | Catalogue result? | MySen App Platform | FR-02-01 | A04–A05, A11, A13 |
| `a5` | Display ticket cards, prices and validity conditions | MySen App Platform | FR-02-01 | A06 |
| `a6` | Display empty state; disable Continue | MySen App Platform | FR-02-01 | A11–A12 |
| `a7` | Display load error and Retry | MySen App Platform | FR-02-01 | A13–A14 |
| `a15` | Merge displayed catalogue state and selection error | Visitor / GenZ Customer | — | A06, A10, A12, A14 |
| `a8` | Visitor action? | Visitor / GenZ Customer | — | A07, A14 |
| `a9` | Select ticket type and quantity; continue | Visitor / GenZ Customer | FR-02-01 | A07–A09 |
| `a10` | Validate sellable selection, positive quantity and available stock | MySen App Platform | FR-02-01 | A08–A10 |
| `a11` | Selection valid? | MySen App Platform | FR-02-01 | A09–A10 |
| `a12` | Show selection or stock error | MySen App Platform | FR-02-01 | A10 |
| `a13` | Pass selection to Checkout; no Order created | MySen App Platform | FR-02-01 | A09; W1 handoff (actual navigation is an AD boundary, not a separate SD message) |
| `a14` | End: handoff or exit | Visitor / GenZ Customer | — | A09 / navigation |

---

## 3. Branch Tests (Given / When / Then)

| Test ID | Branch / Condition | Given | When | Then |
| :---- | :---- | :---- | :---- | :---- |
| BT-A01 | a4 available; a11 yes | Active ticket with sufficient stock | Select a positive quantity and continue | Show valid selection in Checkout; no Order exists. |
| BT-A02 | a4 empty | No sellable tickets | Open catalogue | Show empty state; no checkout handoff. |
| BT-A03 | a4 load error | Catalogue cannot be retrieved | Open or reload | Show Retry; reload on request. |
| BT-A04 | a11 no | Invalid quantity or insufficient stock | Continue | Reject selection; no Order created. |
| BT-A05 | a8 exit | Visitor is browsing | Leave catalogue | End without payment or Order. |

---

## 4. Object States Used

* `Ticket Selection [Local / Validated]` (analysis-level selection, not an Order).

---

## 5. Verification Log & FR Coverage

* **FR Coverage Count:** 1 of 1 mapped W1 functions represented (FR-02-01).
* **Structural audit:** all diagram nodes have trace entries; decision outputs have explicit guards; all nodes are reachable from a start and can reach a final node.
* **Review status:** structural checks completed; Mermaid rendering and implementation acceptance tests pending.
* **Boundary:** This activity reads catalogue data; final price and availability are revalidated in [AD-UC-02B](AD-UC-02B.md).
