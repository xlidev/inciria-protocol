---
description: CopyrightRegistry Smart Contract Implementation
---

# CopyrightRegistry Contract

## Overview

The CopyrightRegistry contract is the core contract handling copyright registration, ownership tracking, and NFT minting for music fingerprints.

## Contract Address

| Network | Address | Status |
|---------|---------|--------|
| Arbitrum One | `0x...` | Production |
| Arbitrum Sepolia | `0x...` | Testnet |

## Interface

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

interface ICopyrightRegistry {
    // ============ Enums ============
    enum CopyrightState {
        PENDING,      // Awaiting confirmation
        ACTIVE,       // Registered and active
        DISPUTED,     // Under dispute
        TRANSFERRED,  // Ownership transferred
        REVOKED       // Revoked (dispute lost)
    }
    
    // ============ Structs ============
    struct Copyright {
        bytes32 fingerprintHash;
        bytes32 arweaveTxId;
        bytes32 metadataHash;
        address owner;
        uint40 registrationTime;
        CopyrightState state;
    }
    
    // ============ Events ============
    event CopyrightRegistered(
        uint256 indexed tokenId,
        bytes32 indexed fingerprintHash,
        address indexed owner,
        bytes32 arweaveTxId,
        uint256 timestamp
    );
    
    event CopyrightTransferred(
        uint256 indexed tokenId,
        address indexed from,
        address indexed to,
        uint256 timestamp
    );
    
    event CopyrightStateChanged(
        uint256 indexed tokenId,
        CopyrightState oldState,
        CopyrightState newState
    );
    
    // ============ Functions ============
    function register(
        bytes32 fingerprintHash,
        bytes32 arweaveTxId,
        bytes32 metadataHash
    ) external payable returns (uint256 tokenId);
    
    function registerBatch(
        bytes32[] calldata fingerprintHashes,
        bytes32[] calldata arweaveTxIds,
        bytes32[] calldata metadataHashes
    ) external payable returns (uint256[] memory tokenIds);
    
    function transferCopyright(
        uint256 tokenId,
        address to
    ) external;
    
    function getCopyright(
        uint256 tokenId
    ) external view returns (Copyright memory);
    
    function getByFingerprintHash(
        bytes32 fingerprintHash
    ) external view returns (uint256 tokenId, Copyright memory);
    
