# AD-UC-05 — Earn Loyalty Coins & Redeem Vouchers

| Attribute | Value |
|---|---|
| Use Case ID | UC-05 |
| Use Case Name | Earn Loyalty Coins & Redeem Vouchers |
| Feature ID & Name | F-04: Gamification & Loyalty Engine |
| Owner | Đoàn Thị Bảo Ngân |
| Primary Actor | Visitor / GenZ Customer |
| Inputs Used | Sequence Diagram (`P1-A` to `P3-alt3b`, `SD-UC-05`), Function List W1 (`w1-function-list.md`, `FR-04-02`, `FR-04-05` to `FR-04-11`) |

---

## 1. Activity Diagram

### 1.1 Swimlanes

| Lane | Lane type | Role in this UC | Node count |
|---|---|---|---|
| Visitor / GenZ Customer | Actor | Open the app, scan QR, make purchases, select and present vouchers | 5 |
| MySen App Platform | Internal system | Check daily claim, add coins, milestone evaluation, voucher issuance, end-of-day job | 26 |
| GPS Service | External system | Verify check-in location | 1 |
| F&B Partner POS | External system | Verify, apply or reject vouchers at the counter | 5 |

### 1.2 Mermaid Code

```mermaid
flowchart TD
    S1([Start])
    E1([End])
    S2([Scheduled job: end of day])
    E2([End scheduled job])

    subgraph LC["Visitor / GenZ Customer"]
        c1["Open MySen App"]
        c2["QR scan / GPS check-in"]
        c3["Purchase ticket / F&B / retail"]
        c4["Select F&B voucher to redeem"]
        c5["Present voucher at POS counter"]
    end

    subgraph LP["MySen App Platform"]
        d0{"Customer action?"}
        p1("Check daily claim status (FR-04-05)")
        d1{"Claimed today? (FR-04-06)"}
        p2("Add +100 coins, update streak, record claim (FR-04-05)")
        p4("Send check-in data: userID, location, timestamp (FR-04-07)")
        d2{"Check-in valid? (FR-04-02)"}
        p5("Add activity-based coins for check-in (FR-04-07)")
        p7("Validate transaction (FR-04-08)")
        d3{"Transaction eligible? (FR-04-08)"}
        p8("Add activity-based coins for purchase (FR-04-08)")
        p10("Compare coin balance with normal and major thresholds (FR-04-10)")
        d4{"Normal / major / below threshold? (FR-04-10)"}
        p11("Show progress toward next milestone (FR-04-10)")
        d6{"Normal milestone already claimed? (FR-04-11)"}
        p13("Mark achieved, generate normal reward entitlement (FR-04-10)")
        d7{"Verified park visit? (FR-04-10)"}
        p15("Mark achieved, generate premium entitlement (FR-04-10)")
        p16("Keep major reward locked, show 'Visit Dam Sen or make a qualifying purchase' (FR-04-10)")
        d8{"Enough coins for voucher cost? (FR-04-10)"}
        p19("Deduct coins, issue voucher code, record history (FR-04-10)")
        p21("Record voucher as REDEEMED, update history (FR-04-10)")
        pErr("Show rejection message or ignore transaction (FR-04-02, FR-04-06, FR-04-08, FR-04-10, FR-04-11)")
        j1{"Claimed today? (FR-04-09)"}
        q2("Push 'Your streak is at risk. Log in today to keep it!' (FR-04-09)")
        j2{"Claimed by day cutoff? (FR-04-09)"}
        q3("Reset streak to 0, push 'Your streak has ended' (FR-04-09)")
    end

    subgraph LG["GPS Service"]
        g1["Validate check-in location (FR-04-02)"]
    end

    subgraph LF["F&B Partner POS"]
        f1["Send transaction data: userID, transactionID, amount"]
        f2["Verify voucher code and status (FR-04-10)"]
        d9{"Voucher valid? (FR-04-10)"}
        f3["Apply voucher at checkout, mark used (FR-04-10)"]
        f4["Reject voucher at checkout (FR-04-10)"]
    end

    S1 --> d0
    d0 -->|"[open app]"| c1
    d0 -->|"[check-in]"| c2
    d0 -->|"[purchase]"| c3
    d0 -->|"[redeem voucher]"| c4
    d0 -->|"[exit]"| E1

    c1 --> p1 --> d1
    d1 -->|"[no]"| p2
    d1 -->|"[yes]"| pErr
    p2 --> p10

    c2 --> p4 --> g1 --> d2
    d2 -->|"[yes]"| p5
    d2 -->|"[no]"| pErr
    p5 --> p10

    c3 --> f1 --> p7 --> d3
    d3 -->|"[yes]"| p8
    d3 -->|"[no]"| pErr
    p8 --> p10

    p10 --> d4
    d4 -->|"[below threshold]"| p11
    p11 --> d0
    d4 -->|"[normal 1,000 / 1,500 / 2,000]"| d6
    d6 -->|"[yes]"| pErr
    d6 -->|"[no]"| p13
    p13 --> d0
    d4 -->|"[major 5,000 / 15,000 / 25,000]"| d7
    d7 -->|"[yes]"| p15
    d7 -->|"[no]"| p16
    p15 --> d0
    p16 --> d0

    c4 --> d8
    d8 -->|"[no]"| pErr
    d8 -->|"[yes]"| p19
    p19 --> c5 --> f2 --> d9
    d9 -->|"[yes]"| f3
    f3 --> p21
    p21 --> d0
    d9 -->|"[no]"| f4
    f4 --> pErr

    pErr --> d0

    S2 --> j1
    j1 -->|"[yes]"| E2
    j1 -->|"[no]"| q2
    q2 --> j2
    j2 -->|"[yes]"| E2
    j2 -->|"[no]"| q3
    q3 --> E2

    classDef endpoint fill:#0F172A,stroke:#0F172A,color:#FFFFFF
    classDef decision fill:#FEF3C7,stroke:#F59E0B,color:#0F172A
    classDef action fill:#FFFFFF,stroke:#CBD5E1,color:#0F172A
    class S1,E1,S2,E2 endpoint
    class d0,d1,d2,d3,d4,d6,d7,d8,j1,j2 decision
    class d9 decision
    class p1,p2,p4,p5,p7,p8,p10,p11,p13,p15,p16,p19,p21,pErr,q2,q3,g1,f1,f2,f3,f4,c1,c2,c3,c4,c5 action
    style LC fill:#E0F2FE,stroke:#0369A1
    style LP fill:#E6F4EE,stroke:#00875A
    style LG fill:#F1F5F9,stroke:#64748B
    style LF fill:#F1F5F9,stroke:#64748B
```

