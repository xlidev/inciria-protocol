---
description: Complete REST API Endpoint Reference
---

# REST Endpoints

## Copyright Registration

### Register Single Copyright

{% swagger method="post" path="/copyright/register" baseUrl="https://api.inciria.org/v1" summary="Register a new copyright" %}
{% swagger-description %}
Registers a new copyright by generating fingerprints, storing to Arweave, and minting an on-chain token.
{% endswagger-description %}

{% swagger-parameter in="header" name="X-API-Key" type="string" required="true" %}
API key for authentication
{% endswagger-parameter %}

{% swagger-parameter in="header" name="Content-Type" type="string" required="true" %}
multipart/form-data
{% endswagger-parameter %}

{% swagger-parameter in="body" name="audio" type="file" required="true" %}
Audio file (WAV, FLAC, MP3, AAC, OGG, OPUS). Max 100MB.
{% endswagger-parameter %}

{% swagger-parameter in="body" name="metadata" type="object" required="false" %}
Extended metadata (JSON)
{% endswagger-parameter %}

{% swagger-response status="201: Created" description="Copyright registered successfully" %}
```json
{
  "success": true,
  "data": {
    "copyright_id": "cr_abc123",
    "token_id": "12345",
    "fingerprint_hash": "0x8b3c9a2e...",
    "arweave_tx_id": "aBcDeFgHiJk...",
    "ethereum_tx": "0xdef456...",
    "owner": "0x742d35Cc6634C0532925a3b844Bc9e7595f...",
    "registration_timestamp": 1705320000,
    "state": "ACTIVE"
  },
  "meta": {
    "request_id": "req_xyz789",
    "processing_time_ms": 2450
  }
}
```
{% endswagger-response %}

{% swagger-response status="409: Conflict" description="Fingerprint already registered" %}
```json
{
  "success": false,
  "error": {
    "code": "DUPLICATE_ERROR",
    "message": "This audio fingerprint is already registered",
    "details": {
      "existing_copyright_id": "cr_existing123",
      "existing_token_id": "5678",
      "registered_at": "2024-06-15T10:30:00Z",
      "owner": "0x123..."
    }
  }
}
```
{% endswagger-response %}
{% endswagger %}

#### Request Example

```bash
curl -X POST "https://api.inciria.org/v1/copyright/register" \
  -H "X-API-Key: ink_live_xxx" \
  -H "Content-Type: multipart/form-data" \
  -F "audio=@my_song.mp3" \
  -F 'metadata={
    "title": "My Original Song",
    "artist": "Artist Name",
    "album": "Album Title",
    "isrc": "USRC17607839",
    "iswc": "T-010.123.456-7",
    "release_date": "2025-01-15",
    "genre": "Electronic",
    "bpm": 128,
    "key": "Am",
    "writers": ["Writer 1", "Writer 2"],
    "publishers": ["Publisher Inc."]
  }'
```

---

### Batch Register Copyrights

{% swagger method="post" path="/copyright/register/batch" baseUrl="https://api.inciria.org/v1" summary="Register multiple copyrights in batch" %}
{% swagger-description %}
Registers multiple copyrights in a single transaction for cost efficiency.
{% endswagger-description %}

{% swagger-parameter in="body" name="items" type="array" required="true" %}
Array of registration items (max 100)
{% endswagger-parameter %}

{% swagger-response status="201: Created" description="Batch registration successful" %}
```json
{
  "success": true,
  "data": {
    "batch_id": "batch_xyz789",
    "total_items": 10,
    "successful": 10,
    "failed": 0,
    "results": [
      {
        "index": 0,
        "status": "success",
        "copyright_id": "cr_001",
        "token_id": "12345"
      },
      {
        "index": 1,
        "status": "success",
        "copyright_id": "cr_002",
        "token_id": "12346"
      }
    ],
    "ethereum_tx": "0xabc..."
  }
}
```
{% endswagger-response %}
{% endswagger %}

---

### Get Copyright Details

{% swagger method="get" path="/copyright/{id}" baseUrl="https://api.inciria.org/v1" summary="Get copyright details by ID" %}
{% swagger-description %}
Retrieves complete copyright information including registration details and proofs.
{% endswagger-description %}

