---
description: DisputeResolution Contract for Copyright Ownership Disputes
---

# DisputeResolution Contract

## Overview

The DisputeResolution contract provides a decentralized mechanism for handling copyright ownership disputes through stake-based arbitration.

## Dispute Lifecycle

```
┌─────────────────────────────────────────────────────────────────────┐
│                     DISPUTE LIFECYCLE                               │
└─────────────────────────────────────────────────────────────────────┘

    FILED          RESPONSE        EVIDENCE         RULING          CLOSED
      │               │               │               │               │
      ▼               ▼               ▼               ▼               ▼
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐
│ Claimant│     │Defendant│     │  Both   │     │Arbitrator│    │  Final  │
│ Stakes  │────▶│ Stakes  │────▶│ Submit  │────▶│  Rules   │────▶│ State   │
│  0.1ETH │     │  0.1ETH │     │Evidence │     │         │     │         │
└─────────┘     └─────────┘     └─────────┘     └─────────┘     └─────────┘
     │               │               │               │               │
     │               │               │               │               │
   14 days        14 days         30 days         7 days          Done
```

## Interface

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

interface IDisputeResolution {
    // ============ Enums ============
    enum DisputeState {
        FILED,          // Claimant has filed dispute
        RESPONSE,       // Waiting for defendant response
        EVIDENCE,       // Both parties submitting evidence
        RULING,         // Arbitrator reviewing
        RESOLVED,       // Dispute resolved
        EXPIRED         // Deadline passed without action
    }
    
    enum ClaimType {
        PRIOR_ART,      // Claimant registered first elsewhere
        OWNERSHIP,      // Claimant is true owner
        DERIVATIVE      // Registered work is derivative
    }
    
    enum Ruling {
        PENDING,
        CLAIMANT_WINS,
        DEFENDANT_WINS,
        SPLIT
    }
    
    // ============ Structs ============
    struct Dispute {
        uint256 copyrightTokenId;
        address claimant;
        address defendant;
        ClaimType claimType;
        DisputeState state;
        Ruling ruling;
        uint256 claimantStake;
        uint256 defendantStake;
        uint256 filedAt;
        uint256 responseDeadline;
        uint256 evidenceDeadline;
        uint256 rulingDeadline;
        bytes32 claimantEvidenceHash;
        bytes32 defendantEvidenceHash;
    }
    
    // ============ Events ============
    event DisputeFiled(
        uint256 indexed disputeId,
        uint256 indexed copyrightTokenId,
        address indexed claimant,
        ClaimType claimType
    );
    
    event DisputeResponse(
        uint256 indexed disputeId,
        address indexed defendant
    );
    
    event EvidenceSubmitted(
        uint256 indexed disputeId,
        address indexed submitter,
        bytes32 evidenceHash
    );
    
    event DisputeRuled(
        uint256 indexed disputeId,
        Ruling ruling
    );
    
    event StakeReturned(
        uint256 indexed disputeId,
        address indexed recipient,
        uint256 amount
    );
    
    // ============ Functions ============
    function fileDispute(
        uint256 copyrightTokenId,
        ClaimType claimType,
        bytes32 evidenceHash
    ) external payable returns (uint256 disputeId);
    
    function respondToDispute(
        uint256 disputeId,
        bytes32 evidenceHash
    ) external payable;
    
    function submitEvidence(
        uint256 disputeId,
        bytes32 evidenceHash
    ) external;
    
    function rule(
        uint256 disputeId,
        Ruling ruling
    ) external;
    
    function claimExpired(uint256 disputeId) external;
    
