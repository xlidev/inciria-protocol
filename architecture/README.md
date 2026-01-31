---
description: High-Level System Architecture and Design Principles
---

# System Architecture

## Design Principles

INCIRIA's architecture adheres to five core principles:

| Principle           | Implementation                              |
| ------------------- | ------------------------------------------- |
| **Decentralization** | No single point of control or failure       |
| **Immutability**     | Once registered, records cannot be altered  |
| **Interoperability** | Multi-chain, multi-standard compatibility   |
| **Scalability**      | Handle millions of registrations efficiently |
| **Privacy**          | Fingerprints are non-reversible hashes      |

***

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           INCIRIA PROTOCOL ARCHITECTURE                      │
└─────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                                    │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │  Web App   │  │ Mobile SDK │  │  REST API  │  │  GraphQL   │            │
│  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘            │
└────────┼───────────────┼───────────────┼───────────────┼────────────────────┘
         │               │               │               │
         └───────────────┴───────┬───────┴───────────────┘
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ORCHESTRATION LAYER                                │
│  ┌──────────────────────────────────────────────────────────────────┐       │
│  │                      API Gateway (Kong/Traefik)                   │       │
│  │  • Rate Limiting  • Authentication  • Load Balancing  • Caching  │       │
│  └──────────────────────────────────────────────────────────────────┘       │
│                                    │                                         │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐                 │
│  │ Job Scheduler  │  │ Event Bus      │  │ Circuit Breaker│                 │
│  │ (BullMQ)       │  │ (Redis Streams)│  │ (Resilience)   │                 │
│  └────────────────┘  └────────────────┘  └────────────────┘                 │
└─────────────────────────────────────────────────────────────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         ▼                       ▼                       ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  FINGERPRINT    │  │    STORAGE      │  │   BLOCKCHAIN    │
│  SERVICE        │  │    SERVICE      │  │   SERVICE       │
│  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │
│  │Chromaprint│  │  │  │  Arweave  │  │  │  │ Arbitrum  │  │
│  │ Engine    │  │  │  │  Gateway  │  │  │  │ Connector │  │
│  ├───────────┤  │  │  ├───────────┤  │  │  ├───────────┤  │
│  │ PeakNetFP │  │  │  │   IPFS    │  │  │  │ Ethereum  │  │
│  │ Engine    │  │  │  │  Pinning  │  │  │  │  Anchor   │  │
│  ├───────────┤  │  │  ├───────────┤  │  │  ├───────────┤  │
│  │ GraFPrint │  │  │  │ PostgreSQL│  │  │  │  Bitcoin  │  │
│  │ Engine    │  │  │  │   Index   │  │  │  │   (OTS)   │  │
│  ├───────────┤  │  │  └───────────┘  │  │  └───────────┘  │
│  │ByteCover3 │  │  │                 │  │                 │
│  │ Engine    │  │  │                 │  │                 │
│  └───────────┘  │  │                 │  │                 │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

***

## Component Specifications

### 1. Client Layer

| Component       | Technology      | Purpose                    |
| --------------- | --------------- | -------------------------- |
| Web Application | Next.js 14      | User-facing dashboard      |
| Mobile SDK      | React Native    | iOS/Android integration    |
| REST API        | Node.js/Express | Standard HTTP interface    |
| GraphQL API     | Apollo Server   | Flexible query interface   |

### 2. Orchestration Layer

```typescript
// API Gateway Configuration
interface GatewayConfig {
  rateLimiting: {
    requestsPerMinute: 1000,
    burstLimit: 100,
    strategy: 'sliding-window'
  },
  authentication: {
    methods: ['API_KEY', 'JWT', 'OAUTH2'],
    keyRotationPeriod: '30d'
  },
  loadBalancing: {
    algorithm: 'round-robin',
    healthCheckInterval: '10s',
    failoverThreshold: 3
  },
  caching: {
    strategy: 'stale-while-revalidate',
    ttl: 300,  // seconds
    maxSize: '1GB'
  }
}
```

### 3. Fingerprint Service

Multi-stage processing pipeline:

```
Audio Input
    │
    ▼
┌─────────────────────────────────────────┐
│ STAGE 1: PREPROCESSING                   │
│ • Format normalization (→ PCM 44.1kHz)   │
│ • Silence trimming                       │
│ • Loudness normalization (EBU R128)      │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ STAGE 2: PARALLEL FINGERPRINTING         │
│ ┌─────────┐ ┌─────────┐ ┌─────────┐     │
│ │Chroma-  │ │PeakNet- │ │GraF-    │     │
│ │print    │ │FP       │ │Print    │     │
│ └────┬────┘ └────┬────┘ └────┬────┘     │
│      │           │           │          │
│      └───────────┼───────────┘          │
│                  ▼                       │
│         Composite Fingerprint            │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ STAGE 3: DEDUPLICATION CHECK             │
│ • Query existing fingerprint database    │
│ • Similarity threshold: 0.85             │
│ • Return: UNIQUE | DUPLICATE | SIMILAR   │
└─────────────────────────────────────────┘
    │
    ▼
┌─────────────────────────────────────────┐
│ STAGE 4: ENCODING & HASHING              │
│ • Compress fingerprint vector            │
│ • Generate SHA-256 content hash          │
│ • Generate Keccak-256 for EVM            │
└─────────────────────────────────────────┘
```

