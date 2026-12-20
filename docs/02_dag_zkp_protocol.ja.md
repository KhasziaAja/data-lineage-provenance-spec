### 02. 再帰的Merkle-DAG、Satori ZKP、およびライフサイクルプロトコル

[*English Version (02_dag_zkp_protocol.en.md)*](./02_dag_zkp_protocol.en.md)

**ドキュメントID:** DLPS-SPEC-02  
**ステータス:** RFC Draft v1.0 (Public 仕様)  
**ライセンス:** MIT License  
**設計補助:** AI-Assisted Structural Engineering

本書は、**Data Lineage & Provenance Spec（再帰的情報家系図・知財血統追跡・自動ロイヤリティ分配仕様）** における状態遷移機械（ステートマシン）、暗号学的ノード結合ルール、**Satori ZKP秘匿シールド（Satori ZKP Shield）** 回路の公開インターフェース、非同期保証等級昇格プロトコル、**暗号化シュレッディング（Cryptographic Shredding）**構造[GDPR適合性については仮説：`ISSUES.ja.md` Issue #07]、および **C2PA** と **W3C Verifiable Credentials (VC)** との相互運用ブリッジ仕様を定義するものである。

---

#### 1. 再帰的Merkle-DAG状態遷移機械

##### 1.1 ノード分類とグラフプリミティブ
台帳にアンカーされるすべての成果物は、有向非巡回グラフ $G = (\mathcal{V}, \mathcal{E})$ 内の不変の頂点 $r \in \mathcal{V}$ として表現される。ノードは以下の3つの構造カテゴリに分類される：

* **ルートアンカーノード（$\mathcal{P}(r) = \emptyset$）：** 上流のDAG親ノードを持たない一次経験観測データ、ハードウェア署名済みテレメトリログ、または基礎的な先行技術開示。
* **派生ノード（$\mathcal{P}(r) \neq \emptyset$）：** 1つ以上の親頂点 $\{P_1, \dots, P_n\}$ から派生した特許請求項（従属項または独立項）、実験イテレーション、負の失敗ログ、または蒸留済みデータセット。
* **商業化・出口ターミナルノード（$r^{\ast}$）：** ロイヤリティ帰属計算や純度検証クエリをトリガーする下流の商業製品、ライセンス供与された特許バンドル、または精選されたAI学習データフィード。

##### 1.2 決定論的ノードダイジェストと非巡回不変条件[定義済み]
複数親ノードのマージにおいて順序非依存の暗号学的結合を構成上得るため、ハッシュ化の前に親ダイジェストは辞書順（Lexicographical Order）にソートされる：

$$\text{ID}(r) = \mathcal{H}\left( C_{\text{payload}}(r) \;\|\; \text{Sort}\left(\{\text{ID}(p)\}_{p \in \mathcal{P}(r)}\right) \;\|\; \text{Meta}_{\text{schema}}(r) \right)$$

* **ハッシュ関数（$\mathcal{H}$）：** 外部相互運用アンカーには SHA-256 を使用し、Satori ZKP 回路内部では Poseidon（BN254 または BLS12-381 スカラー体上）を使用する。
* **厳密な因果順序（Strict Causal Ordering）[摂取規則としては定義済み；優先権主張としては仮説]：** 候補ノード $r$ は、発行タイムスタンプ $t_{\text{issue}}(r)$ が以下の条件を満たさない限り摂取時に拒否される。$t_{\text{issue}}$ の検証方法（時刻認証主体、台帳運営主体）とオフライン／エアギャップ調整は本書では未規定であり（`ISSUES.ja.md` Issue #09）、優先権タイムスタンプの主張はその基盤を条件とする：

$$\forall p \in \mathcal{P}(r), \qquad t_{\text{issue}}(r) > t_{\text{issue}}(p)$$

##### 1.3 親エッジ正規化・確率質量保存則（Patch-DL-02）
親ノード集合 $\mathcal{P}(r)$ を持つ派生ノード $r$ を登録する際、提出者は各親ノードの技術的寄与シェアを反映すると称する正規化された局所依存度重み $\alpha_{p \to r} \in (0, 1]$ を宣言する[仮説]。$\alpha$ の客観抽出は未解決であり（`ISSUES.ja.md` Issue #03）、正規化だけでは反シビル耐性は確立しない：

$$\sum_{p \in \mathcal{P}(r)} \alpha_{p \to r} = 1$$

この厳密な保存則制約（JSON摂取時の浮動小数点許容誤差 $\pm 10^{-9}$ 以内、または算術回路内の固定小数点合計 $10^6$）を満たさないノードは、台帳へのコミット前に拒否される。

---

#### 2. Satori ZKP秘匿シールド回路仕様（$\mathcal{R}_{\text{Lineage}}$）

##### 2.1 公開入力（Public Inputs）と秘匿証人（Private Witnesses）
**Satori ZKP秘匿シールド** は、イノベーターが生ペイロード（$X_r, X_p$）、独自パラメータ、または未公開請求項テキストを検証者へ開示することなく、秘密の上流R&Dノードからの正当な因果的派生を証明できることを意図する[仮説][未実装]。下の証人表に注意：定義上、証明者は親ペイロード／ブラインディング因子を保持しなければならず、`Audit-Score`／$\Delta_{\text{causal}}$ は操作的に未定義である（`ISSUES.ja.md` Issue #08）。

| パラメータ分類 | 記号 | 説明 | 可視性 |
| :--- | :--- | :--- | :--- |
| **公開入力 (Public Input)** | $C_{\text{payload}}(r)$ | 新規派生成果物 $X_r$ に対する Poseidon コミットメント | オンチェーン / 公開 |
| **公開入力 (Public Input)** | $\{C_{\text{payload}}(p)\}_{p \in \mathcal{P}(r)}$ | 参照される全親ノードの凍結済みコミットメント群 | オンチェーン / 公開 |
| **公開入力 (Public Input)** | $\text{Assurance}_{\text{eff}}(r)$ | 主張される実効保証等級（A が最強、C が最弱。数値符号化 $\{1, 2, 3\}$） | オンチェーン / 公開 |
| **公開入力 (Public Input)** | $\theta_{\text{audit}}, \theta_{\text{causal}}$ | 監査整合性および因果デルタの公開基準閾値 | オンチェーン / 公開 |
| **公開入力 (Public Input)** | `parameter_commitment` | 非公開キャリブレーション・パラメータ集合へのソルト付きコミットメント（第4弾(A)束縛エンベロープ） | オンチェーン / 公開 |
| **公開入力 (Public Input)** | `circuit_hash`, `verification_key_hash` | 証明を正確な回路・検証鍵へ束縛するハッシュ | オンチェーン / 公開 |
| **秘匿証人 (Private Witness)** | $X_r, \rho_r$ | 生派生ペイロードおよび暗号学的ブラインディング因子 | 秘匿（証明者のみ保持） |
| **秘匿証人 (Private Witness)** | $\{X_p, \rho_p\}_{p \in \mathcal{P}(r)}$ | 生親ペイロードおよびブラインディング因子群 | 秘匿（証明者のみ保持） |

##### 2.2 算術回路制約（Arithmetic Circuit Constraints）
非対話型ゼロ知識証明 $\Pi_{\text{zkp}}(r)$ は、証明者が以下の5つの制約すべてを同時に満たす証人を保持していることを証明する：

1. **派生コミットメント原像：** $\text{Poseidon}(X_r, \rho_r) = C_{\text{payload}}(r)$。
2. **親コミットメント原像：** $\forall p \in \mathcal{P}(r),\; \text{Poseidon}(X_p, \rho_p) = C_{\text{payload}}(p)$。
3. **単体監査ゲート：** $\text{Audit-Score}(X_r) \ge \theta_{\text{audit}}$（構造フォーマット、ノイズ分布適合性、またはハードウェア署名証明を回路内で検証）。
4. **非自明な因果デルタ（$\Delta_{\text{causal}}$）[仮説][未実装]：** $\Delta_{\text{causal}}(\{X_p\}_{p \in \mathcal{P}(r)} \to X_r) > \theta_{\text{causal}}$。労力ゼロのコピー＆ペーストラッパーノードによる貢献度かすめ取りの防止を意図する。指標、その単位、軽量な回路内評価は未解決であり（`ISSUES.ja.md` Issue #08）、閾値自体は変更せず、その較正は要判断／[要実証]である。
5. **最小信頼継承則の強制：** $\text{Assurance}_{\text{eff}}(r) = \max\left(\text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p)\right)$。

