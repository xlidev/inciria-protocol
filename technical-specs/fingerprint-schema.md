---
description: Fingerprint Data Format and Schema Specification
---

# Fingerprint Schema

## Overview

INCIRIA fingerprints consist of multiple algorithm outputs combined into a composite representation. This document specifies the exact format for interoperability.

## Schema Version

Current schema version: **1.0.0**

All fingerprints include version information to ensure backward compatibility as the schema evolves.

## Composite Fingerprint Structure

```typescript
interface CompositeFingerprint {
  // Schema metadata
  schema_version: "1.0.0";
  generated_at: number;  // Unix timestamp (ms)
  
  // Algorithm outputs
  algorithms: {
    chromaprint: ChromaprintFingerprint;
    peaknetfp: NeuralFingerprint;
    grafprint: NeuralFingerprint;
  };
  
  // Fused representation
  composite: {
    embedding: Float32Array;  // 128 dimensions
    hash: string;             // Keccak256 hash
  };
  
  // Audio metadata
  audio_info: AudioInfo;
  
  // Cryptographic proofs
  hashes: ContentHashes;
}
```

## Algorithm-Specific Formats

### Chromaprint

```typescript
interface ChromaprintFingerprint {
  version: "1.5.1";
  algorithm: 2;  // Chromaprint algorithm version
  
  // Raw fingerprint data
  data: {
    subfingerprints: Uint32Array;  // Variable length
    duration: number;              // Fingerprint duration in seconds
  };
  
  // Compact representation
  encoded: string;  // Base64-encoded compressed fingerprint
  
  // Hash for exact matching
  hash: string;     // SHA256 of subfingerprints
}
```

**Subfingerprint Format:**

```
Each 32-bit subfingerprint encodes:

Bits 0-7:   Chroma bin 0-3 comparison results
Bits 8-15:  Chroma bin 4-7 comparison results
Bits 16-23: Chroma bin 8-11 comparison results
Bits 24-31: Filter response encoding

Rate: ~8.1 subfingerprints per second of audio
```

### PeakNetFP

```typescript
interface NeuralFingerprint {
  version: "2.0.0";
  model_id: "peaknetfp_v2_robust";
  
  // Embedding vector
  embedding: {
    data: Float32Array;  // 128 dimensions
    normalized: true;    // L2 normalized
  };
  
  // Hash for indexing
  hash: string;  // SHA256 of embedding bytes
  
  // Model metadata
  model_info: {
    architecture: "pointnet++";
    training_dataset: "FMA-Large+Internal";
    checkpoint: "20250101";
  };
}
```

### GraFPrint

```typescript
interface NeuralFingerprint {
  version: "1.0.0";
  model_id: "grafprint_gnn_v1";
  
  // Embedding vector
  embedding: {
    data: Float32Array;  // 256 dimensions
    normalized: true;    // L2 normalized
  };
  
  // Hash for indexing
  hash: string;  // SHA256 of embedding bytes
  
  // Model metadata
  model_info: {
    architecture: "graphsage";
    layers: 3;
    aggregator: "mean";
  };
}
```

## Audio Information

```typescript
interface AudioInfo {
  // Duration and timing
  duration_ms: number;
  sample_rate: number;
  
  // Format details
  channels: number;
  bit_depth: number;
  codec: string;
  
  // Analysis metadata
  loudness_lufs: number;
  peak_dbfs: number;
  dynamic_range_db: number;
  
  // Fingerprint coverage
  fingerprint_start_ms: number;
  fingerprint_end_ms: number;
}
```

## Content Hashes

```typescript
interface ContentHashes {
  // Primary content hash (storage key)
  sha256: string;  // hex(SHA256(composite_embedding_bytes))
  
  // EVM-compatible hash (on-chain)
  keccak256: string;  // hex(Keccak256(composite_embedding_bytes))
  
  // Fast integrity check
  blake3: string;  // hex(BLAKE3(composite_embedding_bytes))
  
  // Combined content hash for registration
  content_hash: string;  // Keccak256(sha256 || metadata_hash)
}
```

## Binary Serialization Format

For efficient storage and transmission, fingerprints use a compact binary format:

