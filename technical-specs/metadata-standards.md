---
description: Music Metadata Standards and Integration
---

# Metadata Standards

## Overview

INCIRIA metadata follows industry standards while extending them for blockchain-specific requirements. This document defines the metadata schema and its mapping to existing standards.

## Core Metadata Schema

```typescript
interface CopyrightMetadata {
  // Required fields
  fingerprint_hash: string;      // Keccak256 of fingerprint
  owner_address: string;         // Ethereum address
  registration_timestamp: number; // Unix timestamp
  
  // Audio identification
  audio_info: AudioInfo;
  
  // Music metadata (optional but recommended)
  music_metadata?: MusicMetadata;
  
  // Rights information
  rights?: RightsMetadata;
  
  // Custom fields
  custom?: Record<string, any>;
}

interface MusicMetadata {
  // Basic info
  title?: string;
  artist?: string;
  album?: string;
  
  // Industry identifiers
  isrc?: string;         // International Standard Recording Code
  iswc?: string;         // International Standard Musical Work Code
  upc?: string;          // Universal Product Code (album)
  ean?: string;          // European Article Number
  
  // Catalog info
  label?: string;
  catalog_number?: string;
  release_date?: string; // ISO 8601 date
  
  // Musical properties
  genre?: string[];
  subgenre?: string[];
  bpm?: number;
  key?: string;          // e.g., "Am", "C#", "Bb minor"
  time_signature?: string;
  
  // Credits
  writers?: string[];
  composers?: string[];
  producers?: string[];
  performers?: string[];
  
  // Publishing
  publishers?: PublisherInfo[];
  
  // Descriptive
  language?: string;     // ISO 639-1
  lyrics?: string;
  description?: string;
  tags?: string[];
}
```

## Industry Standard Mappings

### ISRC (International Standard Recording Code)

```
Format: CC-XXX-YY-NNNNN

CC    = Country code (2 characters)
XXX   = Registrant code (3 characters)
YY    = Year of reference (2 digits)
NNNNN = Designation code (5 digits)

Example: US-RC1-17-60783
         │  │   │   │
         │  │   │   └─ Unique ID
         │  │   └───── Year 2017
         │  └───────── Registrant (Sony)
         └─────────── United States
```

**Validation:**

```typescript
const ISRC_REGEX = /^[A-Z]{2}[A-Z0-9]{3}[0-9]{7}$/;

function validateISRC(isrc: string): boolean {
  const normalized = isrc.replace(/-/g, '').toUpperCase();
  return ISRC_REGEX.test(normalized);
}
```

### ISWC (International Standard Musical Work Code)

```
Format: T-NNNNNNNNN-C

T         = Prefix (always "T")
NNNNNNNNN = Unique identifier (9 digits)
C         = Check digit (1 digit)

Example: T-010.123.456-7
```

**Validation:**

```typescript
const ISWC_REGEX = /^T-?[0-9]{3}\.?[0-9]{3}\.?[0-9]{3}-?[0-9]$/;

function validateISWC(iswc: string): boolean {
  return ISWC_REGEX.test(iswc);
}

function verifyISWCCheckDigit(iswc: string): boolean {
  const digits = iswc.replace(/[^0-9]/g, '');
  const check = parseInt(digits[9]);
  const sum = digits.slice(0, 9).split('')
    .reduce((acc, d, i) => acc + parseInt(d) * (i + 1), 0);
  return (10 - (sum % 10)) % 10 === check;
}
```

## Arweave Tag Schema

Metadata is stored on Arweave using GraphQL-queryable tags:

```typescript
const ARWEAVE_TAGS = [
  // Protocol identification
  { name: 'App-Name', value: 'INCIRIA' },
  { name: 'App-Version', value: '1.0.0' },
  { name: 'Protocol', value: 'inciria-copyright-v1' },
  { name: 'Content-Type', value: 'application/json' },
  
  // Fingerprint reference
  { name: 'Fingerprint-Hash', value: '0x...' },
  { name: 'Fingerprint-Algorithm', value: 'composite-v1' },
  
  // Owner information
  { name: 'Owner-Address', value: '0x...' },
  { name: 'Owner-Chain', value: '42161' },  // Arbitrum chain ID
  
  // Timestamps
  { name: 'Registration-Timestamp', value: '1705320000' },
  { name: 'Block-Number', value: '178234567' },
  
  // Music identifiers (if available)
  { name: 'ISRC', value: 'USRC17607839' },
  { name: 'ISWC', value: 'T-010.123.456-7' },
  
  // Basic metadata (queryable)
  { name: 'Title', value: 'Song Title' },
  { name: 'Artist', value: 'Artist Name' },
  { name: 'Release-Year', value: '2025' }
];
```

