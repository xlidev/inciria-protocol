---
description: SDK Installation and Integration Guide
---

# SDK Integration

## Overview

INCIRIA provides official SDKs for TypeScript/JavaScript and Python, with community-maintained SDKs for Go, Rust, and Java.

## TypeScript/JavaScript SDK

### Installation

```bash
# npm
npm install @inciria/sdk

# yarn
yarn add @inciria/sdk

# pnpm
pnpm add @inciria/sdk
```

### Configuration

```typescript
import { InciriaClient, Networks } from '@inciria/sdk';

// Basic configuration
const client = new InciriaClient({
  apiKey: process.env.INCIRIA_API_KEY,
  network: Networks.MAINNET
});

// Advanced configuration
const client = new InciriaClient({
  apiKey: process.env.INCIRIA_API_KEY,
  network: Networks.MAINNET,
  options: {
    timeout: 30000,
    retries: 3,
    baseUrl: 'https://api.inciria.org/v1',
    signer: wallet,  // Optional: for on-chain interactions
    ipfsGateway: 'https://gateway.pinata.cloud',
    arweaveGateway: 'https://arweave.net'
  }
});
```

### Copyright Registration

```typescript
// Register from file path
const result = await client.copyright.register({
  audioFile: './song.mp3',
  metadata: {
    title: 'My Original Song',
    artist: 'Artist Name',
    album: 'Album Title',
    isrc: 'USRC17607839',
    iswc: 'T-010.123.456-7',
    releaseDate: '2025-01-15',
    genre: 'Electronic',
    writers: ['Writer 1', 'Writer 2'],
    publishers: ['Publisher Inc.']
  }
});

console.log('Registration successful!');
console.log('Copyright ID:', result.copyrightId);
console.log('Token ID:', result.tokenId);
console.log('Fingerprint Hash:', result.fingerprintHash);
console.log('Arweave TX:', result.arweaveTxId);
console.log('Ethereum TX:', result.ethereumTxHash);

// Register from Buffer
const audioBuffer = fs.readFileSync('./song.mp3');
const result = await client.copyright.register({
  audioBuffer,
  filename: 'song.mp3',
  metadata: { ... }
});

// Register from URL
const result = await client.copyright.register({
  audioUrl: 'https://example.com/song.mp3',
  metadata: { ... }
});
```

### Batch Registration

```typescript
const tracks = [
  { audioFile: './track1.mp3', metadata: { title: 'Track 1', ... } },
  { audioFile: './track2.mp3', metadata: { title: 'Track 2', ... } },
  { audioFile: './track3.mp3', metadata: { title: 'Track 3', ... } }
];

const results = await client.copyright.registerBatch(tracks, {
  onProgress: (completed, total) => {
    console.log(`Progress: ${completed}/${total}`);
  }
});

results.forEach((r, i) => {
  if (r.success) {
    console.log(`Track ${i + 1}: ${r.copyrightId}`);
  } else {
    console.error(`Track ${i + 1} failed: ${r.error}`);
  }
});
```

### Verification

```typescript
// Verify audio file
const verification = await client.copyright.verify({
  audioFile: './unknown.mp3',
  options: {
    threshold: 0.85,
    maxResults: 10,
    includeCoverDetection: true
  }
});

if (verification.matches.length > 0) {
  verification.matches.forEach(match => {
    console.log(`Match: ${match.copyrightId}`);
    console.log(`  Similarity: ${match.similarity}%`);
    console.log(`  Type: ${match.matchType}`);
    console.log(`  Owner: ${match.owner}`);
  });
} else {
  console.log('No matches found');
}

// Verify by fingerprint hash
const result = await client.copyright.verifyHash(
  '0x8b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c...'
);
```

### Fingerprint Generation

```typescript
// Generate fingerprint without registration
const fingerprint = await client.fingerprint.generate({
  audioFile: './song.mp3'
});

console.log('Composite Hash:', fingerprint.compositeHash);
console.log('Chromaprint:', fingerprint.chromaprint);
console.log('PeakNetFP:', fingerprint.peaknetfp);
console.log('Duration:', fingerprint.metadata.durationMs);

// Compare two fingerprints
const similarity = await client.fingerprint.compare(
  fingerprint1.compositeHash,
  fingerprint2.compositeHash
);

console.log('Similarity:', similarity.overall);
console.log('Match Type:', similarity.matchType);
```

### Royalty Management

```typescript
// Configure royalties
await client.royalty.configure(copyrightId, {
  recipients: [
    { address: '0x111...', share: 5000, role: 'artist' },
    { address: '0x222...', share: 3000, role: 'producer' },
    { address: '0x333...', share: 2000, role: 'label' }
  ],
  lock: false  // Set to true to make permanent
});

// Distribute royalties
const distribution = await client.royalty.distribute(copyrightId, {
  amount: ethers.parseEther('1.0'),
  token: '0x0000000000000000000000000000000000000000'  // ETH
});

// Check claimable balance
const balance = await client.royalty.getClaimable('0x111...');
console.log('Claimable ETH:', ethers.formatEther(balance.eth));

// Claim royalties
await client.royalty.claim();
```

