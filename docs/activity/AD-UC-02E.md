# AD-UC-02E: Gate QR Validation, Entry Log and Offline Synchronization

## Header Table

| Attribute | Value |
| :---- | :---- |
| **Use Case ID** | UC-02 |
| **Use Case Name** | Purchase E-Tickets & Manage Wallet |
| **Feature ID & Name** | F-02: E-Ticketing & Park Operations |
| **Owner** | Nguyễn Phạm Nguyệt Minh |
| **Primary Actor** | Staff & Admin (Gate Staff); System |
| **Version** | v1.1 |
| **Inputs Used** | [W1 Function List](../function-list/w1-function-list.md), [SD-UC-02](../use-case/SD-UC-02.md) (v1.1, `SEQ-UC02-E`), [W0 Scope](../function-list/w0-scope.md), [Context Diagram](../context/context-diagram.md) |
| **FRs** | FR-02-05, FR-02-06, FR-02-07 |
| **Screens** | Gate scanner UI (ID TBD); `S-F06-01` |

---

## 1. Mermaid Diagram

### QR validation at gate

```mermaid
flowchart TD
    subgraph L_G ["Staff & Admin (Gate Staff)"]
        e0((" "))
        e1("Scan visitor QR credential (FR-02-05)")
        e10(((" ")))
    end
    subgraph L_S ["MySen App Platform"]
        e2{"Connection available? (FR-02-07)"}
        e3("Verify QR signature, ACTIVE status and validity date (FR-02-05)")
        e4{"QR valid and ticket eligible? (FR-02-05)"}
        e5("Atomically mark ticket USED; record entry log and update gate count (FR-02-05)")
        e6("Return ALLOW ENTRY (FR-02-05)")
        e7("Return DENY ENTRY with rejection reason (FR-02-05)")
        e8("Buffer offline scan event locally for reconciliation (FR-02-07)")
        e9("Show buffered / not yet centrally verified status (FR-02-07)")
    end

    e0 --> e1
    e1 --> e2
    e2 -->|"[yes]"| e3
    e2 -->|"[no]"| e8
    e8 --> e9
    e9 --> e10
    e3 --> e4
    e4 -->|"[yes]"| e5
    e5 --> e6
    e6 --> e10
    e4 -->|"[no: invalid, used, expired or refunded]"| e7
    e7 --> e10
```

### Entry log and daily count

```mermaid
flowchart TD
    subgraph L_A ["Staff & Admin"]
        l0((" "))
        l1("Open entry log and daily count view (FR-02-06)")
        l4(((" ")))
    end
    subgraph L_S ["MySen App Platform"]
        l2("Retrieve timestamped scans and real-time totals by ticket category (FR-02-06)")
        l3("Display gate log and daily totals (FR-02-06)")
    end

    l0 --> l1
    l1 --> l2
    l2 --> l3
    l3 --> l4
```

### Independent offline scan synchronization

```mermaid
flowchart TD
    subgraph L_S ["MySen App Platform"]
        s0((" "))
        s1("Send buffered offline scan batch (FR-02-07)")
        s2("Reconcile buffered scan events idempotently (FR-02-07)")
        s3{"Event reconciliation outcome? (FR-02-07)"}
        s4("Apply valid new event once; update log once (FR-02-07)")
        s5("Acknowledge duplicate without new check-in (FR-02-07)")
        s6("Report rejected or unresolved event; no duplicate check-in (FR-02-07)")
        s7{" "}
        s8("Mark acknowledged events processed; retain unresolved items (FR-02-07)")
        s9("Show sync outcome or partial issues (FR-02-07)")
        s10(((" ")))
    end

    s0 --> s1
    s1 --> s2
    s2 --> s3
    s3 -->|"[new valid]"| s4
    s3 -->|"[duplicate]"| s5
    s3 -->|"[rejected or unresolved]"| s6
    s4 --> s7
    s5 --> s7
    s6 --> s7
    s7 --> s8
    s8 --> s9
    s9 --> s10
```

---

## 2. Node Trace Table

