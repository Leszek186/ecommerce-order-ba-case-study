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
