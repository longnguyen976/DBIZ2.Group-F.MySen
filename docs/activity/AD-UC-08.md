# AD-UC-08 — Manage Marketing & Promotion Campaigns (Campaigns & Push Notifications)

| Attribute | Value |
|---|---|
| Use case | UC-08 — Manage Marketing & Promotion Campaigns (campaigns & push notifications) |
| Feature | F-06 Admin Operations & Analytics |
| Owner | Lê Thành Hiệp (Student ID 2411560014) |
| FRs in scope | FR-06-01, FR-06-02, FR-06-03, FR-06-10 |
| Data source | `Group_F_Function_List___Cost_DBIZ2.xlsx` — sheets *Scope*, *FunctionList*, *Prioritization* (Initial & Effective priority); mirrored in `function-list/w1-function-list.md` |
| Sequence in Excel | S-06 (campaign), S-06-alt1 (code limit), S-07 (push) |
| Status | Revised draft (logic fixes R-01 to R-05 below) · Steps 1–5 complete · Peer Review: waiting for the peer group (see Section 7) |

> Quoted UI texts in this document are English renderings of the Vietnamese UI strings.

## Revision notes (what changed in this version, and why)

| # | Where | Problem found | Change made |
|---|---|---|---|
| R-01 | `s13 → v2`, `s7 → k2` | The diagram was one single chain: campaign activation → push composition → push delivery → code redemption. That made a push mandatory before any code could be redeemed, and made push composition wait for the campaign to become Active. Neither is in the EARS criteria: FR-06-01, FR-06-02 and FR-06-03 have three different triggers (Marketing saves a campaign, Marketing composes a push, a Visitor enters a code). | Split into three flows with their own Start nodes: `st1` (create campaign), `st2` (compose push), `st3` (checkout with a code). `s13` now ends at the new `en4`. |
| R-02 | `s8` (before `d3`) | The audience was resolved when the push was *composed*. For a push queued for hours later, a user who switched notifications off in between would still receive a marketing push (compare review item C-03, legal risk). | `s8` moved to after `m4`, so the audience is resolved at *send* time. |
| R-03 | after `s7` | A campaign could never leave `Active`, yet `s14` and FR-06-03 depend on "campaign is Active" and FR-06-01 has an *active period* (BT-08-01 checks the end date). Codes of an expired campaign would stay redeemable. | Added `m6`, `d7`, `s17`, `s18`, `en3`: the scheduler ends the campaign (status `Ended`) when its end time is reached. |
| R-04 | `s14 → d6 → s16` | (a) `s14` checked "campaign Active" but `d6` only asked about expiry and limit, so an unknown code or a non-Active campaign had no branch. (b) The check (`s14`) and the count (`s16`) were two steps, so two simultaneous requests could both pass the check — contradicting FR-06-03 ("atomically verify") and the concurrency test. | `s14` is now one atomic check-and-count operation; `d6` covers unknown code, campaign not Active, expired code and exhausted limit; `s16` only returns the discount rule. |
| R-05 | Review item C-05 | "Campaign edited or ended before the queued push is sent" came from the chain in R-01. | Closed by R-01: a push no longer depends on a campaign's state (A-02). |
| R-06 | Whole file | — | Translated to English. Node IDs of unchanged nodes are kept. |

---

## Section 1 — Activity diagram (Steps 1 & 2)

### 1.1 Lanes used (Step 1)

| Lane (standard name) | Lane type | Role in the UC | Nodes |
|---|---|---|---|
| Marketing & Sales Dept | Actor | Marketing staff create campaigns and compose pushes | 5 |
| MySen App Platform | Your system | Validates/stores campaigns, generates codes, writes the audit trail, schedules, resolves audiences, sends pushes, checks codes | 31 |
| Messaging Providers (FCM/APNs) | External system | FCM/APNs deliver the push to the device tokens (FR-06-02) | 2 |
| Visitor / GenZ Customer | Actor | Receives pushes and uses promotion codes at checkout | 7 |

