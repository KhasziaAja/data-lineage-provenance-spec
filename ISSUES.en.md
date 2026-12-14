### Open Engineering, Cryptographic, and Legal Research Issues (ISSUES.en.md)

[*日本語版 (ISSUES.ja.md)*](./ISSUES.ja.md)

**Document ID:** DLPS-ISSUES-01  
**Status:** Open Call for Research & Contributions (Public Specification)  
**License:** MIT License  
**Contribution Policy:** Pull requests addressing formal proofs, SNARK circuit implementations, AST/XML claim parsers, or differential privacy bounds are welcomed. Do not submit proprietary calibration curves or temporal chaffing distributions.

This document catalogs the ten primary unresolved cryptographic, graph-theoretic, intellectual property law, and distributed-systems bottlenecks (**Issue #01** through **Issue #10**) required to transition **Data Lineage & Provenance Spec (DLPS-SPEC-01)** from formal specification to planet-scale production deployment.

---

#### Layer A: Cryptography, Zero-Knowledge Proofs & Privacy

##### Issue #01: $O(1)$ Recursive SNARK State-Folding for Lazy Assurance-Level Evaluation
* **Context & Bottleneck:** Under `Patch-DL-04` (Lazy Assurance-Level Evaluation), resolving $\text{Assurance}_{\text{eff}}(r, t)$ and verifying $\max_{u \in \text{Anc}(r)} \text{Rev}(u, t) = 0$ at read time requires traversing ancestor chains that may span thousands of hops in mature patent trees or iterative R&D graphs.
* **Objective:** Design a recursive SNARK / folding circuit (e.g., Nova, SuperNova, or Protostar) that maintains an incremental, $O(1)$-verifiable state commitment attesting that all upstream ancestors in $\text{Anc}(r)$ remain unrevoked and satisfy $\text{Assurance}_{\text{state}}(u, t) \le k$.

##### Issue #02: Formal Graph Differential Privacy (Graph-DP) Bounds Against Topology De-Anonymization
* **Context & Bottleneck:** Even when raw payloads $X_r$ are hidden behind **Satori ZKP Shield** (`Patch-DL-03`) and pairwise royalty links are masked via **Stealth Cumulative Payout** (`Patch-DL-05`), adversaries may analyze public DAG degree distributions (in-degree / out-degree motifs) and post-chaffing arrival timestamps to infer institutional identity or R&D trajectory.
* **Objective:** Establish formal $(\epsilon, \delta)$-Graph Differential Privacy bounds for topological obfuscation (decoy node injection and edge-splitting) without distorting normalized edge-mass conservation (`Patch-DL-02`).

##### Issue #08: Lightweight In-Circuit Semantic Causal Delta ($\Delta_{\text{causal}}$) Verification
* **Context & Bottleneck:** Constraint 4 of $\mathcal{R}_{\text{Lineage}}$ requires proving $\Delta_{\text{causal}}(\{X_p\} \to X_r) > \theta_{\text{causal}}$ inside an arithmetic ZKP circuit without revealing $X_p$ or $X_r$. Evaluating full transformer embeddings inside a SNARK is computationally prohibitive.
* **Objective:** Formulate a SNARK-friendly locality-sensitive hashing (LSH) or quantized spectral distance metric capable of verifying non-trivial technical derivation under $2^{20}$ R1CS/Plonkish constraints.

---

#### Layer B: Intellectual Property Law, Mechanism Design & Valuation

##### Issue #03: Patent Claim-Tree Dependency & Causal Weight ($\alpha_e$) Extractor
* **Context & Bottleneck:** Patent specifications (USPTO, JPO, EPO bulk XML) express technical lineage through legal boundary syntax (e.g., *"characterized in that..."* / *"comprising..."*), mixing substantive bottleneck dependencies with boilerplate defensive citations.
* **Objective:** Implement a deterministic claim-tree AST parser mapped to IPC/CPC ontologies that distinguishes substantive technical reliance from nominal prior-art citations to compute objective edge weights $\alpha_{p \to r}$.

##### Issue #04: Game-Theoretic Equilibrium for Negative vs. Positive IP Cap ($\theta_{\text{neg-max}}$)
* **Context & Bottleneck:** In Equation 5.5, setting $\theta_{\text{neg-max}}$ too high erodes commercialization incentives for downstream patent holders ($R_{\text{pos}}$), whereas setting it too low starves the ledger of high-value failure logs ($\mathcal{V}_{\text{neg}}$).
* **Objective:** Prove Nash equilibrium bounds for $\theta_{\text{neg-max}}$ across high-capital R&D sectors (e.g., pharmaceuticals, semiconductors, materials science) as a function of empirical failure-to-breakthrough ratios.

##### Issue #05: Anti-Troll Staking & Escrow Window Calibration for `QUARANTINE` Challenges
* **Context & Bottleneck:** When an adversary flags an upstream node for contamination or falsification, transitioning to `QUARANTINE` (`rev_code = 1`) suspends downstream purity and routes epoch payouts to escrow holdback. Competitors could weaponize spurious challenges to freeze rival commercial launches.
* **Objective:** Define symmetric challenger staking slash conditions and formal dispute-resolution state transitions (`QUARANTINE` $\leftrightarrow$ `VALID` / `HARD_REVOKED`) that neutralize griefing attacks without delaying legitimate contamination containment.

---

#### Layer C: Cross-Standard Interoperability, Legal Compliance & Distributed Systems

##### Issue #06: Sub-Second Bidirectional CRL/OCSP Revocation Bridge for C2PA & W3C VC
* **Context & Bottleneck:** When external credentials signed under **C2PA** or **W3C Verifiable Credentials** are ingested as Assurance Level C root anchors, upstream certificate revocations must propagate rapidly into the DLPS Merkle-DAG.
* **Objective:** Specify a deterministic cryptographic relay and timestamped inclusion proof adapter translating external X.509 CRL / OCSP / `StatusList2021` updates into `rev_code` state transitions.

##### Issue #07: Cross-Jurisdictional GDPR Anonymization Adequacy Post-Cryptographic Shredding
* **Context & Bottleneck:** Under `Patch-DL-03`, destroying off-chain key $K_r$ and blinding factor $\rho_r$ renders ciphertext $\text{Cipher}_r$ computationally unrecoverable, leaving only salted commitment $C_{\text{payload}}(r)$ on-chain.
* **Objective:** Produce a formal legal-cryptographic compliance framework verifying that salted Pedersen/Poseidon commitments with destroyed preimage keys satisfy European Data Protection Board (EDPB) anonymization thresholds under GDPR Article 17.

##### Issue #09: Causal DAG Alignment for Air-Gapped & Offline Laboratory Synchronization
* **Context & Bottleneck:** Industrial laboratories, defense R&D facilities, and field sensor arrays frequently operate in air-gapped environments, batch-uploading multi-node derivation subgraphs hours or weeks after local creation.
* **Objective:** Define a Hybrid Logical Clock (HLC) and hardware-enclave monotonic counter reconciliation protocol that merges offline subgraphs into the global DAG while preserving strict causal ordering ($t_{\text{issue}}(r) > t_{\text{issue}}(p)$).

##### Issue #10: Traditional Banking Settlement & Bankruptcy Lien Priority Bridge
* **Context & Bottleneck:** While `RoyaltySplitReceipt` proves cumulative attribution on-chain, commercial licensees often settle licensing fees via traditional fiat banking rails (SWIFT / SEPA), and upstream contributors may enter corporate insolvency proceedings.
* **Objective:** Draft standardized legal-technical escrow agreements and cross-border lien priority templates reconciling off-chain fiat disbursement enforcement with statutory insolvency priority rules across major IP jurisdictions.
