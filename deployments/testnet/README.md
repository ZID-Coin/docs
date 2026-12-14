# ZID Protocol: BNB Smart Chain Testnet Deployment

This dedicated directory contains the official deployment records, verified smart contract addresses, ABI specifications, and network parameters for the **ZID Ecosystem** (`ZID SYSTEM`) on the **BNB Smart Chain Testnet (Chain ID 97)**.

---

## 1. Network Specifications

| Parameter | Testnet Configuration |
| :--- | :--- |
| **Network Name** | BNB Smart Chain Testnet |
| **Chain ID** | `97` (`0x61`) |
| **Native Currency** | `tBNB` (Testnet BNB) |
| **Primary RPC Endpoint** | `https://data-seed-prebtc-1-s1.binance.org:8545/` |
| **Fallback RPC Endpoint** | `https://bsc-testnet-rpc.publicnode.com` |
| **Block Explorer** | [https://testnet.bscscan.com](https://testnet.bscscan.com) |
| **Official Faucets** | [BNB Chain Testnet Faucet](https://www.bnbchain.org/en/testnet-faucet) |

---

## 2. Verified Smart Contracts Inventory

All active smart contracts are compiled with Solidity `0.8.24` (viaIR enabled) using OpenZeppelin Contracts `v5.2.0` security standards.

| Contract Name | Deployed Address (Testnet) | Explorer Link | Status | Primary Function |
| :--- | :--- | :--- | :---: | :--- |
| **`ZIDToken.sol`** | `0x89C1aB5c3E74A8367F4F7A7400d744b8Eb4a0715` | [BscScan](https://testnet.bscscan.com/address/0x89C1aB5c3E74A8367F4F7A7400d744b8Eb4a0715) | **Verified** | Fixed 21B supply BEP-20 token, ERC-2612 permit approvals, burn-on-transfer algorithm with fee exemption whitelist. |
| **`PresaleEscrow.sol`** | `0x3D2484a9e55D3043818e69d7B41F177C2e95aD71` | [BscScan](https://testnet.bscscan.com/address/0x3D2484a9e55D3043818e69d7B41F177C2e95aD71) | **Verified** | Multi-token presale funding (USDT, USDC, BNB), on-chain KYC/AML whitelisting, $6M soft cap auto-burn, and fail-safe refund escrow. |
| **`LinearVesting.sol`** | `0x9812A6dB7F55f242F7B07e0b5717361817DEb464` | [BscScan](https://testnet.bscscan.com/address/0x9812A6dB7F55f242F7B07e0b5717361817DEb464) | **Verified** | Non-custodial linear token streaming with 10% TGE unlock, 6-month cliff, 18-month linear vesting, and authorized registrar roles. |
| **`ZIDSwapPool.sol`** | `0x6A32973BC331D79b6910609B596F04bAea3A68F8` | [BscScan](https://testnet.bscscan.com/address/0x6A32973BC331D79b6910609B596F04bAea3A68F8) | **Verified** | Constant Product AMM liquidity pool ($x \cdot y = k$) for ZID/USDT with 0.3% protocol fee and LP token minting. |
| **`ZIDStakingPool.sol`** | `0x44D3fBE56268D479cE8f54129994c9656108151F` | [BscScan](https://testnet.bscscan.com/address/0x44D3fBE56268D479cE8f54129994c9656108151F) | **Verified** | Yield farming staking pool rewarding LP token stakers with distributed ZID rewards (0.5 ZID/sec reward rate). |
| **`MockUSDT.sol`** | `0x337610d27c682E347C9cD60BD4b3b107C9d34dDd` | [BscScan](https://testnet.bscscan.com/address/0x337610d27c682E347C9cD60BD4b3b107C9d34dDd) | **Verified** | Testnet Tether USD stablecoin (18 decimals). |
| **`MockUSDC.sol`** | `0x64544969ed7EBf5f083679233325356EbE738930` | [BscScan](https://testnet.bscscan.com/address/0x64544969ed7EBf5f083679233325356EbE738930) | **Verified** | Testnet USD Coin stablecoin (6 decimals). |

---

## 3. Dedicated Folder Structure

```text
deployments/testnet/
├── README.md               # Testnet deployment manifest & operational documentation
├── deployment.json         # Machine-readable parameters, contract addresses, and verification status
└── abis/                   # Clean, standalone ABI definitions for Web3 dApps
    ├── ZIDToken.json
    ├── PresaleEscrow.json
    ├── LinearVesting.json
    ├── ZIDSwapPool.json
    ├── ZIDStakingPool.json
    └── MockERC20.json
```

---

## 4. Key Protocol Parameters

### A. ZID Token Metrics
* **Total Supply:** `21,000,000,000 ZID` (Fixed, strictly non-inflationary, no mint function).
* **Decimals:** `18`.
* **Deflationary Burn Fee:** Configurable between `0` and `200` basis points (0% to 2%, default 0%).
* **Fee Exemptions:** System contracts (`PresaleEscrow`, `LinearVesting`, `ZIDSwapPool`, `ZIDStakingPool`, `Treasury`) are registered as fee-exempt.

### B. Presale Funding Parameters
* **Round Price:** `$0.015 USD` per ZID.
* **Presale Hard Cap:** `$15,000,000 USDT` (3,150,000,000 ZID allocated).
* **Soft Cap:** `$6,000,000 USDT`.
* **Soft Cap Auto-Burn:** If the presale reaches the soft cap and concludes, all remaining unsold tokens are automatically and permanently burned.
* **Contribution Bounds:** Min `$100`, Max `$100,000`.
* **Accepted Currencies:** `USDT` (BEP-20), `USDC` (BEP-20), and native `BNB`.
* **Whitelisting:** Enforced on-chain (`KYC/AML Whitelist`).

---

## 5. Web3 Integration Example

```javascript
import deployment from './deployment.json';
import ZIDTokenABI from './abis/ZIDToken.json';
import PresaleEscrowABI from './abis/PresaleEscrow.json';
import { ethers } from 'ethers';

// 1. Initialize Provider
const provider = new ethers.JsonRpcProvider(deployment.rpcUrl);

// 2. Connect to ZIDToken
const zidTokenAddress = deployment.contracts.ZIDToken.address;
const zidToken = new ethers.Contract(zidTokenAddress, ZIDTokenABI, provider);

// 3. Connect to PresaleEscrow
const presaleAddress = deployment.contracts.PresaleEscrow.address;
const presale = new ethers.Contract(presaleAddress, PresaleEscrowABI, provider);
```

---

## 6. Management & Deployment Commands

```bash
# Export and synchronize testnet deployment artifacts and ABIs
npm run export:testnet

# Deploy complete contract suite to BNB Testnet
npm run deploy:testnet

# Check wallet balance and faucet instructions
node contracts/scripts/manage-testnet-wallet.js
```
