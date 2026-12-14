# ZID Ecosystem: Official Whitepaper v1.0
## Institutional Web3 Payment Infrastructure, Hybrid Liquidity Rails, and Dual Regulatory Compliance

---

## Executive Summary

The **ZID Ecosystem** (`ZID SYSTEM`) is an institutional-grade financial technology and decentralized Web3 payment infrastructure designed to seamlessly bridge traditional finance (TradFi) with decentralized digital asset networks. Operating at the confluence of global card issuing schemes (Visa and Mastercard), high-speed smart contract protocols, and multi-asset liquidity engines, `ZID SYSTEM` eliminates systemic friction, opaque foreign exchange spreads, and settlement delays prevalent in legacy commercial banking corridors.

At its technical core, the ecosystem is anchored by the native utility and governance token **`ZID`** (issued as a fixed-supply BEP-20 token on BNB Chain). The platform orchestrates five specialized operational pillars: **`ZID Gateway`** (non-custodial decentralized settlement), **`ZID Pay`** (merchant acquiring with 100% on-chain stablecoin settlement), **`ZID Card`** (global crypto debit cards with real-time multi-asset liquidation), **`ZID API`** (open B2B fintech infrastructure), and **`ZID Wallet & Business`** (multi-asset smart custody and corporate treasury management).

Architected from the ground up for a phased regulatory compliance roadmap within the United Arab Emirates and globally, `ZID SYSTEM` establishes its initial corporate and Web3 operational licensing under the specialized **Ras Al Khaimah Digital Assets Oasis (RAK DAO)**, while strictly operating in alignment with the **Central Bank of the UAE (CBUAE) Payment Token Services Regulation (PTSR 2024)** as a non-custodial **Technical Service Provider (TSP)**.

---

## 1. System Architecture & High-Level Design

```mermaid
graph TD
    subgraph Layers_In["Liquidity Inflow Layers"]
        Fiat["Commercial Banking Liquidity (AED / USD)"]
        Stablecoins["Verified Stablecoins (USDT / USDC)"]
        NativeToken["Native Utility & Governance Token (ZID)"]
    end

    subgraph Core["ZID SYSTEM Core Engine"]
        Engine["Real-Time Order Matching + MPC Custody + Compliance Engine"]
    end

    subgraph Layers_Out["Payment Rails & Products"]
        Gateway["ZID Gateway: Decentralized Settlement & Routing"]
        Pay["ZID Pay: 100% Stablecoin Merchant Acquiring"]
        Card["ZID Card: Global Payment Cards (Visa / Mastercard)"]
        API["ZID API: Open B2B Developer Infrastructure"]
    end

    Fiat <--> Engine
    Stablecoins <--> Engine
    NativeToken <--> Engine
    Engine --> Gateway
    Engine --> Pay
    Engine --> Card
    Engine --> API
```

### Strategic Objectives:
* **Instant & Transparent Settlement:** Eliminating opaque FX markups and correspondent banking delays through transparent on-chain processing.
* **Sovereign Security & Custody:** Deploying Multi-Party Computation (`MPC`) key management, `Safe Multi-Sig 3-of-5` cold vaults, and mandatory `48-Hour Timelock` controllers.
* **Comprehensive Phased Compliance:** Structuring initial technical operations under **RAK DAO** , in strict adherence to the **CBUAE Payment Token Services Regulation (PTSR 2024)**, and **PCI DSS v4.0** data security standards.

---

## 2. Solving Legacy Structural Banking Inefficiencies

Traditional commercial banking and cross-border payment corridors suffer from fundamental architectural bottlenecks that restrict modern global digital commerce:

```mermaid
flowchart LR
    subgraph Legacy["Legacy Banking Rail (TradFi)"]
        A1[Customer] -->|T+2 to T+5 Delay| B1[Issuing Bank]
        B1 -->|Opaque FX Spreads 3-5%| C1[Correspondent Banks]
        C1 -->|High Interchange Fees| D1[Acquiring Bank]
        D1 -->|Chargeback Risk| E1[Merchant]
    end

    subgraph ZID_Rail["ZID SYSTEM Hybrid Rail"]
        A2[User Wallet] -->|Sub-Second Authorization| B2[ZID Core Engine]
        B2 -->|Non-Custodial Smart Routing| C2[On-Chain Settlement]
        C2 -->|0% Chargeback Risk| D2[Instant USDT/USDC to Merchant]
    end
```

