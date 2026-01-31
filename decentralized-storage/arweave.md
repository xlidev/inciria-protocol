---
description: Arweave Integration and Permanent Storage Implementation
---

# Arweave Integration

## Arweave Protocol Overview

Arweave is a decentralized storage network designed for permanent data storage through its unique blockweave architecture and sustainable endowment model.

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Blockweave** | Modified blockchain where blocks link to previous + random historical block |
| **Proof of Access** | Consensus requiring miners to prove storage of random historical data |
| **Endowment** | One-time payment model funding 200+ years of storage |
| **Permaweb** | Permanent web layer built on Arweave |

***

## Integration Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    ARWEAVE INTEGRATION FLOW                          │
└─────────────────────────────────────────────────────────────────────┘

Fingerprint Data
       │
       ▼
┌──────────────────────────────────────────┐
│  1. DATA PREPARATION                     │
│  • Serialize fingerprint to JSON         │
│  • Generate content hash                 │
│  • Prepare metadata tags                 │
└──────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│  2. BUNDLED TRANSACTION (ANS-104)        │
│  • Create data item with ArBundles       │
│  • Sign with wallet                      │
│  • Add to bundle with other items        │
└──────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│  3. UPLOAD VIA TURBO/IRYS                │
│  • Submit bundle to bundler service      │
│  • Pay in AR or credit card              │
│  • Receive transaction ID                │
└──────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────┐
│  4. CONFIRMATION                         │
│  • Bundle included in Arweave block      │
│  • Data accessible via gateways          │
│  • Transaction ID stored on-chain        │
└──────────────────────────────────────────┘
```

***

## Implementation

### Upload Service

```typescript
import Arweave from 'arweave';
import { ArweaveSigner, createData, bundleAndSignData } from 'arbundles';
import { TurboFactory } from '@ardrive/turbo-sdk';

class ArweaveUploader {
  private arweave: Arweave;
  private signer: ArweaveSigner;
  private turbo: TurboAuthenticatedClient;
  
  constructor(wallet: JWKInterface) {
    this.arweave = Arweave.init({
      host: 'arweave.net',
      port: 443,
      protocol: 'https'
    });
    
    this.signer = new ArweaveSigner(wallet);
    this.turbo = TurboFactory.authenticated({ privateKey: wallet });
  }
  
  async uploadFingerprint(
    data: FingerprintPayload,
    metadata: RegistrationMetadata
  ): Promise<UploadResult> {
    // Create data item
    const dataItem = createData(
      JSON.stringify(data),
      this.signer,
      {
        tags: this.buildTags(data, metadata)
      }
    );
    
    await dataItem.sign(this.signer);
    
    // Upload via Turbo (faster, cheaper)
    const result = await this.turbo.uploadSignedDataItem({
      dataItemStreamFactory: () => dataItem.getRaw(),
      dataItemSizeFactory: () => dataItem.getRaw().length
    });
    
    return {
      txId: result.id,
      owner: result.owner,
      timestamp: Date.now(),
      size: dataItem.getRaw().length
    };
  }
  
  async uploadBatch(
    items: FingerprintPayload[],
    metadata: RegistrationMetadata[]
  ): Promise<BatchUploadResult> {
    // Create data items
    const dataItems = await Promise.all(
      items.map(async (item, i) => {
        const dataItem = createData(
          JSON.stringify(item),
          this.signer,
          { tags: this.buildTags(item, metadata[i]) }
        );
        await dataItem.sign(this.signer);
        return dataItem;
      })
    );
    
    // Bundle all items
    const bundle = await bundleAndSignData(dataItems, this.signer);
    
    // Upload bundle
    const result = await this.turbo.uploadSignedDataItem({
      dataItemStreamFactory: () => bundle.getRaw(),
      dataItemSizeFactory: () => bundle.getRaw().length
    });
    
    return {
      bundleTxId: result.id,
      itemCount: items.length,
      itemIds: dataItems.map(d => d.id),
      totalSize: bundle.getRaw().length
    };
  }
  
