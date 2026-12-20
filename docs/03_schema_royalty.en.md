### 03. Standardized Schemas, Query APIs, and Stealth Royalty Settlement

[*日本語版 (03_schema_royalty.ja.md)*](./03_schema_royalty.ja.md)

**Document ID:** DLPS-SPEC-03  
**Status:** RFC Draft v1.0 (Public Specification)  
**License:** MIT License  
**Engineering Note:** AI-Assisted Structural Engineering

This document defines the machine-readable JSON Schemas (`LineageNode` and `RoyaltySplitReceipt`), the REST/gRPC **Lineage Query & ZKP Verifier API** endpoints, and the **Stealth Cumulative Payout (`Patch-DL-05`)** epoch settlement interface under the **Data Lineage & Provenance Spec**.

---

#### 1. `LineageNode` JSON Schema (v1.0)

Every artifact anchored in the Recursive Merkle-DAG—spanning patent claims, R&D experimental logs, negative failure records, and academic preprints—is serialized into a canonical `LineageNode` payload.

##### 1.1 Schema Definition

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://dlps-spec.org/schemas/lineage-node-v1.0.json",
  "title": "DLPS LineageNode Record",
  "type": "object",
  "required": [
    "schema_version",
    "node_id",
    "artifact_domain",
    "issued_at",
    "assurance_state",
    "revocation_state",
    "payload_commitment",
    "parent_edges",
    "zkp_attestation"
  ],
  "properties": {
    "schema_version": {
      "type": "string",
      "const": "1.0.0"
    },
    "node_id": {
      "type": "string",
      "pattern": "^sha256:[a-f0-9]{64}$",
      "description": "Content-addressed Merkle-DAG digest H(C_payload || Sort(Parent_IDs with alpha_weight) || Meta). Each alpha_weight is inside the signed digest input (batch 4 (A)), so post-hoc reweighting changes node_id."
    },
    "artifact_domain": {
      "type": "string",
      "enum": [
        "PATENT_CLAIM_INDEPENDENT",
        "PATENT_CLAIM_DEPENDENT",
        "RND_EXPERIMENTAL_LOG",
        "NEGATIVE_IP_FAILURE_LOG",
        "ACADEMIC_PREPRINT",
        "COMMERCIAL_PRODUCT_TERMINAL"
      ]
    },
    "issued_at": {
      "type": "string",
      "format": "date-time"
    },
    "assurance_state": {
      "type": "object",
      "required": ["intrinsic_tier", "effective_tier", "ancestor_depth"],
      "properties": {
        "intrinsic_tier": { "type": "integer", "enum": [1, 2, 3] },
        "effective_tier": { "type": "integer", "enum": [1, 2, 3] },
        "ancestor_depth": { "type": "integer", "minimum": 0 }
      }
    },
    "revocation_state": {
      "type": "object",
      "required": ["rev_code", "status_label", "monotonic_nonce"],
      "properties": {
        "rev_code": { "type": "integer", "enum": [0, 1, 2] },
        "status_label": { "type": "string", "enum": ["VALID", "QUARANTINE", "HARD_REVOKED"] },
        "monotonic_nonce": { "type": "integer", "minimum": 0 }
      }
    },
    "payload_commitment": {
      "type": "object",
      "required": ["commitment_hex", "offchain_uri", "shredding_compatible"],
      "properties": {
        "commitment_hex": { "type": "string", "pattern": "^0x[a-f0-9]{64}$" },
        "offchain_uri": { "type": "string", "format": "uri" },
        "shredding_compatible": { "type": "boolean", "description": "Self-declared structural-compatibility claim by the issuer; not a legal-compliance determination. GDPR/statutory-erasure adequacy of residual commitments and graph metadata is unverified (ISSUES.en.md Issue #07)." }
      }
    },
    "parent_edges": {
      "type": "array",
      "minItems": 0,
      "description": "Empty array [] for root anchor nodes. Must satisfy sum(alpha_weight) == 1.0 when non-empty (Patch-DL-02).",
      "items": {
        "type": "object",
        "required": ["parent_node_id", "dependency_type", "alpha_weight"],
        "properties": {
          "parent_node_id": { "type": "string", "pattern": "^sha256:[a-f0-9]{64}$" },
          "dependency_type": {
            "type": "string",
            "enum": ["PRIOR_ART_REF", "CLAIM_DEPENDENCY", "EXPERIMENTAL_DERIVATION", "BOTTLENECK_AVOIDANCE"]
          },
          "alpha_weight": { "type": "number", "exclusiveMinimum": 0.0, "maximum": 1.0 }
        }
      }
    },
    "domain_metadata": {
      "type": "object",
      "properties": {
        "ipc_cpc_codes": { "type": "array", "items": { "type": "string" } },
        "claim_number": { "type": "integer", "minimum": 1 },
        "doi_or_preprint_id": { "type": "string" },
        "brs_score": { "type": "number", "minimum": 0.0, "maximum": 1.0 }
      }
    },
    "zkp_attestation": {
      "type": "object",
      "required": ["circuit_id", "proof_hex", "shield_active"],
      "properties": {
        "circuit_id": { "type": "string", "const": "satori-lineage-v1" },
        "proof_hex": { "type": "string" },
        "shield_active": { "type": "boolean" }
      }
    }
  }
}
```

##### 1.2 Reference `LineageNode` Instance (Patent Claim Derivation)

```json
{
  "schema_version": "1.0.0",
  "node_id": "sha256:4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a",
  "artifact_domain": "PATENT_CLAIM_DEPENDENT",
  "issued_at": "2026-11-28T02:00:00Z",
  "assurance_state": {
    "intrinsic_tier": 1,
    "effective_tier": 1,
    "ancestor_depth": 3
  },
  "revocation_state": {
    "rev_code": 0,
    "status_label": "VALID",
    "monotonic_nonce": 12
  },
  "payload_commitment": {
    "commitment_hex": "0x7902699be42c8a8e46fbbb4501726517e86b22c56a189f7625a6da49081b2451",
    "offchain_uri": "ipfs://bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi",
    "shredding_compatible": true
  },
  "parent_edges": [
    {
      "parent_node_id": "sha256:6b86b273ff34fce19d6b804eff5a3f5747ada4eaa22f1d49c01e52ddb7875b4b",
      "dependency_type": "CLAIM_DEPENDENCY",
      "alpha_weight": 0.70
    },
    {
      "parent_node_id": "sha256:d4735e3a265e16eee03f59718b9b5d03019c07d8b6c51f90da3a666eec13ab35",
      "dependency_type": "BOTTLENECK_AVOIDANCE",
      "alpha_weight": 0.30
    }
  ],
  "domain_metadata": {
    "ipc_cpc_codes": ["G06F21/64", "H04L9/32"],
    "claim_number": 2,
    "brs_score": 0.85
  },
  "zkp_attestation": {
    "circuit_id": "satori-lineage-v1",
    "proof_hex": "0x1a9f8c...44b2",
    "shield_active": true
  }
}
```

---

#### 2. Lineage Query & ZKP Verifier API Endpoints

##### 2.1 Transitive Purity & Lazy Assurance-Level Query

Evaluates $\text{Assurance}_{\text{eff}}(r, t)$ (`Patch-DL-04`), $T_{\text{lineage}}(r, t)$ (`Patch-DL-01`), and retroactive revocation status across all ancestors.

* **Endpoint:** `GET /v1/lineage/{node_id}/purity`
* **Response (`200 OK`):**

```json
{
  "node_id": "sha256:4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a",
  "evaluated_at": "2026-11-28T02:15:00Z",
  "effective_tier": 1,
  "transitive_purity": 0.9863,
  "synthetic_contamination_ratio": 0.0,
  "revocation_status": "VALID",
  "shredded_ancestors_count": 0
}
```

##### 2.2 Satori ZKP Derivation Verification

Verifies an incoming derivative proof $\Pi_{\text{zkp}}(r)$ against frozen parent commitments (`Patch-DL-03`) without accessing private witnesses.

* **Endpoint:** `POST /v1/zkp/verify-derivation`
* **Request Payload:** `{ "node_id": "...", "proof_hex": "...", "public_inputs": { ... } }`
* **Response (`200 OK`):** `{ "verified": true, "circuit_id": "satori-lineage-v1", "ledger_anchor_tx": "0x9c82..." }`

##### 2.3 Asynchronous Assurance-Level Promotion Submission

Submits post-registration peer review or hardware audit proof $\Pi_{\text{audit}}(r, t)$ to advance $\text{Assurance}_{\text{state}}(r, t)$ monotonically ($\text{Assurance Level C} \to \text{Assurance Level A}$).

* **Endpoint:** `POST /v1/lineage/{node_id}/promote`
* **Request Payload:** `{ "target_tier": 1, "audit_proof_hex": "0x55e1..." }`
* **Response (`200 OK`):** `{ "node_id": "...", "previous_tier": 3, "updated_intrinsic_tier": 1, "digest_mutated": false }`

---

#### 3. Stealth Cumulative Payout & `RoyaltySplitReceipt` (`Patch-DL-05`)

To mitigate competitors reverse-engineering R&D supply chains from itemized payout ratios (`Patch-DL-05`) [Hypothesis] [Not implemented], pairwise attributions $W(u \to r^*)$ are specified to be computed inside an epoch-level ZK-Rollup, with external clearinghouses receiving only aggregated cumulative payout receipts per recipient per epoch. Receipts not containing pairwise links is [Defined] by the schema below; unlinkability against topology/timing analysis is not established — formal graph-differential-privacy bounds are unresolved (`ISSUES.en.md` Issue #02).

##### 3.1 `RoyaltySplitReceipt` JSON Schema (v1.1)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://dlps-spec.org/schemas/royalty-split-receipt-v1.1.json",
  "title": "DLPS Stealth Cumulative Royalty Receipt",
  "type": "object",
  "required": [
    "schema_version",
    "receipt_id",
    "settlement_epoch",
    "recipient_stealth_address",
    "pool_breakdown",
    "contributing_terminals_disclosed",
    "rollup_zkp_proof",
    "calibration_binding",
    "parameter_epoch"
  ],
  "properties": {
    "schema_version": { "type": "string", "const": "1.1.0" },
    "receipt_id": { "type": "string", "format": "uuid" },
    "settlement_epoch": { "type": "string", "description": "ISO-8601 epoch window identifier (e.g., 2026-W48)." },
    "recipient_stealth_address": { "type": "string", "pattern": "^0x[a-fA-F0-9]{40}$" },
    "pool_breakdown": {
      "type": "object",
      "required": ["positive_ip_payout", "negative_ip_payout", "total_payout", "currency"],
      "properties": {
        "positive_ip_payout": { "type": "number", "minimum": 0.0 },
        "negative_ip_payout": { "type": "number", "minimum": 0.0 },
        "total_payout": { "type": "number", "minimum": 0.0 },
        "currency": { "type": "string", "enum": ["USD", "EUR", "JPY", "USDC"] }
      }
    },
    "contributing_terminals_disclosed": {
      "type": "boolean",
      "const": false,
      "description": "Patch-DL-05 [Defined] (as a schema constraint; Hypothesis as unlinkability): pairwise links to commercial terminal nodes are not included in this receipt. Topology-based inference is unresolved (ISSUES.en.md Issue #02)."
    },
    "calibration_binding": {
      "type": "object",
      "description": "Calibration binding envelope (batch 4 (A); canonical policy in the profile repository). Binds this artifact to the exact non-public parameter set, circuit, and verification key behind the judgment, without disclosing their values. parameter_commitment MUST be salted or a Merkle root over individually salted leaves (bare hashes of low-entropy values are prohibited). parameter_commitment, circuit_hash, and verification_key_hash MUST be public inputs of the associated proof. Identity/consistency/validity/attribution: [Bound but non-public]. Parameter adequacy: [Unverified].",
      "required": ["parameter_set_id", "parameter_commitment", "circuit_id", "circuit_hash", "verification_key_hash", "proof_system", "schema_version", "issuer_key_id", "valid_from", "valid_until", "revocation_ref"],
      "additionalProperties": false,
      "properties": {
        "parameter_set_id": { "type": "string", "minLength": 1 },
        "parameter_commitment": { "type": "string", "minLength": 1 },
        "circuit_id": { "type": "string", "minLength": 1 },
        "circuit_hash": { "type": "string", "minLength": 1 },
        "verification_key_hash": { "type": "string", "minLength": 1 },
        "proof_system": { "type": "string", "minLength": 1 },
        "schema_version": { "type": "string", "minLength": 1 },
        "issuer_key_id": { "type": "string", "minLength": 1 },
        "valid_from": { "type": "string", "format": "date-time" },
        "valid_until": { "type": "string", "format": "date-time" },
        "supersedes": { "type": "string" },
        "revocation_ref": { "type": "string", "minLength": 1 }
      }
    },
    "parameter_epoch": { "type": "string", "minLength": 1, "description": "Epoch in which the bound distribution parameter set applies; post-hoc parameter changes for a past epoch are detectable against calibration_binding." },
    "rollup_zkp_proof": {
      "type": "object",
      "required": ["circuit_id", "epoch_state_root", "proof_hex"],
      "properties": {
        "circuit_id": { "type": "string", "const": "dlps-stealth-payout-v1" },
        "epoch_state_root": { "type": "string", "pattern": "^0x[a-fA-F0-9]{64}$" },
        "proof_hex": { "type": "string" }
      }
    }
  }
}
```

