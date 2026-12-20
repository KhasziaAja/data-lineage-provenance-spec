### Data Lineage & Provenance Spec (DLPS-SPEC-01)

**R&D・知的財産・学術成果物のための暗号学的因果血統追跡、秘匿来歴証明、およびロイヤリティ分配仕様**[仮説]

*（入力が完全に規定された場合の決定論的配分は式としては[定義済み]である。入力——特にエッジ重み $\alpha$——を客観的に得てシビル／ゲーミングに耐えられるかは[仮説]であり、`ISSUES.ja.md` Issue #03 を参照。）*

*Language / 言語:* *[English (README.md)](./README.md)* *|* ***日本語***

*Engineering Note: 本仕様書における数理定式化、脅威モデルのカウンターパッチ、およびシステム境界定義は、AIによる構造化エンジニアリングの補助を受けて作成されている。*

> **成熟度タグ：** [定義済み]＝本仕様で定義されたもの（定義であり、実証的・法的な保証ではない）；[仮説]＝機構や安全性が未確立の設計仮説；[未実装]＝実装または完全なプロトコルが未規定；[要実証]＝測定・較正、または法務・運用上の検証が必要。タグは主張の意味を変えず、確信度のみを限定する。`ISSUES.ja.md` を引用する箇所は、その項目が解決するまで条件付き主張として読むこと。

> **核の仮説 [仮説]：** 中身を見せずに因果的な派生関係を証明し、帰属の配分を保存則で縛れば、秘密を守ったまま上流の貢献（失敗ログを含む）へ対価を戻せる。
>
> **崩れる条件：** 派生の重み（α）を客観的に決める方法がなく、配分を安く操作（Sybil等）できることが示されれば崩れる。


---

#### 1. 基本思想と解決すべき課題

現代の研究開発（R&D）、特許出願、および学術出版の現場は、以下の3つの構造的欠陥を抱えている。

1. **血統の消失と帰属の崩壊（Lineage Erasure & Attribution Collapse）：** 価値ある上流の成果物——失敗実験ログ、拒絶された特許ドラフト、基礎的なプレプリント論文——が、下流の製品開発や派生クレームの商業化過程において因果的帰属（Attribution）を剥ぎ取られ、正当な対価還元を受けられない。
2. **透明性と秘匿性のジレンマ（The Transparency–Secrecy Dilemma）：** 従来の手法で先行技術（Prior Art）や技術的派生を証明しようとすると、未公開の営業秘密、実験パラメータ、あるいは出願前原稿の生データを開示せざるを得ず、法的保護が確定する前に模倣・盗用されるリスクに晒される。
3. **血統ロンダリングと汚染伝播の欠如（Provenance Laundering & Contamination）：** 上流の品質状態と暗号学的に結合されていないため、低信頼・合成データを軽微に加工して高純度データへ偽装する行為（ロンダリング）や、上流データの撤回・改ざん発覚が下流へ波及しない問題が発生する。

**Data Lineage & Provenance Spec（DLPS-SPEC-01）** は、追記専用・コンテンツアドレス指定の **再帰的Merkle-DAG（有向非巡回グラフ）** プロトコルに、**Satori ZKP秘匿シールド（Satori ZKP Shield）** 証明および **親エッジ正規化・確率質量保存則（Normalized Edge-Mass Conservation）** 数理モデルを組み合わせたオープン規格である。これにより、検証者へ生ペイロードを開示せずに因果的派生を暗号学的にアンカーし[仮説]（定義された回路関係式は証明者が親の原像を保持することを要求し、回路内因果デルタ評価は未解決である：`ISSUES.ja.md` Issue #08）、最小信頼継承則を執行し[規則としては定義済み]、多ホップ依存グラフ全体へロイヤリティ分配を計算するよう設計される[入力規定時の式としては定義済み；反シビルかつ秘匿性を保つシステムとしては仮説]。

---

#### 2. システム全体アーキテクチャ