Not used: IT & Technical Dept, Google Identity, Partner, Staff & Admin, Indie Artists, Payment Gateway, GPS Service, F&B Partner POS. No technical lanes (Backend/Frontend/Database/Web App).

### 1.2 Mermaid code (Step 2)

```mermaid
flowchart TD
  subgraph LN0["Marketing & Sales Dept"]
    st1(("Start: create campaign"))
    m1{" "}
    k1("Enter the campaign name, active period, audience, discount rule and code batch size, then save")
    st2(("Start: compose push"))
    k2("Compose the push notification and choose the audience and send time")
  end
  subgraph LN1["MySen App Platform"]
    s1("Validate the campaign data (FR-06-01)")
    d1{"Campaign data valid? (FR-06-01)"}
    s2("Show the validation errors and keep the form data (FR-06-01)")
    s3("Store the campaign and generate its promotion codes (FR-06-01)")
    s4("Append an audit record: who, what, when and from which device (FR-06-10)")
    s5("Set the campaign status to Scheduled (FR-06-01)")
    m2{" "}
    d2{"Campaign start time reached? (FR-06-01)"}
    s6("Wait for the next scheduler check (FR-06-01)")
    s7("Activate the campaign: status Active (FR-06-01)")
    m6{" "}
    d7{"Campaign end time reached? (FR-06-01)"}
    s17("Wait for the next scheduler check (FR-06-01)")
    s18("End the campaign: status Ended (FR-06-01)")
    en3((("End: campaign ended")))
    d3{"Send time later than now? (FR-06-02)"}
    s9("Queue the send for the scheduled time (FR-06-02)")
    m3{" "}
    d4{"Scheduled send time reached? (FR-06-02)"}
    s10("Wait for the next scheduler check (FR-06-02)")
    m4{" "}
    s8("Resolve the audience at send time: devices that allowed notifications (FR-06-02)")
    s11("Send the notification batch to the push provider (FR-06-02)")
    s12("Remove the invalid device token and record the failure (FR-06-02)")
    m5{" "}
    s13("Record the delivery status per device (FR-06-02)")
    en4((("End: push batch processed")))
    s14("Atomically check the promotion code and count the redemption if it passes: campaign Active, code unexpired, usage below the limit (FR-06-01, FR-06-03)")
    d6{"Code unknown, campaign not Active, code expired or usage limit reached? (FR-06-03)"}
    s15("Reject the redemption and return the reason (FR-06-03)")
    s16("Return the discount rule for checkout to apply (FR-06-03)")
  end
  subgraph LN2["Messaging Providers (FCM/APNs)"]
    p1("Deliver the push to each device token (FR-06-02)")
    d5{"Device token valid? (FR-06-02)"}
  end
  subgraph LN3["Visitor / GenZ Customer"]
    st3(("Start: checkout with a promotion code"))
    v1("Receive the push notification on the device")
    v2("Enter the promotion code at checkout")
    v3("See that the code was rejected")
    v4("See the discount applied at checkout")
    en1((("End: code rejected")))
    en2((("End: code redeemed")))
  end
  st1 --> m1
  m1 --> k1
  k1 --> s1
  s1 --> d1
  d1 -->|"[no]"| s2
  s2 --> m1
  d1 -->|"[yes]"| s3
  s3 --> s4
  s4 --> s5
  s5 --> m2
  m2 --> d2
  d2 -->|"[no]"| s6
  s6 --> m2
  d2 -->|"[yes]"| s7
  s7 --> m6
  m6 --> d7
  d7 -->|"[no]"| s17
  s17 --> m6
  d7 -->|"[yes]"| s18
  s18 --> en3
  st2 --> k2
  k2 --> d3
  d3 -->|"[yes]"| s9
  s9 --> m3
  m3 --> d4
  d4 -->|"[no]"| s10
  s10 --> m3
  d4 -->|"[yes]"| m4
  d3 -->|"[no]"| m4
  m4 --> s8
  s8 --> s11
  s11 --> p1
  p1 --> d5
  d5 -->|"[no]"| s12
  s12 --> m5
  d5 -->|"[yes]"| v1
  v1 --> m5
  m5 --> s13
  s13 --> en4
  st3 --> v2
  v2 --> s14
  s14 --> d6
  d6 -->|"[yes]"| s15
  s15 --> v3
  v3 --> en1
  d6 -->|"[no]"| s16
  s16 --> v4
  v4 --> en2
```

