# MoodNFT 😄😢 — A Dynamic On-Chain NFT

MoodNFT is a fully on-chain dynamic NFT built in Solidity.  
Each NFT reflects the owner's "mood" and can switch between **HAPPY** and **SAD** using on-chain logic.  
The NFT metadata and SVG image are stored entirely on-chain and encoded with Base64.

---

## ✨ Features

- 🖼️ **Fully on-chain SVG images**  
- 🔄 **Dynamic metadata** that updates when the mood flips  
- 👤 **Owner-controlled mood switching**  
- 🔐 Only the NFT owner can toggle the mood  
- 🧪 Includes Foundry tests + deployment scripts

---

## 🛠️ Tech Stack

- Solidity (0.8.19)  
- Foundry  
- OpenZeppelin ERC721  
- Base64 encoding  

---

## 🚀 How It Works

### Minting  
When a user mints an NFT:
- NFT is assigned ID `tokenCounter`
- Mood defaults to **HAPPY**
- SVG image + metadata are generated on-chain

### Flipping Mood  
Owners can call `flipMood(tokenId)` to change the NFT’s mood:
- HAPPY ↔️ SAD  
- Metadata updates automatically  
- Image switches between two SVGs  

---

## 📦 Contract Functions

### `mintNft()`
Mints a new NFT with default HAPPY mood.

### `flipMood(uint256 tokenId)`
Allows only the owner to change the mood.

### `tokenURI(uint256 tokenId)`
Returns full on-chain metadata (Base64 JSON + Base64 SVG).

### `getMood(uint256 tokenId)`
Returns the current mood enum (0 = HAPPY, 1 = SAD).

---

## 🧪 Testing
Includes Foundry tests for:
- Minting  
- Ownership restrictions  
- Mood toggling  
- TokenURI generation  

Run tests:
