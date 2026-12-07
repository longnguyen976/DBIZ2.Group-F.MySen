# AD-UC-10 — Manage & Maintain System Infrastructure (IT Administration & Health Monitoring)

| Attribute | Value |
|---|---|
| Use case | UC-10 — Manage & Maintain System Infrastructure (IT administration & health monitoring) |
| Feature | F-06 Admin Operations & Analytics |
| Owner | Lê Thành Hiệp (Student ID 2411560014) |
| FRs in scope | FR-06-09, FR-06-10, FR-06-11, FR-06-12 (+ FR-01-08 as the authorisation gate) |
| Data source | `Group_F_Function_List___Cost_DBIZ2.xlsx` — sheets *Scope*, *FunctionList*, *Prioritization* (Initial & Effective priority); mirrored in `function-list/w1-function-list.md` |
| Sequence in Excel | The Excel has no dedicated sequence for UC-10 (FR-06-09…12 only carry `UC:UC-10`) |
| Status | Revised draft (logic fixes R-01 to R-04 below) · Steps 1–5 complete · Peer Review: waiting for the peer group (see Section 7) |

> Quoted UI texts in this document are English renderings of the Vietnamese UI strings.

## Revision notes (what changed in this version, and why)

| # | Where | Problem found | Change made |
|---|---|---|---|
| R-01 | `s13 → p1 → i6 → m2` | The monitoring loop ran through a human step: the next health check could only start after IT had received the alert and started handling it. If IT was slow, nobody was checking the system exactly when it was failing. | Added fork `f1` after `s13`. One branch returns to `m2` (monitoring continues); the other carries the alert `p1 → i6` and now ends at the new `en7`. |
| R-02 | `i1` before `s1/d2`; `BT-10-03`; `BT-10-01` | The staff list and account selection (`i1`) came before the permission check, so a caller without permission could still open the screen. `BT-10-03` used a Marketing user, but the only Start in the diagram is in the IT lane, so that test could not reach `d2`. `BT-10-01` expected a staff list that no node displayed. | Moved the gate (`s1`, `d2`) directly after `d1 [assign a role]` and added `s15` ("Show the staff list…") on the `[yes]` branch only. `BT-10-03` now uses an IT-lane account without the manage-roles permission (a Marketing direct API call goes through the same gate: A-08). `BT-10-01` now tests the gate. |
| R-03 | `s10 → d5` | `d5` was the only decision with no action in front of it that produces the information it tests. | Added IT action `i7` ("Check the production release…") between `s10` and `d5`. `BT-10-08/09/10` updated. |
| R-04 | `s2` | The label did not state that protected records stay unchanged, which FR-01-08 requires. | `s2` now reads "…and leave the records unchanged". |
| R-05 | Whole file | — | Translated to English. Node IDs of unchanged nodes are kept. |

---

## Section 1 — Activity diagram (Steps 1 & 2)

### 1.1 Lanes used (Step 1)

| Lane (standard name) | Lane type | Role in the UC | Nodes |
|---|---|---|---|
| IT & Technical Dept | Actor | IT Admin assigns roles, approves and checks releases, triggers rollback; the IT team receives alerts | 16 |
| MySen App Platform | Your system | Authorisation gate, role storage, audit trail, CI/CD pipeline, health monitoring | 24 |
| Messaging Providers (FCM/APNs) | External system | Email/chat channel that carries the alert to the IT team (FR-06-12) — see A-01 | 1 |

Not used: Visitor / GenZ Customer, Marketing & Sales Dept, Google Identity, Partner, Staff & Admin, Indie Artists, Payment Gateway, GPS Service, F&B Partner POS. No technical lanes (Backend/Frontend/Database/Web App).

### 1.2 Mermaid code (Step 2)

