---
description: Multi-Algorithm Audio Fingerprinting System
---

# Fingerprinting Overview

INCIRIA uses a multi-algorithm fingerprinting pipeline combining traditional and neural approaches for maximum detection accuracy.

## Algorithm Pipeline

| Algorithm | Strength | Use Case |
|-----------|----------|----------|
| Chromaprint | Fast exact matching | Identical recordings |
| PeakNetFP | Time-stretch robust | Modified content |
| GraFPrint | Structure capture | Complex manipulations |
| ByteCover3 | Melodic similarity | Cover songs |

## Detection Accuracy

- **Overall**: 96.2% weighted average
- **Exact Match**: 99.8%
- **Time Stretch ±30%**: 92.1%
- **Cover Songs**: 84.8%

See subpages for detailed algorithm specifications.
