---
description: RESTful API and SDK Integration Guide
---

# API Overview

## Base URLs

| Environment | Base URL | Rate Limit |
|-------------|----------|------------|
| Production | `https://api.inciria.org/v1` | Tier-based |
| Staging | `https://api-staging.inciria.org/v1` | 100 req/min |
| Sandbox | `https://api-sandbox.inciria.org/v1` | 1000 req/min |

## Authentication

All API requests require authentication via API key or JWT token.

### API Key Authentication

```bash
curl -X GET "https://api.inciria.org/v1/copyright/12345" \
  -H "X-API-Key: ink_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

### JWT Authentication (OAuth 2.0)

```bash
# 1. Exchange credentials for token
curl -X POST "https://api.inciria.org/v1/auth/token" \
  -H "Content-Type: application/json" \
  -d '{
    "client_id": "your_client_id",
    "client_secret": "your_client_secret",
    "grant_type": "client_credentials"
  }'

# Response
{
  "access_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 3600
}

# 2. Use token in requests
curl -X GET "https://api.inciria.org/v1/copyright/12345" \
  -H "Authorization: Bearer eyJhbGciOiJSUzI1NiIs..."
```

***

## Rate Limits

### Tier Configuration

| Tier | Requests/min | Requests/day | Registrations/day | Monthly |
|------|--------------|--------------|-------------------|---------|
| Free | 60 | 1,000 | 10 | $0 |
| Developer | 300 | 10,000 | 100 | $49 |
| Professional | 1,000 | 100,000 | 1,000 | $299 |
| Enterprise | 10,000 | Unlimited | Unlimited | Custom |

### Rate Limit Headers

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1705320060
```

