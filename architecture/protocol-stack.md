---
description: Detailed Protocol Layer Specifications
---

# Protocol Stack

## Layer Overview

```
┌─────────────────────────────────────────────────────────────┐
│ Layer 5: APPLICATION                                        │
│ ├── User Interfaces (Web, Mobile, CLI)                      │
│ ├── Third-Party Integrations                                │
│ └── Developer SDKs                                          │
├─────────────────────────────────────────────────────────────┤
│ Layer 4: PROTOCOL                                           │
│ ├── Copyright Registration Protocol (CRP)                   │
│ ├── Verification Query Protocol (VQP)                       │
│ └── Dispute Resolution Protocol (DRP)                       │
├─────────────────────────────────────────────────────────────┤
│ Layer 3: CONSENSUS                                          │
│ ├── L2 State Management (Arbitrum)                          │
│ ├── L1 Anchoring (Ethereum)                                 │
│ └── Cross-Chain Proofs (OpenTimestamps)                     │
├─────────────────────────────────────────────────────────────┤
│ Layer 2: STORAGE                                            │
│ ├── Permanent Storage (Arweave)                             │
│ ├── Content Addressing (IPFS)                               │
│ └── Index Database (PostgreSQL)                             │
├─────────────────────────────────────────────────────────────┤
│ Layer 1: DATA                                               │
│ ├── Audio Fingerprinting                                    │
│ ├── Metadata Encoding                                       │
│ └── Cryptographic Hashing                                   │
└─────────────────────────────────────────────────────────────┘
```

***

## Layer 1: Data Layer

### Fingerprint Pipeline

```typescript
interface FingerprintPipeline {
  // Stage 1: Audio Preprocessing
  preprocess: {
    inputFormats: ['wav', 'flac', 'mp3', 'aac', 'ogg', 'opus'],
    targetFormat: 'pcm_s16le',
    sampleRate: 44100,
    channels: 1,  // Mono downmix
    normalization: 'EBU_R128',
    targetLoudness: -23  // LUFS
  },
  
  // Stage 2: Feature Extraction
  algorithms: {
    chromaprint: {
      version: '1.5.1',
      algorithm: 2,
      outputLength: 120,  // seconds
      overlap: 0.5
    },
    peaknetfp: {
      model: 'peaknetfp_v2_robust',
      windowSize: 2048,
      hopSize: 512,
      embeddingDim: 128
    },
    grafprint: {
      model: 'grafprint_gnn_v1',
      graphConstruction: 'knn',
      k: 10,
      outputDim: 256
    }
  },
  
  // Stage 3: Composite Fingerprint
  fusion: {
    method: 'concatenation',
    totalDimension: 504,  // 120 + 128 + 256
    compressionRatio: 0.25,
    finalDimension: 128
  }
}
```

### Hash Generation

| Algorithm  | Purpose                  | Output Size |
| ---------- | ------------------------ | ----------- |
| SHA-256    | Content hash for storage | 32 bytes    |
| Keccak-256 | EVM-compatible hash      | 32 bytes    |
| BLAKE3     | Fast integrity check     | 32 bytes    |

```typescript
interface ContentHash {
  sha256: string;      // hex(SHA256(fingerprint_bytes))
  keccak256: string;   // hex(Keccak256(fingerprint_bytes))
  blake3: string;      // hex(BLAKE3(fingerprint_bytes))
  
  // Composite hash for on-chain storage
  compositeHash: string;  // Keccak256(sha256 || metadata_hash)
}
```

***

## Layer 2: Storage Layer

### Arweave Data Structure

```json
{
  "format": "inciria-v1",
  "timestamp": 1706745600,
  "content": {
    "fingerprint": {
      "chromaprint": "base64_encoded_data",
      "peaknetfp": "base64_encoded_data",
      "grafprint": "base64_encoded_data",
      "composite": "base64_encoded_data"
    },
    "hashes": {
      "sha256": "a7f5c8d9...",
      "keccak256": "0x8b3c7e2f...",
      "blake3": "9d2e4f6a..."
    },
    "metadata": {
      "duration_ms": 234000,
      "sample_rate": 44100,
      "channels": 2,
      "format": "FLAC",
      "loudness_lufs": -14.2
    }
  },
  "registration": {
    "owner": "0x742d35Cc6634C0532925a3b844Bc9e7595f...",
    "chain_id": 42161,
    "tx_hash": "0xabc123..."
  }
}
```

### Arweave Tags

