# AD-UC-01 — Register / Log in

| Attribute | Value |
|---|---|
| Use case | UC-01 — Register / Log in |
| Feature | F-01 Identity & User Management |
| Owner | Lê Thành Hiệp (Student ID 2411560014) |
| FRs in scope | FR-01-01 → FR-01-06, FR-01-09, FR-01-10, FR-01-11 (FR-01-07 and FR-01-08: see Section 4.3) |
| Data source | `Group_F_Function_List___Cost_DBIZ2.xlsx` — sheets *Scope*, *FunctionList*, *Prioritization* (Initial & Effective priority); mirrored in `function-list/w1-function-list.md` and `function-list/w4-priorities.md` |
| Sequence in Excel | S-01 (registration + OTP), S-02 (sign-in, sign-out), S-03 (Google SSO), S-04 (forgot password) |
| Status | Revised draft (logic fixes R-01 to R-05 below) · Steps 1–5 complete · Peer Review: waiting for the peer group (see Section 7) |

> Quoted UI texts in this document are English renderings of the Vietnamese UI strings.

## Revision notes (what changed in this version, and why)

| # | Where | Problem found | Change made |
|---|---|---|---|
| R-01 | `m2 → s6` (OTP flow), `s17/d8` (password flow) | FR-01-11 says that after 5 failed attempts the system blocks *further attempts* for 15 minutes. The lock was checked only in the password sign-in flow (`s17/d8`). A visitor locked by wrong OTPs (`s10`) could start "Register" or "Forgot password" again and get a new OTP straight away, so the lock could be bypassed. | Added `s32` (check lock status) and `d13` (locked?) between `m2` and `s6`. `d13 [yes]` goes to the lock-out message (`m5 → v8`); `d13 [no]` continues to `s6`. |
| R-02 | `d9 [yes]`, `d4 [yes]` | FR-01-11 counts **consecutive** failures, but nothing ever reset the failed-attempt counter, so it behaved like "5 failures in total". SD-UC-01 already clears the counter after a correct password (C11–C12); the activity diagram did not. | Added `s30` (reset after a correct password, before `m3`) and `s31` (reset after a correct OTP, before `s12`). |
| R-03 | `s5` | The diagram let a reset request for *any* phone/email run on to `s14` ("Replace the password"), even if no such account exists. SD-UC-01 (E06) already answers every reset request identically. | `s5` now says the response is the same for any phone or email; assumption A-11 explains why `s14` can only be reached for a registered account. |
| R-04 | `v11` | FR-01-06 requires clearing the local secure token storage on sign-out; the diagram only revoked the server token (`s29`). | `v11` now reads "Clear the local token storage and return to the sign-in screen". |
| R-05 | `v8` | FR-01-11 requires the remaining lock time to be displayed; the label only said "lock-out message". | `v8` now says "…with the remaining lock time". |
| R-06 | Whole file | — | Translated to English. Node IDs of unchanged nodes and all existing test IDs are kept (other documents, e.g. the S-F00-01 screen spec, cite BT-01-05, -17, -22 and -24). |

---

## Section 1 — Activity diagram (Steps 1 & 2)

### 1.1 Lanes used (Step 1)

| Lane (standard name) | Lane type | Role in the UC | Nodes |
|---|---|---|---|
| Visitor / GenZ Customer | Actor | The visitor chooses a flow, enters data/OTP and sees the results | 22 |
| MySen App Platform | Your system | Authentication, password hashing, OTP issue/check, account lock, JWT issue | 46 |
| Google Identity | External system | Authenticates the Google identity and returns the ID token (FR-01-04) | 1 |
| Messaging Providers (FCM/APNs) | External system | SMS/email gateway that sends the OTP (FR-01-02) — see A-01 | 1 |

Not used: Partner, Staff & Admin, Indie Artists, Marketing & Sales Dept, IT & Technical Dept, Payment Gateway, GPS Service, F&B Partner POS (they do not take part in UC-01). No technical lanes (Backend/Frontend/Database/Web App).

### 1.2 Mermaid code (Step 2)

