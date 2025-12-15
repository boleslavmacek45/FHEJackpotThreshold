# 🎰 FHE Jackpot Threshold — Zama FHEVM DApp

FHE Jackpot Threshold lets a system store an encrypted jackpot threshold and gives players binary feedback on progress.  
Players submit encrypted totals (deposits / points), and the contract returns only `jackpot ready / not yet` as an encrypted flag.

---
## Contract
- **Contract name:** `FHEJackpotThreshold`
- **Network:** Sepolia
- **Contract address:** `0x303d23b1C0f9ae34328aFa4435D0441cAEBF0035` 
- **Relayer SDK:** `@zama-fhe/relayer-sdk` (v0.3.x required)

---

## Features

- Encrypted jackpot threshold as `euint16` (set once by admin).
- Encrypted per-check totals as `euint16` from users.
- Homomorphic comparison:
  - `amount >= threshold` → flag = 1 (`jackpot ready`)
  - otherwise flag = 0 (`not yet`)
- Stateless per check: contract only stores the last encrypted flag per user.

---

Modern glassmorphic UI built with pure HTML + CSS.  
Powered by Zama Relayer SDK v0.3.0-5 and Ethers.js v6.15.


Zero knowledge of inputs — full privacy preserved

Modern dual-column glassmorphic UI built with pure HTML + CSS

Powered by Zama Relayer SDK v0.3.0 and Ethers.js v6

🛠 Quick Start
Prerequisites

Node.js ≥ 20

npm / yarn / pnpm

MetaMask or any injected Ethereum-compatible wallet

## Installation (development)
1. Clone repo  
```bash
git clone <repo-url>
cd health-metric-zone
Install dependencies (example)

npm install
# or
yarn install

Install Zama Relayer SDK on frontend

npm install @zama-fhe/relayer-sdk @fhevm/solidity ethers

Build & deploy (Hardhat)

npx hardhat clean
npx hardhat compile
npx hardhat deploy --network sepolia
Make sure your hardhat.config.js includes the Zama config and the Solidity version ^0.8.27.


Make sure `hardhat.config.js` has the fhEVM config and Solidity `^0.8.27`.

---

## Frontend (Quickstart)

1. Set `CONFIG.CONTRACT_ADDRESS` in `frontend/index.html`.  
2. Serve the frontend (`npx serve frontend`).  

**Admin:**

- Encrypt threshold via Relayer `add16(threshold)` and call:

setJackpotThreshold(bytes32 encThreshold, bytes attestation)

**Player:**

- Encrypt current total via `add16(amount)` and call:

checkJackpotProgress(bytes32 encAmount, bytes attestation)

- Read `flagHandle(address)`.  
- Call `makeMyFlagPublic()` then decrypt the flag with:

const out = await relayer.publicDecrypt([handle]);
const v = out.clearValues[handle] ?? out.clearValues[handle.toLowerCase()];
const jackpotReady = BigInt(v) === 1n;

---

## Project Structure

---

# Security & Privacy
The contract never stores plain health data.
FHE.allow and FHE.allowThis are used so only authorized parties (owner + contract) can decrypt.
Users must protect their wallets and local attestation proofs — if lost, privacy is still preserved (attestations are on inputs).

# Common Commands:

Compile: npx hardhat compile
Deploy: npx hardhat deploy --network sepolia
Serve frontend: npx serve frontend or any static server

Troubleshooting
If publicDecrypt returns undefined: ensure you passed a clean bytes32 handle and that the contract used FHE.makePubliclyDecryptable(...).
If Relayer worker fails in browser: ensure server sends Cross-Origin-Opener-Policy: same-origin and Cross-Origin-Embedder-Policy: require-corp headers.

📁 Project Structure
tinderdao-private-match/
├── contracts/
│   └── FHEJackpotThreshold.sol        # Main FHE-enabled matchmaking contract
├── deploy/                                  # Deployment scripts
├── frontend/                                # Web UI (FHE Relayer integration)
│   └── index.html
├── hardhat.config.js                        # Hardhat + FHEVM config
└── package.json                             # Dependencies and npm scripts

📜 Available Scripts
Command	Description
npm run compile	Compile all smart contracts
npm run test	Run unit tests
npm run clean	Clean build artifacts
npm run start	Launch frontend locally
npx hardhat deploy --network sepolia	Deploy to FHEVM Sepolia testnet
npx hardhat verify	Verify contract on Etherscan
🔗 Frontend Integration

The frontend (pure HTML + vanilla JS) uses:

@zama-fhe/relayer-sdk v0.3.0

ethers.js v6.13

Web3 wallet (MetaMask) connection

Workflow:

Connect wallet

Encrypt & Submit a preference query (desired criteria)

Compute match handle via computeMatchHandle()

Make public the result using makeMatchPublic()

Publicly decrypt → get final result (MATCH ✅ / NO MATCH ❌)

🧩 FHEVM Highlights

Encrypted types: euint8, euint16

Homomorphic operations: FHE.eq, FHE.and, FHE.or, FHE.gt, FHE.lt

Secure access control using FHE.allow & FHE.allowThis

Public decryption enabled with FHE.makePubliclyDecryptable

Frontend encryption/decryption handled via Relayer SDK proofs

📚 Documentation

Zama FHEVM Overview

Relayer SDK Guide

Solidity Library: FHE.sol

Ethers.js v6 Documentation

🆘 Support

🐛 GitHub Issues: Report bugs or feature requests

💬 Zama Discord: discord.gg/zama-ai
 — community help

📄 License

BSD-3-Clause-Clear License
See the LICENSE
 file for full details.