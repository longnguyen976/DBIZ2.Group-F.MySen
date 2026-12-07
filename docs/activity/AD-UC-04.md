# Activity Diagram: AD-UC-04 Participate in Gamification & Challenges

## Header Table

| Attribute | Value |
| :---- | :---- |
| **Use Case ID** | UC-04 |
| **Use Case Name** | Participate in Gamification & Challenges |
| **Feature ID & Name** | F-04: Gamification & Loyalty Engine |
| **Owner** | Nguyễn Hải Long |
| **Primary Actor** | Visitor / GenZ Customer |
| **Inputs Used** | Context Diagram (`GPS / Location Service`), Sequence Diagram (`SD-UC-04`), Architecture (`ADR-005`), Function List (`w1-function-list.md`: `FR-04-01` to `FR-04-04`) |
| **Version / Status** | v2.0 · Reviewed |

---

## 1. Mermaid Diagram

```mermaid
flowchart TD
    subgraph VIS ["Visitor / GenZ Customer"]
        start(( ))
        a0("Open Quest Hub")
        m0{" "}
        d_cam{"Camera scan<br>available?"}
        a1("Scan checkpoint QR code")
        a1_man("Enter manual plaque code")
        a2("Read unlocked story chapter & badge reward")
        a4("View error message")
        d_retry{"Retry?"}
        stop1((( )))
    end

    subgraph MYSEN ["MySen App Platform"]
        s0("Load active quests, checkpoint progress & coin balance (FR-04-01)")
        m1{" "}
        s1("Decode QR/manual payload & verify HMAC signature (FR-04-02)")
        d1{"Valid HMAC, unexpired token & GPS <= 30m? (FR-04-02)"}
        s_chk("Check user checkpoint completion history (FR-04-04)")
        d2{"Checkpoint already<br>completed? (FR-04-04)"}
        s2("Unlock corresponding story chapter (FR-04-03)")
        s3("Record completion, credit XP & Coins, award badge (FR-04-04)")
        s_disp_ok("Render Storybook reader & Badge unlock modal (FR-04-03, FR-04-04)")
        m_err{" "}
        s_err("Render rejection / duplicate / GPS error notice (FR-04-02, FR-04-04)")
    end

    subgraph GPS ["GPS / Location Service"]
        g1("Provide current device GPS coordinates (FR-04-02)")
    end

    start --> a0 --> s0 --> m0
    m0 --> d_cam
    d_cam -->|"[yes]"| a1 --> m1
    d_cam -->|"[no / fallback]"| a1_man --> m1

    m1 --> g1 --> s1 --> d1
    d1 -->|"[yes]"| s_chk --> d2
    d1 -->|"[no: invalid/expired/outside 30m/no GPS]"| m_err

    d2 -->|"[no: first completion]"| s2 --> s3 --> s_disp_ok --> a2 --> stop1
    d2 -->|"[yes: duplicate scan]"| m_err

    m_err --> s_err --> a4 --> d_retry
    d_retry -->|"[yes]"| m0
    d_retry -->|"[no]"| stop1

    classDef endpoint fill:#0F172A,stroke:#0F172A,color:#FFFFFF
    classDef decision fill:#FEF3C7,stroke:#F59E0B,color:#0F172A
    classDef action fill:#FFFFFF,stroke:#CBD5E1,color:#0F172A
    class start,stop1 endpoint
    class d_cam,d1,d2,d_retry,m0,m1,m_err decision
    class a0,a1,a1_man,a2,a4,s0,s1,s_chk,s2,s3,s_disp_ok,s_err,g1 action
    style VIS fill:#E0F2FE,stroke:#0369A1
    style MYSEN fill:#E6F4EE,stroke:#00875A
    style GPS fill:#F1F5F9,stroke:#64748B
```

---

## 2. Node Trace Table

