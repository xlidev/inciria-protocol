---
description: Security Architecture and Threat Model
---

# Security Model

## Security Principles

INCIRIA's security architecture is built on five core principles:

| Principle | Implementation |
|-----------|----------------|
| **Defense in Depth** | Multiple security layers at every level |
| **Zero Trust** | Verify every request, assume breach |
| **Minimal Privilege** | Grant only necessary permissions |
| **Immutability** | Data cannot be modified after registration |
| **Transparency** | All operations verifiable on-chain |

***

## Architecture Security Layers

```
┌─────────────────────────────────────────────────────────────────────┐
│                        SECURITY LAYERS                               │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ LAYER 1: NETWORK PERIMETER                                          │
│ ├── DDoS Protection (Cloudflare)                                    │
│ ├── WAF (Web Application Firewall)                                  │
│ ├── Rate Limiting                                                   │
│ └── Geo-blocking (optional per customer)                            │
├─────────────────────────────────────────────────────────────────────┤
│ LAYER 2: APPLICATION SECURITY                                        │
│ ├── API Authentication (JWT/API Keys)                               │
│ ├── Input Validation & Sanitization                                 │
│ ├── CORS Policy Enforcement                                         │
│ └── Request Signing                                                 │
├─────────────────────────────────────────────────────────────────────┤
│ LAYER 3: DATA SECURITY                                              │
│ ├── Encryption at Rest (AES-256)                                    │
│ ├── Encryption in Transit (TLS 1.3)                                 │
│ ├── Key Management (AWS KMS / HashiCorp Vault)                      │
│ └── Data Isolation (Multi-tenancy)                                  │
├─────────────────────────────────────────────────────────────────────┤
│ LAYER 4: BLOCKCHAIN SECURITY                                         │
│ ├── Smart Contract Audits                                           │
│ ├── Multi-sig Admin Controls                                        │
│ ├── Upgrade Timelocks                                               │
│ └── Formal Verification                                             │
├─────────────────────────────────────────────────────────────────────┤
│ LAYER 5: OPERATIONAL SECURITY                                        │
│ ├── Infrastructure as Code                                          │
│ ├── Secrets Management                                              │
│ ├── Audit Logging                                                   │
│ └── Incident Response                                               │
└─────────────────────────────────────────────────────────────────────┘
```

***

## Threat Model

### Asset Inventory

| Asset | Classification | Protection Priority |
|-------|----------------|---------------------|
| Private Keys (Signing) | Critical | P0 |
| User API Keys | High | P1 |
| Fingerprint Database | High | P1 |
| Smart Contract State | Critical | P0 |
| User Metadata | Medium | P2 |
| Audit Logs | High | P1 |

### Threat Categories

#### 1. Authentication & Access Control Threats

| Threat | Likelihood | Impact | Mitigation |
|--------|------------|--------|------------|
| API Key Compromise | Medium | High | Key rotation, scoping, IP allowlists |
| JWT Token Theft | Medium | Medium | Short expiry, refresh tokens, binding |
| Privilege Escalation | Low | Critical | RBAC, audit logging, anomaly detection |
| Brute Force | High | Low | Rate limiting, account lockout, CAPTCHA |

#### 2. Smart Contract Threats

| Threat | Likelihood | Impact | Mitigation |
|--------|------------|--------|------------|
| Reentrancy Attack | Low | Critical | ReentrancyGuard, CEI pattern |
| Integer Overflow | Very Low | High | Solidity 0.8+ built-in checks |
| Access Control Bypass | Low | Critical | OpenZeppelin AccessControl, tests |
| Upgrade Vulnerability | Low | Critical | Timelock, multi-sig, formal verification |
| Front-running | Medium | Medium | Commit-reveal, private mempools |

#### 3. Infrastructure Threats

| Threat | Likelihood | Impact | Mitigation |
|--------|------------|--------|------------|
| DDoS Attack | High | Medium | Cloudflare, rate limiting, auto-scaling |
| Database Breach | Low | High | Encryption, network isolation, auditing |
| Server Compromise | Low | High | Hardening, IDS, immutable infrastructure |
| Supply Chain Attack | Medium | High | Dependency scanning, SBOM, pinned versions |

#### 4. Data Integrity Threats

| Threat | Likelihood | Impact | Mitigation |
|--------|------------|--------|------------|
| Fingerprint Collision | Very Low | Critical | Multi-algorithm approach, collision detection |
| Registration Spam | Medium | Medium | Fee mechanism, rate limiting |
| False Claims | Medium | Medium | Dispute resolution, evidence requirements |
| Data Corruption | Low | High | Checksums, replication, Arweave immutability |