```mermaid
flowchart TD
  subgraph LN0["IT & Technical Dept"]
    st1(("Start: IT task"))
    d1{"Which IT task?"}
    i1("Select a staff account and assign a role")
    i2("See the role updated")
    i3("Merge a change into the main branch")
    i4("Review the staging build")
    d4{"Approve the release to production?"}
    i7("Check the production release: sign-in, Home screen and error rate")
    d5{"Release healthy in production?"}
    i5("Trigger the one-step rollback")
    i6("Receive the alert and start incident handling")
    en1((("End: role assigned")))
    en3((("End: release not approved")))
    en4((("End: released")))
    en5((("End: rolled back")))
    en7((("End: alert handed over to IT")))
  end
  subgraph LN1["MySen App Platform"]
    s1("Check that the caller role may manage roles (FR-01-08)")
    d2{"Caller authorised? (FR-01-08)"}
    s2("Reject the request with HTTP 403 and leave the records unchanged (FR-01-08)")
    en6((("End: request rejected")))
    s15("Show the staff list and the available roles (FR-06-09)")
    s3("Store the role assignment for the staff account (FR-06-09)")
    s4("Append an audit record that cannot be edited or deleted: who, what, when and device (FR-06-10)")
    s5("Apply the role permissions from the next request (FR-06-09)")
    s6("Build the change and run the automated tests (FR-06-11)")
    d3{"All automated tests pass? (FR-06-11)"}
    s7("Stop the pipeline and do not deploy (FR-06-11)")
    s8("Deploy to staging (FR-06-11)")
    s9("Keep production unchanged (FR-06-11)")
    s10("Deploy to production (FR-06-11)")
    s11("Roll back to the previous release (FR-06-11)")
    en2((("End: pipeline stopped")))
    st2(("Start: scheduler tick"))
    m1{" "}
    s12("Run the health check and read the error rate of the last 5 minutes (FR-06-12)")
    d6{"Health check failed or error rate above 5% for 5 minutes? (FR-06-12)"}
    s13("Raise an alert to the IT team by email or chat (FR-06-12)")
    f1[" "]
    m2{" "}
    s14("Wait for the next check interval (FR-06-12)")
  end
  subgraph LN2["Messaging Providers (FCM/APNs)"]
    p1("Deliver the alert message to the IT team (FR-06-12)")
  end
  st1 --> d1
  d1 -->|"[assign a role]"| s1
  d1 -->|"[release a change]"| i3
  s1 --> d2
  d2 -->|"[no]"| s2
  s2 --> en6
  d2 -->|"[yes]"| s15
  s15 --> i1
  i1 --> s3
  s3 --> s4
  s4 --> s5
  s5 --> i2
  i2 --> en1
  i3 --> s6
  s6 --> d3
  d3 -->|"[no]"| s7
  s7 --> en2
  d3 -->|"[yes]"| s8
  s8 --> i4
  i4 --> d4
  d4 -->|"[no]"| s9
  s9 --> en3
  d4 -->|"[yes]"| s10
  s10 --> i7
  i7 --> d5
  d5 -->|"[yes]"| en4
  d5 -->|"[no]"| i5
  i5 --> s11
  s11 --> en5
  st2 --> m1
  m1 --> s12
  s12 --> d6
  d6 -->|"[yes]"| s13
  s13 --> f1
  f1 --> m2
  f1 --> p1
  p1 --> i6
  i6 --> en7
  d6 -->|"[no]"| m2
  m2 --> s14
  s14 --> m1
```

**Legend:** `st((…))` = Start · `en(((…)))` = End · `s1("…")` = action · `d1{"…"}` = decision (every outgoing edge has a guard) ·
`m1{" "}` = merge (target of every loop-back edge) · `f1[" "]` = fork (one flow splits into two parallel flows, no guards). Each `subgraph` is a lane. Mermaid has no real swimlanes, so lane frames may overlap when rendered — a display limitation, not a syntax error.

---

## Section 2 — Node Trace Table (Step 3)

### 2.1 Trace table: node → FR (Excel, sheet *FunctionList*)