```mermaid
flowchart TD
  subgraph LN0["Visitor / GenZ Customer"]
    st(("Start"))
    v1("Open MySen App")
    d1{"How does the visitor continue?"}
    m1{" "}
    v2("Enter phone or email and password and accept the terms of use")
    v3("Enter the 6-digit OTP")
    v4("Request a password reset with the registered phone or email")
    m6{" "}
    v5("Enter a new password")
    m4{" "}
    v6("Enter phone or email and password")
    v7("Tap Continue with Google")
    m5{" "}
    v8("See the lock-out message with the remaining lock time")
    v9("Open the signed-in session and see the home screen")
    v10("Select Log out")
    v11("Clear the local token storage and return to the sign-in screen")
    v12("See the password-changed confirmation")
    en1((("End: account locked")))
    en2((("End: password reset")))
    en3((("End: signed out")))
    en4((("End: Google sign-in failed")))
  end
  subgraph LN1["MySen App Platform"]
    s1("Validate the input and check for an existing phone or email (FR-01-01)")
    d2{"Input invalid or phone or email already registered? (FR-01-01)"}
    s2("Reject the registration and show the error (FR-01-01)")
    s3("Hash the password with a per-user salt using bcrypt or Argon2 (FR-01-09)")
    s4("Hold the pending registration with purpose = register (FR-01-01)")
    s5("Receive the reset request, hold it with purpose = reset and answer the same way for any phone or email (FR-01-05)")
    m2{" "}
    s6("Generate a 6-digit OTP valid for 5 minutes and store only its hash (FR-01-02)")
    d3{"OTP delivered by the provider? (FR-01-02)"}
    s7("Show the delivery failure and offer a new OTP (FR-01-02)")
    s8("Verify the OTP against its stored hash and expiry (FR-01-02)")
    d4{"OTP correct and not expired? (FR-01-02)"}
    s9("Increase the failed-attempt counter (FR-01-11)")
    d5{"5 consecutive failures? (FR-01-11)"}
    s10("Block further attempts on the account for 15 minutes (FR-01-11)")
    s11("Reject the OTP, show the error and allow a new OTP (FR-01-02)")
    s12("Mark the OTP as used (FR-01-02)")
    d6{"Purpose of the OTP? (FR-01-02)"}
    s13("Create the active account and store the consent record (FR-01-01)")
    d7{"New password meets the password policy? (FR-01-05)"}
    s16("Reject the new password and show the policy error (FR-01-05)")
    s14("Replace the password with a new salted hash (FR-01-05, FR-01-09)")
    s15("Revoke all other sessions of the account (FR-01-05)")
    s17("Check the account lock status (FR-01-11)")
    d8{"Account currently locked? (FR-01-11)"}
    s18("Reject the sign-in and show the remaining lock time (FR-01-11)")
    s19("Verify the password against the stored salted hash (FR-01-03, FR-01-09)")
    d9{"Credentials correct? (FR-01-03)"}
    s20("Increase the failed-attempt counter (FR-01-11)")
    d10{"5 consecutive failures? (FR-01-11)"}
    s21("Block further attempts on the account for 15 minutes (FR-01-11)")
    s22("Show the invalid-credentials error (FR-01-03)")
    s23("Redirect the visitor to Google OAuth 2.0 / OpenID Connect (FR-01-04)")
    s24("Verify the Google ID token (FR-01-04)")
    d11{"Identity confirmed and ID token valid? (FR-01-04)"}
    d12{"Linked account exists? (FR-01-04)"}
    s25("Sign in the linked account (FR-01-04)")
    s26("Create a new account from the Google profile (FR-01-04)")
    s27("Show the Google sign-in failed message (FR-01-04)")
    m3{" "}
    s28("Issue a signed JWT access token (15 min) and a single-use refresh token (FR-01-10)")
    s29("Revoke the current refresh token (FR-01-06)")
    s30("Reset the failed-attempt counter after a correct password (FR-01-11)")
    s31("Reset the failed-attempt counter after a correct OTP (FR-01-11)")
    s32("Check the lock status of the account or pending registration (FR-01-11)")
    d13{"Account or pending registration currently locked? (FR-01-11)"}
  end
  subgraph LN2["Google Identity"]
    g1("Authenticate the visitor and return the ID token (FR-01-04)")
  end
  subgraph LN3["Messaging Providers (FCM/APNs)"]
    p1("Send the OTP by SMS or email (FR-01-02)")
  end
  st --> v1
  v1 --> d1
  d1 -->|"[register]"| m1
  d1 -->|"[sign in with password]"| m4
  d1 -->|"[sign in with Google]"| v7
  d1 -->|"[forgot password]"| v4
  m1 --> v2
  v2 --> s1
  s1 --> d2
  d2 -->|"[yes]"| s2
  s2 --> m1
  d2 -->|"[no]"| s3
  s3 --> s4
  s4 --> m2
  v4 --> s5
  s5 --> m2
  s6 --> p1
  p1 --> d3
  d3 -->|"[no]"| s7
  s7 --> m2
  d3 -->|"[yes]"| v3
  v3 --> s8
  s8 --> d4
  d4 -->|"[no]"| s9
  s9 --> d5
  d5 -->|"[yes]"| s10
  s10 --> m5
  d5 -->|"[no]"| s11
  s11 --> m2
  s12 --> d6
  d6 -->|"[register]"| s13
  s13 --> m3
  d6 -->|"[reset password]"| m6
  m6 --> v5
  v5 --> d7
  d7 -->|"[no]"| s16
  s16 --> m6
  d7 -->|"[yes]"| s14
  s14 --> s15
  s15 --> v12
  v12 --> en2
  m4 --> v6
  v6 --> s17
  s17 --> d8
  d8 -->|"[yes]"| s18
  s18 --> m5
  d8 -->|"[no]"| s19
  s19 --> d9
  d9 -->|"[no]"| s20
  s20 --> d10
  d10 -->|"[yes]"| s21
  s21 --> m5
  d10 -->|"[no]"| s22
  s22 --> m4
  m5 --> v8
  v8 --> en1
  v7 --> s23
  s23 --> g1
  g1 --> s24
  s24 --> d11
  d11 -->|"[no]"| s27
  s27 --> en4
  d11 -->|"[yes]"| d12
  d12 -->|"[yes]"| s25
  s25 --> m3
  d12 -->|"[no]"| s26
  s26 --> m3
  m3 --> s28
  s28 --> v9
  v9 --> v10
  v10 --> s29
  s29 --> v11
  v11 --> en3
  m2 --> s32
  s32 --> d13
  d13 -->|"[no]"| s6
  d13 -->|"[yes]"| m5
  d9 -->|"[yes]"| s30
  s30 --> m3
  d4 -->|"[yes]"| s31
  s31 --> s12
```

**Legend:** `st((…))` = Start · `en(((…)))` = End · `s1("…")` = action · `d1{"…"}` = decision (every outgoing edge has a guard) ·
`m1{" "}` = merge (target of every loop-back edge). Each `subgraph` is a lane. Mermaid has no real swimlanes, so lane frames may overlap when rendered — a display limitation, not a syntax error.

---

## Section 2 — Node Trace Table (Step 3)

### 2.1 Trace table: node → FR (Excel, sheet *FunctionList*; priorities from `w4-priorities.md`)

