# ZID Ecosystem Roadmap - Payment Services & Virtual Crypto Cards
### Comprehensive Operational & Engineering Execution Plan (Phases 1 to 9 & Parallel Community Track)

---

## 1. Core Orientation & Operating Model
The flagship service of the **ZID** ecosystem is next-generation digital payments: issuing virtual payment cards (**Virtual Cards**) as a service powered by the global **Visa** and **Mastercard** rails. Users top up their balance exclusively with stablecoins (**USDT / USDC**) and spend at any merchant worldwide, with initial geographic focus on Saudi Arabia and the GCC.

### How the Service Operates:
1. **User Onboarding:** The customer registers in the ZID mobile app and completes automated digital identity verification (KYC).
2. **Instant Card Issuance:** An authenticated virtual card is generated instantly inside the app.
3. **Stablecoin Funding:** The wallet is funded strictly with **USDT** or **USDC**.
4. **Just-in-Time (JIT) Liquidation:** At the physical POS terminal or e-commerce checkout, the exact purchase amount is converted in real time into local fiat currency, authorized by the sponsoring bank across the payment network.
5. **Instant Cashback in ZID:** The merchant receives standard fiat currency with zero crypto exposure, while the user earns instant cashback in **ZID**.

---

## 2. Stakeholder Ecosystem & Operational Roles

| Stakeholder | Strategic & Operational Role |
| :--- | :--- |
| **Card Networks (Visa / Mastercard)** | Global payment network, authorization standards, clearing, and international settlement rules. |
| **BIN Sponsor (Sponsoring Bank)** | Licensed financial institution and network principal member issuing cards under its authority and assuming regulatory compliance. |
| **Card Processor** | Specialized technical platform managing card issuance, balance management, real-time transaction processing, and fraud rules. |
| **3DS Provider** | Access Control Server (ACS) providing 3D Secure 2.0 multi-factor authentication for online e-commerce transactions. |
| **KYC / AML Provider** | Identity verification, sanction screening, PEP monitoring, and real-time blockchain analytics for deposit wallets. |
| **ZID (Program Manager)** | Mobile application, user experience, custodial/non-custodial stablecoin wallet, JIT conversion engine, and customer support. |

---

## 3. Role & Economics of ZID Token within the Card Service
* **Up to 1% Cashback in ZID:** Up to 1.0% of every card transaction volume is rewarded back to the user in ZID tokens.
* **Minimum Withdrawal Threshold:** Cashback balances cannot be immediately liquidated until exceeding a predefined threshold, preventing instant sell pressure on the secondary market.
* **Stablecoin-Only Spending:** Users and merchants are shielded from cryptocurrency volatility because card transactions are funded and settled exclusively in USDT/USDC and local fiat.
* **Organic Demand Driver:** Every real-world card transaction actively distributes ZID to legitimate end users, while the withdrawal threshold promotes long-term holding.

---

## 4. Approved Token Allocation & Vesting (Tokenomics)
**Total Fixed Supply:** `21,000,000,000 ZID` (Strictly non-inflationary, zero secondary minting).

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

---

## 5. Master Roadmap & Execution Timeline

The sequence follows an institutional principle: **Service Precedes Token Launch**. We secure issuance partnerships and build the smart contract infrastructure first, conduct the presale, launch the token with a live pilot card product, and then open the public sale and exchange listings:

```mermaid
gantt
    title ZID Ecosystem Master Roadmap (Phases 1–9)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Foundation & Build
    Phase 1 Foundation & Design        :done, p1, 2026-11-18, 2026-12-10
    Phase 2 Card Provider Selection    :active, p2, 2026-12-01, 2026-12-31
    Phase 3 Smart Contract & Presale   :active, p3, 2026-12-01, 2027-01-31
    Phase 4 Seed Capital               :p4, 2026-12-15, 2026-12-31

    section Integration & Sale
    Phase 5 Contracting & App/Card     :p5, 2027-01-01, 2027-02-28
    Phase 6 Presale Round              :p6, 2027-02-15, 2027-03-31
    Phase 7 Token Launch & Card Pilot  :p7, 2027-04-01, 2027-04-30

    section Listing & Expansion
    Phase 8 Public Sale & Listing      :crit, p8, 2027-05-01, 2027-06-15
    Phase 9 Operations & Expansion     :p9, 2027-06-15, 2027-12-31

    section Parallel Community Track
    Community Bounty Program           :active, b1, 2026-12-01, 2027-06-15
```