***

## Cryptographic Specifications

### Algorithms Used

| Purpose | Algorithm | Key Size | Notes |
|---------|-----------|----------|-------|
| Content Hashing | SHA-256 | 256-bit | Storage addressing |
| EVM Hashing | Keccak-256 | 256-bit | On-chain compatibility |
| Integrity Check | BLAKE3 | 256-bit | Fast verification |
| Symmetric Encryption | AES-256-GCM | 256-bit | Data at rest |
| Asymmetric Signing | ECDSA secp256k1 | 256-bit | Ethereum compatibility |
| Key Derivation | HKDF-SHA256 | Variable | API key generation |
| TLS | TLS 1.3 | - | Transport encryption |

### Key Management

```
┌─────────────────────────────────────────────────────────────────────┐
│                       KEY HIERARCHY                                  │
└─────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────┐
                    │    Master Key       │
                    │  (HSM / AWS KMS)    │
                    └──────────┬──────────┘
                               │
           ┌───────────────────┼───────────────────┐
           │                   │                   │
           ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  Signing Keys   │ │ Encryption Keys │ │   API Keys      │
│  (Hot Wallet)   │ │   (Data Keys)   │ │  (User Keys)    │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
         │                   │                   │
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ Transaction     │ │ Database        │ │ Per-Customer    │
│ Signatures      │ │ Encryption      │ │ API Access      │
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

### Hot Wallet Security

```typescript
interface HotWalletConfig {
  // Multi-signature requirement
  multiSig: {
    threshold: 2,           // 2 of 3 signatures required
    signers: [
      'signer1.eth',
      'signer2.eth', 
      'signer3.eth'
    ]
  },
  
  // Transaction limits
  limits: {
    maxPerTransaction: '10 ETH',
    maxPerDay: '100 ETH',
    cooldownPeriod: '1 hour'
  },
  
  // Monitoring
  alerts: {
    largeTransaction: '5 ETH',
    unusualActivity: true,
    failedAttempts: 3
  }
}
```

***

## Smart Contract Security

### Audit History

| Auditor | Date | Scope | Findings | Report |
|---------|------|-------|----------|--------|
| Trail of Bits | Nov 2024 | Full Protocol | 0C, 2M, 5L | [Link](#) |
| Certik | Dec 2024 | Full Protocol | 0C, 1M, 3L | [Link](#) |
| Code4rena | Jan 2025 | Competitive Audit | 0C, 0M, 2L | [Link](#) |

### Security Features

```solidity
// Access Control
contract CopyrightRegistry is AccessControl {
    bytes32 public constant OPERATOR_ROLE = keccak256("OPERATOR_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");
    
    modifier onlyOperator() {
        require(hasRole(OPERATOR_ROLE, msg.sender), "Not operator");
        _;
    }
}

// Reentrancy Protection
contract RoyaltyDistributor is ReentrancyGuard {
    function claim() external nonReentrant {
        // Safe from reentrancy
    }
}

// Pausable Operations
contract CopyrightRegistry is Pausable {
    function register(...) external whenNotPaused {
        // Can be paused in emergency
    }
}

// Upgrade Timelock
contract TimelockController {
    uint256 public constant MINIMUM_DELAY = 48 hours;
    
    function scheduleUpgrade(address newImplementation) external {
        // 48-hour delay before execution
    }
}
```

### Emergency Procedures

```
EMERGENCY RESPONSE PROTOCOL:

1. DETECTION
   ├── Automated monitoring alerts
   ├── Community reports
   └── Security researcher disclosure

2. ASSESSMENT (< 15 minutes)
   ├── Severity classification
   ├── Impact analysis
   └── Response team activation

3. CONTAINMENT (< 1 hour)
   ├── Pause affected contracts (if applicable)
   ├── Disable vulnerable endpoints
   └── Communication to users

4. REMEDIATION
   ├── Develop and test fix
   ├── Security review of patch
   └── Staged rollout

5. RECOVERY
   ├── Resume normal operations
   ├── Post-mortem analysis
   └── Process improvements
```

***

## API Security

### Authentication Flow

```
┌────────┐     ┌─────────┐     ┌────────────┐     ┌─────────┐
│ Client │────▶│   WAF   │────▶│ API Gateway│────▶│ Service │
└────────┘     └─────────┘     └────────────┘     └─────────┘
                   │                  │
                   ▼                  ▼
              ┌─────────┐       ┌──────────┐
              │  DDoS   │       │   Auth   │
              │ Protect │       │  Service │
              └─────────┘       └──────────┘
                                     │
                                     ▼
                               ┌──────────┐
                               │   JWT    │
                               │ Validate │
                               └──────────┘
