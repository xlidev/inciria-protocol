---
description: Performance Benchmarks and Evaluation Results
---

# Benchmarks & Performance

## Evaluation Methodology

### Test Datasets

| Dataset | Tracks | Hours | Source |
|---------|--------|-------|--------|
| FMA-Large | 106,574 | 8,000+ | Free Music Archive |
| Internal-Production | 50,000 | 3,500+ | Major label catalog |
| Covers80 | 160 | 12 | Cover song pairs |
| MusicBrainz-Test | 10,000 | 700 | MusicBrainz database |
| Adversarial-Test | 5,000 | 350 | Deliberately manipulated |

### Distortion Types

```
DISTORTION CATEGORIES:

1. CODEC COMPRESSION
   ├── MP3: 64, 128, 192, 256, 320 kbps
   ├── AAC: 64, 96, 128, 192, 256 kbps
   ├── OGG: 64, 128, 192 kbps
   └── OPUS: 48, 64, 96, 128 kbps

2. TIME MANIPULATION
   ├── Time Stretch: 50%, 70%, 80%, 90%, 110%, 120%, 150%, 200%
   └── Tempo Change with Pitch Correction

3. PITCH MANIPULATION
   ├── Pitch Shift: ±1, ±2, ±3, ±6, ±12 semitones
   └── Pitch Shift with Time Correction

4. AUDIO DEGRADATION
   ├── White Noise: -5, -10, -15, -20 dB SNR
   ├── Environmental Noise: -10, -15, -20 dB SNR
   └── Telephone Band (300-3400 Hz)

5. EQUALIZATION
   ├── Bass Boost: +6, +12 dB @ 100 Hz
   ├── Treble Boost: +6, +12 dB @ 10 kHz
   └── Band-pass Filter

6. EFFECTS
   ├── Reverb: Small Room, Large Hall, Cathedral
   ├── Echo: 100ms, 250ms, 500ms delay
   └── Chorus/Flanger
```

***

## Detection Accuracy

### Overall Results

```
┌─────────────────────────────────────────────────────────────────────┐
│                    DETECTION ACCURACY BY ALGORITHM                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Algorithm      │ Clean │ Codec │ Time  │ Pitch │ Noise │ Overall │
│  ───────────────┼───────┼───────┼───────┼───────┼───────┼─────────│
│  Chromaprint    │ 99.8% │ 98.2% │ 45.3% │ 52.1% │ 89.4% │  76.9%  │
│  PeakNetFP      │ 99.2% │ 97.8% │ 91.2% │ 93.7% │ 91.2% │  94.6%  │
│  GraFPrint      │ 98.5% │ 96.4% │ 88.9% │ 89.3% │ 87.8% │  92.2%  │
│  ByteCover3     │ 95.2% │ 93.1% │ 94.8% │ 96.2% │ 82.5% │  92.4%  │
│  ───────────────┼───────┼───────┼───────┼───────┼───────┼─────────│
│  INCIRIA        │ 99.8% │ 98.9% │ 93.5% │ 95.4% │ 93.2% │  96.2%  │
│  (Combined)     │       │       │       │       │       │         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Detailed Breakdown

#### Time Stretch Robustness

| Stretch Factor | Chromaprint | PeakNetFP | GraFPrint | INCIRIA |
|----------------|-------------|-----------|-----------|---------|
| 90% | 67.2% | 94.8% | 91.2% | 95.3% |
| 80% | 34.5% | 92.1% | 88.5% | 93.2% |
| 70% | 12.3% | 89.3% | 84.1% | 90.8% |
| 110% | 71.8% | 95.6% | 92.4% | 96.1% |
| 120% | 41.2% | 93.2% | 89.8% | 94.5% |
| 150% | 8.7% | 88.4% | 82.3% | 89.7% |
| 200% | 2.1% | 82.7% | 75.6% | 85.2% |

#### Pitch Shift Robustness

| Shift (semitones) | Chromaprint | PeakNetFP | GraFPrint | INCIRIA |
|-------------------|-------------|-----------|-----------|---------|
| ±1 | 89.4% | 97.2% | 95.8% | 97.8% |
| ±2 | 78.6% | 96.5% | 94.2% | 97.1% |
| ±3 | 62.3% | 95.1% | 92.1% | 96.2% |
| ±6 | 31.2% | 91.8% | 87.5% | 93.4% |
| ±12 | 8.4% | 84.3% | 78.9% | 86.7% |

#### Cover Song Detection

| Dataset | ByteCover3 | INCIRIA |
|---------|------------|---------|
| Covers80 | 85.6% | 87.3% |
| SHS100K | 78.9% | 81.2% |
| Internal Covers | 82.4% | 84.8% |

***

## Performance Metrics

### Latency Distribution

```
FINGERPRINT GENERATION LATENCY (30s audio):

┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│     P50: 180ms    ████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░      │
│     P75: 245ms    █████████████████████░░░░░░░░░░░░░░░░░░░░░░      │
│     P90: 380ms    ██████████████████████████████░░░░░░░░░░░░░      │
│     P95: 420ms    ████████████████████████████████░░░░░░░░░░░      │
│     P99: 510ms    ███████████████████████████████████████░░░░      │
│                                                                     │
│     Target: < 500ms ✓                                               │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

```
VERIFICATION QUERY LATENCY (10M database):

┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│     P50: 35ms     ████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░      │
│     P75: 58ms     ████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░      │
│     P90: 95ms     ████████████████████░░░░░░░░░░░░░░░░░░░░░░░      │
│     P95: 140ms    ██████████████████████████████░░░░░░░░░░░░░      │
│     P99: 280ms    ██████████████████████████████████████████████░  │
│                                                                     │
│     Target: < 100ms (P90) ✓                                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Throughput

| Operation | Single Node | Cluster (8 nodes) |
|-----------|-------------|-------------------|
| Fingerprint Generation | 5.5/sec | 42/sec |
| Verification (10M DB) | 28/sec | 215/sec |
| Registration (E2E) | 3.2/sec | 24/sec |
| Batch Insert | 476/sec | 3,600/sec |

### Scalability

| Database Size | Query Latency (P50) | Index Size |
|---------------|---------------------|------------|
| 100K | 8ms | 180 MB |
| 1M | 15ms | 1.8 GB |
| 10M | 35ms | 18 GB |
| 100M | 85ms | 180 GB |
| 1B (projected) | 200ms | 1.8 TB |

***

## Error Analysis

### False Positive Analysis

```
FALSE POSITIVE CAUSES:

┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Sample Reuse (40%)      ████████████████████░░░░░░░░░░░░░░░░░░░  │
│  Same Composition (25%)  █████████████░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  Production Library (18%)█████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  Coincidental (12%)      ██████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  Database Error (5%)     ███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘

Note: "Sample Reuse" false positives are often true positives
from a rights perspective - legitimate sample usage detection.
```

### False Negative Analysis

```
FALSE NEGATIVE CAUSES:

┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Extreme Time Stretch (35%)  █████████████████░░░░░░░░░░░░░░░░░░  │
│  Combined Distortions (28%)  ██████████████░░░░░░░░░░░░░░░░░░░░░  │
│  Very Short Clips (20%)      ██████████░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  Heavy EQ/Mastering (12%)    ██████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  Live Recordings (5%)        ███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

***

## Comparison with Industry Solutions

### Accuracy Comparison

| System | Exact Match | Time Stretch | Covers | Public Benchmark |
|--------|-------------|--------------|--------|------------------|
| INCIRIA | 99.8% | 93.5% | 84.8% | FMA-Large |
| Audible Magic* | 99.5% | 78.2% | 75.0% | Industry reports |
| YouTube ContentID* | 99.2% | 82.0% | N/A | Estimates |
| Shazam* | 99.9% | 45.0% | N/A | Public tests |

*Competitor data from public benchmarks and industry reports; direct comparison may vary.

### Cost Comparison

| System | Per-Track Registration | Monthly Platform Fee |
|--------|------------------------|----------------------|
| INCIRIA | $0.02 | $0-299 |
| Traditional PRO | $35-65 | N/A |
| Competitor A* | $0.50-2.00 | $500+ |
| Competitor B* | $1.00-5.00 | $1,000+ |

***

## Resource Requirements

### Hardware Recommendations

| Component | Minimum | Recommended | Production |
|-----------|---------|-------------|------------|
| CPU | 4 cores | 8 cores | 16+ cores |
| RAM | 8 GB | 32 GB | 64+ GB |
| GPU | None | RTX 3060 | A100 / H100 |
| Storage | 100 GB SSD | 500 GB NVMe | 2+ TB NVMe |
| Network | 100 Mbps | 1 Gbps | 10 Gbps |

### Model Memory Footprint

| Model | CPU Memory | GPU Memory | Disk |
|-------|------------|------------|------|
| Chromaprint | 50 MB | N/A | 10 MB |
| PeakNetFP | 200 MB | 512 MB | 45 MB |
| GraFPrint | 500 MB | 1.2 GB | 120 MB |
| ByteCover3 | 800 MB | 2.0 GB | 200 MB |
| **Total Pipeline** | **1.5 GB** | **3.7 GB** | **375 MB** |

{% hint style="success" %}
**Benchmark Reproducibility**: All benchmarks are reproducible using the evaluation scripts in our GitHub repository. Test datasets (except proprietary internal data) are publicly available.
{% endhint %}