| Node ID | Lane | Type | Label on the diagram | FR ID | FR name (FunctionList sheet) | Related L3 | Priority (Initial → Effective) | Note |
|---|---|---|---|---|---|---|---|---|
| st1 | IT & Technical Dept | Start | Start: IT task | — | — | — | — | Control node — entry point, not an action |
| d1 | IT & Technical Dept | Decision | Which IT task? | FR-06-09<br>FR-06-11 | Manage staff roles and permissions<br>Deploy automatically through a CI/CD pipeline | — | Must → Must<br>Must → Must | Actor decision |
| i1 | IT & Technical Dept | Action | Select a staff account and assign a role | FR-06-09 | Manage staff roles and permissions | FR-06-09-FE | Must → Must | Actor action — mapped to the FR it triggers |
| i2 | IT & Technical Dept | Action | See the role updated | FR-06-09 | Manage staff roles and permissions | FR-06-09-FE | Must → Must | Actor action — mapped to the FR it triggers |
| i3 | IT & Technical Dept | Action | Merge a change into the main branch | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must | Actor action — mapped to the FR it triggers |
| i4 | IT & Technical Dept | Action | Review the staging build | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must | Actor action — mapped to the FR it triggers |
| d4 | IT & Technical Dept | Decision | Approve the release to production? | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must | Actor decision |
| i7 | IT & Technical Dept | Action | Check the production release: sign-in, Home screen and error rate | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must | NEW — evidence step before d5; manual check (A-03, A-09) |
| d5 | IT & Technical Dept | Decision | Release healthy in production? | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must | Actor decision, based on the result of i7 |
| i5 | IT & Technical Dept | Action | Trigger the one-step rollback | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must | Actor action — mapped to the FR it triggers |
| i6 | IT & Technical Dept | Action | Receive the alert and start incident handling | FR-06-12 | Monitor servers and alert on failure | FR-06-12-INT | Must → Should | Actor action — mapped to the FR it triggers |
| en1 | IT & Technical Dept | End | End: role assigned | — | — | — | — | Control node — end point, not an action |
| en3 | IT & Technical Dept | End | End: release not approved | — | — | — | — | Control node — end point, not an action |
| en4 | IT & Technical Dept | End | End: released | — | — | — | — | Control node — end point, not an action |
| en5 | IT & Technical Dept | End | End: rolled back | — | — | — | — | Control node — end point, not an action |
| en7 | IT & Technical Dept | End | End: alert handed over to IT | — | — | — | — | NEW — i6 no longer feeds back into the monitoring loop |
| s1 | MySen App Platform | Action | Check that the caller role may manage roles (FR-01-08) | FR-01-08 | Enforce basic role-based access control | FR-01-08-BE | Must → Must | Gate now sits BEFORE the staff list is shown (A-08) |
| d2 | MySen App Platform | Decision | Caller authorised? (FR-01-08) | FR-01-08 | Enforce basic role-based access control | FR-01-08-BE | Must → Must |  |
| s2 | MySen App Platform | Action | Reject the request with HTTP 403 and leave the records unchanged (FR-01-08) | FR-01-08 | Enforce basic role-based access control | FR-01-08-BE | Must → Must |  |
| en6 | MySen App Platform | End | End: request rejected | — | — | — | — | Control node — end point, not an action |
| s15 | MySen App Platform | Action | Show the staff list and the available roles (FR-06-09) | FR-06-09 | Manage staff roles and permissions | FR-06-09-BE | Must → Must | NEW — shown only to an authorised caller |
| s3 | MySen App Platform | Action | Store the role assignment for the staff account (FR-06-09) | FR-06-09 | Manage staff roles and permissions | FR-06-09-BE | Must → Must |  |
| s4 | MySen App Platform | Action | Append an audit record that cannot be edited or deleted: who, what, when and device (FR-06-10) | FR-06-10 | Record an audit log of admin actions | FR-06-10-BE | Must → Must | Append-only; the log viewer is Won't-have (Scope table 3) |
| s5 | MySen App Platform | Action | Apply the role permissions from the next request (FR-06-09) | FR-06-09 | Manage staff roles and permissions | FR-06-09-BE | Must → Must | Feeds the FR-01-08 check |
| s6 | MySen App Platform | Action | Build the change and run the automated tests (FR-06-11) | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must |  |
| d3 | MySen App Platform | Decision | All automated tests pass? (FR-06-11) | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must |  |
| s7 | MySen App Platform | Action | Stop the pipeline and do not deploy (FR-06-11) | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must |  |
| s8 | MySen App Platform | Action | Deploy to staging (FR-06-11) | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must |  |
| s9 | MySen App Platform | Action | Keep production unchanged (FR-06-11) | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must |  |
| s10 | MySen App Platform | Action | Deploy to production (FR-06-11) | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must |  |
| s11 | MySen App Platform | Action | Roll back to the previous release (FR-06-11) | FR-06-11 | Deploy automatically through a CI/CD pipeline | FR-06-11-INT | Must → Must |  |
| en2 | MySen App Platform | End | End: pipeline stopped | — | — | — | — | Control node — end point, not an action |
| st2 | MySen App Platform | Start | Start: scheduler tick | — | — | — | — | Control node — entry point, not an action |
| m1 | MySen App Platform | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| s12 | MySen App Platform | Action | Run the health check and read the error rate of the last 5 minutes (FR-06-12) | FR-06-12 | Monitor servers and alert on failure | FR-06-12-INT | Must → Should |  |
| d6 | MySen App Platform | Decision | Health check failed or error rate above 5% for 5 minutes? (FR-06-12) | FR-06-12 | Monitor servers and alert on failure | FR-06-12-INT | Must → Should |  |
| s13 | MySen App Platform | Action | Raise an alert to the IT team by email or chat (FR-06-12) | FR-06-12 | Monitor servers and alert on failure | FR-06-12-INT | Must → Should |  |
| f1 | MySen App Platform | Fork | (blank) | — | — | — | — | NEW — alert delivery and monitoring run in parallel |
| m2 | MySen App Platform | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| s14 | MySen App Platform | Action | Wait for the next check interval (FR-06-12) | FR-06-12 | Monitor servers and alert on failure | FR-06-12-INT | Must → Should |  |
| p1 | Messaging Providers (FCM/APNs) | Action | Deliver the alert message to the IT team (FR-06-12) | FR-06-12 | Monitor servers and alert on failure | FR-06-12-INT | Must → Should | Email/chat (see A-01) |

