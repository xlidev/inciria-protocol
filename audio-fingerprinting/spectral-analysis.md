---
description: Spectral Analysis and Signal Processing Pipeline
---

# Spectral Analysis Engine

## Signal Processing Pipeline

### Audio Preprocessing

```python
class AudioPreprocessor:
    """
    Standardizes audio input for fingerprinting.
    """
    
    def __init__(
        self,
        target_sr: int = 44100,
        target_channels: int = 1,
        target_loudness: float = -23.0,  # LUFS
        trim_silence: bool = True,
        silence_threshold: float = -60.0  # dB
    ):
        self.target_sr = target_sr
        self.target_channels = target_channels
        self.target_loudness = target_loudness
        self.trim_silence = trim_silence
        self.silence_threshold = silence_threshold
    
    def process(self, audio_path: str) -> np.ndarray:
        """
        Process audio file to standardized format.
        
        Returns:
            numpy array of shape (num_samples,) normalized to [-1, 1]
        """
        # Load audio with librosa
        audio, sr = librosa.load(
            audio_path, 
            sr=self.target_sr, 
            mono=(self.target_channels == 1)
        )
        
        # Trim silence from beginning and end
        if self.trim_silence:
            audio, _ = librosa.effects.trim(
                audio, 
                top_db=-self.silence_threshold
            )
        
        # Loudness normalization (EBU R128)
        audio = self.normalize_loudness(audio, self.target_loudness)
        
        return audio
    
    def normalize_loudness(
        self, 
        audio: np.ndarray, 
        target_lufs: float
    ) -> np.ndarray:
        """
        Normalize audio to target loudness using EBU R128.
        """
        import pyloudnorm as pyln
        
        meter = pyln.Meter(self.target_sr)
        current_loudness = meter.integrated_loudness(audio)
        
        if np.isinf(current_loudness):
            return audio  # Silent audio
        
        gain_db = target_lufs - current_loudness
        gain_linear = 10 ** (gain_db / 20)
        
        return audio * gain_linear
```

### Spectrogram Generation

```python
class SpectrogramGenerator:
    """
    Generates various spectral representations for fingerprinting.
    """
    
    def __init__(
        self,
        n_fft: int = 2048,
        hop_length: int = 512,
        n_mels: int = 128,
        fmin: float = 20.0,
        fmax: float = 20000.0
    ):
        self.n_fft = n_fft
        self.hop_length = hop_length
        self.n_mels = n_mels
        self.fmin = fmin
        self.fmax = fmax
    
    def stft(self, audio: np.ndarray) -> np.ndarray:
        """
        Short-Time Fourier Transform.
        
        Returns:
            Complex spectrogram of shape (n_freq, n_frames)
        """
        return librosa.stft(
            audio,
            n_fft=self.n_fft,
            hop_length=self.hop_length,
            window='hann'
        )
    
    def magnitude_spectrogram(self, audio: np.ndarray) -> np.ndarray:
        """
        Magnitude spectrogram (power = 1).
        """
        return np.abs(self.stft(audio))
    
    def power_spectrogram(self, audio: np.ndarray) -> np.ndarray:
        """
        Power spectrogram (power = 2).
        """
        return np.abs(self.stft(audio)) ** 2
    
    def mel_spectrogram(self, audio: np.ndarray) -> np.ndarray:
        """
        Mel-scaled spectrogram.
        """
        return librosa.feature.melspectrogram(
            y=audio,
            sr=44100,
            n_fft=self.n_fft,
            hop_length=self.hop_length,
            n_mels=self.n_mels,
            fmin=self.fmin,
            fmax=self.fmax
        )
    
    def log_mel_spectrogram(
        self, 
        audio: np.ndarray,
        ref: float = 1.0,
        amin: float = 1e-10,
        top_db: float = 80.0
    ) -> np.ndarray:
        """
        Log-scaled mel spectrogram (dB).
        """
        mel_spec = self.mel_spectrogram(audio)
        return librosa.power_to_db(mel_spec, ref=ref, amin=amin, top_db=top_db)
    
    def cqt(
        self, 
        audio: np.ndarray,
        bins_per_octave: int = 12,
        n_bins: int = 84
    ) -> np.ndarray:
        """
        Constant-Q Transform for pitch-invariant representation.
        """
        return np.abs(librosa.cqt(
            audio,
            sr=44100,
            hop_length=self.hop_length,
            n_bins=n_bins,
            bins_per_octave=bins_per_octave
        ))
    
    def chroma(self, audio: np.ndarray) -> np.ndarray:
        """
        Chromagram (12 pitch classes).
        """
        return librosa.feature.chroma_cqt(
            y=audio,
            sr=44100,
            hop_length=self.hop_length,
            n_chroma=12
        )
```