Legend: all rejection and skip branches are merged into the `pErr` node in the Platform lane. All loops return to `d0`. Each `subgraph` is one swimlane.

---

## 2. Node Trace Table

### 2.1 Node → FR trace (W1 Function List)

The Priority column is taken from the Initial priority in W1.

| Node ID | Lane | Type | FR ID | FR name (W1) | Priority | Sequence |
|---|---|---|---|---|---|---|
| S1 | Platform | Start | — | — | — | — |
| c1 | Visitor | User action | — | — | — | P1-A |
| c2 | Visitor | User action | — | — | — | P1-B |
| c3 | Visitor | User action | — | — | — | P1-C |
| c4 | Visitor | User action | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 1 |
| c5 | Visitor | User action | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| d0 | Platform | Decision | — | — | — | — |
| p1 | Platform | System action | FR-04-05 | Claim daily login streak reward | Must | P1-A |
| d1 | Platform | Decision | FR-04-06 | Prevent duplicate daily reward claims | Must | P1-A |
| p2 | Platform | System action | FR-04-05 | Claim daily login streak reward | Must | P1-A |
| p4 | Platform | System action | FR-04-07 | Award coins for verified park GPS check-in | Must | P1-B |
| g1 | GPS Service | External system | FR-04-02 | Validate checkpoint QR & GPS geofence (Anti-cheat) | Must | P1-B |
| d2 | Platform | Decision | FR-04-02 | Validate checkpoint QR & GPS geofence (Anti-cheat) | Must | P1-B |
| p5 | Platform | System action | FR-04-07 | Award coins for verified park GPS check-in | Must | P1-B |
| f1 | F&B Partner POS | External system | FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | P1-C |
| p7 | Platform | System action | FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | P1-C |
| d3 | Platform | Decision | FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | P1-C |
| p8 | Platform | System action | FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | P1-C |
| p10 | Platform | System action | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3 |
| d4 | Platform | Decision | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3, P3-alt1, P3-alt3 |
| p11 | Platform | System action | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3 |
| d6 | Platform | Decision | FR-04-11 | Prevent duplicate milestone reward claims | Must | P3-alt2 |
| p13 | Platform | System action | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt1 |
| d7 | Platform | Decision | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt3 |
| p15 | Platform | System action | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt3a |
| p16 | Platform | System action | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | P3-alt3b |
| d8 | Platform | Decision | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 1 |
| p19 | Platform | System action | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 1 |
| f2 | F&B Partner POS | External system | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| d9 | F&B Partner POS | Decision | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| f3 | F&B Partner POS | External system | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| p21 | Platform | System action | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| f4 | F&B Partner POS | External system | FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | SD-UC-05 Phase 2 |
| pErr | Platform | System action (merged) | FR-04-02, FR-04-06, FR-04-08, FR-04-10, FR-04-11 | See the matching FR for each rejection branch | Must / Should | P1-A-alt1, P1-B (error branch), P1-C (error branch), P3-alt2, SD-UC-05 Phase 2 |
| S2 | Platform | Start | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-A, P2-B |
| j1 | Platform | Decision | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-A |
| q2 | Platform | System action | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-A |
| j2 | Platform | Decision | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-B |
| q3 | Platform | System action | FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | P2-B |
| E1, E2 | — | End | — | — | — | — |