    function exists(
        bytes32 fingerprintHash
    ) external view returns (bool);
}
```

## Implementation

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts-upgradeable/token/ERC1155/ERC1155Upgradeable.sol";
import "@openzeppelin/contracts-upgradeable/access/AccessControlUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/ReentrancyGuardUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/PausableUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";

contract CopyrightRegistry is
    ERC1155Upgradeable,
    AccessControlUpgradeable,
    ReentrancyGuardUpgradeable,
    PausableUpgradeable,
    UUPSUpgradeable,
    ICopyrightRegistry
{
    // ============ Constants ============
    bytes32 public constant OPERATOR_ROLE = keccak256("OPERATOR_ROLE");
    bytes32 public constant UPGRADER_ROLE = keccak256("UPGRADER_ROLE");
    bytes32 public constant FEE_MANAGER_ROLE = keccak256("FEE_MANAGER_ROLE");
    
    uint256 public constant MAX_BATCH_SIZE = 100;
    
    // ============ State Variables ============
    uint256 private _tokenIdCounter;
    uint256 public registrationFee;
    address public feeRecipient;
    
    // Mappings
    mapping(uint256 => Copyright) private _copyrights;
    mapping(bytes32 => uint256) private _fingerprintToTokenId;
    mapping(bytes32 => bool) private _arweaveTxExists;
    
    // ============ Modifiers ============
    modifier validFingerprintHash(bytes32 hash) {
        require(hash != bytes32(0), "Invalid fingerprint hash");
        _;
    }
    
    modifier notRegistered(bytes32 fingerprintHash) {
        require(
            _fingerprintToTokenId[fingerprintHash] == 0,
            "Fingerprint already registered"
        );
        _;
    }
    
    modifier onlyTokenOwner(uint256 tokenId) {
        require(
            _copyrights[tokenId].owner == msg.sender,
            "Not token owner"
        );
        _;
    }
    
    modifier inState(uint256 tokenId, CopyrightState requiredState) {
        require(
            _copyrights[tokenId].state == requiredState,
            "Invalid copyright state"
        );
        _;
    }
    
    // ============ Initializer ============
    function initialize(
        string memory uri_,
        address admin_,
        uint256 registrationFee_,
        address feeRecipient_
    ) public initializer {
        __ERC1155_init(uri_);
        __AccessControl_init();
        __ReentrancyGuard_init();
        __Pausable_init();
        __UUPSUpgradeable_init();
        
        _grantRole(DEFAULT_ADMIN_ROLE, admin_);
        _grantRole(OPERATOR_ROLE, admin_);
        _grantRole(UPGRADER_ROLE, admin_);
        _grantRole(FEE_MANAGER_ROLE, admin_);
        
        registrationFee = registrationFee_;
        feeRecipient = feeRecipient_;
        _tokenIdCounter = 1; // Start from 1
    }
    
    // ============ Registration Functions ============
    
    /// @notice Register a new copyright
    /// @param fingerprintHash Keccak256 hash of the audio fingerprint
    /// @param arweaveTxId Arweave transaction ID storing fingerprint data
    /// @param metadataHash Hash of the metadata JSON
    /// @return tokenId The newly minted token ID
    function register(
        bytes32 fingerprintHash,
        bytes32 arweaveTxId,
        bytes32 metadataHash
    )
        external
        payable
        override
        nonReentrant
        whenNotPaused
        validFingerprintHash(fingerprintHash)
        notRegistered(fingerprintHash)
        returns (uint256 tokenId)
    {
        require(msg.value >= registrationFee, "Insufficient fee");
        require(arweaveTxId != bytes32(0), "Invalid Arweave TX");
        
        tokenId = _tokenIdCounter;
        unchecked { _tokenIdCounter++; }
        
        // Store copyright data
        _copyrights[tokenId] = Copyright({
            fingerprintHash: fingerprintHash,
            arweaveTxId: arweaveTxId,
            metadataHash: metadataHash,
            owner: msg.sender,
            registrationTime: uint40(block.timestamp),
            state: CopyrightState.ACTIVE
        });
        
        // Update mappings
        _fingerprintToTokenId[fingerprintHash] = tokenId;
        _arweaveTxExists[arweaveTxId] = true;
        
        // Mint NFT
        _mint(msg.sender, tokenId, 1, "");
        
        // Transfer fee
        if (registrationFee > 0) {
            (bool success, ) = feeRecipient.call{value: registrationFee}("");
            require(success, "Fee transfer failed");
        }
        
        // Refund excess
        if (msg.value > registrationFee) {
            (bool refundSuccess, ) = msg.sender.call{
                value: msg.value - registrationFee
            }("");
            require(refundSuccess, "Refund failed");
        }
        
        emit CopyrightRegistered(
            tokenId,
            fingerprintHash,
            msg.sender,
            arweaveTxId,
            block.timestamp
        );
    }
    
    /// @notice Register multiple copyrights in batch
    function registerBatch(
        bytes32[] calldata fingerprintHashes,
        bytes32[] calldata arweaveTxIds,
        bytes32[] calldata metadataHashes
    )
        external
        payable
        override
        nonReentrant
        whenNotPaused
        returns (uint256[] memory tokenIds)
    {
        uint256 count = fingerprintHashes.length;
        require(count > 0, "Empty batch");
        require(count <= MAX_BATCH_SIZE, "Batch too large");
        require(
            count == arweaveTxIds.length && 
            count == metadataHashes.length,
            "Array length mismatch"
        );
        
        uint256 totalFee = registrationFee * count;
        require(msg.value >= totalFee, "Insufficient fee");
        
        tokenIds = new uint256[](count);
        
        for (uint256 i = 0; i < count; ) {
            bytes32 fpHash = fingerprintHashes[i];
            
            require(fpHash != bytes32(0), "Invalid fingerprint hash");
            require(
                _fingerprintToTokenId[fpHash] == 0,
                "Fingerprint already registered"
            );
            
            uint256 tokenId = _tokenIdCounter;
            unchecked { _tokenIdCounter++; }
            
            _copyrights[tokenId] = Copyright({
                fingerprintHash: fpHash,
                arweaveTxId: arweaveTxIds[i],
                metadataHash: metadataHashes[i],
                owner: msg.sender,
                registrationTime: uint40(block.timestamp),
                state: CopyrightState.ACTIVE
            });
            
            _fingerprintToTokenId[fpHash] = tokenId;
            _arweaveTxExists[arweaveTxIds[i]] = true;
            
            _mint(msg.sender, tokenId, 1, "");
            
            tokenIds[i] = tokenId;
            
            emit CopyrightRegistered(
                tokenId,
                fpHash,
                msg.sender,
                arweaveTxIds[i],
                block.timestamp
            );
            
            unchecked { i++; }
        }
        
        // Transfer fees
        if (totalFee > 0) {
            (bool success, ) = feeRecipient.call{value: totalFee}("");
            require(success, "Fee transfer failed");
        }
        
        // Refund excess
        if (msg.value > totalFee) {
            (bool refundSuccess, ) = msg.sender.call{
                value: msg.value - totalFee
            }("");
            require(refundSuccess, "Refund failed");
        }
    }
    
    // ============ Transfer Functions ============
    
    /// @notice Transfer copyright ownership
    function transferCopyright(
        uint256 tokenId,
        address to
    )
        external
        override
        nonReentrant
        onlyTokenOwner(tokenId)
        inState(tokenId, CopyrightState.ACTIVE)
    {
        require(to != address(0), "Invalid recipient");
        require(to != msg.sender, "Cannot transfer to self");
        
        address from = msg.sender;
        
        // Update ownership
        _copyrights[tokenId].owner = to;
        _copyrights[tokenId].state = CopyrightState.TRANSFERRED;
        
        // Transfer NFT
        _safeTransferFrom(from, to, tokenId, 1, "");
        
        // Reset state to ACTIVE for new owner
        _copyrights[tokenId].state = CopyrightState.ACTIVE;
        
        emit CopyrightTransferred(tokenId, from, to, block.timestamp);
    }
    
    // ============ View Functions ============
    
    function getCopyright(uint256 tokenId)
        external
        view
        override
        returns (Copyright memory)
    {
        require(_copyrights[tokenId].owner != address(0), "Token not found");
        return _copyrights[tokenId];
    }
    
    function getByFingerprintHash(bytes32 fingerprintHash)
        external
        view
        override
        returns (uint256 tokenId, Copyright memory copyright)
    {
        tokenId = _fingerprintToTokenId[fingerprintHash];
        require(tokenId != 0, "Fingerprint not registered");
        copyright = _copyrights[tokenId];
    }
    
    function exists(bytes32 fingerprintHash)
        external
        view
        override
        returns (bool)
    {
        return _fingerprintToTokenId[fingerprintHash] != 0;
    }
    
    function totalRegistrations() external view returns (uint256) {
        return _tokenIdCounter - 1;
    }
    
    // ============ Admin Functions ============
    
    function setRegistrationFee(uint256 newFee)
        external
        onlyRole(FEE_MANAGER_ROLE)
    {
        registrationFee = newFee;
    }
    
    function setFeeRecipient(address newRecipient)
        external
        onlyRole(FEE_MANAGER_ROLE)
    {
        require(newRecipient != address(0), "Invalid recipient");
        feeRecipient = newRecipient;
    }
    
    function pause() external onlyRole(OPERATOR_ROLE) {
        _pause();
    }
    
    function unpause() external onlyRole(OPERATOR_ROLE) {
        _unpause();
    }
    
    // ============ Internal Functions ============
    
    function _authorizeUpgrade(address newImplementation)
        internal
        override
        onlyRole(UPGRADER_ROLE)
    {}
    
    // ============ ERC1155 Overrides ============
    
    function supportsInterface(bytes4 interfaceId)
        public
        view
        override(ERC1155Upgradeable, AccessControlUpgradeable)
        returns (bool)
    {
        return super.supportsInterface(interfaceId);
    }
}
```

