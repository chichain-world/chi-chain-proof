# Why Solana

Short answer: it is the chain that fits the escrow flow, the cost per booking and the reputation attestation model.

## Cost and speed

A booking escrow is a small amount. Transaction fees of around 0.0002 dollars and sub-second finality make micro escrows work. On Ethereum mainnet the fee alone can be bigger than the booking.

## Token-2022

Token-2022 gives us non-transferable work credentials out of the box. The reputation attestation does not need a custom program for every booking.

## Tooling we actually use

- Anchor for the escrow program.
- Jupiter for swaps later, not in the MVP.
- Squads for treasury multisig.
- Helius for webhooks, optional.
- Pyth for FX rates, deferred.

## Public good

We open source the escrow program and the credential schema. Any marketplace, DAO or hiring tool on Solana can reuse them.