    function getDispute(uint256 disputeId) external view returns (Dispute memory);
}
```

## Implementation

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts-upgradeable/access/AccessControlUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/ReentrancyGuardUpgradeable.sol";

contract DisputeResolution is
    AccessControlUpgradeable,
    ReentrancyGuardUpgradeable,
    IDisputeResolution
{
    // ============ Constants ============
    bytes32 public constant ARBITRATOR_ROLE = keccak256("ARBITRATOR_ROLE");
    
    uint256 public constant STAKE_AMOUNT = 0.1 ether;
    uint256 public constant RESPONSE_PERIOD = 14 days;
    uint256 public constant EVIDENCE_PERIOD = 30 days;
    uint256 public constant RULING_PERIOD = 7 days;
    
    // ============ State Variables ============
    ICopyrightRegistry public copyrightRegistry;
    
    uint256 private _disputeIdCounter;
    mapping(uint256 => Dispute) private _disputes;
    mapping(uint256 => bool) private _copyrightDisputed;
    
    // ============ Initializer ============
    function initialize(
        address copyrightRegistry_,
        address admin_
    ) public initializer {
        __AccessControl_init();
        __ReentrancyGuard_init();
        
        copyrightRegistry = ICopyrightRegistry(copyrightRegistry_);
        
        _grantRole(DEFAULT_ADMIN_ROLE, admin_);
        _grantRole(ARBITRATOR_ROLE, admin_);
        
        _disputeIdCounter = 1;
    }
    
    // ============ Filing ============
    
    /// @notice File a new dispute against a copyright
    function fileDispute(
        uint256 copyrightTokenId,
        ClaimType claimType,
        bytes32 evidenceHash
    )
        external
        payable
        override
        nonReentrant
        returns (uint256 disputeId)
    {
        require(msg.value >= STAKE_AMOUNT, "Insufficient stake");
        require(evidenceHash != bytes32(0), "Evidence required");
        require(!_copyrightDisputed[copyrightTokenId], "Already disputed");
        
        // Get copyright info
        ICopyrightRegistry.Copyright memory cr = copyrightRegistry.getCopyright(copyrightTokenId);
        require(cr.owner != msg.sender, "Cannot dispute own copyright");
        require(
            cr.state == ICopyrightRegistry.CopyrightState.ACTIVE,
            "Copyright not active"
        );
        
        disputeId = _disputeIdCounter;
        unchecked { _disputeIdCounter++; }
        
        _disputes[disputeId] = Dispute({
            copyrightTokenId: copyrightTokenId,
            claimant: msg.sender,
            defendant: cr.owner,
            claimType: claimType,
            state: DisputeState.FILED,
            ruling: Ruling.PENDING,
            claimantStake: STAKE_AMOUNT,
            defendantStake: 0,
            filedAt: block.timestamp,
            responseDeadline: block.timestamp + RESPONSE_PERIOD,
            evidenceDeadline: 0,
            rulingDeadline: 0,
            claimantEvidenceHash: evidenceHash,
            defendantEvidenceHash: bytes32(0)
        });
        
        _copyrightDisputed[copyrightTokenId] = true;
        
        // Refund excess
        if (msg.value > STAKE_AMOUNT) {
            (bool success, ) = msg.sender.call{value: msg.value - STAKE_AMOUNT}("");
            require(success, "Refund failed");
        }
        
        emit DisputeFiled(disputeId, copyrightTokenId, msg.sender, claimType);
    }
    
    // ============ Response ============
    
    /// @notice Defendant responds to dispute
    function respondToDispute(
        uint256 disputeId,
        bytes32 evidenceHash
    )
        external
        payable
        override
        nonReentrant
    {
        Dispute storage dispute = _disputes[disputeId];
        
        require(dispute.state == DisputeState.FILED, "Not in FILED state");
        require(msg.sender == dispute.defendant, "Not defendant");
        require(block.timestamp <= dispute.responseDeadline, "Response deadline passed");
        require(msg.value >= STAKE_AMOUNT, "Insufficient stake");
        require(evidenceHash != bytes32(0), "Evidence required");
        
        dispute.defendantStake = STAKE_AMOUNT;
        dispute.defendantEvidenceHash = evidenceHash;
        dispute.state = DisputeState.EVIDENCE;
        dispute.evidenceDeadline = block.timestamp + EVIDENCE_PERIOD;
        
        // Refund excess
        if (msg.value > STAKE_AMOUNT) {
            (bool success, ) = msg.sender.call{value: msg.value - STAKE_AMOUNT}("");
            require(success, "Refund failed");
        }
        
        emit DisputeResponse(disputeId, msg.sender);
    }
    
    // ============ Evidence ============
    
    /// @notice Submit additional evidence
    function submitEvidence(
        uint256 disputeId,
        bytes32 evidenceHash
    ) external override {
        Dispute storage dispute = _disputes[disputeId];
        
        require(dispute.state == DisputeState.EVIDENCE, "Not in EVIDENCE state");
        require(block.timestamp <= dispute.evidenceDeadline, "Evidence deadline passed");
        require(
            msg.sender == dispute.claimant || msg.sender == dispute.defendant,
            "Not a party"
        );
        
        if (msg.sender == dispute.claimant) {
            dispute.claimantEvidenceHash = evidenceHash;
        } else {
            dispute.defendantEvidenceHash = evidenceHash;
        }
        
        emit EvidenceSubmitted(disputeId, msg.sender, evidenceHash);
    }
    
    // ============ Ruling ============
    
    /// @notice Arbitrator issues ruling
    function rule(
        uint256 disputeId,
        Ruling ruling
    )
        external
        override
        onlyRole(ARBITRATOR_ROLE)
        nonReentrant
    {
        Dispute storage dispute = _disputes[disputeId];
        
        require(
            dispute.state == DisputeState.EVIDENCE ||
            (dispute.state == DisputeState.FILED && 
             block.timestamp > dispute.responseDeadline),
            "Cannot rule yet"
        );
        require(ruling != Ruling.PENDING, "Invalid ruling");
        
        dispute.ruling = ruling;
        dispute.state = DisputeState.RESOLVED;
        
        // Handle stakes based on ruling
        if (ruling == Ruling.CLAIMANT_WINS) {
            // Claimant gets both stakes
            uint256 totalStake = dispute.claimantStake + dispute.defendantStake;
            (bool success, ) = dispute.claimant.call{value: totalStake}("");
            require(success, "Transfer failed");
            
            emit StakeReturned(disputeId, dispute.claimant, totalStake);
            
            // Update copyright state to REVOKED
            // (requires CopyrightRegistry integration)
            
        } else if (ruling == Ruling.DEFENDANT_WINS) {
            // Defendant gets both stakes
            uint256 totalStake = dispute.claimantStake + dispute.defendantStake;
            (bool success, ) = dispute.defendant.call{value: totalStake}("");
            require(success, "Transfer failed");
            
            emit StakeReturned(disputeId, dispute.defendant, totalStake);
            
        } else if (ruling == Ruling.SPLIT) {
            // Return stakes to both parties
            (bool success1, ) = dispute.claimant.call{value: dispute.claimantStake}("");
            (bool success2, ) = dispute.defendant.call{value: dispute.defendantStake}("");
            require(success1 && success2, "Transfer failed");
            
            emit StakeReturned(disputeId, dispute.claimant, dispute.claimantStake);
            emit StakeReturned(disputeId, dispute.defendant, dispute.defendantStake);
        }
        
        _copyrightDisputed[dispute.copyrightTokenId] = false;
        
        emit DisputeRuled(disputeId, ruling);
    }
    
    // ============ Expiration ============
    
    /// @notice Handle expired disputes (defendant didn't respond)
    function claimExpired(uint256 disputeId) external nonReentrant {
        Dispute storage dispute = _disputes[disputeId];
        
        require(dispute.state == DisputeState.FILED, "Not in FILED state");
        require(block.timestamp > dispute.responseDeadline, "Not expired");
        
        dispute.state = DisputeState.EXPIRED;
        dispute.ruling = Ruling.CLAIMANT_WINS;
        
        // Return stake to claimant (defendant forfeited)
        (bool success, ) = dispute.claimant.call{value: dispute.claimantStake}("");
        require(success, "Transfer failed");
        
        _copyrightDisputed[dispute.copyrightTokenId] = false;
        
        emit StakeReturned(disputeId, dispute.claimant, dispute.claimantStake);
        emit DisputeRuled(disputeId, Ruling.CLAIMANT_WINS);
    }
    
    // ============ View Functions ============
    
    function getDispute(uint256 disputeId)
        external
        view
        override
        returns (Dispute memory)
    {
        return _disputes[disputeId];
    }
    
    function isDisputed(uint256 copyrightTokenId) external view returns (bool) {
        return _copyrightDisputed[copyrightTokenId];
    }
}
```