```typescript
const arweaveTags = [
  { name: 'App-Name', value: 'INCIRIA' },
  { name: 'App-Version', value: '1.0.0' },
  { name: 'Content-Type', value: 'application/json' },
  { name: 'Protocol', value: 'inciria-copyright-v1' },
  { name: 'Fingerprint-Hash', value: 'sha256:a7f5...' },
  { name: 'Owner-Address', value: '0x742d35...' },
  { name: 'Unix-Time', value: '1706745600' },
  { name: 'ISRC', value: 'USRC17607839' },      // Optional
  { name: 'ISWC', value: 'T-010.123.456-7' }    // Optional
];
```

***

## Layer 3: Consensus Layer

### State Machine

```solidity
enum CopyrightState {
    PENDING,      // 0: Awaiting confirmation
    ACTIVE,       // 1: Registered and valid
    DISPUTED,     // 2: Under dispute review
    TRANSFERRED,  // 3: Ownership transferred
    REVOKED       // 4: Copyright revoked
}

// Allowed state transitions
PENDING     → ACTIVE, REVOKED
ACTIVE      → DISPUTED, TRANSFERRED
DISPUTED    → ACTIVE, REVOKED
TRANSFERRED → DISPUTED
REVOKED     → (terminal)
```

### Merkle Tree Anchoring

```
Weekly Merkle Root Anchoring:

                    Root Hash
                   /          \
              Hash AB          Hash CD
             /      \         /      \
         Hash A   Hash B   Hash C   Hash D
           |        |        |        |
        Batch 1  Batch 2  Batch 3  Batch 4
        (10K)    (10K)    (10K)    (10K)
        
Total: ~40,000 registrations per L1 anchor
L1 Gas: ~50,000 gas (~$2-5)
Per-registration: ~$0.00005-0.000125
```

***

## Layer 4: Protocol Layer

### Copyright Registration Protocol (CRP)

```
Message Format:

┌────────────────────────────────────────────────────┐
│ Header (32 bytes)                                  │
│ ├── Version (2 bytes): 0x0001                      │
│ ├── Message Type (2 bytes): 0x0001 (REGISTER)      │
│ ├── Timestamp (8 bytes): Unix epoch                │
│ ├── Nonce (8 bytes): Random                        │
│ └── Reserved (12 bytes)                            │
├────────────────────────────────────────────────────┤
│ Body (Variable)                                    │
│ ├── Fingerprint Hash (32 bytes)                    │
│ ├── Metadata Hash (32 bytes)                       │
│ ├── Owner Address (20 bytes)                       │
│ ├── Arweave TxID (43 bytes)                        │
│ └── Additional Data (variable)                     │
├────────────────────────────────────────────────────┤
│ Signature (65 bytes)                               │
│ └── ECDSA secp256k1 signature                      │
└────────────────────────────────────────────────────┘
```

### Verification Query Protocol (VQP)

```typescript
interface VerificationRequest {
  query_type: 'FINGERPRINT' | 'HASH' | 'ISRC' | 'OWNER';
  query_data: string | Uint8Array;
  options: {
    similarity_threshold: number;  // 0.0 - 1.0
    max_results: number;           // 1 - 100
    include_metadata: boolean;
    include_proof: boolean;
  }
}

interface VerificationResponse {
  status: 'FOUND' | 'NOT_FOUND' | 'MULTIPLE_MATCHES';
  results: Array<{
    copyright_id: string;
    similarity_score: number;
    registration_timestamp: number;
    owner_address: string;
    arweave_txid: string;
    ethereum_tx: string;
    bitcoin_attestation?: string;
  }>;
  proof: MerkleProof;
}
```

***

## Layer 5: Application Layer

### SDK Architecture

```typescript
// @inciria/sdk structure
@inciria/sdk
├── core/
│   ├── client.ts         // HTTP client
│   ├── signer.ts         // Transaction signing
│   └── types.ts          // Type definitions
├── fingerprint/
│   ├── generate.ts       // Local fingerprint
│   └── compare.ts        // Local similarity
├── storage/
│   ├── arweave.ts        // Arweave upload/fetch
│   └── ipfs.ts           // IPFS pinning
├── contracts/
│   ├── registry.ts       // Copyright registry
│   ├── royalty.ts        // Royalty distribution
│   └── dispute.ts        // Dispute management
└── utils/
    ├── encoding.ts       // Data encoding
    └── validation.ts     // Input validation
```

### API Rate Limits

| Tier         | Requests/min | Registrations/day | Monthly Cost |
| ------------ | ------------ | ----------------- | ------------ |
| Free         | 60           | 10                | $0           |
| Developer    | 300          | 100               | $49          |
| Professional | 1,000        | 1,000             | $299         |
| Enterprise   | 10,000       | Unlimited         | Custom       |

{% hint style="info" %}
**Versioning**: All protocol messages include version field. Breaking changes increment major version. Backward compatibility maintained for 2 major versions.
{% endhint %}