### 2.2 FR coverage matrix

| FR ID | FR name | Priority | System / external nodes (FR in label) | Related actor nodes | Note |
|---|---|---|---|---|---|
| FR-06-09 | Manage staff roles and permissions | Must → Must | s15, s3, s5 | d1, i1, i2 |  |
| FR-06-10 | Record an audit log of admin actions | Must → Must | s4 | — |  |
| FR-06-11 | Deploy automatically through a CI/CD pipeline | Must → Must | s6, d3, s7, s8, s9, s10, s11 | d1, i3, i4, d4, i7, d5, i5 |  |
| FR-06-12 | Monitor servers and alert on failure | Must → Should | s12, d6, s13, s14, p1 | i6 |  |
| FR-01-08 | Enforce basic role-based access control | Must → Must | s1, d2, s2 | — | Belongs to F-01; drawn here because it is the authorisation gate in front of role changes (s1, d2, s2) |

---

## Section 3 — Branch Tests (Step 4)

| Test ID | Node | Guard | Path | Given | When | Then | FR |
|---|---|---|---|---|---|---|---|
| BT-10-01 | d1 | [assign a role] | d1→s1 | IT Admin it.admin is signed in to the admin console | selects "Staff roles" | The system checks that the caller's role may manage roles *before* it shows any staff data | FR-06-09, FR-01-08 |
| BT-10-02 | d1 | [release a change] | d1→i3→s6 | A developer has finished pull request #142 | merges #142 into the main branch | The CI/CD pipeline starts by itself: it builds and runs the automated tests | FR-06-11 |
| BT-10-03 | d2 | [no] | d2→s2→en6 | Account it.support belongs to IT & Technical Dept but has the IT Support role, which may not manage roles | opens "Staff roles", or calls the role-assignment API to give itself the "IT Admin" role | The system returns HTTP 403, no staff list is shown, no role changes, no new role record and no audit record (A-06) | FR-01-08 |
| BT-10-04 | d2 | [yes] | d2→s15→i1→s3→s4→s5→i2→en1 | Account it.admin has the IT Administrator role | assigns the role "Marketing Manager" to staff member mkt.huong | The gate passes and the staff list is shown; the role is stored; 1 audit record is appended; the new permissions apply from the next request; IT Admin sees the updated role | FR-01-08, FR-06-09, FR-06-10 |
| BT-10-05 | d3 | [no] | d3→s7→en2 | PR #142 has 2 failing automated tests | the pipeline finishes the test stage | The pipeline stops, nothing is deployed to staging, production is unchanged | FR-06-11 |
| BT-10-06 | d3 | [yes] | d3→s8→i4 | PR #142 passes all automated tests | the pipeline finishes the test stage | The build is deployed to staging for IT to review | FR-06-11 |
| BT-10-07 | d4 | [no] | d4→s9→en3 | The staging build runs, but IT finds a required feature missing | IT chooses "Reject release" | Production keeps the current version; nothing is deployed | FR-06-11 |
| BT-10-08 | d4 | [yes] | d4→s10→i7 | The staging build has been checked and accepted by IT | IT chooses "Approve release" | The system deploys to production and IT is prompted to check the production release | FR-06-11 |
| BT-10-09 | d5 | [yes] | i7→d5→en4 | The release has just been deployed; in IT's check the sign-in page and Home screen work and the error rate is below 1% | IT records the check as healthy | The release is kept and the flow ends | FR-06-11 |
| BT-10-10 | d5 | [no] | i7→d5→i5→s11→en5 | The release has just been deployed; in IT's check the sign-in endpoint returns HTTP 500 for many requests | IT presses the one-step rollback | The system returns to the previous release and the flow ends | FR-06-11 |
| BT-10-11 | d6 | [yes] | d6→s13→f1→p1→i6→en7 | Server error rate is 7% for 5 minutes in a row (or the /health check returns 503) | the scheduler reaches its next check | The system sends an alert by email/chat to the IT team; IT receives it and starts handling the incident | FR-06-12 |
| BT-10-12 | d6 | [no] | d6→m2→s14→m1 | Error rate is 4.9% (below the threshold), or above 5% for only 3 minutes | the scheduler reaches its next check | No alert is sent; the system waits for the next check interval | FR-06-12 |

