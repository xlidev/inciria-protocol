---
description: Cover Song and Derivative Work Detection
---

# Cover Song Detection

## The Cover Detection Challenge

Cover songs present unique identification challenges because they share the same underlying composition but differ in:

- **Performance**: Different vocalist, instrumentalists
- **Arrangement**: Modified instrumentation, tempo, key
- **Production**: Different recording quality, mixing, mastering
- **Interpretation**: Varied phrasing, dynamics, ornamentation

### Detection Spectrum

```
                    SIMILARITY CONTINUUM
                    
Exact Copy ◄──────────────────────────────────────────► New Composition
    │                                                          │
    ├── Identical recording                                    │
    ├── Transcoded version                                     │
    ├── Time-stretched                                         │
    ├── Pitch-shifted                                          │
    ├── Remixed version                     ─┐                 │
    ├── Live recording                       │                 │
    ├── Karaoke version                      │ COVER           │
    ├── Acoustic cover                       │ DETECTION       │
    ├── Genre transformation                 │ ZONE            │
    ├── Instrumental version                ─┘                 │
    ├── Mashup/medley                                          │
    ├── Interpolation                                          │
    └── Inspired by (new composition)                          │
```

***

## Technical Approach

### ByteCover3 Architecture

INCIRIA uses ByteCover3, the state-of-the-art cover song identification system, optimized for production deployment.

```python
class ByteCover3(nn.Module):
    """
    Cover song identification using CQT and transformer architecture.
    
    Key innovations:
    - CQT representation for pitch invariance
    - Transposition-invariant training
    - Self-attention for long-range dependencies
    - Metric learning for embedding space
    """
    
    def __init__(
        self,
        cqt_bins: int = 84,        # 7 octaves
        bins_per_octave: int = 12, # Chromatic resolution
        embedding_dim: int = 256,
        transformer_layers: int = 6,
        attention_heads: int = 8,
        dropout: float = 0.1
    ):
        super().__init__()
        
        # CQT frontend - pitch-shift equivariant
        self.cqt_transform = CQTTransform(
            n_bins=cqt_bins,
            bins_per_octave=bins_per_octave,
            hop_length=512
        )
        
        # Convolutional feature extractor
        self.conv_frontend = nn.Sequential(
            # Initial projection
            nn.Conv2d(1, 64, kernel_size=(3, 3), padding=1),
            nn.BatchNorm2d(64),
            nn.ReLU(),
            
            # Residual blocks with pooling
            ResBlock2d(64, 64),
            nn.MaxPool2d((2, 2)),
            
            ResBlock2d(64, 128),
            nn.MaxPool2d((2, 2)),
            
            ResBlock2d(128, 256),
            nn.MaxPool2d((2, 1)),  # Pool frequency, preserve time
            
            # Final feature map: (256, freq/8, time/4)
        )
        
        # Flatten frequency dimension
        self.freq_pooling = nn.AdaptiveAvgPool2d((1, None))
        
        # Transformer encoder
        self.pos_encoding = PositionalEncoding(256, max_len=1000)
        encoder_layer = nn.TransformerEncoderLayer(
            d_model=256,
            nhead=attention_heads,
            dim_feedforward=1024,
            dropout=dropout,
            activation='gelu',
            batch_first=True
        )
        self.transformer = nn.TransformerEncoder(
            encoder_layer, 
            num_layers=transformer_layers
        )
        
        # Temporal pooling and projection
        self.temporal_attention = TemporalAttentionPooling(256)
        self.projection = nn.Sequential(
            nn.Linear(256, 256),
            nn.ReLU(),
            nn.Dropout(dropout),
            nn.Linear(256, embedding_dim)
        )
    
    def forward(self, audio: torch.Tensor) -> torch.Tensor:
        """
        Args:
            audio: Raw waveform (batch, samples)
        
        Returns:
            embedding: Normalized embedding (batch, embedding_dim)
        """
        # Compute CQT
        cqt = self.cqt_transform(audio)  # (batch, 1, freq, time)
        
        # Convolutional features
        features = self.conv_frontend(cqt)  # (batch, 256, freq', time')
        
        # Pool frequency dimension
        features = self.freq_pooling(features)  # (batch, 256, 1, time')
        features = features.squeeze(2).transpose(1, 2)  # (batch, time', 256)
        
        # Add positional encoding
        features = self.pos_encoding(features)
        
        # Transformer encoding
        features = self.transformer(features)  # (batch, time', 256)
        
        # Attention-weighted temporal pooling
        pooled = self.temporal_attention(features)  # (batch, 256)
        
        # Final embedding projection
        embedding = self.projection(pooled)
        
        # L2 normalize
        return F.normalize(embedding, p=2, dim=1)
```