##### 3.2 Settlement Clearinghouse Ingestion Rules

1. **Zero-Knowledge Rollup Verification:** Clearinghouses validate `rollup_zkp_proof` against the public `epoch_state_root` before executing disbursement.
2. **Quarantine Holdback:** Any ancestor node entering `QUARANTINE` (`rev_code = 1`) during the active epoch has its accrued payout routed to an escrow holdback account until challenge resolution (`Issue #05`).
3. **Hard-Revocation Forfeiture:** Nodes transitioning to `HARD_REVOKED` (`rev_code = 2`) forfeit uncollected epoch distributions, re-normalizing the denominator across valid ancestors.

##### 3.3 Calibration Binding for Distribution Parameters (batch 4 (A)) [Defined format] [Not implemented registry]

Royalty distribution is a monetary allocation, so the receipt (schema v1.1) MUST bind the distribution parameter set that produced it: `calibration_binding` (canonical policy in the profile repository; salted commitment, bare hashes of low-entropy values prohibited) plus `parameter_epoch`, the epoch in which that set applies. A later parameter change therefore cannot be retroactively applied to a past epoch without breaking the binding. Grading: binding identity/consistency/validity/attribution [Bound but non-public]; payout arithmetic within the disclosed parameter scope [Publicly reproducible]; parameter adequacy and alpha objectivity [Unverified]. Legacy v1.0 receipts carry no binding; their distribution-parameter identity is [Unverified].

## Grounding & Verification Requirements (batch 4 B-2)

Status note (2026-12-20): the claims below remain [Hypothesis] / [Unverified]. This section does not ground them; it specifies exactly what evidence would be required before any of them may be stated as established, and cites only official sources verified on 2026-12-20. No legal conclusion is asserted.

### B2-10. Deterministic royalty distribution: variable completeness
- Determinism holds only over fully defined inputs. The following must each have a definition, a source, and an epoch-binding (batch 4 (A)) before payout arithmetic is described as deterministic: alpha_weight extraction (who assigns it, by what rule, with what appeal), w_i and BRS_i and every other weight in the split formula, Audit-Score / Delta_causal / EvalTier functions where they feed distribution, rounding and dust handling, and the treatment of nodes whose status changes mid-epoch.
- Required artifact: a variable-completeness table (name, definition, source, public/bound/unverified grading) plus one worked end-to-end example whose arithmetic a third party can recompute from disclosed inputs alone. Until that table exists, the correct statement is: arithmetic is deterministic given the parameter set [Bound but non-public]; parameter adequacy and alpha objectivity are [Unverified].
