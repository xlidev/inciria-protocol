---
description: RoyaltyDistributor Smart Contract for Automated Royalty Splits
---

# RoyaltyDistributor Contract

## Overview

The RoyaltyDistributor contract enables copyright holders to configure royalty splits and automatically distribute payments to multiple recipients.

## Contract Address

| Network | Address | Status |
|---------|---------|--------|
| Arbitrum One | `0x...` | Production |
| Arbitrum Sepolia | `0x...` | Testnet |

## Key Features

- **Configurable Splits**: Up to 10 recipients per copyright
- **Multi-Token Support**: ETH and any ERC20 token
- **Lock Mechanism**: Optionally lock splits permanently
- **Claim System**: Recipients claim accumulated royalties
- **ERC-2981 Compatible**: Standard royalty info interface

## Interface

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

interface IRoyaltyDistributor {
    // ============ Structs ============
    struct RoyaltyConfig {
        address[] recipients;
        uint256[] shares;       // Basis points (sum must = 10000)
        bool locked;            // If true, cannot be modified
    }
    
    struct ClaimableBalance {
        address token;          // address(0) for ETH
        uint256 amount;
    }
    
    // ============ Events ============
    event RoyaltyConfigured(
        uint256 indexed tokenId,
        address[] recipients,
        uint256[] shares,
        bool locked
    );
    
    event RoyaltyDistributed(
        uint256 indexed tokenId,
        address indexed token,
        uint256 totalAmount,
        uint256 timestamp
    );
    
    event RoyaltyClaimed(
        address indexed recipient,
        address indexed token,
        uint256 amount
    );
    
    event RoyaltyLocked(uint256 indexed tokenId);
    
    // ============ Functions ============
    function configureRoyalties(
        uint256 tokenId,
        address[] calldata recipients,
        uint256[] calldata shares
    ) external;
    
    function lockRoyalties(uint256 tokenId) external;
    
    function distribute(
        uint256 tokenId,
        address token,
        uint256 amount
    ) external payable;
    
    function claim(address token) external;
    
    function claimAll() external;
    
    function getClaimable(
        address recipient
    ) external view returns (ClaimableBalance[] memory);
    
    function getRoyaltyConfig(
        uint256 tokenId
    ) external view returns (RoyaltyConfig memory);
    