*(※提出タイミングの相関を隠蔽するために用いられる時間遅延ミキシング[Temporal Chaffing]のエポック窓スケジュールおよびダミー証明確率分布は、`[Foundry Core / Proprietary Calibration]` に隔離される。)*


##### 2.3 キャリブレーション束縛と公開定数（第4弾(A)）[Defined format] [Not implemented registry]

非公開キャリブレーション（時間的チャフィング・スケジュール、ダミー証明分布、その他の非公開因子パラメータ）は意図設計として非公開のままである。したがって全ての家系証明は `calibration_binding` エンベロープ（正準ポリシーはプロフィール・リポジトリ: `parameter_set_id`、ソルト付き `parameter_commitment`、`circuit_id`/`circuit_hash`、`verification_key_hash`、`proof_system`、`schema_version`、`issuer_key_id`、有効期間、`revocation_ref`）を必須とし、`parameter_commitment`/`circuit_hash`/`verification_key_hash` は公開入力（2.1節）としなければならない。低エントロピー値の素ハッシュは禁止し、コミットメントはソルト付き、または葉ごとにソルトしたMerkle rootとする。

- **公開定数。** 公開済み定数（$\gamma = 0.01$、$\delta = 0.30$、$\theta_{\text{causal}} = 0.15$、$\theta_{\text{neg-max}} = 0.80$）は、節が明示的に規範値と記す場合を除き**参照値・未較正**である。本分類で値は変更しない。規範的に用いる場合は使用箇所で明示し、それを固定する集合の束縛エンベロープを伴うこと。
- **辺重み。** 各 `alpha_weight` は署名対象のノード・ダイジェスト入力に含めなければならない（docs/03参照）。事後の重み変更は `node_id` を変え検出可能になる。質量保存（$\sum \alpha = 1$）は公開不変条件かつ証明対象であり、算術としては [Publicly reproducible]、個別の $\alpha$ 割当ての客観性は [Unverified] のままである。
- **格付け。** 束縛の同一性・一貫性・有効期間・帰属: [Bound but non-public]。`Audit-Score`/$\Delta_{\text{causal}}$ の妥当性: [Unverified]（Issue #08）。エンベロープのない証明はキャリブレーション同一性 [Unverified]。

