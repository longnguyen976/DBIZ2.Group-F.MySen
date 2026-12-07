# ADR-003: Integrate external payment gateways (VNPay/MoMo) via webhook callbacks

| Field | Value |
|---|---|
| Status | Accepted |
| Date | Lesson 4 |

**Context.** Visitors need to purchase park admission e-tickets digitally (`UC-02`, `SyR-02`) using popular Vietnamese cashless methods, and administrators need to process approved manual refunds back to the original payment source. Handling raw bank card data or building direct banking integrations introduces severe PCI-DSS compliance overhead and security risks beyond project scope.

**Decision.** Delegate all monetary transactions to external payment gateways (VNPay and MoMo). The Ticketing & Wallet Service generates a signed payment URL, redirects the user (`S-F02-02`), and updates order status to `PAID` only upon receiving a verified server-to-server IPN/webhook callback before issuing the QR e-ticket (`S-F02-03`). Approved manual refund requests are similarly dispatched via gateway refund APIs and transitioned to `REFUNDED` upon callback confirmation.

**Consequences.** MySen stores zero sensitive card or e-wallet credentials. Order fulfillment and refund reconciliation remain reliable even if the visitor closes their browser mid-redirect, though the Ticketing & Wallet Service must handle idempotent webhook retries and 15-minute unpaid order expirations gracefully.