### Event Listeners

```typescript
// Listen for registration events
client.on('copyright.registered', (event) => {
  console.log('New registration:', event.copyrightId);
});

// Listen for matches (during verification)
client.on('verification.match', (event) => {
  console.log('Match found:', event.similarity);
});

// Start listening
await client.startListening();

// Stop when done
await client.stopListening();
```

***

## Python SDK

### Installation

```bash
pip install inciria-sdk
```

### Configuration

```python
from inciria import InciriaClient, Networks

# Basic configuration
client = InciriaClient(
    api_key=os.environ['INCIRIA_API_KEY'],
    network=Networks.MAINNET
)

# Advanced configuration
client = InciriaClient(
    api_key=os.environ['INCIRIA_API_KEY'],
    network=Networks.MAINNET,
    timeout=30,
    retries=3,
    signer=wallet  # Optional: web3 account for on-chain interactions
)
```

### Copyright Registration

```python
# Register from file path
result = client.copyright.register(
    audio_file='./song.mp3',
    metadata={
        'title': 'My Original Song',
        'artist': 'Artist Name',
        'isrc': 'USRC17607839'
    }
)

print(f"Copyright ID: {result.copyright_id}")
print(f"Token ID: {result.token_id}")
print(f"TX Hash: {result.ethereum_tx_hash}")

# Register from bytes
with open('./song.mp3', 'rb') as f:
    audio_data = f.read()

result = client.copyright.register(
    audio_bytes=audio_data,
    filename='song.mp3',
    metadata={'title': 'My Song', ...}
)

# Async registration
import asyncio

async def register_async():
    result = await client.copyright.register_async(
        audio_file='./song.mp3',
        metadata={'title': 'My Song', ...}
    )
    return result

result = asyncio.run(register_async())
```

### Verification

```python
# Verify audio file
verification = client.copyright.verify(
    audio_file='./unknown.mp3',
    threshold=0.85,
    max_results=10
)

for match in verification.matches:
    print(f"Match: {match.copyright_id}")
    print(f"  Similarity: {match.similarity}")
    print(f"  Type: {match.match_type}")
    print(f"  Owner: {match.owner}")
```

### Batch Operations

```python
# Batch registration
tracks = [
    {'audio_file': './track1.mp3', 'metadata': {'title': 'Track 1'}},
    {'audio_file': './track2.mp3', 'metadata': {'title': 'Track 2'}},
    {'audio_file': './track3.mp3', 'metadata': {'title': 'Track 3'}}
]

results = client.copyright.register_batch(
    tracks,
    on_progress=lambda completed, total: print(f"{completed}/{total}")
)

for i, result in enumerate(results):
    if result.success:
        print(f"Track {i+1}: {result.copyright_id}")
    else:
        print(f"Track {i+1} failed: {result.error}")
```

***

## CLI Tool

### Installation

```bash
npm install -g @inciria/cli
```

### Usage

```bash
# Set API key
export INCIRIA_API_KEY=your_api_key

# Register copyright
inciria register ./song.mp3 --title "My Song" --artist "Artist Name"

# Batch register
inciria register ./album/*.mp3 --metadata ./metadata.json

# Verify audio
inciria verify ./unknown.mp3 --threshold 0.85

# Get copyright details
inciria get 12345

# Configure royalties
inciria royalty configure 12345 \
  --recipient 0x111...:50 \
  --recipient 0x222...:30 \
  --recipient 0x333...:20

# Export proof package
inciria proof 12345 --output ./proof.json
```

***

## Error Handling

### TypeScript

```typescript
import { InciriaError, ErrorCodes } from '@inciria/sdk';

try {
  const result = await client.copyright.register({ ... });
} catch (error) {
  if (error instanceof InciriaError) {
    switch (error.code) {
      case ErrorCodes.FINGERPRINT_DUPLICATE:
        console.log('Already registered:', error.details.existingId);
        break;
      case ErrorCodes.RATE_LIMIT_EXCEEDED:
        console.log('Rate limited, retry after:', error.retryAfter);
        break;
      case ErrorCodes.INSUFFICIENT_BALANCE:
        console.log('Need more credits or ETH');
        break;
      default:
        console.error('Error:', error.message);
    }
  }
}
```

### Python

```python
from inciria import InciriaError, ErrorCodes

try:
    result = client.copyright.register(...)
except InciriaError as e:
    if e.code == ErrorCodes.FINGERPRINT_DUPLICATE:
        print(f"Already registered: {e.details['existing_id']}")
    elif e.code == ErrorCodes.RATE_LIMIT_EXCEEDED:
        print(f"Rate limited, retry after: {e.retry_after}")
    else:
        print(f"Error: {e.message}")
```

{% hint style="success" %}
**Type Safety**: Both TypeScript and Python SDKs include full type definitions for IDE autocompletion and type checking.
{% endhint %}