```text
[上流ソース: R&Dログ / 特許請求項 / 学術プレプリント / 暗号学的来歴オラクル]
       │  (署名済み来歴レシート & 親ハッシュ参照群 {P_1, ..., P_n})
       ▼
┌───────────────────────────────────────────────────────────────────────────────────┐
│                 DATA LINEAGE & PROVENANCE LEDGER (DLPS-SPEC-01)                   │
│                                                                                   │
│  1. Merkle-DAG バインディング & 最小信頼ゲート (Patch-DL-01 & 遅延評価保証等級解決)  │
│     ├─ コンテンツ指向ノードID: H(C_payload || Sort(Parent_IDs) || Meta)            │
│     └─ 実効ランク上限拘束: Assurance_eff(r,t) = max(Assurance_proc(r), max Assurance_state(u,t))│
│                                                                                   │
│  2. Satori ZKP秘匿シールド & コミットメント不変凍結 (Patch-DL-03)                 │
│     ├─ X_r を開示せず派生を証明する狙い[仮説](#08)                                   │
│     └─ シュレッディング互換構造；GDPR適合性は未解決 (#07)                              │
│                                                                                   │
│  3. 推移的純度・汚染伝播 (Transitive Purity & Retroactive Propagation)            │
│     └─ 隔離(Quarantine)/確定失効(HardRevoked)フラグおよび対数純度減衰を下流へ伝播    │
│                                                                                   │
│  4. DAGロイヤリティ分配 & ステルス・プールド清算 (Patch-DL-02 & Patch-DL-05)       │
│     ├─ 親エッジ正規化(Σ α_{x->y} = 1) + 因果デルタ防衛ゲート(Δ_causal)             │
│     └─ ZK-Rollup集約；グラフ逆算耐性は未解決 (#02)                                      │
└─────────────────────────────────────────┬─────────────────────────────────────────┘
                                          │
          ┌───────────────────────────────┼───────────────────────────────┐
          ▼                               ▼                               ▼
[下流 AI・データパイプライン]      [知財・ロイヤリティ清算基盤]       [外部標準規格ブリッジ]
 (純度照会・データ給水連携)         (ステルス累積ロイヤリティ清算)     (C2PA / W3C VC アサーション)
```

---

#### 3. スコープ・非目標（Non-Goals）・4つのシステム境界面

##### 3.1 できること（In-Scope）