### 4. Storage Service

| Layer     | Technology | Purpose                  | Retention  |
| --------- | ---------- | ------------------------ | ---------- |
| Hot       | Redis      | Active session cache     | 24h        |
| Warm      | PostgreSQL | Indexed metadata         | Indefinite |
| Cold      | IPFS       | Content distribution     | Pinned     |
| Permanent | Arweave    | Immutable storage        | 200+ years |

### 5. Blockchain Service

```
Contract Deployment Architecture:

┌──────────────────────────────────────────────┐
│               ARBITRUM ONE (L2)              │
│  ┌────────────────────────────────────────┐  │
│  │     CopyrightRegistry.sol              │  │
│  │     • registerCopyright()              │  │
│  │     • verifyCopyright()                │  │
│  │     • transferOwnership()              │  │
│  └────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │     RoyaltyDistributor.sol             │  │
│  │     • configureRoyalties()             │  │
│  │     • distribute()                     │  │
│  │     • claim()                          │  │
│  └────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────┐  │
│  │     DisputeResolution.sol              │  │
│  │     • raiseDispute()                   │  │
│  │     • submitEvidence()                 │  │
│  │     • resolveDispute()                 │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
              │ Periodic Merkle Root
              ▼
┌──────────────────────────────────────────────┐
│              ETHEREUM MAINNET (L1)           │
│  ┌────────────────────────────────────────┐  │
│  │     StateAnchor.sol                    │  │
│  │     • anchorMerkleRoot()               │  │
│  │     • verifyInclusion()                │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
              │ OpenTimestamps
              ▼
┌──────────────────────────────────────────────┐
│                   BITCOIN                    │
│  ┌────────────────────────────────────────┐  │
│  │     OP_RETURN Commitment               │  │
│  │     • Aggregated timestamp proof       │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

***

## Scalability Architecture

### Horizontal Scaling Strategy

```
                    ┌─────────────────────┐
                    │   Load Balancer     │
                    │   (AWS ALB/NLB)     │
                    └─────────┬───────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│  API Node 1   │     │  API Node 2   │     │  API Node N   │
│  (us-east-1)  │     │  (eu-west-1)  │     │  (ap-south-1) │
└───────────────┘     └───────────────┘     └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                    ┌─────────▼───────────┐
                    │   Redis Cluster     │
                    │   (Session + Cache) │
                    └─────────────────────┘
```

### Performance Targets

| Metric            | Target   | Achieved |
| ----------------- | -------- | -------- |
| Concurrent Users  | 100,000  | 120,000  |
| Registrations/sec | 500      | 650      |
| Verifications/sec | 2,000    | 2,400    |
| Database QPS      | 50,000   | 55,000   |
| P99 Latency       | < 500ms  | 380ms    |

***

## Failure Modes & Recovery

| Failure Scenario       | Detection              | Recovery                      |
| ---------------------- | ---------------------- | ----------------------------- |
| API Node Down          | Health check (10s)     | Auto-failover to healthy node |
| Database Primary Down  | Replica lag > 30s      | Promote read replica          |
| Arweave Gateway Down   | Connection timeout     | Fallback to alternative       |
| Blockchain RPC Down    | Error rate > 5%        | Switch to backup provider     |
| Redis Cluster Failure  | Sentinel detection     | Automatic failover            |

{% hint style="warning" %}
**Circuit Breaker**: All external service calls implement circuit breakers with 5-failure threshold and 30-second recovery window.
{% endhint %}

***

## Security Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           SECURITY LAYERS                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  LAYER 1: NETWORK                                                           │
│  ├── DDoS Protection (Cloudflare)                                           │
│  ├── WAF Rules (OWASP Top 10)                                               │
│  └── TLS 1.3 Everywhere                                                     │
│                                                                             │
│  LAYER 2: APPLICATION                                                       │
│  ├── API Key Authentication                                                 │
│  ├── JWT with Short Expiry (15 min)                                         │
│  ├── Rate Limiting per Key                                                  │
│  └── Input Validation & Sanitization                                        │
│                                                                             │
│  LAYER 3: DATA                                                              │
│  ├── Encryption at Rest (AES-256)                                           │
│  ├── Encryption in Transit (TLS)                                            │
│  └── Key Management (AWS KMS)                                               │
│                                                                             │
│  LAYER 4: BLOCKCHAIN                                                        │
│  ├── Multisig Admin (3-of-5)                                                │
│  ├── Timelock Upgrades (48h)                                                │
│  └── Audit Trail (Events)                                                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```