| # | Phase | Expected Duration | Status | Summary |
| :---: | :--- | :---: | :---: | :--- |
| **1** | **Foundation & Design** | Completed | Done | Project concept, tokenomics & distribution, ecosystem entities, and brand identity. |
| **2** | **Card Provider Selection** | Dec 2026 | In Progress | Provider meetings, live system demo, NDA, and fee proposals. Contract pending. |
| **3** | **Smart Contract & Presale Platform** | Dec 2026 – Jan 2027 | In Progress | Building smart contracts on approved tokenomics and presale platform on testnet. |
| **4** | **Seed Capital** | Before end of Dec 2026 | Upcoming | Agreement, partnership contract signing, and fund transfer to unlock subsequent phases. |
| **5** | **Contracting & App/Card Setup** | Jan – Feb 2027 | Upcoming | Contracting with provider, preparing app and card under ZID brand, and approving card design. |
| **6** | **Presale** | Mar 2027 or earlier | Upcoming | Offering 10% of supply at $0.015, with buyer funds secured in an escrow contract. |
| **7** | **Token Launch & Card Pilot** | After Presale | Upcoming | Automated token distribution to buyers and launching the card for the first batch of customers. |
| **8** | **Public Sale & Listing** | After Card Readiness | Upcoming | Offering 20% of supply at $0.025 and listing on trading exchanges. |
| **9** | **Operations & Expansion** | Ongoing | Upcoming | Growing global user base, launching ecosystem projects, and completing regulatory licenses. |

---

## 6. Phased Operational Breakdown (Phases 1 to 9)

### Phase 1: Foundation & Design (Completed)
- [x] Finalize project concept, technical roadmap, and bilingual whitepapers.
- [x] Align tokenomics & distribution: 21 Billion fixed supply, $0.015 presale, $0.025 public listing.
- [x] Define ecosystem entities (RAK DAO & CBUAE TSP alignment) and brand identity.

### Phase 2: Card Provider Selection (Dec 2026 — In Progress)
- [ ] Conduct meetings with licensed BIN Sponsors and Card Processors across the GCC and Europe.
- [ ] Complete live system demos, execute Non-Disclosure Agreements (NDAs), and review fee schedules.
- [ ] Finalize provider selection and prepare issuance contract for execution.

### Phase 3: Smart Contract & Presale Platform (Dec 2026 – Jan 2027 — In Progress)
- [ ] Build and deploy `ZIDToken`, `PresaleEscrow`, and vesting smart contracts based on approved tokenomics.
- [ ] Deploy and test the Presale platform on BNB Chain Testnet.
- [ ] Complete internal security reviews, Chainlink oracle integration, and testnet verification.

### Phase 4: Seed Capital (Before end of Dec 2026)
- [ ] Finalize partnership terms, sign seed investment agreements, and complete fund transfer.
- [ ] Allocate card program setup budget (BIN sponsor setup fees and collateral reserve).
- [ ] Unlock and fund subsequent contracting and engineering phases.

### Phase 5: Contracting & App/Card Setup (Jan – Feb 2027)
- [ ] Execute formal contracts with selected BIN Sponsor, Card Processor, 3DS provider, and KYC/AML vendor.
- [ ] Configure ZID-branded mobile application (registration, KYC, multi-asset wallet, card controls) and JIT stablecoin conversion engine.
- [ ] Approve official ZID virtual card design, implement Processor Tokenization (PCI DSS scope reduction), and complete sandbox certification.

### Phase 6: Presale (Mar 2027 or earlier)
- [ ] Allocate 10% of token supply (2.1 Billion ZID) at $0.015 per token ($31.5M target).
- [ ] Enforce on-chain whitelist with strict ticket sizes (Minimum $2,500 | Maximum $50,000).
- [ ] Secure buyer funds in `PresaleEscrow` smart contract with trustless exact-asset refund safety.
- [ ] Enforce vesting schedule: 10% TGE unlock, 6 months cliff, 12 months linear streaming.

