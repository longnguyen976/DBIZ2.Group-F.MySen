# Sequence Diagram: SD-UC-01 Register & Sign In

Lesson 4, analysis level: how the parts of MySen talk to each other when a visitor registers with a one-time password (OTP), signs in with a password or with Google, resets a forgotten password, signs out, and views or edits the profile of a signed-in session. The business scope follows the [W1 Function List](../function-list/w1-function-list.md) for F-01 Identity & User Management. The visitor's choices and the loops back to earlier steps are shown in the activity diagram [AD-UC-01](../activity/AD-UC-01.md).

| Field | Value |
| --- | --- |
| Use case | UC-01 Register & Sign In |
| Version | v1.0 |
| FRs | FR-01-01 to FR-01-11 |
| Owner | Lê Thành Hiệp |

## Diagram

### SEQ-UC01-A — Register an Account (Pending Registration)

**FRs:** FR-01-01, FR-01-09

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen App
  participant Auth as Auth & RBAC Service
  participant DB as MySen Database

  Visitor->>App: A01 Open the Create Account panel (S-F00-01)
  Visitor->>App: A02 Enter phone or email and password and accept the terms of use
  App->>Auth: A03 Submit registration (phone or email, password, terms consent)
  Auth->>Auth: A04 Validate input format and password policy
  Auth->>DB: A05 Check whether the phone or email is already registered
  DB-->>Auth: A06 Return lookup result

  alt Input invalid or phone or email already registered
    Auth-->>App: A07 Reject the registration with an error, no OTP is issued
    App-->>Visitor: A08 Show the error and keep the form for correction
  else Input valid and phone or email is new
    Auth->>Auth: A09 Hash the password with a per-user salt using bcrypt or Argon2 (FR-01-09)
    Auth->>DB: A10 Hold the pending registration with purpose = register
    DB-->>Auth: A11 Confirm the pending registration
    Auth-->>App: A12 Return OTP verification required
    App-->>Visitor: A13 Open the Enter Code panel (S-F00-01)
    Note over Auth,DB: OTP issue and verification continue in SEQ-UC01-B with purpose = register
  end
```

### SEQ-UC01-B — Issue, Deliver and Verify OTP

**FRs:** FR-01-01, FR-01-02, FR-01-05, FR-01-10, FR-01-11

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen App
  participant Auth as Auth & RBAC Service
  participant DB as MySen Database
  participant Notify as Notification Adapter
  participant Provider as SMS / Email Provider

  Note over Visitor,Provider: Entered from SEQ-UC01-A (purpose = register) or SEQ-UC01-E (purpose = reset)

  Auth->>Auth: B01 Generate a 6-digit OTP valid for 5 minutes
  Auth->>DB: B02 Store only the OTP hash with expiry, purpose and single-use flag, earlier OTP no longer valid
  DB-->>Auth: B03 Confirm the OTP record
  Auth->>Notify: B04 Request OTP delivery by SMS or email
  Notify->>Provider: B05 Send the OTP message
  Provider-->>Notify: B06 Return accepted or failed
  Notify-->>Auth: B07 Return the delivery result

  alt Delivery failed
    Auth-->>App: B08 Return delivery failure, not counted as a failed attempt
    App-->>Visitor: B09 Show the delivery failure and offer a new OTP
    Note over Visitor,Auth: Tapping resend repeats the sequence from B01 with a new OTP
  else OTP delivered
    Auth-->>App: B10 Confirm the OTP was sent
    App-->>Visitor: B11 Show the Enter Code panel with the resend countdown
    Visitor->>App: B12 Enter the 6-digit OTP
    App->>Auth: B13 Submit the OTP with its purpose
    Auth->>DB: B14 Read the OTP hash, expiry, used flag and failed-attempt counter
    DB-->>Auth: B15 Return the OTP record and counter
    Auth->>Auth: B16 Compare the submitted OTP with the stored hash and check the expiry

    alt OTP correct and not expired
      Auth->>DB: B17 Mark the OTP as used
      DB-->>Auth: B18 Confirm the OTP is single-use consumed

      alt Purpose = register
        Auth->>DB: B19 Create the active account from the pending registration and store the consent record
        DB-->>Auth: B20 Return the account ID
        Auth->>Auth: B21 Issue a signed JWT access token (15 min) and a single-use refresh token (FR-01-10)
        Auth->>DB: B22 Persist the refresh token record
        DB-->>Auth: B23 Confirm the refresh token record
        Auth-->>App: B24 Return the access token and the refresh token
        App->>App: B25 Keep both tokens in secure client storage
        App-->>Visitor: B26 Open the signed-in session and show the home screen
      else Purpose = reset
        Auth-->>App: B27 Confirm the OTP for password reset, account is not changed yet
        App-->>Visitor: B28 Open the Set New Password panel (S-F00-01)
        Note over Visitor,Auth: The reset continues in SEQ-UC01-E from E08
      end
    else OTP wrong or expired
      Auth->>DB: B29 Increase the failed-attempt counter (FR-01-11)
      DB-->>Auth: B30 Return the counter value

      alt 5 consecutive failures
        Auth->>DB: B31 Block further attempts for 15 minutes
        DB-->>Auth: B32 Confirm the lock
        Auth-->>App: B33 Return locked with the remaining lock time
        App-->>Visitor: B34 Show the lock-out message
      else Fewer than 5 failures
        Auth-->>App: B35 Reject the OTP and allow a new OTP
        App-->>Visitor: B36 Show the OTP error
        Note over Visitor,Auth: A new OTP is issued from B01 and the old OTP stops working
      end
    end
  end
```

