# E-commerce Order Flow — Business Analysis Case Study

> Generic process study (no real prices, margins, counterparties, or confidential data).

## Context & Problem
In multi-channel e-commerce operations (marketplace + integrator/middleware + ERP), order and stock data can drift between systems. The goal of this case study is to map the happy path, highlight high-risk handoffs, and define testable requirements.

## Order Flow Diagram (Mermaid)
```mermaid
flowchart LR
    A[Customer Places Order] --> B[Marketplace / Storefront]
    B --> C[Order Integrator]
    C --> D{Stock & Price Check in ERP}
    D -->|OK| E[Reserve Stock & Invoice]
    D -->|Mismatch / OOS| F[Exception Queue / Manual Review]
    E --> G[Shipment & Tracking Sync]
    G --> H[Returns / Claims Handling]

```
## Key Bottlenecks & Risks
Stock drift (XML feed vs. ERP): Delayed sync can allow orders on zero-stock items.

Price / fee mismatch: Manual edits in one channel without propagation cause disputes.

Status desynchronization: Missing carrier callbacks leave orders stuck in processing.

## User Stories & Acceptance Criteria
### US-01: Prevent overselling on zero stock
Story: As a Marketplace Operations Specialist, I want to block or flag offers when available stock reaches zero, so that customers do not buy unavailable items.

Acceptance Criteria (Given / When / Then):

Given an active listing mapped to an SKU,

When the latest stock sync reports available_qty <= 0,

Then the listing status is set to paused/out-of-stock within the sync window and an exception log entry is created.

### US-02: Flag price discrepancies before fulfillment
Story: As a Business Analyst, I want automated discrepancy flags between ERP baseline price and channel price, so that pricing errors are caught before invoicing.

Acceptance Criteria (Given / When / Then):

Given an imported order with channel unit price and ERP reference price,

When abs(channel_price - erp_price) > tolerance_threshold,

Then the order is routed to the exception queue with both values and timestamp recorded.

### US-03: Propagate shipment tracking back to channel
Story: As a Customer Support Coordinator, I want tracking numbers synced back to the sales channel automatically, so that buyers see accurate delivery status without manual tickets.

Acceptance Criteria (Given / When / Then):

Given a packed order with a generated carrier waybill,

When the shipment is confirmed in the fulfillment step,

Then the tracking ID and shipped status are pushed to the channel and retries are logged on failure.
