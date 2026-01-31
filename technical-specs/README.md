---
description: Technical Specifications and Standards
---

# Technical Overview

## System Requirements

### Fingerprint Processing

| Parameter | Specification |
|-----------|---------------|
| Input Formats | WAV, FLAC, MP3, AAC, OGG, OPUS |
| Sample Rate | Any (resampled to 44.1kHz) |
| Bit Depth | 16-bit, 24-bit, 32-bit float |
| Channels | Mono, Stereo (downmixed to mono) |
| Duration | 10 seconds - 60 minutes |
| Max File Size | 500 MB |

### Performance Specifications

| Metric | Target | Achieved |
|--------|--------|----------|
| Fingerprint Generation | < 500ms | 180ms (P50) |
| Verification Query | < 3s | 1.2s (P50) |
| Registration End-to-End | < 30s | 12s (P50) |
| API Availability | 99.95% | 99.97% |
| Database Query (10M records) | < 100ms | 35ms (P50) |

***

## Data Specifications

### Fingerprint Vector

```typescript
interface FingerprintVector {
  // Chromaprint component
  chromaprint: {
    version: string;           // "1.5.1"
    algorithm: number;         // 2
    data: Uint32Array;         // Variable length (avg ~120 elements)
    hash: string;              // SHA-256 of data
  };
  
  // PeakNetFP component
  peaknetfp: {
    version: string;           // "2.0.0"
    embedding: Float32Array;   // 128 dimensions
    hash: string;              // SHA-256 of embedding
  };
  
  // GraFPrint component
  grafprint: {
    version: string;           // "1.0.0"
    embedding: Float32Array;   // 256 dimensions
    hash: string;              // SHA-256 of embedding
  };
  
  // Composite
  composite: {
    version: string;           // "1.0.0"
    embedding: Float32Array;   // 128 dimensions (PCA compressed)
    hash: string;              // Keccak-256 for on-chain
  };
}
```

### Storage Sizes

| Component | Typical Size | Compressed |
|-----------|--------------|------------|
| Chromaprint | 480 bytes | 120 bytes |
| PeakNetFP | 512 bytes | 256 bytes |
| GraFPrint | 1024 bytes | 512 bytes |
| Composite | 512 bytes | 256 bytes |
| Metadata | 500-2000 bytes | 200-800 bytes |
| **Total per track** | **3-5 KB** | **1-2 KB** |

***

## Hash Specifications

### Content Addressing

```
HASH COMPUTATION PIPELINE:

Raw Audio
    │
    ▼
┌─────────────────────────────────────┐
│ Preprocessing                       │
│ • Resample to 44.1kHz               │
│ • Convert to mono                   │
│ • Normalize amplitude               │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ Fingerprint Generation              │
│ • Run all algorithms                │
│ • Concatenate embeddings            │
│ • Apply PCA compression             │
└─────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────┐
│ Hash Generation                     │
│                                     │
│ fingerprint_bytes = serialize(fp)   │
│                                     │
│ sha256_hash = SHA256(fp_bytes)      │
│ keccak_hash = Keccak256(fp_bytes)   │
│ blake3_hash = BLAKE3(fp_bytes)      │
│                                     │
│ content_hash = Keccak256(           │
│   sha256_hash ||                    │
│   metadata_hash                     │
│ )                                   │
└─────────────────────────────────────┘
```

### Hash Examples

```
Input: "song.mp3" (3:45, 320kbps)

Fingerprint Hashes:
├── Chromaprint:  sha256:a7f5c8d2...e9b1
├── PeakNetFP:    sha256:3b8e1f04...c7a2  
├── GraFPrint:    sha256:9d2e4c6a...f8b3
└── Composite:    keccak256:0x8b3c9a2e...1d4f

Content Hash (On-chain):
└── 0x8b3c9a2e7f1d4a6b9c0e3f2a5d8b7c4e1f0a9b8c7d6e5f4a3b2c1d0e9f8a7b6c

Arweave Address:
└── aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789ABC
```

***

## Protocol Constants

### Network Configuration

```typescript
const NETWORK_CONFIG = {
  // Arbitrum One (Primary L2)
  arbitrum: {
    chainId: 42161,
    rpcUrls: [
      'https://arb1.arbitrum.io/rpc',
      'https://arbitrum-mainnet.infura.io/v3/{key}'
    ],
    contracts: {
      copyrightRegistry: '0x...',
      royaltyDistributor: '0x...',
      disputeResolution: '0x...'
    },
    blockTime: 250,  // ms
    confirmations: 1
  },
  
  // Ethereum Mainnet (L1 Anchor)
  ethereum: {
    chainId: 1,
    rpcUrls: [
      'https://eth.llamarpc.com',
      'https://mainnet.infura.io/v3/{key}'
    ],
    contracts: {
      stateAnchor: '0x...'
    },
    blockTime: 12000,  // ms
    confirmations: 12
  },
  
  // Arweave
  arweave: {
    gateways: [
      'https://arweave.net',
      'https://ar-io.net'
    ],
    bundler: 'https://turbo.ardrive.io'
  }
};
```