---

#### 3. 非同期保証等級昇格（Assurance Level C $\to$ Assurance Level A）

初期段階の研究室メモ、生テレメトリストリーム、および仮特許出願ドラフトは、正式な査読やハードウェア監査が完了する前に優先権タイムスタンプを確立する意図で、即座に **Assurance Level C（タイムスタンプ入口）** としてアンカーされることが多い[仮説]。優先権効果は未規定の時刻／台帳基盤とオフライン調整に依存する（`ISSUES.ja.md` Issue #09）。

##### 3.1 不変識別子と単調昇格ルール
上流ドラフトの成熟時に下流の親ハッシュ参照が破壊されるのを防ぐため、昇格時であってもノードのダイジェスト $\text{ID}(r)$ は **一切変更されない**。代わりに、台帳は単調上位遷移によって制御される可変の保証状態変数 $\text{Assurance}_{\text{state}}(r, t)$ を保持する。保証等級は Assurance Level A（最強）／B／C（最弱）であり、下式では数値 $\{1, 2, 3\}$（$1$ = A、$2$ = B、$3$ = C）で符号化するため、$\min$ は到達した最も強い等級を選択する：

$$\text{Assurance}_{\text{state}}(r, t) = \min\left( \text{Assurance}_{\text{state}}(r, t^-),\; \text{EvalAssurance}\left(\Pi_{\text{audit}}(r, t)\right) \right)$$