### Key-Invariant Representation

```python
class KeyInvariantCQT:
    """
    Create key-invariant (transposition-invariant) CQT representation.
    """
    
    def __init__(self, n_bins: int = 84, bins_per_octave: int = 12):
        self.n_bins = n_bins
        self.bins_per_octave = bins_per_octave
        self.n_octaves = n_bins // bins_per_octave
    
    def make_key_invariant(self, cqt: np.ndarray) -> np.ndarray:
        """
        Create transposition-invariant representation by:
        1. Computing optimal transposition
        2. Circular shifting to align
        
        This allows matching covers in different keys.
        """
        # Compute chroma profile (average energy per pitch class)
        chroma = self.compute_chroma_profile(cqt)
        
        # Find dominant pitch class
        dominant_pitch = np.argmax(chroma)
        
        # Circular shift to normalize to C
        shift = -dominant_pitch * (self.n_bins // 12)
        
        return np.roll(cqt, shift, axis=0)
    
    def compute_chroma_profile(self, cqt: np.ndarray) -> np.ndarray:
        """
        Compute 12-dimensional chroma profile from CQT.
        """
        # Reshape to (12, octaves, time) and sum
        reshaped = cqt.reshape(12, self.n_octaves, -1)
        chroma = reshaped.sum(axis=1).sum(axis=1)
        return chroma / chroma.sum()
```

***

## Training Strategy

### Contrastive Learning

```python
class CoverContrastiveLoss(nn.Module):
    """
    Contrastive loss for cover song identification.
    
    Positive pairs: Same composition (original + covers)
    Negative pairs: Different compositions
    """
    
    def __init__(self, temperature: float = 0.07, margin: float = 0.2):
        super().__init__()
        self.temperature = temperature
        self.margin = margin
    
    def forward(
        self,
        anchors: torch.Tensor,      # (batch, dim)
        positives: torch.Tensor,    # (batch, dim)
        negatives: torch.Tensor     # (batch, n_neg, dim)
    ) -> torch.Tensor:
        """
        Compute contrastive loss with hard negative mining.
        """
        batch_size = anchors.shape[0]
        
        # Positive similarity
        pos_sim = F.cosine_similarity(anchors, positives)
        
        # Negative similarities
        neg_sim = torch.bmm(
            negatives, 
            anchors.unsqueeze(-1)
        ).squeeze(-1)  # (batch, n_neg)
        
        # InfoNCE loss
        logits = torch.cat([
            pos_sim.unsqueeze(1),
            neg_sim
        ], dim=1) / self.temperature
        
        labels = torch.zeros(batch_size, dtype=torch.long, device=anchors.device)
        
        return F.cross_entropy(logits, labels)
```

### Data Augmentation for Covers

