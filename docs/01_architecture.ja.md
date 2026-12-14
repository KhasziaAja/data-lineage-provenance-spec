### 01. システムアーキテクチャ、境界面、および防衛パッチ

*[English Version (01_architecture.en.md)](./01_architecture.en.md)*

**ドキュメントID:** DLPS-SPEC-01  
**ステータス:** RFC Draft v1.0 (Public 仕様)  
**ライセンス:** MIT License  
**設計補助:** AI-Assisted Structural Engineering

本書は、**Data Lineage & Provenance Spec（再帰的情報家系図・知財血統追跡・自動ロイヤリティ分配仕様）** の運用スコープ、非目標（Non-Goals）、4つのシステム責任分界点、敵対的レッドチーミングから導出された5つの防衛パッチ（Patch-DL-01 〜 Patch-DL-05）、およびプロトコルを統制する正式な数理構造を定義するものである。

---

#### 1. 運用スコープおよびシステム境界

##### 1.1 できること（成熟度タグ付き / In-Scope。保証ではない）
1. **追記専用・コンテンツ指向 Merkle-DAG[データ構造としては定義済み；稼働する台帳としては仮説]：** 一次R&Dログ、特許請求項（クレーム）、実験プロトコル、および学術プレプリントをコンテンツ指向ノードとして登録し、親ハッシュ集合 $\{P_1, \dots, P_n\}$ へ暗号学的に結合する。不変性と優先権効果は、未規定の台帳運営主体／検証者集合と時刻の出所に依存する（オフライン順序：`ISSUES.ja.md` Issue #09）。
2. **Satori ZKP秘匿シールドによる秘匿来歴証明[仮説][未実装]：** 生実験パラメータ、営業秘密、または未公開原稿を検証者へ開示することなく、正当な因果的派生および上流監査基準への適合を証明することを意図する。定義された関係式は証明者による親原像の保持を要求し、`Audit-Score`／$\Delta_{\text{causal}}$ は操作的に未定義である（`ISSUES.ja.md` Issue #08）。
3. **最小信頼継承則と遡及的汚染伝播[規則としては定義済み；システム性質としては仮説]：** 全祖先の中で最も低い保証ランクによって下流の実効保証ランク（$\text{Assurance}_{\text{eff}}$）の上限を拘束し、隔離（`Quarantine`）または確定失効（`HardRevoked`）フラグの全子孫への伝播を定義する。ただし祖先集合の完全性、失効権限／紛争処理（`ISSUES.ja.md` Issue #05）、クエリ時解決コスト（Issue #01）を条件とする。
4. **非同期保証等級昇格（Assurance Level C $\to$ Assurance Level A）[状態規則としては定義済み；仮説]：** 初期段階のドラフト（Assurance Level C）について、元のDAGノード識別子を変更することなく、事後的な査読や物理監査の完了によって上位保証ランク（Assurance Level B / Assurance Level A）へ単調昇格させる。`EvalAssurance` は未定義であり、降格／有効期限の経路も未規定である。
5. **多経路DAGロイヤリティ分配[入力規定時の式としては定義済み；反シビルとしては仮説]：** 複雑な依存グラフ全体で正規化された貢献度重みを算出し、下流の商業ライセンス収益を正の知財（特許・論文）と負の知財（検証済み失敗ログ）の双方へ配分する。$\alpha$ が提出者申告である間、正規化だけでは反シビル耐性は確立しない（`ISSUES.ja.md` Issue #03）。キャップ均衡は[要実証]である（Issue #04）。
6. **暗号化シュレッディング構造[仮説]：** オフチェーンの暗号化ペイロードとオンチェーンの暗号学的コミットメントを分離し、下流のMerkle-DAG証明を無効化することなくレコード単位の復号鍵破棄によって法的削除要請へ対応することを意図する。これが法定消去／GDPR匿名化基準を満たすかは未検証であり（`ISSUES.ja.md` Issue #07）、シュレッディング互換構造として読むこと。法的適合の確立ではない。

