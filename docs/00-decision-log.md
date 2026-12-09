# Decision Log

This log records key decisions made to resolve contradictions between the source documents and to establish a clear technical baseline for Sprint 1.

| Topic | ia.chi Version | chi.chain / Token Swap Version | Decision | Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **Platform Focus** | Mobile-first (React Native) | Lean Web MVP | **Lean Web MVP** | Faster to build, demonstrate, and iterate for a proof-of-build. Mobile can be a future appendix. |
| **Timeline** | 18 months | ~6 months | **~6 months** | Aligns with the lean MVP scope and investor expectations for a grant-ready prototype. |
| **Token Name** | ia / IA | CHI / $CHI | **$CHI** | Matches the project name "Chi Chain" and the most recent agreement draft. |
| **Total Supply** | Not specified | 8,200,000,000 | **8,200,000,000** | A fixed, symbolic number (approx. one token per person) provides clarity for tokenomics. |
| **Core Strategy** | Platform-first | Token-first with $50k liquidity | **MVP-first, Token later** | Building a working product is the strongest proof for investors and grants. Token launch follows readiness. |
| **Blockchain Network** | Mainnet | Devnet first | **Devnet first** | Standard practice for safe development and testing before any real-value transactions. |
| **Escrow Logic** | USDC lock + auto-swap | Anchor Devnet escrow | **Anchor Devnet escrow** | A direct, auditable escrow on Devnet is the clearest proof of technical capability. |
| **Fiat On/Off-Ramp** | Stripe + Transak + MoonPay | On/off-ramp partners | **Partner-based (integration appendix)** | Building a custom solution is out of scope for Sprint 1. We will document the integration plan. |
| **Repository Structure** | Not specified | Public + Private repos | **Public Proof + Private Core** | Balances the need for a public "proof-of-work" with protecting proprietary business logic. |
