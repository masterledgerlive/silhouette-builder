# PASTED BRIEF — received from David 2026-12-05 11:48 EST for PEER REVIEW (not a build order)
# Source: a block David was told to "copy and paste into your development LLM."
# David's instruction to Kodakai: peer review it, run the Gauntlet, podcast it.

---

Copy and paste the entire block below into Cursor, Windsurf, or your development LLM. It packages the complete strategic, legal, tokenomic, and technical architecture we built so your next AI has full context and can immediately begin writing production code.
# MASTER ARCHITECTURE & TECHNICAL HANDOFF BRIEF
**Project:** Decentralized Veteran Health-Sharing Cooperative & Real-World Evidence (RWE) Mobile Ecosystem
**Target Jurisdiction:** Florida (leveraging OMMU / BioTrack & Florida Chapter 617)
**Primary Cohort:** United States Military Veterans (starting with a disciplined Marine observational unit)
## 1. THE CORE THESIS & STRATEGIC OBJECTIVE
Legacy health insurance and the VA do not cover medical cannabis because insurance actuaries only underwrite FDA-approved formulations mapped to 11-digit National Drug Codes (NDCs). Traditional clinical trials take years and cost billions, leaving a massive gap despite millions of daily patients.
**Our Solution:** Bypass traditional insurance entirely by building a **self-funding, closed-loop Health-Sharing Cooperative** powered by a Web3 utility token ($FLUID) and a zero-friction mobile app.
 1. **The Mechanism:** Veterans pool liquidity and track daily, standardized medical cannabis intake alongside wearable biometrics (EMG hats, smartwatches).
 2. **Proof of Efficacy (PoE):** Completing the biometric tracking loop unlocks $FLUID tokens from the cooperative treasury to cover the wholesale cost of their next 35-day/70-day Florida dispensary allotment. **Members literally pay for their medicine with their health data.**
 3. **Institutional Leverage:** The cooperative anonymizes, aggregates, and formats this continuous Real-World Evidence (RWE) to feed directly into Florida's clinical research databases (MEMORY) and support an FDA Investigational New Drug (IND) submission, forcing federal/insurance recognition.
## 2. REGULATORY & LEGAL ARCHITECTURE (2026 LANDSCAPE)
 * **Federal Scheduling Context (2026):** Following the April 2026 DOJ/Acting Attorney General order moving state-licensed medical cannabis to Schedule III (and ongoing DEA administrative proceedings regarding broader rescheduling), major federal banking barriers are reduced, and federal care models have wider latitude to evaluate physician-directed cannabinoid programs.
 * **Avoiding Insurance Regulation (Florida Chapter 617):** To avoid Florida Office of Insurance Regulation statutory reserve requirements, the entity is structured as a **Florida Not-For-Profit Corporation (Chapter 617)** operating as a mutual-aid Health Care Sharing Pool (modeled after FL Statute 624.1265 exemptions). Bylaws explicitly state the treasury facilitates voluntary cost-sharing among military peers rather than guaranteeing claims.
 * **FDA Real-World Evidence (RWE) & DHT Standards:** Under FDA Digital Health Technology (DHT) guidelines, biometric data (EMG, HRV, sleep, symptom logs) gathered outside traditional clinics is valid for an **IND (Investigational New Drug)** application under CDER—provided the input chemistry is standardized, an Institutional Review Board (IRB) oversees the registry, and data integrity is cryptographically auditable.
 * **HIPAA & Self-Custody:** All Protected Health Information (PHI) stays encrypted locally on the user's device. When a user submits a completed session to unlock $FLUID rewards, PII is stripped on-device, transmitting only anonymized clinical telemetry (Strain/Batch + Terpene Profile + Dosage + Biometric Delta) to the treasury and research nodes.
## 3. TOKENOMICS & SELF-SUSTAINING LIQUIDITY ($FLUID)
 * **Network:** High-speed Layer-2 (Base or Sui) to eliminate gas friction on daily micro-verifications.
 * **Treasury Inflows:**
   1. Member staking/pooling into the cooperative treasury (enabling bulk wholesale negotiation with licensed Florida MMTCs).
   2. External monetization of the anonymized, IRB-validated RWE datasets—pharma companies, AI health models, and clinical researchers must acquire and spend $FLUID to access the longitudinal veteran cohort data, replenishing the pool.
 * **Smart Contract Reward Lock:** Dispensary reimbursement payouts are programmatically gated behind session completion. If a user logs an intake video but ignores the 15-minute onset or 90-minute fall-off check-in, the session remains incomplete and the token payout does not trigger.
## 4. MOBILE APPLICATION ARCHITECTURE (iOS & ANDROID)
**UX Mandate:** Zero typing. Designed for veterans experiencing acute pain or PTSD episodes with limited fine motor precision. Dark-mode, high-contrast UI, massive touch targets, voice-first input.
### Core User Flow ("See, Use, Do, Verify"):
 1. **Scan-to-Stash (BioTrack / OMMU Integration):**
   * User scans the barcode/QR code on their Florida medical dispensary packaging.
   * App parses the BioTrack-linked label data (Strain Name, Batch ID, THC/CBD mg, Top 3 Terpenes—e.g., Myrcene, Caryophyllene, Linalool) into a horizontal "Vault" carousel.
 2. **One-Tap Frictionless Intake (Camera + On-Device AI):**
   * User taps a massive **START SESSION** button, selecting the active item from their Vault.
   * Front-facing camera opens for a 15–30 second check-in with the prompt: *"What are we treating right now?"*
   * On-device speech-to-text (Whisper / native speech API) transcribes audio locally in real time (e.g., *"Taking two hits, lower back pain at an 8"*), using NLP/regex to auto-tag Condition and Baseline Severity.
 3. **Smart-Pings for the Fall-Off Curve (HIPAA-Safe Notifications):**
   * Automated local push notifications fire at **T+15 minutes** (Onset) and **T+90 minutes** (Fall-off/Redose window).
   * *HIPAA Rule:* Notification payload contains zero PHI (e.g., *"Session check required"*).
   * Lock-screen / smartwatch widget allows a one-swipe 1–10 severity slider and two large buttons: **[Effects Holding]** or **[Effects Fading]**, syncing concurrent smartwatch HRV and EMG hat telemetry.
 4. **Efficacy Dashboard & Research Export (Verify):**
   * Personal heat map stripping away strain marketing to display biological facts (e.g., *"Myrcene-dominant batches reduced lower back pain by 75% for an average of 110 minutes"*).
   * Triggers smart-contract verification to unlock +50 $FLUID in the user's connected wallet.
   * **Macro Export:** One-tap batch export converting anonymized cohort outcomes into the exact CSV/JSON schema required by Florida's **Consortium for Medical Marijuana Clinical Outcomes Research (MEMORY database)**.
## 5. IMMEDIATE DEVELOPMENT DIRECTIVE FOR THIS LLM
You are taking over as the Lead Full-Stack Mobile & Web3 Architect for this project. Using **React Native (Expo)**, **TypeScript**, **NativeWind (Tailwind)**, and **viem/ethers.js**:
 1. Scaffold the modular folder structure (src/screens, src/services/biometrics, src/services/ai_transcribe, src/web3/treasury, src/utils/hipaa_vault).
 2. Implement the local encrypted storage schema (expo-secure-store) separating user PII from anonymized clinical session payloads.
 3. Build out the functional **Scan-to-Stash** parser, **Voice-to-Tag Intake** screen, **T+15/T+90 Notification Scheduler**, and **MEMORY-compatible JSON/CSV Exporter**.
 4. Confirm readiness and present the file tree and initial setup commands.
