# ADR-001: Responsive mobile web app (PWA) and unified web portal

| Field | Value |
|---|---|
| Status | Accepted |
| Date | Lesson 4 |

**Context.** Park visitors interact with MySen primarily on smartphones while walking outdoors (scanning checkpoint QR codes, viewing the 2.5D/3D map, showing e-tickets and F&B vouchers). Meanwhile, park administrators, IT staff, commercial partners, and indie artists manage campaigns, POI statuses, analytics, performance schedules, and space rental workflows on desktop browsers (`1440px` baseline, `1280px` minimum). Maintaining separate native iOS and Android codebases alongside a web portal would exceed DBIZ2 team capacity.

**Decision.** Build a single responsive web application with Progressive Web App (PWA) capabilities optimized for mobile viewports (`390px` baseline, `375px` minimum) for visitors, alongside a unified desktop-responsive web portal view for administrators, staff, commercial partners, and indie artists.

**Consequences.** Visitors can access MySen immediately via browser or QR code without app-store installation friction while still using device camera and GPS APIs (`S-F00-01` to `S-F05-01`). Native mobile apps are excluded from scope, keeping the frontend on a single shared codebase within DBIZ2 capacity.