```
INCIRIA FINGERPRINT BINARY FORMAT v1.0

Offset  Size    Field
------  ----    -----
0       4       Magic number: 0x494E4352 ("INCR")
4       2       Schema version major
6       2       Schema version minor
8       8       Generated timestamp (ms)
16      4       Flags
20      4       Total length

-- CHROMAPRINT SECTION --
24      4       Chromaprint length
28      N       Chromaprint data (variable)

-- PEAKNETFP SECTION --
24+N    4       PeakNetFP length (512 = 128 * 4 bytes)
28+N    512     PeakNetFP embedding (128 float32)

-- GRAFPRINT SECTION --
540+N   4       GraFPrint length (1024 = 256 * 4 bytes)
544+N   1024    GraFPrint embedding (256 float32)

-- COMPOSITE SECTION --
1568+N  4       Composite length (512 = 128 * 4 bytes)
1572+N  512     Composite embedding (128 float32)

-- AUDIO INFO SECTION --
2084+N  4       Audio info length
2088+N  M       Audio info (JSON, gzip compressed)

-- HASHES SECTION --
2088+N+M 32     SHA256 hash
2120+N+M 32     Keccak256 hash
2152+N+M 32     BLAKE3 hash

-- CHECKSUM --
2184+N+M 32     BLAKE3 of all previous bytes
```

## JSON Serialization

For API responses and debugging, fingerprints serialize to JSON:

```json
{
  "schema_version": "1.0.0",
  "generated_at": 1705320000000,
  "algorithms": {
    "chromaprint": {
      "version": "1.5.1",
      "algorithm": 2,
      "encoded": "AQAA...",
      "hash": "a7f5c8d2e9b1..."
    },
    "peaknetfp": {
      "version": "2.0.0",
      "model_id": "peaknetfp_v2_robust",
      "embedding": "base64_encoded_float32_array",
      "hash": "3b8e1f04c7a2..."
    },
    "grafprint": {
      "version": "1.0.0",
      "model_id": "grafprint_gnn_v1",
      "embedding": "base64_encoded_float32_array",
      "hash": "9d2e4c6af8b3..."
    }
  },
  "composite": {
    "embedding": "base64_encoded_float32_array",
    "hash": "0x8b3c9a2e7f1d4a6b9c0e3f2a5d8b7c4e1f0a9b8c7d6e5f4a3b2c1d0e9f8a7b6c"
  },
  "audio_info": {
    "duration_ms": 234000,
    "sample_rate": 44100,
    "channels": 2,
    "bit_depth": 16,
    "codec": "flac",
    "loudness_lufs": -14.2,
    "peak_dbfs": -0.3,
    "dynamic_range_db": 8.5
  },
  "hashes": {
    "sha256": "a7f5c8d2e9b1f3a4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3d4e5f6a7b8",
    "keccak256": "0x8b3c9a2e7f1d4a6b9c0e3f2a5d8b7c4e1f0a9b8c7d6e5f4a3b2c1d0e9f8a7b6c",
    "blake3": "9d2e4c6a8f0b2d4e6a8c0e2f4a6b8d0e2f4a6b8c0d2e4f6a8b0c2d4e6f8a0b2c"
  }
}
```

## Embedding Normalization

All neural embeddings are L2 normalized:

```python
def normalize_embedding(embedding: np.ndarray) -> np.ndarray:
    """L2 normalize embedding vector."""
    norm = np.linalg.norm(embedding)
    if norm == 0:
        return embedding
    return embedding / norm
```

This ensures:
- Cosine similarity = dot product
- All embeddings have unit length
- Consistent distance metrics

## Version Compatibility

| Schema Version | Supported Algorithms | Status |
|----------------|---------------------|--------|
| 1.0.0 | Chromaprint 1.5, PeakNetFP 2.0, GraFPrint 1.0 | Current |
| 0.9.0 | Chromaprint 1.5, PeakNetFP 1.0 | Deprecated |

{% hint style="info" %}
**Forward Compatibility**: Older clients can read fingerprints from newer schemas by ignoring unknown fields. New algorithms are added as optional fields.
{% endhint %}
