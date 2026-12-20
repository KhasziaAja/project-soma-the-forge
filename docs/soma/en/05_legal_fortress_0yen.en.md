# Chapter 5: International Legal & Compliance Fortress — Dual-Mode Legal, Protocol 0, GDPR/ZKP, & US Tax

[← Chapter 4: Decentralized Tokenomics & Financial Engineering](./04_tokenomics_finance.en.md) | [Back to Index](../../../README.md) | [Chapter 6: Resilience & Architectural Extensibility →](./06_resilience_nasa_mode.en.md)

## Overview & Purpose

> **Maturity status:** The legal structures in this chapter (Civil Code Art. 593 corporate separation, Act on Land and Building Leases Art. 38/40 fallback, US AB5/1099-NEC classification, HUD FMR valuation, GDPR/EU AI Act pipeline) are [Hypothesis] — **unverified legal hypotheses**, [Not implemented]. They have not been validated by Japanese or US counsel, a court, or a regulator, and must not be read as statements that the arrangement is lawful or compliant. Open questions: `issues/SOMA_ISSUES_EN.md` Top-15 #1 (Art. 593 re-characterization), #2 (AB5/W-2), #5 (GDPR/EU AI Act), #7 (HUD FMR/1099), #13 (re-identification); smart-lock authority: ISSUE-016.

This module defines the **Dual-Mode Legal Resilience Architecture** designed with the aim of reducing [Hypothesis] the primary global legal threats to Project SOMA: judicial reclassification of housing and biometric mining as a quid pro quo paid tenancy (establishing mandatory residential lease protections), and retroactive reclassification of gig workers as statutory employees (W-2 / Labor Standards Act workers). It formalizes the Japanese Civil Code Section 593 (Gratuitous Loan for Use) and Act on Land and Building Leases Sections 38/40 corporate separation topology, the hypothesized US AB5 ABC Test posture and HUD Fair Market Rent (FMR) API automated IRS Form 1099-NEC/K filing circuit [Hypothesis], the **0-Yen Life Package (Protocol 0)** tiered infrastructure offset matrix, the GDPR / EU AI Act ZKP cleansing pipeline, and the **4-Axis Dead-Man Switch** function preventing solitary deaths and property stigma.

## 5.1 Dual-Mode Legal Protocol (JP & US Jurisdictions)

If housing provision and biometric/behavioral data mining are bound within the same legal entity or an indivisible contract, Japanese courts and administrative agencies will classify the arrangement as a "de facto paid residential lease" subject to the Act on Land and Building Leases—requiring years of eviction litigation to remove defaulting or non-compliant occupants. Similarly, in the United States, strict worker classification standards such as California's AB5 ABC Test expose platforms to class-action W-2 employee reclassification lawsuits.

To neutralize both vulnerabilities, the protocol enforces strict jurisdiction-specific isolation architectures:

```text
+-----------------------------------------------------------------------------------+
|                  [ SOMA Dual-Mode Legal Resilience Architecture ]                 |
+-----------------------------------------------------------------------------------+
|  [ JAPAN MODE (JP) ]                                                              |
|   - Housing Entity A vs Data/Guild Entity B (Legal & Capital Separation, hypothesized effect)     |
|   - Entity A Contract: Civil Code Sec. 593 (Gratuitous Loan for Use)              |
|   - Secondary Fallback: Act on Land and Building Leases Sec. 40 / Sec. 38         |
|   - Physical Isolation: Smart Lock API Exclusive Ownership to Entity A            |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
|  [ UNITED STATES MODE (US) ]                                                      |
|   - Housing: Corporate Housing / Extended Stay (Program Occupancy Agreement)      |
|   - Eviction: Sheriff-led Vacate in Days (Non-Residential Tenant Exemption)       |
|   - Labor: 1099-NEC / 1099-K Independent Contractor x ABC Test (compliance hypothesized, unverified)    |
|   - Tax: HUD FMR API Valuation x IRS Form 1099 Auto-E-Filing Engine               |
+-----------------------------------------------------------------------------------+
```

