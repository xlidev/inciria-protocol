---
description: Real-time Event Notifications via Webhooks
---

# Webhooks

## Overview

Webhooks allow your application to receive real-time notifications when events occur in the INCIRIA system. Instead of polling for changes, your server receives HTTP POST requests with event data.

## Configuration

### Creating a Webhook Endpoint

```bash
curl -X POST https://api.inciria.org/v1/webhooks \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-server.com/webhooks/inciria",
    "events": ["copyright.registered", "verification.match"],
    "secret": "your_webhook_secret"
  }'
```

**Response:**

```json
{
  "success": true,
  "data": {
    "webhook_id": "wh_abc123",
    "url": "https://your-server.com/webhooks/inciria",
    "events": ["copyright.registered", "verification.match"],
    "status": "active",
    "created_at": 1705320000
  }
}
```

## Event Types

| Event | Description | Trigger |
|-------|-------------|---------|
| `copyright.registered` | New copyright registered | Registration confirmed on-chain |
| `copyright.transferred` | Ownership changed | Transfer transaction confirmed |
| `copyright.disputed` | Dispute filed | Dispute submitted on-chain |
| `copyright.resolved` | Dispute resolved | Arbitration complete |
| `verification.match` | Match found during verification | Async verification complete |
| `verification.complete` | Verification finished | No matches found |
| `royalty.distributed` | Royalties sent | Distribution transaction confirmed |
| `royalty.claimed` | Royalties claimed | Claim transaction confirmed |

## Webhook Payload Format

### Common Structure

```json
{
  "id": "evt_xyz789",
  "type": "copyright.registered",
  "api_version": "2025-01-01",
  "created": 1705320000,
  "data": {
    // Event-specific data
  }
}
```

### copyright.registered

```json
{
  "id": "evt_xyz789",
  "type": "copyright.registered",
  "api_version": "2025-01-01",
  "created": 1705320000,
  "data": {
    "copyright_id": "12345",
    "token_id": "12345",
    "fingerprint_hash": "0x8b3c4d5e...",
    "owner": "0x742d35Cc6634C0532925a3b844Bc9e7595f...",
    "arweave_tx_id": "abc123def456...",
    "ethereum_tx_hash": "0xabc123...",
    "block_number": 178234567,
    "metadata": {
      "title": "My Song",
      "artist": "Artist Name",
      "isrc": "USRC17607839"
    }
  }
}
```

### copyright.transferred

```json
{
  "id": "evt_xyz790",
  "type": "copyright.transferred",
  "api_version": "2025-01-01",
  "created": 1705320100,
  "data": {
    "copyright_id": "12345",
    "token_id": "12345",
    "from_address": "0x742d35...",
    "to_address": "0x8a9b0c...",
    "ethereum_tx_hash": "0xdef456...",
    "block_number": 178234600
  }
}
```

### verification.match

```json
{
  "id": "evt_xyz791",
  "type": "verification.match",
  "api_version": "2025-01-01",
  "created": 1705320200,
  "data": {
    "verification_id": "ver_abc123",
    "query_fingerprint": "0x9f8e7d...",
    "matches": [
      {
        "copyright_id": "12345",
        "similarity_score": 0.97,
        "match_type": "exact",
        "owner": "0x742d35...",
        "metadata": {
          "title": "Original Song",
          "artist": "Original Artist"
        }
      }
    ]
  }
}
```

### royalty.distributed

```json
{
  "id": "evt_xyz792",
  "type": "royalty.distributed",
  "api_version": "2025-01-01",
  "created": 1705320300,
  "data": {
    "copyright_id": "12345",
    "distribution_id": "dist_xyz",
    "total_amount": "1000000000000000000",
    "token": "0x0000000000000000000000000000000000000000",
    "recipients": [
      {
        "address": "0x111...",
        "amount": "500000000000000000",
        "share_bps": 5000
      },
      {
        "address": "0x222...",
        "amount": "500000000000000000",
        "share_bps": 5000
      }
    ],
    "ethereum_tx_hash": "0xghi789..."
  }
}
```

## Signature Verification

All webhook requests include a signature in the `X-Inciria-Signature` header. **Always verify this signature** to ensure the webhook is from INCIRIA.

### Signature Format

```
X-Inciria-Signature: t=1705320000,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd
```

### Verification Algorithm

