### 03. 標準スキーマ、クエリAPI、およびステルス累積ロイヤリティ清算仕様

[*English Version (03_schema_royalty.en.md)*](./03_schema_royalty.en.md)

**ドキュメントID:** DLPS-SPEC-03  
**ステータス:** RFC Draft v1.0 (Public 仕様)  
**ライセンス:** MIT License  
**設計補助:** AI-Assisted Structural Engineering

本書は、**Data Lineage & Provenance Spec（再帰的情報家系図・知財血統追跡・自動ロイヤリティ分配仕様）** における機械可読な標準JSONスキーマ（`LineageNode` および `RoyaltySplitReceipt`）、REST/gRPC **Lineage Query & ZKP Verifier API** エンドポイント、ならびに **ステルス・プールド清算回路（Stealth Cumulative Payout / `Patch-DL-05`）** のエポック清算インターフェースを定義するものである。

---

#### 1. `LineageNode` 標準 JSON スキーマ (v1.0)

再帰的Merkle-DAGにアンカーされるすべての成果物——特許請求項（クレーム）、R&D実験ログ、負の失敗記録（Negative IP）、および学術プレプリント——は、以下の正規化された `LineageNode` ペイロードへシリアライズされる。

##### 1.1 スキーマ定義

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
      "description": "コンテンツ指向 Merkle-DAG ダイジェスト H(C_payload || Sort(Parent_IDs) || Meta)。"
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
        "shredding_compatible": { "type": "boolean", "description": "発行者による構造的互換性の自己申告値であり、法的適合の判定ではない。残存コミットメント／グラフメタデータのGDPR・法定消去上の十分性は未検証（ISSUES.ja.md Issue #07）。" }
      }
    },
    "parent_edges": {
      "type": "array",
      "minItems": 0,
      "description": "ルートアンカーノードの場合は空配列 [] とする。空でない場合、sum(alpha_weight) == 1.0 を厳密に満たす必要がある（Patch-DL-02）。",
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

##### 1.2 参照 `LineageNode` インスタンス例（特許請求項の派生記録）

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

#### 2. Lineage Query & ZKP Verifier API エンドポイント仕様

##### 2.1 推移的純度および遅延評価保証等級照会

全祖先にわたって $\text{Assurance}_{\text{eff}}(r, t)$（`Patch-DL-04`）、$T_{\text{lineage}}(r, t)$（`Patch-DL-01`）、および遡及的失効ステータスを動的に評価する。

* **エンドポイント:** `GET /v1/lineage/{node_id}/purity`
* **レスポンス（`200 OK`）:**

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

##### 2.2 Satori ZKP 派生証明の検証

秘匿証人（Private Witnesses）へアクセスすることなく、凍結済みの親コミットメント（`Patch-DL-03`）に対して新規派生証明 $\Pi_{\text{zkp}}(r)$ の正当性を検証する。

* **エンドポイント:** `POST /v1/zkp/verify-derivation`
* **リクエストペイロード:** `{ "node_id": "...", "proof_hex": "...", "public_inputs": { ... } }`
* **レスポンス（`200 OK`）:** `{ "verified": true, "circuit_id": "satori-lineage-v1", "ledger_anchor_tx": "0x9c82..." }`

##### 2.3 非同期保証等級昇格の申請

登録完了後の査読結果またはハードウェア監査証明 $\Pi_{\text{audit}}(r, t)$ を提出し、$\text{Assurance}_{\text{state}}(r, t)$ を単調上位遷移（$\text{Assurance Level C} \to \text{Assurance Level A}$）させる。

* **エンドポイント:** `POST /v1/lineage/{node_id}/promote`
* **リクエストペイロード:** `{ "target_tier": 1, "audit_proof_hex": "0x55e1..." }`
* **レスポンス（`200 OK`）:** `{ "node_id": "...", "previous_tier": 3, "updated_intrinsic_tier": 1, "digest_mutated": false }`

---

#### 3. ステルス・プールド清算回路と `RoyaltySplitReceipt`（`Patch-DL-05`）

個別のロイヤリティ分配比率から競合他社に極秘のR&Dサプライチェーンを逆算されるリスクを緩和するため（`Patch-DL-05`）[仮説][未実装]、ペア単位の帰属比率 $W(u \to r^*)$ はエポック単位の ZK-Rollup 内部で計算されるよう規定され、外部の清算機関（Clearinghouse）には受取人ごと・エポックごとに集約された累積清算レシートのみが発行される。レシートにペアリンクを含めないことは下のスキーマで[定義済み]であるが、トポロジー／タイミング分析に対するリンク不能性は確立していない。形式的グラフ差分プライバシー境界は未解決である（`ISSUES.ja.md` Issue #02）。

##### 3.1 `RoyaltySplitReceipt` 標準 JSON スキーマ (v1.1)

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
    "settlement_epoch": { "type": "string", "description": "ISO-8601 エポック窓識別子（例: 2026-W48）。" },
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
      "description": "Patch-DL-05[スキーマ制約としては定義済み；リンク不能性としては仮説]：商業ターミナルノードとのペアリンクは本レシートに含まれない。トポロジーに基づく推論は未解決（ISSUES.ja.md Issue #02）。"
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

##### 3.2 清算機関（Clearinghouse）の摂取・執行ルール

1. **ゼロ知識ロールアップ検証:** 清算機関は実際の資金送金を実行する前に、公開された `epoch_state_root` に対して `rollup_zkp_proof` の正当性を検証する。
2. **隔離ステータス（`QUARANTINE`）の保留処理:** 対象エポック期間中に `QUARANTINE`（`rev_code = 1`）へ移行した祖先ノードの発生分ロイヤリティは、異議申し立てが解決するまでエスクロー保留口座へ隔離される（`Issue #05` 参照）。
3. **確定失効（`HARD_REVOKED`）の没収再配分:** `HARD_REVOKED`（`rev_code = 2`）へ確定したノードは未回収のエポック分配権を喪失し、分母が正当な残存祖先ノード群の間で再正規化される。

##### 3.3 配分パラメータのキャリブレーション束縛（第4弾(A)）[Defined format] [Not implemented registry]

ロイヤリティ配分は金銭配分であるため、レシート（スキーマv1.1）はそれを生んだ配分パラメータ集合を束縛しなければならない: `calibration_binding`（正準ポリシーはプロフィール・リポジトリ。ソルト付きコミットメント、低エントロピー値の素ハッシュ禁止）と、その集合が適用される `parameter_epoch`。これにより事後のパラメータ変更を過去エポックへ遡及適用すると束縛が壊れて検出できる。格付け: 束縛の同一性・一貫性・有効期間・帰属 [Bound but non-public]、開示範囲内の支払い算術 [Publicly reproducible]、パラメータ妥当性とαの客観性 [Unverified]。旧v1.0レシートは束縛を持たず、配分パラメータ同一性は [Unverified]。各 `alpha_weight` は署名対象のノード・ダイジェスト入力に含めること（事後の重み変更は `node_id` を変える）。

## 根拠付け・検証要件（第4弾 B-2）

状態注記（2026-12-20）: 以下の主張は [Hypothesis] / [Unverified] のままである。本節はそれらを根拠付けるものではなく、確立した主張として述べるために必要な証拠を具体化し、2026-12-20に確認した公式ソースのみを引用する。法的結論は断定しない。

### B2-10. ロイヤリティ配分の決定論性：変数の完備性
- 決定論性は完全に定義された入力に対してのみ成立する。配分計算を決定論的と述べる前に、以下それぞれに定義・出所・エポック束縛（第4弾(A)）が必要である：alpha_weight の抽出（誰が、どの規則で割り当て、不服申立てはどうするか）、配分式中の w_i・BRS_i その他全ての重み、配分に効く範囲での Audit-Score／Delta_causal／EvalTier 関数、丸めと端数（dust）の扱い、エポック途中で状態が変わるノードの扱い。
- 必要な成果物: 変数完備表（名前、定義、出所、公開／束縛／未検証の格付け）と、開示入力だけから第三者が再計算できる通しの計算例1件。その表が存在するまで正しい記述は次のとおりである：計算はパラメータ集合が与えられれば決定論的 [Bound but non-public]。パラメータの妥当性とαの客観性は [Unverified]。
