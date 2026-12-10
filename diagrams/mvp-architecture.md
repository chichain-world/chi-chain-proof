# MVP Architecture

The lean web MVP used in Sprint 1. Small on purpose.

```mermaid
flowchart TD
    U[Workers / Employers / Admin] --> FE[Next.js Web App]
    FE --> BE[NestJS Backend]
    BE --> DB[(PostgreSQL)]
    BE --> AI[AI Profile Builder]
    BE --> SC[Anchor Escrow Program]
    SC --> SOL[Solana Devnet]
    SC --> TOK[Token-2022 CHI]
    SOL --> WH[Helius Webhook, optional]
    WH --> BE
```

## What this proves

A user can create a booking. The backend locks funds in escrow on Solana Devnet. The escrow releases when both sides confirm. The token and the credential live on chain. The rest stays off chain.