## Gas Estimates

| Function | Gas (avg) | Gas (max) | USD @ 1 gwei |
|----------|-----------|-----------|--------------|
| `register` | ~150,000 | ~180,000 | ~$0.015 |
| `registerBatch(10)` | ~750,000 | ~900,000 | ~$0.075 |
| `registerBatch(100)` | ~6,500,000 | ~8,000,000 | ~$0.65 |
| `transferCopyright` | ~85,000 | ~100,000 | ~$0.009 |
| `getCopyright` | ~5,000 | ~6,000 | Free (view) |

## Events

### CopyrightRegistered

Emitted when a new copyright is registered.

```solidity
event CopyrightRegistered(
    uint256 indexed tokenId,      // The minted NFT token ID
    bytes32 indexed fingerprintHash, // Fingerprint hash for indexing
    address indexed owner,        // Owner address
    bytes32 arweaveTxId,         // Arweave storage reference
    uint256 timestamp            // Registration timestamp
);
```

**Indexed Parameters:**
- `tokenId`: Allows filtering by specific token
- `fingerprintHash`: Allows searching by fingerprint
- `owner`: Allows filtering registrations by owner

### CopyrightTransferred

Emitted when copyright ownership changes.

```solidity
event CopyrightTransferred(
    uint256 indexed tokenId,
    address indexed from,
    address indexed to,
    uint256 timestamp
);
```

## Security Considerations

### Reentrancy Protection

All state-changing functions use `nonReentrant` modifier from OpenZeppelin.

### Access Control

| Role | Permissions |
|------|------------|
| `DEFAULT_ADMIN_ROLE` | Grant/revoke all roles |
| `OPERATOR_ROLE` | Pause/unpause contract |
| `UPGRADER_ROLE` | Authorize upgrades |
| `FEE_MANAGER_ROLE` | Update fees |

### Upgrade Safety

- UUPS proxy pattern with timelock (48 hours)
- Upgrade requires `UPGRADER_ROLE`
- Multi-sig recommended for admin address

{% hint style="warning" %}
**Important**: Always verify the contract address before interacting. Use official sources only.
{% endhint %}