{% swagger-parameter in="path" name="id" type="string" required="true" %}
Copyright ID or Token ID
{% endswagger-parameter %}

{% swagger-parameter in="query" name="include_proof" type="boolean" required="false" %}
Include verification proof (default: false)
{% endswagger-parameter %}

{% swagger-response status="200: OK" description="Copyright details" %}
```json
{
  "success": true,
  "data": {
    "copyright_id": "cr_abc123",
    "token_id": "12345",
    "fingerprint_hash": "0x8b3c9a2e...",
    "owner": "0x742d35Cc6634C0532925a3b844Bc9e7595f...",
    "state": "ACTIVE",
    "registration": {
      "timestamp": 1705320000,
      "block_number": 178234567,
      "ethereum_tx": "0xdef456...",
      "arweave_tx_id": "aBcDeFgHiJk..."
    },
    "metadata": {
      "title": "My Original Song",
      "artist": "Artist Name",
      "isrc": "USRC17607839",
      "duration_ms": 234000
    },
    "proof": {
      "merkle_proof": ["0x...", "0x..."],
      "l1_anchor": {
        "batch_id": 42,
        "merkle_root": "0x...",
        "ethereum_block": 19234567
      },
      "bitcoin_attestation": {
        "block_height": 876543,
        "ots_proof": "base64..."
      }
    }
  }
}
```
{% endswagger-response %}
{% endswagger %}

---

## Verification

### Verify Audio File

{% swagger method="post" path="/verify/audio" baseUrl="https://api.inciria.org/v1" summary="Verify an audio file against the registry" %}
{% swagger-description %}
Generates fingerprint from audio and searches for matches in the registry.
{% endswagger-description %}

{% swagger-parameter in="body" name="audio" type="file" required="true" %}
Audio file to verify
{% endswagger-parameter %}

{% swagger-parameter in="body" name="threshold" type="number" required="false" %}
Similarity threshold (0.0-1.0, default: 0.85)
{% endswagger-parameter %}

{% swagger-parameter in="body" name="max_results" type="integer" required="false" %}
Maximum matches to return (default: 10, max: 100)
{% endswagger-parameter %}

{% swagger-parameter in="body" name="include_covers" type="boolean" required="false" %}
Include cover song detection (default: false)
{% endswagger-parameter %}

{% swagger-response status="200: OK" description="Verification results" %}
```json
{
  "success": true,
  "data": {
    "query_fingerprint_hash": "0x123...",
    "matches": [
      {
        "copyright_id": "cr_abc123",
        "token_id": "12345",
        "similarity_score": 0.97,
        "match_type": "EXACT",
        "owner": "0x742d35...",
        "metadata": {
          "title": "Original Song",
          "artist": "Artist Name"
        },
        "segments": [
          {
            "query_start_ms": 0,
            "query_end_ms": 234000,
            "match_start_ms": 0,
            "match_end_ms": 234000
          }
        ]
      }
    ],
    "analysis": {
      "processing_time_ms": 1250,
      "algorithms_used": ["chromaprint", "peaknetfp", "grafprint"],
      "query_duration_ms": 234000
    }
  }
}
```
{% endswagger-response %}
{% endswagger %}

#### Match Types

| Type | Description | Typical Score |
|------|-------------|---------------|
| `EXACT` | Identical or near-identical recording | > 0.95 |
| `TRANSCODED` | Same recording, different codec | 0.90 - 0.95 |
| `MODIFIED` | Time-stretched or pitch-shifted | 0.80 - 0.90 |
| `SAMPLE` | Query contains sample from match | 0.70 - 0.85 |
| `COVER` | Same composition, different recording | 0.60 - 0.80 |

---

### Verify Fingerprint Hash

{% swagger method="post" path="/verify/fingerprint" baseUrl="https://api.inciria.org/v1" summary="Verify by fingerprint hash" %}
{% swagger-description %}
Direct lookup by fingerprint hash for pre-computed fingerprints.
{% endswagger-description %}

{% swagger-parameter in="body" name="fingerprint_hash" type="string" required="true" %}
Keccak256 hash of fingerprint (0x prefixed)
{% endswagger-parameter %}

