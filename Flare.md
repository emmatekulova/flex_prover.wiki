# Flare Bounty Qualification: TEE Extensions + Smart Account Direction

## What this project is
Flex Prover is a trust-minimized way to prove trading performance from Binance without exposing full account data.

The core idea is simple:
1. User connects wallet in the frontend.
2. User submits Binance read-only API key + secret.
3. A Flare TEE Extension fetches account snapshot data and computes portfolio growth.
4. The TEE signs the result.
5. The signed payload is published on-chain.
6. The app reads the attestation back by transaction hash and shows it in the UI.

So instead of "trust me, I made this profit", we provide a verifiable attestation.

## Why this fits the sponsor track
This bounty asks teams to build around:
1. TEE Extensions
2. Smart Accounts
3. Ideally both together

Our current implementation is strongly centered on TEE Extensions and already demonstrates the exact pattern Flare is promoting: offchain compute + secure execution + signed result + onchain proof.

## How we use TEE Extensions in practice
We are not using TEE as a buzzword. It is the execution layer for the part that cannot be done on-chain.

### Offchain logic we run inside TEE
1. Call Binance authenticated APIs.
2. Fetch account snapshot history.
3. Compute growth over a selected window.
4. Build a payload with key fields:
   - wallet
   - window
   - start snapshot
   - end snapshot
   - growth percent
5. Sign payload with TEE key.

### Why this matters
1. Binance data access stays in a secure execution context.
2. The output is signed, so consumers can verify integrity.
3. On-chain publication gives an immutable record tied to tx hash.
4. Frontend can fetch and display the same attested result users can verify later.

## Verifiable flow (end to end)
Current app flow in plain terms:
1. Frontend submits credentials + wallet to backend wrapper.
2. Backend runs publish-attestation.
3. publish-attestation sends instruction to local TEE extension and receives signed payload.
4. publish-attestation calls BinanceAttestationStore on Coston2.
5. Backend runs read-attestation with returned tx hash.
6. Frontend receives parsed result and renders:
   - wallet from attestation
   - provided wallet address
   - start date/timestamp
   - end date/timestamp
   - profit percentage

This gives both user-friendly UX and auditability.

## Smart Account angle in this project
Today, wallet flow is handled through WalletConnect/SIWX. That gives us wallet identity binding in the app.

For Smart Accounts specifically, the direction is clear:
1. Keep the same attestation engine (TEE + signed payload + onchain store).
2. Add XRPL payment-triggered intent so users can initiate the same attestation flow from XRPL-native UX.
3. Keep verification format unchanged so existing attestation consumers still work.

In short: TEE execution is already done. Smart Account integration is the next layer for XRPL-native intent.

## Why this design is practical for users
1. Users do not need to share full account visibility with random third parties.
2. Result is not a screenshot and not manual reporting.
3. Data shown in frontend comes from a tx-backed attestation flow.
4. Verification can be repeated later using tx hash.

## Why this design is practical for builders
1. Clear separation of concerns:
   - frontend: collect input + show output
   - backend wrapper: orchestrate publish/read commands
   - TEE handler: secure data fetch + computation + signing
   - contract: immutable event record
2. Easy to extend to new metrics while preserving the same trust model.
3. Easy to integrate additional Flare infrastructure later (for example, FDC/FTSO/Secure Random) when it improves product value.

## Qualification summary
Based on sponsor requirements, this project qualifies strongly under:
1. TEE Extensions for attested offchain logic and signed results.
2. Verifiable execution pattern tied to onchain output.
3. Clear path to combine with Smart Accounts for XRPL-native triggers.

This is not a mock architecture slide. It is implemented as a working flow and exposed in frontend as submit -> publish -> read -> render.
