# Blockchain Token & NFT Deployment — ERC-20 & ERC-721

**Blockchain Technologies (MSCFTD1) — National College of Ireland**
Author: Fahad Abdul Latheef (24322865)

---

## Overview

Two practical blockchain deployments on the **Ethereum Sepolia testnet**:

| Part | Standard | Contract Address | Description |
|------|----------|-----------------|-------------|
| Part 1 | ERC-20 | 0x8d126C4Da11681792d8d5EF16762B8aDaA3282D6 | 200 BCTech fungible tokens distributed to 4 wallets |
| Part 2 | ERC-721 | 0xe543B600B1cF3bF6EF093D71F318914106c4a8d1 | 4 unique Snow Leopard NFTs minted to 4 wallets |

Verified on Etherscan:
- ERC-20: https://sepolia.etherscan.io/token/0x8d126c4da11681792d8d5ef16762b8adaa3282d6
- ERC-721: https://sepolia.etherscan.io/token/0xe543b600b1cf3bf6ef093d71f318914106c4a8d1

---

## Part 1: ERC-20 Fungible Token — BCTech

Token: BC Technologies (BCTech) | Supply: 200 tokens

Steps:
1. Pasted ERC-20 code into Remix IDE, set symbol BCTech, name BC Technologies, supply 200
2. Compiled and deployed from main project wallet
3. 200 BCTech tokens created and imported to MetaMask via contract address
4. Transferred 50 tokens each to 4 separate wallets (PRA1-PRA4)

---

## Part 2: ERC-721 NFT Collection — Snow Leopard

Collection: Snow Leopard (SNL) | Supply: 4 unique NFTs

Steps:
1. Uploaded 4 images to Pinata IPFS — received unique URLs per image
2. Created JSON metadata files (name, description, image URL) and uploaded to Pinata
3. Deployed ERC-721 contract via Remix IDE (name: Snow Leopard, symbol: SNL)
4. Minted 4 NFTs to PRA1-PRA4 with token IDs 001-004 and unique IPFS metadata URLs

---

## Wallet Structure

Main Project Wallet
- PRA1: 50 BCTech + NFT #001
- PRA2: 50 BCTech + NFT #002
- PRA3: 50 BCTech + NFT #003
- PRA4: 50 BCTech + NFT #004

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Remix IDE | Smart contract development and deployment |
| MetaMask | Wallet management (main + 4 project wallets) |
| Pinata | IPFS storage for NFT images and metadata |
| Etherscan (Sepolia) | Contract and transaction verification |
| Ethereum Sepolia Testnet | Test environment |

---

Academic project — National College of Ireland, MSc FinTech Blockchain Technologies module.