* **因果・派生血統記録[データ構造としては定義済み；稼働する台帳としては仮説]：** R&Dログ、特許請求項（クレーム）、学術成果物をコンテンツ指向ノードとして追記専用の再帰的Merkle-DAGに登録し、親ハッシュ集合 $\{P_1, \dots, P_n\}$ へ暗号学的に結合する。台帳運営主体／検証者集合、時刻の出所、アンカーの優先権効果は本書では未規定であり（オフライン因果順序：`ISSUES.ja.md` Issue #09）、「不変」および優先権に関する主張はその未規定の基盤を条件とする。
* **ゼロ知識来歴証明（Satori ZKP Shield）[仮説][未実装]：** 生ペイロードや未公開の営業秘密を検証者へ開示することなく、正当な上流ノードからの因果的派生および監査ゲート通過を証明することを意図する。定義上、関係式は証明者が親ペイロード／ブラインディング因子を保持することを要求し、`Audit-Score` と $\Delta_{\text{causal}}$ は操作的に未定義であり、軽量な回路内 $\Delta_{\text{causal}}$ 検証は未解決である（`ISSUES.ja.md` Issue #08「Lightweight In-Circuit Semantic Causal Delta Verification」）。
* **最小信頼継承則と遡及的純度執行[規則としては定義済み；システム性質としては仮説]：** 全祖先の中で最も低い保証ランクによって子孫の実効保証ランクの上限を拘束し、上流の隔離・失効シグナルの全子孫への伝播を定義する。ただし祖先集合の完全性と、誰が失効権限を持つか（申立者ステーキング／紛争解決は未解決：`ISSUES.ja.md` Issue #05）を条件とする。$O(1)$ 折り畳み回路なしの深い祖先に対するクエリ時解決も未解決である（Issue #01）。
* **非同期保証等級昇格（Asynchronous Assurance-Level Promotion）[状態規則としては定義済み；仮説]：** 初期段階のドラフト（Assurance Level C）について、元のDAGノード識別子を変更することなく、事後的な査読や物理監査の完了によって上位保証ランク（Assurance Level B / Assurance Level A）へ昇格させる。`EvalAssurance`（監査証明から保証等級への写像）は未定義であり、降格／有効期限の経路も未規定であるため、昇格の健全性は条件付きである。
* **DAGロイヤリティ分配[入力規定時の式としては定義済み；反シビルとしては仮説]：** 多経路DAG全体で正規化された貢献度重みを算出し、下流のライセンス収益を正の知財（特許・論文）と負の知財（検証済み失敗ログ）の双方へ配分する。質量保存は正規化重みの総量を拘束する[定義済み]が、それだけでは反シビル耐性は確立しない。エッジ重み $\alpha$ は提出者申告であり客観抽出は未解決のため（`ISSUES.ja.md` Issue #03「Patent Claim-Tree Dependency & Causal Weight Extractor」）、ダミー／自己所有の中間ノードによる取り分捕捉は正規化だけでは排除されない。負／正の知財キャップの均衡は[要実証]である（Issue #04）。
* **暗号化シュレッディング互換性[仮説]：** オンチェーンのMerkle-DAGハッシュ整合性を破壊することなく、オフチェーン復号鍵の破棄によってGDPR「忘れられる権利」および営業秘密抹消要請への対応を意図した、シュレッディング互換の構造を提供する。残存するコミットメント／グラフメタデータが法定消去やEDPB匿名化基準を満たすかは未検証であり（`ISSUES.ja.md` Issue #07「Cross-Jurisdictional GDPR Anonymization Adequacy Post-Cryptographic Shredding」）、これは構造的互換性であって法的適合の確立ではない。

##### 3.2 できないこと（Out-of-Scope / 構造的限界）

* **法的特許権の付与や裁判所判断の代替：** 本仕様は先行技術（Prior Art）および技術的派生の暗号学的証明を提供するものであり、特許庁による新規性・進歩性の法的審査や裁判所の侵害判決そのものを代替しない。
* **未登録のオフチェーン契約の自動捕捉：** DAG上で暗号学的ハンドオーバーコミットメントを行わずに当事者間で秘密裏に締結された相対契約を自動追跡・執行することはできない。
* **記録されていない暗黙知の自動復元：** 記録された成果物およびクレーム依存関係を追跡するものであり、文書化されていない人間の経験則や暗黙知を自動推論することはしない。
* **伝統的銀行システムからの強制差押え執行：** 帰属証明および清算レシートを発行するまでを責務とし[形式としては定義済み]、SWIFT等の既存銀行網に対する法的な強制執行（Clawback）そのものは実行しない。法定通貨決済と破産時リーエン優先順位の橋渡しは未解決である（`ISSUES.ja.md` Issue #10）。
* **大容量バイナリの生データホスティング：** 保持するのは暗号学的ダイジェスト、ZKP証明、およびコンテンツ指向URIのみであり、数ペタバイト規模の生実験データセットや特許公報PDF本体のホスティングは行わない。

##### 3.3 4つのシステム境界面（責任分界点）