**Legend:** `st((…))` = Start · `en(((…)))` = End · `s1("…")` = action · `d1{"…"}` = decision (every outgoing edge has a guard) ·
`m1{" "}` = merge (target of every loop-back edge). Each `subgraph` is a lane. The diagram has three independent flows: campaign creation and lifecycle (`st1`), push notification (`st2`) and code redemption at checkout (`st3`). Mermaid has no real swimlanes, so lane frames may overlap when rendered — a display limitation, not a syntax error.

---

## Section 2 — Node Trace Table (Step 3)

### 2.1 Trace table: node → FR (Excel, sheet *FunctionList*)

| Node ID | Lane | Type | Label on the diagram | FR ID | FR name (FunctionList sheet) | Related L3 | Priority (Initial → Effective) | Note |
|---|---|---|---|---|---|---|---|---|
| st1 | Marketing & Sales Dept | Start | Start: create campaign | — | — | — | — | Control node — entry point, not an action |
| m1 | Marketing & Sales Dept | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| k1 | Marketing & Sales Dept | Action | Enter the campaign name, active period, audience, discount rule and code batch size, then save | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-FE | Must → Should | Actor action — mapped to the FR it triggers |
| st2 | Marketing & Sales Dept | Start | Start: compose push | — | — | — | — | NEW — push is its own flow (A-02) |
| k2 | Marketing & Sales Dept | Action | Compose the push notification and choose the audience and send time | FR-06-02 | Send a push notification to an audience | FR-06-02-FE | Should → Could | Actor action — mapped to the FR it triggers |
| s1 | MySen App Platform | Action | Validate the campaign data (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should |  |
| d1 | MySen App Platform | Decision | Campaign data valid? (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should |  |
| s2 | MySen App Platform | Action | Show the validation errors and keep the form data (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE<br>FR-06-01-FE | Must → Should |  |
| s3 | MySen App Platform | Action | Store the campaign and generate its promotion codes (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should |  |
| s4 | MySen App Platform | Action | Append an audit record: who, what, when and from which device (FR-06-10) | FR-06-10 | Record an audit log of admin actions | FR-06-10-BE | Must → Must |  |
| s5 | MySen App Platform | Action | Set the campaign status to Scheduled (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should | On creation only; an edit keeps the current status (A-03) |
| m2 | MySen App Platform | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| d2 | MySen App Platform | Decision | Campaign start time reached? (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should |  |
| s6 | MySen App Platform | Action | Wait for the next scheduler check (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should |  |
| s7 | MySen App Platform | Action | Activate the campaign: status Active (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should |  |
| m6 | MySen App Platform | Merge | (blank) | — | — | — | — | NEW |
| d7 | MySen App Platform | Decision | Campaign end time reached? (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should | NEW — the campaign had no way to leave Active |
| s17 | MySen App Platform | Action | Wait for the next scheduler check (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should | NEW |
| s18 | MySen App Platform | Action | End the campaign: status Ended (FR-06-01) | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should | NEW — scheduler-driven, not audited (A-07) |
| en3 | MySen App Platform | End | End: campaign ended | — | — | — | — | NEW |
| d3 | MySen App Platform | Decision | Send time later than now? (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-BE | Should → Could |  |
| s9 | MySen App Platform | Action | Queue the send for the scheduled time (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-BE | Should → Could |  |
| m3 | MySen App Platform | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| d4 | MySen App Platform | Decision | Scheduled send time reached? (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-BE | Should → Could |  |
| s10 | MySen App Platform | Action | Wait for the next scheduler check (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-BE | Should → Could |  |
| m4 | MySen App Platform | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| s8 | MySen App Platform | Action | Resolve the audience at send time: devices that allowed notifications (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-BE | Should → Could | MOVED — was resolved when the push was composed (A-10) |
| s11 | MySen App Platform | Action | Send the notification batch to the push provider (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-BE<br>FR-06-02-INT | Should → Could |  |
| s12 | MySen App Platform | Action | Remove the invalid device token and record the failure (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-INT | Should → Could |  |
| m5 | MySen App Platform | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| s13 | MySen App Platform | Action | Record the delivery status per device (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-BE | Should → Could |  |
| en4 | MySen App Platform | End | End: push batch processed | — | — | — | — | NEW — the push flow no longer runs on into the redemption flow |
| s14 | MySen App Platform | Action | Atomically check the promotion code and count the redemption if it passes: campaign Active, code unexpired, usage below the limit (FR-06-01, FR-06-03) | FR-06-01<br>FR-06-03 | Manage marketing campaigns and promotion codes<br>Prevent a promotion code from being redeemed beyond its limit | FR-06-01-BE<br>FR-06-03-BE | Must → Should<br>Must → Should | Code-check endpoint for checkout (FR-06-01-BE); check and count are ONE operation |
| d6 | MySen App Platform | Decision | Code unknown, campaign not Active, code expired or usage limit reached? (FR-06-03) | FR-06-03 | Prevent a promotion code from being redeemed beyond its limit | FR-06-03-BE | Must → Should |  |
| s15 | MySen App Platform | Action | Reject the redemption and return the reason (FR-06-03) | FR-06-03 | Prevent a promotion code from being redeemed beyond its limit | FR-06-03-BE | Must → Should |  |
| s16 | MySen App Platform | Action | Return the discount rule for checkout to apply (FR-06-03) | FR-06-03 | Prevent a promotion code from being redeemed beyond its limit | FR-06-03-BE | Must → Should | The redemption was already counted in s14 |
| p1 | Messaging Providers (FCM/APNs) | Action | Deliver the push to each device token (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-INT | Should → Could |  |
| d5 | Messaging Providers (FCM/APNs) | Decision | Device token valid? (FR-06-02) | FR-06-02 | Send a push notification to an audience | FR-06-02-INT | Should → Could | Evaluated per device in the batch (A-08) |
| st3 | Visitor / GenZ Customer | Start | Start: checkout with a promotion code | — | — | — | — | NEW — redemption is its own flow (A-02) |
| v1 | Visitor / GenZ Customer | Action | Receive the push notification on the device | FR-06-02 | Send a push notification to an audience | FR-06-02-INT | Should → Could | Only devices that allowed notifications |
| v2 | Visitor / GenZ Customer | Action | Enter the promotion code at checkout | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should | Checkout belongs to F-02, which calls the code-check of FR-06-01 |
| v3 | Visitor / GenZ Customer | Action | See that the code was rejected | FR-06-03 | Prevent a promotion code from being redeemed beyond its limit | FR-06-03-BE | Must → Should | Actor action — mapped to the FR it triggers |
| v4 | Visitor / GenZ Customer | Action | See the discount applied at checkout | FR-06-01 | Manage marketing campaigns and promotion codes | FR-06-01-BE | Must → Should | Actor action — mapped to the FR it triggers |
| en1 | Visitor / GenZ Customer | End | End: code rejected | — | — | — | — | Control node — end point, not an action |
| en2 | Visitor / GenZ Customer | End | End: code redeemed | — | — | — | — | Control node — end point, not an action |

### 2.2 FR coverage matrix

| FR ID | FR name | Priority | System / external nodes (FR in label) | Related actor nodes | Note |
|---|---|---|---|---|---|
| FR-06-01 | Manage marketing campaigns and promotion codes | Must → Should | s1, d1, s2, s3, s5, d2, s6, s7, d7, s17, s18, s14 | k1, v2, v4 |  |
| FR-06-02 | Send a push notification to an audience | Should → Could | d3, s9, d4, s10, s8, s11, s12, s13, p1, d5 | k2, v1 |  |
| FR-06-03 | Prevent a promotion code from being redeemed beyond its limit | Must → Should | s14, d6, s15, s16 | v3 |  |
| FR-06-10 | Record an audit log of admin actions | Must → Must | s4 | — | Audit is written when a campaign is created (s4); edit/end of a campaign share the same save path — see A-03 |

---

## Section 3 — Branch Tests (Step 4)

| Test ID | Node | Guard | Path | Given | When | Then | FR |
|---|---|---|---|---|---|---|---|
| BT-08-01 | d1 | [no] | d1→s2→m1→k1 | Marketing staff enter the campaign "Halloween Night 2026" with start date 31/10/2026 and end date 30/10/2026 | click Save | The system shows a date-range error, does NOT save the campaign, does NOT generate codes, does NOT write an audit record; the form keeps the entered data | FR-06-01 |
| BT-08-02 | d1 | [yes] | d1→s3→s4→s5→m2 | Campaign "Halloween Night 2026": 31/10/2026 00:00 → 02/11/2026 23:59, audience guests aged 16–25, 20% discount, 500 codes | click Save | The campaign is stored, all 500 codes are generated (e.g. HALLOWEEN20-0001…), 1 audit record is written (who, what, when, which device), status = Scheduled | FR-06-01, FR-06-10 |
| BT-08-03 | d2 | [no] | d2→s6→m2→d2 | The campaign is Scheduled; it is now 28/10/2026 09:00 (before 31/10 00:00) | the scheduler runs its next check | Status stays Scheduled, codes cannot be used yet, the system waits for the next check | FR-06-01 |
| BT-08-04 | d2 | [yes] | d2→s7→m6 | The campaign is Scheduled; the system clock reads 31/10/2026 00:00:05 | the scheduler runs its next check | Status changes to Active and the codes can be used at checkout; the campaign now waits for its end time | FR-06-01 |
| BT-08-05 | d3 | [no] | d3→m4→s8 | Marketing composes the push "Halloween Night: 20% off" and chooses "Send now" | the push is submitted | It is not queued; the system goes straight to resolving the audience at send time (e.g. 1,200 devices that allow notifications right now) and then sends the batch | FR-06-02 |
| BT-08-06 | d3 | [yes] | d3→s9→m3 | Marketing chooses to send at 18:00 on 31/10/2026 | the push is submitted | The send is queued with send time 18:00 and is not sent now; the audience is NOT resolved yet | FR-06-02 |
| BT-08-07 | d4 | [no] | d4→s10→m3→d4 | A send is queued for 18:00; it is now 17:59:30 | the scheduler runs a check | Nothing is sent; the system waits for the next check | FR-06-02 |
| BT-08-08 | d4 | [yes] | d4→m4→s8 | A send is queued for 18:00; it is now 18:00:10; since the push was composed, 50 of the original 1,200 users turned notifications off | the scheduler runs a check | The audience is resolved NOW (1,150 devices) and only those devices go to the send step; the 50 opted-out devices receive nothing | FR-06-02 |
| BT-08-09 | d5 | [no] | d5→s12→m5 | A user has uninstalled the app; FCM returns the token-not-registered error (UNREGISTERED) | FCM processes the batch | The system removes that token, records the failure, and does not send to this token again | FR-06-02 |
| BT-08-10 | d5 | [yes] | d5→v1→m5 | The Visitor's Android device still has a valid token and has allowed notifications | FCM processes the batch | The notification appears on the device; the status "delivered" is recorded | FR-06-02 |
| BT-08-11 | d6 | [yes] | d6→s15→v3→en1 | Code HALLOWEEN20-0042 belongs to a campaign with a limit of 500 uses that has already been used 500/500, or the code has expired | the Visitor enters the code at checkout | Rejected with a reason and no discount; the counter never goes above 500 | FR-06-03 |
| BT-08-12 | d6 | [no] | d6→s16→v4→en2 | Code HALLOWEEN20-0100 is unexpired, the campaign is Active, 120/500 used | the Visitor enters the code at checkout | The counter goes to 121 (counted in s14) and the system returns the 20% rule for checkout (F-02) to apply | FR-06-03, FR-06-01 |
| BT-08-13 | d7 | [no] | d7→s17→m6→d7 | The campaign is Active (end 02/11/2026 23:59); it is now 01/11/2026 10:00 | the scheduler runs its next check | Status stays Active; the system waits for the next check | FR-06-01 |
| BT-08-14 | d7 | [yes] | d7→s18→en3 | The campaign is Active (end 02/11/2026 23:59); the system clock reads 03/11/2026 00:00:05 | the scheduler runs its next check | Status changes to Ended; the flow ends | FR-06-01 |
| BT-08-15 | d6 | [yes] | d6→s15→v3→en1 | (a) The code "HALLOWEEN20-9999" does not exist; or (b) the campaign of HALLOWEEN20-0100 is Ended (03/11/2026) although the code itself was never used | the Visitor enters the code at checkout | Rejected with a reason ("code not found" / "campaign is not active"); no discount; no counter changes | FR-06-03, FR-06-01 |

**Additional tests for special nodes (not decision branches):**

| Test ID | Node | Guard | Path | Given | When | Then | FR |
|---|---|---|---|---|---|---|---|
| NT-08-01 | s4 | Node check | s4 | The campaign "Halloween Night 2026" has just been saved by account mkt.huong | the latest audit record is read | It contains who (mkt.huong), what (created the campaign), when, and from which device | FR-06-10 |
| NT-08-02 | s14 | Atomicity check | s14 | Code HALLOWEEN20-0042 has 1 use left (499/500) | two Visitors submit the code at the same moment | Exactly one request is accepted and counted (500/500); the other is rejected; the counter never exceeds 500 | FR-06-03 |

---

## Section 4 — Assumptions & scope

### 4.1 Assumptions

| ID | Assumption | Reason |
|---|---|---|
| A-01 | "Check voucher expiry" in the brief is understood as checking the **expiry and usage limit of the promotion code** (FR-06-03) | F&B vouchers belong to F-02 / FR-02-17, not to F-06 |
| A-02 | The UC has three independent flows with their own Start: campaign creation and lifecycle (`st1`), push notification (`st2`), code redemption (`st3`). A push does not depend on the state of any campaign, and a code can be redeemed whether or not a push was sent | The EARS criteria of FR-06-01, FR-06-02 and FR-06-03 have different triggers and no dependency between them. (The first draft chained them as a simplification.) |
| A-03 | Editing or ending a campaign by Marketing staff uses the same path (s1→s5) and writes the same audit record (FR-06-10); it is not drawn separately. `s5` sets `Scheduled` on creation only; an edit keeps the current status | FR-06-01-BE: "create, edit and end a campaign"; FR-06-10: "creates, changes or deletes" |
| A-04 | A code is rejected when it is unknown, expired, exhausted, or its campaign is not Active. A code has no expiry date of its own: it expires when its campaign becomes Ended (`d7`) | The Excel does not state the relation between code expiry and campaign end |
| A-05 | The payment step belongs to F-02; the diagram only draws the call to the code-check of FR-06-01 | FR-06-01-BE: "code-check endpoint for checkout (F-02)" |
| A-06 | The Visitor lane is used for both the push recipient and the code user | Same Visitor, two roles |
| A-07 | Ending a campaign when its end time is reached (`s18`) is done by the scheduler, so it is not an admin action and gets no audit record | FR-06-10 records actions of admin or staff users |
| A-08 | The decision `d5` is evaluated for each device of the batch; a batch normally contains both outcomes, so the two branches show per-device results | A batch is one send call with many tokens |
| A-09 | `s14` counts the redemption as soon as the code is accepted. If the order is not paid afterwards (F-02), the count is not released (see review item C-09) | FR-06-03 only defines the cap, not release |
| A-10 | The audience is resolved at send time (`s8` after `m4`), not at composition time | "Opted-in devices" must be true when the push is sent (FR-06-02) |

### 4.2 Out of scope (Won't-have, from the *Scope* sheet, table 3) — not drawn

Advanced audience segmentation (only simple criteria) · privacy/consent settings · dashboard export to CSV/PDF · audit-log viewing screen.

### 4.3 FRs not in this diagram

None: all FRs of UC-08 (FR-06-01, 02, 03) are drawn; FR-06-10 appears because campaigns are one of the actions that need an audit record.

---

## Section 5 — Automatic self-check (before the AI review)

Run on the Mermaid code in Section 1.2 (45 nodes, 48 edges, 7 decisions, 6 merges, 3 Start nodes), by a script that checks the structure and then runs the Mermaid parser:

| # | Criterion | Result |
|---|---|---|
| L1 | Only allowed lanes are used (no Backend/Frontend/Database/Web App) | ✅ Pass |
| L2 | Every system action/decision label ends with (FR-xx-xx) | ✅ Pass |
| L3 | Every FR code exists in the FunctionList sheet (w1-function-list.md) | ✅ Pass |
| L4 | Every decision has ≥2 outgoing edges, each with a non-empty, distinct guard | ✅ Pass |
| L5 | Only decision nodes carry guards on outgoing edges | ✅ Pass |
| L6 | Every loop-back edge enters a merge node (4 back edges found) | ✅ Pass |
| L7 | Every node is reachable from a Start | ✅ Pass |
| L8 | Start has no incoming edge; End has no outgoing edge; every other node has an exit | ✅ Pass |
| L9 | Every merge has ≥2 incoming and exactly 1 outgoing edge; every fork has 1 incoming and ≥2 outgoing | ✅ Pass |
| L10 | Labels contain no Mermaid-breaking characters (" # ; < > `) | ✅ Pass |
| L11 | Counts are consistent: no dangling or duplicate edges | ✅ Pass |
| L12 | Mermaid parser (mermaid@11.4.1, flowchart) parses without error | ✅ Pass |

**Limits of the script.** L1–L12 check structure only. In the previous version all twelve criteria also passed, yet it contained the logic defects R-01 to R-04. The semantic checks below were therefore done by hand against this version:

| # | Semantic check | Result |
|---|---|---|
| S1 | Each FR with a separate trigger in its EARS criterion has its own Start (FR-06-01 → st1, FR-06-02 → st2, FR-06-03 → st3) | ✅ Pass |
| S2 | Every state used in a guard can be reached and left: `Scheduled` (s5) → `Active` (s7) → `Ended` (s18) | ✅ Pass |
| S3 | Every check that FR-06-03 lists (Active, unexpired, below the limit) appears both in `s14` and in the guard of `d6`, and the check and the count are one node | ✅ Pass |
| S4 | The audience is resolved after the send time is reached (s8 after m4) | ✅ Pass |

---

## Section 6 — AI review (Step 5)

### 6.1 Critic prompt used

```text
You are a demanding reviewer of UML activity diagrams and business analysis.
I attach: (1) the Mermaid flowchart TD code of UC-08 (Manage Marketing & Promotion Campaigns); (2) the related FR rows in the
Excel (FR-06-01, FR-06-02, FR-06-03, FR-06-10) with FR names and EARS criteria; (3) the Node Trace table and the Branch Tests.

Mandatory rules of the diagram:
- Only these lanes: Visitor / GenZ Customer, Marketing & Sales Dept, IT & Technical Dept,
  MySen App Platform, Google Identity, Messaging Providers (FCM/APNs). NO Backend/Frontend/Database/Web App lanes.
- Every system action ends with an FR code in brackets, e.g. s1("Anti-cheat Validation (FR-04-02)").
- Every decision node has a clear guard on each outgoing edge, e.g. |"[yes]"| and |"[no]"|.
- Every loop-back edge must pass through a merge node, e.g. m1{" "}.

Do 4 things. Do NOT rewrite the diagram unless I ask.
A. Mermaid syntax errors and violations of the 4 rules (give specific node IDs).
B. Business gaps: missing branches, states that never end, infinite loops, deadlocks, forgotten error branches,
   security holes, places where the diagram contradicts the EARS criteria in the Excel.
C. Where you must GUESS because the Excel is unclear — list these as questions; do not invent rules.
D. Logic checks: (i) flows that have different triggers in the EARS criteria must not be chained together;
   (ii) every object state used in a guard can be entered and left; (iii) every "check, then act" pair that the
   Excel calls atomic is a single step; (iv) data resolved early (e.g. an audience) is not stale when it is used.
Output as a table: # | Type (A/B/C/D) | Node ID | Description | Severity (High/Med/Low) | Suggested fix.
```

### 6.2 Review results

> **Honest note:** this review round was done by Claude (the same AI that drew the diagram), so it may share the same blind spots.
> Paste the prompt above into another AI (or another model) and add any new C-xx rows to the table below before submitting.

| # | Type | Location | Finding | Severity | Status |
|---|---|---|---|---|---|
| C-01 | C | d6 / s14 (brief: "check voucher expiry") | FR-06-03 is about the **promotion code**; "F&B voucher" belongs to F-02 (FR-02-17). The diagram only draws the promotion code. | Med | Assumption A-01 — confirm the meaning of "voucher" with the group/lecturer |
| C-02 | C | d6 | The Excel does not define whether a code's "expiry date" equals the campaign end date. | Med | Assumption A-04 (code expires when the campaign is Ended) |
| C-03 | B | s8 / FR-06-02 | The Scope sheet postpones privacy consent but notes "revisit before F-06 sends marketing". Resolving the audience at send time (R-02) removes stale opt-ins, but the filter is still only the operating-system notification permission. Data-protection rules (e.g. Decree 13/2023/ND-CP) must be checked before marketing pushes are sent. | High (legal) | Open — risk noted; the diagram only changed as in R-02 |
| C-04 | B | d5 / s12 | Only the "invalid token" error is modelled. Temporary FCM/APNs errors (5xx, overload) have no retry because the Excel only lists "batching, invalid-token clean-up". | Med | Open — ask whether a retry is needed |
| C-05 | B | k2 → d3 | (Old item: a queued push is still sent if its campaign is edited or ended.) | — | Closed by R-01/A-02: a push is independent of a campaign's state |
| C-06 | C | d2, d4, d7 | Time zone and scheduler granularity are not specified (e.g. Vietnam time UTC+7, a check every minute?). | Low | Open |
| C-07 | B | s4 / A-03 | The audit is drawn only at creation; editing or ending a campaign must also be audited (FR-06-10) but shares the path s1→s5. | Low | Assumption A-03 — make sure it is implemented |
| C-08 | A | Whole diagram | Script L1–L12 pass and the Mermaid parser accepts the code (45 nodes, 48 edges); three Start nodes by design. | Low | Verified |
| C-09 | B | s14 / F-02 | A redemption is counted when the code is accepted; if the Visitor then abandons checkout or the payment fails, the count is never released, so a code could be "used up" by unpaid orders. | Med | Open — needs a rule with F-02 (assumption A-09) |
| C-10 | B | s8 → s11 | If the audience resolves to zero devices, the diagram still sends an empty batch. | Low | Open — decide whether to skip the send |

---

## Section 7 — Peer Review (Step 5)

Reviewing group: **Team__ (not yet assigned)** · Date sent: __/__/2026 · Date received: __/__/2026

| Item | Status |
|---|---|
| Folder sent to the peer group | ☐ |
| File `review-TeamXX.md` received | ☐ |
| Every comment handled (write Accept / Reject + reason at the end of the review file) | ☐ |

Template for the review file: see `review-TeamXX.template.md`.