| Node ID | Node Label / Action | Lane | Kind | Ref (FR ID / ADR) |
| :---- | :---- | :---- | :---- | :---- |
| `start` | Start node (Visitor navigates to Quest Hub) | Visitor / GenZ Customer | Initial | Trigger |
| `a0` | Open Quest Hub | Visitor / GenZ Customer | User action | `FR-04-01` |
| `s0` | Load active quests, checkpoint progress & coin balance | MySen App Platform | System action | `FR-04-01` |
| `m0` | Merge node (Quest Hub scan / retry entry) | Visitor / GenZ Customer | Merge | Structural |
| `d_cam` | Camera scan available? | Visitor / GenZ Customer | Decision | `ADR-005` (Camera fallback) |
| `a1` | Scan checkpoint QR code | Visitor / GenZ Customer | User action | `FR-04-01`, `FR-04-02` |
| `a1_man` | Enter manual plaque code | Visitor / GenZ Customer | User action | `ADR-005` (Fallback flow) |
| `m1` | Merge node (QR scan & manual code input) | MySen App Platform | Merge | Structural |
| `g1` | Provide current device GPS coordinates | GPS / Location Service | External system | `FR-04-02` |
| `s1` | Decode QR/manual payload & verify HMAC signature | MySen App Platform | System action | `FR-04-02`, `ADR-005` |
| `d1` | Valid HMAC, unexpired token & GPS <= 30m? | MySen App Platform | Decision | `FR-04-02`, `ADR-005` |
| `s_chk` | Check user checkpoint completion history | MySen App Platform | System action | `FR-04-04` (Idempotency) |
| `d2` | Checkpoint already completed? | MySen App Platform | Decision | `FR-04-04` (Anti-duplicate) |
| `s2` | Unlock corresponding story chapter | MySen App Platform | System action | `FR-04-03` |
| `s3` | Record completion, credit XP & Coins, award badge | MySen App Platform | System action | `FR-04-04` |
| `s_disp_ok` | Render Storybook reader & Badge unlock modal | MySen App Platform | System action | `FR-04-03`, `FR-04-04` |
| `a2` | Read unlocked story chapter & badge reward | Visitor / GenZ Customer | User action | `FR-04-03`, `FR-04-04` |
| `m_err` | Merge node (Validation failure & duplicate scan) | MySen App Platform | Merge | Structural |
| `s_err` | Render rejection / duplicate / GPS error notice | MySen App Platform | System action | `FR-04-02`, `FR-04-04` |
| `a4` | View error message | Visitor / GenZ Customer | User action | Error handling |
| `d_retry` | Retry? | Visitor / GenZ Customer | Decision | Recovery flow |
| `stop1` | Final node (Activity completion) | Visitor / GenZ Customer | Final | Terminal |

---

## 3. Branch Tests (Given / When / Then)

| Test ID | Node / Guard | Given | When | Then | FR |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `BT-01` | `d1 [yes]`, `d2 [no]` (Boundary inside: `29.9m`) | Visitor is at `29.9m` from checkpoint (`<= 30m`), scans valid unexpired HMAC QR, and has not completed this checkpoint before. | `MySen App Platform` verifies token, GPS, and completion history. | Story chapter unlocks (`FR-04-03`), `+100 XP` and `+50 Coins (Xu)` are credited, badge is awarded (`FR-04-04`), and Storybook + Badge modal render. | `FR-04-02`, `FR-04-03`, `FR-04-04` |
| `BT-02` | `d1 [yes]`, `d2 [no]` (Exact boundary: `30.0m`) | Visitor is at exactly `30.0m` from checkpoint (`<= 30m`) with a valid unexpired QR token and first-time completion. | `MySen App Platform` evaluates geofence condition `<= 30m`. | Verification passes; story chapter unlocks and XP/Coins/Badge are awarded once. | `FR-04-02`, `FR-04-04` |
| `BT-03` | `d1 [no]` (Boundary outside: `30.1m`) | Visitor is at `30.1m` from checkpoint (`> 30m`) and scans a valid QR code. | `MySen App Platform` evaluates geofence condition. | Validation fails (`403 Forbidden`), no story or rewards are granted, and out-of-range error notice is shown. | `FR-04-02` |
| `BT-04` | `d1 [no]` (Expired QR token) | Visitor stands within `10m` of checkpoint but scans a screenshot of an expired QR token. | `MySen App Platform` checks token expiration timestamp at `s1`/`d1`. | Validation fails; error notice informs visitor the QR token has expired; no rewards credited. | `FR-04-02` |
| `BT-05` | `d1 [no]` (GPS denied / unavailable) | Visitor denies browser location permission or GPS service returns no coordinates. | Visitor attempts to scan QR or submit manual code. | `d1` evaluates to `[no]`; system displays location-required error guidance without awarding points. | `FR-04-02` |
| `BT-06` | `d1 [yes]`, `d2 [yes]` (Duplicate scan / Idempotency) | Visitor already completed Checkpoint A earlier and scans Checkpoint A again (or sends concurrent duplicate requests). | `s_chk` queries completion history and `d2` evaluates `Checkpoint already completed?`. | `d2` routes `[yes]` to `s_err`; duplicate reward is blocked (no extra XP/Coins/Badge added), and "Checkpoint already completed" notice is shown. | `FR-04-04` |
| `BT-07` | `d_cam [no / fallback]`, `d1 [yes]` (Manual code) | Visitor camera fails to focus in low light and chooses manual plaque code entry while within `30m` GPS geofence. | Visitor enters valid plaque code (`a1_man`). | Payload passes HMAC & `<= 30m` GPS verification at `d1`, unlocking story and rewards identically to QR scan. | `FR-04-02`, `ADR-005` |
| `BT-08` | `d_retry [yes]` / `[no]` | Visitor receives an out-of-range or scan error (`a4`). | Visitor moves closer and selects `Retry? [yes]` (or cancels with `[no]`). | `[yes]` loops back via `m0` to scan/enter code again; `[no]` terminates the workflow cleanly at `stop1`. | `FR-04-01` |

