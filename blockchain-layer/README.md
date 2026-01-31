---
description: Multi-Chain Blockchain Architecture
---

# Blockchain Architecture

INCIRIA employs a multi-chain strategy optimizing for cost, speed, and legal validity.

## Chain Hierarchy

| Chain | Role | Cost | Finality |
|-------|------|------|----------|
| Arbitrum One | Primary registration | ~$0.02 | 15 seconds |
| Ethereum | Merkle root anchoring | ~$2-5/batch | 12 minutes |
| Bitcoin | OpenTimestamps | Free | ~1 hour |

## Smart Contract Deployment

All smart contracts are deployed on Arbitrum One with periodic state anchoring to Ethereum mainnet for maximum security and legal validity.

See [Smart Contracts](../smart-contracts/README.md) for contract specifications.