{% swagger-response status="200: OK" description="Verification result" %}
```json
{
  "success": true,
  "data": {
    "exists": true,
    "copyright_id": "cr_abc123",
    "token_id": "12345",
    "owner": "0x742d35...",
    "registration_timestamp": 1705320000
  }
}
```
{% endswagger-response %}
{% endswagger %}

---

## Fingerprint Operations

### Generate Fingerprint

{% swagger method="post" path="/fingerprint/generate" baseUrl="https://api.inciria.org/v1" summary="Generate fingerprint without registration" %}
{% swagger-description %}
Generates fingerprint for an audio file without registering it. Useful for pre-verification.
{% endswagger-description %}

{% swagger-parameter in="body" name="audio" type="file" required="true" %}
Audio file
{% endswagger-parameter %}

{% swagger-parameter in="body" name="algorithms" type="array" required="false" %}
Algorithms to use (default: all)
{% endswagger-parameter %}

{% swagger-response status="200: OK" description="Generated fingerprint" %}
```json
{
  "success": true,
  "data": {
    "fingerprint": {
      "composite_hash": "0x8b3c9a2e...",
      "algorithms": {
        "chromaprint": {
          "hash": "0xabc...",
          "raw": "base64_encoded_data"
        },
        "peaknetfp": {
          "hash": "0xdef...",
          "embedding": [0.123, -0.456, ...]
        },
        "grafprint": {
          "hash": "0xghi...",
          "embedding": [0.789, -0.012, ...]
        }
      }
    },
    "audio_info": {
      "duration_ms": 234000,
      "sample_rate": 44100,
      "channels": 2,
      "format": "mp3",
      "bitrate": 320000
    }
  }
}
```
{% endswagger-response %}
{% endswagger %}

---

### Compare Fingerprints

{% swagger method="post" path="/fingerprint/compare" baseUrl="https://api.inciria.org/v1" summary="Compare two fingerprints" %}
{% swagger-description %}
Calculates similarity between two fingerprints without database lookup.
{% endswagger-description %}

{% swagger-parameter in="body" name="fingerprint_a" type="string" required="true" %}
First fingerprint hash or embedding
{% endswagger-parameter %}

{% swagger-parameter in="body" name="fingerprint_b" type="string" required="true" %}
Second fingerprint hash or embedding
{% endswagger-parameter %}

{% swagger-response status="200: OK" description="Comparison result" %}
```json
{
  "success": true,
  "data": {
    "similarity": {
      "overall": 0.923,
      "chromaprint": 0.891,
      "peaknetfp": 0.956,
      "grafprint": 0.912
    },
    "match_type": "MODIFIED",
    "confidence": "HIGH"
  }
}
```
{% endswagger-response %}
{% endswagger %}

---

## Royalty Management

### Configure Royalties

{% swagger method="post" path="/royalty/{copyright_id}/configure" baseUrl="https://api.inciria.org/v1" summary="Configure royalty split" %}
{% swagger-description %}
Set up royalty distribution percentages for a copyright. Requires ownership.
{% endswagger-description %}

{% swagger-parameter in="path" name="copyright_id" type="string" required="true" %}
Copyright ID
{% endswagger-parameter %}

{% swagger-parameter in="body" name="recipients" type="array" required="true" %}
Array of recipient configurations
{% endswagger-parameter %}

{% swagger-response status="200: OK" description="Royalty configured" %}
```json
{
  "success": true,
  "data": {
    "copyright_id": "cr_abc123",
    "royalty_config": {
      "recipients": [
        {
          "address": "0x111...",
          "share_bps": 5000,
          "role": "artist"
        },
        {
          "address": "0x222...",
          "share_bps": 3000,
          "role": "producer"
        },
        {
          "address": "0x333...",
          "share_bps": 2000,
          "role": "label"
        }
      ],
      "locked": false
    },
    "ethereum_tx": "0x..."
  }
}
```
{% endswagger-response %}
{% endswagger %}

#### Request Body

```json
{
  "recipients": [
    {
      "address": "0x111...",
      "share_bps": 5000,
      "role": "artist"
    },
    {
      "address": "0x222...",
      "share_bps": 3000,
      "role": "producer"
    },
    {
      "address": "0x333...",
      "share_bps": 2000,
      "role": "label"
    }
  ],
  "lock": false
}
```