**Additional tests for special nodes (not decision branches):**

| Test ID | Node | Guard | Path | Given | When | Then | FR |
|---|---|---|---|---|---|---|---|
| NT-10-01 | s4 | Node check | s4 | An audit record "it.admin assigned Marketing Manager to mkt.huong" exists | anyone, including it.admin, tries to UPDATE or DELETE that record | The operation is refused; the original record is unchanged; only NEW records can be appended | FR-06-10 |
| NT-10-02 | f1 | Fork check | f1→m2→s14→m1→s12 | An alert has been raised and nobody in IT has acknowledged it for 30 minutes | the scheduler reaches its next check interval | The health check runs again (s12) — monitoring is not blocked by the unacknowledged alert | FR-06-12 |

---

## Section 4 — Assumptions & scope

### 4.1 Assumptions

| ID | Assumption | Reason |
|---|---|---|
| A-01 | The email/chat alert is drawn in the **Messaging Providers (FCM/APNs)** lane | It is the only external lane allowed for messaging channels |
| A-02 | Monitoring runs on a "scheduler tick" of the hosting infrastructure; the interval is not specified | FR-06-12-INT: "using the hosting provider's tools" |
| A-03 | The "Release healthy?" decision (`d5`) and the rollback are made manually by IT | The Excel has the L3 "one-step rollback" but no automatic condition |
| A-04 | Hosting tools and CI/CD runners are not separate lanes; they are merged into **MySen App Platform** | Rule: only one system lane |
| A-05 | The audit trail in UC-10 is drawn only for role changes; the audit for campaigns is in AD-UC-08; compliance parameters (FR-06-08) have no diagram yet | FR-06-10 applies to 3 kinds of action |
| A-06 | A request rejected with 403 produces no audit record | FR-06-10 only records create/change/delete |
| A-07 | An assigned role takes effect from the next request, so `s5` is the part that "feeds" the FR-01-08 gate | FR-06-09 and FR-06-09-BE: "feed the F-01 access check" |
| A-08 | The FR-01-08 gate (`s1`/`d2`) applies to every caller whatever their department. It is drawn once, before the staff list is shown; the same check is repeated on the server for the submitted assignment (`i1 → s3`) and is not drawn a second time to avoid duplicate nodes. A caller from another department (e.g. Marketing) who calls the API directly reaches the same gate | FR-01-08: every API endpoint is checked; a role may be revoked between opening the screen and submitting |
| A-09 | `i7` is a manual check by IT (sign-in page, Home screen, error rate); it is not driven by the automatic monitor of FR-06-12 | Same reason as A-03 |
| A-10 | After the fork `f1`, alert delivery and monitoring are independent: the next health check starts at the next interval whether or not IT has acknowledged the alert. Each failing check raises its own alert (see review item C-02) | FR-06-12: "alert … whenever a health check fails" |

