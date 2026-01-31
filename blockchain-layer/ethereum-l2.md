---
description: Ethereum L2 Architecture and Arbitrum Integration
---

# Ethereum L2 Design

## Why Layer 2?

Ethereum mainnet provides the highest security and decentralization, but transaction costs ($5-50+ per transaction) make it impractical for high-frequency operations like copyright registration.

### Cost Comparison

| Network | Registration Cost | Finality | TPS |
|---------|------------------|----------|-----|
| Ethereum L1 | $5-50 | 12 min | 15 |
| Arbitrum One | $0.01-0.05 | 15 sec | 4,000 |
| Polygon PoS | $0.001-0.01 | 2 sec | 7,000 |
| Base | $0.01-0.05 | 2 sec | 2,000 |

## Arbitrum Selection Rationale

| Factor | Arbitrum | Polygon | Optimism | Base |
|--------|----------|---------|----------|------|
| **Security** | Inherits ETH L1 | Separate validators | Inherits ETH L1 | Inherits ETH L1 |
| **Decentralization** | High | Medium | High | Medium |
| **TVL** | $15B+ | $1B+ | $7B+ | $7B+ |
| **EVM Compatibility** | Full | Full | Full | Full |
| **Ecosystem** | Mature | Mature | Growing | Growing |
| **Finality** | ~15 sec | ~2 sec | ~15 sec | ~2 sec |

**Decision**: Arbitrum One provides the best balance of security, decentralization, and cost for copyright registration.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        LAYER 2 ARCHITECTURE                          │
└─────────────────────────────────────────────────────────────────────┘

                         INCIRIA APPLICATION
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         ARBITRUM ONE (L2)                           │
│  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐       │
│  │ CopyrightRegistry│ │RoyaltyDistributor│ │DisputeResolution│       │
│  └─────────────────┘ └─────────────────┘ └─────────────────┘       │
│                                │                                    │
│                        State Updates                                │
│                                │                                    │
└────────────────────────────────┼────────────────────────────────────┘
                                │
                    Periodic Batch Submission
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      ETHEREUM MAINNET (L1)                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    StateAnchor Contract                      │   │
│  │  • Stores Merkle roots of L2 state                          │   │
│  │  • Enables L1-level verification                            │   │
│  │  • Provides legal timestamp evidence                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
                                │
                    OpenTimestamps Integration
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                           BITCOIN                                   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                 OpenTimestamps Aggregator                    │   │
│  │  • Free timestamping via aggregation                        │   │
│  │  • 15+ year blockchain history                              │   │
│  │  • Court-accepted timestamp evidence                        │   │
│  └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

## State Anchoring

### Merkle Tree Construction

```typescript
import { StandardMerkleTree } from '@openzeppelin/merkle-tree';

interface RegistrationLeaf {
  tokenId: bigint;
  fingerprintHash: string;
  owner: string;
  timestamp: number;
  arweaveTxId: string;
}

class StateAnchorService {
  private pendingRegistrations: RegistrationLeaf[] = [];
  private readonly BATCH_SIZE = 10000;
  private readonly ANCHOR_INTERVAL = 7 * 24 * 60 * 60; // 1 week
  
  async addRegistration(reg: RegistrationLeaf): Promise<void> {
    this.pendingRegistrations.push(reg);
    
    if (this.pendingRegistrations.length >= this.BATCH_SIZE) {
      await this.anchorBatch();
    }
  }
  
  async anchorBatch(): Promise<AnchorResult> {
    if (this.pendingRegistrations.length === 0) return null;
    
    // Build Merkle tree
    const leaves = this.pendingRegistrations.map(reg => [
      reg.tokenId.toString(),
      reg.fingerprintHash,
      reg.owner,
      reg.timestamp.toString(),
      reg.arweaveTxId
    ]);
    
    const tree = StandardMerkleTree.of(leaves, [
      'uint256',
      'bytes32',
      'address',
      'uint256',
      'bytes32'
    ]);
    
    const merkleRoot = tree.root;
    
    // Submit to L1
    const tx = await this.stateAnchorContract.anchorMerkleRoot(
      this.currentBatchId,
      merkleRoot,
      this.pendingRegistrations.length
    );
    
    // Store tree for proof generation
    await this.storeMerkleTree(this.currentBatchId, tree);
    
    // Create OpenTimestamps
    const otsProof = await this.createOTSProof(merkleRoot);
    
    // Clear pending
    const result = {
      batchId: this.currentBatchId,
      merkleRoot,
      registrationCount: this.pendingRegistrations.length,
      l1TxHash: tx.hash,
      otsProof
    };
    
    this.pendingRegistrations = [];
    this.currentBatchId++;
    
    return result;
  }
  
  async generateProof(tokenId: bigint): Promise<VerificationProof> {
    // Find which batch contains this registration
    const batchId = await this.findBatch(tokenId);
    const tree = await this.loadMerkleTree(batchId);
    
    // Find leaf index
    const leaf = this.findLeaf(tree, tokenId);
    const proof = tree.getProof(leaf);
    
    // Get L1 anchor info
    const anchor = await this.stateAnchorContract.getAnchor(batchId);
    
    return {
      l2: {
        tokenId,
        fingerprintHash: leaf[1],
        owner: leaf[2],
        timestamp: leaf[3],
        arweaveTxId: leaf[4]
      },
      merkle: {
        proof,
        root: tree.root,
        batchId
      },
      l1: {
        txHash: anchor.txHash,
        blockNumber: anchor.blockNumber,
        timestamp: anchor.timestamp
      },
      bitcoin: {
        otsProof: anchor.otsProof,
        blockHeight: await this.getOTSBlockHeight(anchor.otsProof)
      }
    };
  }
}
```