##### 1.2 できないこと（構造的限界 / Non-Goals）
* **法的特許権の付与や裁判所判断の代替：** 先行技術（Prior Art）および技術的派生の暗号学的証明を提供するものであり、特許庁審査官による新規性・進歩性の法的認定や裁判所の侵害判決そのものを代替しない。
* **未登録のオフチェーン契約の自動捕捉：** DAG上でハンドオーバー署名を伴わずに当事者間で秘密裏に締結された相対ライセンス契約を追跡・執行することはできない。
* **記録されていない暗黙知の自動抽出：** 記録された成果物およびクレーム依存関係を追跡するものであり、文書化されていない人間の経験則や暗黙知を自動推論することはしない。
* **伝統的銀行システムからの強制差押え執行：** 帰属証明および清算レシートを発行するまでを責務とし[形式としては定義済み]、SWIFT等の既存銀行網に対する法的な強制執行（Clawback）そのものは実行しない（橋渡しは未解決：`ISSUES.ja.md` Issue #10）。
* **大容量バイナリの生データホスティング：** 保持するのは暗号学的ダイジェスト、ZKP証明、およびコンテンツ指向URIのみであり、数ペタバイト規模の生データセットや特許公報PDFアーカイブのホスティングは行わない。

##### 1.3 4つのシステム責任分界点

| 境界面 | プロトコル側の責任領域（内側） | 外部システムの責任領域（外側） | 接続インターフェース規格 |
| :--- | :--- | :--- | :--- |
| **1. 上流摂取境界** | レシート検証、Merkle-DAGノード結合、親ハッシュ連鎖検証、非同期保証等級昇格管理。 | 物理センサーの改ざん防止、生データ浄化監査、特許XML/LaTeXの構文パース自体。 | 署名済み来歴レシート & 摂取スキーマ |
| **2. 知財・分配清算境界** | 多経路DAG走査、正規化貢献度重み算出、ステルス累積清算証明の発行。 | 法定通貨・スマートコントラクトでの資金移動、税務源泉徴収、破産法上の担保権裁定。 | `RoyaltySplitReceipt` (JSON / Protobuf) |
| **3. 公開規格・秘匿コア境界** | **Public（公開）：** DAGスキーマ、最小信頼継承則、ZKP回路I/O、C2PA/W3C VC結合仕様。 | **Foundry Core（秘匿）：** 時間遅延ミキシング分布、カナリアトラップ混入率、ドメイン別減衰曲線。 | Lineage Query & ZKP Verifier Interface |
| **4. 下流・外部標準境界** | 推移的純度算出、遡及的汚染フラグ伝播、外部CRL/OCSP失効状態の翻訳。 | 下流ML学習重みの適用、外部C2PA/W3C認証局自体の鍵管理・運用。 | `GET /v1/lineage/{id}/purity` & C2PA/VC Bridge |

---

#### 2. 敵対的レッドチーミングと5つの防衛パッチ

数理的崩壊、経済的シビル攻撃、法的削除デッドロック、書き込み増幅DoS、およびグラフ逆算サイドチャネルに対する敵対的モデリングから、以下の5つの構造パッチを導出した[防護としては仮説]。

##### 2.1 Patch-DL-01：対数減衰フロアクランプ（Logarithmic Purity Floor Clamp）
* **対処する脆弱性（乗算累積による純度崩壊）：** 単純な乗算来歴方程式（$T_{\text{lineage}} = \prod T_{\text{hash}}$）では、汚染のない正当な深い依存ツリー（例：100世代におよぶ特許クレーム連鎖や $T_{\text{hash}} = 0.98$ の反復R&Dログ）であっても、純度がゼロへ向かって指数関数的に崩壊する（$0.98^{100} \approx 0.13$）。
* **防衛メカニズム：** 乗算累積を廃止し、全祖先中の最弱リンク（最小値クランプ）に緩やかな対数深さ係数を掛け合わせる方式へ置換する：

$$T_{\text{lineage}}(r, t) = \mathbb{I}\left( \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}(u, t) = 0 \right) \cdot \min_{u \in \text{Anc}(r) \cup \{r\}} T_{\text{hash}}(u) \cdot \frac{1}{1 + \gamma_{\text{depth}} \ln(1 + d(r))}$$