| 境界面 | プロトコル側の責任領域（内側） | 外部システムの責任領域（外側） | 接続インターフェース規格 |
| :--- | :--- | :--- | :--- |
| **1. 上流摂取境界** | レシート検証、Merkle-DAGノード結合、親ハッシュ連鎖検証、非同期保証等級昇格管理。 | 物理センサーの改ざん防止、生データ浄化監査、特許XML/LaTeXの構文パース自体。 | 署名済み来歴レシート & 摂取スキーマ |
| **2. 知財・分配清算境界** | 多経路DAG走査、正規化貢献度重み算出、ステルス累積清算証明の発行。 | 法定通貨・スマートコントラクトでの資金移動、税務源泉徴収、破産法上の担保権裁定。 | `RoyaltySplitReceipt` (JSON / Protobuf) |
| **3. 公開規格・秘匿コア境界** | **Public（公開）：** DAGスキーマ、最小信頼継承則、ZKP回路I/O、C2PA/W3C VC結合仕様。 | **Foundry Core（秘匿）：** 時間遅延ミキシング分布、カナリアトラップ混入率、ドメイン別減衰曲線。 | Lineage Query & ZKP Verifier Interface |
| **4. 下流・外部標準境界** | 推移的純度算出、遡及的汚染フラグ伝播、外部CRL/OCSP失効状態の翻訳。 | 下流ML学習重みの適用、外部C2PA/W3C認証局自体の鍵管理・運用。 | `GET /v1/lineage/{id}/purity` & C2PA/VC Bridge |

---

#### 4. レッドチーミング防衛パッチ（Patch-DL-01 〜 Patch-DL-05）

数理的崩壊、経済的ゲーム（報酬水増し）、およびメタデータからのグラフ逆算に対する敵対的モデリングに基づき、以下の5つの構造的カウンターパッチをコア仕様に組み込んでいる。

* **Patch-DL-01 — 対数減衰フロアクランプ（Logarithmic Purity Floor Clamp）：** 単純な乗算累積（100世代の正当な研究系譜の純度をゼロへ崩壊させるバグ）を廃止し、最弱祖先ノードの最小値クランプに緩やかな対数深さ係数を組み合わせる方式へ置換。
* **Patch-DL-02 — 親エッジ正規化・確率質量保存則（Normalized Edge-Mass Conservation）[定義済み]：** 全ノードにおいて親エッジ重みの総和 $\sum_{x \in \mathcal{P}(y)} \alpha_{x \to y} = 1$ を強制することで貢献度フローを吸収マルコフ連鎖と一致させ、経路増殖だけでは正規化質量の総量を水増しできないようにする。これは質量を拘束するものであり、$\alpha$ が自己申告である場合にダミー／自己所有の中間ノードによる取り分捕捉を防ぐものではない[仮説]（`ISSUES.ja.md` Issue #03）。
* **Patch-DL-03 — コミットメント不変・証明凍結プロトコル（Commitment-Immutable Proof Freezing）[仮説]：** ノード登録時にペイロードコミットメント $C_{\text{payload}}(p)$ と初期ZKP証明をオンチェーン凍結し、オフチェーン復号鍵を破棄した後も凍結コミットメントに対する子孫検証を継続できるよう設計する。残存コミットメントのGDPR上の法的十分性は未検証であり（`ISSUES.ja.md` Issue #07）、ZKP関係式自体も完全には[未実装]である（Issue #08）。
* **Patch-DL-04 — 遅延評価型保証等級解決（Lazy Assurance-Level Evaluation）[評価規則としては定義済み；コスト／レイテンシについては仮説]：** 上流ノードの保証等級昇格時に全子孫ツリーを即時書き換えるのではなく、クエリ評価時に祖先パス上の現在ランクを動的解決することで、昇格時の書き込み増幅を回避する。即時反映や $O(1)$ 伝播を保証するものではない。読み取り時の祖先走査コストと再帰的SNARK状態折り畳み回路は未解決である（`ISSUES.ja.md` Issue #01「$O(1)$ Recursive SNARK State-Folding for Lazy Assurance-Level Evaluation」）。
* **Patch-DL-05 — ステルス・プールド清算回路（Stealth Cumulative Payout）[仮説][未実装]：** ロイヤリティ分配計算をエポック単位のZK-Rollup内で集約し、受取人ごとの累積ゼロ知識清算証明のみを出力することで、公開分配比率から極秘のR&D依存グラフを逆算されるリスクの遮断を意図する。トポロジー匿名性剥離に対する形式的グラフ差分プライバシー境界は未解決であり（`ISSUES.ja.md` Issue #02）、逆算耐性は確立していない。