---

## 4. Object States Used

* `Quest Hub [Loaded]` (`s0`)
* `QR / Manual Token [HMAC & Expiry Verified]` (`s1`, `d1`)
* `Geofence Status [Verified <= 30m]` (`g1`, `d1`)
* `Checkpoint Progress [Completed]` (`s3` — idempotency guard checked at `s_chk` / `d2`)
* `Story Chapter [Unlocked]` (`s2`)
* `Wallet Balance [XP & Coins Credited]` (`s3`)
* `Badge Inventory [Awarded]` (`s3`)

*(Synced with the Object State Index in `docs/activity/activity-index.md`.)*

---

## 5. Screens Touched

| Actor / System Action | Screen ID | UI Component / State |
| :---- | :---- | :---- |
| Open Quest Hub & view active quests / coin balance (`a0`, `s0`) | `S-F04-01` | Quest Hub & QR Scanner (Default state) |
| Scan QR code or enter manual plaque code (`a1`, `a1_man`) | `S-F04-01` | Camera viewfinder / Manual code fallback input |
| View validation / duplicate / GPS error & retry (`s_err`, `a4`, `d_retry`) | `S-F04-01` | Error alert banner & Try Again / Manual Entry actions |
| Read unlocked story chapter & view Badge / XP / Coin modal (`s_disp_ok`, `a2`) | `S-F04-02` | Storybook Reader & Badge Unlock Modal |

---

## 6. Assumptions & Scope Clarifications

| ID | Topic | Clarification / Decision Applied | Reference |
| :---- | :---- | :---- | :---- |
| `A-01` | Verification System Responsibility | Checkpoint QR & GPS validation is executed by the Gamification & Loyalty Service inside `MySen App Platform` (black-box system lane), not a separate external check-in system. | `architecture.md` §3, `ADR-005` |
| `A-02` | Geofence Radius Threshold | Standardized strictly to `<= 30 m` across all artifacts (`W1`, `ADR-005`, `AD-UC-04`, `SD-UC-04`, and `S-F04-01`). | `ADR-005`, `w1-function-list.md` (`FR-04-02`) |
| `A-03` | Story Chapter vs. Badge Unlock Rule | Each verified checkpoint unlocks its corresponding story chapter (`FR-04-03`), credits XP + Coins, and awards the checkpoint/zone badge upon completion criteria (`FR-04-04`) once per user (`idempotent`). | `w1-function-list.md` (`FR-04-03`, `FR-04-04`) |
| `A-04` | Manual Code Fallback | Supported when camera scanning fails (`ADR-005`), still subject to the exact same `<= 30 m` GPS geofence check and idempotency rules. | `ADR-005`, `S-F04-01` |

---

## 7. Verification Log & FR Coverage

* **FR Coverage Count:** 4 of 4 FRs covered (`FR-04-01`, `FR-04-02`, `FR-04-03`, `FR-04-04`).
* **Verification Checklist:**
  * [x] Renders cleanly in Mermaid (`flowchart TD` with explicit swimlane subgraphs).
  * [x] Every decision (`d_cam`, `d1`, `d2`, `d_retry`) has mutually exclusive, exhaustive guards (`[yes]` / `[no]`).
  * [x] Proper UML merge nodes (`m0`, `m1`, `m_err`) used before multi-incoming actions/decisions.
  * [x] System rendering actions placed in `MySen App Platform`; user observation/input actions placed in `Visitor / GenZ Customer`.
  * [x] Boundary tests cover `29.9m`, `30.0m`, `30.1m`, expired QR, missing GPS, duplicate scans, and manual code fallback.