### Rate Limit Exceeded Response

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Please retry after 45 seconds.",
    "retry_after": 45
  }
}
```

***

## Response Format

### Success Response

```json
{
  "success": true,
  "data": {
    // Response payload
  },
  "meta": {
    "request_id": "req_abc123",
    "timestamp": "2025-01-15T12:00:00Z",
    "processing_time_ms": 142
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid fingerprint hash format",
    "details": {
      "field": "fingerprint_hash",
      "constraint": "Must be 66 characters (0x + 64 hex)"
    }
  },
  "meta": {
    "request_id": "req_xyz789",
    "timestamp": "2025-01-15T12:00:00Z"
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Invalid request parameters |
| `AUTHENTICATION_ERROR` | 401 | Invalid or missing credentials |
| `AUTHORIZATION_ERROR` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `DUPLICATE_ERROR` | 409 | Fingerprint already registered |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |
| `SERVICE_UNAVAILABLE` | 503 | Temporary unavailability |

***

## API Endpoints Overview

### Copyright Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/copyright/register` | Register new copyright |
| `POST` | `/copyright/register/batch` | Batch registration |
| `GET` | `/copyright/{id}` | Get copyright details |
| `GET` | `/copyright/by-hash/{hash}` | Lookup by fingerprint hash |
| `POST` | `/copyright/{id}/transfer` | Transfer ownership |

### Verification

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/verify/audio` | Verify audio file |
| `POST` | `/verify/fingerprint` | Verify fingerprint hash |
| `GET` | `/verify/proof/{id}` | Get verification proof |

### Fingerprinting

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/fingerprint/generate` | Generate fingerprint |
| `POST` | `/fingerprint/compare` | Compare two fingerprints |

### Royalties

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/royalty/{id}/configure` | Configure royalty split |
| `POST` | `/royalty/{id}/distribute` | Distribute royalties |
| `GET` | `/royalty/claimable` | Get claimable amounts |
| `POST` | `/royalty/claim` | Claim royalties |

***

## Webhooks

### Event Types

| Event | Description |
|-------|-------------|
| `copyright.registered` | New copyright registered |
| `copyright.transferred` | Ownership transferred |
| `copyright.disputed` | Dispute filed |
| `dispute.resolved` | Dispute resolved |
| `royalty.distributed` | Royalties distributed |
| `verification.completed` | Verification finished |

### Webhook Payload

```json
{
  "id": "evt_abc123",
  "type": "copyright.registered",
  "created_at": "2025-01-15T12:00:00Z",
  "data": {
    "copyright_id": "12345",
    "token_id": "12345",
    "fingerprint_hash": "0x...",
    "owner": "0x742d35...",
    "arweave_tx": "abc123...",
    "ethereum_tx": "0xdef456..."
  }
}
```

### Webhook Signature Verification

```typescript
import crypto from 'crypto';

function verifyWebhookSignature(
  payload: string,
  signature: string,
  secret: string
): boolean {
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');
  
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(`sha256=${expectedSignature}`)
  );
}

// Express middleware
app.post('/webhook', (req, res) => {
  const signature = req.headers['x-inciria-signature'];
  const payload = JSON.stringify(req.body);
  
  if (!verifyWebhookSignature(payload, signature, WEBHOOK_SECRET)) {
    return res.status(401).send('Invalid signature');
  }
  
  // Process webhook
  const event = req.body;
  switch (event.type) {
    case 'copyright.registered':
      handleCopyrightRegistered(event.data);
      break;
    // ...
  }
  
  res.status(200).send('OK');
});
```

***

## SDK Quick Start

### TypeScript/JavaScript

```bash
npm install @inciria/sdk
```

```typescript
import { InciriaClient } from '@inciria/sdk';

// Initialize client
const client = new InciriaClient({
  apiKey: 'ink_live_xxx',
  network: 'mainnet'  // or 'testnet'
});

// Register copyright
const result = await client.copyright.register({
  audioFile: fs.readFileSync('song.mp3'),
  metadata: {
    title: 'My Song',
    artist: 'Artist Name',
    isrc: 'USRC17607839'
  }
});

console.log('Copyright ID:', result.copyrightId);
console.log('Token ID:', result.tokenId);
console.log('Arweave TX:', result.arweaveTxId);
console.log('Ethereum TX:', result.ethereumTx);

// Verify audio
const verification = await client.verify.audio({
  audioFile: fs.readFileSync('unknown_song.mp3'),
  threshold: 0.85
});

if (verification.matches.length > 0) {
  console.log('Match found:', verification.matches[0]);
}
```

### Python

```bash
pip install inciria-sdk
```

```python
from inciria import InciriaClient

# Initialize client
client = InciriaClient(
    api_key='ink_live_xxx',
    network='mainnet'
)

# Register copyright
with open('song.mp3', 'rb') as f:
    result = client.copyright.register(
        audio_file=f,
        metadata={
            'title': 'My Song',
            'artist': 'Artist Name',
            'isrc': 'USRC17607839'
        }
    )

print(f"Copyright ID: {result.copyright_id}")
print(f"Token ID: {result.token_id}")

# Verify audio
with open('unknown_song.mp3', 'rb') as f:
    verification = client.verify.audio(
        audio_file=f,
        threshold=0.85
    )

for match in verification.matches:
    print(f"Match: {match.copyright_id} (score: {match.similarity})")
```

***

## Pagination

### Cursor-Based Pagination

```bash
# First page
GET /v1/copyright?limit=20

# Response includes cursor
{
  "data": [...],
  "pagination": {
    "has_more": true,
    "next_cursor": "eyJpZCI6MTIzNDV9"
  }
}

# Next page
GET /v1/copyright?limit=20&cursor=eyJpZCI6MTIzNDV9
```

### Pagination Parameters

| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| `limit` | integer | 20 | 100 | Items per page |
| `cursor` | string | - | - | Pagination cursor |
| `order` | string | `desc` | - | Sort order (`asc`/`desc`) |

***

## Idempotency

For mutation operations, include an idempotency key to safely retry requests:

```bash
curl -X POST "https://api.inciria.org/v1/copyright/register" \
  -H "X-API-Key: ink_live_xxx" \
  -H "Idempotency-Key: unique-request-id-12345" \
  -H "Content-Type: multipart/form-data" \
  -F "audio=@song.mp3"
```

- Keys are valid for 24 hours
- Repeated requests with same key return cached response
- Keys must be unique per distinct operation

{% hint style="info" %}
**Best Practice**: Use UUIDs or timestamp-based unique identifiers for idempotency keys to ensure uniqueness across your application.
{% endhint %}