---

#### 5. コア数理構造骨格（Public 公開仕様）

*(※以下は公開される構造方程式および参照基準値である。ドメイン固有の校正曲線および敵対的ミキシング分布は Foundry Core 校正領域に隔離される。)*

##### 5.1 コンテンツ指向 Merkle-DAG ノード結合

有向非巡回グラフ $G = (\mathcal{V}, \mathcal{E})$ および親ノード集合 $\mathcal{P}(r) = \{p \in \mathcal{V} \mid (p, r) \in \mathcal{E}\}$ において：

$$
\text{ID}(r) = \mathcal{H}\left( C_{\text{payload}}(r) \;\|\; \text{Sort}\left(\{\text{ID}(p)\}_{p \in \mathcal{P}(r)}\right) \;\|\; \text{Meta}_{\text{schema}}(r) \right)
$$

厳密な因果的非巡回不変条件 $\forall p \in \mathcal{P}(r),\; t_{\text{issue}}(r) > t_{\text{issue}}(p)$ を満たす必要がある。

##### 5.2 最小信頼継承則と遅延評価保証等級解決（Patch-DL-04）

保証等級は Assurance Level A（最強）／B／C（最弱）であり、下式では数値 $\{1, 2, 3\}$（$1$ = A、$2$ = B、$3$ = C）で符号化するため、$\max$ は最も弱い（最低の）等級を選択する。すなわち全体の有効等級は最も弱いリンクに引き下げられる。クエリ評価時刻 $t$ における実効保証等級：

$$
\text{Assurance}_{\text{eff}}(r, t) = \begin{cases} \text{Assurance}_{\text{state}}(r, t) & \text{if } \mathcal{P}(r) = \emptyset \\ \max\left( \text{Assurance}_{\text{state}}(r, t),\; \max_{u \in \text{Anc}(r)} \text{Assurance}_{\text{state}}(u, t) \right) & \text{if } \mathcal{P}(r) \neq \emptyset \end{cases}
$$

##### 5.3 推移的純度および汚染伝播方程式（Patch-DL-01）

失効状態 $\text{Rev}(u, t) \in \{0: \text{Valid}, 1: \text{Quarantine}, 2: \text{HardRevoked}\}$、血統深さ $d(r)$、および参照深さ減衰定数 $\gamma_{\text{depth}} = 0.01$ を用いて：

$$
T_{\text{lineage}}(r, t) = \mathbb{I}\left( \max_{u \in \text{Anc}(r) \cup \{r\}} \text{Rev}(u, t) = 0 \right) \cdot \min_{u \in \text{Anc}(r) \cup \{r\}} T_{\text{hash}}(u) \cdot \frac{1}{1 + \gamma_{\text{depth}} \ln(1 + d(r))}
$$

$$
\rho_{\text{syn}}(r, t) = \begin{cases} \rho_{\text{self}}(r) & \text{if } \mathcal{P}(r) = \emptyset \\ 1 - \left(1 - \rho_{\text{self}}(r)\right) \cdot \sum_{p \in \mathcal{P}(r)} \alpha_{p \to r} \left(1 - \rho_{\text{syn}}(p, t)\right) & \text{if } \mathcal{P}(r) \neq \emptyset \end{cases}
$$
ここで $\rho_{\text{self}}(r) \in [0, 1]$ は、ノード $r$ 自身のペイロードに固有の合成汚染率であり、親とは独立に評価される。ルートノード（$\mathcal{P}(r) = \emptyset$）は親から汚染を継承しないため、その率はちょうど $\rho_{\text{self}}(r)$ である。空集合に対する和を非ルート側の式に代入してはならない（代入すると全ての一次記録で $\rho_{\text{syn}} = 1$ になる）。**要判断：** $\rho_{\text{self}}(r)$ の測定・証明方法（評価主体、測定手法、ノードコミットメントへの束縛）は本仕様では未定義であり、本定義はデフォルト値を一切含意しない。


