# Architecture

This is the lean web MVP for Chi-Chain. The goal of Sprint 1 is a working proof on Devnet, not the full product.

## System

- Frontend: Next.js. Workers, employers and admins all use the same web app.
- Backend: NestJS modular monolith. Modules: Auth, Profiles, Bookings, Messages, Chain, AI, Admin.
- Database: PostgreSQL. Off-chain data only.
- Chain: Solana Devnet first, Mainnet later.
- Contracts: Anchor in Rust.
- Token: Token-2022.

## Core parts

- API layer (NestJS). REST endpoints, auth, business logic, DB access.
- Database (PostgreSQL). Schema in 02-database-schema.md.
- Escrow program (Anchor). Holds funds in a PDA. Releases on signed instructions.
- AI profile builder. Off-chain LLM call. Helps workers write profiles.

## Data flow

1. Employer creates a booking in the web app.
2. Backend writes the booking to PostgreSQL and starts a Devnet transaction to fund the escrow.
3. Anchor program emits an event. Helius webhook forwards it. Backend updates status.
4. Worker completes the job. Employer confirms.
5. Backend triggers the release on Solana.

## Open questions

- Do we need Pyth FX in the MVP? Probably not. Use a simple rate later.
- Do we need Helius on Devnet? Nice to have, not required. We can poll instead.

## Future target architecture (not part of Sprint 1)

The full production stack is in diagrams/future-target-architecture.png. It has mobile clients, Supabase, Typesense, Redis, Persona, Transak and Checkr. Not in Sprint 1. It comes after the MVP is proven and funded.