```typescript
import crypto from 'crypto';

interface WebhookVerificationResult {
  valid: boolean;
  timestamp: number;
  age: number;
}

function verifyWebhookSignature(
  payload: string,
  signature: string,
  secret: string,
  tolerance: number = 300  // 5 minutes
): WebhookVerificationResult {
  // Parse signature header
  const parts = signature.split(',');
  const timestamp = parseInt(parts[0].split('=')[1]);
  const receivedSignature = parts[1].split('=')[1];
  
  // Check timestamp tolerance
  const now = Math.floor(Date.now() / 1000);
  const age = now - timestamp;
  
  if (age > tolerance) {
    return { valid: false, timestamp, age };
  }
  
  // Compute expected signature
  const signedPayload = `${timestamp}.${payload}`;
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(signedPayload)
    .digest('hex');
  
  // Constant-time comparison
  const valid = crypto.timingSafeEqual(
    Buffer.from(receivedSignature),
    Buffer.from(expectedSignature)
  );
  
  return { valid, timestamp, age };
}
```

### Python Implementation

```python
import hmac
import hashlib
import time

def verify_webhook_signature(
    payload: str,
    signature: str,
    secret: str,
    tolerance: int = 300
) -> dict:
    # Parse signature header
    parts = dict(p.split('=') for p in signature.split(','))
    timestamp = int(parts['t'])
    received_sig = parts['v1']
    
    # Check timestamp
    now = int(time.time())
    age = now - timestamp
    
    if age > tolerance:
        return {'valid': False, 'timestamp': timestamp, 'age': age}
    
    # Compute expected signature
    signed_payload = f"{timestamp}.{payload}"
    expected_sig = hmac.new(
        secret.encode(),
        signed_payload.encode(),
        hashlib.sha256
    ).hexdigest()
    
    # Constant-time comparison
    valid = hmac.compare_digest(received_sig, expected_sig)
    
    return {'valid': valid, 'timestamp': timestamp, 'age': age}
```

## Endpoint Requirements

Your webhook endpoint must:

1. **Return 2xx status** within 30 seconds
2. **Be publicly accessible** (no authentication required)
3. **Use HTTPS** (required for production)
4. **Handle retries** (see retry policy below)

### Example Express.js Endpoint

```typescript
import express from 'express';

const app = express();
app.use(express.raw({ type: 'application/json' }));

app.post('/webhooks/inciria', (req, res) => {
  const signature = req.headers['x-inciria-signature'] as string;
  const payload = req.body.toString();
  
  // Verify signature
  const verification = verifyWebhookSignature(
    payload,
    signature,
    process.env.WEBHOOK_SECRET
  );
  
  if (!verification.valid) {
    console.error('Invalid webhook signature');
    return res.status(401).send('Invalid signature');
  }
  
  // Parse event
  const event = JSON.parse(payload);
  
  // Handle event
  switch (event.type) {
    case 'copyright.registered':
      handleCopyrightRegistered(event.data);
      break;
    case 'verification.match':
      handleVerificationMatch(event.data);
      break;
    default:
      console.log('Unhandled event type:', event.type);
  }
  
  // Acknowledge receipt
  res.status(200).json({ received: true });
});
```

## Retry Policy

Failed webhook deliveries are retried with exponential backoff:

| Attempt | Delay | Total Time |
|---------|-------|------------|
| 1 | Immediate | 0 |
| 2 | 1 minute | 1 min |
| 3 | 5 minutes | 6 min |
| 4 | 30 minutes | 36 min |
| 5 | 2 hours | ~2.5 hours |
| 6 | 8 hours | ~10.5 hours |
| 7 | 24 hours | ~34.5 hours |

After 7 failed attempts, the webhook is marked as failed and no further retries are attempted.

## Testing Webhooks

### Test Endpoint

Send test events to verify your endpoint:

```bash
curl -X POST https://api.inciria.org/v1/webhooks/wh_abc123/test \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "copyright.registered"
  }'
```

### Local Development

Use [ngrok](https://ngrok.com) or similar tools to expose your local server:

```bash
# Start ngrok
ngrok http 3000

# Use the ngrok URL for your webhook
https://abc123.ngrok.io/webhooks/inciria
```

{% hint style="warning" %}
**Security**: Never log or expose your webhook secret. Rotate secrets immediately if compromised.
{% endhint %}