1. **Lengthy Settlement Cycles (T+2 to T+5):** Legacy international wire transfers transit multiple intermediary correspondent banks, generating unpredictable delays and liquidity lock-ups. `ZID SYSTEM` executes instant cryptographic settlement on-chain in seconds.
2. **Excessive Hidden FX Fees (3% to 5%):** Traditional card issuers and cross-border processors extract hidden exchange rate margins. `ZID SYSTEM` provides transparent, institutional-grade pricing with minimal slippage.
3. **Severe Merchant Volatility & Chargebacks:** Merchants accepting cryptocurrencies directly face severe price volatility, while merchants on legacy credit cards suffer from fraudulent chargebacks. `ZID Pay` settles 100% in verified stablecoins directly into the merchant's non-custodial wallet with irreversible on-chain finality.

---

## 3. The Seven Core Pillars of the ZID Ecosystem

```mermaid
flowchart TD
    subgraph CoreHub["Central Core & Native Governance"]
        ZID["ZID SYSTEM<br>Native Token: ZID (BNB Chain BEP-20)"]
    end

    subgraph UserPillars["Consumer-Facing Pillars"]
        Gateway["1. ZID Gateway<br>Decentralized Settlement & Payment Infrastructure"]
        Wallet["2. ZID Wallet<br>Smart Multi-Asset Wallet"]
        Card["3. ZID Card<br>Global Debit Cards (Visa & Mastercard)"]
    end

    subgraph BusinessPillars["Merchant & Enterprise Pillars"]
        Pay["4. ZID Pay<br>100% Stablecoin Merchant Acquiring Gateway"]
        Merchant["5. ZID Merchant<br>Sales Analytics, VAT Invoicing & Cashout Dashboard"]
        Business["6. ZID Business<br>Corporate Accounts, Treasury & Streaming Payroll"]
        API["7. ZID API<br>Open Developer Infrastructure (SDKs & Webhooks)"]
    end

    ZID --> UserPillars
    ZID --> BusinessPillars

    Gateway <--> Wallet
    Wallet <--> Card
    Pay --> Merchant
    Merchant --> Gateway
    API --> Pay
    API --> Gateway
```

### 1. ZID Gateway:
* Provides a decentralized, non-custodial infrastructure for routing, processing, and settling corporate and retail digital payments without taking custody of client funds.
* Enables instant on-chain settlement in verified, legally compliant stablecoins (`USDT / USDC`).
* Secure technical API integration with licensed banking and financial partners for domestic fiat cashouts.

### 2. ZID Pay & Merchant:
* 100% On-Chain Stablecoin Settlement: Instant delivery of USDT/USDC directly to the merchant's self-custodial wallet upon customer payment capture.
* Self-directed automated settlement and cashout to corporate bank accounts via `ZID Gateway`.

### 3. ZID Card:
* Virtual and physical debit card issuance powered by Visa and Mastercard rails, accepted at over 100 million points of sale worldwide.
* **Multi-Asset Gradual Auto-Liquidation:** Seamlessly liquidates approved liquid assets (`USDT, USDC, ZID, BTC, ETH, BNB`) with real-time slippage protection at the moment of POS tap.

### 4. ZID API:
* Open B2B fintech infrastructure enabling third-party platforms to integrate payment acceptance, balance verification, and settlement via standardized REST APIs, WebSockets, and Webhooks.

### 5. ZID Wallet & ZID Business:
* **ZID Wallet:** Non-custodial, multi-chain mobile application with biometric authentication and native account abstraction.
* **ZID Business:** Corporate treasury dashboard supporting multi-signature authority, streaming payroll, automated invoicing, and tax reporting.

---

