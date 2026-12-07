# ADR-004: Dedicated background scheduler and notification adapter for timed jobs and alerts

| Field | Value |
|---|---|
| Status | Accepted (after Lesson 7) |
| Date | Lesson 7 |

**Context.** Activity modeling for daily loyalty streaks (`AD-UC-05`), ticket order timeouts (`UC-02`), and marketing campaigns (`UC-09`) showed that the system must autonomously expire unpaid 15-minute ticket reservations, detect users whose daily login streak is at risk before midnight, reset expired streaks at 00:00, and dispatch scheduled promotional notifications without manual admin intervention.

**Decision.** Add a background Scheduler component inside the business layer to trigger timed cron jobs across the Ticketing, Gamification, and Campaign services, connected to a unified Notification Adapter backed by external messaging providers (FCM / APNs for push notifications, plus SMS / Email for OTP and booking confirmations).

**Consequences.** Timed streak resets, order expirations, and evening reminder alerts run reliably on schedule. External messaging delivery logic is decoupled behind the Notification Adapter, allowing notification templates and delivery channels to evolve without modifying core business services.