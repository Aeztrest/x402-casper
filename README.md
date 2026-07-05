# x402-casper

An implementation of the [x402 HTTP micropayment protocol](https://www.x402.org/)
for [Casper Network](https://casper.network) — pay-per-request settlement
over HTTP 402, with no accounts, API keys, or subscriptions required.

## What x402 is for

A client hits a paywalled endpoint; the server responds `402 Payment
Required` with the exact payment terms (asset, amount, recipient); the
client signs a payment authorization and retries the request with an
`X-PAYMENT` header; the server verifies and settles it, then serves the
resource. No pre-registration, no billing relationship — just pay-as-you-go,
which is especially suited to autonomous/agentic clients (an AI agent, a
script, a bot) paying for API access with no human in the loop.

## What this library does

Casper's `exact` x402 scheme is implemented as an EIP-712 typed message,
`TransferWithAuthorization` — the same EIP-3009 shape real USDC uses on EVM
chains, adapted for Casper's account model (ed25519/secp256k1, 33-byte
tagged addresses). This package provides the client- and facilitator-side
logic:

- **`buildTransferAuthorization` / `createX402Payment`** — build and sign the
  EIP-712 digest for a given `CasperPaymentRequirements`, producing the
  payload a payer sends back as the `X-PAYMENT` header.
- **`verifyX402Signature`** — independently reconstruct the digest and check
  the signature, *and* confirm the declared `publicKey` actually hashes to
  the claimed `from` account — a valid signature alone doesn't prove control
  of the account unless that binding is checked too.
- **`encodePaymentHeader` / `decodePaymentHeader`** — wire format helpers for
  the base64 `X-PAYMENT` / `X-PAYMENT-RESPONSE` headers.
- Two signature schemes: `"raw"` (sign the 32-byte digest directly) and
  `"casperMessage"` (for wallets that only expose `signMessage(string)`,
  like the official Casper Wallet — confirmed against live signatures to
  sign `"Casper Message:\n" + hex(digest)` as ASCII bytes).

On-chain settlement — actually moving the tokens — happens via the
companion [`casper-usdc`](https://github.com/Aeztrest/casper-usdc) contract's
`transfer_with_authorization` entry point, which independently re-derives
the same digest server-side rather than trusting this library's verdict.

## Install

```sh
npm install x402-casper
```

## Usage

```ts
import {
  generateKeypair,
  createX402Payment,
  verifyX402Signature,
  encodePaymentHeader,
  decodePaymentHeader,
  type CasperPaymentRequirements,
} from "x402-casper";

// Server: describe what a paywalled resource costs.
const requirements: CasperPaymentRequirements = {
  scheme: "exact",
  network: "casper:casper-test",
  asset: "d12df5a1...", // CEP-18 package hash
  amount: "20000",      // atomic units
  payTo: "00" + "...",  // x402 address ("00" + account-hash)
  maxTimeoutSeconds: 60,
  extra: { name: "USD Coin (test)", version: "1" },
};

// Client: sign a payment for those requirements (no gas, no transaction).
const payer = await generateKeypair("ed25519");
const payload = await createX402Payment(payer, requirements);
const headerValue = encodePaymentHeader(payload, requirements);
// -> send as the X-PAYMENT header on the retried request

// Server: verify before doing the paywalled work.
const wire = decodePaymentHeader(headerValue);
const result = verifyX402Signature(wire, requirements);
if (result.isValid) {
  // ...settle on-chain via casper-usdc's transfer_with_authorization,
  // then serve the resource.
}
```

## Build & test

```sh
npm install
npm run build      # emits dist/
npm test           # vitest
```

## Origin

Extracted from [Baret](https://github.com/Aeztrest/CasperBaret), a Casper
wallet-level transaction firewall that uses this library for its x402
agentic-payment paywall demo. Built for a Casper Network hackathon
submission alongside two companion projects: [`casper-usdc`](https://github.com/Aeztrest/casper-usdc)
(the settlement contract) and [`casper-wallet-sdk`](https://github.com/Aeztrest/casper-wallet-sdk)
(a spending-limit smart-wallet vault).

## License

MIT