## 4. Payment Flow & Transaction Settlement Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Cardholder
    participant POS as Merchant POS / Online Checkout
    participant Scheme as Card Scheme (Visa / Mastercard)
    participant BIN as BIN Sponsor / Issuing Bank
    participant Core as ZID SYSTEM Core Engine
    participant Liquidity as Liquidity & AMM Engine
    participant Custody as MPC Custodial Vault
    participant Merchant as Merchant Wallet / Account

    User->>POS: Tap Card / Scan QR Code ($100 AED)
    POS->>Scheme: Authorization Request ($100 AED)
    Scheme->>BIN: Route Authorization
    BIN->>Core: Webhook / ISO 8583 Authorization Request
    Core->>Custody: Check User Digital Asset Balance (USDT / ZID)
    Core->>Liquidity: Execute Instant Liquidation / Lock Equivalent Value
    Liquidity-->>Core: Liquidation Confirmed
    Core-->>BIN: Approve Authorization (Funds Guaranteed)
    BIN-->>Scheme: Authorization Approved
    Scheme-->>POS: Transaction Success (Receipt Printed)
    Core->>Merchant: Instant Stablecoin / Fiat Settlement
```

### Institutional Partners & Operational Stack

| Operational Layer | Functional Architecture | Approved Partners & Technology |
| :--- | :--- | :--- |
| **BIN Sponsorship** | Bank Identification Number issuance and scheme connectivity | `Nium`, `Rain`, `Kulipa`, `NymCard` |
| **Custody & Key Security** | Institutional MPC wallet infrastructure and cold storage | `Fireblocks`, `BitGo`, `Anchorage` |
| **Liquidity & Settlement** | Digital asset liquidation and technical settlement routing | `Transak`, `MoonPay`, `Banxa` |
| **Compliance & AML** | Real-time identity verification, sanctions screening, and KYT | `Sumsub`, `Chainalysis KYT`, `Elliptic` |
| **Financial Identity Rails** | Compliance-verified human-readable wallet identity | `Mastercard Crypto Credential` |
| **Proof of Reserve** | Cryptographic verification of reserve backing | `Chainlink Proof of Reserve (PoR)` |

---

## 5. Cardholder Data Security Standards (PCI DSS v4.0)

`ZID SYSTEM` adheres to the highest data security benchmarks established by the **Payment Card Industry Security Standards Council (PCI SSC)**:

1. **Cardholder Data Environment (CDE) Scope Reduction:** Core platform servers never store, process, or transmit raw primary account numbers (PAN/CVV). All sensitive card data is replaced with encrypted Network Tokens issued by scheme partners.
2. **3-D Secure Authentication (PCI 3DS):** Mandatory 3DS v2.2 multi-factor verification on all online e-commerce transactions, eliminating card-not-present fraud and mitigating chargeback liabilities.
3. **Continuous Security Audits:** Quarterly vulnerability scans conducted by an Approved Scanning Vendor (`ASV`) and annual audits by a Qualified Security Assessor (`QSA`) to maintain Level 1 certification.

---

## 6. Dual Regulatory Framework & AML Compliance

```mermaid
flowchart TD
    Start([User / Merchant Registration]) --> AccountType{Account Type}
    
    AccountType -->|Individual| Tier1[Tier 1: Government ID + 3D Liveness - up to AED 7,500]
    Tier1 --> Tier2[Tier 2: Proof of Address + Source of Wealth - up to AED 187,500 + Card]
    Tier2 --> Tier3[Tier 3: Enhanced Financial Audit for VIP Clients]

    AccountType -->|Corporate| KYB[Corporate KYB: Trade License, MOA, UBO >= 25%]
    KYB --> KYB_Bank[Corporate Bank Account Verification]

    subgraph Monitoring["On-Chain Forensics & AML Pipeline"]
        Tx[Transaction Request] --> KYT[Wallet Scoring via Chainalysis KYT]
        KYT -->|Sanctioned / Mixer| Freeze[Freeze Transaction + File STR via goAML to FIU]
        KYT -->|Clean Wallet| Travel{Transaction > AED 3,500?}
        Travel -->|Yes| IVMS[Exchange IVMS101 Data with Counterparty VASP]
        Travel -->|No| Settle[Instant On-Chain Settlement]
        IVMS --> Settle
    end

    Tier1 --> Monitoring
    Tier2 --> Monitoring
    KYB_Bank --> Monitoring
