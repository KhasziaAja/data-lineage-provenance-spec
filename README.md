### Data Lineage & Provenance Spec (DLPS-SPEC-01)

**Cryptographic Causal Lineage, Privacy-Preserving Provenance, and Royalty Attribution Specification for R&D, Intellectual Property, and Scientific Artifacts** [Hypothesis]

*(Deterministic allocation given fully specified inputs is [Defined] as a formula; whether the inputs — notably edge weights $\alpha$ — can be obtained objectively and resist Sybil/gaming is [Hypothesis], see `ISSUES.en.md` Issue #03.)*

*Language / 言語:* ***English*** *|* *[日本語 (README.ja.md)](./README.ja.md)*

*Engineering Note: Structural formulations, threat-model countermeasures, and mathematical boundary definitions in this specification were compiled with AI-assisted structural engineering.*

> **Maturity tags:** [Defined] = defined in this specification (a definition, not an empirical or legal guarantee); [Hypothesis] = design hypothesis whose mechanism or security property is not yet established; [Not implemented] = no implementation or complete protocol is specified yet; [Needs empirical validation] = requires measurement, calibration, or legal/operational validation. Tags qualify confidence only and do not change the intended meaning of a claim. Where a tag cites `ISSUES.en.md`, read the claim as conditional until that issue is resolved.

> **Core hypothesis [Hypothesis]:** If causal derivation can be proven without revealing content, and attribution shares are bound by a conservation law, value can be returned to upstream contributions (including failure logs) while keeping secrets intact.
>
> **Falsified if:** there is no objective way to determine derivation weights (α) and the allocation can be manipulated cheaply (e.g., Sybil attacks).


---

#### 1. Core Philosophy & Problem Statement

Modern research and development (R&D), patent prosecution, and scientific publishing suffer from three structural failures:

1. **Lineage Erasure & Attribution Collapse:** Valuable upstream artifacts—negative experimental logs, rejected patent drafts, and foundational preprints—are routinely stripped of causal attribution when downstream products or derivative claims are commercialized.
2. **The Transparency–Secrecy Dilemma:** Proving prior art or technical derivation traditionally requires disclosing raw trade secrets, experimental parameters, or unpublished manuscripts, exposing innovators to misappropriation before legal protection matures.
3. **Provenance Laundering & Contamination:** Without cryptographic binding to upstream quality states, low-integrity or synthetic artifacts can be repackaged into derivative graphs, while upstream retractions or data falsifications fail to propagate downstream.

**Data Lineage & Provenance Spec (DLPS-SPEC-01)** defines an append-only, content-addressed **Recursive Merkle-DAG** protocol coupled with **Satori ZKP Shield** proofs and **Normalized Edge-Mass Conservation** mathematics. It is designed to let innovators cryptographically anchor causal derivation without revealing underlying payloads to a verifier [Hypothesis] (the circuit relation as defined requires the prover to hold parent preimages, and in-circuit causal-delta evaluation is unresolved: `ISSUES.en.md` Issue #08), enforce weakest-link purity invariants [Defined] (as rules), and compute royalty splits across multi-hop dependency graphs [Defined] (as formulas given specified inputs; Hypothesis as an anti-Sybil, privacy-preserving system).

---

#### 2. System Architecture Overview

```text
[Upstream Sources: R&D Logs / Patent Claims / Academic Preprints / Provenance Oracles]
       │  (Signed Origin Receipts & Parent Hash References {P_1, ..., P_n})
       ▼
┌───────────────────────────────────────────────────────────────────────────────────┐
│                 DATA LINEAGE & PROVENANCE LEDGER (DLPS-SPEC-01)                   │
│                                                                                   │
│  1. Merkle-DAG Binding & Weakest-Link Gate (Patch-DL-01 & Lazy Assurance-Level Evaluation)   │
│     ├─ Content-Addressed Node ID: H(C_payload || Sort(Parent_IDs) || Meta)        │
│     └─ Caps Effective Rank: Assurance_eff(r,t) = max(Assurance_proc(r), max Assurance_state(u,t))│
│                                                                                   │
│  2. Satori ZKP Shield & Commitment Freezing (Patch-DL-03)                         │
│     ├─ Aims to prove derivation without revealing X_r [Hypothesis] (#08)        │
│     └─ Shredding-compatible structure; GDPR adequacy open (#07)                │
│                                                                                   │
│  3. Transitive Purity & Retroactive Contamination Propagation                     │
│     └─ Propagates Quarantine / HardRevoked flags & logarithmic purity decay       │
│                                                                                   │
│  4. DAG Royalty Split & Stealth Epoch Settlement (Patch-DL-02 & Patch-DL-05)      │
│     ├─ Normalized edge-mass conservation (Σ α_{x->y} = 1) + Causal Delta Gate     │
│     └─ ZK-Rollup aggregation; graph-reconstruction resistance open (#02)         │
└─────────────────────────────────────────┬─────────────────────────────────────────┘
                                          │
          ┌───────────────────────────────┼───────────────────────────────┐
          ▼                               ▼                               ▼
[Downstream AI & Data Pipelines]  [IP & Royalty Clearinghouses]   [External Standards Bridge]
 (Purity Query & Feed Linkage)     (Stealth Cumulative Payouts)    (C2PA / W3C VC Assertions)
```

---

#### 3. Scope, Non-Goals & System Boundaries

##### 3.1 In-Scope (What This Specification Does)

* **Causal & Derivative Lineage [Defined] (as a data structure; Hypothesis as a deployed ledger):** Anchors R&D logs, patent claims, and scientific artifacts as content-addressed nodes in an append-only Recursive Merkle-DAG bound to parent hash sets $\{P_1, \dots, P_n\}$. The ledger operator/validator set, timestamp source, and priority effect of anchoring are not specified here (offline causal ordering: `ISSUES.en.md` Issue #09), so "immutable" and any priority claim are conditional on that unspecified substrate.
* **Zero-Knowledge Provenance Proofs [Hypothesis] [Not implemented]:** Intended to prove valid causal derivation and audit gate compliance via Satori ZKP Shield circuits without disclosing raw payloads or unpublished trade secrets to the verifier. As defined, the relation requires the prover to possess parent payloads/blinding factors, `Audit-Score` and $\Delta_{\text{causal}}$ are not yet operationally defined, and lightweight in-circuit $\Delta_{\text{causal}}$ verification is unresolved (`ISSUES.en.md` Issue #08, "Lightweight In-Circuit Semantic Causal Delta Verification").
* **Weakest-Link & Retroactive Purity Enforcement [Defined] (as rules; Hypothesis as a system property):** Caps downstream effective assurance levels by the weakest ancestor and defines quarantine/revocation propagation across all descendants, conditional on complete ancestor sets and on who is authorized to revoke (challenger staking/dispute resolution unresolved: `ISSUES.en.md` Issue #05). Query-time resolution over deep ancestry without an $O(1)$ folding circuit is also unresolved (Issue #01).
* **Asynchronous Assurance-Level Promotion [Defined] (as a state rule; Hypothesis):** Allows early-stage drafts (Assurance Level C) to advance to higher assurance ranks (Assurance Level B / Assurance Level A) upon subsequent peer review or physical audit without altering their original DAG node identifiers. `EvalAssurance` (how an audit proof maps to an assurance level) is not yet defined, and no demotion/expiry path is specified, so promotion soundness is conditional.
* **DAG Royalty Attribution [Defined] (as formulas given specified inputs; Hypothesis as anti-Sybil):** Computes normalized contribution weights across multi-path DAGs to allocate downstream licensing fees to both positive IP (patents/papers) and negative IP (validated failure logs). Mass conservation bounds total normalized weight [Defined], but it does not by itself establish anti-Sybil resistance: edge weights $\alpha$ are submitter-declared and objective extraction is unresolved (`ISSUES.en.md` Issue #03, "Patent Claim-Tree Dependency & Causal Weight Extractor"), so dummy/self-owned intermediates capturing share are not excluded by normalization alone. The negative/positive cap equilibrium is [Needs empirical validation] (Issue #04).
* **Cryptographic Shredding Compatibility [Hypothesis]:** Provides a shredding-compatible structure intended to support GDPR right-to-erasure and trade-secret purge requests via off-chain key destruction without breaking on-chain Merkle-DAG hash integrity. Whether residual commitments/graph metadata satisfy statutory erasure or EDPB anonymization criteria is unverified (`ISSUES.en.md` Issue #07, "Cross-Jurisdictional GDPR Anonymization Adequacy Post-Cryptographic Shredding"); read this as structural compatibility, not established legal compliance.

##### 3.2 Out-of-Scope / Non-Goals (Structural Limitations)

* **No Legal Patent Grant or Judicial Substitution:** Provides cryptographic proof of prior art and technical derivation, not statutory patentability examination or judicial infringement rulings.
* **No Capture of Unregistered Off-Chain Agreements:** Cannot enforce or track bilateral contracts executed privately without cryptographic handover commitments on the DAG.
* **No Automated Reconstruction of Unrecorded Tacit Knowledge:** Tracks recorded artifacts and claim dependencies; cannot infer undocumented human heuristics.
* **No Fiat Bank Clawback Execution:** Issues attribution proofs and settlement receipts [Defined] (as formats); does not execute statutory garnishment across traditional banking rails (e.g., SWIFT). Fiat settlement and bankruptcy lien priority bridging are unresolved (`ISSUES.en.md` Issue #10).
* **No Raw Binary Hosting:** Stores cryptographic digests, ZKP proofs, and content-addressable URIs—not multi-petabyte raw experimental datasets or full patent PDFs.

##### 3.3 Four System Boundaries

| Boundary | Protocol Responsibility (Inside) | External Responsibility (Outside) | Interface Standard |
| :--- | :--- | :--- | :--- |
| **1. Upstream Ingestion Boundary** | Receipt verification, Merkle-DAG node binding, parent chain validation, asynchronous assurance-level promotion. | Physical sensor anti-tampering, raw data cleansing audits, patent XML/LaTeX syntactic parsing. | Signed Provenance Receipt & Ingestion Schema |
| **2. IP & Settlement Boundary** | Multi-path DAG traversal, normalized weight calculation, stealth epoch payout proof generation. | Fiat/smart-contract fund transfer, tax withholding, bankruptcy lien priority adjudication. | `RoyaltySplitReceipt` (JSON / Protobuf) |
| **3. Open Spec vs. Core Boundary** | **Public:** DAG schemas, weakest-link invariants, ZKP circuit I/O, C2PA/W3C VC bindings. | **Foundry Core (Closed):** Temporal chaffing distributions, canary trap rates, domain-specific decay curves. | Lineage Query & ZKP Verifier Interface |
| **4. Downstream & Standards Boundary** | Transitive purity computation, retroactive contamination flags, external CRL/OCSP state translation. | Downstream ML training weight application, external C2PA/W3C certificate authority key management. | `GET /v1/lineage/{id}/purity` & C2PA/VC Bridge |

---

#### 4. Red-Teaming Countermeasures (Patches DL-01 to DL-05)

Adversarial modeling against mathematical collapse, economic gaming, and metadata reconstruction produced five structural countermeasures integrated into the core protocol:

* **Patch-DL-01 — Logarithmic Purity Floor Clamp:** Replaces naive multiplicative purity decay (which collapses legitimate 100-generation lineages toward zero) with a bottleneck-minimum clamp modulated by a gentle logarithmic depth factor.
* **Patch-DL-02 — Normalized Edge-Mass Conservation [Defined]:** Enforces $\sum_{x \in \mathcal{P}(y)} \alpha_{x \to y} = 1$ at every node to align attribution flow with an absorbing Markov chain, so that path proliferation alone cannot inflate total normalized mass. This bounds mass; it does not by itself prevent share capture via dummy or self-owned intermediate nodes when $\alpha$ is self-declared [Hypothesis] (`ISSUES.en.md` Issue #03).
* **Patch-DL-03 — Commitment-Immutable Proof Freezing [Hypothesis]:** Freezes cryptographic payload commitments $C_{\text{payload}}(p)$ and initial ZKP proofs on-chain at registration, designed so descendant verification against frozen commitments can continue after off-chain decryption keys are destroyed. Legal adequacy of the residual commitment under GDPR is unverified (`ISSUES.en.md` Issue #07), and the ZKP relation itself is [Not implemented] in full (Issue #08).
* **Patch-DL-04 — Lazy Assurance-Level Evaluation [Defined] (as an evaluation rule; Hypothesis on cost/latency):** Resolves effective assurance ranks $\text{Assurance}_{\text{eff}}(r, t)$ dynamically at query time rather than rewriting descendant trees on every upstream assurance-level promotion, avoiding write amplification at promotion time. It does not guarantee instant or $O(1)$ propagation: read-time ancestor traversal cost and a recursive SNARK state-folding circuit are unresolved (`ISSUES.en.md` Issue #01, "$O(1)$ Recursive SNARK State-Folding for Lazy Assurance-Level Evaluation").
* **Patch-DL-05 — Stealth Cumulative Payout [Hypothesis] [Not implemented]:** Aggregates royalty splits inside an epoch-level ZK-Rollup and emits only cumulative zero-knowledge settlement proofs per recipient, intended to prevent competitors from reconstructing confidential R&D dependency graphs from public payout ratios. Formal graph-differential-privacy bounds against topology de-anonymization are unresolved (`ISSUES.en.md` Issue #02), so reconstruction resistance is not established.

---

#### 5. Core Mathematical Skeleton (Public Structure)

*(Note: Structural equations and reference baseline constants are published below. Domain-specific calibration curves and adversarial mixing distributions reside in Foundry Core Calibration.)*

##### 5.1 Content-Addressed Merkle-DAG Node Binding

For a directed acyclic graph $G = (\mathcal{V}, \mathcal{E})$ and parent set $\mathcal{P}(r) = \{p \in \mathcal{V} \mid (p, r) \in \mathcal{E}\}$:

$$
\text{ID}(r) = \mathcal{H}\left( C_{\text{payload}}(r) \;\|\; \text{Sort}\left(\{\text{ID}(p)\}_{p \in \mathcal{P}(r)}\right) \;\|\; \text{Meta}_{\text{schema}}(r) \right)
$$

Subject to the strict causal acyclicity invariant: $\forall p \in \mathcal{P}(r),\; t_{\text{issue}}(r) > t_{\text{issue}}(p)$.

##### 5.2 Weakest-Link Provenance Invariant & Lazy Assurance-Level Resolution (Patch-DL-04)

Assurance Levels are A (strongest), B, and C (weakest), encoded numerically as $\{1, 2, 3\}$ ($1$ = A, $2$ = B, $3$ = C) in the formula below, so $\max$ selects the weakest (lowest) level: the overall effective level is pulled down to the weakest link. Effective assurance level at query time $t$:

$$
\text{Assurance}_{\text{eff}}(r, t) = \begin{cases} \text{Assurance}_{\text{state}}(r, t) & \text{if } \mathcal{P}(r) = \emptyset \\ \max\left( \text{Assurance}_{\text{state}}(r, t),\; \max_{u \in \text{Anc}(r)} \text{Assurance}_{\text{state}}(u, t) \right) & \text{if } \mathcal{P}(r) \neq \emptyset \end{cases}
$$

##### 5.3 Transitive Purity & Contamination Propagation (Patch-DL-01)

With node revocation state $\text{Rev}(u, t) \in \{0: \text{Valid}, 1: \text{Quarantine}, 2: \text{HardRevoked}\}$, lineage depth $d(r)$, and baseline depth decay constant $\gamma_{\text{depth}} = 0.01$:

$$
T_{\text{lineage}}(r, t) = \mathbb{I}\left( \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}(u, t) = 0 \right) \cdot \min_{u \in \text{Anc}(r) \cup \{r\}} T_{\text{hash}}(u) \cdot \frac{1}{1 + \gamma_{\text{depth}} \ln(1 + d(r))}
$$

$$
\rho_{\text{syn}}(r, t) = \begin{cases} \rho_{\text{self}}(r) & \text{if } \mathcal{P}(r) = \emptyset \\ 1 - \left(1 - \rho_{\text{self}}(r)\right) \cdot \sum_{p \in \mathcal{P}(r)} \alpha_{p \to r} \left(1 - \rho_{\text{syn}}(p, t)\right) & \text{if } \mathcal{P}(r) \neq \emptyset \end{cases}
$$
Here $\rho_{\text{self}}(r) \in [0, 1]$ is the intrinsic synthetic-contamination fraction of node $r$'s own payload, assessed independently of its parents. A root node ($\mathcal{P}(r) = \emptyset$) inherits no contamination, so its rate is exactly $\rho_{\text{self}}(r)$; the empty parent sum must not be substituted into the non-root branch (doing so yields $\rho_{\text{syn}} = 1$ for every primary record). **TBD (要判断):** this specification does not yet define how $\rho_{\text{self}}(r)$ is measured or attested — the assessing party, measurement method, and binding to the node commitment remain to be specified, and no default value is implied by this definition.


##### 5.4 Asynchronous Assurance-Level Promotion State Transition

Monotonic upward promotion ($3 \to 2 \to 1$, i.e. Assurance Level C $\to$ B $\to$ A) via post-registration audit proof $\Pi_{\text{audit}}(r, t)$ without mutating $\text{ID}(r)$:

$$
\text{Assurance}_{\text{state}}(r, t) = \min\left( \text{Assurance}_{\text{state}}(r, t^-),\; \text{EvalAssurance}\left(\Pi_{\text{audit}}(r, t)\right) \right)
$$

##### 5.5 DAG Royalty Split & Attribution (Patch-DL-02) [Defined] (as formulas; Hypothesis as anti-Sybil)
The formulas below are deterministic only given fully specified inputs. Several inputs are not yet defined in this specification — notably $w_i$, $\text{BRS}_i$, the objective determination of $\alpha_e$, and $\Delta_{\text{causal}}$ (see `ISSUES.en.md` Issues #03, #04, #08) — and which pool $W(u \to r^*)$ distributes and the terminal node's own share require clarification (要判断). Until then, read "deterministic allocation" as conditional, not implementable end-to-end from the public text alone. Reference constants below are unchanged; whether they are reference or normative values, and their calibration, is 要判断 / [Needs empirical validation].

Total commercial royalty pool $R_{\text{total}}$ splits into Negative IP ($R_{\text{neg}}$) and Positive IP ($R_{\text{pos}}$) subject to reference cap $\theta_{\text{neg-max}} = 0.80$:

$$
R_{\text{neg}} = R_{\text{total}} \cdot \min\left( \theta_{\text{neg-max}},\; \sum_{i \in \mathcal{V}_{\text{neg}}(r^{\ast})} w_i \cdot \text{BRS}_i \cdot T_{\text{hash}, i} \right), \qquad R_{\text{pos}} = R_{\text{total}} - R_{\text{neg}}
$$

Normalized multi-path attribution weight $W(u \to r^{\ast})$ for ancestor $u \in \text{Anc}(r^{\ast})$ with baseline hop decay $\delta_{\text{dag}} = 0.30$, causal delta threshold $\theta_{\text{causal}} = 0.15$, and $\epsilon = 10^{-12}$:

$$
\tilde{W}(u \to r^{\ast}) = \sum_{\pi \in \text{Paths}(u \to r^{\ast})} \left( \prod_{e \in \pi} \alpha_e \right) \cdot (1 - \delta_{\text{dag}})^{|\pi| - 1} \cdot \mathbb{I}\left( \Delta_{\text{causal}}(\pi) > \theta_{\text{causal}} \right)
$$

$$
W(u \to r^{\ast}) = \frac{\tilde{W}(u \to r^{\ast})}{\sum_{v \in \text{Anc}(r^{\ast})} \tilde{W}(v \to r^{\ast}) + \epsilon}
$$

##### 5.6 Satori ZKP Shield Constraint Relation ($\mathcal{R}_{\text{Lineage}}$) [Hypothesis] [Not implemented]
`Audit-Score`, $\Delta_{\text{causal}}$, and `EvalAssurance`-adjacent assurance-level inputs in this relation are not yet operationally defined, in-circuit $\Delta_{\text{causal}}$ evaluation is unresolved (`ISSUES.en.md` Issue #08), and the relation as written requires the prover to hold parent payloads $\{X_p, \rho_p\}$ — so "proving derivation without seeing upstream secrets" is not established by this relation alone.

*(Note: `Commit` instantiates `Poseidon` inside the arithmetic ZKP circuit.)*

$$
\exists \left( X_r,\; \rho_r,\; \{X_p, \rho_p\}_{p \in \mathcal{P}(r)} \right) \quad \text{s.t.} \quad \begin{cases} \text{Commit}(X_r, \rho_r) = C_{\text{payload}}(r) \\ \forall p \in \mathcal{P}(r),\; \text{Commit}(X_p, \rho_p) = C_{\text{payload}}(p) \\ \text{Audit-Score}(X_r) \ge \theta_{\text{audit}} \\ \Delta_{\text{causal}}\left( \{X_p\}_{p \in \mathcal{P}(r)} \to X_r \right) > \theta_{\text{causal}} \\ \text{Assurance}_{\text{eff}}(r) = \max\left( \text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p) \right) \end{cases}
$$

---

#### 6. Repository Structure (Public / Foundry Core Architecture)

* **Public — Public Protocol Specification (This Repository / MIT License):**
  * [README.md](./README.md) / [README.ja.md](./README.ja.md): Protocol overview, architecture diagram, scope boundaries, red-teaming patches, and core mathematical skeleton.
  * [docs/01_architecture.en.md](./docs/01_architecture.en.md) / [docs/01_architecture.ja.md](./docs/01_architecture.ja.md): Detailed system boundaries, threat model, mathematical derivations for Patches DL-01 to DL-05, and Public/Foundry Core separation matrix.
  * [docs/02_dag_zkp_protocol.en.md](./docs/02_dag_zkp_protocol.en.md) / [docs/02_dag_zkp_protocol.ja.md](./docs/02_dag_zkp_protocol.ja.md): Recursive Merkle-DAG state machine, Satori ZKP circuit I/O, asynchronous assurance-level promotion rules, cryptographic shredding (GDPR), and C2PA/W3C VC bridge specifications.
  * [docs/03_schema_royalty.en.md](./docs/03_schema_royalty.en.md) / [docs/03_schema_royalty.ja.md](./docs/03_schema_royalty.ja.md): Standard JSON Schemas (`LineageNode`, `RoyaltySplitReceipt`), REST/gRPC Lineage Query & ZKP Verifier endpoints, and Stealth Cumulative Payout settlement protocols.
  * [ISSUES.en.md](./ISSUES.en.md) / [ISSUES.ja.md](./ISSUES.ja.md): Open cryptographic, graph-theoretic, IP law, and distributed-systems research issues (Issue #01 – Issue #10).
  * [SECURITY.en.md](./SECURITY.en.md) / [SECURITY.ja.md](./SECURITY.ja.md): Vulnerability disclosure policy, Public/Foundry Core boundary enforcement, and institutional calibration access.
  * [LICENSE](./LICENSE): Standard MIT License text.
* **Foundry Core — Calibration (Restricted / Proprietary):**
  * Domain-specific DAG attenuation curves, temporal chaffing epoch schedules and dummy-proof probability distributions, canary trap sampling rates, and root anchor signing infrastructure.

---

#### 7. Contributing & Open Research

Pull requests and formal verification critiques targeting recursive SNARK state-folding (Issue #01), graph differential privacy bounds (Issue #02), patent claim dependency parsing (Issue #03), and cross-standard CRL/OCSP revocation bridges (Issue #06) are welcomed. Please consult [ISSUES.en.md](./ISSUES.en.md) and [SECURITY.en.md](./SECURITY.en.md) prior to submission.
