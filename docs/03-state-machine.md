# Booking State Machine

Every booking follows an explicit state machine so booking status and payment status never drift apart. Each transition is atomic, validated, logged and triggers the correct escrow, payment and notification events.

## Main Flow

PENDING -> ACCEPTED -> IN_PROGRESS -> COMPLETED -> SETTLED

## Side Branches

- PENDING -> DECLINED (worker declines)
- ACCEPTED -> CANCELLED_BY_WORKER
- ACCEPTED -> CANCELLED_BY_CLIENT
- IN_PROGRESS -> DISPUTED
- DISPUTED -> RESOLVED_FOR_WORKER
- DISPUTED -> RESOLVED_FOR_CLIENT

## Transition Effects

Each transition triggers:
- Escrow lock or release (Solana Anchor instruction)
- Payment state change (later: Stripe or ramp partner)
- Push notification to both parties
- State history log entry with triggered_by and metadata
- Supabase Realtime event for the mobile or web UI