***

## Peak Detection

### Spectral Peak Extraction

```python
class PeakDetector:
    """
    Detects spectral peaks for landmark-based fingerprinting.
    """
    
    def __init__(
        self,
        neighborhood_size: Tuple[int, int] = (20, 20),
        threshold: float = 0.1,
        max_peaks_per_frame: int = 5
    ):
        self.neighborhood_size = neighborhood_size
        self.threshold = threshold
        self.max_peaks_per_frame = max_peaks_per_frame
    
    def detect_peaks(
        self, 
        spectrogram: np.ndarray
    ) -> List[Tuple[int, int, float]]:
        """
        Detect local maxima in spectrogram.
        
        Returns:
            List of (time_idx, freq_idx, magnitude) tuples
        """
        from scipy.ndimage import maximum_filter
        
        # Apply local maximum filter
        local_max = maximum_filter(
            spectrogram, 
            size=self.neighborhood_size
        )
        
        # Find peaks (local maxima above threshold)
        peaks_mask = (spectrogram == local_max) & (spectrogram > self.threshold)
        
        # Extract peak coordinates
        peak_coords = np.argwhere(peaks_mask)
        peak_values = spectrogram[peaks_mask]
        
        # Limit peaks per time frame
        peaks = []
        for t in range(spectrogram.shape[1]):
            frame_peaks = [(f, t, spectrogram[f, t]) 
                          for f in range(spectrogram.shape[0])
                          if peaks_mask[f, t]]
            
            # Sort by magnitude, keep top k
            frame_peaks.sort(key=lambda x: -x[2])
            peaks.extend(frame_peaks[:self.max_peaks_per_frame])
        
        return peaks
    
    def create_constellation(
        self,
        peaks: List[Tuple[int, int, float]],
        fan_out: int = 15,
        time_delta_max: int = 200,
        freq_delta_max: int = 100
    ) -> List[Tuple]:
        """
        Create peak pairs (constellation) for Shazam-style matching.
        
        Returns:
            List of (anchor_time, anchor_freq, target_time, target_freq, time_delta)
        """
        constellations = []
        peaks_sorted = sorted(peaks, key=lambda p: p[1])  # Sort by time
        
        for i, anchor in enumerate(peaks_sorted):
            anchor_freq, anchor_time, _ = anchor
            
            # Find target peaks within range
            targets = []
            for j in range(i + 1, len(peaks_sorted)):
                target_freq, target_time, _ = peaks_sorted[j]
                
                time_delta = target_time - anchor_time
                if time_delta > time_delta_max:
                    break
                
                freq_delta = abs(target_freq - anchor_freq)
                if freq_delta <= freq_delta_max:
                    targets.append((target_freq, target_time, time_delta))
            
            # Select fan_out targets
            for target in targets[:fan_out]:
                target_freq, target_time, time_delta = target
                constellations.append((
                    anchor_time, anchor_freq,
                    target_time, target_freq,
                    time_delta
                ))
        
        return constellations
```

***

## Feature Extraction

### Chroma Features

