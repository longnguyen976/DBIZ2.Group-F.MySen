# ADR-002: Token-based authentication (JWT) with Role-Based Access Control

| Field | Value |
|---|---|
| Status | Accepted |
| Date | Lesson 4 |

**Context.** MySen serves distinct user groups—Park Visitors, Commercial Partners, Indie Artists, Park Staff, and Administrators (`SyR-01`)—each requiring strictly scoped permissions across e-ticketing, loyalty wallets, partner booth operations, artist event scheduling, POI wait-time updates, and system analytics. Visitors also expect fast onboarding via social accounts or phone/email OTP without complex password management.

**Decision.** Implement stateless JWT (JSON Web Token) authentication supporting OAuth2 social login (Google Identity) and phone/email OTP verification (`S-F00-01`), paired with server-side Role-Based Access Control (RBAC) enforcing `VISITOR`, `PARTNER`, `ARTIST`, `STAFF`, and `ADMIN` roles on every API route.

**Consequences.** API requests remain stateless and easy to scale across services. Unauthorized cross-role access (such as a visitor accessing admin campaign or POI operations endpoints) is blocked at the business layer, while sensitive user credentials are protected via standard OAuth2 delegation and hashed OTP tokens.