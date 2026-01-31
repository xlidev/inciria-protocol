---
description: Cryptographic Timestamping with OpenTimestamps and Bitcoin
---

# Timestamping Protocol

## Overview

INCIRIA uses a multi-layer timestamping approach combining blockchain confirmations at different levels to provide legally defensible proof of existence.

## Timestamp Hierarchy

```
┌─────────────────────────────────────────────────────────────────────┐
│                    TIMESTAMP EVIDENCE CHAIN                          │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ LAYER 1: ARBITRUM L2 TIMESTAMP                                      │
│ • Immediate: ~15 seconds                                            │
│ • Provides: Block number, timestamp, transaction hash               │
│ • Strength: Application-level proof                                 │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ LAYER 2: ETHEREUM L1 ANCHOR                                         │
│ • Delay: Weekly batch (or sooner with enough registrations)         │
│ • Provides: L1 block number, Merkle root, inclusion proof           │
│ • Strength: Ethereum consensus security ($50M+ daily)               │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ LAYER 3: BITCOIN OPENTIMESTAMPS                                     │
│ • Delay: ~1 hour after L1 anchor                                    │
│ • Provides: Bitcoin block height, OTS proof, Merkle path            │
│ • Strength: Bitcoin PoW security ($30M+ daily), 15+ year history    │
└─────────────────────────────────────────────────────────────────────┘
```

## OpenTimestamps Integration

### How OpenTimestamps Works

OpenTimestamps aggregates many timestamps into a single Bitcoin transaction:

```
Individual Timestamps    Aggregation Tree         Bitcoin
       │                      │                      │
   Hash A ──┐                 │                      │
   Hash B ──┼──► Aggregator ──┼──► Merkle Tree ──► OP_RETURN
   Hash C ──┼──► (Calendar)   │                      │
   Hash D ──┘                 │                      │
       │                      │                      │
   Hashes submitted      Combined into          Single tx
   to calendar           single tree            on Bitcoin
```

### Implementation

```typescript
import { OpenTimestamps, Timestamp, Ops } from 'opentimestamps';

class TimestampService {
  private calendarUrls = [
    'https://a.pool.opentimestamps.org',
    'https://b.pool.opentimestamps.org',
    'https://alice.btc.calendar.opentimestamps.org',
    'https://bob.btc.calendar.opentimestamps.org'
  ];
  
  /**
   * Create timestamp for data
   */
  async createTimestamp(data: Buffer): Promise<TimestampResult> {
    // 1. Hash the data
    const hash = crypto.createHash('sha256').update(data).digest();
    
    // 2. Create detached timestamp
    const timestamp = new Timestamp(hash);
    
    // 3. Submit to multiple calendars for redundancy
    const submissions = await Promise.allSettled(
      this.calendarUrls.map(url => 
        OpenTimestamps.submitToCalendar(timestamp, url)
      )
    );
    
    // 4. Return incomplete timestamp (will be upgraded later)
    const proofBuffer = timestamp.serializeToBytes();
    
    return {
      hash: hash.toString('hex'),
      proof: Buffer.from(proofBuffer).toString('base64'),
      status: 'pending',
      submittedAt: Date.now(),
      calendars: submissions.filter(s => s.status === 'fulfilled').length
    };
  }
  
  /**
   * Upgrade pending timestamp with Bitcoin confirmation
   */
  async upgradeTimestamp(proof: string): Promise<UpgradeResult> {
    const proofBuffer = Buffer.from(proof, 'base64');
    const timestamp = Timestamp.deserialize(proofBuffer);
    
    // Check if already upgraded
    if (this.hasAttestation(timestamp, 'bitcoin')) {
      return { upgraded: true, proof };
    }
    
    // Try to upgrade via calendars
    await OpenTimestamps.upgrade(timestamp, this.calendarUrls);
    
    // Check for Bitcoin attestation
    const btcAttestation = this.getBitcoinAttestation(timestamp);
    
    if (btcAttestation) {
      return {
        upgraded: true,
        proof: Buffer.from(timestamp.serializeToBytes()).toString('base64'),
        bitcoin: {
          blockHeight: btcAttestation.blockHeight,
          txId: btcAttestation.txId,
          confirmedAt: btcAttestation.time
        }
      };
    }
    
    return { upgraded: false, proof };
  }
  
  /**
   * Verify a timestamp proof
   */
  async verifyTimestamp(
    data: Buffer,
    proof: string
  ): Promise<VerificationResult> {
    const proofBuffer = Buffer.from(proof, 'base64');
    const timestamp = Timestamp.deserialize(proofBuffer);
    
    // Verify hash matches
    const hash = crypto.createHash('sha256').update(data).digest();
    if (!timestamp.msg.equals(hash)) {
      return { valid: false, error: 'Hash mismatch' };
    }
    
    // Get attestations
    const attestations = [];
    
    // Check Bitcoin attestation
    const btcAttestation = this.getBitcoinAttestation(timestamp);
    if (btcAttestation) {
      // Verify against actual Bitcoin blockchain
      const verified = await this.verifyBitcoinAttestation(btcAttestation);
      attestations.push({
        type: 'bitcoin',
        blockHeight: btcAttestation.blockHeight,
        time: btcAttestation.time,
        verified
      });
    }
    
    return {
      valid: attestations.some(a => a.verified),
      attestations,
      earliestTime: Math.min(...attestations.map(a => a.time))
    };
  }
  
  private hasAttestation(timestamp: Timestamp, type: string): boolean {
    for (const [, attestation] of timestamp.allAttestations()) {
      if (type === 'bitcoin' && attestation.constructor.name === 'BitcoinBlockHeaderAttestation') {
        return true;
      }
    }
    return false;
  }
  
  private getBitcoinAttestation(timestamp: Timestamp): BitcoinAttestation | null {
    for (const [, attestation] of timestamp.allAttestations()) {
      if (attestation.constructor.name === 'BitcoinBlockHeaderAttestation') {
        return {
          blockHeight: attestation.height,
          time: attestation.time,
          txId: attestation.txId
        };
      }
    }
    return null;
  }
}
```