{% hint style="warning" %}
**Important**: `share_bps` values must sum to exactly 10000 (100%). Once locked, royalty configuration cannot be changed.
{% endhint %}

---

### Distribute Royalties

{% swagger method="post" path="/royalty/{copyright_id}/distribute" baseUrl="https://api.inciria.org/v1" summary="Distribute royalties" %}
{% swagger-description %}
Distribute royalty payment to configured recipients.
{% endswagger-description %}

{% swagger-parameter in="path" name="copyright_id" type="string" required="true" %}
Copyright ID
{% endswagger-parameter %}

{% swagger-parameter in="body" name="amount" type="string" required="true" %}
Amount to distribute (wei for ETH, smallest unit for tokens)
{% endswagger-parameter %}

{% swagger-parameter in="body" name="token" type="string" required="false" %}
Token address (omit for ETH)
{% endswagger-parameter %}

{% swagger-response status="200: OK" description="Distribution completed" %}
```json
{
  "success": true,
  "data": {
    "distribution_id": "dist_xyz789",
    "copyright_id": "cr_abc123",
    "total_amount": "1000000000000000000",
    "token": "0x0000000000000000000000000000000000000000",
    "distributions": [
      {
        "recipient": "0x111...",
        "amount": "500000000000000000",
        "share_bps": 5000
      },
      {
        "recipient": "0x222...",
        "amount": "300000000000000000",
        "share_bps": 3000
      },
      {
        "recipient": "0x333...",
        "amount": "200000000000000000",
        "share_bps": 2000
      }
    ],
    "ethereum_tx": "0x..."
  }
}
```
{% endswagger-response %}
{% endswagger %}

---

## Dispute Management

### File Dispute

{% swagger method="post" path="/dispute/file" baseUrl="https://api.inciria.org/v1" summary="File a copyright dispute" %}
{% swagger-description %}
Initiate a dispute against an existing copyright registration.
{% endswagger-description %}

{% swagger-parameter in="body" name="copyright_id" type="string" required="true" %}
Copyright ID to dispute
{% endswagger-parameter %}

{% swagger-parameter in="body" name="claim_type" type="string" required="true" %}
Type of claim (PRIOR_ART, OWNERSHIP, DERIVATIVE)
{% endswagger-parameter %}

{% swagger-parameter in="body" name="evidence" type="object" required="true" %}
Supporting evidence
{% endswagger-parameter %}

{% swagger-response status="201: Created" description="Dispute filed" %}
```json
{
  "success": true,
  "data": {
    "dispute_id": "disp_abc123",
    "copyright_id": "cr_xyz789",
    "claimant": "0x742d35...",
    "claim_type": "PRIOR_ART",
    "status": "FILED",
    "filing_timestamp": 1705320000,
    "response_deadline": 1706529600,
    "stake_amount": "100000000000000000",
    "ethereum_tx": "0x..."
  }
}
```
{% endswagger-response %}
{% endswagger %}

#### Claim Types

| Type | Description | Required Evidence |
|------|-------------|-------------------|
| `PRIOR_ART` | Claimant registered first | Earlier registration proof |
| `OWNERSHIP` | Claimant is true owner | Ownership documentation |
| `DERIVATIVE` | Disputed work is derivative | Original work + comparison |

---

## Health & Status

### System Health

{% swagger method="get" path="/health" baseUrl="https://api.inciria.org/v1" summary="System health check" %}
{% swagger-description %}
Returns current system health status.
{% endswagger-description %}

{% swagger-response status="200: OK" description="System healthy" %}
```json
{
  "status": "healthy",
  "version": "1.2.0",
  "timestamp": "2025-01-15T12:00:00Z",
  "services": {
    "api": "healthy",
    "database": "healthy",
    "fingerprint_service": "healthy",
    "arweave_gateway": "healthy",
    "blockchain_rpc": "healthy"
  },
  "metrics": {
    "registrations_24h": 15234,
    "verifications_24h": 892341,
    "avg_latency_ms": 142
  }
}
```
{% endswagger-response %}
{% endswagger %}
