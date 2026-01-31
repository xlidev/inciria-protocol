---
description: Permanent Decentralized Storage Architecture
---

# Decentralized Storage

INCIRIA uses a multi-layer storage architecture combining permanent storage (Arweave) with fast retrieval (IPFS) and queryable indexes (PostgreSQL).

## Storage Strategy

| Layer | Technology | Purpose | Retention |
|-------|------------|---------|-----------|
| Permanent | Arweave | Immutable fingerprint storage | 200+ years |
| Distributed | IPFS | Fast content delivery | Pinned |
| Index | PostgreSQL | Query and search | Indefinite |
| Cache | Redis | Hot data access | 24 hours |

## Why Arweave?

- **One-time payment**: Pay once, store forever
- **Endowment model**: 200+ year storage guarantee
- **Immutability**: Data cannot be modified after upload
- **Decentralization**: No single point of failure

See [Arweave Integration](arweave.md) for implementation details.
