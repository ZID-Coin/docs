# ZID Ecosystem Documentation Hub

Official technical documentation, whitepaper, architecture specifications, and implementation roadmap for the **ZID** ecosystem.

---

## Core Orientation: Virtual Cards & Digital Payments

The primary flagship service of the **ZID** ecosystem is issuing next-generation virtual payment cards (**Virtual Cards**) powered by global **Visa** and **Mastercard** rails:
* **Stablecoin Funding:** Funded exclusively via **USDT** and **USDC**.
* **Just-in-Time (JIT) Settlement:** Direct point-of-sale conversion into local fiat currency, authorized by the BIN sponsor.
* **Cashback Rewards:** Up to **1.0% instant cashback in ZID** on eligible transactions with minimum withdrawal thresholds.
* **Geographic Focus:** Initial rollout across Saudi Arabia and the GCC region, expanding globally.

---

## Repository Structure

```
├── docs/
│   ├── en/                             # English Documentation
│   │   ├── whitepaper.md               # Technical Whitepaper & Architecture
│   │   ├── roadmap.md                  # Comprehensive Master Roadmap (Phases 1–9 + Bounty)
│   │   └── reference.md                # System Architecture & Contract Reference
│   └── ar/                             # وثائق المشروع الرسمية باللغة العربية
│       ├── whitepaper.md               # ورقة العمل الفنية والاقتصادية الكاملة
│       ├── roadmap.md                  # خارطة الطريق الهندسية والتنفيذية الشاملة
│       └── reference.md                # المرجع التقني الشامل والمواصفات
└── deployments/                        # سجلات النشر وعقود الشبكات
    └── testnet/                        # BNB Chain Testnet Deployment Records & ABIs
        ├── deployment.json             # Contract addresses, parameters, and deployer info
        ├── README.md                   # Network parameters, RPCs, and verification commands
        └── abis/                       # Verified JSON Contract ABIs
```

---

## Approved Token Allocation & Vesting (Tokenomics)

**Total Fixed Supply:** `21,000,000,000 ZID` (Strictly non-inflationary, zero secondary minting)

| Allocation Category | Share | Token Count | Nominal Price | Targeted Capital | TGE Unlock | Cliff Period | Vesting Schedule |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Presale Round** | 10% | 2,100,000,000 | $0.015 | $31,500,000 (Soft: $6M) | 10% (210M) | 6 Months | 12 Months Linear Streaming |
| **Public Sale** | 20% | 4,200,000,000 | $0.025 | $105,000,000 | 25% (1.05B) | No Cliff | 3 Months Linear Streaming |
| **Founders** | 20% | 4,200,000,000 | - | - | 0% | 12 Months | 24 Months Linear Streaming |
| **Developers** | 5% | 1,050,000,000 | - | - | 0% | 6 Months | 12 Months Linear Streaming |
| **Staking Rewards & Protocol** | 15% | 3,150,000,000 | - | - | 0% | No Cliff | 24 Months Decaying Halving |
| **Ecosystem Treasury & Governance** | 12.5% | 2,625,000,000 | - | - | 0% | 3 Months | 48 Months Linear via Safe Multi-Sig |
| **Liquidity Pools & Market Making** | 10% | 2,100,000,000 | - | - | 100% (2.1B) | Permanent Lock | DEX Primary Liquidity |
| **Advisors & Strategic Partners** | 5% | 1,050,000,000 | - | - | 0% | 6 Months | 12 Months Linear Streaming |
| **Community** | 2.5% | 525,000,000 | - | - | 0% | 3 Months | Community & Bounty Distribution |

*Note: The dedicated Community tranche (2.5% = 525,000,000 ZID) funds the Community Bounty Program (1% proposed allocation = 210,000,000 ZID) and ecosystem community incentives.*

---

## Master Roadmap (Phases 1–9 & Parallel Bounty Track)

* **Phase 1:** Foundation & Design (Completed)
* **Phase 2:** Card Provider Selection (Dec 2026 — In Progress)
* **Phase 3:** Smart Contract & Presale Platform (Dec 2026–Jan 2027 — In Progress)
* **Phase 4:** Seed Capital (Before end of Dec 2026)
* **Phase 5:** Contracting & App/Card Setup (Jan–Feb 2027)
* **Phase 6:** Presale (Mar 2027 or earlier)
* **Phase 7:** Token Launch & Card Pilot (After Presale)
* **Phase 8:** Public Sale & Listing (After Card Readiness)
* **Phase 9:** Operations & Expansion (Ongoing)
* **Parallel Track:** Community Bounty Program (Dec 2026–Jun 2027)

---

## Regulatory Compliance & Security Standards

* **PCI DSS v4.0:** Outsourced card data storage via Processor Tokenization to keep ZID servers out of CDE scope.
* **3D Secure 2.0:** Multi-factor authentication for e-commerce transactions.
* **KYC / AML Compliance:** Identity verification, sanction screening, and on-chain analytics.
* **Non-Custodial Architecture:** Direct smart contract interactions and audited escrow safeguards.

---

© 2026 ZID Ecosystem Team. All rights reserved.