```

### A. Regulatory Framework in the UAE (RAK DAO):
* **Ras Al Khaimah Digital Assets Oasis (RAK DAO):** Initial corporate incorporation, Web3 commercial licensing, and specialized digital asset framework. RAK DAO provides immediate legal status in the UAE for protocol engineering, non-custodial gateway development, utility token generation (TGE), and decentralized presale governance.

* **Continuous Alignment: Central Bank of the UAE (CBUAE Payment Token Services Regulation):**
  * **Strict Prohibition:** Strict statutory ban on issuing, promoting, or facilitating algorithmic stablecoins, privacy tokens, or unregistered payment tokens.
  * **Non-Applicability Exclusions:** The regulation explicitly excludes nine categories, notably **Exclusion #6: Technical Service Providers (TSP)** that support payment services without taking possession of customer funds at any time (covering data processing, IT security, authentication, software, telecom, and POS maintenance).
  * **ZID SYSTEM Positioning:** `ZID SYSTEM` operates strictly as a non-custodial **Technical Service Provider (TSP)** and decentralized protocol partner, aligning with CBUAE directives while collaborating with licensed financial institutions.

---

## 7. Tokenomics & Token Supply Architecture

The total supply of `ZID` is mathematically fixed at **21,000,000,000 ZID** (21 Billion) with no secondary minting capabilities.

```mermaid
pie title ZID Token Allocation Architecture (21 Billion Total Supply)
    "Public Sale (20%)" : 20
    "Founders (20%)" : 20
    "Staking Rewards & Protocol (15%)" : 15
    "Ecosystem Treasury & Governance (12.5%)" : 12.5
    "Presale Round (10%)" : 10
    "Liquidity Pools & Market Making (10%)" : 10
    "Developers (5%)" : 5
    "Advisors & Strategic Partners (5%)" : 5
    "Community (2.5%)" : 2.5
