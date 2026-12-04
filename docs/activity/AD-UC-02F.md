# AD-UC-02F: Ticket Operations Administration

## Header Table

| Attribute | Value |
| :---- | :---- |
| **Use Case ID** | UC-02 |
| **Use Case Name** | Purchase E-Tickets & Manage Wallet |
| **Feature ID & Name** | F-02: E-Ticketing & Park Operations |
| **Owner** | Nguyễn Phạm Nguyệt Minh |
| **Primary Actor** | Staff & Admin |
| **Version** | v1.1 |
| **Inputs Used** | [W1 Function List](../function-list/w1-function-list.md), [SD-UC-02](../use-case/SD-UC-02.md) (v1.1, `SEQ-UC02-F`), [W0 Scope](../function-list/w0-scope.md), [Context Diagram](../context/context-diagram.md) |
| **FRs** | FR-02-08, FR-02-09, FR-02-13 |
| **Screens** | `S-F06-01` (Ticket Operations sections) |

---

## 1. Mermaid Diagram

### Ticket types and pricing

```mermaid
flowchart TD
    subgraph L_A ["Staff & Admin"]
        f0((" "))
        f1("Open SKU and pricing management (FR-02-08)")
        f3("Enter or update SKU name, price, validity and active flag (FR-02-08)")
        f8(((" ")))
    end
    subgraph L_S ["MySen App Platform"]
        f2("Load ticket types and pricing rules for authorized staff (FR-02-08)")
        f4("Validate role and submitted SKU fields (FR-02-08)")
        f5{"Authorized and valid input? (FR-02-08)"}
        f6("Save SKU / pricing and reflect changes in catalogue (FR-02-08)")
        f7("Show validation or permission error; do not save (FR-02-08)")
    end

    f0 --> f1
    f1 --> f2
    f2 --> f3
    f3 --> f4
    f4 --> f5
    f5 -->|"[yes]"| f6
    f5 -->|"[no]"| f7
    f6 --> f8
    f7 --> f8
```

### Combo and group packages

```mermaid
flowchart TD
    subgraph L_A ["Staff & Admin"]
        k0((" "))
        k1("Open combo / group package builder (FR-02-09)")
        k3("Submit multi-ticket bundle with F&B / attraction entitlements (FR-02-09)")
        k8(((" ")))
    end
    subgraph L_S ["MySen App Platform"]
        k2("Load ticket and entitlement components (FR-02-09)")
        k4("Validate bundle definition and entitlement links (FR-02-09)")
        k5{"Package valid? (FR-02-09)"}
        k6("Persist bundle and publish combo SKU (FR-02-09)")
        k7("Show invalid bundle error; do not publish (FR-02-09)")
    end

    k0 --> k1
    k1 --> k2
    k2 --> k3
    k3 --> k4
    k4 --> k5
    k5 -->|"[yes]"| k6
    k5 -->|"[no]"| k7
    k6 --> k8
    k7 --> k8
```

### Daily ticket reconciliation report

```mermaid
flowchart TD
    subgraph L_A ["Staff & Admin"]
        f20((" "))
        f21("Request daily settlement export (FR-02-13)")
        f24("Download reconciliation report (FR-02-13)")
        f25(((" ")))
    end
    subgraph L_S ["MySen App Platform"]
        f22("Aggregate gross sales, gateway fees and completed refunds by channel (FR-02-13)")
        f23("Generate settlement export file (FR-02-13)")
    end

    f20 --> f21
    f21 --> f22
    f22 --> f23
    f23 --> f24
    f24 --> f25
```

---

## 2. Node Trace Table

