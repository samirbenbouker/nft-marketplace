# 🛒 NFT Marketplace (ERC721) — Fixed-Price Listings with ERC20 Payments

## 📌 Overview

`NftMarketplace` is a minimal, decentralized **fixed-price NFT marketplace** for **ERC721 tokens**, where sellers can list NFTs and buyers can purchase them using a specified **ERC20 payment token** (e.g., WETH, USDC, etc.).

Key characteristics:

* **Listing / cancel / update / buy** flows
* Uses **SafeERC20** for robust ERC20 transfers
* Uses a **pull-over-push** payout pattern via `withdrawProceeds()`
* Protected against reentrancy with **ReentrancyGuard**
* Designed for simplicity (no bids/offers, no auctions)

---

## 🧱 Tech Stack & Standards

* Solidity `^0.8.19`
* OpenZeppelin:

  * `IERC721`
  * `IERC20`
  * `SafeERC20`
  * `ReentrancyGuard`

---

## 🧠 High-Level Architecture

### Core Concepts

* **Listings:** stored per `(nftAddress, tokenId)`
* **Payment Token:** an ERC20 used for purchases
* **Proceeds:** tracked per seller and withdrawn later

### Storage Layout

```solidity
IERC20 private s_paymentToken;
mapping(address => mapping(uint256 => Listing)) private s_listings;
mapping(address => uint256) private s_proceeds;
```

* `s_listings[nft][tokenId]` → current listing `{price, seller}`
* `s_proceeds[seller]` → escrowed sale revenue for the seller (withdrawal-based)

---

## 🧾 Listing Model

### `Listing` struct

```solidity
struct Listing {
    uint256 price;
    address seller;
}
```

A listing exists when:

* `listing.price > 0`

---

## 🔐 Errors & Safety Checks

The contract uses **custom errors** (gas efficient, clear intent):

* `AlreadyListed(nft, tokenId)`
* `NotListed(nft, tokenId)`
* `NotOwner()`
* `NotApprovedForMarketplace()`
* `PriceMustBeAboveZero()`
* `NoProceeds()`

---

## ✅ Core Functions

### 1) Deploying the Marketplace

```solidity
constructor(address paymentToken)
```

* Sets the ERC20 token used for purchases.
* ⚠️ Note: Not all ERC20 tokens behave safely—this is why `SafeERC20` is used.

---

### 2) Listing an NFT

```solidity
function listItem(address nftAddress, uint256 tokenId, uint256 price)
```

**Requirements**

* Not already listed (`notListed`)
* Caller is owner (`isOwner`)
* `price > 0`
* NFT approved for this marketplace:

  ```solidity
  nft.getApproved(tokenId) == address(this)
  ```

**Effects**

* Stores listing in `s_listings`
* Emits:

  * `ItemListed(seller, nftAddress, tokenId, price)`

**Why approval matters**
The marketplace must be authorized to transfer the NFT on sale.

---

### 3) Canceling a Listing

```solidity
function cancelListing(address nftAddress, uint256 tokenId)
```

**Requirements**

* Caller is owner
* Item is currently listed

**Effects**

* Deletes listing
* Emits `ItemCanceled`

---

### 4) Buying a Listed NFT

```solidity
function buyItem(address nftAddress, uint256 tokenId)
```

**Requirements**

* Item must be listed
* `nonReentrant` protection

**Effects (important order)**

1. Reads listing into memory
2. Increases seller proceeds:

   ```solidity
   s_proceeds[seller] += price;
   ```
3. Deletes listing (prevents double-buy)
4. Transfers ERC20 from buyer to marketplace:

   ```solidity
   safeTransferFrom(buyer, address(this), price)
   ```
5. Transfers NFT from seller to buyer:

   ```solidity
   safeTransferFrom(seller, buyer, tokenId)
   ```
6. Emits `ItemBought`

✅ **Pattern used:** **Pull-over-Push Payments**
Instead of sending payment directly to seller during `buyItem`, the contract credits `s_proceeds` and the seller withdraws later.

This reduces risk from:

* reverting fallback functions
* unexpected recipient behavior

---

### 5) Updating a Listing

```solidity
function updateListing(address nftAddress, uint256 tokenId, uint256 newPrice)
```

**Requirements**

* Must be listed
* Caller is owner
* `newPrice > 0`
* `nonReentrant`

**Effects**

* Updates price in storage
* Emits `ItemListed` again (same event reused for updates)

---

### 6) Withdrawing Proceeds

```solidity
function withdrawProceeds()
```

**Requirements**

* Caller must have proceeds > 0

**Effects**

* Sets proceeds to `0` first (**CEI pattern**)
* Transfers payment token to seller with `SafeERC20.safeTransfer`

✅ This avoids reentrancy issues and ensures safe payout logic.

---

## 🔎 View Functions (Getters)

* `getListing(nftAddress, tokenId)` → returns listing data
* `getProceeds(seller)` → returns withdrawable balance
* `getPaymentToken()` → returns ERC20 payment token address

---

## 🔐 Key Design Patterns

### 1) Pull-over-Push Payments

Sellers withdraw later via `withdrawProceeds()` instead of receiving payment immediately.

### 2) Reentrancy Protection

`buyItem()` and `updateListing()` use `nonReentrant`.

### 3) Checks-Effects-Interactions (CEI)

State is updated before performing external calls, especially in withdrawals.

### 4) Explicit Ownership + Approval Checks

* Only NFT owners can list/cancel/update.
* NFT must explicitly approve marketplace.

### 5) SafeERC20 Compatibility Layer

Uses `SafeERC20` to handle ERC20 tokens that:

* don’t return booleans
* behave non-standardly

---

## ⚠️ Known Limitations / Notes

* No offer/bid system (fixed-price only)
* No royalty support (EIP-2981 not implemented)
* Approval check uses `getApproved(tokenId)` (single approval).
  If users use `setApprovalForAll`, you may want to also support `isApprovedForAll`.
* `buyItem()` is marked `payable` but does not use `msg.value` (not harmful, but unnecessary)

---

## 🧪 Suggested Test Coverage (if you’re adding tests)

**Listing**

* Reverts if price is 0
* Reverts if not owner
* Reverts if not approved
* Stores listing correctly + emits event

**Buying**

* Transfers ERC20 correctly
* Transfers NFT correctly
* Deletes listing
* Credits proceeds properly
* Prevents reentrancy / double buys

**Withdraw**

* Reverts on 0 proceeds
* Transfers exact proceeds and resets balance