| Node ID | Lane | Type | Label on the diagram | FR ID | FR name (FunctionList sheet) | Related L3 | Priority (Initial → Effective) | Note |
|---|---|---|---|---|---|---|---|---|
| st | Visitor / GenZ Customer | Start | Start | — | — | — | — | Control node — entry point, not an action |
| v1 | Visitor / GenZ Customer | Action | Open MySen App | FR-01-01 | Register an account and verify it with OTP | FR-01-01-FE | Must → Must | Entry point of UC-01 |
| d1 | Visitor / GenZ Customer | Decision | How does the visitor continue? | FR-01-01<br>FR-01-03<br>FR-01-04<br>FR-01-05 | Register an account and verify it with OTP<br>Sign in with password<br>Sign in with Google (SSO)<br>Reset a forgotten password | — | Must → Must<br>Must → Must<br>Should → Should<br>Must → Must | Actor decision → chooses one of 4 flows; not a system action |
| m1 | Visitor / GenZ Customer | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| v2 | Visitor / GenZ Customer | Action | Enter phone or email and password and accept the terms of use | FR-01-01 | Register an account and verify it with OTP | FR-01-01-FE | Must → Must | Actor action — mapped to the FR it triggers |
| v3 | Visitor / GenZ Customer | Action | Enter the 6-digit OTP | FR-01-01 | Register an account and verify it with OTP | FR-01-01-FE | Must → Must | The OTP screen has a resend countdown |
| v4 | Visitor / GenZ Customer | Action | Request a password reset with the registered phone or email | FR-01-05 | Reset a forgotten password | FR-01-05-FE | Must → Must | Actor action — mapped to the FR it triggers |
| m6 | Visitor / GenZ Customer | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| v5 | Visitor / GenZ Customer | Action | Enter a new password | FR-01-05 | Reset a forgotten password | FR-01-05-FE | Must → Must | Actor action — mapped to the FR it triggers |
| m4 | Visitor / GenZ Customer | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| v6 | Visitor / GenZ Customer | Action | Enter phone or email and password | FR-01-03 | Sign in with password | FR-01-03-FE | Must → Must | Actor action — mapped to the FR it triggers |
| v7 | Visitor / GenZ Customer | Action | Tap Continue with Google | FR-01-04 | Sign in with Google (SSO) | FR-01-04-FE | Should → Should | Actor action — mapped to the FR it triggers |
| m5 | Visitor / GenZ Customer | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| v8 | Visitor / GenZ Customer | Action | See the lock-out message with the remaining lock time | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-03-FE | Must → Must | FR-01-03-FE includes "error and lock-out messages" |
| v9 | Visitor / GenZ Customer | Action | Open the signed-in session and see the home screen | FR-01-03<br>FR-01-10 | Sign in with password<br>Manage sessions with JWT access and refresh tokens | FR-01-03-FE<br>FR-01-10-FE | Must → Must<br>Must → Must | The front end keeps the tokens in secure storage (FR-01-10-FE) |
| v10 | Visitor / GenZ Customer | Action | Select Log out | FR-01-06 | Sign out | FR-01-06-FE | Must → Must | Actor action — mapped to the FR it triggers |
| v11 | Visitor / GenZ Customer | Action | Clear the local token storage and return to the sign-in screen | FR-01-06 | Sign out | FR-01-06-FE | Must → Must | FR-01-06-FE: client secure storage clean-up |
| v12 | Visitor / GenZ Customer | Action | See the password-changed confirmation | FR-01-05 | Reset a forgotten password | FR-01-05-FE | Must → Must | Actor action — mapped to the FR it triggers |
| en1 | Visitor / GenZ Customer | End | End: account locked | — | — | — | — | Control node — end point, not an action |
| en2 | Visitor / GenZ Customer | End | End: password reset | — | — | — | — | Control node — end point, not an action |
| en3 | Visitor / GenZ Customer | End | End: signed out | — | — | — | — | Control node — end point, not an action |
| en4 | Visitor / GenZ Customer | End | End: Google sign-in failed | — | — | — | — | Control node — end point, not an action |
| s1 | MySen App Platform | Action | Validate the input and check for an existing phone or email (FR-01-01) | FR-01-01 | Register an account and verify it with OTP | FR-01-01-BE | Must → Must |  |
| d2 | MySen App Platform | Decision | Input invalid or phone or email already registered? (FR-01-01) | FR-01-01 | Register an account and verify it with OTP | FR-01-01-BE | Must → Must |  |
| s2 | MySen App Platform | Action | Reject the registration and show the error (FR-01-01) | FR-01-01 | Register an account and verify it with OTP | FR-01-01-BE | Must → Must |  |
| s3 | MySen App Platform | Action | Hash the password with a per-user salt using bcrypt or Argon2 (FR-01-09) | FR-01-09 | Store passwords as salted hashes | FR-01-09-BE | Must → Must |  |
| s4 | MySen App Platform | Action | Hold the pending registration with purpose = register (FR-01-01) | FR-01-01 | Register an account and verify it with OTP | FR-01-01-BE | Must → Must | Pending registration is locked by phone/email (A-04, A-10) |
| s5 | MySen App Platform | Action | Receive the reset request, hold it with purpose = reset and answer the same way for any phone or email (FR-01-05) | FR-01-05 | Reset a forgotten password | FR-01-05-BE | Must → Must | Same response for any phone or email (A-11) |
| m2 | MySen App Platform | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| s6 | MySen App Platform | Action | Generate a 6-digit OTP valid for 5 minutes and store only its hash (FR-01-02) | FR-01-02 | Issue and deliver a one-time password (OTP) | FR-01-02-BE | Must → Must |  |
| d3 | MySen App Platform | Decision | OTP delivered by the provider? (FR-01-02) | FR-01-02 | Issue and deliver a one-time password (OTP) | FR-01-02-INT | Must → Must | Delivery-failure handling is part of FR-01-02-INT |
| s7 | MySen App Platform | Action | Show the delivery failure and offer a new OTP (FR-01-02) | FR-01-02 | Issue and deliver a one-time password (OTP) | FR-01-02-INT | Must → Must |  |
| s8 | MySen App Platform | Action | Verify the OTP against its stored hash and expiry (FR-01-02) | FR-01-02 | Issue and deliver a one-time password (OTP) | FR-01-02-BE | Must → Must |  |
| d4 | MySen App Platform | Decision | OTP correct and not expired? (FR-01-02) | FR-01-02 | Issue and deliver a one-time password (OTP) | FR-01-02-BE | Must → Must |  |
| s9 | MySen App Platform | Action | Increase the failed-attempt counter (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must |  |
| d5 | MySen App Platform | Decision | 5 consecutive failures? (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must |  |
| s10 | MySen App Platform | Action | Block further attempts on the account for 15 minutes (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must |  |
| s11 | MySen App Platform | Action | Reject the OTP, show the error and allow a new OTP (FR-01-02) | FR-01-02 | Issue and deliver a one-time password (OTP) | FR-01-02-BE<br>FR-01-01-FE | Must → Must |  |
| s12 | MySen App Platform | Action | Mark the OTP as used (FR-01-02) | FR-01-02 | Issue and deliver a one-time password (OTP) | FR-01-02-BE | Must → Must |  |
| d6 | MySen App Platform | Decision | Purpose of the OTP? (FR-01-02) | FR-01-02 | Issue and deliver a one-time password (OTP) | FR-01-02-BE | Must → Must | The purpose was recorded at s4 or s5 |
| s13 | MySen App Platform | Action | Create the active account and store the consent record (FR-01-01) | FR-01-01 | Register an account and verify it with OTP | FR-01-01-BE | Must → Must |  |
| d7 | MySen App Platform | Decision | New password meets the password policy? (FR-01-05) | FR-01-05 | Reset a forgotten password | FR-01-05-BE | Must → Must |  |
| s16 | MySen App Platform | Action | Reject the new password and show the policy error (FR-01-05) | FR-01-05 | Reset a forgotten password | FR-01-05-BE | Must → Must |  |
| s14 | MySen App Platform | Action | Replace the password with a new salted hash (FR-01-05, FR-01-09) | FR-01-05<br>FR-01-09 | Reset a forgotten password<br>Store passwords as salted hashes | FR-01-05-BE<br>FR-01-09-BE | Must → Must<br>Must → Must |  |
| s15 | MySen App Platform | Action | Revoke all other sessions of the account (FR-01-05) | FR-01-05 | Reset a forgotten password | FR-01-05-BE | Must → Must |  |
| s17 | MySen App Platform | Action | Check the account lock status (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must |  |
| d8 | MySen App Platform | Decision | Account currently locked? (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must |  |
| s18 | MySen App Platform | Action | Reject the sign-in and show the remaining lock time (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must |  |
| s19 | MySen App Platform | Action | Verify the password against the stored salted hash (FR-01-03, FR-01-09) | FR-01-03<br>FR-01-09 | Sign in with password<br>Store passwords as salted hashes | FR-01-03-BE<br>FR-01-09-BE | Must → Must<br>Must → Must |  |
| d9 | MySen App Platform | Decision | Credentials correct? (FR-01-03) | FR-01-03 | Sign in with password | FR-01-03-BE | Must → Must |  |
| s20 | MySen App Platform | Action | Increase the failed-attempt counter (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must |  |
| d10 | MySen App Platform | Decision | 5 consecutive failures? (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must |  |
| s21 | MySen App Platform | Action | Block further attempts on the account for 15 minutes (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must |  |
| s22 | MySen App Platform | Action | Show the invalid-credentials error (FR-01-03) | FR-01-03 | Sign in with password | FR-01-03-FE | Must → Must |  |
| s23 | MySen App Platform | Action | Redirect the visitor to Google OAuth 2.0 / OpenID Connect (FR-01-04) | FR-01-04 | Sign in with Google (SSO) | FR-01-04-INT<br>FR-01-04-FE | Should → Should |  |
| s24 | MySen App Platform | Action | Verify the Google ID token (FR-01-04) | FR-01-04 | Sign in with Google (SSO) | FR-01-04-BE | Should → Should |  |
| d11 | MySen App Platform | Decision | Identity confirmed and ID token valid? (FR-01-04) | FR-01-04 | Sign in with Google (SSO) | FR-01-04-BE | Should → Should |  |
| d12 | MySen App Platform | Decision | Linked account exists? (FR-01-04) | FR-01-04 | Sign in with Google (SSO) | FR-01-04-BE | Should → Should |  |
| s25 | MySen App Platform | Action | Sign in the linked account (FR-01-04) | FR-01-04 | Sign in with Google (SSO) | FR-01-04-BE | Should → Should |  |
| s26 | MySen App Platform | Action | Create a new account from the Google profile (FR-01-04) | FR-01-04 | Sign in with Google (SSO) | FR-01-04-BE | Should → Should |  |
| s27 | MySen App Platform | Action | Show the Google sign-in failed message (FR-01-04) | FR-01-04 | Sign in with Google (SSO) | FR-01-04-FE | Should → Should |  |
| m3 | MySen App Platform | Merge | (blank) | — | — | — | — | Control node — merges flows / target of loop-back edges |
| s28 | MySen App Platform | Action | Issue a signed JWT access token (15 min) and a single-use refresh token (FR-01-10) | FR-01-10 | Manage sessions with JWT access and refresh tokens | FR-01-10-BE | Must → Must |  |
| s29 | MySen App Platform | Action | Revoke the current refresh token (FR-01-06) | FR-01-06 | Sign out | FR-01-06-BE | Must → Must |  |
| s30 | MySen App Platform | Action | Reset the failed-attempt counter after a correct password (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must | NEW — FR-01-11 counts CONSECUTIVE failures |
| s31 | MySen App Platform | Action | Reset the failed-attempt counter after a correct OTP (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must | NEW — FR-01-11 counts CONSECUTIVE failures |
| s32 | MySen App Platform | Action | Check the lock status of the account or pending registration (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must | NEW — lock is also enforced before an OTP is issued (A-12) |
| d13 | MySen App Platform | Decision | Account or pending registration currently locked? (FR-01-11) | FR-01-11 | Lock sign-in after repeated failed attempts | FR-01-11-BE | Must → Must | NEW |
| g1 | Google Identity | Action | Authenticate the visitor and return the ID token (FR-01-04) | FR-01-04 | Sign in with Google (SSO) | FR-01-04-INT | Should → Should |  |
| p1 | Messaging Providers (FCM/APNs) | Action | Send the OTP by SMS or email (FR-01-02) | FR-01-02 | Issue and deliver a one-time password (OTP) | FR-01-02-INT | Must → Must | SMS / email provider gateway (see Section 4, A-01) |

### 2.2 FR coverage matrix

| FR ID | FR name | Priority (Initial → Effective) | System / external nodes (FR in label) | Related actor nodes | Note |
|---|---|---|---|---|---|
| FR-01-01 | Register an account and verify it with OTP | Must → Must | s1, d2, s2, s4, s13 | v1, d1, v2, v3 |  |
| FR-01-02 | Issue and deliver a one-time password (OTP) | Must → Must | s6, d3, s7, s8, d4, s11, s12, d6, p1 | — |  |
| FR-01-03 | Sign in with password | Must → Must | s19, d9, s22 | d1, v6, v9 |  |
| FR-01-04 | Sign in with Google (SSO) | Should → Should | s23, s24, d11, d12, s25, s26, s27, g1 | d1, v7 |  |
| FR-01-05 | Reset a forgotten password | Must → Must | s5, d7, s16, s14, s15 | d1, v4, v5, v12 |  |
| FR-01-06 | Sign out | Must → Must | s29 | v10, v11 |  |
| FR-01-09 | Store passwords as salted hashes | Must → Must | s3, s14, s19 | — |  |
| FR-01-10 | Manage sessions with JWT access and refresh tokens | Must → Must | s28 | v9 |  |
| FR-01-11 | Lock sign-in after repeated failed attempts | Must → Must | s9, d5, s10, s17, d8, s18, s20, d10, s21, s30, s31, s32, d13 | v8 |  |
| FR-01-07 | View and edit profile | Should → Should | — | — | NOT DRAWN — see Section 4.3 (linear flow with no business branch) |
| FR-01-08 | Enforce basic role-based access control | Must → Must | — | — | Drawn in AD-UC-10 (nodes s1, d2, s2): checking the role on every API is a cross-cutting action, not part of the sign-in flow |

---

## Section 3 — Branch Tests (Step 4)

| Test ID | Node | Guard | Path | Given | When | Then | FR |
|---|---|---|---|---|---|---|---|
| BT-01-01 | d1 | [register] | d1→m1→v2 | A visitor without an account is on the MySen welcome screen | taps "Register" | The app opens the registration form (phone/email, password, terms consent) | FR-01-01 |
| BT-01-02 | d1 | [sign in with password] | d1→m4→v6 | A visitor with an active account, phone 0912345678 | taps "Sign in with password" | The app opens the sign-in form (phone/email + password) | FR-01-03 |
| BT-01-03 | d1 | [sign in with Google] | d1→v7→s23 | A visitor uses a phone that is already signed in to a Google account | taps "Continue with Google" | The app redirects to Google OAuth 2.0 / OpenID Connect | FR-01-04 |
| BT-01-04 | d1 | [forgot password] | d1→v4→s5→m2 | A visitor forgot the password and remembers the email linh.nguyen@gmail.com | taps "Forgot password" and submits that email | The system records the reset request (purpose = reset) and gives the same response for any phone or email, then goes on to the lock check and OTP step | FR-01-05 |
| BT-01-05 | d2 | [yes] | d2→s2→m1→v2 | Phone 0912345678 already has an active account | the visitor submits the form with that phone, password Mysen@2026 and the terms ticked (or an email in the wrong format "linh.nguyen@") | The system rejects it, shows "Phone number already registered", does NOT create an OTP, and keeps the form for correction | FR-01-01 |
| BT-01-06 | d2 | [no] | d2→s3→s4→m2 | Phone 0987654321 does not exist in the system | the visitor submits a valid form with password Mysen@2026 and the terms accepted | The password is hashed with bcrypt/Argon2 and its own salt, the registration is held as pending, and the system goes on to the lock check and OTP generation | FR-01-01, FR-01-09 |
| BT-01-07 | d3 | [yes] | d3→v3 | The SMS gateway works normally | the system sends a 6-digit OTP to 0987654321 | The gateway answers "accepted" and the OTP screen appears with the resend countdown | FR-01-02 |
| BT-01-08 | d3 | [no] | d3→s7→m2 | The SMS gateway times out (HTTP 504) | the system sends an OTP to 0987654321 | The app says "The code could not be sent, please try again"; tapping retry returns to m2 and creates a new OTP; no account has been created | FR-01-02 |
| BT-01-09 | d4 | [yes] | d4→s31→s12→d6 | OTP 482913 was sent at 10:00:00 (valid until 10:05:00); the failed-attempt counter is 2 | the visitor enters 482913 at 10:03:20 | The OTP is valid, the failed-attempt counter is reset to 0, the OTP is marked used, and the system checks the OTP purpose | FR-01-02, FR-01-11 |
| BT-01-10 | d4 | [no] | d4→s9→d5 | OTP 482913 was sent at 10:00:00 | the visitor enters 111111 (wrong), or enters the correct 482913 at 10:06:00 (more than 5 minutes later) | The OTP is rejected and the failed-attempt counter goes up by 1 | FR-01-02, FR-01-11 |
| BT-01-11 | d5 | [yes] | d5→s10→m5→v8→en1 | The same phone 0987654321 has entered a wrong OTP 4 times in a row | the visitor enters a wrong OTP the 5th time at 10:04:00 | The system blocks every new attempt until 10:19:00 and shows the lock-out message with the remaining time | FR-01-11 |
| BT-01-12 | d5 | [no] | d5→s11→m2 | This is the first wrong OTP entry | the visitor enters 111111 | The app says "The OTP is incorrect"; the lock check passes (counter 1 of 5), a new OTP is issued (the old one stops working) and the visitor can enter it | FR-01-02, FR-01-11 |
| BT-01-13 | d6 | [register] | d6→s13→m3 | The OTP is correct and the pending record has purpose = register | the system checks the OTP purpose | An active account is created for 0987654321 together with the terms-consent record, then tokens are issued (A-09) | FR-01-01 |
| BT-01-14 | d6 | [reset password] | d6→m6→v5 | The OTP is correct and the request has purpose = reset | the system checks the OTP purpose | The app opens the new-password screen; nothing on the account changes until a valid new password is submitted | FR-01-05 |
| BT-01-15 | d7 | [yes] | d7→s14→s15→v12→en2 | The reset OTP was correct; the account linh.nguyen@gmail.com is signed in on 2 other devices | the visitor enters the new password Mysen#2027 (meets the policy) | The password is replaced by a new salted hash, both sessions on the other devices are revoked, and the app shows the confirmation | FR-01-05, FR-01-09 |
| BT-01-16 | d7 | [no] | d7→s16→m6→v5 | The reset OTP was correct | the visitor enters the new password "123" (does not meet the policy) | The app shows the password-policy error, the old password stays, and the visitor returns to the new-password field | FR-01-05 |
| BT-01-17 | d8 | [yes] | d8→s18→m5→v8→en1 | Account 0912345678 was locked at 09:00; it is now 09:05 | the visitor enters the CORRECT password Mysen@2026 | Rejected immediately without comparing the password; the app shows about 10 minutes remaining | FR-01-11 |
| BT-01-18 | d8 | [no] | d8→s19 | Account 0912345678 is not locked | the visitor submits phone and password | The system goes on to compare the password with the salted hash | FR-01-11, FR-01-03 |
| BT-01-19 | d9 | [yes] | d9→s30→m3→s28→v9 | Active account 0912345678; the stored password is Mysen@2026; the failed-attempt counter is 2 | the visitor enters the correct phone and password | The failed-attempt counter is reset to 0; a JWT access token (15 min) and a single-use refresh token are issued; the session opens and the Home screen is shown | FR-01-03, FR-01-11, FR-01-10 |
| BT-01-20 | d9 | [no] | d9→s20→d10 | Account 0912345678 is not locked | the visitor enters the wrong password "Mysen@2025" | No session is issued and the failed-attempt counter goes up by 1 | FR-01-03, FR-01-11 |
| BT-01-21 | d10 | [yes] | d10→s21→m5→v8→en1 | Account 0912345678 has entered a wrong password 4 times in a row | the visitor is wrong the 5th time | The account is blocked from further attempts for 15 minutes and the app shows the lock-out message with the remaining time | FR-01-11 |
| BT-01-22 | d10 | [no] | d10→s22→m4→v6 | Account 0912345678 has just entered a wrong password for the 2nd time | the visitor is wrong once more (3rd time) | The app shows "Wrong sign-in details" (a generic message), keeps the form and allows another try | FR-01-03 |
| BT-01-23 | d11 | [yes] | d11→d12 | Google confirms the identity; the ID token has the right client ID and has not expired | the back end verifies the ID token | The token is accepted and the system goes on to look for a linked account | FR-01-04 |
| BT-01-24 | d11 | [no] | d11→s27→en4 | The visitor taps Cancel on the Google screen, or the ID token has expired | the back end receives the result from Google | The app shows "Google sign-in was not successful"; no session and no account are created | FR-01-04 |
| BT-01-25 | d12 | [yes] | d12→s25→m3 | The email linh.nguyen@gmail.com is already linked to a MySen account | Google confirms the identity of that email | The visitor signs in to the existing account, no new account is created, then tokens are issued | FR-01-04 |
| BT-01-26 | d12 | [no] | d12→s26→m3 | The email an.tran@gmail.com has no MySen account yet | Google confirms the identity of that email | A new account is created from the Google profile, then tokens are issued. Accepted risk: if the same email was registered with a password, a duplicate may appear (Scope table 3) | FR-01-04 |
| BT-01-27 | d13 | [yes] | d13→m5→v8→en1 | Phone 0987654321 was locked at 10:04:00 by 5 wrong OTPs (locked until 10:19:00); it is now 10:10:00 | the visitor starts "Register" again (or "Forgot password") with the same phone and a valid form | No new OTP is generated or sent; the app shows the lock-out message with about 9 minutes remaining | FR-01-11, FR-01-02 |
| BT-01-28 | d13 | [no] | d13→s6 | Phone 0987654321 is not locked and its registration is pending | the visitor submits the form | The lock check passes and the system generates a 6-digit OTP valid for 5 minutes | FR-01-11, FR-01-02 |

**Additional tests for special nodes (not decision branches):**

| Test ID | Node | Guard | Path | Given | When | Then | FR |
|---|---|---|---|---|---|---|---|
| NT-01-01 | s3 | Node check | s3 | Two accounts A and B choose the same password Mysen@2026 | the password records are read in the DB | The two hash strings differ (own salt for each); there is no plain password in the DB, the logs or the response | FR-01-09 |
| NT-01-02 | s6 | Node check | s6 | An OTP 482913 has just been created for 0987654321 | the OTP record is read in the DB | Only the hash of the OTP and its 5-minute expiry are stored; 482913 is not stored in plain form | FR-01-02 |
| NT-01-03 | s30 | Consecutive-failure check | s30 | Account 0912345678 has entered a wrong password 4 times (counter 4) | the visitor signs in correctly, signs out, and later enters one wrong password | The counter is 1, not 5; the account is NOT locked (the failures were not consecutive) | FR-01-11 |
| NT-01-04 | s31 | Consecutive-failure check | s31 | A pending registration for 0987654321 has entered a wrong OTP 4 times (counter 4) | the visitor enters the correct OTP | The counter is reset to 0; a later wrong OTP starts again from 1 | FR-01-11 |

---

## Section 4 — Assumptions & scope

### 4.1 Assumptions

| ID | Assumption | Reason |
|---|---|---|
| A-01 | The SMS/email gateway that sends the OTP is drawn in the **Messaging Providers (FCM/APNs)** lane | The lane rule allows only this name; FR-01-02-INT names an "SMS gateway and email provider" |
| A-02 | "Resend OTP" = go back to m2 and create a new OTP; the old OTP stops working | FR-01-01-FE has a "resend countdown", but the Excel does not describe the old OTP |
| A-03 | One failed-attempt counter is shared by OTP and password attempts; two pairs of nodes are drawn (s9/d5 and s20/d10) because the context differs | FR-01-11: "5 consecutive sign-in or OTP attempts" |
| A-04 | When registering, no account exists yet, so the lock applies to the pending phone/email | FR-01-11 only says "account" |
| A-05 | An OTP delivery failure (d3 [no]) does not count towards the failed-attempt counter | It is not the user's error |
| A-06 | After a password reset the visitor has to sign in again (no automatic sign-in) | FR-01-05 only says "replace the password and sign out all other sessions" |
| A-07 | d11 merges "Google refused / the visitor cancelled" and "ID token invalid" into one [no] branch | Same result for the user; the tests separate the cases |
| A-08 | Sign-out (FR-01-06) is drawn as the tail of the flow after the Home screen | FR-01-06 belongs to UC-01 but has no branch of its own |
| A-09 | After the correct OTP of a registration the account is activated **and** a session is started (tokens issued at s28) | FR-01-01 only says "activate the account"; the diagram and SD-UC-01 start the session (compare A-06 for reset, where it does not) |
| A-10 | The failed-attempt counter and the lock are keyed by the phone/email that was submitted, whether or not an account exists | So the lock-out message cannot be used to find out which accounts exist (FR-01-03: "without disclosing account existence") |
| A-11 | A reset request for an unregistered phone/email gets the same response and the same OTP screen, but no OTP is generated or sent; the visitor can never pass d4, so s14 is reachable only for a registered account | FR-01-03 and SD-UC-01 E06 (same response for any phone or email) |
| A-12 | The lock check (s32/d13) runs every time an OTP is about to be issued, including the first one of a registration or reset and every resend; the counter is reset after a correct password (s30) or a correct OTP (s31) | FR-01-11: "block further attempts"; "consecutive" |

### 4.2 Out of scope (Won't-have, from the *Scope* sheet, table 3) — not drawn

Sign in with Apple ID / Facebook / passwordless OTP · duplicate-account protection between sign-in methods · change of password/phone/email, device list, new-device alerts · privacy/consent settings, self-service account deletion · encryption of personal data and sign-in logs.

### 4.3 F-01 FRs not in this diagram

- **FR-01-07 (View and edit profile):** a linear flow "open profile → edit name/date of birth → save → show"; the only check is data validity, so there is no business decision worth drawing. **If the lecturer wants 100% FR coverage for UC-01, a separate branch is needed — please confirm.**
- **FR-01-08 (RBAC):** drawn in AD-UC-10 because it is a check on every API, not part of the registration/sign-in flow.

---

## Section 5 — Automatic self-check (before the AI review)

Run on the Mermaid code in Section 1.2 (70 nodes, 81 edges, 13 decisions, 6 merges), by a script that checks the structure and then runs the Mermaid parser:

| # | Criterion | Result |
|---|---|---|
| L1 | Only allowed lanes are used (no Backend/Frontend/Database/Web App) | ✅ Pass |
| L2 | Every system action/decision label ends with (FR-xx-xx) | ✅ Pass |
| L3 | Every FR code exists in the FunctionList sheet (w1-function-list.md) | ✅ Pass |
| L4 | Every decision has ≥2 outgoing edges, each with a non-empty, distinct guard | ✅ Pass |
| L5 | Only decision nodes carry guards on outgoing edges | ✅ Pass |
| L6 | Every loop-back edge enters a merge node (5 back edges found) | ✅ Pass |
| L7 | Every node is reachable from a Start | ✅ Pass |
| L8 | Start has no incoming edge; End has no outgoing edge; every other node has an exit | ✅ Pass |
| L9 | Every merge has ≥2 incoming and exactly 1 outgoing edge; every fork has 1 incoming and ≥2 outgoing | ✅ Pass |
| L10 | Labels contain no Mermaid-breaking characters (" # ; < > `) | ✅ Pass |
| L11 | Counts are consistent: no dangling or duplicate edges | ✅ Pass |
| L12 | Mermaid parser (mermaid@11.4.1, flowchart) parses without error | ✅ Pass |

Note: nodes `d1` and `d6` use named guards (`[register]`, `[reset password]`, …) instead of `[yes]/[no]` because the question has several answers; they still meet the "clear guard" rule.

**Limits of the script.** L1–L12 check structure only. In the previous version all twelve criteria also passed, yet it contained the logic defects R-01 to R-03. The semantic checks below were therefore done by hand against this version:

| # | Semantic check | Result |
|---|---|---|
| S1 | Every path that can issue an OTP passes the lock check first (st → d1 → m1/v4 → … → m2 → s32 → d13 → s6; the resends via s7 and s11 also pass m2) | ✅ Pass |
| S2 | Every counter that FR-01-11 describes as "consecutive" has a reset on each success path (s30 for the password, s31 for the OTP) | ✅ Pass |
| S3 | s14 ("Replace the password") can only be reached after a correct OTP with purpose = reset (d4 [yes] → d6 [reset password]) | ✅ Pass |
| S4 | No message distinguishes a registered from an unregistered account except where the Excel requires it (duplicate registration, FR-01-01) | ✅ Pass, with C-06 accepted |

---

## Section 6 — AI review (Step 5)

### 6.1 Critic prompt used

```text
You are a demanding reviewer of UML activity diagrams and business analysis.
I attach: (1) the Mermaid flowchart TD code of UC-01 (Register / Log in); (2) the related FR rows in the
Excel (FR-01-01…FR-01-06, FR-01-09…FR-01-11) with FR names and EARS criteria; (3) the Node Trace table and the Branch Tests.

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
D. Logic checks: (i) a lock or limit that the Excel states must be enforced on EVERY path that it protects,
   not only on one entry point; (ii) a counter described as "consecutive" must be reset on success;
   (iii) a step that changes stored data must only be reachable after the check that allows it;
   (iv) responses must not reveal whether an account exists unless the Excel requires it.
Output as a table: # | Type (A/B/C/D) | Node ID | Description | Severity (High/Med/Low) | Suggested fix.
```

### 6.2 Review results

> **Honest note:** this review round was done by Claude (the same AI that drew the diagram), so it may share the same blind spots.
> Paste the prompt above into another AI (or another model) and add any new C-xx rows to the table below before submitting.

| # | Type | Location | Finding | Severity | Status |
|---|---|---|---|---|---|
| C-01 | B | Google: s24→d11→…→m3 | The Google flow does not check the account lock (d8 sits only in the password flow), so an account locked for 15 minutes can still enter through Google. FR-01-11 speaks of "password or OTP verification attempts", so the literal reading excludes Google. | Med | Open — to be settled with the client; not drawn because the Excel does not say |
| C-02 | B | s10 / FR-01-11 | FR-01-11 locks per "account", but at registration the account does not exist yet. | Med | Assumption A-04: lock the pending phone/email (see also A-10) |
| C-03 | B | m2 loop (s7, s11) | The Excel does not say whether the old OTP is cancelled when a new one is sent. | Med | Assumption A-02: the old OTP is cancelled |
| C-04 | C | d7, d2 | "Valid password" in FR-01-01/05 has no concrete rule (length, characters). | Med | Open — the group must fix the password policy |
| C-05 | B | d12 [no] / s26 | A duplicate account can be created when the same email was registered with a password (points and tickets are split in two). | High (consequence) — already accepted | Noted — Scope table 3 "Duplicate-account protection" is postponed to release 2 |
| C-06 | B | d2 [yes] | The "already registered" message reveals that a phone/email has an account (account probing). | Low | Accepted — FR-01-01 requires "reject duplicate"; the forgot-password flow uses a generic response (A-11) |
| C-07 | A | p1 / lane MP | The lane name "Messaging Providers (FCM/APNs)" suggests push, but the OTP goes by SMS/email (FR-01-02-INT). | Low | Assumption A-01: the standard lane name is used and the label of p1 says so |
| C-08 | A | Whole diagram | Script L1–L12 pass and the Mermaid parser accepts the code (70 nodes, 81 edges). The diagram is dense. | Low | Verified; may be split into 2 diagrams (register / sign in) if the lecturer asks |
| C-09 | B | m2 → s6, d3 [no] | OTP delivery failures are not counted (A-05) and OTP requests have no rate limit, so a script can trigger unlimited SMS messages (cost and SMS-pumping risk). The Excel is silent. | Med | Open — ask the client whether a request limit is needed |
| C-10 | B | SD-UC-01 / SEQ-UC01-B | The sequence diagram does not yet show the lock check before an OTP is issued (s32/d13) or the counter reset after a correct OTP (s31); it only has the reset after a correct password (C11–C12). | Low | Open — update SEQ-UC01-B so both diagrams stay aligned |

---

## Section 7 — Peer Review (Step 5)

Reviewing group: **Team__ (not yet assigned)** · Date sent: __/__/2026 · Date received: __/__/2026

| Item | Status |
|---|---|
| Folder sent to the peer group | ☐ |
| File `review-TeamXX.md` received | ☐ |
| Every comment handled (write Accept / Reject + reason at the end of the review file) | ☐ |

Template for the review file: see `review-TeamXX.template.md`.