Public 参照基準値 $\gamma_{\text{depth}} = 0.01$ を用いることで、100世代の無汚染チェーンでも最弱リンク純度の $>95\%$ を維持しつつ、いずれかの祖先が `Quarantine`（$\text{Rev} = 1$）または `HardRevoked`（$\text{Rev} = 2$）に入った瞬間に即座に $0$ へ崩壊する。

##### 2.2 Patch-DL-02：親エッジ正規化・確率質量保存則（Normalized Edge-Mass Conservation）
* **対処する脆弱性（ダイヤモンド型DAGによる経路増殖）：** 全パス $\pi \in \text{Paths}(u \to r^*)$ の未正規化重みを単純合算する方式では、攻撃者が祖先 $u$ と子孫 $r^*$ の間に $K$ 個の並列ダミーノードを挿入することでパス数を $K$ 倍に増殖させ、ロイヤリティ帰属比率を $K$ 倍へ水増しできる。
* **防衛メカニズム：** すべてのノード $y \in \mathcal{V}$ において、流入する親エッジ重みの総和正規化を強制する：

$$\forall y \in \mathcal{V} \text{ with } \mathcal{P}(y) \neq \emptyset, \qquad \sum_{x \in \mathcal{P}(y)} \alpha_{x \to y} = 1, \quad \alpha_{x \to y} \in (0, 1]$$

これにより逆方向の帰属フローが吸収マルコフ連鎖と一致し、正規化制約が全ノードで成立する限り、ダイヤモンド型サブグラフにおいて任意の祖先 $u$ へ逆流する総確率質量は $1.0$ を超えない[定義済み]。$\alpha$ が自己申告である場合、質量保存だけでは反シビル耐性は確立しない[仮説]（`ISSUES.ja.md` Issue #03）。

##### 2.3 Patch-DL-03：コミットメント不変・証明凍結プロトコル（Commitment-Immutable Proof Freezing）
* **対処する脆弱性（データ削除後の検証デッドロック）：** 上流の発行者がGDPRの「忘れられる権利」への対応としてオフチェーンの復号鍵を破棄（暗号化シュレッディング）すると——シュレッディング後の法的十分性は未検証である（`ISSUES.ja.md` Issue #07）——、生ペイロード $X_p$ が消滅し、子孫ノードのZKP検証や因果デルタ再監査が不能になる恐れがある。
* **防衛メカニズム：** ノード登録時に暗号学的ペイロードコミットメント $C_{\text{payload}}(p) = \text{Commit}(X_p, \rho_p)$ と初期ZKP有効性証明 $\Pi_{\text{init}}(p)$ をオンチェーン凍結する。オフチェーンの鍵破棄はペイロードの復元可能性のみを消去し、$C_{\text{payload}}(p)$ およびノードダイジェスト $\text{ID}(p)$ は不変のまま残るため、子孫ZKP回路は凍結されたコミットメントに対して鍵破棄後も派生証明を検証できるよう設計される[仮説]。「永続的」であることは台帳／回路の存続と、未解決の回路内関係式（`ISSUES.ja.md` Issue #08）にも依存する。

##### 2.4 Patch-DL-04：遅延評価型保証等級解決（Lazy Assurance-Level Evaluation）
* **対処する脆弱性（保証等級昇格時の書き込み増幅DoS）：** 上流のドラフトが Assurance Level C から Assurance Level A へ昇格するたびに数百万の子孫ノードの $\text{Assurance}_{\text{eff}}$ を即時再計算・書き換えすると、深刻な書き込み増幅（Write Amplification）が発生する。
* **防衛メカニズム[評価規則としては定義済み；コストについては仮説]：** 書き込み時にはノード固有の処理ランク $\text{Assurance}_{\text{state}}(r, t)$ のみを保存し、実効ランク $\text{Assurance}_{\text{eff}}(r, t)$ はクエリ／読み取り時に祖先集合 $\text{Anc}(r)$ にわたって動的に解決する。深い祖先に対する読み取り時走査コスト、または $O(1)$ 再帰的SNARK状態コミットメントは未解決であり（`ISSUES.ja.md` Issue #01 参照）、即時／$O(1)$ 伝播は保証されない。

