# ERC-20 Token and ERC-721 NFT on the Sepolia Test Network

A hands-on exercise in creating and sending tokens on Ethereum. Solo project, MSc FinTech, National College of Ireland, November 2025.

Both contracts use standard token templates, deployed through Remix. The work was in the deployment, minting, transfers and checking, not in writing new contract code. Everything is on a test network and has no money value.

| Part | Standard | What was created | Contract |
|---|---|---|---|
| 1 | ERC-20 | 200 BCTech tokens, sent in lots of 50 to 4 wallets | [View on Etherscan](https://sepolia.etherscan.io/token/0x8d126c4da11681792d8d5ef16762b8adaa3282d6) |
| 2 | ERC-721 | 4 NFTs, one sent to each wallet, with images stored on IPFS | [View on Etherscan](https://sepolia.etherscan.io/token/0xe543b600b1cf3bf6ef093d71f318914106c4a8d1) |

## Steps

**ERC-20:** set the name, symbol and supply in Remix, deployed from a main wallet, imported the token into MetaMask, sent 50 tokens to each of four project wallets, and checked the transfers on Etherscan.

**ERC-721:** uploaded four images and their metadata to Pinata (IPFS), deployed the contract in Remix, and minted one NFT to each wallet using its metadata link.

## Case studies

The written part looked at how smart contracts are used in practice:

- Finance: Bank of China International's tokenised notes
- Pharmaceuticals: MediLedger, for tracing prescription medicines
- Decentralised finance: Polymarket
- Education: University of Nicosia's blockchain certificates

**Tools:** Remix, MetaMask, Pinata, Etherscan, Sepolia test network