### SEQ-UC01-C — Sign In with Password

**FRs:** FR-01-03, FR-01-09, FR-01-10, FR-01-11

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen App
  participant Auth as Auth & RBAC Service
  participant DB as MySen Database

  Visitor->>App: C01 Open the Sign In panel (S-F00-01)
  Visitor->>App: C02 Enter phone or email and password
  App->>Auth: C03 Submit the credentials
  Auth->>DB: C04 Read the account lock status and failed-attempt counter
  DB-->>Auth: C05 Return the lock status

  alt Account currently locked
    Auth-->>App: C06 Reject the sign-in with the remaining lock time (FR-01-11)
    App-->>Visitor: C07 Show the lock-out message with the remaining time
  else Account not locked
    Auth->>DB: C08 Read the stored salted password hash
    DB-->>Auth: C09 Return the password hash, or no account found
    Auth->>Auth: C10 Verify the password against the salted hash (FR-01-09)

    alt Credentials correct
      Auth->>DB: C11 Clear the failed-attempt counter
      DB-->>Auth: C12 Confirm the counter is cleared
      Auth->>Auth: C13 Issue a signed JWT access token (15 min) and a single-use refresh token (FR-01-10)
      Auth->>DB: C14 Persist the refresh token record
      DB-->>Auth: C15 Confirm the refresh token record
      Auth-->>App: C16 Return the access token and the refresh token
      App->>App: C17 Keep both tokens in secure client storage
      App-->>Visitor: C18 Open the signed-in session and show the home screen
    else Credentials incorrect
      Auth->>DB: C19 Increase the failed-attempt counter (FR-01-11)
      DB-->>Auth: C20 Return the counter value

      alt 5 consecutive failures
        Auth->>DB: C21 Block further attempts for 15 minutes
        DB-->>Auth: C22 Confirm the lock
        Auth-->>App: C23 Return locked with the remaining lock time
        App-->>Visitor: C24 Show the lock-out message
      else Fewer than 5 failures
        Auth-->>App: C25 Return a generic invalid-credentials error without disclosing whether the account exists
        App-->>Visitor: C26 Show the invalid-credentials error and keep the form
      end
    end
  end
```

### SEQ-UC01-D — Sign In with Google (SSO)

**FRs:** FR-01-04, FR-01-10

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen App
  participant Google as Google Identity
  participant Auth as Auth & RBAC Service
  participant DB as MySen Database

  Visitor->>App: D01 Tap Continue with Google (S-F00-01)
  App->>Google: D02 Redirect to Google OAuth 2.0 / OpenID Connect
  Google->>Visitor: D03 Ask the visitor to authenticate and consent

  alt Visitor cancels or Google refuses
    Visitor-->>Google: D04 Cancel or fail the authentication
    Google-->>App: D05 Return cancellation or error, no ID token
    App-->>Visitor: D06 Show the Google sign-in failed message
  else Identity confirmed
    Visitor-->>Google: D07 Authenticate with Google
    Google-->>App: D08 Return the ID token
    App->>Auth: D09 Submit the ID token
    Auth->>Google: D10 Verify the ID token (signature, client ID, expiry)
    Google-->>Auth: D11 Return the verification result

    alt ID token invalid or expired
      Auth-->>App: D12 Reject the sign-in, no session and no account created
      App-->>Visitor: D13 Show the Google sign-in failed message
    else ID token valid
      Auth->>DB: D14 Look up the account linked to the Google identity
      DB-->>Auth: D15 Return the linked account or none

      alt Linked account exists
        Auth->>DB: D16 Sign in the linked account, no new account is created
        DB-->>Auth: D17 Confirm the account
      else No linked account
        Auth->>DB: D18 Create a new account from the Google profile
        DB-->>Auth: D19 Return the new account ID
      end

      Auth->>Auth: D20 Issue a signed JWT access token (15 min) and a single-use refresh token (FR-01-10)
      Auth->>DB: D21 Persist the refresh token record
      DB-->>Auth: D22 Confirm the refresh token record
      Auth-->>App: D23 Return the access token and the refresh token
      App->>App: D24 Keep both tokens in secure client storage
      App-->>Visitor: D25 Open the signed-in session and show the home screen
    end
  end
```

