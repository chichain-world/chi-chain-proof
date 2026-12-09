# Technical Architecture — Lean Web MVP

This document outlines the high-level technical architecture for the Chi-Chain MVP. It is based on a lean, web-first approach to deliver a functional proof-of-build within Sprint 1.

## 1. System Overview

- **Frontend:** A responsive web application built with **Next.js** and **React**. It will handle user interfaces for workers, employers, and administrators.
- **Backend:** A modular monolith built with **NestJS** and TypeScript. This provides structure and clear boundaries between domains like Auth, Profiles, Bookings, and Payments.
- **Database:** **PostgreSQL** as the primary data store for all off-chain data (users, profiles, bookings, messages).
- **Blockchain:** **Solana** (starting on Devnet). It will be used for the $CHI token and the escrow smart contract.
- **Smart Contracts:** Written in **Rust** using the **Anchor** framework for security and developer velocity.

## 2. Core Components

- **API Layer (NestJS):** Exposes REST endpoints for the frontend. Handles business logic, authentication, and database interactions.
- **Database (PostgreSQL):** Stores all application state. The schema is detailed in `02-database-schema.md`.
- **Solana Program (Anchor):** Manages the escrow logic. It will hold funds in a Program Derived Address (PDA) and release them based on instructions from the backend or a designated signer.
- **AI Profile Builder:** A service module that uses a Large Language Model (LLM) to help workers generate profile descriptions. This is an off-chain feature.

## 3. Data Flow (High-Level)

1. A user (Employer) creates a booking via the Next.js frontend.
2. The request is sent to the NestJS backend.
3. The backend creates a booking record in PostgreSQL and initiates a transaction on the Solana Devnet to fund the escrow.
4. The Solana program emits an event, which is picked up by a Helius webhook and sent to the backend to update the booking status.
5. The worker completes the service and the employer confirms completion.
6. The backend triggers the release of funds from the escrow on Solana.