    // ERC-2981
    function royaltyInfo(
        uint256 tokenId,
        uint256 salePrice
    ) external view returns (address receiver, uint256 royaltyAmount);
}
```

## Implementation

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts-upgradeable/access/OwnableUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/ReentrancyGuardUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/token/ERC20/IERC20Upgradeable.sol";
import "@openzeppelin/contracts-upgradeable/token/ERC20/utils/SafeERC20Upgradeable.sol";
import "@openzeppelin/contracts-upgradeable/interfaces/IERC2981Upgradeable.sol";

contract RoyaltyDistributor is
    OwnableUpgradeable,
    ReentrancyGuardUpgradeable,
    IERC2981Upgradeable,
    IRoyaltyDistributor
{
    using SafeERC20Upgradeable for IERC20Upgradeable;
    
    // ============ Constants ============
    uint256 public constant BASIS_POINTS = 10000;
    uint256 public constant MAX_RECIPIENTS = 10;
    uint256 public constant DEFAULT_ROYALTY_BPS = 500; // 5%
    
    // ============ State Variables ============
    ICopyrightRegistry public copyrightRegistry;
    
    // tokenId => RoyaltyConfig
    mapping(uint256 => RoyaltyConfig) private _royaltyConfigs;
    
    // recipient => token => claimable amount
    mapping(address => mapping(address => uint256)) private _claimable;
    
    // recipient => list of tokens with claimable balance
    mapping(address => address[]) private _claimableTokens;
    
    // ============ Initializer ============
    function initialize(
        address copyrightRegistry_
    ) public initializer {
        __Ownable_init();
        __ReentrancyGuard_init();
        
        copyrightRegistry = ICopyrightRegistry(copyrightRegistry_);
    }
    
    // ============ Configuration ============
    
    /// @notice Configure royalty splits for a copyright
    /// @param tokenId The copyright token ID
    /// @param recipients Array of recipient addresses
    /// @param shares Array of shares in basis points (must sum to 10000)
    function configureRoyalties(
        uint256 tokenId,
        address[] calldata recipients,
        uint256[] calldata shares
    ) external override {
        // Verify ownership
        ICopyrightRegistry.Copyright memory cr = copyrightRegistry.getCopyright(tokenId);
        require(cr.owner == msg.sender, "Not copyright owner");
        
        // Check if already locked
        require(!_royaltyConfigs[tokenId].locked, "Royalties locked");
        
        // Validate inputs
        require(recipients.length > 0, "No recipients");
        require(recipients.length <= MAX_RECIPIENTS, "Too many recipients");
        require(recipients.length == shares.length, "Length mismatch");
        
        // Validate shares sum to 10000
        uint256 totalShares;
        for (uint256 i = 0; i < shares.length; ) {
            require(recipients[i] != address(0), "Invalid recipient");
            require(shares[i] > 0, "Zero share");
            totalShares += shares[i];
            unchecked { i++; }
        }
        require(totalShares == BASIS_POINTS, "Shares must sum to 10000");
        
        // Store configuration
        _royaltyConfigs[tokenId] = RoyaltyConfig({
            recipients: recipients,
            shares: shares,
            locked: false
        });
        
        emit RoyaltyConfigured(tokenId, recipients, shares, false);
    }
    
    /// @notice Lock royalty configuration permanently
    function lockRoyalties(uint256 tokenId) external override {
        ICopyrightRegistry.Copyright memory cr = copyrightRegistry.getCopyright(tokenId);
        require(cr.owner == msg.sender, "Not copyright owner");
        require(_royaltyConfigs[tokenId].recipients.length > 0, "Not configured");
        require(!_royaltyConfigs[tokenId].locked, "Already locked");
        
        _royaltyConfigs[tokenId].locked = true;
        
        emit RoyaltyLocked(tokenId);
    }
    
    // ============ Distribution ============
    
    /// @notice Distribute royalties to configured recipients
    /// @param tokenId The copyright token ID
    /// @param token Token address (address(0) for ETH)
    /// @param amount Amount to distribute (ignored for ETH, uses msg.value)
    function distribute(
        uint256 tokenId,
        address token,
        uint256 amount
    ) external payable override nonReentrant {
        RoyaltyConfig storage config = _royaltyConfigs[tokenId];
        require(config.recipients.length > 0, "Royalties not configured");
        
        uint256 totalAmount;
        
        if (token == address(0)) {
            // ETH distribution
            totalAmount = msg.value;
            require(totalAmount > 0, "No ETH sent");
        } else {
            // ERC20 distribution
            totalAmount = amount;
            require(totalAmount > 0, "Zero amount");
            
            // Transfer tokens to this contract
            IERC20Upgradeable(token).safeTransferFrom(
                msg.sender,
                address(this),
                totalAmount
            );
        }
        
        // Calculate and credit each recipient
        for (uint256 i = 0; i < config.recipients.length; ) {
            address recipient = config.recipients[i];
            uint256 share = config.shares[i];
            
            uint256 recipientAmount = (totalAmount * share) / BASIS_POINTS;
            
            if (recipientAmount > 0) {
                _addClaimable(recipient, token, recipientAmount);
            }
            
            unchecked { i++; }
        }
        
        emit RoyaltyDistributed(tokenId, token, totalAmount, block.timestamp);
    }
    
    // ============ Claiming ============
    
    /// @notice Claim accumulated royalties for a specific token
    function claim(address token) external override nonReentrant {
        uint256 amount = _claimable[msg.sender][token];
        require(amount > 0, "Nothing to claim");
        
        _claimable[msg.sender][token] = 0;
        _removeFromClaimableTokens(msg.sender, token);
        
        if (token == address(0)) {
            // ETH
            (bool success, ) = msg.sender.call{value: amount}("");
            require(success, "ETH transfer failed");
        } else {
            // ERC20
            IERC20Upgradeable(token).safeTransfer(msg.sender, amount);
        }
        
        emit RoyaltyClaimed(msg.sender, token, amount);
    }
    
    /// @notice Claim all accumulated royalties
    function claimAll() external override nonReentrant {
        address[] memory tokens = _claimableTokens[msg.sender];
        require(tokens.length > 0, "Nothing to claim");
        
        for (uint256 i = 0; i < tokens.length; ) {
            address token = tokens[i];
            uint256 amount = _claimable[msg.sender][token];
            
            if (amount > 0) {
                _claimable[msg.sender][token] = 0;
                
                if (token == address(0)) {
                    (bool success, ) = msg.sender.call{value: amount}("");
                    require(success, "ETH transfer failed");
                } else {
                    IERC20Upgradeable(token).safeTransfer(msg.sender, amount);
                }
                
                emit RoyaltyClaimed(msg.sender, token, amount);
            }
            
            unchecked { i++; }
        }
        
        // Clear token list
        delete _claimableTokens[msg.sender];
    }
    
    // ============ View Functions ============
    
    function getClaimable(address recipient)
        external
        view
        override
        returns (ClaimableBalance[] memory)
    {
        address[] memory tokens = _claimableTokens[recipient];
        ClaimableBalance[] memory balances = new ClaimableBalance[](tokens.length);
        
        for (uint256 i = 0; i < tokens.length; i++) {
            balances[i] = ClaimableBalance({
                token: tokens[i],
                amount: _claimable[recipient][tokens[i]]
            });
        }
        
        return balances;
    }
    
    function getRoyaltyConfig(uint256 tokenId)
        external
        view
        override
        returns (RoyaltyConfig memory)
    {
        return _royaltyConfigs[tokenId];
    }
    
    // ============ ERC-2981 ============
    
    /// @notice ERC-2981 royalty info for marketplaces
    function royaltyInfo(
        uint256 tokenId,
        uint256 salePrice
    )
        external
        view
        override
        returns (address receiver, uint256 royaltyAmount)
    {
        RoyaltyConfig storage config = _royaltyConfigs[tokenId];
        
        if (config.recipients.length > 0) {
            // Return this contract as receiver for distribution
            receiver = address(this);
            royaltyAmount = (salePrice * DEFAULT_ROYALTY_BPS) / BASIS_POINTS;
        } else {
            // Default to copyright owner
            ICopyrightRegistry.Copyright memory cr = copyrightRegistry.getCopyright(tokenId);
            receiver = cr.owner;
            royaltyAmount = (salePrice * DEFAULT_ROYALTY_BPS) / BASIS_POINTS;
        }
    }
    
    function supportsInterface(bytes4 interfaceId)
        public
        view
        virtual
        returns (bool)
    {
        return interfaceId == type(IERC2981Upgradeable).interfaceId;
    }
    
    // ============ Internal Functions ============
    
    function _addClaimable(
        address recipient,
        address token,
        uint256 amount
    ) internal {
        if (_claimable[recipient][token] == 0) {
            _claimableTokens[recipient].push(token);
        }
        _claimable[recipient][token] += amount;
    }
    
    function _removeFromClaimableTokens(
        address recipient,
        address token
    ) internal {
        address[] storage tokens = _claimableTokens[recipient];
        for (uint256 i = 0; i < tokens.length; i++) {
            if (tokens[i] == token) {
                tokens[i] = tokens[tokens.length - 1];
                tokens.pop();
                break;
            }
        }
    }
    
    // ============ Receive ETH ============
    receive() external payable {}
}
```

