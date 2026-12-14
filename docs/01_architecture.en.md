### 01. System Architecture, Boundaries, and Defense Patches

*[日本語版 (01_architecture.ja.md)](./01_architecture.ja.md)*

**Document ID:** DLPS-SPEC-01  
**Status:** RFC Draft v1.0 (Public Specification)  
**License:** MIT License  
**Engineering Note:** AI-Assisted Structural Engineering  

This document defines the operational scope, non-goals, four system responsibility boundaries, five adversarial red-teaming defense patches (Patch-DL-01 through Patch-DL-05), and the formal mathematical structure governing the **Data Lineage & Provenance Spec**.

---

#### 1. Operational Scope & System Boundaries

##### 1.1 In-Scope Capabilities (maturity-tagged; not guarantees)
1. **Append-Only Content-Addressed Merkle-DAG [Defined] (as a data structure; Hypothesis as a deployed ledger):** Anchors primary R&D logs, patent claims, experimental protocols, and academic preprints as content-addressed nodes bound cryptographically to their parent hash sets $\{P_1, \dots, P_n\}$. Immutability and priority effect depend on the unspecified ledger operator/validator set and timestamp source (offline ordering: `ISSUES.en.md` Issue #09).
2. **Privacy-Preserving Provenance via Satori ZKP Shield [Hypothesis] [Not implemented]:** Intended to enable originators to prove valid causal derivation and upstream audit compliance without exposing raw experimental parameters, trade secrets, or unpublished manuscripts to the verifier. The defined relation requires prover possession of parent preimages, and `Audit-Score`/$\Delta_{\text{causal}}$ are not operationally defined (`ISSUES.en.md` Issue #08).
3. **Weakest-Link Provenance Invariant & Retroactive Contamination Propagation [Defined] (as rules; Hypothesis as a system property):** Caps effective downstream assurance levels ($\text{Assurance}_{\text{eff}}$) by the weakest ancestor node and defines quarantine/hard-revocation propagation across all descendants, conditional on complete ancestor sets, revocation authority/dispute handling (`ISSUES.en.md` Issue #05), and query-time resolution cost (Issue #01).
4. **Asynchronous Assurance-Level Promotion (Assurance Level C $\to$ Assurance Level A) [Defined] (as a state rule; Hypothesis):** Permits early-stage drafts (Assurance Level C) to advance monotonically to higher assurance ranks (Assurance Level B / Assurance Level A) upon subsequent peer review or physical audit without mutating their original DAG node identifiers. `EvalAssurance` is undefined and no demotion/expiry path is specified.
5. **Multi-Path DAG Royalty Attribution [Defined] (as formulas given specified inputs; Hypothesis as anti-Sybil):** Computes normalized contribution weights across complex dependency graphs to distribute downstream commercial licensing revenue across both positive IP (patents/papers) and negative IP (validated failure logs). Anti-Sybil resistance is not established by normalization while $\alpha$ is submitter-declared (`ISSUES.en.md` Issue #03); cap equilibrium is [Needs empirical validation] (Issue #04).
6. **Cryptographic Shredding Structure [Hypothesis]:** Separates off-chain encrypted payloads from on-chain cryptographic commitments, intended to allow record-level key destruction in response to statutory erasure requests without invalidating downstream Merkle-DAG proofs. Whether this satisfies statutory erasure/GDPR anonymization criteria is unverified (`ISSUES.en.md` Issue #07); read as shredding-compatible structure, not established legal compliance.

##### 1.2 Out-of-Scope / Non-Goals (Structural Limitations)
* **No Statutory Patent Grant or Judicial Substitution:** Provides cryptographic proof of prior art and technical derivation, not patent examiner novelty rulings or judicial infringement judgments.
* **No Capture of Unregistered Off-Chain Contracts:** Cannot track or enforce bilateral licenses executed privately without on-DAG handover signatures.
* **No Automated Extraction of Unrecorded Tacit Knowledge:** Tracks recorded artifacts and claim dependencies; cannot infer undocumented human heuristics.
* **No Fiat Bank Clawback Execution:** Issues attribution proofs and settlement receipts [Defined] (as formats); does not execute statutory garnishment across traditional banking networks (e.g., SWIFT) (bridging unresolved: `ISSUES.en.md` Issue #10).
* **No Bulk Binary Hosting:** Stores cryptographic digests, ZKP proofs, and content-addressable URIs—not multi-petabyte raw datasets or full patent PDF archives.

##### 1.3 Four System Responsibility Boundaries

| Boundary | Protocol Responsibility (Inside) | External Responsibility (Outside) | Interface Standard |
| :--- | :--- | :--- | :--- |
| **1. Upstream Ingestion Boundary** | Receipt verification, Merkle-DAG node binding, parent chain validation, asynchronous assurance-level promotion. | Physical sensor anti-tampering, raw data cleansing audits, patent XML/LaTeX syntactic parsing. | Signed Provenance Receipt & Ingestion Schema |
| **2. IP & Settlement Boundary** | Multi-path DAG traversal, normalized weight calculation, stealth epoch payout proof generation. | Fiat/smart-contract fund transfer, tax withholding, bankruptcy lien priority adjudication. | `RoyaltySplitReceipt` (JSON / Protobuf) |
| **3. Open Spec vs. Core Boundary** | **Public:** DAG schemas, weakest-link invariants, ZKP circuit I/O, C2PA/W3C VC bindings. | **Foundry Core (Closed):** Temporal chaffing distributions, canary trap rates, domain-specific decay curves. | Lineage Query & ZKP Verifier Interface |
| **4. Downstream & Standards Boundary** | Transitive purity computation, retroactive contamination flags, external CRL/OCSP state translation. | Downstream ML training weight application, external C2PA/W3C certificate authority key management. | `GET /v1/lineage/{id}/purity` & C2PA/VC Bridge |

---

#### 2. Adversarial Red-Teaming & Five Defense Patches

Adversarial modeling against mathematical degeneracy, economic Sybil gaming, legal erasure deadlocks, write-amplification DoS, and graph-reconstruction side channels produced five structural patches [Hypothesis] (as protections):

##### 2.1 Patch-DL-01: Logarithmic Purity Floor Clamp
* **Vulnerability Addressed (Multiplicative Purity Collapse):** Naive multiplicative lineage equations ($T_{\text{lineage}} = \prod T_{\text{hash}}$) cause legitimate, uncontaminated deep dependency trees (e.g., 100-generation patent claim chains or iterative R&D logs with $T_{\text{hash}} = 0.98$) to decay exponentially toward zero ($0.98^{100} \approx 0.13$).
* **Defense Mechanism:** Replaces multiplicative accumulation with a bottleneck-minimum clamp across all ancestors modulated by a gentle logarithmic depth factor:

$$T_{\text{lineage}}(r, t) = \mathbb{I}\left( \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}(u, t) = 0 \right) \cdot \min_{u \in \text{Anc}(r) \cup \{r\}} T_{\text{hash}}(u) \cdot \frac{1}{1 + \gamma_{\text{depth}} \ln(1 + d(r))}$$

With the Public baseline $\gamma_{\text{depth}} = 0.01$, a 100-generation uncontaminated chain retains $>95\%$ of its weakest-link purity while immediately collapsing to $0$ if any ancestor enters Quarantine ($\text{Rev} = 1$) or HardRevoked ($\text{Rev} = 2$).

##### 2.2 Patch-DL-02: Normalized Edge-Mass Conservation
* **Vulnerability Addressed (Diamond-DAG Path Proliferation):** Summing raw unnormalized path weights across all paths $\pi \in \text{Paths}(u \to r^*)$ allows an attacker to insert $K$ parallel intermediate dummy nodes between ancestor $u$ and descendant $r^*$, multiplying path count and inflating royalty attribution shares by $K\times$.
* **Defense Mechanism:** Enforces strict incoming edge-weight normalization at every node $y \in \mathcal{V}$:

$$\forall y \in \mathcal{V} \text{ with } \mathcal{P}(y) \neq \emptyset, \qquad \sum_{x \in \mathcal{P}(y)} \alpha_{x \to y} = 1, \quad \alpha_{x \to y} \in (0, 1]$$

This aligns reverse attribution flow with an absorbing Markov chain, so that — given the normalization constraint holds at every node — total probability mass flowing back to any ancestor $u$ across diamond subgraphs does not exceed $1.0$ [Defined]. Mass conservation alone does not establish anti-Sybil resistance when $\alpha$ values are self-declared [Hypothesis] (`ISSUES.en.md` Issue #03).

##### 2.3 Patch-DL-03: Commitment-Immutable Proof Freezing
* **Vulnerability Addressed (Post-Erasure Verification Deadlock):** When an upstream originator destroys off-chain decryption keys (Cryptographic Shredding) in response to GDPR right-to-erasure requests — whose legal adequacy post-shredding is unverified (`ISSUES.en.md` Issue #07) — raw payload $X_p$ ceases to exist, threatening to break descendant ZKP verification or causal delta re-audits.
* **Defense Mechanism:** Freezes the cryptographic payload commitment $C_{\text{payload}}(p) = \text{Commit}(X_p, \rho_p)$ and initial ZKP validity proof $\Pi_{\text{init}}(p)$ on-chain at registration. Off-chain key destruction erases only payload recoverability while leaving $C_{\text{payload}}(p)$ and node digest $\text{ID}(p)$ intact, designed to allow descendant ZKP circuits to verify derivation against frozen commitments after key destruction [Hypothesis]; "indefinitely" additionally depends on ledger/circuit longevity and on the unresolved in-circuit relation (`ISSUES.en.md` Issue #08).

##### 2.4 Patch-DL-04: Lazy Assurance-Level Evaluation
* **Vulnerability Addressed (Write-Amplification DoS on Assurance-Level Promotion):** Eagerly recomputing and rewriting $\text{Assurance}_{\text{eff}}$ across millions of descendant nodes whenever an upstream draft is promoted from Assurance Level C to Assurance Level A creates severe write amplification.
* **Defense Mechanism [Defined] (as an evaluation rule; Hypothesis on cost):** Stores only the node's intrinsic processing assurance level $\text{Assurance}_{\text{state}}(r, t)$ at write time, resolving $\text{Assurance}_{\text{eff}}(r, t)$ dynamically at query/read time across the ancestor set $\text{Anc}(r)$. Read-time traversal cost over deep ancestry, or an $O(1)$ recursive SNARK state commitment, is unresolved (see `ISSUES.en.md` Issue #01); instant/$O(1)$ propagation is therefore not guaranteed.

##### 2.5 Patch-DL-05: Stealth Cumulative Payout
* **Vulnerability Addressed (R&D Dependency Graph Reconstruction):** Publishing itemized pairwise royalty split ratios $W(u \to r^*)$ on a public ledger allows competitors to reverse-engineer confidential R&D supply chains and identify which secret upstream research nodes contributed to specific commercial products.
* **Defense Mechanism:** Executes pairwise split computation inside an epoch-level ZK-Rollup and emits only aggregated, zero-knowledge cumulative payout proofs per recipient address per epoch (Stealth Cumulative Payout), intended to sever pairwise linkability between upstream R&D nodes and downstream commercial products [Hypothesis]. Topology-based de-anonymization bounds are unresolved (`ISSUES.en.md` Issue #02, "Formal Graph Differential Privacy Bounds"), so unlinkability is not established.

---

#### 3. Formal Mathematical Equations (Public Reference Skeleton)

##### 3.1 Content-Addressed Merkle-DAG Node Binding

$$\text{ID}(r) = \mathcal{H}\left( C_{\text{payload}}(r) \;\|\; \text{Sort}\left(\{\text{ID}(p)\}_{p \in \mathcal{P}(r)}\right) \;\|\; \text{Meta}_{\text{schema}}(r) \right)$$

* **Acyclicity Invariant:** $\forall p \in \mathcal{P}(r),\; t_{\text{issue}}(r) > t_{\text{issue}}(p)$.

##### 3.2 Weakest-Link Provenance Invariant (Lazy Evaluation)

$$\text{Assurance}_{\text{eff}}(r, t) = \begin{cases} \text{Assurance}_{\text{state}}(r, t) & \text{if } \mathcal{P}(r) = \emptyset \\ \max\left( \text{Assurance}_{\text{state}}(r, t),\; \max_{u \in \text{Anc}(r)} \text{Assurance}_{\text{state}}(u, t) \right) & \text{if } \mathcal{P}(r) \neq \emptyset \end{cases}$$

##### 3.3 Transitive Synthetic Contamination Rate ($\rho_{\text{syn}}$)

$$\rho_{\text{syn}}(r, t) = \begin{cases} \rho_{\text{self}}(r) & \text{if } \mathcal{P}(r) = \emptyset \\ 1 - \left(1 - \rho_{\text{self}}(r)\right) \cdot \sum_{p \in \mathcal{P}(r)} \alpha_{p \to r} \left(1 - \rho_{\text{syn}}(p, t)\right) & \text{if } \mathcal{P}(r) \neq \emptyset \end{cases}$$
Here $\rho_{\text{self}}(r) \in [0, 1]$ is the intrinsic synthetic-contamination fraction of node $r$'s own payload, assessed independently of its parents. A root node ($\mathcal{P}(r) = \emptyset$) inherits no contamination, so its rate is exactly $\rho_{\text{self}}(r)$; the empty parent sum must not be substituted into the non-root branch (doing so yields $\rho_{\text{syn}} = 1$ for every primary record). **TBD (要判断):** this specification does not yet define how $\rho_{\text{self}}(r)$ is measured or attested — the assessing party, measurement method, and binding to the node commitment remain to be specified, and no default value is implied by this definition.


##### 3.4 Monotonic Asynchronous Assurance-Level Promotion

$$\text{Assurance}_{\text{state}}(r, t) = \min\left( \text{Assurance}_{\text{state}}(r, t^-),\; \text{EvalAssurance}\left(\Pi_{\text{audit}}(r, t)\right) \right)$$

##### 3.5 Multi-Path Royalty Split & Causal Delta Gate [Defined] (as formulas; Hypothesis as anti-Sybil)
Deterministic only given fully specified inputs; $w_i$, $\text{BRS}_i$, objective $\alpha_e$, and $\Delta_{\text{causal}}$ remain undefined/unresolved (`ISSUES.en.md` Issues #03, #04, #08), and pool/share clarification is 要判断. Reference constants are unchanged; reference-vs-normative status and calibration are 要判断 / [Needs empirical validation].

$$
R_{\text{neg}} = R_{\text{total}} \cdot \min\left( \theta_{\text{neg-max}},\; \sum_{i \in \mathcal{V}_{\text{neg}}(r^{\ast})} w_i \cdot \text{BRS}_i \cdot T_{\text{hash}, i} \right), \qquad R_{\text{pos}} = R_{\text{total}} - R_{\text{neg}}
$$

$$
\tilde{W}(u \to r^{\ast}) = \sum_{\pi \in \text{Paths}(u \to r^{\ast})} \left( \prod_{e \in \pi} \alpha_e \right) \cdot (1 - \delta_{\text{dag}})^{|\pi| - 1} \cdot \mathbb{I}\left( \Delta_{\text{causal}}(\pi) > \theta_{\text{causal}} \right)
$$

$$
W(u \to r^{\ast}) = \frac{\tilde{W}(u \to r^{\ast})}{\sum_{v \in \text{Anc}(r^{\ast})} \tilde{W}(v \to r^{\ast}) + \epsilon}
$$

* **Public Reference Baselines:** $\gamma_{\text{depth}} = 0.01$, $\theta_{\text{neg-max}} = 0.80$, $\delta_{\text{dag}} = 0.30$, $\theta_{\text{causal}} = 0.15$, $\epsilon = 10^{-12}$.

##### 3.6 Satori ZKP Shield Constraint Relation ($\mathcal{R}_{\text{Lineage}}$) [Hypothesis] [Not implemented]
See the note in README §5.6: undefined functions, unresolved in-circuit $\Delta_{\text{causal}}$ (`ISSUES.en.md` Issue #08), and prover possession of parent preimages condition any "without revealing upstream secrets" reading.

*(Note: `Commit` instantiates `Poseidon` inside the arithmetic ZKP circuit.)*

$$
\exists \left( X_r,\; \rho_r,\; \{X_p, \rho_p\}_{p \in \mathcal{P}(r)} \right) \quad \text{s.t.} \quad \begin{cases} \text{Commit}(X_r, \rho_r) = C_{\text{payload}}(r) \\ \forall p \in \mathcal{P}(r),\; \text{Commit}(X_p, \rho_p) = C_{\text{payload}}(p) \\ \text{Audit-Score}(X_r) \ge \theta_{\text{audit}} \\ \Delta_{\text{causal}}\left( \{X_p\}_{p \in \mathcal{P}(r)} \to X_r \right) > \theta_{\text{causal}} \\ \text{Assurance}_{\text{eff}}(r) = \max\left( \text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p) \right) \end{cases}
$$

---

#### 4. Two-Layer Specification Boundary (Public vs. Foundry Core)

| Component | Public (MIT License) | Foundry Core (Calibration) |
| :--- | :--- | :--- |
| **Mathematical Skeleton** | Structural variable relations, boundary clamps, and invariants (Equations 3.1–3.6) [Defined] (in part). Some functions in these equations (`Audit-Score`, $\Delta_{\text{causal}}$, `EvalAssurance`, $w_i$, $\text{BRS}_i$) are not yet operationally defined, so the skeleton is not yet complete or implementable end-to-end from the public text alone. | None for the published structural equations. |
| **Attenuation & Caps** | Reference baseline constants (&gamma;<sub>depth</sub> = 0.01, &delta;<sub>dag</sub> = 0.30, &theta;<sub>neg-max</sub> = 0.80). | Sector-calibrated non-linear decay curves (pharma, semiconductors, software). |
| **Causal Delta Gate** | Static baseline threshold (&theta;<sub>causal</sub> = 0.15). | Adversarial embedding margins and anti-spam feature extraction weights. |
| **Privacy & Collusion** | ZKP circuit public I/O constraints (<i>R</i><sub>Lineage</sub>). | Temporal chaffing epoch schedules, dummy-proof distributions, canary trap rates. |
