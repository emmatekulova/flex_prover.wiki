## What Hedera Does Here

FlexProver's core is a Flare TEE that fetches Binance trade data inside a hardware enclave and writes an attested proof on Coston2. Hedera adds one thing on top: **a WHALE token that is minted and sent to the user's Hedera account when their proof is verified**.

The WHALE token (`0.0.8515448`) is a **fungible HTS token** (`FUNGIBLE_COMMON`) deployed on Hedera Testnet. It acts as a verifiable membership badge — you can only receive one if you have a real TEE-attested Binance proof.

---

## Token Details

| Property | Value |
|---|---|
| Token ID | `0.0.8515448` |
| Name | FlexProver Whale |
| Symbol | `WHALE` |
| Type | `FUNGIBLE_COMMON` |
| Network | Hedera Testnet |
| Hashscan | [hashscan.io/testnet/token/0.0.8515448](https://hashscan.io/testnet/token/0.0.8515448) |

---

## How It Works

### Full flow

```
User pastes Coston2 attestation URL + Hedera account ID
       │
       ▼
Frontend fetches nonce from backend → user signs message with wallet
       │
       ▼
Next.js /api/whale/verify:
  1. Fetches Coston2 tx logs via Blockscout API
  2. ABI-decodes AttestationPublished event data
  3. Extracts wallet from proof JSON payload
  4. Rejects with 403 if proof.wallet != connected wallet
       │
       ▼ (wallet matches)
Go backend /verify:
  1. Consumes nonce (one-time, 5 min expiry)
  2. Recovers EVM address from personal_sign signature
  3. Rejects if recovered address != walletAddress
  4. Parses Hedera account ID (0.0.XXXXXX)
  5. TokenMintTransaction → mints 1 WHALE to treasury
  6. TransferTransaction → sends 1 WHALE to user
       │
       ▼
User's Hedera account receives 1 WHALE token
```

---

## Backend Endpoints (Go, port 8080)

### `GET /nonce`
Returns a one-time 32-char hex nonce. Expires after 5 minutes. Consumed on use — cannot be replayed.

```json
{ "nonce": "a3f1c8..." }
```

### `POST /verify`
```json
{
  "walletAddress":   "0xdaa298...",
  "attestationUrl":  "https://coston2-explorer.flare.network/tx/0x...",
  "hederaAccountId": "0.0.8513382",
  "nonce":           "a3f1c8...",
  "signature":       "0x1b2c..."
}
```

The message the user signs (must match exactly):
```
FlexProver Whale Verification

Attestation: {attestationUrl}
Hedera Account: {hederaAccountId}
Nonce: {nonce}
```

**Responses:**
- `{ "status": "minted" }` — WHALE sent successfully
- `{ "status": "needs_association", "message": "..." }` — account has no auto-association slots, user must associate manually via HashPack
- `{ "status": "error", "message": "..." }` — anything else

---

## HTS Operations (Go SDK)

```go
import "github.com/hashgraph/hedera-sdk-go/v2"

// Mint 1 fungible unit to treasury
hedera.NewTokenMintTransaction().
    SetTokenID(tokenID).   // 0.0.8515448
    SetAmount(1).
    Execute(client)

// Transfer 1 unit from treasury to recipient
hedera.NewTransferTransaction().
    AddTokenTransfer(tokenID, operatorID, -1).  // debit treasury
    AddTokenTransfer(tokenID, recipientID, 1).  // credit user
    Execute(client)
```

---

## Proof Ownership Check (Next.js proxy)

Before the Go backend is called, `frontend/app/api/whale/verify/route.ts` decodes the on-chain proof to make sure the attestation URL actually belongs to the connected wallet:

```typescript
// 1. Extract tx hash from attestation URL
// 2. Fetch logs from Coston2 Blockscout API
GET https://coston2-explorer.flare.network/api/v2/transactions/{txHash}/logs

// 3. ABI-decode logs[0].data
//    Event: AttestationPublished(address indexed tee, bytes payload, bytes signature, uint256 timestamp)
//    data encodes: (bytes payload, bytes signature, uint256 timestamp)
const [payloadHex] = decodeAbiParameters(
  parseAbiParameters("bytes payload, bytes signature, uint256 timestamp"),
  logData
)

// 4. Decode payload bytes as UTF-8 JSON
// {"source":"binance-profile-growth","wallet":"0xdaa298...","growthPercent":"-0.95",...}
const proof = JSON.parse(Buffer.from(payloadHex.slice(2), "hex").toString("utf-8"))

// 5. Reject if wallet mismatch
if (proof.wallet.toLowerCase() !== walletAddress.toLowerCase()) → 403
```

---

## Auto-Association

Hedera requires accounts to "associate" a token before receiving it. Most testnet accounts created via the Mirror Node EVM alias lookup have `max_automatic_token_associations > 0`, so the transfer succeeds without any user action.

If the account has no slots, the backend returns `needs_association` and the frontend shows:
> "Please associate token 0.0.8515448 via HashPack or hashscan.io, then try again."




### **Hedera Token Service (HTS) Implementation**

| HTS Feature | When | For What |
| :--- | :--- | :--- |
| **TokenMintTransaction** | When a user submits a verified Binance proof. | Mints **1 WHALE** token to the treasury account. |
| **TransferTransaction** | Immediately after the minting is successful. | Sends **1 WHALE** from the treasury to the user's Hedera account. |
| **FUNGIBLE_COMMON Token** | Created once at deployment time. | The official **WHALE** badge token itself (`0.0.8515448`). |

---

> **Developer Note:** This architecture keeps the on-chain footprint minimal and efficient. By using only two SDK calls per user verification, we ensure high performance and low HBAR transaction fees while maintaining a 100% native Hedera workflow.
---

## Bounty Track Fit

### "No Solidity Allowed" — $3,000 (up to 3 × $1,000)

| Requirement | How we meet it |
|---|---|
| Hedera SDK only, no Solidity | Pure Go SDK (`hedera-sdk-go/v2`). Zero `.sol` files on Hedera. |
| Two native Hedera services | HTS (mint + transfer). HCS audit log is the natural second service to add. |
| Public GitHub repo + README | This repo |
| ≤5 min demo | Nonce → sign → proof check → WHALE minted → visible on Hashscan |

### "Tokenization on Hedera" — $2,500 (up to 2 × $1,250)

| Requirement | How we meet it |
|---|---|
| Create/manage tokens via HTS | `FUNGIBLE_COMMON` token with mint + transfer lifecycle |
| Deploy on Hedera Testnet | Token `0.0.8515448` live on testnet |
| Public GitHub repo | This repo |
| Demo: creation + lifecycle op | Token on Hashscan → mint via UI → balance in recipient account |


we use Go SDK no  JavaScript/TypeScript SDK
---

## What Is NOT Implemented (and Why)

| Feature | Status |
|---|---|
| NFT / serial numbers | Token is `FUNGIBLE_COMMON` — NFT calls do not apply |
| KYC grants | Token has no KYC key set |
| Royalty / pause / freeze | Not configured on this token |
| HCS audit log | Planned — not yet wired into the backend |
| `eth_sign` association | Removed — MetaMask v12 dropped `eth_sign` entirely |
