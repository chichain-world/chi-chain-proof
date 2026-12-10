# Decision Log

How we resolved the contradictions in the source docs. Status tells whether this is our internal decision or something Jana still has to confirm.

| Topic | Source A | Source B | Decision | Status |
| :--- | :--- | :--- | :--- | :--- |
| Platform focus | Mobile first (ia.chi) | Lean web (chi.chain) | Lean web MVP | pending Jana |
| Timeline | 18 months | 6 months | 6 months | pending Jana |
| Token name | ia | CHI | $CHI | pending Jana |
| Total supply | not set | 8.2B | 8.2B | pending Jana |
| Core strategy | Platform first | Token first with 50k LP | MVP first, token later | pending Jana |
| Network | Mainnet | Devnet first | Devnet first | pending Jana |
| Escrow | USDC lock + auto swap | Anchor Devnet | Anchor Devnet | decided |
| Fiat on/off ramp | Stripe + Transak + MoonPay | Partner based | Partner based, appendix only | decided |
| Repo structure | not specified | Public + private | Public proof, private core | decided |

## Why the pending ones matter

The pending items change the whole plan. If Jana picks mobile first, we throw away the Next.js frontend. If she picks ia over CHI, every doc and diagram changes. Wait for her answer before we build further.