### Protocol Parameters

```typescript
const PROTOCOL_PARAMS = {
  // Fingerprinting
  fingerprint: {
    minDuration: 10,           // seconds
    maxDuration: 3600,         // seconds (1 hour)
    sampleRate: 44100,         // Hz
    hopSize: 512,              // samples
    windowSize: 2048           // samples
  },
  
  // Similarity thresholds
  similarity: {
    exactMatch: 0.95,
    nearDuplicate: 0.85,
    similar: 0.70,
    cover: 0.60
  },
  
  // On-chain
  blockchain: {
    registrationFee: '0.001',  // ETH
    batchMaxSize: 100,
    merkleTreeDepth: 20,
    anchorInterval: 604800     // 1 week in seconds
  },
  
  // Dispute
  dispute: {
    stakingAmount: '0.1',      // ETH
    responsePeriod: 1209600,   // 14 days in seconds
    evidencePeriod: 2592000,   // 30 days in seconds
    rulingPeriod: 604800       // 7 days in seconds
  }
};
```

***

## Encoding Specifications

### Base64 URL-Safe Encoding

```typescript
// Arweave transaction IDs use URL-safe Base64
function encodeBase64Url(data: Uint8Array): string {
  return Buffer.from(data)
    .toString('base64')
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=/g, '');
}

function decodeBase64Url(str: string): Uint8Array {
  const base64 = str
    .replace(/-/g, '+')
    .replace(/_/g, '/');
  return Buffer.from(base64, 'base64');
}
```

### Fingerprint Serialization

```typescript
// Binary serialization format
interface SerializedFingerprint {
  // Header (16 bytes)
  magic: 0x494E4352;           // "INCR"
  version: uint16;             // Protocol version
  flags: uint16;               // Feature flags
  timestamp: uint64;           // Unix timestamp
  
  // Lengths (8 bytes)
  chromaprintLen: uint16;
  peaknetfpLen: uint16;
  grafprintLen: uint16;
  metadataLen: uint16;
  
  // Data (variable)
  chromaprint: bytes;
  peaknetfp: bytes;
  grafprint: bytes;
  metadata: bytes;
  
  // Footer (32 bytes)
  checksum: bytes32;           // BLAKE3 of all above
}
```

***

## Versioning

### Semantic Versioning

```
MAJOR.MINOR.PATCH

MAJOR: Breaking changes to protocol or API
MINOR: New features, backward compatible
PATCH: Bug fixes, backward compatible

Examples:
1.0.0 - Initial release
1.1.0 - Added cover detection
1.1.1 - Fixed similarity threshold bug
2.0.0 - New fingerprint format (breaking)
```

### Protocol Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-01 | Initial protocol release |
| 1.1.0 | 2025-02 | Added GraFPrint algorithm |
| 1.2.0 | 2025-03 | Batch registration support |

### Backward Compatibility

```typescript
// Version negotiation in API
const supportedVersions = ['1.0', '1.1', '1.2'];

// Request header
'Accept-Version: 1.2'

// Response header
'Content-Version: 1.2'

// Fingerprints include version for future compatibility
{
  "protocol_version": "1.2.0",
  "fingerprint_version": "1.0.0",
  "algorithms": {
    "chromaprint": "1.5.1",
    "peaknetfp": "2.0.0",
    "grafprint": "1.0.0"
  }
}
```

***

## Error Codes Reference

### API Error Codes

| Code | HTTP | Description |
|------|------|-------------|
| `E001` | 400 | Invalid request format |
| `E002` | 400 | Missing required field |
| `E003` | 400 | Invalid fingerprint hash |
| `E004` | 400 | Invalid audio format |
| `E005` | 400 | Audio too short |
| `E006` | 400 | Audio too long |
| `E010` | 401 | Invalid API key |
| `E011` | 401 | Expired token |
| `E012` | 403 | Insufficient permissions |
| `E020` | 404 | Copyright not found |
| `E021` | 404 | Fingerprint not found |
| `E030` | 409 | Fingerprint already registered |
| `E031` | 409 | Duplicate request |
| `E040` | 429 | Rate limit exceeded |
| `E050` | 500 | Internal server error |
| `E051` | 500 | Fingerprint generation failed |
| `E052` | 500 | Blockchain transaction failed |
| `E053` | 503 | Service temporarily unavailable |

### Smart Contract Error Codes

```solidity
// Custom errors (gas efficient)
error AlreadyRegistered(bytes32 fingerprintHash);
error NotOwner(uint256 tokenId, address caller);
error InvalidState(uint256 tokenId, CopyrightState current, CopyrightState required);
error InsufficientFee(uint256 provided, uint256 required);
error BatchTooLarge(uint256 size, uint256 maxSize);
error InvalidRoyaltyShares(uint256 total);
error DisputeNotFound(uint256 disputeId);
error DisputeExpired(uint256 disputeId);
```

{% hint style="info" %}
**Specification Updates**: This document reflects protocol version 1.2.0. For the latest specifications, see the GitHub repository at github.com/inciria/protocol-specs.
{% endhint %}
