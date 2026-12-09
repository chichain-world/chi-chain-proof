# Chi Chain — Sprint 1 Proof of Build

Public proof-of-build repository for Chi-Chain (chichain.world), a peer-to-peer skill booking marketplace on Solana. This repository contains the architecture, database schema, state machine, and roadmap produced during Sprint 1.

## Status
Sprint 1 in progress. Documentation first, code follows.

## Contents
- `docs/00-decision-log.md` — Resolved contradictions between source documents.
- `docs/01-architecture.md` — Technical architecture for the lean web MVP.
- `docs/02-database-schema.md` — PostgreSQL schema.
- `docs/03-state-machine.md` — Booking lifecycle states.
- `docs/04-tokenomics.md` — $CHI token allocation and vesting framework.
- `docs/05-roadmap.md` — 6-month delivery roadmap.
- `docs/06-why-solana.md` — Technical justification for using Solana.
- `diagrams/` — System overview diagrams.

## Technical Baseline
- **Platform:** Lean Web MVP (Next.js frontend, NestJS modular monolith backend).
- **Database:** PostgreSQL.
- **Blockchain:** Solana Devnet first, Mainnet later.
- **Smart Contracts:** Anchor framework (Rust).
- **Token Standard:** Token-2022.

## License
This project is licensed under the MIT License for reusable, non-proprietary components. See the `LICENSE` file for details. Commercial application logic remains in a private repository.