```

### Request Validation

```typescript
// Input validation schema (Zod)
const registerSchema = z.object({
  fingerprint_hash: z.string()
    .regex(/^0x[a-fA-F0-9]{64}$/, 'Invalid hash format'),
  
  arweave_tx_id: z.string()
    .length(43, 'Invalid Arweave TX ID'),
  
  metadata: z.object({
    title: z.string().max(500).optional(),
    artist: z.string().max(200).optional(),
    isrc: z.string().regex(/^[A-Z]{2}[A-Z0-9]{3}[0-9]{7}$/).optional(),
    iswc: z.string().regex(/^T-[0-9]{3}\.[0-9]{3}\.[0-9]{3}-[0-9]$/).optional()
  }).optional()
});

// Sanitization middleware
function sanitizeInput(input: unknown): SanitizedInput {
  // Remove potential XSS vectors
  // Normalize Unicode
  // Validate against schema
  // Return sanitized data
}
```

### Rate Limiting Implementation

```typescript
// Token bucket algorithm
interface RateLimiter {
  maxTokens: number;        // Bucket capacity
  refillRate: number;       // Tokens per second
  refillInterval: number;   // Refill frequency
}

// Per-endpoint limits
const rateLimits: Record<string, RateLimiter> = {
  '/copyright/register': {
    maxTokens: 10,
    refillRate: 0.1,      // 6 per minute
    refillInterval: 1000
  },
  '/verify/audio': {
    maxTokens: 100,
    refillRate: 1.67,     // 100 per minute
    refillInterval: 1000
  },
  '/fingerprint/generate': {
    maxTokens: 50,
    refillRate: 0.83,     // 50 per minute
    refillInterval: 1000
  }
};
```

***

## Compliance & Certifications

### Standards Compliance

| Standard | Status | Scope |
|----------|--------|-------|
| SOC 2 Type II | In Progress | Full platform |
| ISO 27001 | Planned Q3 2025 | Information security |
| GDPR | Compliant | EU user data |
| CCPA | Compliant | California user data |

### Data Protection

```
DATA CLASSIFICATION:

┌─────────────────────────────────────────────────────────────────────┐
│ PUBLIC                                                              │
│ • Registered copyright metadata (title, artist)                     │
│ • Fingerprint hashes                                                │
│ • On-chain transaction data                                         │
├─────────────────────────────────────────────────────────────────────┤
│ INTERNAL                                                            │
│ • Aggregated analytics                                              │
│ • System performance metrics                                        │
│ • Non-sensitive configuration                                       │
├─────────────────────────────────────────────────────────────────────┤
│ CONFIDENTIAL                                                        │
│ • User account information                                          │
│ • API keys (hashed)                                                 │
│ • Audit logs                                                        │
├─────────────────────────────────────────────────────────────────────┤
│ RESTRICTED                                                          │
│ • Private keys                                                      │
│ • Encryption keys                                                   │
│ • Authentication secrets                                            │
└─────────────────────────────────────────────────────────────────────┘
```

***

## Bug Bounty Program

### Scope

| Target | In Scope | Out of Scope |
|--------|----------|--------------|
| Smart Contracts | ✅ All deployed contracts | Testnet deployments |
| API | ✅ api.inciria.org | Staging/sandbox |
| Web App | ✅ app.inciria.org | Third-party services |
| Infrastructure | ❌ | All |

### Rewards

| Severity | CVSS Score | Reward Range |
|----------|------------|--------------|
| Critical | 9.0 - 10.0 | $25,000 - $100,000 |
| High | 7.0 - 8.9 | $5,000 - $25,000 |
| Medium | 4.0 - 6.9 | $1,000 - $5,000 |
| Low | 0.1 - 3.9 | $100 - $1,000 |

### Responsible Disclosure

```
DISCLOSURE PROCESS:

1. Report via security@inciria.org or HackerOne
2. Include:
   - Detailed description
   - Steps to reproduce
   - Potential impact
   - Suggested fix (optional)
3. Response within 24 hours
4. Fix timeline: 
   - Critical: 24-48 hours
   - High: 7 days
   - Medium: 30 days
   - Low: 90 days
5. Public disclosure after fix + 30 days
```

{% hint style="success" %}
**Security Contact**: For security issues, contact security@inciria.org with PGP encryption. Public key available at https://inciria.org/.well-known/security.txt
{% endhint %}