### 2.2 FR coverage matrix

| FR ID | FR name (W1) | Priority | Nodes in diagram | Note |
|---|---|---|---|---|
| FR-04-02 | Validate checkpoint QR & GPS geofence (Anti-cheat) | Must | g1, d2, pErr | Originally traced to UC-04; UC-05 reuses it at check-in |
| FR-04-05 | Claim daily login streak reward | Must | p1, p2 | |
| FR-04-06 | Prevent duplicate daily reward claims | Must | d1, pErr | |
| FR-04-07 | Award coins for verified park GPS check-in | Must | p4, p5 | |
| FR-04-08 | Award loyalty coins for eligible POS/ticket purchases | Should | f1, p7, d3, p8, pErr | |
| FR-04-09 | Monitor daily streak & send at-risk / reset notifications | Should | S2, j1, q2, j2, q3 | |
| FR-04-10 | Evaluate normal & major loyalty milestones & redeem vouchers | Should | c4, c5, p10, d4, p11, p13, d7, p15, p16, d8, p19, f2, d9, f3, p21, f4 | Covers normal and major tiers (major needs verified visit) and voucher redemption |
| FR-04-11 | Prevent duplicate milestone reward claims | Must | d6, pErr | |

---

## 3. Branch Tests

| Test ID | Node | Guard | Path | Given | When | Then | FR |
|---|---|---|---|---|---|---|---|
| BT-01 | d1 | [no] | c1→p1→d1→p2→p10→d4→p11→d0 | User has not claimed today's reward; current streak is 3 days | Open MySen App and claim the daily reward | Add 100 coins, streak increases to 4, claim recorded for today | FR-04-05 |
| BT-02 | d1 | [yes] | c1→p1→d1→pErr→d0 | User has already claimed today's reward | Reopen the app and claim again | No coins added; shows "Daily reward already claimed" | FR-04-06 |
| BT-03 | d2 | [yes] | c2→p4→g1→d2→p5→p10→d4→p11→d0 | User is inside the park; GPS Service confirms location | Scan QR or check in by GPS | Activity-based coins added and the amount shown | FR-04-07 |
| BT-04 | d2 | [no] | c2→p4→g1→d2→pErr→d0 | Location is outside park boundary or QR code is invalid | Perform check-in | Check-in rejected, no coins added, error shown | FR-04-02 |
| BT-05 | d3 | [yes] | c3→f1→p7→d3→p8→p10→d4→p11→d0 | POS sends a valid transaction with an unused transactionID | User buys a ticket or F&B | Coins added according to transaction value; "+X Coins" shown | FR-04-08 |
| BT-06 | d3 | [no] | c3→f1→p7→d3→pErr→d0 | Duplicate transactionID or transaction not eligible | POS sends transaction data | Transaction ignored, no coins added | FR-04-08 |
| BT-07 | d4 | [below threshold] | p10→d4→p11→d0 | Balance is 700 coins; next milestone is 1,000 | Balance is updated | Progress toward the next milestone shown; no reward created | FR-04-10 |
| BT-08 | d6 | [no] | p10→d4→d6→p13→d0 | Balance reaches 1,000 coins; normal milestone not yet claimed | System compares against the threshold | Milestone marked achieved, normal reward created, "Normal milestone reward unlocked!" shown | FR-04-10 |
| BT-09 | d6 | [yes] | p10→d4→d6→pErr→d0 | Balance reaches 1,500 coins; this milestone was claimed before | System compares against the threshold | No new reward created; "Reward already claimed" shown | FR-04-11 |
| BT-10 | d7 | [yes] | p10→d4→d7→p15→d0 | Balance reaches 5,000 coins; a verified visit record exists | System checks the major milestone | Milestone marked achieved, premium reward created, "Major Reward Unlocked!" shown | FR-04-10 |
| BT-11 | d7 | [no] | p10→d4→d7→p16→d0 | Balance reaches 15,000 coins; no verified visit record | System checks the major milestone | Reward stays locked; hint to visit Dam Sen or make a qualifying purchase shown | FR-04-10 |
| BT-12 | j1 | [yes] | S2→j1→E2 | User already claimed today's reward | End-of-day job runs | No reminder sent; job ends | FR-04-09 |
| BT-13 | j1, j2 | [no], [yes] | S2→j1→q2→j2→E2 | No reward claimed when job runs, but claimed before cutoff | Job sends reminder, then checks again at cutoff | "Streak is at risk" reminder sent; streak kept | FR-04-09 |
| BT-14 | j2 | [no] | S2→j1→q2→j2→q3→E2 | No claim made by cutoff | Job checks cutoff | Streak reset to 0; "Streak has ended" notification sent | FR-04-09 |
| BT-15 | d8 | [no] | c4→d8→pErr→d0 | Balance is lower than the voucher cost | User selects an F&B voucher to redeem | Coins not deducted; insufficient-coins message shown | FR-04-10 |
| BT-16 | d8 | [yes] | c4→d8→p19→c5→f2→d9→f3→p21→d0 | Balance covers the voucher; voucher is still valid | User selects and redeems the voucher | Coins deducted, voucher code issued, redemption recorded in history | FR-04-10 |
| BT-17 | d9 | [yes] | c5→f2→d9→f3→p21→d0 | Voucher code is valid and unused | User presents the voucher at the partner POS | POS applies the discount; voucher marked used; history updated | FR-04-10 |
| BT-18 | d9 | [no] | c5→f2→d9→f4→pErr→d0 | Voucher code is already used or expired | User presents the voucher at the partner POS | POS rejects it; voucher status unchanged | FR-04-10 |