```

| Allocation Category | Share | Token Count | Nominal Price | Targeted Capital | TGE Unlock | Cliff Period | Vesting Schedule |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Presale Round** | 10% | 2,100,000,000 | $0.015 | $31,500,000 (Soft: $6M) | 10% (210M) | 6 Months | 12 Months Linear Streaming |
| **Public Sale** | 20% | 4,200,000,000 | $0.025 | $105,000,000 | 25% (1.05B) | No Cliff | 3 Months Linear Streaming |
| **Founders** | 20% | 4,200,000,000 | - | - | 0% | 12 Months | 24 Months Linear Streaming |
| **Developers** | 5% | 1,050,000,000 | - | - | 0% | 6 Months | 12 Months Linear Streaming |
| **Staking Rewards & Protocol** | 15% | 3,150,000,000 | - | - | 0% | No Cliff | 24 Months Decaying Halving |
| **Ecosystem Treasury & Governance** | 12.5% | 2,625,000,000 | - | - | 0% | 3 Months | 48 Months Linear via Safe Multi-Sig |
| **Liquidity Pools & Market Making (DeFi)** | 10% | 2,100,000,000 | - | - | 100% (2.1B) | Permanent Lock | DEX Primary Liquidity |
| **Advisors & Strategic Partners** | 5% | 1,050,000,000 | - | - | 0% | 6 Months | 12 Months Linear Streaming |
| **Community** | 2.5% | 525,000,000 | - | - | 0% | 3 Months | Community & Bounty Distribution |

*Note: The dedicated Community tranche (2.5% = 525,000,000 ZID) funds the Community Bounty Program (1% proposed allocation = 210,000,000 ZID) and ecosystem community incentives.*

### Presale Governance & Automated Burn Mechanics:
* **KYC/AML/KYP Whitelist:** The `PresaleEscrow` contract requires all institutional and retail addresses to be pre-authorized on-chain following complete identity verification, preventing anonymous or non-compliant participation.
* **Autonomous Escrow Capital Custody:** Raised funds (USDT, USDC, BNB) remain held in direct contract custody during the sale and are never forwarded to the Treasury prior to successful round finalization.
* **Trustless Exact-Asset Refunds:** If the sale finishes below the $6,000,000 Soft Cap, participants trigger direct on-chain refunds that disburse the exact deposited asset (USDT for USDT, USDC for USDC, BNB for BNB) without treasury dependency.
* **Hybrid Chainlink BNB/USD Oracle:** Real-time Chainlink feed with staleness heartbeat checks and admin fallback protects the presale from volatility and RPC lag.
* **Soft Cap Auto-Burn:** Upon reaching the minimum funding threshold (`Soft Cap` of $6,000,000), the smart contract programmatically and irreversibly burns all remaining unsold tokens, permanently contracting total supply and enhancing token scarcity.
* **Deflationary Burn-on-Transfer:** `ZIDToken` integrates an automated burn algorithm deducting a fractional percentage on non-exempt transfers, steadily contracting circulating supply over time while exempting system contracts (Treasury, Vesting, Liquidity Pools).

---

## 8. Smart Contract Foundation & UX Standards

| Technical Standard | Architectural Function | Direct User & Merchant Advantage |
| :--- | :--- | :--- |
| **Human-Readable Signatures (`EIP-712`)** | Encodes and hashes structured authorization data for clear wallet display. | Eliminates cryptic hex strings; displays transaction recipient, amount, and purpose clearly before signing. |
| **Standard Security Base (`OpenZeppelin v5.x`)** | Built on battle-tested standard contracts (`ERC20Permit.sol`). | Maximum security against reentrancy, integer overflow, and logic exploits. |
| **Full EVM Compatibility (`BNB Chain BEP-20`)** | Bytecode compatibility with the Ethereum Virtual Machine standard. | Universal connectivity with MetaMask, Trust Wallet, Binance Web3 Wallet, and DeFi protocols. |
| **Shared Vault (`Safe Multi-Sig 3-of-5`)** | Requires 3 of 5 approved cryptographic signatures for treasury movements. | Eliminates single-point-of-failure governance risks across corporate reserves. |
| **Two-Step Ownership Transition (`Ownable2Step`)** | Two-phase pending owner acceptance on all administrative contracts. | Prevents irreversible loss of contract control caused by accidental misdirected address input. |
| **Checks-Effects-Interactions (CEI)** | Internal accounting and state variables updated prior to external token/currency transfers. | Prevents state desynchronization and mitigates cross-contract reentrancy vectors. |
| **Direct Caller Authentication (`msg.sender`)** | Strict immediate caller binding across all execution paths; zero reliance on `tx.origin`. | Eliminates intermediate phishing and contract impersonation attacks (SWC-115). |
| **Input Sanitization & Loop Bounds** | Mandatory zero-address validation, positive numeric bounds, and capped batch loop sizes. | Guarantees deterministic execution and eliminates block gas exhaustion attacks. |
| **Mandatory Timelock (`48-Hour Controller`)** | Enforces a 48-hour delay window prior to executing contract upgrades. | Transparent grace period for community and institutional review before changes take effect. |
| **Decentralized Linear Streaming (`LinearVesting.sol`)** | Releases allocated tokens continuously per block based on timestamps. | Prevents sudden market dumping and enforces disciplined multi-year alignment. |

---

## 9. DeFi Token Utility & Value Drivers



1. **DeFi Liquidity Pools:** Primary trading pairs (`ZID/USDT`, `ZID/USDC`, `ZID/BNB`) on PancakeSwap supported by LP farming incentives.
2. **Protocol Revenue Staking:** Periodic distribution of protocol processing fee yields to long-term token stakers.
3. **Merchant Zero-Fee Tiers:** Merchants can stake tiers of ZID to permanently reduce acquiring fees down to **0%**.
4. **Card Cashbacks:** Instant 0.1% to 1% cashbacks paid in ZID on all eligible consumer card purchases.

---

## 10. Proof of Reserve & Circuit Breakers

```mermaid
graph TD
    Oracle[Chainlink Decentralized Oracle Network] -->|Continuous reserve balance verification| PoR[Chainlink PoR Smart Contract]
    PoR -->|Automated state updates| SmartContract[ZID SYSTEM Protocol Contracts]
    SmartContract -->|Discrepancy detected| CircuitBreaker[Trigger Circuit Breaker / Halt Operations]