## On-Chain Metadata

For gas efficiency, only essential data is stored on-chain:

```solidity
// Stored on-chain (CopyrightRegistry)
struct OnChainData {
    bytes32 fingerprintHash;  // Keccak256 of fingerprint
    bytes32 arweaveTxId;      // Reference to full metadata
    bytes32 metadataHash;     // Hash of off-chain metadata
    uint40 timestamp;
    address owner;
}

// Full metadata stored on Arweave, referenced by arweaveTxId
```

## ERC-1155 Token Metadata

Copyright NFTs follow ERC-1155 metadata standard with extensions:

```json
{
  "name": "INCIRIA Copyright #12345",
  "description": "Copyright registration for 'Song Title' by Artist Name",
  "image": "ipfs://QmXyz.../cover.jpg",
  "external_url": "https://inciria.org/copyright/12345",
  "attributes": [
    {
      "trait_type": "Registration Date",
      "value": "2025-01-15",
      "display_type": "date"
    },
    {
      "trait_type": "Duration",
      "value": 234,
      "display_type": "number",
      "unit": "seconds"
    },
    {
      "trait_type": "ISRC",
      "value": "USRC17607839"
    },
    {
      "trait_type": "Genre",
      "value": "Electronic"
    },
    {
      "trait_type": "Verification Score",
      "value": 97.3,
      "display_type": "boost_percentage"
    }
  ],
  "properties": {
    "fingerprint_hash": "0x8b3c9a2e...",
    "arweave_tx": "abc123def456...",
    "music_metadata": {
      "title": "Song Title",
      "artist": "Artist Name",
      "album": "Album Name"
    }
  }
}
```

## Publisher Information

```typescript
interface PublisherInfo {
  name: string;
  ipi?: string;           // Interested Parties Information number
  share_percentage: number;
  role: 'original' | 'sub' | 'admin';
  territory?: string[];   // ISO 3166-1 alpha-2 codes
  
  // PRO affiliations
  pro_affiliations?: {
    organization: string; // e.g., "ASCAP", "BMI", "PRS"
    member_id?: string;
  }[];
}
```

## Rights Metadata

```typescript
interface RightsMetadata {
  // Copyright holder
  copyright_holder: string;
  copyright_year: number;
  
  // License type
  license?: {
    type: 'all-rights-reserved' | 'creative-commons' | 'custom';
    cc_license?: string;  // e.g., "CC BY-NC-SA 4.0"
    custom_terms?: string;
  };
  
  // Territorial restrictions
  territories?: {
    included?: string[];  // ISO 3166-1 alpha-2
    excluded?: string[];
  };
  
  // Rights splits (for complex ownership)
  ownership_shares?: {
    address: string;
    percentage: number;
    rights_type: 'master' | 'publishing' | 'both';
  }[];
}
```

## Metadata Validation

```typescript
import { z } from 'zod';

const MusicMetadataSchema = z.object({
  title: z.string().max(500).optional(),
  artist: z.string().max(200).optional(),
  album: z.string().max(500).optional(),
  isrc: z.string().regex(/^[A-Z]{2}[A-Z0-9]{3}[0-9]{7}$/).optional(),
  iswc: z.string().regex(/^T-?[0-9]{3}\.?[0-9]{3}\.?[0-9]{3}-?[0-9]$/).optional(),
  release_date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/).optional(),
  genre: z.array(z.string()).max(5).optional(),
  bpm: z.number().min(20).max(300).optional(),
  key: z.string().max(20).optional(),
  writers: z.array(z.string()).max(50).optional(),
  publishers: z.array(PublisherSchema).max(20).optional()
});

function validateMetadata(metadata: unknown): ValidationResult {
  const result = MusicMetadataSchema.safeParse(metadata);
  return {
    valid: result.success,
    errors: result.success ? [] : result.error.issues
  };
}
```

## Metadata Hash Computation

The metadata hash stored on-chain is computed as:

```typescript
function computeMetadataHash(metadata: CopyrightMetadata): string {
  // Canonicalize JSON (sorted keys, no whitespace)
  const canonical = JSON.stringify(metadata, Object.keys(metadata).sort());
  
  // Compute Keccak256
  return ethers.keccak256(ethers.toUtf8Bytes(canonical));
}
```

{% hint style="warning" %}
**Immutability**: Once registered, metadata cannot be modified. To update metadata, a new version must be registered with a reference to the original.
{% endhint %}