| Node ID | Node Label / Action | Lane | Ref (FR ID / Business Rule) | Sequence step |
| :---- | :---- | :---- | :---- | :---- |
| `e0` | Start: scan E-Ticket QR | Staff & Admin (Gate Staff) | — | E01 |
| `e1` | Scan visitor QR credential | Staff & Admin (Gate Staff) | FR-02-05 | E01–E02 |
| `e2` | Connection available? | MySen App Platform | FR-02-07 | E13–E15 |
| `e3` | Verify QR signature, ACTIVE status and validity date | MySen App Platform | FR-02-05 | E03–E04 |
| `e4` | QR valid and ticket eligible? | MySen App Platform | FR-02-05 | E05, E11 |
| `e5` | Atomically mark ticket USED; record entry log and update gate count | MySen App Platform | FR-02-05; FR-02-06 | E05–E08 |
| `e6` | Return ALLOW ENTRY | MySen App Platform | FR-02-05 | E09–E10 |
| `e7` | Return DENY ENTRY with rejection reason | MySen App Platform | FR-02-05 | E11–E12 |
| `e8` | Buffer offline scan event locally for reconciliation | MySen App Platform | FR-02-07 | E13–E14 |
| `e9` | Show buffered / not yet centrally verified status | MySen App Platform | FR-02-07 | E15 |
| `e10` | End: gate result or pending verification | Staff & Admin (Gate Staff) | — | E10, E12, E15 |
| `l0` | Start: open gate log | Staff & Admin | — | E16 |
| `l1` | Open entry log and daily count view | Staff & Admin | FR-02-06 | E16–E17 |
| `l2` | Retrieve timestamped scans and real-time totals by ticket category | MySen App Platform | FR-02-06 | E18–E19 |
| `l3` | Display gate log and daily totals | MySen App Platform | FR-02-06 | E20–E21 |
| `l4` | End: log displayed | Staff & Admin | — | E21 |
| `s0` | Start: terminal reconnects | MySen App Platform | — | E22 |
| `s1` | Send buffered offline scan batch | MySen App Platform | FR-02-07 | E22 |
| `s2` | Reconcile buffered scan events idempotently | MySen App Platform | FR-02-07 | E23–E24 |
| `s3` | Event reconciliation outcome? | MySen App Platform | FR-02-07 | E24–E25 |
| `s4` | Apply valid new event once; update log once | MySen App Platform | FR-02-07; FR-02-05 | E23–E24 |
| `s5` | Acknowledge duplicate without new check-in | MySen App Platform | FR-02-07 | E23–E24 |
| `s6` | Report rejected or unresolved event; no duplicate check-in | MySen App Platform | FR-02-07 | E24–E25 |
| `s7` | Merge per-event sync outcomes | MySen App Platform | — | E25 |
| `s8` | Mark acknowledged events processed; retain unresolved items | MySen App Platform | FR-02-07 | E26–E27; design detail |
| `s9` | Show sync outcome or partial issues | MySen App Platform | FR-02-07 | E28 |
| `s10` | End: batch handled | MySen App Platform | — | E28 |

---

## 3. Branch Tests (Given / When / Then)

| Test ID | Branch / Condition | Given | When | Then |
| :---- | :---- | :---- | :---- | :---- |
| BT-E01 | e2 yes; e4 yes | Authentic ACTIVE valid unused ticket | Scan while online | Atomic USED transition; log entry once; allow entry. |
| BT-E02 | e4 no | Invalid, USED, EXPIRED or refunded ticket | Scan | Deny with reason; do not consume again. |
| BT-E03 | e2 no | Terminal disconnected | Scan | Buffer event; report not centrally verified. |
| BT-E04 | l0 log | Authorized operations staff | Open gate log | Display timestamped scans and current daily totals by category. |
| BT-E05 | s3 new valid | Buffered valid unprocessed event | Terminal reconnects | Apply once and acknowledge. |
| BT-E06 | s3 duplicate | Same buffered event already processed | Replay batch | No duplicate check-in or increment. |
| BT-E07 | s3 rejected or unresolved | Conflicting event or sync issue | Reconcile | Report issue; retain unresolved items for recovery; no duplicate entry. |

---

## 4. Object States Used

* `E-Ticket [ACTIVE → USED]` or `[EXPIRED / Invalidated]`.
* `Scan Event [Buffered / Applied / Duplicate / Rejected / Unresolved]` (analysis labels).
* `Entry Log [Recorded]`.

---

## 5. Verification Log & FR Coverage

* **FR Coverage Count:** 3 of 3 mapped W1 functions represented (FR-02-05, FR-02-06, FR-02-07).
* **Structural audit:** all diagram nodes have trace entries; decision outputs have explicit guards; all nodes are reachable from a start and can reach a final node.
* **Review status:** structural checks completed; Mermaid rendering and implementation acceptance tests pending.
* **Offline policy:** W1 and SD define buffering and reconciliation, but do not authorize physical admission without central validation. Buffered status does not mean entry allowed. Conflict resolution and offline admission policy are TBD.
* **System boundary:** the gate terminal and local buffer are part of the MySen interaction lane in this analysis model; W1 names Turnstile Scanner, while the current Context Diagram names Park Check-in System. Exact hardware boundary remains to confirm.
* **Screen reference:** W1 identifies gate scanner feedback but does not assign a screen ID; the gate log maps to S-F06-01. Proposed scanner ID must be agreed during screen synchronization.
