# Technical Architecture — Lean Web MVP

This document outlines the high-level technical architecture for the Chi-Chain MVP. It is based on a lean, web-first approach to deliver a functional proof-of-build within Sprint 1.

## 1. System Overview

- **Frontend:** A responsive web application built with **Next.js** and **React**. It handles user interfaces for workers, employers, and administrators.
- **Backend:** A modular monolith built with **NestJS** and TypeScript. Provides clear boundaries between Auth, Profiles, Bookings, and Payments.
- **Database:** **PostgreSQL** as the primary data store for all off-chain data (users, profiles, bookings, messages).
- **Blockchain:** **Solana** (Devnet first, Mainnet later). Used for the $CHI token and the escrow smart contract.
- **Smart Contracts:** Written in **Rust** using the **Anchor** framework.

## 2. Core Components

- **API Layer (NestJS):** REST endpoints for the frontend, business logic, auth, database access.
- **Database (PostgreSQL):** Stores application state. See `02-database-schema.md`.
- **Solana Program (Anchor):** Escrow logic. Holds funds in a PDA and releases based on signed instructions.
- **AI Profile Builder:** Off-chain service using an LLM to help workers generate profile descriptions.

## 3. Data Flow

1. Employer creates a booking via the Next.js frontend.
2. Request goes to the NestJS backend.
3. Backend creates a booking record in PostgreSQL and initiates a Solana Devnet transaction to fund the escrow.
4. The program emits an event, Helius webhook forwards it, backend updates status.
5. Worker completes the service, employer confirms.
6. Backend triggers escrow release on Solana.

## 4. Future Target Architecture (Not Part of Sprint 1)

The full production target stack, including mobile clients, managed search and cache layers, and the complete fiat on/off-ramp integration, is documented separately in `diagrams/future-target-architecture.png`. It is not part of Sprint 1. Sprint 1 uses only the lean web MVP described above. The future stack will be introduced after the MVP is proven and funded.