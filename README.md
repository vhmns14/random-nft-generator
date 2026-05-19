# 👾 Pixel NFT Generator

A clean, zero-build Web3 DApp to randomize 8x8 pixel art and mint them as 100% On-Chain NFTs on the Ethereum Sepolia Testnet. 

No IPFS, no external metadata hosting, and no complex server setup. Everything—from the pixel layout to the SVG rendering—happens directly inside the smart contract.

## 🚀 Live Demo
* Check out the live site here: https://random-nft-generator-pi.vercel.app/

---

## 🔥 Key Features
* **100% On-Chain:** The contract converts raw canvas pixel data into SVG paths, encodes it to Base64, and bakes it straight into the blockchain metadata. 
* **Instant Generator:** Uses HTML5 Canvas to roll unique retro color palettes and matrix combinations on-the-fly.
* **Auto Network Switch:** Automatically prompts users to connect MetaMask and handles switching/adding the Sepolia Testnet chain ID seamlessly.
* **Live Tx Tracking:** Gives users an instant Etherscan transaction link the second the minting tx is sent.

---

## 🛠️ Tech Stack

### Frontend
* **HTML5 & Vanilla JavaScript** (Kept it minimal and fast, no bulky framework setup needed)
* **Tailwind CSS** (For a clean, responsive dark-mode dashboard UI)
* **Ethers.js v6** (For handling provider connections and contract interactions)

### Smart Contract
* **Solidity ^0.8.20** 
* **OpenZeppelin** (Using secure standard ERC-721 extensions)
* **Remix IDE** (For compiling and pushing to testnet)

---

## 📜 Contract Deployment Info

* **Network:** Ethereum Sepolia Testnet
* **Token Standard:** ERC-721 (NFT)
* **Contract Address:** `0x7E255A123c23B291585a978B68db3560D8029B6a`
* **Verified Explorer:** [View on Sepolia Etherscan](https://sepolia.etherscan.io/address/0x7E255A123c23B291585a978B68db3560D8029B6a)

---

## 📦 Project Structure
Keeping things lightweight:
```text
├── index.html          # Frontend UI, Canvas generator, and Web3 integration
├── RandomPixelNFT.sol  # Solidity contract code
└── README.md           # You are here
