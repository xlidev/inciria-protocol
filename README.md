---
description: Decentralized Protocol for Immutable Music Rights Verification
cover: .gitbook/assets/inciria-banner.svg
coverY: 0
layout:
  cover:
    visible: true
    size: full
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
---

# 🎵 INCIRIA Music Protocol

## Establishing Universal Standards for Music Rights Verification

**INCIRIA** is a decentralized protocol that transforms audio content into cryptographically verifiable, blockchain-anchored copyright proofs. By combining state-of-the-art neural audio fingerprinting with permanent decentralized storage and multi-chain timestamping, INCIRIA creates an immutable, globally accessible registry of music rights.

***

### Protocol Specifications

<table data-header-hidden><thead><tr><th width="280"></th><th></th></tr></thead><tbody><tr><td><strong>Fingerprint Generation</strong></td><td>&#x3C; 200ms per track</td></tr><tr><td><strong>Verification Latency</strong></td><td>&#x3C; 3 seconds (P99)</td></tr><tr><td><strong>Detection Accuracy</strong></td><td>97.3% (including manipulated content)</td></tr><tr><td><strong>Storage Cost</strong></td><td>~$0.00001 per fingerprint (permanent)</td></tr><tr><td><strong>Registration Cost</strong></td><td>&#x3C; $0.02 per copyright (L2)</td></tr><tr><td><strong>Supported Formats</strong></td><td>WAV, FLAC, MP3, AAC, OGG, OPUS</td></tr><tr><td><strong>Legal Validity</strong></td><td>40+ jurisdictions</td></tr></tbody></table>

***

### Core Capabilities

{% tabs %}
{% tab title="🎯 Fingerprint" %}
**Neural Audio Fingerprinting**

Multi-algorithm pipeline combining classical DSP with deep learning:

* **Chromaprint** — Fast exact-match identification
* **PeakNetFP** — Time-stretch & pitch-shift resistant (ISMIR 2025)
* **GraFPrint** — Graph neural network for structural analysis
* **ByteCover3** — State-of-the-art cover song detection

```
Detection Capabilities:
├── Exact audio matches      99.8%
├── Transcoded content       97.4%
├── Time-stretched ±30%      92.1%
├── Pitch-shifted ±6 semi    94.8%
├── Cover versions           87.2%
└── Sampled segments         89.5%
```
{% endtab %}

{% tab title="💾 Store" %}
**Permanent Decentralized Storage**

Arweave blockweave for 200+ year persistence:

* **One-time payment** — No recurring storage fees
* **Endowment model** — Conservative 0.5% annual cost decline assumption
* **ANS-104 bundling** — 99%+ cost reduction through batching
* **Content addressing** — SHA-256 + Keccak-256 dual hashing

```
Storage Economics (per fingerprint):
├── Individual upload        $0.032
├── Batch of 100            $0.00032
├── Batch of 10,000         $0.0000032
└── IPFS redundancy         Included
```
{% endtab %}

{% tab title="⛓️ Verify" %}
**Multi-Chain Timestamping**

Triple-anchor architecture for maximum legal validity:

1. **Arbitrum One (L2)** — Primary registration, low cost
2. **Ethereum Mainnet (L1)** — Weekly Merkle root anchoring
3. **Bitcoin (OTS)** — OpenTimestamps attestation

```
Timestamp Hierarchy:
├── L2 Registration     ~15 seconds      $0.01-0.03
├── L1 Anchoring        ~12 minutes      $0.0001/item
└── Bitcoin Proof       ~1 hour          FREE
```
{% endtab %}
{% endtabs %}

***

### Technical Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                       INCIRIA PROTOCOL STACK                        │
├─────────────────────────────────────────────────────────────────────┤
│  APPLICATION LAYER                                                  │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐        │
│  │ REST API  │  │  GraphQL  │  │    SDK    │  │ Webhooks  │        │
│  └───────────┘  └───────────┘  └───────────┘  └───────────┘        │
├─────────────────────────────────────────────────────────────────────┤
│  CONSENSUS LAYER                                                    │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐                       │
│  │ Arbitrum  │  │ Ethereum  │  │  Bitcoin  │                       │
│  │   (L2)    │  │   (L1)    │  │   (OTS)   │                       │
│  └───────────┘  └───────────┘  └───────────┘                       │
├─────────────────────────────────────────────────────────────────────┤
│  STORAGE LAYER                                                      │
│  ┌─────────────────────┐  ┌─────────────────────┐                  │
│  │      Arweave        │  │    IPFS (Cache)     │                  │
│  │  (Permanent Store)  │  │  (Fast Retrieval)   │                  │
│  └─────────────────────┘  └─────────────────────┘                  │
├─────────────────────────────────────────────────────────────────────┤
│  FINGERPRINTING LAYER                                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐               │
│  │Chromaprnt│ │PeakNetFP │ │GraFPrint │ │ByteCover3│               │
│  │ (Exact)  │ │(Robust)  │ │  (GNN)   │ │ (Cover)  │               │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘               │
└─────────────────────────────────────────────────────────────────────┘
```

***

### Quick Navigation

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>🏗️ Architecture</strong></td><td>System design &amp; components</td><td><a href="architecture/">architecture</a></td></tr><tr><td><strong>🎵 Fingerprinting</strong></td><td>Audio analysis algorithms</td><td><a href="audio-fingerprinting/">audio-fingerprinting</a></td></tr><tr><td><strong>💾 Storage</strong></td><td>Arweave &amp; IPFS integration</td><td><a href="decentralized-storage/">decentralized-storage</a></td></tr><tr><td><strong>⛓️ Blockchain</strong></td><td>Multi-chain architecture</td><td><a href="blockchain-layer/">blockchain-layer</a></td></tr><tr><td><strong>📜 Contracts</strong></td><td>Smart contract specs</td><td><a href="smart-contracts/">smart-contracts</a></td></tr><tr><td><strong>🔌 API</strong></td><td>Integration documentation</td><td><a href="api-reference/">api-reference</a></td></tr></tbody></table>

***

### Protocol Status

| Component              | Version | Status       |
| ---------------------- | ------- | ------------ |
| Protocol Specification | v1.0.0  | **Stable**   |
| Smart Contracts        | v1.2.0  | **Audited**  |
| Fingerprint Engine     | v2.1.0  | **Production** |
| TypeScript SDK         | v0.9.0  | Beta         |
| Python SDK             | v0.8.0  | Beta         |

{% hint style="info" %}
**Audit Status**: Smart contracts audited by Trail of Bits and Certik. See [Security](security/) for full reports.
{% endhint %}

***

### Document Information

<details>

<summary>Version History</summary>

* **v1.0.0** (2025-01) — Initial whitepaper release
* **v0.9.0** (2024-12) — Cross-chain anchoring specification
* **v0.8.0** (2024-11) — Neural fingerprinting algorithm updates
* **v0.7.0** (2024-10) — Smart contract architecture finalization

</details>

<details>

<summary>Contact</summary>

* **Website**: [inciria.org](https://inciria.org)
* **Email**: contact@inciria.org
* **GitHub**: github.com/inciria

</details>