### Phase 7: Token Launch & Card Pilot (After Presale)
- [ ] Execute automated token distribution to presale participants via smart contracts.
- [ ] Issue live production virtual cards to the first batch of customers and core team.
- [ ] Top up cards with USDT/USDC, execute real-world POS transactions, and accrue ZID cashback (0.1% to 1%).
- [ ] Monitor acceptance rates, latency, and dispute resolution workflows.

### Phase 8: Public Sale & Listing (After Card Readiness)
- [ ] Launch Public Sale: 20% of supply (4.2 Billion ZID) at $0.025 per token (Min ticket $250).
- [ ] Official listing on centralized exchanges and deploy 10% DEX liquidity on PancakeSwap.
- [ ] Open virtual card issuance to the public worldwide and activate ZID cashback claims.
- [ ] Activate 15% Staking Rewards protocol with 24-month decaying halving schedule.

### Phase 9: Operations & Expansion (Ongoing)
- [ ] Scale global user acquisition and deploy Apple Pay and Google Pay contactless tokenization.
- [ ] Launch physical plastic and premium metal cards alongside `ZID Pay` merchant checkout and ecosystem projects.
- [ ] Complete ongoing regional and international regulatory licenses.

---

## 7. Parallel Track: Community Bounty Program

Operating concurrently with the technical path to build global community presence and organic distribution:
* **Funding Source:** Dedicated Community tranche (2.5% = 525,000,000 ZID), allocating a proposed 1% of total supply (`210,000,000 ZID`) to the Bounty Program.
* **Estimated Market Value:** ~$3.15M at Presale valuation ($0.015) and ~$5.25M at Public Listing valuation ($0.025).

### Campaign Structure & Stake Allocations:

| Campaign | Target Deliverables | Allocation Share |
| :--- | :--- | :---: |
| **BitcoinTalk** | Official Announcement thread (ANN), signature, and avatar campaigns | 25% |
| **X (Twitter)** | Follows, retweets, educational threads, and original video content | 20% |
| **Telegram & Discord** | Community moderators, daily engagement, and organic member referrals | 15% |
| **Content Creators** | In-depth articles, YouTube reviews, and card payment walkthroughs | 20% |
| **Translations** | Whitepaper, ANN threads, and docs localized into 10+ major languages | 10% |
| **Bug Bounty** | Smart contract audits, mobile app pentesting, and JIT engine security | 10% |

### Execution Schedule:
* **Dec 2026 – Feb 2027:** Social channels and Bitcointalk infrastructure established; bounty manager appointed.
* **Mar – May 2027:** Weekly bounty campaigns run concurrently with Presale; stakes verified weekly.
* **After Presale (Phase 7):** Bug bounty launched during Pilot Card testing.
* **Post-TGE:** Stake validation completed; rewards distributed following 3-month Community cliff.

---

## 8. Budgeting Categories & Operational Risk Management

### Key Operational Cost Drivers:
1. **BIN Sponsor:** Onboarding fees + capital collateral guarantee + monthly transaction processing charges.
2. **Card Processor:** Setup licensing + per-card issuance fee + monthly active card fees.
3. **Card Scheme:** Visa / Mastercard quarterly program registration and transaction interchange fees.
4. **PCI DSS Audit:** Gap assessment + external QSA firm audit + annual penetration testing.
5. **3DS & Compliance:** Per-request authentication fees, KYC verification, and transaction monitoring.
6. **Pre-funding Liquidity:** Liquidity buffer deposited with the sponsoring bank to back daily card settlements.

### Risk Management Matrix:
* **Risk:** Rejection of crypto card program by sponsor or card scheme.
  * **Mitigation:** Dual negotiation running concurrently with at least three licensed BIN sponsors.
* **Risk:** Sell pressure caused by accumulated cashback tokens.
  * **Mitigation:** 1% cashback cap combined with mandatory minimum withdrawal threshold.
* **Risk:** Fraudulent chargebacks and transaction disputes.
  * **Mitigation:** Mandatory 3DS 2.0 on all card-not-present checkouts, real-time risk scoring, and daily spend caps.
* **Risk:** Regulatory delay in PCI DSS certification.
  * **Mitigation:** Outsource card data storage via Processor Tokenization to keep ZID servers out of CDE scope.

---

© 2026 ZID Ecosystem Team. All rights reserved.