## Usage Examples

### Configure Royalty Split

```typescript
import { ethers } from 'ethers';

const royaltyDistributor = new ethers.Contract(
  ROYALTY_DISTRIBUTOR_ADDRESS,
  RoyaltyDistributorABI,
  signer
);

// Configure 50% artist, 30% producer, 20% label
await royaltyDistributor.configureRoyalties(
  tokenId,
  [artistAddress, producerAddress, labelAddress],
  [5000, 3000, 2000]  // Basis points (50%, 30%, 20%)
);

// Lock configuration permanently
await royaltyDistributor.lockRoyalties(tokenId);
```

### Distribute Royalties

```typescript
// Distribute ETH
await royaltyDistributor.distribute(
  tokenId,
  ethers.ZeroAddress,  // ETH
  0,
  { value: ethers.parseEther('1.0') }
);

// Distribute USDC
const usdc = new ethers.Contract(USDC_ADDRESS, ERC20_ABI, signer);
await usdc.approve(ROYALTY_DISTRIBUTOR_ADDRESS, amount);
await royaltyDistributor.distribute(tokenId, USDC_ADDRESS, amount);
```

### Claim Royalties

```typescript
// Check claimable balances
const balances = await royaltyDistributor.getClaimable(myAddress);
console.log('Claimable:', balances);

// Claim all tokens
await royaltyDistributor.claimAll();

// Or claim specific token
await royaltyDistributor.claim(ethers.ZeroAddress);  // ETH
```

## Gas Estimates

| Function | Gas (avg) | USD @ 1 gwei |
|----------|-----------|--------------|
| `configureRoyalties` (3 recipients) | ~120,000 | ~$0.012 |
| `distribute` (ETH, 3 recipients) | ~85,000 | ~$0.009 |
| `claim` | ~45,000 | ~$0.005 |
| `claimAll` (3 tokens) | ~120,000 | ~$0.012 |

{% hint style="info" %}
**Marketplace Integration**: The contract implements ERC-2981 for automatic royalty collection on NFT marketplaces like OpenSea.
{% endhint %}