##### 2.5 Patch-DL-05：ステルス・プールド清算回路（Stealth Cumulative Payout）
* **対処する脆弱性（R&D依存グラフの逆算再構築）：** ペアごとのロイヤリティ分配比率 $W(u \to r^*)$ を公開台帳に個別出力すると、競合他社が極秘のR&Dサプライチェーンをリバースエンジニアリングし、どの秘密研究ノードがどの商業製品に寄与したかを特定できる。
* **防衛メカニズム：** ペア単位の分配計算をエポック単位のZK-Rollup内で実行し、受取人アドレスごとの累積ゼロ知識清算証明（Stealth Cumulative Payout）のみを出力することで、上流R&Dノードと下流商業製品間のペアリンク性の遮断を意図する[仮説]。トポロジーに基づく匿名性剥離の境界は未解決であり（`ISSUES.ja.md` Issue #02「Formal Graph Differential Privacy Bounds」）、リンク不能性は確立していない。

---

#### 3. 正式な数理構造方程式（Public 参照骨格）

##### 3.1 コンテンツ指向 Merkle-DAG ノード結合

$$\text{ID}(r) = \mathcal{H}\left( C_{\text{payload}}(r) \;\|\; \text{Sort}\left(\{\text{ID}(p)\}_{p \in \mathcal{P}(r)}\right) \;\|\; \text{Meta}_{\text{schema}}(r) \right)$$

* **非巡回不変条件：** $\forall p \in \mathcal{P}(r),\; t_{\text{issue}}(r) > t_{\text{issue}}(p)$。

##### 3.2 最小信頼継承則（遅延評価解決）

$$\text{Assurance}_{\text{eff}}(r, t) = \begin{cases} \text{Assurance}_{\text{state}}(r, t) & \text{if } \mathcal{P}(r) = \emptyset \\ \max\left( \text{Assurance}_{\text{state}}(r, t),\; \max_{u \in \text{Anc}(r)} \text{Assurance}_{\text{state}}(u, t) \right) & \text{if } \mathcal{P}(r) \neq \emptyset \end{cases}$$

##### 3.3 推移的合成汚染率（$\rho_{\text{syn}}$）

$$\rho_{\text{syn}}(r, t) = \begin{cases} \rho_{\text{self}}(r) & \text{if } \mathcal{P}(r) = \emptyset \\ 1 - \left(1 - \rho_{\text{self}}(r)\right) \cdot \sum_{p \in \mathcal{P}(r)} \alpha_{p \to r} \left(1 - \rho_{\text{syn}}(p, t)\right) & \text{if } \mathcal{P}(r) \neq \emptyset \end{cases}$$
ここで $\rho_{\text{self}}(r) \in [0, 1]$ は、ノード $r$ 自身のペイロードに固有の合成汚染率であり、親とは独立に評価される。ルートノード（$\mathcal{P}(r) = \emptyset$）は親から汚染を継承しないため、その率はちょうど $\rho_{\text{self}}(r)$ である。空集合に対する和を非ルート側の式に代入してはならない（代入すると全ての一次記録で $\rho_{\text{syn}} = 1$ になる）。**要判断：** $\rho_{\text{self}}(r)$ の測定・証明方法（評価主体、測定手法、ノードコミットメントへの束縛）は本仕様では未定義であり、本定義はデフォルト値を一切含意しない。


##### 3.4 単調非同期保証等級昇格

$$\text{Assurance}_{\text{state}}(r, t) = \min\left( \text{Assurance}_{\text{state}}(r, t^-),\; \text{EvalAssurance}\left(\Pi_{\text{audit}}(r, t)\right) \right)$$

##### 3.5 多経路ロイヤリティ分配と因果デルタ防衛ゲート[式としては定義済み；反シビルとしては仮説]
決定論的なのは入力が完全に規定された場合に限る。$w_i$、$\text{BRS}_i$、客観的な $\alpha_e$、$\Delta_{\text{causal}}$ は未定義／未解決であり（`ISSUES.ja.md` Issue #03、#04、#08）、プール／取り分の明確化は要判断である。参照定数は変更しない。参照値か規範値か、および較正は要判断／[要実証]である。

