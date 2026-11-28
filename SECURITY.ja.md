### セキュリティポリシーおよび機関向けアクセス規定 (SECURITY.ja.md)

[*English Version (SECURITY.en.md)*](./SECURITY.en.md)

**ドキュメントID:** DLPS-SEC-01  
**対象範囲:** Public Tier 1 仕様および Tier 2 境界ガバナンス  
**ライセンス:** MIT License  
**設計補助:** AI-Assisted Structural Engineering

---

#### 1. 二層アーキテクチャのセキュリティ境界

オープンなプロトコル相互運用性を損なうことなく、依存グラフ逆算攻撃、ダイヤモンド型DAGによるロイヤリティ水増し、および時間タイミング相関解析を無力化するため、**Data Lineage & Provenance Spec（DLPS-SPEC-01）** は **公開 Tier 1 仕様** と **非公開 Tier 2 校正コア（`[Foundry Core / Proprietary Calibration]`）** の厳格な分離を強制する：

| ガバナンス階層 | 可視性・ライセンス | スコープおよび管理対象コンポーネント |
| :--- | :--- | :--- |
| **Tier 1：公開プロトコル仕様** | 公開 (MIT License) | Merkle-DAG ノード／エッジ JSON スキーマ（`LineageNode`, `RoyaltySplitReceipt`）、最小信頼継承則（$\text{Tier}_{\text{eff}}$）、対数減衰フロアクランプ（`Patch-DL-01`）、親エッジ正規化・確率質量保存則（`Patch-DL-02`）、Satori ZKP 公開入出力関係式（$\mathcal{R}_{\text{Lineage}}$）、非同期ティア昇格状態遷移、暗号化シュレッディング手順（`Patch-DL-03`）、および C2PA / W3C VC ブリッジ仕様。 |
| **Tier 2：Foundry Core 校正領域** | 非公開 / 機関限定 (`[Foundry Core / Proprietary Calibration]`) | ドメイン別 DAG 減衰曲線（$\delta_{\text{dag}}$）、時間遅延ミキシング（Temporal Chaffing）のエポック窓スケジュール、ダミー証明確率分布、検証ノード共謀検知用カナリアトラップ抽出率、敵対的因果デルタ埋め込みマージン、およびルートアンカー署名インフラ。 |

##### 報告対象となる脆弱性 vs. 意図的設計（スコープ外）
* **報告対象（In-Scope）：** Merkle-DAG 親バインディングにおける暗号学的衝突または原像バイパス、$\mathcal{R}_{\text{Lineage}}$ におけるゼロ知識健全性の欠陥、ダイヤモンド型DAGでのロイヤリティ水増しを許すエッジ質量正規化バイパス、遅延評価ティア解決における情報漏洩、または JSON Schema パーサーの脆弱性。
* **報告対象外（Out-of-Scope / 意図的設計）：**
  * Tier 2 の動的校正を適用せず、静的な Tier 1 公開参照基準値（$\gamma_{\text{depth}} = 0.01$, $\delta_{\text{dag}} = 0.30$, $\theta_{\text{causal}} = 0.15$）のみを対象として評価された理論的ゲーミングシナリオ。
  * `[Foundry Core / Proprietary Calibration]` の非公開定数、時間遅延ミキシングスケジュール、または上流オラクルの内部配線マッピングの開示を求める要求。
  * DAG上で暗号学的ハンドオーバーコミットメントを行わずにオフチェーンで秘密裏に締結された相対契約。

---

#### 2. 脆弱性報告および協調的開示手順

悪用可能な暗号学的脆弱性、コンセンサス欠陥、またはプライバシー侵害のバグについては、公開の GitHub Issue や Pull Request を **絶対に作成しないこと**。

1. **暗号化送信：** 脆弱性レポート、概念実証（PoC）エクスプロイト、または形式回路の反例を、下記のセキュリティ対応用 PGP 公開鍵で暗号化して送信する。
2. **応答 SLA：** 受領後 **48時間以内** に受領確認を返信し、**5営業日以内** に初期の暗号学的トリアージ評価を行う。
3. **協調的開示（Coordinated Disclosure）：** セキュリティパッチおよび仕様の正誤表（Errata）は、公開アドバイザリの発表前に非公開で調整される。

##### 暗号学的連絡窓口および PGP 公開鍵
* **セキュリティ・機関アクセス窓口：** `KhasziaAja@proton.me`
* **PGP 鍵フィンガープリント：** `DA07 BEED A199 9007 EACB  A185 8841 4523 4142 CE3C`

```text
-----BEGIN PGP PUBLIC KEY BLOCK-----

xjMEawLERhYJKwYBBAHaRw8BAQdAQyBAhWSx+9U/2joh4uwJNuaXgc3G96FX
SLRorFqXyf7NK0toYXN6aWFBamFAcHJvdG9uLm1lIDxLaGFzemlhQWphQHBy
b3Rvbi5tZT7CwBAEExYKAIIFgmsCxEYDCwkHCRCIQUUjQULOPEUUAAAAAAAc
ACBzYWx0QG5vdGF0aW9ucy5vcGVucGdwanMub3Jnc+PMJPqPNAC2L+0NehP2
Xp76A1KxtbxriuRGYc9A7A4DFQoIAxYAAgIZAQKbAwIeARYhBNoHvu2hmZAH
6suhhYhBRSNBQs48AAC8AwEAjzXxD80M7SWvBQ80OVVnm4kg0JyfFZdwxJpu
azAaDoYBANIfgw2ZouFzaCgxn+WDM6BX8/O6Ev3G12m/zgleI04GzjgEawLE
RhIKKwYBBAGXVQEFAQEHQLXF0rfqlBxAjjBXvY1X7nc4Yrk3LjP8mPqATYmj
tE9IAwEKCcK+BBgWCgBwBYJrAsRGCRCIQUUjQULOPEUUAAAAAAAcACBzYWx0
QG5vdGF0aW9ucy5vcGVucGdwanMub3Jn50yg5mwf5XH3Q4muUAUBnVh2kN7J
kP0Mx6rAvXjqD7cCmwwWIQTaB77toZmQB+rLoYWIQUUjQULOPAAAMecBAPQ3
Kc402vsGNeltpCs/3wUt75qunT52pnB8EXhZHBFqAQDrOPi2alh6mRvreAqQ
1YQzhgApxbzfuyQR3XrZFVRkAg==
=70sD
-----END PGP PUBLIC KEY BLOCK-----
```

---

#### 3. 機関向けアクセスおよび Foundry 校正連携

ドメイン固有のロイヤリティ減衰曲線、時間遅延ミキシングリレー、および機関ルートアンカー署名を含む **Tier 2（`[Foundry Core / Proprietary Calibration]`）** との本番統合を希望する企業R&Dコンソーシアム、特許清算機関、学術リポジトリ、および基盤モデルデータパイプラインは、審査制オンボーディングを申請できる：

* **提出すべき認証情報：** 機関エンティティの証明（W3C Decentralized Identifier または企業 PKI 証明書等）、対象成果物ドメイン（`PATENT_CLAIM`, `RND_EXPERIMENTAL_LOG`, `ACADEMIC_PREPRINT`）、および想定される1日あたりのノード処理スループットを上記の PGP 鍵で暗号化して提出すること。
* **監査とコンプライアンス：** すべての Tier 2 機関ノードは、鍵プロビジョニングに先立ち、ベースラインの暗号学的エンクレーブ証明（TEE/HSM）および GDPR 暗号化シュレッディング適合性検証を受ける必要がある。