---

## 4. Assumptions & Scope

### 4.1 Assumptions

| ID | Assumption | Reason |
|---|---|---|
| A-01 | The streak notification is sent from MySen App Platform. A Notification Service lane is not part of UC-05's lane list. | UC-05 lane list in the Scope sheet |
| A-02 | Claiming the daily reward and logging in on the same day are the same state. The end-of-day job uses the shared "Claimed today?" state. | Streak increases only when the daily reward is claimed (FR-04-05) |
| A-03 | Milestone thresholds: normal 1,000 / 1,500 / 2,000 coins; major 5,000 / 15,000 / 25,000 coins, requiring a verified visit. | W1 FR-04-10 (`1k–2k`, `5k–25k`); Sequence P3 |
| A-04 | Every branch returns to d0, through pErr when a rejection occurs. Milestone rewards are evaluated after each coin credit at p10. | Sequence P1 and P3 |
| A-05 | FR numbering follows W1 (`w1-function-list.md`). Exchanging coins for a voucher and verifying the voucher at the POS fall under FR-04-10, because W1 describes redeeming coins for single-use F&B vouchers verified at the F&B Partner POS. Priorities use the Initial priority in W1; effective priority from W4 has not been checked. | W1 FR-04-10 |
| A-06 | The voucher redemption flow comes from SD-UC-05 (Phase 1 and Phase 2). | SD-UC-05 |

### 4.2 FRs not shown in this diagram

| FR ID | Reason |
|---|---|
| FR-04-01, FR-04-03, FR-04-04 | Belong to UC-04 (Quest Hub, storybook, XP and badge) |

### 4.3 Object states

| Object | State | Node in diagram |
|---|---|---|
| Daily Login Streak | Active (incremented) | p2 |
| Daily Login Streak | At Risk | q2 |
| Daily Login Streak | Reset (0) | q3 |
| Milestone Reward | Locked | p16 (major tier, no verified visit yet) |
| Milestone Reward | Unlocked | p13 (normal tier), p15 (major tier) |
| Milestone Reward | Claimed | recorded at p13 and p15; d6 blocks re-claim through pErr |
| Loyalty Voucher | Issued (active) | p19 |
| Loyalty Voucher | REDEEMED | p21 |
| Loyalty Voucher | Expired | no dedicated node; handled at d9 [no] through f4 (BT-18) |

---

## 5. Peer Review

Reviewing team: __________ · Date sent: __/__/2026 · Date returned: __/__/2026

| Item | Status |
|---|---|
| Folder handed to the reviewing team | ☐ |
| Review comments received | ☐ |
| Each comment addressed | ☐ |