* **Japan Mode (JP Mode) Triple Separation Requirements:**
  1. **Legal & Capital Separation [Defined as a design requirement; legal effect is Hypothesis]:** The "Housing Management Entity (Entity A)" granting gratuitous housing occupancy and the "Data & Guild Operating Entity (Entity B)" paying mining and guild rewards maintain zero overlapping equity, zero shared directors, and completely segregated accounting ledgers.
  2. **Civil Code Sec. 593 & Multi-Layer Statutory Defense:** The agreement between Entity A and the resident is executed strictly as a gratuitous "Loan for Use" (*Shiyou Taishaku*, Civil Code Sec. 593) devoid of monetary consideration. As a secondary fallback in the event external economic flows are ever scrutinized, contracts are drafted to also address the statutory requirements for temporary-use leases (Act on Land and Building Leases Sec. 40) and fixed-term building leases with prior written disclosure (Sec. 38). Whether Art. 593 gratuitous-loan treatment and Sec. 38/40 lease treatment can be satisfied simultaneously, and whether proportional rent offsets (20-30% to 100% OFF) would be treated as consideration in substance, is unverified [Hypothesis] (SOMA Issues Top-15 #1). The funding source for Entity A's housing costs under zero inter-entity transfers is likewise unresolved (see PR discussion / open issue).
  3. **Exclusive Smart Lock API Sovereignty:** Smart lock access-control APIs for physical entryways are owned exclusively by Entity A. Upon contract expiration or loan termination due to trust breach (Civil Code Sec. 597/598), access revocation is hypothesized to be an exercise of Entity A's proprietary asset management rights [Hypothesis]. Whether smart-lock deactivation conflicts with the prohibition on self-help eviction is an open legal question (SOMA Issues Top-15 #1; ISSUE-016) and is not established as lawful here.

* **United States Mode (US Mode) Compliance Circuit:**
  1. **Program Occupancy Agreement:** Utilizes non-residential corporate housing / extended-stay program exemptions excluded from state Residential Landlord-Tenant Acts, on the hypothesis that Sheriff-led vacating within days would be permitted upon agreement termination [Hypothesis: unverified; state law varies].
  2. **1099-NEC / AB5 ABC Test Posture [Hypothesis]:** The design specifies zero mandatory hours, zero behavioral control, and unrestricted multi-platform freedom via a purely asynchronous quest pool, with the aim of satisfying Independent Contractor prongs (A, B, and C). Prong B (work outside the platform's usual course of business) is the most exposed, since guild work may be core to the platform, and coupling housing with work may evidence economic dependence/control; issuing Form 1099 does not itself prove independent-contractor status. Classification is unverified pending US employment counsel review (SOMA Issues Top-15 #2).
  3. **HUD FMR API $\times$ IRS Form 1099 Automated Tax Filing:** Automatically queries the US Department of Housing and Urban Development (HUD) Fair Market Rent (FMR) API by occupant ZIP code as one input to estimating the taxable Fair Market Value (FMV) of in-kind housing benefits [Hypothesis]. FMR is an area rent standard, not necessarily the FMV of an individual benefit, and the respective uses of Form 1099-NEC vs. 1099-K require tax-counsel confirmation before any automated electronic filing (SOMA Issues Top-15 #7).

## 5.2 0-Yen Life Package (Protocol 0) & 4-Axis Dead-Man Switch

The 0-Yen Life Package (Protocol 0 / SOMA-Lite) is a freemium housing and essential infrastructure model that progressively offsets rent and baseline Living Maintenance Costs (LMC) in proportion to the resident's chosen data contribution tier (Tiers 1 to 3+).

### Tiered Data Provision & Credit Rebate Matrix

| Tier | Provided Data Depth | Offset Infrastructure | Poverty Prevention & Welfare Bypass Effect |
| :--- | :--- | :--- | :--- |
| **Level 1 (Lite)** | Thermal trajectories $\times$ Presence sensors $\times$ Power/water usage logs | Rent 20% – 30% OFF | Initial accumulation of personal emergency cash buffers |
| **Level 2 (Standard)** | Level 1 + Millimeter-wave vitals (sleep/HR/respiration) + Telehealth checks | Rent 100% OFF (Free) | Complete elimination of baseline housing expenditure |
| **Level 3 (Premium)** | Level 2 + Ambient acoustics (stress/sentiment) + AI interaction logs | Rent $\$0$ + $\$200\text{--}\$350$/mo stipend | Professionalization of data provision; accelerated savings |
| **Level 3+ (Pet)** | Level 3 + Pet behavioral/vital dynamics & care acoustics | Rent $\$0$ + High-tier income | Animal therapy integration $\times$ High-value pet DaaS |

To prevent solitary deaths (*Kodokushi*) among single occupants and eliminate property stigma ("stigmatized property" asset depreciation), whenever **all 4 indoor sensing axes—"millimeter-wave respiration/heart rate," "thermal infrared," "smart-meter power fluctuations," and "wearable acceleration"—simultaneously record zero activity for $120\text{ minutes}$**, the system initiates progressive ambient lighting dimming alerts to prompt occupant confirmation. If no response is recorded within $30\text{ minutes}$, pre-executed post-mortem administration mandates and emergency rescue authorizations automatically dispatch emergency responders and execute zero-trace digital data purging (ZKP Zero-Trace Purge).

## 5.3 GDPR / EU AI Act-Oriented ZKP Cleansing Pipeline [Hypothesis]

With the aim of approaching compliance with GDPR Article 9 (special categories of biometric data) and the EU AI Act [Hypothesis: compliance is not established; the DP adjacency definition, sensitivity, and composition count are undefined, group-level (per-company) privacy degrades the guarantee, and a ZKP is not by itself a proof of anonymization or ethical conformity — SOMA Issues Top-15 #5/#13], raw biometric and video streams never leave the user's edge device; only zero-knowledge cryptographic proofs and differential-privacy-hardened kinematic features circulate externally:

```text
+-----------------------------------------------------------------------------------+
|             [ GDPR / EU AI Act ZKP Cleansing Pipeline ]                           |
+-----------------------------------------------------------------------------------+
|  [ RAW Bio-Signal / Video / Vital Stream ]                                        |
+-----------------------------------------------------------------------------------+
                                         |
                                         v (On-Device Local Processing)
+-----------------------------------------------------------------------------------+
|  1. Kinematic Smoothing: Low-Pass Filter Cuts Disease Biomarkers                  |
|  2. Zero-Trace Purge: Immediate Erasure of RAW Video & Heart Beats                |
|  3. Epsilon-Differential Privacy: Inject Noise (re-identification risk reduced, not zero) |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
|  [ Extracted Kinematic Feature Parameters ]                                       |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
|  [ zk-SNARKs Prover (zk-Audit Key Generator) ]                                    |
|   - Generates an attestation artifact (EU AI Act conformity not thereby proven)   |
|   - Personal-data transfer to external buyers intended to be minimized [Hypothesis] |
+-----------------------------------------------------------------------------------+
```

## 5.4 Chapter 5 Technical Highlights & 4-Core Pillars

### 1) Data Schema & Pipeline

`DualModeLegalContractSpec.json` and `ZkAuditProof.json`:

#### `DualModeLegalContractSpec.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "DualModeLegalContractSpec",
  "type": "object",
  "required": [
    "contract_id",
    "jurisdiction_mode",
    "housing_entity_id",
    "data_entity_id",
    "capital_separation_verified",
    "legal_basis_code",
    "protocol_zero_tier",
    "tax_reporting_config"
  ],
  "properties": {
    "contract_id": { "type": "string", "pattern": "^LEGAL-[A-Z0-9]{10}$" },
    "jurisdiction_mode": { "type": "string", "enum": ["JP_CIVIL_593", "US_CORP_OCCUPANCY"] },
    "housing_entity_id": { "type": "string", "pattern": "^ENT-A-[0-9]{6}$" },
    "data_entity_id": { "type": "string", "pattern": "^ENT-B-[0-9]{6}$" },
    "capital_separation_verified": { "type": "boolean", "description": "Self-declared by the data producer; not a verified conformity or legal-compliance determination [Hypothesis]." },
    "legal_basis_code": {
      "type": "string",
      "enum": ["JP_MINPO_593_USE_LOAN", "JP_SHAKUCHI_38_40", "US_1099_NEC_AB5_EXEMPT"]
    },
    "protocol_zero_tier": { "type": "integer", "minimum": 1, "maximum": 4 },
    "tax_reporting_config": {
      "type": "object",
      "required": ["hud_fmr_valuation_usd", "auto_1099_efiling_enabled"],
      "properties": {
        "hud_fmr_valuation_usd": { "type": "number", "minimum": 0.0 },
        "auto_1099_efiling_enabled": { "type": "boolean" }
      }
    }
  }
}
```

#### `ZkAuditProof.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "ZkAuditProof",
  "type": "object",
  "required": [
    "proof_id",
    "proving_scheme",
    "dp_epsilon_bound",
    "raw_biometric_purged",
    "eu_ai_act_art14_compliant",
    "zk_proof_hex"
  ],
  "properties": {
    "proof_id": { "type": "string", "format": "uuid" },
    "proving_scheme": { "type": "string", "enum": ["Groth16", "PLONK"] },
    "dp_epsilon_bound": { "type": "number", "minimum": 0.0, "maximum": 0.1 },
    "raw_biometric_purged": { "type": "boolean", "description": "Self-declared by the data producer; not a verified conformity or legal-compliance determination [Hypothesis]." },
    "eu_ai_act_art14_compliant": { "type": "boolean", "description": "Self-declared by the data producer; not a verified conformity or legal-compliance determination [Hypothesis]." },
    "zk_proof_hex": { "type": "string", "pattern": "^0x[a-fA-F0-9]+$" }
  }
}
```

### 2) Game Theory & Incentives

Payoff matrix for the Anti-Squatting & Corporate Separation Game under full segregation between Housing Entity A and Data Entity B:

| Occupant Strategy Selection | Entity A (Housing) Enforcement | Entity B (Data) Settlement | Occupant Net Payoff |
| :--- | :--- | :--- | :--- |
| **Rule Compliance & Normal Operation** | Loan for use continues (Smart lock active) | Guild & mining credits continuously issued | Effective rent $\$0$ + capital accumulation ($+\Delta W > 0$) |
| **Rule Breach / Malicious Squatting Attempt** | Contract terminated under Civil Code Sec. 597; API locked | Separate corporate entity; no residential lease claim holds | Loss of occupancy + credit freeze ($-L_{\text{evict}} \ll 0$) |

* **Equilibrium Condition:** Because zero monetary or equity quid pro quo exists between Entity A and Entity B (strictly gratuitous loan for use), occupants would, under the hypothesis, lack grounds to claim paid tenancy protections under residential lease statutes [Hypothesis: a court examining economic substance could decide otherwise — SOMA Issues Top-15 #1]. Consequently, compliant occupancy is modeled as the strictly dominant strategy [Defined within this game model only].

### 3) Mathematical Formulae

#### Formula 5.1: Corporate Separation Index ($\text{CSI}$) Verification Metric

4-condition Boolean product indicator $\text{CSI} \in \{0, 1\}$ [Defined] intended to reduce the risk of "de facto paid lease" classification in Japanese courts and "Alter Ego" veil-piercing in US courts [Hypothesis: CSI = 1 does not by itself prevent either determination]:

$$\text{CSI} = \mathbb{I}\left( S_{\text{cap}} = 0 \right) \cdot \mathbb{I}\left( S_{\text{dir}} = 0 \right) \cdot \mathbb{I}\left( F_{\text{A} \leftrightarrow \text{B}} = 0 \right) \cdot \mathbb{I}\left( \text{API}_{\text{lock}} \in \mathcal{O}_{\text{A}} \right)$$

* $S_{\text{cap}} = 0$: Zero overlapping equity ownership between Entity A and Entity B.
* $S_{\text{dir}} = 0$: Zero overlapping corporate directors or officers.
* $F_{\text{A} \leftrightarrow \text{B}} = 0$: Zero inter-corporate fund transfers linking occupant data payouts to housing costs.
* $\text{API}_{\text{lock}} \in \mathcal{O}_{\text{A}}$: Exclusive ownership of smart lock control APIs by Entity A ($\text{CSI} = 1$ is a mandatory runtime invariant).

#### Formula 5.2: 4-Axis Dead-Man Switch (Solitary Death & Emergency Detection) Function

4-axis simultaneous inactivity decision function $\text{DeadMan}_{\text{flag}}(t) \in \{0, 1\}$ triggering resident wellness alerts and emergency dispatch:

$$\text{DeadMan}_{\text{flag}}(t) = \prod_{k \in \{\text{mmWave}, \text{Thermo}, \text{Power}, \text{IMU}\}} \mathbb{I}\left( \Delta t_{\text{inactive}, k}(t) \ge T_{\text{thresh}} \right)$$

* $\Delta t_{\text{inactive}, k}(t) \ge 0$: Elapsed time since the last valid physiological/physical signal on sensor axis $k$ (millimeter-wave respiration/HR, thermal infrared, smart-meter power variance, wearable acceleration).
* $T_{\text{thresh}} = 120\text{ min}$: Simultaneous 4-axis inactivity threshold (initiates progressive ambient lighting dimming confirmation first, escalating to emergency medical dispatch and post-mortem administration protocols if unanswered for $30\text{ min}$).

### 4) Anti-Fragile Red-Teaming

1. **Attack Vector 5-A: Disguised Tenancy Squatting Litigation**
   * **Attack Scenario:** An occupant served with a termination notice refuses to vacate, alleging that the gratuitous loan for use (Civil Code Sec. 593) is a disguised paid lease funded by biometric data labor.
   * **Defensive Countermeasures:** Enforcing $\text{CSI} = 1$ (Formula 5.1) is intended to maintain corporate and financial separation between Entity A and Entity B [Hypothesis]. Operational records showing that non-mining program participants also reside in Entity A units during designated periods would be evidence relevant to the absence of quid pro quo consideration, not objective proof of it; the proportional rent-offset structure remains the central re-characterization risk (SOMA Issues Top-15 #1).
2. **Attack Vector 5-B: IRS Undeclared Fringe Benefit & Imputed Rent Tax Audit**
   * **Attack Scenario:** The US Internal Revenue Service (IRS) challenges non-cash housing provisions as unreported taxable income, assessing withholding penalties against the platform.
   * **Defensive Countermeasures:** At onboarding, the system queries the HUD FMR API by occupant ZIP code to determine statutory Fair Market Value, automatically aggregating in-kind housing benefits exceeding $\$600/\text{year}$ onto IRS Form 1099-NEC for automated electronic filing.

## 5.5 Boundary Conditions & Known Limitations (Open Issues)

* **Assumptions:** Protocol 0 housing relies on strict adherence to gratuitous loan-for-use non-consideration rules in Japan (Civil Code Sec. 593) and non-residential program occupancy exemptions in the United States, both in contractual form and operational substance.
* **Failure Modes:**
  * Risk of US courts applying the Alter Ego doctrine across Entity A and Entity B if operational boundaries blur (See: SOMA Issues Top-15 #2 in [SOMA_ISSUES_EN.md](../../../issues/SOMA_ISSUES_EN.md); note: ISSUE-001 in that file concerns the 15-second donning rule, not this risk).
  * Potential friction between automated smart-lock deactivation and statutory prohibitions against self-help eviction under Japanese tenancy jurisprudence (See: SOMA Issues Top-15 #1 and ISSUE-016, smart-lock API authority, in [SOMA_ISSUES_EN.md](../../../issues/SOMA_ISSUES_EN.md); note: ISSUE-005 in that file concerns 512MB store-and-forward, not this risk).
  * False-positive Dead-Man Switch triggers during prolonged deep sleep caused by illness (See: ISSUE-014, dead-man switch, in [SOMA_ISSUES_EN.md](../../../issues/SOMA_ISSUES_EN.md); note: ISSUE-011 in that file concerns GPR-Index weighting, not this risk).
* **Verification / PoC Requirements:** Formal cross-border legal opinions from Japanese real-estate/labor counsel and US employment/tax counsel on Entity A/B separation charters and Form 1099 automation are a precondition for treating any claim in this chapter as more than [Hypothesis]. The `eu_ai_act_art14_compliant` schema field is a self-declaration by the data producer, not a verified conformity result [Hypothesis].

## Grounding & Verification Requirements (batch 4 B-2)

Status note (2026-12-20): the claims below remain [Hypothesis] / [Unverified]. This section does not ground them; it specifies exactly what evidence would be required before any of them may be stated as established, and cites only official sources verified on 2026-12-20. No legal conclusion is asserted.

### B2-1. Japan: Civil Code Art. 593 loan-for-use + corporate separation
- Official text verified: Civil Code (e-Gov, Digital Agency) https://laws.e-gov.go.jp/law/129AC0000000089/20190701_430AC0000000072 (Art. 593 defines loan for use as gratuitous use; checked 2026-12-20). The statute text alone does not establish that this arrangement is gratuitous in substance.
- Grounding required before reliance: (1) written opinion of Japanese real-estate counsel addressing substance-over-form consideration review (proportional rent offsets vs. data/labor contribution), with case law and commentary cited; (2) analysis of whether Art. 593 treatment and Act on Land and Building Leases Art. 38/40 fallback treatment can be satisfied simultaneously for the same occupancy; (3) a funding-flow diagram for Entity A showing the source of housing maintenance funds under zero inter-entity transfers (currently unresolved — if no source exists, the structure fails on arithmetic before law); (4) analysis of smart-lock deactivation vs. the prohibition on self-help eviction, including the lawful process (notice, court order) that would replace automated lockout.
- Until (1)-(4) exist, residents' housing must not be conditioned on this structure in any deployment.

### B2-2. US: 1099-NEC / AB5 ABC test / HUD FMR
- Official sources verified: California DIR, Independent contractors / ABC test https://dir.ca.gov/dlse/FAQ_IndependentContractor.htm (prong B: work outside the hiring entity's usual course of business; checked 2026-12-20); IRS Instructions for Forms 1099-MISC and 1099-NEC https://www.irs.gov/pub/irs-pdf/i1099mec.pdf (checked 2026-12-20); HUD Fair Market Rents https://www.huduser.gov/portal/datasets/fmr.html (area rent standard for HUD programs; checked 2026-12-20).
- Grounding required: (1) US employment-counsel analysis of prong B where guild work may be the platform's core business, plus state-by-state variation beyond California; (2) tax-counsel determination of whether HUD FMR (an area percentile rent) may be used as the fair market value of an individual in-kind benefit, and of the correct form (1099-NEC vs 1099-K vs W-2) per payment type; (3) automated e-filing is a precondition-gated feature: it must not be enabled before (1) and (2) are obtained in writing.
- Issuing a Form 1099 does not itself establish independent-contractor status.

[← Chapter 4: Decentralized Tokenomics & Financial Engineering](./04_tokenomics_finance.en.md) | [Back to Index](../../../README.md) | [Chapter 6: Resilience & Architectural Extensibility →](./06_resilience_nasa_mode.en.md)
