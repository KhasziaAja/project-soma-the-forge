# Project SOMA × The Forge

[English](#english) | [日本語 (Japanese)](./README.ja.md)

## ── English Overview

**Autonomous Physical-Sensing Infrastructure & Negative-IP Liquidation Engine**

A unified, self-sovereign systemic framework combining edge physical sensing, a dual-mode legal fortress [Hypothesis: unverified legal hypothesis], and a negative-IP clearance protocol [Not implemented].

> **Maturity tags:** [Defined] = definition or design requirement stated in this document; [Hypothesis] = unverified claim (including unverified legal hypotheses) not yet validated by counsel, a court, a regulator, or experiment; [Not implemented] = no implementation exists yet; [Needs empirical validation] = requires a PoC or measurement before it can be relied on. Legal, anonymization, and physiological-gate claims in this repository are [Hypothesis] / [Needs empirical validation] unless explicitly tagged otherwise; they are design proposals, not legal advice or compliance guarantees.
>
> **成熟度タグ:** [定義済み]=本書内の定義・設計要件、[仮説]=未検証の主張（未検証の法務仮説を含む。弁護士・裁判所・規制当局・実験による検証前）、[未実装]=実装なし、[要実証]=依拠前にPoC・測定が必要。本リポジトリの法務・匿名化・生理ゲートに関する主張は、明示がない限り[仮説]／[要実証]であり、設計提案であって法的助言や準拠の保証ではない。


> **Core hypothesis [Hypothesis]:** Records of failure can become tradable assets. The seller sells failure to replenish funds; the buyer buys failure with money to save time. Keeping identity hidden and preventing forgery of the records are the conditions for this to hold. Body sensing (SOMA) is positioned as a second engine connecting to this market through direct measurement of survival fixed costs.
>
> **Falsified if:** anonymization is broken and disadvantage returns to the seller, or forged failure records can be circulated cheaply.

> **Terminology:** In this repository, **Tier** denotes only the economic access / license tier (e.g. the D-LOG time-window tiers: Tier 1 exclusive auction, Tier 2 quasi-general license, Tier 3 public commons; Protocol 0 data-provision tiers). The disclosure layer (Public / Foundry Core) and assurance grades (Assurance Level A / B / C) used in other repositories are orthogonal axes and are not what these Tiers mean.

### Architecture Highlights

* **Project SOMA (Physical-AI OS):** Zero-touch physical data mining, DFA chaos verification, asynchronous B2B task relay, and dual-mode legal boundaries (Japan Civil Code Art. 593 / US 1099-NEC) [Hypothesis: unverified legal hypothesis — see SOMA Issues Top-15 #1/#2].

* **The Forge:** Clearance protocol for negative IP (failed research logs), topological state transition (SATORI Engine), zero-knowledge proof binding, and dynamic royalty distribution (D&A Model).

### Repository Architecture

```
repository-root/
├── README.md                              # English Master Portal (SOMA & The Forge)
├── README.ja.md                           # Japanese Master Portal (SOMA & The Forge)
├── ARCHITECT_NOTES.md                     # System Architect Behavioral Parameters
├── DISCLAIMER.md                          # Research & Legal Disclaimers
├── LICENSE                                # MIT License
├── docs/
│   ├── soma/
│   │   ├── ja/                            # Project SOMA Japanese Specs (6 files)
│   │   │   ├── 01_system_topology.ja.md
│   │   │   ├── 02_paios_physical_mining.ja.md
│   │   │   ├── 03_soma_guild_b2b.ja.md
│   │   │   ├── 04_tokenomics_finance.ja.md
│   │   │   ├── 05_legal_fortress_0yen.ja.md
│   │   │   └── 06_resilience_nasa_mode.ja.md
│   │   └── en/                            # Project SOMA English Specs (6 files)
│   │       ├── 01_system_topology.en.md
│   │       ├── 02_paios_physical_mining.en.md
│   │       ├── 03_soma_guild_b2b.en.md
│   │       ├── 04_tokenomics_finance.en.md
│   │       ├── 05_legal_fortress_0yen.en.md
│   │       └── 06_resilience_nasa_mode.en.md
│   └── forge/
│       ├── ja/                            # The Forge Japanese Specs (8 files)
│       │   ├── 01_system_overview.ja.md
│       │   ├── 02_satori_zkp.ja.md
│       │   ├── 03_proof_of_trust.ja.md
│       │   ├── 04_tokenomics.ja.md
│       │   ├── 05_d_and_a_model.ja.md
│       │   ├── 06_governance.ja.md
│       │   ├── 07_the_pulse.ja.md
│       │   └── 08_legal_compliance.ja.md
│       └── en/                            # The Forge English Specs (8 files)
│           ├── 01_system_overview.en.md
│           ├── 02_satori_zkp.en.md
│           ├── 03_proof_of_trust.en.md
│           ├── 04_tokenomics.en.md
│           ├── 05_d_and_a_model.en.md
│           ├── 06_governance.en.md
│           ├── 07_the_pulse.en.md
│           └── 08_legal_compliance.en.md
└── issues/
    ├── SOMA_ISSUES_JP.md                  # SOMA Priority Friction Points (JP)
    ├── SOMA_ISSUES_EN.md                  # SOMA Priority Friction Points (EN)
    ├── FORGE_ISSUES_JP.md                 # The Forge Audit Issues (JP)
    └── FORGE_ISSUES_EN.md                 # The Forge Audit Issues (EN)

```

### System Architecture Diagrams

#### 1. Project SOMA Topology

```mermaid
flowchart TD
    subgraph PAIOS_LAYER [1. PAIOS Physical & Edge Sensing Layer]
        USER[Worker / Resident]

        subgraph SENSORS [Sensor Modules]
            INSOLE[Smart Insole]
            IMU[Eraser-Sized 9-Axis IMU]
            PATCH[Neck / Lower-Back Patch Sensor]
        end

        subgraph RED_TEAM [Red-Teaming Defense Perimeter]
            ENCLAVE[SoC-Embedded Hardware Enclave]
            DFA[DFA Chaos Verification Circuit]
            RISETIME[Muscle Conduction Response Rise Time Check]
            POU_CHECK{PoU Overall Validity Decision}
            HOLDBACK[3-Month Reward Holdback]
        end

        subgraph STORE_FORWARD [Store & Forward]
            MEM[Edge NOR Flash 512MB]
            MESH[Autonomous Mesh Network]
        end
    end

    subgraph DUAL_LEGAL [3. Dual-Mode Legal Fortress]
        subgraph JP_MODE [Japan Mode - Strict Separation Boundary]
            ENT_A[Entity A: Housing Management Corp - Civil Code Art. 593]
            ENT_B[Entity B: Data Acquisition Corp]
            LOCK_API[Smart Lock API Sovereignty]
            ENT_A -. Legal & Capital Separation .-> ENT_B
            LOCK_API ==> ENT_A
        end
    end

    USER --> INSOLE & IMU & PATCH
    INSOLE & IMU & PATCH --> ENCLAVE --> DFA --> RISETIME --> POU_CHECK
```

#### 2. The Forge Pipeline

```mermaid
flowchart TD
    subgraph SG1 [1. Raw Data Ingestion & Core Confidentiality Layer]
        RAW[Raw Failure Data / FDR-V2 Logs / RAW Memo] --> CLEANSING[SATORI AI Context-Stripping Engine]
        CLEANSING --> MANIFOLD[Principal Manifold Compression: 100+ D -> 3-5D Physical Manifold z]
    end

    subgraph SG2 [2. Proof of Trust & ROOTS TFA 3-Tier Audit Circuit]
        MANIFOLD --> TFA_NNS{TFA Filter 1: NNS Noise Audit}
        TFA_NNS -- Pass: Benford's Law Fit --> TFA_PT{TFA Filter 2: PT Causal Audit}
        TFA_NNS -- Fail: Gaussian Overfitting --> SLASH[Execute Stake & Slash: Forfeit Deposit]

        TFA_PT -- Pass: Hypothesis-Conclusion Distance Fit --> TFA_AO{TFA Filter 3: AO Physical Existence Proof}
        TFA_PT -- Fail: AI Auto-Generated --> SLASH

        TFA_AO -- Pass: Thermal / Power Waveform & TPM/PUF Match --> ROOTS_HASH[Issue ROOTS Trust-Hash Certificate & Lock R_score]
        TFA_AO -- Fail: Missing Physical Receipt --> SLASH
    end

    subgraph SG3 [3. Public Layer & D-LOG 1:3 Barter]
        ROOTS_HASH --> ZKP_GEN[ZKP Zero-Knowledge Proof Binding: Groth16]
        ZKP_GEN --> DLOG_SELECT{D-LOG Dual-Token Protocol}

        DLOG_SELECT -- Pass TFA ROOTS --> DLOG_CORE[D-LOG-Core: Transferable High-Tier Token]
        DLOG_SELECT -- Tier 3 C2C Junk --> DLOG_FLEA[D-LOG-Flea: Dedicated to 1:3 Barter]

        DLOG_CORE --> DYN_PRICING[Dynamic Pricing Formula: P_total]

        DYN_PRICING --> TIER1[Tier 1 0-72h: Exclusive Auction]
        TIER1 -- After 72h --> TIER2[Tier 2 72h-30d: Quasi-General License]
        TIER2 -- After 30d --> TIER3[Tier 3 30d+: Public AI Commons]
    end

    subgraph SG4 [4. SATORI Complementary-Space Phase Transition & D&A Dynamic Royalty Split]
        ZKP_GEN --> SAT_DENSITY[Real-Time Scan of Failure Enclosure Rate: S_rate]
        SAT_DENSITY --> SAT_CRIT{Criticality Check: S_rate >= 0.99}

        SAT_CRIT -- Unsaturated --> TIER1
        SAT_CRIT -- Exceeds Criticality: Trigger Phase Transition --> RECIPE_GEN[Complementary-Space Differentiation: Derive Success Recipe x*]

        RECIPE_GEN --> PRIOR_ART[On-Chain Existence Timestamping [Hypothesis: prior-art effect unverified]]
        PRIOR_ART --> DNA_MODEL[D&A Development Model: Combine The Forge x IPEX]

        DNA_MODEL --> DAG_BUILD[Build Directed Acyclic Graph DAG Dependencies]
        DAG_BUILD --> ROY_SPLIT[Dynamic Royalty Split: Automated Batch Distribution]

        ROY_SPLIT --> MILD_FMP[Mild FMP v2.0: Patron Return with 200% ROI Cap]
    end

    subgraph SG5 [5. The Pulse Real-Time Forecasting & Anomaly Waveform Cutoff]
        ROOTS_HASH --> PULSE_STREAM[The Pulse Telemetry Stream]
        PULSE_STREAM --> PULSE_ZCAP{Dynamic Z-Score Upper Cap: Z_i > 3.0}

        PULSE_ZCAP -- Artificial Spike --> PULSE_TRUNC[Truncate Excess Waveform: Block Market Manipulation]
        PULSE_ZCAP -- Normal Waveform --> PULSE_TOPO{SATORI Topology Phase-Transition Audit}

        PULSE_TOPO -- No Phase Shift --> PULSE_REJ[Reject False Quench: Deactivate Signal]
        PULSE_TOPO -- Phase Shift Confirmed --> PULSE_SIG[Output True Market Forecast Signal: P_signal]
    end

    subgraph SG6 [6. EU-Oriented 4-Phase Timelock Governance Circuit [Hypothesis: compliance unverified]]
        SLASH --> GOV_TRIG[Fraud Detected: Trigger Scorched-Earth Protocol]
        GOV_TRIG --> GOV_P1{Phase 1: Acknowledgment ACK - 14 Days}

        GOV_P1 -- No ACK --> SCORCHED[Level 3: Scorched-Earth Auto-Execution - Permanent Rights Lock]
        GOV_P1 -- ACK Completed --> GOV_P2{Phase 2: Forensic Investigation & Cure - 30 Days}

        GOV_P2 -- Cure Fee Settled --> CURE_SOFT[Level 2: Post-Hoc License Settlement - Soft-Landing]
        GOV_P2 -- No Rebuttal / Reject Settlement --> SCORCHED
        GOV_P2 -- Rebuttal Data Submitted --> GOV_P3{Phase 3: IQ-FTC International Tribunal - 21 Days}

        GOV_P3 -- >= 5/9 Veto Vote --> VETO_FREE[Lift Freeze & Fix Bug]
        GOV_P3 -- Veto Fails --> GOV_P4[Phase 4: Silent Approval - Default Execution]

        GOV_P4 --> AUDIT_TRAIL[Generate Encrypted EU-Audit Trail Report]
        AUDIT_TRAIL --> SCORCHED
    end
```

### Repository Navigation (Modular Specifications)

#### 1. Project SOMA Specification (Physical-AI OS & Social Infrastructure)

| Module / Chapter | Focus Area | Japanese (日本語) | English (英語) | 
| ----- | ----- | ----- | ----- | 
| **Ch.1 System Topology** | Overview, valuation of existence, ESG/SIB | [01_system_topology.ja.md](./docs/soma/ja/01_system_topology.ja.md) | [01_system_topology.en.md](./docs/soma/en/01_system_topology.en.md) | 
| **Ch.2 PAIOS Edge Mining** | Physical sensing, PoU V2.1, DFA chaos | [02_paios_physical_mining.ja.md](./docs/soma/ja/02_paios_physical_mining.ja.md) | [02_paios_physical_mining.en.md](./docs/soma/en/02_paios_physical_mining.en.md) | 
| **Ch.3 SOMA Guild B2B** | 24-hour time-zone relay, FDR-V2 context stripping | [03_soma_guild_b2b.ja.md](./docs/soma/ja/03_soma_guild_b2b.ja.md) | [03_soma_guild_b2b.en.md](./docs/soma/en/03_soma_guild_b2b.en.md) | 
| **Ch.4 Tokenomics & Finance** | R2S in-kind leverage, CWE, GPR index | [04_tokenomics_finance.ja.md](./docs/soma/ja/04_tokenomics_finance.ja.md) | [04_tokenomics_finance.en.md](./docs/soma/en/04_tokenomics_finance.en.md) | 
| **Ch.5 Legal Fortress & 0-Yen** | US-JP dual legal framework, Civil Code Art. 593, 0-Yen living | [05_legal_fortress_0yen.ja.md](./docs/soma/ja/05_legal_fortress_0yen.ja.md) | [05_legal_fortress_0yen.en.md](./docs/soma/en/05_legal_fortress_0yen.en.md) | 
| **Ch.6 Resilience & NASA Mode** | 4-tier degradation, rescue oracle, emergent bounty | [06_resilience_nasa_mode.ja.md](./docs/soma/ja/06_resilience_nasa_mode.ja.md) | [06_resilience_nasa_mode.en.md](./docs/soma/en/06_resilience_nasa_mode.en.md) | 

#### 2. The Forge Specification (Negative-IP Liquidation Engine)

| Module / Chapter | Focus Area | Japanese (日本語) | English (英語) | 
| ----- | ----- | ----- | ----- | 
| **Ch.1 System Overview** | Architecture overview, intelligence finance | [01_system_overview.ja.md](./docs/forge/ja/01_system_overview.ja.md) | [01_system_overview.en.md](./docs/forge/en/01_system_overview.en.md) | 
| **Ch.2 SATORI & ZKP** | Context stripping, complementary-space phase transition algorithm | [02_satori_zkp.ja.md](./docs/forge/ja/02_satori_zkp.ja.md) | [02_satori_zkp.en.md](./docs/forge/en/02_satori_zkp.en.md) | 
| **Ch.3 Proof-of-Trust** | ROOTS physical stake, TFA 3-tier audit circuit | [03_proof_of_trust.ja.md](./docs/forge/ja/03_proof_of_trust.ja.md) | [03_proof_of_trust.en.md](./docs/forge/en/03_proof_of_trust.en.md) | 
| **Ch.4 Tokenomics** | D-LOG dual token, 3-axis dynamic boundary | [04_tokenomics.ja.md](./docs/forge/ja/04_tokenomics.ja.md) | [04_tokenomics.en.md](./docs/forge/en/04_tokenomics.en.md) | 
| **Ch.5 D&A Model** | Development model, dynamic royalty distribution | [05_d_and_a_model.ja.md](./docs/forge/ja/05_d_and_a_model.ja.md) | [05_d_and_a_model.en.md](./docs/forge/en/05_d_and_a_model.en.md) | 
| **Ch.6 Governance** | Governance hardening, EU-compliant 4-phase circuit | [06_governance.ja.md](./docs/forge/ja/06_governance.ja.md) | [06_governance.en.md](./docs/forge/en/06_governance.en.md) | 
| **Ch.7 The Pulse** | Forecasting index, anti-manipulation circuit | [07_the_pulse.ja.md](./docs/forge/ja/07_the_pulse.ja.md) | [07_the_pulse.en.md](./docs/forge/en/07_the_pulse.en.md) | 
| **Ch.8 Legal Compliance** | Geopolitics, IP vault shelter, export controls | [08_legal_compliance.ja.md](./docs/forge/ja/08_legal_compliance.ja.md) | [08_legal_compliance.en.md](./docs/forge/en/08_legal_compliance.en.md) | 

### Domain-Specific Gateways (For External Specialists)

* 📊 **For Quants & Tokenomics Designers:**
  $\to$ **SOMA:** [Ch.4 Tokenomics & Finance](./docs/soma/en/04_tokenomics_finance.en.md) | **Forge:** [Ch.4 Tokenomics](./docs/forge/en/04_tokenomics.en.md) & [Ch.5 D&A Model](./docs/forge/en/05_d_and_a_model.en.md)
  *(R2S in-kind leverage, clamped GPR hedge pools, dynamic Proof-of-Burn, DAG royalty split, Mild FMP v2.0)*

* 🔐 **For Cryptographers, Hardware & Security Engineers:**
  $\to$ **SOMA:** [Ch.2 PAIOS Edge Mining](./docs/soma/en/02_paios_physical_mining.en.md) | **Forge:** [Ch.2 SATORI & ZKP](./docs/forge/en/02_satori_zkp.en.md) & [Ch.3 Proof-of-Trust](./docs/forge/en/03_proof_of_trust.en.md)
  *(Monolithic SoC enclaves, DFA chaos & EMD gating, Groth16 stealth queries, PUF/SGX physical receipts, TFA 3-tier audit)*

* ⚖️ **For Legal Engineers & Regulatory Analysts:**
  $\to$ **SOMA:** [Ch.5 Legal Fortress & 0-Yen](./docs/soma/en/05_legal_fortress_0yen.en.md) | **Forge:** [Ch.6 Governance](./docs/forge/en/06_governance.en.md) & [Ch.8 Legal Compliance](./docs/forge/en/08_legal_compliance.en.md)
  *(JP Civil Code Sec. 593 corporate separation, US AB5 / HUD FMR 1099 automation, EU AI Act 4-phase timelock, Wassenaar dual-use quarantine, multi-polar IP Vault — all [Hypothesis: unverified legal hypotheses], not compliance guarantees; see `issues/SOMA_ISSUES_EN.md` Top-15 #1/#2/#5/#7 and `issues/FORGE_ISSUES_EN.md` Part 1)*

* 🧠 **For AI & Complex Systems Researchers:**
  $\to$ **SOMA:** [Ch.3 SOMA Guild B2B](./docs/soma/en/03_soma_guild_b2b.en.md) & [Ch.6 Resilience](./docs/soma/en/06_resilience_nasa_mode.en.md) | **Forge:** [Ch.2 SATORI & ZKP](./docs/forge/en/02_satori_zkp.en.md) & [Ch.7 The Pulse](./docs/forge/en/07_the_pulse.en.md)
  *(Manifold reduction* $\mathbb{R}^D \to \mathbb{R}^d$*, complementary space phase transition, bounded task re-chunking, NASA Safe-Mode degradation, clamped Z-score market signals)*

### Audit Issues & Core Governance

| Category | Japanese (日本語) | English (英語) | 
| ----- | ----- | ----- | 
| **SOMA Audit Issues** | [SOMA_ISSUES_JP.md](./issues/SOMA_ISSUES_JP.md) | [SOMA_ISSUES_EN.md](./issues/SOMA_ISSUES_EN.md) | 
| **The Forge Audit Issues** | [FORGE_ISSUES_JP.md](./issues/FORGE_ISSUES_EN.md) | [FORGE_ISSUES_EN.md](./issues/FORGE_ISSUES_EN.md) | 
| **Architect Manifesto** | [ARCHITECT_NOTES.md](./ARCHITECT_NOTES.md) | [ARCHITECT_NOTES.md](./ARCHITECT_NOTES.md) | 
| **Disclaimer & License** | [DISCLAIMER.md](./DISCLAIMER.md) | [DISCLAIMER.md](./DISCLAIMER.md) | 

### Maintenance & Response Protocol

* **Communication Style:** Asynchronous & Irregular.

* **Availability:** Responses to Issues, Discussions, and Pull Requests are handled on an irregular basis (primarily during weekends) depending on capacity.

* **Policy:** Urgent demands or sentimental pressure will be ignored. Contributions and critical technical feedback are always reviewed asynchronously when bandwidth permits.

### License & Disclaimer

* **License:** MIT License

* **Disclaimer:** See [DISCLAIMER.md](./DISCLAIMER.md) for research & legal disclaimers.