### 4.2 Out of scope (Won't-have, from the *Scope* sheet, table 3) — not drawn

Audit-log viewing screen (IT reads the log with hosting tools) · backup and disaster recovery (postponed, but must come back before go-live).

### 4.3 FRs not in this diagram

None: FR-06-09, 10, 11 and 12 are all drawn; FR-01-08 is drawn here instead of in AD-UC-01.

---

## Section 5 — Automatic self-check (before the AI review)

Run on the Mermaid code in Section 1.2 (41 nodes, 41 edges, 6 decisions, 2 merges, 1 fork), by a script that checks the structure and then runs the Mermaid parser:

| # | Criterion | Result |
|---|---|---|
| L1 | Only allowed lanes are used (no Backend/Frontend/Database/Web App) | ✅ Pass |
| L2 | Every system action/decision label ends with (FR-xx-xx) | ✅ Pass |
| L3 | Every FR code exists in the FunctionList sheet (w1-function-list.md) | ✅ Pass |
| L4 | Every decision has ≥2 outgoing edges, each with a non-empty, distinct guard | ✅ Pass |
| L5 | Only decision nodes carry guards on outgoing edges | ✅ Pass |
| L6 | Every loop-back edge enters a merge node (1 back edges found) | ✅ Pass |
| L7 | Every node is reachable from a Start | ✅ Pass |
| L8 | Start has no incoming edge; End has no outgoing edge; every other node has an exit | ✅ Pass |
| L9 | Every merge has ≥2 incoming and exactly 1 outgoing edge; every fork has 1 incoming and ≥2 outgoing | ✅ Pass |
| L10 | Labels contain no Mermaid-breaking characters (" # ; < > `) | ✅ Pass |
| L11 | Counts are consistent: no dangling or duplicate edges | ✅ Pass |
| L12 | Mermaid parser (mermaid@11.4.1, flowchart) parses without error | ✅ Pass |

Note: node `d1` uses named guards (`[assign a role]`, `[release a change]`) because it is a choice of task type, not a yes/no question.

**Limits of the script.** L1–L12 check structure only. In the previous version all twelve criteria also passed, yet it contained the three logic defects R-01 to R-03. The semantic checks below were therefore done by hand against this version:

| # | Semantic check | Result |
|---|---|---|
| S1 | Every decision is preceded by an action that produces the information it tests (d2←s1, d3←s6, d4←i4, d5←i7, d6←s12; d1 is an actor choice) | ✅ Pass |
| S2 | No human action lies on a scheduler/monitoring loop (the loop m1→s12→d6→m2→s14→m1 contains system nodes only) | ✅ Pass |
| S3 | The actor in every test's *Given* can reach the node under test from a Start in the diagram | ✅ Pass |
| S4 | No protected data is displayed before the authorisation check (s15 is reachable only through d2 [yes]) | ✅ Pass |

---

## Section 6 — AI review (Step 5)

### 6.1 Critic prompt used

```text
You are a demanding reviewer of UML activity diagrams and business analysis.
I attach: (1) the Mermaid flowchart TD code of UC-10 (Manage & Maintain System Infrastructure); (2) the related FR rows in the
Excel (FR-06-09…FR-06-12, FR-01-08) with FR names and EARS criteria; (3) the Node Trace table and the Branch Tests.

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
D. Logic checks: (i) every decision has an action in front of it that produces the information it tests;
   (ii) no human action sits on a scheduler or monitoring loop; (iii) the actor in every test's Given can
   reach the tested node from a Start; (iv) no protected data is shown before the authorisation check.
Output as a table: # | Type (A/B/C/D) | Node ID | Description | Severity (High/Med/Low) | Suggested fix.
```

### 6.2 Review results

> **Honest note:** this review round was done by Claude (the same AI that drew the diagram), so it may share the same blind spots.
> Paste the prompt above into another AI (or another model) and add any new C-xx rows to the table below before submitting.

| # | Type | Location | Finding | Severity | Status |
|---|---|---|---|---|---|
| C-01 | B | s4 / FR-06-10 | The Excel does not say what happens if **writing the audit record fails**: is the action cancelled (fail-closed) or does it go ahead? For a log that "cannot be edited" this is a security gap. | High | Open — a decision is needed; not drawn because the Excel does not specify it |
| C-02 | B | d6 → s13 | While a failure lasts, every check raises another alert (no cool-down or incident grouping), which can flood the IT team. This is more visible now that the loop is no longer blocked (R-01): the old blocking loop throttled alerts by accident. FR-06-12 says "whenever a health check fails", so the literal reading is one alert per failing check. | Med | Open — ask the client whether to add a de-duplication rule |
| C-03 | B | p1 / s13 | No branch for a **failed alert delivery** (email/chat does not arrive) — the monitoring system itself could stay silent. | Med | Open — not specified in the Excel |
| C-04 | C | d5, i5 | The Excel has the L3 "one-step rollback" but the EARS criterion gives no rollback condition; the diagram assumes IT decides manually. | Med | Assumption A-03 |
| C-05 | C | d2 / s2 | A call rejected with 403 is not audited (FR-06-10 only records create/change/delete). | Low | Assumption A-06 — consider a separate security log |
| C-06 | C | st2 / s12 | The interval of the health check is not specified. | Low | Assumption A-02 |
| C-07 | B | UC-10 scope | Backup & disaster recovery is postponed, but the Scope sheet says "must come back before go-live" — it is not in this diagram. | Med | Noted — track outside the diagram |
| C-08 | A | p1 / lane MP | The lane name "Messaging Providers (FCM/APNs)" suggests push, but the alert goes by email/chat. | Low | Assumption A-01 |
| C-09 | A | Whole diagram | Script L1–L12 pass and the Mermaid parser accepts the code (41 nodes, 41 edges); two Start nodes (IT task and scheduler tick) by design. | Low | Verified |
| C-10 | C | i7 / d5 | FR-06-12 already produces health data (health check, 5-minute error rate), but `d5` relies on a manual IT check. Should the post-deploy check reuse the monitor? | Low | Open — assumption A-09 |
| C-11 | B | s15 / i1 → s3 | The gate runs when the screen opens; a role could be revoked before the form is submitted. The server must check again on submit. | Med | Assumption A-08 — make sure it is implemented |

---

## Section 7 — Peer Review (Step 5)

Reviewing group: **Team__ (not yet assigned)** · Date sent: __/__/2026 · Date received: __/__/2026

| Item | Status |
|---|---|
| Folder sent to the peer group | ☐ |
| File `review-TeamXX.md` received | ☐ |
| Every comment handled (write Accept / Reject + reason at the end of the review file) | ☐ |

Template for the review file: see `review-TeamXX.template.md`.