##### 5.4 非同期保証等級昇格の状態遷移

ノード識別子 $\text{ID}(r)$ を不変のまま維持し、事後監査証明 $\Pi_{\text{audit}}(r, t)$ による単調上位昇格（$3 \to 2 \to 1$、すなわち Assurance Level C $\to$ B $\to$ A）のみを許可する：

$$
\text{Assurance}_{\text{state}}(r, t) = \min\left( \text{Assurance}_{\text{state}}(r, t^-),\; \text{EvalAssurance}\left(\Pi_{\text{audit}}(r, t)\right) \right)
$$

##### 5.5 DAG ロイヤリティ分配と帰属重み（Patch-DL-02）[式としては定義済み；反シビルとしては仮説]
以下の式が決定論的なのは、入力が完全に規定された場合に限る。いくつかの入力は本仕様で未定義であり、特に $w_i$、$\text{BRS}_i$、$\alpha_e$ の客観的決定、$\Delta_{\text{causal}}$ が該当する（`ISSUES.ja.md` Issue #03、#04、#08 参照）。$W(u \to r^*)$ がどのプールを配分するか、終端ノード自身の取り分も明確化を要する（要判断）。それまでは「決定論的配分」を、公開本文だけから端から端まで実装可能なものではなく条件付きとして読むこと。以下の参照定数は変更しない。参照値か規範値か、およびその較正は要判断／[要実証]である。

商業化ノード $r^{\ast}$ の総ロイヤリティプール $R_{\text{total}}$ は、参照上限キャップ $\theta_{\text{neg-max}} = 0.80$ の下で負の知財プール $R_{\text{neg}}$ と正の知財プール $R_{\text{pos}}$ へ分割される：

$$
R_{\text{neg}} = R_{\text{total}} \cdot \min\left( \theta_{\text{neg-max}},\; \sum_{i \in \mathcal{V}_{\text{neg}}(r^{\ast})} w_i \cdot \text{BRS}_i \cdot T_{\text{hash}, i} \right), \qquad R_{\text{pos}} = R_{\text{total}} - R_{\text{neg}}
$$

祖先ノード $u \in \text{Anc}(r^{\ast})$ の正規化多経路帰属重み $W(u \to r^{\ast})$（参照ホップ減衰 $\delta_{\text{dag}} = 0.30$、因果デルタ閾値 $\theta_{\text{causal}} = 0.15$、正則化項 $\epsilon = 10^{-12}$）：

$$
\tilde{W}(u \to r^{\ast}) = \sum_{\pi \in \text{Paths}(u \to r^{\ast})} \left( \prod_{e \in \pi} \alpha_e \right) \cdot (1 - \delta_{\text{dag}})^{|\pi| - 1} \cdot \mathbb{I}\left( \Delta_{\text{causal}}(\pi) > \theta_{\text{causal}} \right)
$$

$$
W(u \to r^{\ast}) = \frac{\tilde{W}(u \to r^{\ast})}{\sum_{v \in \text{Anc}(r^{\ast})} \tilde{W}(v \to r^{\ast}) + \epsilon}
$$

##### 5.6 Satori ZKP秘匿シールド制約関係式（$\mathcal{R}_{\text{Lineage}}$）[仮説][未実装]
本関係式における `Audit-Score`、$\Delta_{\text{causal}}$、および保証等級入力は操作的に未定義であり、回路内 $\Delta_{\text{causal}}$ 評価は未解決であり（`ISSUES.ja.md` Issue #08）、関係式は証明者が親ペイロード $\{X_p, \rho_p\}$ を保持することを要求する。したがって「上流の秘密を見ずに派生を証明する」ことは本関係式だけでは確立しない。

