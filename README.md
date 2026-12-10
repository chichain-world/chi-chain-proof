# Chi Chain - Sprint 1 Proof of Build

Public proof-of-build repo for Chi-Chain (chichain.world), a peer-to-peer skill booking marketplace on Solana. This repo holds what we produced in Sprint 1: architecture, database schema, booking state machine, roadmap and token framework.

## Status

Sprint 1 in progress. Docs first. Code follows.

## Contents

- docs/00-decision-log.md - how we resolved the contradictions in the source docs
- docs/01-architecture.md - lean web MVP architecture
- docs/02-database-schema.md - PostgreSQL tables
- docs/03-state-machine.md - booking lifecycle
- docs/04-tokenomics.md - CHI supply and vesting, pending confirmation
- docs/05-roadmap.md - 6 month plan
- docs/06-why-solana.md - why Solana and not another chain
- docs/07-requirements-traceability.md - what Jana asked for and where it is
- diagrams/ - system diagrams

## Baseline

- Frontend: Next.js
- Backend: NestJS modular monolith
- Database: PostgreSQL
- Blockchain: Solana, Devnet first
- Contracts: Anchor (Rust)
- Token: Token-2022

## License

MIT for the reusable parts. Commercial application code stays in the private repo.