### SEQ-UC01-E — Reset a Forgotten Password

**FRs:** FR-01-05, FR-01-02, FR-01-09, FR-01-11

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen App
  participant Auth as Auth & RBAC Service
  participant DB as MySen Database

  Visitor->>App: E01 Tap Forgot password (S-F00-01)
  Visitor->>App: E02 Enter the registered phone or email
  App->>Auth: E03 Request a password reset
  Auth->>DB: E04 Hold the reset request with purpose = reset
  DB-->>Auth: E05 Confirm the held request
  Auth-->>App: E06 Return the same general response whether or not the account exists
  App-->>Visitor: E07 Open the Enter Code panel (S-F00-01)
  Note over Visitor,DB: OTP issue and verification run in SEQ-UC01-B with purpose = reset, then the Set New Password panel opens

  Visitor->>App: E08 Enter a new password
  App->>Auth: E09 Submit the new password for the verified reset request
  Auth->>Auth: E10 Check the new password against the password policy

  alt New password does not meet the policy
    Auth-->>App: E11 Reject the new password, the existing password stays
    App-->>Visitor: E12 Show the policy error and keep the Set New Password panel
  else New password meets the policy
    Auth->>Auth: E13 Hash the new password with a per-user salt (FR-01-09)
    Auth->>DB: E14 Replace the stored password hash
    DB-->>Auth: E15 Confirm the new hash
    Auth->>DB: E16 Revoke all other active sessions of the account
    DB-->>Auth: E17 Confirm the revoked sessions
    Auth-->>App: E18 Return password changed
    App-->>Visitor: E19 Show the password-changed confirmation, a fresh sign-in is required
  end
```

### SEQ-UC01-F — Sign Out

**FRs:** FR-01-06

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen App
  participant Auth as Auth & RBAC Service
  participant DB as MySen Database

  Visitor->>App: F01 Select Log out (S-F01-01)
  App->>Auth: F02 Request sign-out with the current refresh token
  Auth->>DB: F03 Revoke the current refresh token
  DB-->>Auth: F04 Confirm the revoked token
  Auth-->>App: F05 Confirm the sign-out
  App->>App: F06 Clear the local secure token storage
  App-->>Visitor: F07 Return to the sign-in screen (S-F00-01)
```

### SEQ-UC01-G — View and Edit Profile in a Signed-In Session

**FRs:** FR-01-07, FR-01-08, FR-01-10

```mermaid
sequenceDiagram
  actor Visitor as Park Visitor
  participant App as MySen App
  participant Auth as Auth & RBAC Service
  participant DB as MySen Database

  Visitor->>App: G01 Open the profile (S-F01-01)
  App->>Auth: G02 Request the profile with the access token
  Auth->>Auth: G03 Verify the access token signature and expiry (FR-01-10)

  alt Access token expired and silent refresh fails
    Auth-->>App: G04 Reject, refresh token invalid, revoked or expired
    App->>App: G05 Clear the local secure token storage
    App-->>Visitor: G06 End the session and show the sign-in screen (S-F00-01)
  else Access token valid, or renewed by silent refresh
    opt Access token had expired
      App->>Auth: G07 Silent refresh with the single-use refresh token
      Auth->>DB: G08 Validate the refresh token and rotate it
      DB-->>Auth: G09 Confirm the used token is revoked and a new one is stored
      Auth-->>App: G10 Return a new access token and a new refresh token
    end

    Auth->>Auth: G11 Check the role permission for the request (FR-01-08)

    alt Role not permitted
      Auth-->>App: G12 Refuse with HTTP 403, protected records unchanged
      App-->>Visitor: G13 Show the access-denied notice
    else Role permitted
      Auth->>DB: G14 Read the visitor profile
      DB-->>Auth: G15 Return display name, date of birth, avatar, phone and email
      Auth-->>App: G16 Return the profile
      App-->>Visitor: G17 Show the profile with phone and email read-only

      Visitor->>App: G18 Edit display name, date of birth or avatar and tap Save
      App->>Auth: G19 Submit the profile changes
      Auth->>Auth: G20 Validate the field rules

      alt A field is invalid
        Auth-->>App: G21 Reject the changes with field errors
        App-->>Visitor: G22 Show the field errors, profile stays unchanged
      else All fields valid
        Auth->>DB: G23 Save the updated profile
        DB-->>Auth: G24 Confirm the saved profile
        Auth-->>App: G25 Return the saved profile
        App-->>Visitor: G26 Show the new values and the saved confirmation
      end
    end
  end
```

## Notes