## Proof Structure

### Complete Timestamp Proof Package

```typescript
interface TimestampProofPackage {
  // Registration identifier
  copyrightId: string;
  tokenId: string;
  
  // Content being timestamped
  content: {
    fingerprintHash: string;
    metadataHash: string;
    arweaveTxId: string;
    owner: string;
  };
  
  // Layer 1: L2 (Arbitrum) proof
  l2Proof: {
    chainId: 42161;
    blockNumber: number;
    blockHash: string;
    transactionHash: string;
    transactionIndex: number;
    timestamp: number;  // Unix timestamp
    contractAddress: string;
    logIndex: number;
  };
  
  // Layer 2: L1 (Ethereum) anchor proof
  l1Proof: {
    chainId: 1;
    batchId: number;
    merkleRoot: string;
    merkleProof: string[];  // Proof path
    leafIndex: number;
    blockNumber: number;
    blockHash: string;
    transactionHash: string;
    timestamp: number;
  };
  
  // Layer 3: Bitcoin timestamp proof
  bitcoinProof: {
    otsProof: string;  // Base64 encoded OTS proof
    blockHeight: number;
    blockHash: string;
    merkleRoot: string;
    timestamp: number;  // Block timestamp
    txId: string;
  };
  
  // Proof metadata
  meta: {
    generatedAt: number;
    version: string;
    verificationUrl: string;
  };
}
```

### JSON Example

```json
{
  "copyrightId": "cr_abc123",
  "tokenId": "12345",
  "content": {
    "fingerprintHash": "0x8b3c9a2e7f1d4a6b...",
    "metadataHash": "0x9d2e4c6a8f0b2d4e...",
    "arweaveTxId": "aBcDeFgHiJkLmNoP...",
    "owner": "0x742d35Cc6634C0532925a3b844Bc9e7595f..."
  },
  "l2Proof": {
    "chainId": 42161,
    "blockNumber": 178234567,
    "blockHash": "0xabc...",
    "transactionHash": "0xdef...",
    "transactionIndex": 42,
    "timestamp": 1705320000,
    "contractAddress": "0x...",
    "logIndex": 3
  },
  "l1Proof": {
    "chainId": 1,
    "batchId": 42,
    "merkleRoot": "0x123...",
    "merkleProof": ["0xaaa...", "0xbbb...", "0xccc..."],
    "leafIndex": 1234,
    "blockNumber": 19234567,
    "blockHash": "0xghi...",
    "transactionHash": "0xjkl...",
    "timestamp": 1705406400
  },
  "bitcoinProof": {
    "otsProof": "AQh2aG...(base64)...",
    "blockHeight": 876543,
    "blockHash": "000000000000000000...",
    "merkleRoot": "abc123...",
    "timestamp": 1705410000,
    "txId": "def456..."
  },
  "meta": {
    "generatedAt": 1705500000,
    "version": "1.0.0",
    "verificationUrl": "https://verify.inciria.org/cr_abc123"
  }
}
```

