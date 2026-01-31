---
description: Cryptographic Primitives and Security Foundations
---

# Cryptographic Primitives

## Overview

INCIRIA relies on well-established cryptographic primitives for security, integrity, and verification. This document specifies the algorithms and their usage.

## Hash Functions

### Algorithm Selection

| Algorithm | Output | Use Case | Standard |
|-----------|--------|----------|----------|
| SHA-256 | 256-bit | Content addressing | NIST FIPS 180-4 |
| Keccak-256 | 256-bit | EVM compatibility | NIST SHA-3 |
| BLAKE3 | 256-bit | Fast integrity | IETF draft |

### SHA-256

Used for content-addressed storage and general integrity.

```typescript
import crypto from 'crypto';

function sha256(data: Buffer): string {
  return crypto.createHash('sha256').update(data).digest('hex');
}

// Example
const fingerprintData = Buffer.from(JSON.stringify(fingerprint));
const hash = sha256(fingerprintData);
// "a7f5c8d2e9b1f3a4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3d4e5f6a7b8"
```

### Keccak-256

Used for all Ethereum/EVM interactions (different from SHA3-256).

```typescript
import { ethers } from 'ethers';

function keccak256(data: Buffer): string {
  return ethers.keccak256(data);
}

// For ABI-encoded data
function hashRegistration(tokenId: bigint, fingerprint: string): string {
  const encoded = ethers.AbiCoder.defaultAbiCoder().encode(
    ['uint256', 'bytes32'],
    [tokenId, fingerprint]
  );
  return ethers.keccak256(encoded);
}

// Example
const hash = keccak256(Buffer.from('hello'));
// "0x1c8aff950685c2ed4bc3174f3472287b56d9517b9c948127319a09a7a36deac8"
```

### BLAKE3

Used for fast integrity verification and checksum operations.

```typescript
import { blake3 } from '@noble/hashes/blake3';

function blake3Hash(data: Buffer): string {
  return Buffer.from(blake3(data)).toString('hex');
}

// Fast parallel hashing for large files
function blake3File(filePath: string): Promise<string> {
  return new Promise((resolve, reject) => {
    const hasher = blake3.create({});
    const stream = fs.createReadStream(filePath);
    
    stream.on('data', chunk => hasher.update(chunk));
    stream.on('end', () => resolve(Buffer.from(hasher.digest()).toString('hex')));
    stream.on('error', reject);
  });
}
```

## Digital Signatures

### ECDSA secp256k1

Used for all Ethereum-compatible signatures.

```typescript
import { ethers } from 'ethers';

// Sign message
async function signMessage(
  wallet: ethers.Wallet,
  message: string
): Promise<string> {
  return await wallet.signMessage(message);
}

// Sign typed data (EIP-712)
async function signTypedData(
  wallet: ethers.Wallet,
  domain: TypedDataDomain,
  types: Record<string, TypedDataField[]>,
  value: Record<string, any>
): Promise<string> {
  return await wallet.signTypedData(domain, types, value);
}

// EIP-712 domain for INCIRIA
const INCIRIA_DOMAIN = {
  name: 'INCIRIA',
  version: '1',
  chainId: 42161,  // Arbitrum
  verifyingContract: '0x...'
};

// Registration type
const REGISTRATION_TYPES = {
  Registration: [
    { name: 'fingerprintHash', type: 'bytes32' },
    { name: 'arweaveTxId', type: 'bytes32' },
    { name: 'metadataHash', type: 'bytes32' },
    { name: 'nonce', type: 'uint256' },
    { name: 'deadline', type: 'uint256' }
  ]
};

// Sign registration permit
async function signRegistrationPermit(
  wallet: ethers.Wallet,
  registration: RegistrationData
): Promise<string> {
  return await wallet.signTypedData(
    INCIRIA_DOMAIN,
    REGISTRATION_TYPES,
    registration
  );
}
```

### Signature Verification

```typescript
// Verify message signature
function verifyMessage(
  message: string,
  signature: string
): string {
  return ethers.verifyMessage(message, signature);
}

// Verify typed data signature
function verifyTypedData(
  domain: TypedDataDomain,
  types: Record<string, TypedDataField[]>,
  value: Record<string, any>,
  signature: string
): string {
  return ethers.verifyTypedData(domain, types, value, signature);
}

// On-chain verification (Solidity)
// function recoverSigner(
//     bytes32 hash,
//     bytes memory signature
// ) internal pure returns (address) {
//     return ECDSA.recover(hash, signature);
// }
```

## Merkle Trees

### Construction