* **上位昇格専用ステートマシン：** $\text{Assurance}_{\text{state}}(r, t)$ は数値的に減少する方向（$3 \to 2 \to 1$、すなわち Assurance Level C $\to$ B $\to$ A への上位保証昇格）にのみ遷移する。
* **下位汚染隔離との分離：** 不正事象（改ざん、撤回、カナリアトラップ失格）は $\text{Assurance}_{\text{state}}$ を変更せず、代わりに失効状態 $\text{Rev}(r, t) \in \{1: \text{Quarantine}, 2: \text{HardRevoked}\}$ を発動させ、全子孫の推移的純度 $T_{\text{lineage}}$ を $0$ へ崩壊させる。
* **遅延評価解決（Patch-DL-04）[評価規則としては定義済み；コストについては仮説]：** 子孫ノードはクエリ評価時に $\text{Assurance}_{\text{eff}}(r, t)$ を通じて昇格後のランクを動的に継承するため、中間DAGエッジの再署名は不要である。深い祖先に対するクエリ時コスト／$O(1)$ 折り畳みは未解決である（`ISSUES.ja.md` Issue #01）。

---

#### 4. 削除要請と暗号化シュレッディング（Patch-DL-03）[法的十分性については仮説]

不変の暗号学的来歴記録と、法的な「忘れられる権利」（GDPR第17条等）および企業の営業秘密抹消要請を両立させるため、プロトコルはオンチェーンのコミットメントとオフチェーンの暗号化ストレージの厳格な分離を規定する。残存するコミットメントとグラフメタデータが消去／匿名化要件を満たすかは未検証であり（`ISSUES.ja.md` Issue #07「Cross-Jurisdictional GDPR Anonymization Adequacy Post-Cryptographic Shredding」）、本節はシュレッディング互換構造を定義するもので、法的適合の確立ではない。

##### 4.1 4段階の抹消執行プロトコル
1. **オフチェーン暗号化保存：** 生ペイロード $X_r$ はレコード単位の対称鍵 $K_r$ で暗号化（$\text{Cipher}_r = \text{AES-256-GCM}_{K_r}(X_r)$）され、`offchain_uri` によって参照されるオフチェーンのコンテンツ指向ストレージへ格納される。
2. **オンチェーン・コミットメント凍結：** ノード作成時、台帳にはソルト付きコミットメント $C_{\text{payload}}(r) = \text{Commit}(X_r, \rho_r)$、ノードダイジェスト $\text{ID}(r)$、および初期ZKP証明 $\Pi_{\text{init}}(r)$ のみが記録される。
3. **鍵破棄（シュレッディング）：** 検証済みの削除要請を受領すると、管理者はハードウェアセキュリティモジュール（HSM）から $K_r$ およびブラインディング因子 $\rho_r$ を暗号学的に消去し、ストレージノードから $\text{Cipher}_r$ を削除する。
4. **削除後のグラフ連続性[ハッシュ構造については定義済み；全体としては仮説]：** $C_{\text{payload}}(r)$ と $\text{ID}(r)$ はオンチェーンに無傷のまま残存するため、子孫のMerkleパスはハッシュ構造として検証を継続でき、検証済みZKP証明は証明として確認可能であり続ける。同時に $X_r$ は計算量的に復元不能となることが意図される——ただし全ての鍵／暗号文コピーの完全な破棄と、未解決のZKP関係式（`ISSUES.ja.md` Issue #08）を条件とする。法的消去の十分性は未検証である（Issue #07）。

---

#### 5. 外部標準規格ブリッジ（C2PA & W3C Verifiable Credentials）

**DLPS-SPEC-01** は、既存のコンテンツ真正性および分散型アイデンティティ規格を補完する暗号学的因果血統レイヤーとして機能する：

##### 5.1 C2PA カスタムアサーション結合（`dlps.lineage.v1`）
成果物を **Coalition for Content Provenance and Authenticity (C2PA)** マニフェストへ出力する際、ノードダイジェストと純度状態はカスタムアサーションとして埋め込まれる：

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

##### 5.2 W3C Verifiable Credential (VC) 埋め込み
学術論文の著作者証明、特許発明者帰属、および研究機関の監査証明において、`LineageNode` の暗号学的証明は **W3C Verifiable Credential** の `credentialSubject` ブロックへ直接マッピングされる。これにより、外部検証者は同期された CRL / OCSP ブリッジを通じて `revocationStatus` の失効状態をリアルタイムに照会できる（詳細は Issue #06 を参照）。
