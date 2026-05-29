# lemma-sdk-ts — TypeScript SDK TODO

> @lemma/sdk — primary SDK for web and Node.js

## Core
- [ ] LemmaClient: RPC connection (HTTP + WebSocket)
- [ ] LemmaClient: getBalance, blockHeight, getBlock, getTransaction
- [ ] LemmaClient: sendTransaction, call (read-only)
- [ ] LemmaClient: getLogs (event query with filters)
- [ ] LemmaClient: getSafetyScore (Lemma-specific)
- [ ] LemmaClient: subscribe (newBlocks, newTransactions, logs)

## Wallet
- [ ] Wallet: generate keypair (Ed25519)
- [ ] Wallet: from private key / mnemonic
- [ ] Wallet: sign transaction
- [ ] Wallet: connect (browser wallet integration)

## Contract
- [ ] Contract: instantiate with address + ABI
- [ ] Contract: view calls (read-only)
- [ ] Contract: state-changing TX (with wallet)
- [ ] Contract: event subscription (on/off)
- [ ] Contract: queryEvents (historical, with filters)
- [ ] Contract: estimateGas

## Transaction
- [ ] TX builder: construct, sign, send
- [ ] TX: fee estimation (base fee + priority tip)
- [ ] TX: wait for finality
- [ ] TX: receipt parsing

## Account Abstraction
- [ ] Session keys helper
- [ ] Gas sponsorship helper
- [ ] Social recovery helper

## Publishing
- [ ] Package published to npm as @lemma/sdk
- [ ] TypeDoc API documentation generated
- [ ] Examples: connect, deploy-token, query-safety-score