### L1 State Anchor Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/AccessControl.sol";

contract StateAnchor is AccessControl {
    bytes32 public constant ANCHOR_ROLE = keccak256("ANCHOR_ROLE");
    
    struct Anchor {
        bytes32 merkleRoot;
        uint256 registrationCount;
        uint256 timestamp;
        uint256 blockNumber;
    }
    
    // batchId => Anchor
    mapping(uint256 => Anchor) public anchors;
    
    // Latest batch ID
    uint256 public latestBatchId;
    
    event StateAnchored(
        uint256 indexed batchId,
        bytes32 indexed merkleRoot,
        uint256 registrationCount,
        uint256 timestamp
    );
    
    constructor(address admin) {
        _grantRole(DEFAULT_ADMIN_ROLE, admin);
        _grantRole(ANCHOR_ROLE, admin);
    }
    
    /// @notice Anchor a Merkle root from L2
    function anchorMerkleRoot(
        uint256 batchId,
        bytes32 merkleRoot,
        uint256 registrationCount
    ) external onlyRole(ANCHOR_ROLE) {
        require(batchId == latestBatchId + 1, "Invalid batch ID");
        require(merkleRoot != bytes32(0), "Invalid root");
        
        anchors[batchId] = Anchor({
            merkleRoot: merkleRoot,
            registrationCount: registrationCount,
            timestamp: block.timestamp,
            blockNumber: block.number
        });
        
        latestBatchId = batchId;
        
        emit StateAnchored(batchId, merkleRoot, registrationCount, block.timestamp);
    }
    
    /// @notice Verify a registration was included in an anchored batch
    function verifyInclusion(
        uint256 batchId,
        bytes32[] calldata proof,
        bytes32 leaf
    ) external view returns (bool) {
        bytes32 root = anchors[batchId].merkleRoot;
        require(root != bytes32(0), "Batch not found");
        
        return MerkleProof.verify(proof, root, leaf);
    }
    
    /// @notice Get anchor details
    function getAnchor(uint256 batchId) external view returns (Anchor memory) {
        return anchors[batchId];
    }
}
```

## Cost Optimization

### Batch Economics

| Registrations | L2 Cost | L1 Anchor Cost | Cost per Reg |
|---------------|---------|----------------|--------------|
| 1 | $0.02 | $5.00 | $5.02 |
| 100 | $0.50 | $5.00 | $0.055 |
| 1,000 | $5.00 | $5.00 | $0.01 |
| 10,000 | $50.00 | $5.00 | $0.0055 |
| 100,000 | $500.00 | $5.00 | $0.00505 |

### Optimizations Applied

1. **Batch L1 Anchoring**: Weekly batch of all registrations
2. **Merkle Trees**: Single 32-byte root for unlimited registrations
3. **Event-based Storage**: Emit events instead of storage writes
4. **Calldata Optimization**: Pack multiple registrations in single call

## Transaction Flow

```typescript
// User initiates registration
async function registerCopyright(audio: Buffer, metadata: Metadata) {
  // 1. Generate fingerprint (off-chain)
  const fingerprint = await generateFingerprint(audio);
  
  // 2. Upload to Arweave (off-chain)
  const arweaveTxId = await uploadToArweave(fingerprint, metadata);
  
  // 3. Submit to L2 (Arbitrum)
  const l2Tx = await copyrightRegistry.register(
    fingerprint.hash,
    arweaveTxId,
    metadata.hash,
    { value: registrationFee }
  );
  
  // 4. Wait for L2 confirmation (~15 seconds)
  await l2Tx.wait();
  
  // 5. L1 anchoring happens automatically in background
  // (weekly batch by INCIRIA infrastructure)
  
  // 6. Bitcoin timestamp added to batch proof
  // (via OpenTimestamps, ~1 hour for confirmation)
  
  return {
    tokenId: l2Tx.events.tokenId,
    l2TxHash: l2Tx.hash,
    arweaveTxId,
    // L1 proof available after next anchor batch
  };
}
```

## RPC Configuration

```typescript
const config = {
  arbitrum: {
    chainId: 42161,
    rpcUrls: [
      'https://arb1.arbitrum.io/rpc',
      'https://arbitrum-mainnet.infura.io/v3/${INFURA_KEY}',
      'https://arbitrum.llamarpc.com'
    ],
    blockExplorer: 'https://arbiscan.io'
  },
  ethereum: {
    chainId: 1,
    rpcUrls: [
      'https://eth.llamarpc.com',
      'https://mainnet.infura.io/v3/${INFURA_KEY}',
      'https://rpc.ankr.com/eth'
    ],
    blockExplorer: 'https://etherscan.io'
  }
};
```

{% hint style="success" %}
**User Experience**: Users experience fast, cheap transactions on L2 while inheriting Ethereum's security through periodic anchoring.
{% endhint %}