*(※注記：算術ZKP回路内部において `Commit` は `Poseidon` ハッシュとして実装される。)*

$$
\exists \left( X_r,\; \rho_r,\; \{X_p, \rho_p\}_{p \in \mathcal{P}(r)} \right) \quad \text{s.t.} \quad \begin{cases} \text{Commit}(X_r, \rho_r) = C_{\text{payload}}(r) \\ \forall p \in \mathcal{P}(r),\; \text{Commit}(X_p, \rho_p) = C_{\text{payload}}(p) \\ \text{Audit-Score}(X_r) \ge \theta_{\text{audit}} \\ \Delta_{\text{causal}}\left( \{X_p\}_{p \in \mathcal{P}(r)} \to X_r \right) > \theta_{\text{causal}} \\ \text{Assurance}_{\text{eff}}(r) = \max\left( \text{Assurance}_{\text{proc}}(r),\; \max_{p \in \mathcal{P}(r)} \text{Assurance}_{\text{eff}}(p) \right) \end{cases}
$$

---

#### 6. リポジトリ構成（二層アーキテクチャ）

* **Public — 公開プロトコル仕様（本リポジトリ / MIT License）：**
  * [README.md](./README.md) / [README.ja.md](./README.ja.md): プロトコル概要、全体アーキテクチャ図、スコープ境界、防衛パッチ、コア数理骨格。
  * [docs/01_architecture.en.md](./docs/01_architecture.en.md) / [docs/01_architecture.ja.md](./docs/01_architecture.ja.md): システム境界詳細、脅威モデル、Patch-DL-01〜05 の数理導出、Public / Foundry Core 分離マトリクス。
  * [docs/02_dag_zkp_protocol.en.md](./docs/02_dag_zkp_protocol.en.md) / [docs/02_dag_zkp_protocol.ja.md](./docs/02_dag_zkp_protocol.ja.md): 再帰的Merkle-DAG状態遷移、Satori ZKP回路I/O、非同期保証等級昇格ルール、暗号化シュレッディング（GDPR）、C2PA/W3C VC ブリッジ仕様。
  * [docs/03_schema_royalty.en.md](./docs/03_schema_royalty.en.md) / [docs/03_schema_royalty.ja.md](./docs/03_schema_royalty.ja.md): 標準JSONスキーマ（`LineageNode`, `RoyaltySplitReceipt`）、Lineage Query / ZKP Verifier API仕様、ステルス・プールド清算プロトコル。
  * [ISSUES.en.md](./ISSUES.en.md) / [ISSUES.ja.md](./ISSUES.ja.md): 未解決の暗号学・グラフ理論・知財法務・分散システム研究課題（Issue #01 〜 Issue #10）。
  * [SECURITY.en.md](./SECURITY.en.md) / [SECURITY.ja.md](./SECURITY.ja.md): 脆弱性報告ポリシー、二層境界ガバナンス、機関向け校正アクセス窓口。
  * [LICENSE](./LICENSE): MIT License 標準テキスト。
* **Foundry Core — 校正領域（非公開 / プロプライエタリ）：**
  * ドメイン固有のDAG減衰曲線、時間遅延ミキシングのエポック計画とダミー証明確率分布、カナリアトラップ抽出率、およびルートアンカー署名インフラ。

---

#### 7. 貢献およびオープン研究について

再帰的SNARK状態フォールディング（Issue #01）、グラフ差分プライバシー境界（Issue #02）、特許クレーム依存関係パーサー（Issue #03）、および外部CRL/OCSP双方向失効同期ブリッジ（Issue #06）に関する Pull Request や形式検証レビューを歓迎する。提出前に [ISSUES.ja.md](./ISSUES.ja.md) および [SECURITY.ja.md](./SECURITY.ja.md) を参照のこと。