```python
class ChromaFeatureExtractor:
    """
    Extract chroma-based features for music identification.
    """
    
    def __init__(self, hop_length: int = 512, n_chroma: int = 12):
        self.hop_length = hop_length
        self.n_chroma = n_chroma
    
    def extract(self, audio: np.ndarray, sr: int = 44100) -> np.ndarray:
        """
        Extract chroma features.
        
        Returns:
            Chroma matrix of shape (12, n_frames)
        """
        # Use CQT-based chroma for better frequency resolution
        chroma = librosa.feature.chroma_cqt(
            y=audio,
            sr=sr,
            hop_length=self.hop_length,
            n_chroma=self.n_chroma,
            norm=2  # L2 normalization per frame
        )
        
        return chroma
    
    def chroma_to_subfingerprint(
        self, 
        chroma: np.ndarray,
        window_size: int = 16
    ) -> np.ndarray:
        """
        Convert chroma to binary subfingerprints (Chromaprint-style).
        """
        n_frames = chroma.shape[1]
        n_subfingerprints = n_frames - window_size + 1
        
        subfingerprints = np.zeros(n_subfingerprints, dtype=np.uint32)
        
        for i in range(n_subfingerprints):
            window = chroma[:, i:i + window_size]
            
            # Apply learned filters (simplified)
            # In Chromaprint, 16 trained classifiers are used
            bits = self._apply_filters(window)
            subfingerprints[i] = bits
        
        return subfingerprints
    
    def _apply_filters(self, window: np.ndarray) -> np.uint32:
        """
        Apply binary classification filters to chroma window.
        """
        # Simplified version - real Chromaprint uses trained filters
        result = np.uint32(0)
        
        for i in range(32):
            # Compare random pairs of chroma bins across time
            idx1 = (i * 7) % 12
            idx2 = (i * 11) % 12
            t1 = (i * 3) % window.shape[1]
            t2 = (i * 5) % window.shape[1]
            
            if window[idx1, t1] > window[idx2, t2]:
                result |= (1 << i)
        
        return result
```

### Mel-Frequency Features

```python
class MelFeatureExtractor:
    """
    Extract mel-frequency features for neural fingerprinting.
    """
    
    def __init__(
        self,
        n_mels: int = 128,
        n_fft: int = 2048,
        hop_length: int = 512,
        fmin: float = 20.0,
        fmax: float = 20000.0
    ):
        self.n_mels = n_mels
        self.n_fft = n_fft
        self.hop_length = hop_length
        self.fmin = fmin
        self.fmax = fmax
    
    def extract(
        self, 
        audio: np.ndarray, 
        sr: int = 44100
    ) -> np.ndarray:
        """
        Extract log mel spectrogram.
        
        Returns:
            Log mel spectrogram of shape (n_mels, n_frames)
        """
        mel_spec = librosa.feature.melspectrogram(
            y=audio,
            sr=sr,
            n_fft=self.n_fft,
            hop_length=self.hop_length,
            n_mels=self.n_mels,
            fmin=self.fmin,
            fmax=self.fmax,
            power=2.0
        )
        
        # Convert to log scale
        log_mel = librosa.power_to_db(mel_spec, ref=np.max, top_db=80)
        
        # Normalize to [0, 1]
        log_mel = (log_mel + 80) / 80
        
        return log_mel
    
    def segment(
        self,
        features: np.ndarray,
        segment_length: int = 128,
        hop_length: int = 64
    ) -> np.ndarray:
        """
        Segment features into fixed-length windows.
        
        Returns:
            Array of shape (n_segments, n_mels, segment_length)
        """
        n_frames = features.shape[1]
        n_segments = (n_frames - segment_length) // hop_length + 1
        
        segments = np.zeros((n_segments, features.shape[0], segment_length))
        
        for i in range(n_segments):
            start = i * hop_length
            segments[i] = features[:, start:start + segment_length]
        
        return segments
```

***

## Configuration Reference

### Default Processing Parameters

```yaml
preprocessing:
  sample_rate: 44100
  channels: 1
  loudness_target_lufs: -23.0
  trim_silence: true
  silence_threshold_db: -60.0

spectrogram:
  n_fft: 2048
  hop_length: 512
  window: "hann"
  center: true
  pad_mode: "reflect"

mel_spectrogram:
  n_mels: 128
  fmin: 20.0
  fmax: 20000.0
  power: 2.0

peak_detection:
  neighborhood_size: [20, 20]
  threshold: 0.1
  max_peaks_per_frame: 5

constellation:
  fan_out: 15
  time_delta_max: 200
  freq_delta_max: 100
```

{% hint style="info" %}
**Processing Latency**: The complete spectral analysis pipeline processes a 3-minute audio file in approximately 150ms on modern hardware (Intel i7/AMD Ryzen 7 or better).
{% endhint %}