```typescript
import { StandardMerkleTree } from '@openzeppelin/merkle-tree';

// Build tree from registration data
function buildMerkleTree(registrations: Registration[]): MerkleTree {
  const leaves = registrations.map(r => [
    r.tokenId.toString(),
    r.fingerprintHash,
    r.owner,
    r.timestamp.toString(),
    r.arweaveTxId
  ]);
  
  return StandardMerkleTree.of(leaves, [
    'uint256',  // tokenId
    'bytes32',  // fingerprintHash
    'address',  // owner
    'uint256',  // timestamp
    'bytes32'   // arweaveTxId
  ]);
}

// Get Merkle root
const tree = buildMerkleTree(registrations);
const root = tree.root;  // bytes32

// Generate proof for specific leaf
function getProof(tree: MerkleTree, index: number): string[] {
  return tree.getProof(index);
}
```

### Verification

```typescript
// Off-chain verification
import { MerkleTree } from '@openzeppelin/merkle-tree';

function verifyProof(
  root: string,
  leaf: string[],
  proof: string[]
): boolean {
  const tree = StandardMerkleTree.load({
    format: 'standard-v1',
    leafEncoding: ['uint256', 'bytes32', 'address', 'uint256', 'bytes32'],
    tree: [root]  // minimal tree
  });
  
  return tree.verify(leaf, proof);
}

// On-chain verification (Solidity)
// function verifyMerkleProof(
//     bytes32[] memory proof,
//     bytes32 root,
//     bytes32 leaf
// ) public pure returns (bool) {
//     return MerkleProof.verify(proof, root, leaf);
// }
```

## Key Derivation

### HD Wallet Derivation (BIP-32/44)

```typescript
import { ethers } from 'ethers';

// Derive wallet from mnemonic
function deriveWallet(mnemonic: string, index: number): ethers.Wallet {
  const path = `m/44'/60'/0'/0/${index}`;
  return ethers.Wallet.fromPhrase(mnemonic, path);
}

// INCIRIA uses standard Ethereum derivation path
// m/44'/60'/0'/0/0 - Primary registration wallet
// m/44'/60'/0'/0/1 - Fee collection wallet
// m/44'/60'/0'/0/2 - Admin operations wallet
```

### API Key Generation

```typescript
import crypto from 'crypto';

// Generate API key with prefix
function generateApiKey(prefix: string = 'ink'): string {
  const randomBytes = crypto.randomBytes(32);
  const key = randomBytes.toString('base64url');
  return `${prefix}_${key}`;
}

// Hash API key for storage (never store plaintext)
function hashApiKey(apiKey: string): string {
  return crypto
    .createHmac('sha256', process.env.API_KEY_SECRET)
    .update(apiKey)
    .digest('hex');
}

// Example
const apiKey = generateApiKey('ink_live');
// "ink_live_a7f5c8d2e9b1f3a4c5d6e7f8a9b0c1d2e3f4a5b6"
```

## Encryption

### AES-256-GCM

Used for encrypting sensitive data at rest.

```typescript
import crypto from 'crypto';

interface EncryptedData {
  ciphertext: string;  // Base64
  iv: string;          // Base64
  tag: string;         // Base64
}

function encrypt(plaintext: Buffer, key: Buffer): EncryptedData {
  const iv = crypto.randomBytes(12);  // 96-bit IV for GCM
  
  const cipher = crypto.createCipheriv('aes-256-gcm', key, iv);
  const ciphertext = Buffer.concat([
    cipher.update(plaintext),
    cipher.final()
  ]);
  const tag = cipher.getAuthTag();
  
  return {
    ciphertext: ciphertext.toString('base64'),
    iv: iv.toString('base64'),
    tag: tag.toString('base64')
  };
}

function decrypt(encrypted: EncryptedData, key: Buffer): Buffer {
  const iv = Buffer.from(encrypted.iv, 'base64');
  const tag = Buffer.from(encrypted.tag, 'base64');
  const ciphertext = Buffer.from(encrypted.ciphertext, 'base64');
  
  const decipher = crypto.createDecipheriv('aes-256-gcm', key, iv);
  decipher.setAuthTag(tag);
  
  return Buffer.concat([
    decipher.update(ciphertext),
    decipher.final()
  ]);
}
```

## Security Parameters

### Recommended Key Sizes

| Algorithm | Key Size | Security Level |
|-----------|----------|----------------|
| AES | 256 bits | 256-bit |
| ECDSA secp256k1 | 256 bits | 128-bit |
| SHA-256 | N/A | 128-bit |
| BLAKE3 | N/A | 128-bit |

### Entropy Requirements

| Use Case | Minimum Entropy |
|----------|-----------------|
| API Keys | 256 bits |
| Encryption Keys | 256 bits |
| Session Tokens | 128 bits |
| Nonces | 128 bits |

{% hint style="warning" %}
**Security Note**: All cryptographic keys should be generated using cryptographically secure random number generators (CSPRNG). Never use `Math.random()` for security-sensitive operations.
{% endhint %}