  private buildTags(
    data: FingerprintPayload,
    metadata: RegistrationMetadata
  ): Tag[] {
    return [
      { name: 'App-Name', value: 'INCIRIA' },
      { name: 'App-Version', value: '1.0.0' },
      { name: 'Content-Type', value: 'application/json' },
      { name: 'Protocol', value: 'inciria-copyright-v1' },
      { name: 'Fingerprint-Hash', value: data.hashes.sha256 },
      { name: 'Owner-Address', value: metadata.ownerAddress },
      { name: 'Registration-Time', value: Date.now().toString() },
      ...(metadata.isrc ? [{ name: 'ISRC', value: metadata.isrc }] : []),
      ...(metadata.iswc ? [{ name: 'ISWC', value: metadata.iswc }] : [])
    ];
  }
}
```

### Data Retrieval

```typescript
class ArweaveRetriever {
  private gateways = [
    'https://arweave.net',
    'https://ar-io.net',
    'https://arweave.dev',
    'https://gateway.irys.xyz'
  ];
  
  async fetch(txId: string): Promise<FingerprintPayload> {
    for (const gateway of this.gateways) {
      try {
        const response = await fetch(`${gateway}/${txId}`, {
          timeout: 10000
        });
        
        if (response.ok) {
          return await response.json();
        }
      } catch (error) {
        console.warn(`Gateway ${gateway} failed:`, error);
        continue;
      }
    }
    
    throw new Error(`All gateways failed for txId: ${txId}`);
  }
  
  async verifyTransaction(txId: string): Promise<TransactionStatus> {
    const arweave = Arweave.init({ host: 'arweave.net' });
    
    const status = await arweave.transactions.getStatus(txId);
    const tx = await arweave.transactions.get(txId);
    
    return {
      confirmed: status.confirmed !== null,
      blockHeight: status.confirmed?.block_height,
      blockHash: status.confirmed?.block_indep_hash,
      numberOfConfirmations: status.confirmed?.number_of_confirmations,
      owner: tx.owner,
      tags: tx.tags.map(t => ({
        name: t.get('name', { decode: true, string: true }),
        value: t.get('value', { decode: true, string: true })
      }))
    };
  }
}
```

***

## Cost Analysis

### Current Pricing (January 2025)

| Data Size | AR Cost | USD Cost (@ $8/AR) |
|-----------|---------|---------------------|
| 1 KB | 0.0000008 AR | $0.0000064 |
| 10 KB | 0.000008 AR | $0.000064 |
| 100 KB | 0.00008 AR | $0.00064 |
| 1 MB | 0.0008 AR | $0.0064 |
| 1 GB | 0.8 AR | $6.40 |

### INCIRIA Cost Per Registration

| Component | Size | Cost |
|-----------|------|------|
| Fingerprint data | ~3 KB | $0.00002 |
| Metadata | ~500 bytes | $0.000003 |
| Bundling overhead | ~200 bytes | $0.000001 |
| **Total** | **~4 KB** | **~$0.00003** |

*With bundling (1000 items), effective cost drops to ~$0.00001 per registration*

***

## GraphQL Queries

### Find Registrations by Owner

```graphql
query GetRegistrationsByOwner($owner: String!) {
  transactions(
    tags: [
      { name: "App-Name", values: ["INCIRIA"] },
      { name: "Owner-Address", values: [$owner] }
    ]
    first: 100
  ) {
    edges {
      node {
        id
        owner {
          address
        }
        tags {
          name
          value
        }
        block {
          timestamp
          height
        }
      }
    }
  }
}
```

### Find by ISRC

```graphql
query GetByISRC($isrc: String!) {
  transactions(
    tags: [
      { name: "App-Name", values: ["INCIRIA"] },
      { name: "ISRC", values: [$isrc] }
    ]
    first: 10
  ) {
    edges {
      node {
        id
        tags {
          name
          value
        }
      }
    }
  }
}
```

{% hint style="info" %}
**Gateway Selection**: INCIRIA automatically selects the fastest responding gateway and maintains health scores to route around failures.
{% endhint %}