| Node ID | Node Label / Action | Lane | Ref (FR ID / Business Rule) | Sequence step |
| :---- | :---- | :---- | :---- | :---- |
| `f0` | Start: ticket administration | Staff & Admin | — | F01 |
| `f1` | Open SKU and pricing management | Staff & Admin | FR-02-08 | F01–F02 |
| `f2` | Load ticket types and pricing rules for authorized staff | MySen App Platform | FR-02-08 | F03–F06 |
| `f3` | Enter or update SKU name, price, validity and active flag | Staff & Admin | FR-02-08 | F07–F08 |
| `f4` | Validate role and submitted SKU fields | MySen App Platform | FR-02-08 | F09; W1 authorization |
| `f5` | Authorized and valid input? | MySen App Platform | FR-02-08 | F09–F10; W1 validation |
| `f6` | Save SKU / pricing and reflect changes in catalogue | MySen App Platform | FR-02-08 | F09–F12; W1 catalogue update |
| `f7` | Show validation or permission error; do not save | MySen App Platform | FR-02-08 | W1 validation; SD detail missing |
| `f8` | End: save result | Staff & Admin | — | F12 |
| `k0` | Start: configure combo | Staff & Admin | — | F13 |
| `k1` | Open combo / group package builder | Staff & Admin | FR-02-09 | F13–F14 |
| `k2` | Load ticket and entitlement components | MySen App Platform | FR-02-09 | F15–F18 |
| `k3` | Submit multi-ticket bundle with F&B / attraction entitlements | Staff & Admin | FR-02-09 | F19–F20 |
| `k4` | Validate bundle definition and entitlement links | MySen App Platform | FR-02-09 | F21; design validation |
| `k5` | Package valid? | MySen App Platform | FR-02-09 | F21–F22; design validation |
| `k6` | Persist bundle and publish combo SKU | MySen App Platform | FR-02-09 | F21–F24 |
| `k7` | Show invalid bundle error; do not publish | MySen App Platform | FR-02-09 | Design validation; SD detail missing |
| `k8` | End: publication result | Staff & Admin | — | F24 |
| `f20` | Start: request daily report | Staff & Admin | — | F25 |
| `f21` | Request daily settlement export | Staff & Admin | FR-02-13 | F25–F26 |
| `f22` | Aggregate gross sales, gateway fees and completed refunds by channel | MySen App Platform | FR-02-13 | F27–F28 |
| `f23` | Generate settlement export file | MySen App Platform | FR-02-13 | F29 |
| `f24` | Download reconciliation report | Staff & Admin | FR-02-13 | F30 |
| `f25` | End: export delivered | Staff & Admin | — | F30 |

---

## 3. Branch Tests (Given / When / Then)

| Test ID | Branch / Condition | Given | When | Then |
| :---- | :---- | :---- | :---- | :---- |
| BT-F01 | f5 yes | Authorized staff submits valid SKU fields | Save | Persist and reflect new price/availability in catalogue. |
| BT-F02 | f5 no | Invalid fields or no permission | Save | Reject; no catalogue change. |
| BT-F03 | k5 yes | Valid multi-ticket bundle with linked entitlements | Publish | Publish combo SKU; linked vouchers are issued on paid purchase in AD-UC-02B. |
| BT-F04 | k5 no | Invalid bundle or entitlement reference | Publish | Do not publish; return validation error (design detail). |
| BT-F05 | f20 export | Finance staff requests daily settlement report | Generate report | Export gross sales, gateway fees and completed refunds by payment channel. |

---

## 4. Object States Used

* `Ticket SKU [Active / Inactive]` (W1 active toggle).
* `Combo SKU [Published]`; `Settlement Report [Generated]` (analysis labels).

---

## 5. Verification Log & FR Coverage

* **FR Coverage Count:** 3 of 3 mapped W1 functions represented (FR-02-08, FR-02-09, FR-02-13).
* **Structural audit:** all diagram nodes have trace entries; decision outputs have explicit guards; all nodes are reachable from a start and can reach a final node.
* **Review status:** structural checks completed; Mermaid rendering and implementation acceptance tests pending.
* **Scope:** combo configuration and publication are covered here; linked entitlement voucher issuance on a paid purchase is covered in AD-UC-02B (FR-02-09), traced to B38a–B38b and B50a–B50b in SD v1.1.
* **Authorization:** staff roles and detailed field validation limits must be confirmed. The design models rejection without inventing field constraints.
* **Screen reference:** S-F06-01 Ticket Operations sections are implied by W1 L3; new tabs/specification remain to be synchronized.
