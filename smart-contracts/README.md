---
description: Smart Contract Architecture and Specifications
---

# Smart Contracts

INCIRIA's smart contract suite handles copyright registration, royalty distribution, and dispute resolution.

## Deployed Contracts

| Contract | Network | Purpose |
|----------|---------|---------|
| CopyrightRegistry | Arbitrum | Registration & NFT minting |
| RoyaltyDistributor | Arbitrum | Royalty splits & claims |
| DisputeResolution | Arbitrum | Dispute handling |
| StateAnchor | Ethereum | Merkle root anchoring |

## Security

- Audited by Trail of Bits and Certik
- UUPS upgradeable with 48-hour timelock
- Multi-sig admin controls
