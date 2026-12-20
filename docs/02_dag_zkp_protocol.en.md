### 02. Recursive Merkle-DAG, Satori ZKP, and Lifecycle Protocol

[*日本語版 (02_dag_zkp_protocol.ja.md)*](./02_dag_zkp_protocol.ja.md)

**Document ID:** DLPS-SPEC-02  
**Status:** RFC Draft v1.0 (Public Specification)  
**License:** MIT License  
**Engineering Note:** AI-Assisted Structural Engineering

This document specifies the state-machine transitions, cryptographic node-binding rules, **Satori ZKP Shield** circuit public interfaces, asynchronous assurance-level promotion protocol, **Cryptographic Shredding** structure [Hypothesis] (as to GDPR adequacy: `ISSUES.en.md` Issue #07), and interoperability bridges with **C2PA** and **W3C Verifiable Credentials (VC)** under the **Data Lineage & Provenance Spec**.

---

#### 1. Recursive Merkle-DAG State Machine

##### 1.1 Node Classification & Graph Primitives
Every artifact anchored in the ledger is represented as an immutable vertex $r \in \mathcal{V}$ within a directed acyclic graph $G = (\mathcal{V}, \mathcal{E})$. Nodes fall into three structural categories:

* **Root Anchor Node ($\mathcal{P}(r) = \emptyset$):** Primary empirical observations, hardware-attested telemetry logs, or foundational prior-art disclosures with no upstream DAG parents.
* **Derivative Node ($\mathcal{P}(r) \neq \emptyset$):** Patent claims (dependent or independent), experimental iterations, negative failure logs, or distilled datasets derived from one or more parent vertices $\{P_1, \dots, P_n\}$.
* **Commercial / Egress Terminal Node ($r^{\ast}$):** Downstream commercial products, licensed patent bundles, or curated AI training feeds triggering royalty attribution or purity verification queries.

##### 1.2 Deterministic Node Digest & Acyclicity Invariant [Defined]
To obtain order-independent cryptographic binding across multi-parent merges by construction, parent digests are lexicographically sorted prior to hashing:

$$\text{ID}(r) = \mathcal{H}\left( C_{\text{payload}}(r) \;\|\; \text{Sort}\left(\{\text{ID}(p)\}_{p \in \mathcal{P}(r)}\right) \;\|\; \text{Meta}_{\text{schema}}(r) \right)$$

* **Hash Function ($\mathcal{H}$):** SHA-256 for external interoperability anchors; Poseidon (over BN254 or BLS12-381 scalar fields) inside Satori ZKP circuits.
* **Strict Causal Ordering [Defined] (as an ingestion rule; Hypothesis as a priority claim):** A candidate node $r$ is rejected at ingestion unless its issuance timestamp $t_{\text{issue}}(r)$ satisfies the inequality below. How $t_{\text{issue}}$ is verified (timestamp authority, ledger operator) and offline/air-gapped reconciliation are not specified here (`ISSUES.en.md` Issue #09), so priority-timestamp claims are conditional on that substrate:

$$\forall p \in \mathcal{P}(r), \qquad t_{\text{issue}}(r) > t_{\text{issue}}(p)$$

##### 1.3 Normalized Incoming Edge Weights (Patch-DL-02)
When registering a derivative node $r$ with parent set $\mathcal{P}(r)$, the submitter declares normalized local dependency weights $\alpha_{p \to r} \in (0, 1]$ purporting to reflect the technical contribution share of each parent [Hypothesis]: objective extraction of $\alpha$ is unresolved (`ISSUES.en.md` Issue #03), and normalization alone does not establish anti-Sybil resistance:

$$\sum_{p \in \mathcal{P}(r)} \alpha_{p \to r} = 1$$

Nodes failing this exact conservation constraint (within floating-point tolerance $\pm 10^{-9}$ in JSON ingestion, or exact fixed-point sum $10^6$ in arithmetic circuits) are rejected prior to ledger commitment.

---

#### 2. Satori ZKP Shield Circuit Specification ($\mathcal{R}_{\text{Lineage}}$)

##### 2.1 Public Inputs vs. Private Witnesses
The **Satori ZKP Shield** is intended to enable an innovator to prove valid causal derivation from secret upstream R&D nodes without disclosing raw payloads ($X_r, X_p$), proprietary parameters, or unpublished claim text to the verifier [Hypothesis] [Not implemented]. Note the witness table below: as defined, the prover must hold parent payloads/blinding factors, and `Audit-Score`/$\Delta_{\text{causal}}$ are not operationally defined (`ISSUES.en.md` Issue #08).

| Parameter Class | Symbol | Description | Visibility |
| :--- | :--- | :--- | :--- |
| **Public Input** | $C_{\text{payload}}(r)$ | Poseidon commitment to the new derivative artifact $X_r$ | On-Chain / Public |
| **Public Input** | $\{C_{\text{payload}}(p)\}_{p \in \mathcal{P}(r)}$ | Frozen commitments of all referenced parent nodes | On-Chain / Public |
| **Public Input** | $\text{Assurance}_{\text{eff}}(r)$ | Claimed effective Assurance Level (A strongest, C weakest; encoded $\{1, 2, 3\}$) | On-Chain / Public |
| **Public Input** | $\theta_{\text{audit}}, \theta_{\text{causal}}$ | Public baseline thresholds for audit integrity and causal delta | On-Chain / Public |
| **Public Input** | `parameter_commitment` | Salted commitment to the non-public calibration parameter set (batch 4 (A) binding envelope) | On-Chain / Public |
| **Public Input** | `circuit_hash`, `verification_key_hash` | Hashes binding the proof to the exact circuit and verification key | On-Chain / Public |
| **Private Witness** | $X_r, \rho_r$ | Raw derivative payload and cryptographic blinding factor | Secret (Prover Only) |
| **Private Witness** | $\{X_p, \rho_p\}_{p \in \mathcal{P}(r)}$ | Raw parent payloads and blinding factors | Secret (Prover Only) |

##### 2.2 Arithmetic Circuit Constraints
The non-interactive zero-knowledge proof $\Pi_{\text{zkp}}(r)$ attests that the prover possesses witnesses satisfying all five constraints simultaneously:

1. **Derivative Commitment Preimage:** $\text{Poseidon}(X_r, \rho_r) = C_{\text{payload}}(r)$.
2. **Parent Commitment Preimages:** $\forall p \in \mathcal{P}(r),\; \text{Poseidon}(X_p, \rho_p) = C_{\text{payload}}(p)$.
3. **Intrinsic Audit Gate:** $\text{Audit-Score}(X_r) \ge \theta_{\text{audit}}$ (verifying structural formatting, noise distribution compliance, or hardware signature attestation inside the circuit).
4. **Non-Trivial Causal Delta ($\Delta_{\text{causal}}$) [Hypothesis] [Not implemented]:** $\Delta_{\text{causal}}(\{X_p\}_{p \in \mathcal{P}(r)} \to X_r) > \theta_{\text{causal}}$, intended to prevent zero-effort copy-paste wrapper nodes from claiming attribution. The metric, its units, and lightweight in-circuit evaluation are unresolved (`ISSUES.en.md` Issue #08); the threshold value is unchanged and its calibration is 要判断 / [Needs empirical validation].
5. **Weakest-Link Assurance-Level Enforcement:** $\text{Assurance}_{\text{eff}}(r) = \max\left(\text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p)\right)$.

*(Note: Temporal chaffing epoch window schedules and dummy-proof probability distributions used to obscure submission timing reside in `[Foundry Core / Proprietary Calibration]`.)*

##### 2.3 Calibration Binding & Public Constants (batch 4 (A)) [Defined format] [Not implemented registry]

Non-public calibration (temporal chaffing schedules, dummy-proof distributions, and any non-public factor parameters) remains non-public by design. Every lineage proof MUST therefore carry a `calibration_binding` envelope (canonical policy in the profile repository: `parameter_set_id`, salted `parameter_commitment`, `circuit_id`/`circuit_hash`, `verification_key_hash`, `proof_system`, `schema_version`, `issuer_key_id`, validity window, `revocation_ref`), and `parameter_commitment`/`circuit_hash`/`verification_key_hash` MUST be public inputs (Section 2.1) so the proof is bound to the parameter set rather than merely accompanied by it. Bare hashes of low-entropy parameter values are prohibited; commitments MUST be salted or Merkle roots over individually salted leaves.

- **Public constants.** The published constants ($\gamma = 0.01$, $\delta = 0.30$, $\theta_{\text{causal}} = 0.15$, $\theta_{\text{neg-max}} = 0.80$) are **reference values, uncalibrated**, unless a section explicitly marks one normative. Their values are unchanged by this classification; a normative use MUST state so at the point of use and carry the binding envelope for the set that fixes it.
- **Edge weights.** Each `alpha_weight` MUST be included in the signed node digest input (see docs/03), so post-hoc reweighting changes `node_id` and is detectable. Mass conservation ($\sum \alpha = 1$) is a public invariant and a proof target: [Publicly reproducible] as arithmetic, while the objectivity of any particular $\alpha$ assignment remains [Unverified].
- **Grading.** Binding identity/consistency/validity/attribution: [Bound but non-public]. `Audit-Score`/$\Delta_{\text{causal}}$ adequacy: [Unverified] (Issue #08). Proofs without an envelope: calibration identity [Unverified].

---

#### 3. Asynchronous Assurance-Level Promotion (Assurance Level C $\to$ Assurance Level A)

Early-stage laboratory notes, raw telemetry streams, and provisional patent drafts are frequently anchored immediately as **Assurance Level C (Timestamped Ingress)** with the intent of establishing priority timestamps before formal peer review or hardware audit completes [Hypothesis]. Priority effect depends on the unspecified timestamp/ledger substrate and offline reconciliation (`ISSUES.en.md` Issue #09).

##### 3.1 Immutable Identifier & Monotonic Promotion Rule
To prevent breaking downstream parent-hash references when an upstream draft matures, a node's digest $\text{ID}(r)$ is **never modified** upon promotion. Instead, the ledger maintains a mutable assurance state variable $\text{Assurance}_{\text{state}}(r, t)$ — Assurance Level A (strongest), B, or C (weakest), encoded numerically as $\{1, 2, 3\}$ ($1$ = A, $2$ = B, $3$ = C) in the formula below, so $\min$ selects the strongest level attained — governed by monotonic upward transition:

$$\text{Assurance}_{\text{state}}(r, t) = \min\left( \text{Assurance}_{\text{state}}(r, t^-),\; \text{EvalAssurance}\left(\Pi_{\text{audit}}(r, t)\right) \right)$$

* **Upward-Only State Machine:** $\text{Assurance}_{\text{state}}(r, t)$ can only decrease numerically ($3 \to 2 \to 1$, i.e. Assurance Level C $\to$ B $\to$ A, representing higher assurance).
* **Downward Contamination Isolation:** Adverse events (falsification, retraction, canary-trap failure) never mutate $\text{Assurance}_{\text{state}}$; instead, they trigger the revocation state $\text{Rev}(r, t) \in \{1: \text{Quarantine}, 2: \text{HardRevoked}\}$, collapsing transitive purity $T_{\text{lineage}}$ to $0$ across all descendants.
* **Lazy Resolution (Patch-DL-04) [Defined] (as an evaluation rule; Hypothesis on cost):** Descendant nodes dynamically inherit the promoted rank at query time via $\text{Assurance}_{\text{eff}}(r, t)$ without requiring re-signing of intermediate DAG edges. Query-time cost over deep ancestry / $O(1)$ folding is unresolved (`ISSUES.en.md` Issue #01).

---

#### 4. Erasure Requests & Cryptographic Shredding (Patch-DL-03) [Hypothesis] (as to legal adequacy)

To reconcile immutable cryptographic provenance with statutory right-to-erasure requests (e.g., GDPR Article 17) and corporate trade-secret purges, the protocol specifies strict separation between on-chain commitments and off-chain encrypted storage. Whether residual commitments and graph metadata satisfy erasure/anonymization requirements is unverified (`ISSUES.en.md` Issue #07, "Cross-Jurisdictional GDPR Anonymization Adequacy Post-Cryptographic Shredding"); this section defines a shredding-compatible structure, not established legal compliance.

##### 4.1 Four-Step Erasure Execution Protocol
1. **Off-Chain Encrypted Storage:** Raw payload $X_r$ is encrypted with a per-record symmetric key $K_r$ ($\text{Cipher}_r = \text{AES-256-GCM}_{K_r}(X_r)$) and stored in content-addressable off-chain storage referenced by `offchain_uri`.
2. **On-Chain Commitment Freezing:** At node creation, only the salted commitment $C_{\text{payload}}(r) = \text{Commit}(X_r, \rho_r)$, node digest $\text{ID}(r)$, and initial ZKP proof $\Pi_{\text{init}}(r)$ are recorded on the ledger.
3. **Key Destruction (Shredding):** Upon a verified erasure mandate, the custodian cryptographically wipes $K_r$ and blinding factor $\rho_r$ from hardware security modules (HSMs) and deletes $\text{Cipher}_r$ from storage nodes.
4. **Post-Erasure Graph Continuity [Defined] (for hash structure; Hypothesis overall):** Because $C_{\text{payload}}(r)$ and $\text{ID}(r)$ remain intact on-chain, descendant Merkle paths continue to validate as hash structures, and previously verified ZKP proofs remain checkable as proofs, while $X_r$ is intended to become computationally unrecoverable — conditional on complete destruction of all key/ciphertext copies and on the unresolved ZKP relation (`ISSUES.en.md` Issue #08). Legal erasure adequacy remains unverified (Issue #07).

---

#### 5. Interoperability Bridges (C2PA & W3C Verifiable Credentials)

**DLPS-SPEC-01** operates as a cryptographic causal-lineage layer complementing existing content authenticity and decentralized identity standards:

##### 5.1 C2PA Custom Assertion Binding (`dlps.lineage.v1`)
When exporting artifacts into **Coalition for Content Provenance and Authenticity (C2PA)** manifests, the node digest and purity state are embedded as a custom assertion:

```json
{
  "label": "dlps.lineage.v1",
  "data": {
    "spec_version": "DLPS-SPEC-01-v1.0",
    "node_id": "sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
    "effective_tier": 1,
    "transitive_purity": 0.9852,
    "revocation_status": "VALID",
    "zkp_shield_active": true,
    "purity_query_endpoint": "https://api.example.org/v1/lineage/9f86d081.../purity"
  }
}
```

##### 5.2 W3C Verifiable Credential (VC) Embedding
For academic authorship, patent inventorship, and institutional audit attestations, `LineageNode` proofs map directly into a **W3C Verifiable Credential** `credentialSubject` block, allowing external verifiers to check `revocationStatus` against CRL/OCSP bridges [Not implemented] (sub-second bidirectional bridging unresolved: see `ISSUES.en.md` Issue #06).