* **Lifelines:** "Auth & RBAC Service", "Notification Adapter" and "MySen Database" are elements of [architecture.md](../architecture/adr/architecture.md). "Google Identity" and "SMS / Email Provider" are external entities in [context-diagram.md](../context/context-diagram.md); the provider is shown as "Messaging Providers" in AD-UC-01 and reached through the Notification Adapter (ADR-004).
* **Scope:** All seven diagrams belong to UC-01. Function IDs and business scope follow W1; the sequences do not redefine the Function List. Account-wide role enforcement on every API route (FR-01-08) belongs to [AD-UC-10](../activity/AD-UC-10.md); here it appears only as the permission check on the profile request (G11 to G13).
* **Shared OTP flow:** Registration (SEQ-UC01-A) and password reset (SEQ-UC01-E) both hand over to SEQ-UC01-B. The OTP purpose (`register` or `reset`) decides what happens after a correct OTP (B19 to B26 or B27 and B28). A resend or a rejected OTP repeats the sequence from B01 and the earlier OTP stops working (AD-UC-01 assumption A-02).
* **Lock-out (FR-01-11):** One failed-attempt counter is shared by OTP and password attempts (AD-UC-01 A-03). The lock for a registration applies to the pending phone or email (A-04). A failed OTP delivery is not counted (A-05). Clearing the counter after a correct password (C11 to C12) follows from the word "consecutive" in FR-01-11.
* **Security:** Passwords and OTPs are stored only as hashes (FR-01-09, FR-01-02). Sign-in failure messages do not reveal whether an account exists (FR-01-03); the reset request returns the same response for any phone or email (E06). The access token lives 15 minutes and the refresh token is single-use and rotated (FR-01-10, ADR-002).
* **After a password reset:** The visitor must sign in again; the reset does not start a session (AD-UC-01 A-06). Other devices are signed out at E16.
* **Traceability:** Message IDs use the letter of their diagram and a running number. Interaction numbers on screens follow [S-F00-01](../external-design/screens/screen-spec-S-F00-01.md) (panels A to E) and [S-F01-01](../external-design/screens/screen-spec-S-F01-01.md).
* **Open points:** The password policy (minimum length, character classes) is not defined in FR-01-01 and FR-01-05. The Google flow does not check the 15-minute lock (AD-UC-01 review C-01). A Google account may duplicate a password account with the same email (AD-UC-01 review C-05, accepted for release 1). The resend countdown length and the avatar file rules are open in the screen specs.

### Alignment with AD-UC-01

| Sequence | AD-UC-01 nodes |
|---|---|
| `SEQ-UC01-A` | `v2`, `s1`, `d2`, `s2`, `s3`, `s4` |
| `SEQ-UC01-B` | `s6`, `p1`, `d3`, `s7`, `v3`, `s8`, `d4`, `s9`, `d5`, `s10`, `s11`, `s12`, `d6`, `s13`, `s28` |
| `SEQ-UC01-C` | `v6`, `s17`, `d8`, `s18`, `s19`, `d9`, `s20`, `d10`, `s21`, `s22`, `s28` |
| `SEQ-UC01-D` | `v7`, `s23`, `g1`, `s24`, `d11`, `s27`, `d12`, `s25`, `s26`, `s28` |
| `SEQ-UC01-E` | `v4`, `s5`, `v5`, `d7`, `s16`, `s14`, `s15`, `v12` |
| `SEQ-UC01-F` | `v10`, `s29`, `v11` |
| `SEQ-UC01-G` | Not drawn in AD-UC-01 (section 4.3); covers FR-01-07 and the permission check of FR-01-08 |

The `alt` on the OTP result in SEQ-UC01-B matches decision `d4`, the lock check in SEQ-UC01-C matches `d8`, the credential check matches `d9`, and the Google token check matches `d11`.

### FR traceability

| W1 Function | Sequence coverage |
|---|---|
| `FR-01-01` | `SEQ-UC01-A`, `SEQ-UC01-B` |
| `FR-01-02` | `SEQ-UC01-B`, `SEQ-UC01-E` |
| `FR-01-03` | `SEQ-UC01-C` |
| `FR-01-04` | `SEQ-UC01-D` |
| `FR-01-05` | `SEQ-UC01-E` |
| `FR-01-06` | `SEQ-UC01-F` |
| `FR-01-07` | `SEQ-UC01-G` |
| `FR-01-08` | `SEQ-UC01-G` |
| `FR-01-09` | `SEQ-UC01-A`, `SEQ-UC01-C`, `SEQ-UC01-E` |
| `FR-01-10` | `SEQ-UC01-B`, `SEQ-UC01-C`, `SEQ-UC01-D`, `SEQ-UC01-G` |
| `FR-01-11` | `SEQ-UC01-B`, `SEQ-UC01-C`, `SEQ-UC01-E` |