$$
R_{\text{neg}} = R_{\text{total}} \cdot \min\left( \theta_{\text{neg-max}},\; \sum_{i \in \mathcal{V}_{\text{neg}}(r^{\ast})} w_i \cdot \text{BRS}_i \cdot T_{\text{hash}, i} \right), \qquad R_{\text{pos}} = R_{\text{total}} - R_{\text{neg}}
$$

$$
\tilde{W}(u \to r^{\ast}) = \sum_{\pi \in \text{Paths}(u \to r^{\ast})} \left( \prod_{e \in \pi} \alpha_e \right) \cdot (1 - \delta_{\text{dag}})^{|\pi| - 1} \cdot \mathbb{I}\left( \Delta_{\text{causal}}(\pi) > \theta_{\text{causal}} \right)
$$

$$
W(u \to r^{\ast}) = \frac{\tilde{W}(u \to r^{\ast})}{\sum_{v \in \text{Anc}(r^{\ast})} \tilde{W}(v \to r^{\ast}) + \epsilon}
$$

* **Public 参照基準値：** $\gamma_{\text{depth}} = 0.01$, $\theta_{\text{neg-max}} = 0.80$, $\delta_{\text{dag}} = 0.30$, $\theta_{\text{causal}} = 0.15$, $\epsilon = 10^{-12}$。

##### 3.6 Satori ZKP秘匿シールド制約関係式（$\mathcal{R}_{\text{Lineage}}$）[仮説][未実装]
README §5.6 の注記を参照：未定義関数、未解決の回路内 $\Delta_{\text{causal}}$（`ISSUES.ja.md` Issue #08）、および証明者による親原像の保持が、「上流の秘密を開示しない」という読みを条件付ける。

*(※注記：算術ZKP回路内部において `Commit` は `Poseidon` ハッシュとして実装される。)*

$$
\exists \left( X_r,\; \rho_r,\; \{X_p, \rho_p\}_{p \in \mathcal{P}(r)} \right) \quad \text{s.t.} \quad \begin{cases} \text{Commit}(X_r, \rho_r) = C_{\text{payload}}(r) \\ \forall p \in \mathcal{P}(r),\; \text{Commit}(X_p, \rho_p) = C_{\text{payload}}(p) \\ \text{Audit-Score}(X_r) \ge \theta_{\text{audit}} \\ \Delta_{\text{causal}}\left( \{X_p\}_{p \in \mathcal{P}(r)} \to X_r \right) > \theta_{\text{causal}} \\ \text{Assurance}_{\text{eff}}(r) = \max\left( \text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p) \right) \end{cases}
$$

---

#### 4. 二層仕様境界（Public vs. Foundry Core）

| コンポーネント | Public（公開 / MIT License） | Foundry Core（校正領域） |
| :--- | :--- | :--- |
| **数理構造骨格** | 構造的な変数関係式、境界クランプ、不変条件（式 3.1 〜 3.6）[一部定義済み]。これらの式中のいくつかの関数（`Audit-Score`、$\Delta_{\text{causal}}$、`EvalAssurance`、$w_i$、$\text{BRS}_i$）は操作的に未定義であり、骨格は公開本文だけでは完全でも端から端まで実装可能でもない。 | 公開された構造方程式については該当なし。 |
| **減衰定数・上限キャップ** | 参照基準値（&gamma;<sub>depth</sub> = 0.01, &delta;<sub>dag</sub> = 0.30, &theta;<sub>neg-max</sub> = 0.80）。 | 産業セクター別（創薬・半導体・ソフトウェア）の非線形減衰曲線。 |
| **因果デルタゲート** | 静的参照閾値（&theta;<sub>causal</sub> = 0.15）。 | 敵対的埋め込みマージンおよび反スパム特徴量抽出重み。 |
| **秘匿性・共謀検知** | ZKP回路の公開I/O制約式（<i>R</i><sub>Lineage</sub>）。 | 時間遅延ミキシングのエポック計画、ダミー証明分布、カナリアトラップ混入率。 |