## Evidence Storage

Evidence is stored off-chain with only hashes recorded on-chain:

```typescript
interface DisputeEvidence {
  disputeId: number;
  party: 'claimant' | 'defendant';
  
  // Evidence items
  items: {
    type: 'document' | 'audio' | 'timestamp' | 'contract' | 'other';
    description: string;
    arweaveTxId: string;  // Permanent storage
    ipfsCid?: string;     // Fast retrieval
    hash: string;         // SHA256 of content
  }[];
  
  // Computed evidence hash (submitted on-chain)
  evidenceHash: string;  // Keccak256 of all item hashes
}
```

## Claim Types

| Type | Description | Required Evidence |
|------|-------------|-------------------|
| `PRIOR_ART` | Claimant registered first | Timestamp proof, earlier registration |
| `OWNERSHIP` | Claimant is true owner | Ownership documents, contracts |
| `DERIVATIVE` | Work is derivative | Original work, comparison analysis |

## Timelines

| Phase | Duration | Actions |
|-------|----------|---------|
| Response | 14 days | Defendant must respond and stake |
| Evidence | 30 days | Both parties submit evidence |
| Ruling | 7 days | Arbitrator reviews and decides |

## Gas Estimates

| Function | Gas (avg) | USD @ 1 gwei |
|----------|-----------|--------------|
| `fileDispute` | ~180,000 | ~$0.018 |
| `respondToDispute` | ~120,000 | ~$0.012 |
| `submitEvidence` | ~60,000 | ~$0.006 |
| `rule` | ~150,000 | ~$0.015 |

{% hint style="warning" %}
**Stake Risk**: Filing or responding to a dispute requires a 0.1 ETH stake. Losing party forfeits their stake to the winner.
{% endhint %}