```

To guarantee absolute financial transparency, `ZID SYSTEM` integrates **Chainlink Proof of Reserve (PoR)** to verify underlying fiat balances and custodial holdings on-chain. If reserve balances diverge from issued liabilities, automated circuit breakers halt bridge and liquidation functions until equilibrium is restored.

---

## 11. Master Roadmap & Execution Timeline

The development of the ZID ecosystem adheres to an institutional principle: **Service Precedes Token Launch**. Issuance partnerships, BIN sponsorships, and PCI DSS compliance are established first, followed by the presale and public token generation event (TGE) with a live, functional card product.



| # | Phase | Expected Duration | Status | Primary Deliverables |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Foundation & Design** | Completed | Done | Project concept, tokenomics & distribution (21B supply), ecosystem entities, and brand identity. |
| **2** | **Card Provider Selection** | Dec 2026 | In Progress | Provider meetings, live system demo, NDA execution, and fee proposals. Contract pending. |
| **3** | **Smart Contract & Presale Platform** | Dec 2026 – Jan 2027 | In Progress | Smart contracts (`ZIDToken`, `PresaleEscrow`, vesting) on approved tokenomics and presale platform on testnet. |
| **4** | **Seed Capital** | Before end of Dec 2026 | Upcoming | Agreement, partnership contract signing, and fund transfer to unlock subsequent phases. |
| **5** | **Contracting & App/Card Setup** | Jan – Feb 2027 | Upcoming | Contracting with provider, configuring app and card under ZID brand, and approving card design. |
| **6** | **Presale** | Mar 2027 or earlier | Upcoming | Offering 10% of supply (2.1B ZID) at $0.015, with buyer funds secured in an escrow contract (`PresaleEscrow`). |
| **7** | **Token Launch & Card Pilot** | After Presale | Upcoming | Automated token distribution to buyers and launching the card for the first batch of customers. |
| **8** | **Public Sale & Listing** | After Card Readiness | Upcoming | Offering 20% of supply (4.2B ZID) at $0.025, exchange listings, and DEX liquidity lock. |
| **9** | **Operations & Expansion** | Ongoing | Upcoming | Growing global user base, launching ecosystem projects (`ZID Pay`, physical cards), and completing regulatory licenses. |
| **Parallel Track** | **Community Bounty Program** | Dec 2026 – Jun 2027 | Active | 1% supply (210M ZID) across BitcoinTalk, X, Telegram, Content, and Bug Bounty. |

---

## 12. Legal Disclaimer & Official References

### Legal Disclaimer:
This whitepaper is published for technical and informational purposes only and does not constitute an offer to sell, a solicitation of an offer to buy, or investment, financial, or legal advice. The `ZID` token is a utility and governance instrument for the `ZID SYSTEM` ecosystem. Regulatory permissions and operations remain subject to formal statutory approvals issued by competent authorities, including the Ras Al Khaimah Digital Assets Oasis (`RAK DAO`), and the Central Bank of the UAE (`CBUAE`).

### Official References:
1. **PCI Security Standards Council (PCI SSC):** [Payment Card Industry Data Security Standard (PCI DSS v4.0) & 3DS Standards](https://www.pcisecuritystandards.org/)
2. **Ras Al Khaimah Digital Assets Oasis (RAK DAO):** [Digital Assets Framework & Regulations](https://rakdao.com)
4. **Central Bank of the UAE (CBUAE):** [Payment Token Services Regulation (PTSR 2024 - Circular 2/2024)](https://rulebook.centralbank.ae/en/rulebook/payment-token-services-regulation)
5. **Financial Action Task Force (FATF):** [Guidance for a Risk-Based Approach to Virtual Assets and VASPs](https://www.fatf-gafi.org)
6. **Visa Inc.:** [Digital Currency & Stablecoin Settlement Solutions](https://usa.visa.com/solutions/crypto.html)
7. **Mastercard Inc.:** [Mastercard Crypto Credential Framework](https://www.mastercard.com/news/press/2023/april/mastercard-crypto-credential/)
7. **Chainlink:** [Proof of Reserve (PoR) & Cross-Chain Interoperability Protocol (CCIP)](https://chain.link/proof-of-reserve)
8. **Ethereum Standards:** [ERC-4337 Account Abstraction](https://eips.ethereum.org/EIPS/eip-4337) | [EIP-712 Typed Structured Data](https://eips.ethereum.org/EIPS/eip-712)
9. **OpenZeppelin:** [OpenZeppelin Contracts v5.x Standard Library](https://github.com/OpenZeppelin/openzeppelin-contracts)
10. **BNB Chain:** [BEP-20 Token Specification Guide](https://github.com/bnb-chain/BEPs/blob/master/BEPs/BEP20.md)

---
*Official Technical & Regulatory Whitepaper for `ZID SYSTEM` and `ZID Token`.*