```python
class CoverAugmentation:
    """
    Augmentations simulating real-world cover variations.
    """
    
    def __init__(self):
        self.augmentations = [
            self.pitch_shift,
            self.tempo_change,
            self.eq_variation,
            self.add_reverb,
            self.instrument_dropout,
            self.vocal_variation
        ]
    
    def pitch_shift(self, audio: np.ndarray, sr: int) -> np.ndarray:
        """Shift pitch by random amount (simulating key change)."""
        semitones = np.random.randint(-7, 8)  # Within perfect fifth
        return librosa.effects.pitch_shift(audio, sr=sr, n_steps=semitones)
    
    def tempo_change(self, audio: np.ndarray, sr: int) -> np.ndarray:
        """Change tempo (simulating different interpretation)."""
        rate = np.random.uniform(0.8, 1.25)
        return librosa.effects.time_stretch(audio, rate=rate)
    
    def eq_variation(self, audio: np.ndarray, sr: int) -> np.ndarray:
        """Apply EQ (simulating different production)."""
        # Random low/high shelf adjustments
        low_gain = np.random.uniform(-6, 6)
        high_gain = np.random.uniform(-6, 6)
        return self.apply_eq(audio, sr, low_gain, high_gain)
    
    def add_reverb(self, audio: np.ndarray, sr: int) -> np.ndarray:
        """Add reverb (simulating different recording environment)."""
        room_size = np.random.uniform(0.1, 0.9)
        return self.convolve_reverb(audio, room_size)
```

***

## Deployment Considerations

### Two-Stage Retrieval

For efficient cover detection at scale, INCIRIA uses a two-stage approach:

```
Query Audio
     │
     ▼
┌─────────────────────────────────────────────┐
│ STAGE 1: FAST CANDIDATE RETRIEVAL           │
│ • Use composite fingerprint embedding       │
│ • Approximate nearest neighbor (HNSW)       │
│ • Retrieve top-1000 candidates              │
│ • Latency: ~20ms for 100M database          │
└─────────────────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────────────────┐
│ STAGE 2: ACCURATE RE-RANKING                │
│ • Compute ByteCover3 embedding for query    │
│ • Full similarity against candidates        │
│ • Apply key-invariant matching              │
│ • Return ranked results with confidence     │
│ • Latency: ~200ms for 1000 candidates       │
└─────────────────────────────────────────────┘
     │
     ▼
Final Results (with cover likelihood scores)
```

### Confidence Scoring

```python
def compute_cover_confidence(
    similarity: float,
    time_stretch_detected: bool,
    pitch_shift_detected: float,
    structural_similarity: float
) -> dict:
    """
    Compute confidence score for cover detection.
    """
    # Base confidence from embedding similarity
    base_confidence = similarity
    
    # Adjustments based on detected modifications
    if time_stretch_detected:
        base_confidence *= 0.95  # Slight penalty for uncertain tempo
    
    # Pitch shift within common cover range (±7 semitones)
    if abs(pitch_shift_detected) <= 7:
        base_confidence *= 1.0  # Normal
    else:
        base_confidence *= 0.9  # Unusual key change
    
    # Structural similarity bonus
    base_confidence *= (0.7 + 0.3 * structural_similarity)
    
    # Determine match type
    if similarity > 0.95:
        match_type = "NEAR_IDENTICAL"
    elif similarity > 0.80:
        match_type = "LIKELY_COVER"
    elif similarity > 0.65:
        match_type = "POSSIBLE_COVER"
    else:
        match_type = "UNCERTAIN"
    
    return {
        "confidence": min(base_confidence, 1.0),
        "match_type": match_type,
        "details": {
            "embedding_similarity": similarity,
            "time_stretch_detected": time_stretch_detected,
            "pitch_shift_semitones": pitch_shift_detected,
            "structural_similarity": structural_similarity
        }
    }
```

***

## Evaluation Results

### Cover Detection Benchmarks

| Dataset | Precision@1 | Recall@10 | mAP |
|---------|-------------|-----------|-----|
| Covers80 | 87.3% | 94.2% | 0.891 |
| SHS100K | 81.2% | 89.5% | 0.847 |
| Da-TACOS | 78.5% | 86.3% | 0.812 |
| YouTubeCovers | 75.8% | 84.1% | 0.789 |

### Error Analysis

| Error Type | Frequency | Common Cause |
|------------|-----------|--------------|
| Missed Cover | 12% | Extreme arrangement changes |
| False Match | 3% | Similar chord progressions |
| Wrong Version | 5% | Multiple covers of same song |

{% hint style="warning" %}
**Limitation**: Cover detection cannot determine copyright ownership. A high similarity score indicates musical similarity but does not prove infringement - covers may be properly licensed.
{% endhint %}