## Verification Process

```typescript
async function verifyTimestampProof(
  proof: TimestampProofPackage
): Promise<VerificationResult> {
  const results = {
    l2: false,
    l1: false,
    bitcoin: false,
    errors: []
  };
  
  // 1. Verify L2 (Arbitrum) proof
  try {
    const l2Provider = new ethers.JsonRpcProvider(ARBITRUM_RPC);
    const tx = await l2Provider.getTransactionReceipt(proof.l2Proof.transactionHash);
    
    results.l2 = (
      tx.blockNumber === proof.l2Proof.blockNumber &&
      tx.blockHash === proof.l2Proof.blockHash
    );
  } catch (e) {
    results.errors.push(`L2 verification failed: ${e.message}`);
  }
  
  // 2. Verify L1 (Ethereum) Merkle proof
  try {
    const l1Provider = new ethers.JsonRpcProvider(ETHEREUM_RPC);
    const stateAnchor = new ethers.Contract(STATE_ANCHOR_ADDRESS, ABI, l1Provider);
    
    const leaf = ethers.keccak256(ethers.AbiCoder.defaultAbiCoder().encode(
      ['uint256', 'bytes32', 'address', 'uint256', 'bytes32'],
      [proof.tokenId, proof.content.fingerprintHash, proof.content.owner, 
       proof.l2Proof.timestamp, proof.content.arweaveTxId]
    ));
    
    results.l1 = await stateAnchor.verifyInclusion(
      proof.l1Proof.batchId,
      proof.l1Proof.merkleProof,
      leaf
    );
  } catch (e) {
    results.errors.push(`L1 verification failed: ${e.message}`);
  }
  
  // 3. Verify Bitcoin timestamp
  try {
    const otsService = new TimestampService();
    const btcResult = await otsService.verifyTimestamp(
      Buffer.from(proof.l1Proof.merkleRoot.slice(2), 'hex'),
      proof.bitcoinProof.otsProof
    );
    
    results.bitcoin = btcResult.valid;
  } catch (e) {
    results.errors.push(`Bitcoin verification failed: ${e.message}`);
  }
  
  return {
    valid: results.l2 && results.l1 && results.bitcoin,
    layers: results,
    earliestTimestamp: proof.l2Proof.timestamp,
    strongestTimestamp: results.bitcoin ? proof.bitcoinProof.timestamp : 
                        results.l1 ? proof.l1Proof.timestamp : 
                        proof.l2Proof.timestamp
  };
}
```

## Legal Validity

| Jurisdiction | L2 Timestamp | L1 Timestamp | Bitcoin Timestamp |
|--------------|--------------|--------------|-------------------|
| **China** | ✅ Accepted | ✅ Accepted | ✅ Court precedent |
| **EU (eIDAS)** | ⚠️ Case-by-case | ✅ Qualified trust | ✅ Accepted |
| **USA** | ⚠️ Case-by-case | ✅ Accepted | ✅ Accepted |
| **UK** | ⚠️ Case-by-case | ✅ Accepted | ✅ Accepted |
| **Singapore** | ✅ Accepted | ✅ Accepted | ✅ Accepted |
| **France** | ✅ Court precedent | ✅ Court precedent | ✅ Court precedent |

{% hint style="info" %}
**Legal Recommendation**: For maximum legal protection, wait for Bitcoin timestamp confirmation (~1 hour) before relying on the timestamp for legal purposes.
{% endhint %}
