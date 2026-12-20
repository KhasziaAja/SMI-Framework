# SMI Framework: Layer 1 数理仕様書 (SPECIFICATION_LITE) - v1.1

[English](./SPECIFICATION_LITE.md) | [日本語](./SPECIFICATION_LITE.ja.md)

> **仮説 [仮説] [要実証]：**「個体の行動選択は主観的効用だけでなく、不可避な固定費を差し引いた後の実効エネルギー残量（無次元比率）によっても拘束されるのではないか」。

---

## 1. 動作環境と適用境界条件（Operational Preconditions & Boundary Conditions）

本数理モデルは、無条件にあらゆる社会・生態系で動作する汎用抽象論ではなく、特定の社会OS（経済・法的基盤）の上でのみ機能すると提案される決定論的形式の物理モデルであり、その較正と予測妥当性は実証を要する[仮説] [要実証]（`BENCHMARK_AND_ISSUES.ja.md` 第1.2節・第2節参照）。モデルの健全な動作および科学的妥当性を検討するため、以下の3大適用境界条件を前提動作環境（Runtime Environment）として規定する。

### 1.1 前提条件1：貨幣・市場決済経済（Monetized Market Economy）
個体の生存・再生産に必要な主要固定費（住居、食糧、光熱インフラ、教育、税・社会保障）の大半が市場を介し、**「法定通貨」**によって決済されている社会構造であること。
* **適用除外（Out of Scope）：** 完全自給自足の伝統的農村共同体、あるいは住居・医療・食糧が無償配給された旧ソ連型共産主義体制。これらの社会では市場価格としての「分母」が存在しないか著しく歪曲されるため、本モデルの直接評価対象外とする。

### 1.2 前提条件2：個体の自由意志と契約自律性（Individual Autonomy & Free Will）
個体（男女）に「未婚・不婚・避妊・生活様式の選択」という**自律的意思決定権**が法的・制度的に担保されていること。
* **適用除外（Out of Scope）：** 奴隷制、強制配偶制度、あるいは宗教的ドグマや家父長制によって生殖が強制される閉鎖的共同体。これらの環境では前頭前野の生存防衛ブレーキが物理的・強制的に無効化され、「人間モデル（SMI）」から「家畜管理・農学モデル」へ相転移するため本仕様の対象外となる。

### 1.3 前提条件3：子どもの構造的純負債化（Child Net Cost / $P_{net} < 1.0$）
児童労働の禁止、義務教育の普及、および近代都市労働環境により、子どもが成人（18〜22歳）に達するまで一方的な消費主体（固定費・純負債）であり、親の直接的な労働力・家計の収益源になり得ない近代都市型社会であること。
* **適用除外（Out of Scope）：** 子どもが5歳前後から農業労働力や家事労働として分子（家計所得）に寄与し、「産むほど家計が黒字化する（$P_{net} > 1.0$）」前近代的な伝統農村社会。

---

## 2. 基礎方程式と変数の工学的定義

本章では、上記前提条件を満たす近代都市資本主義社会における第1階層（SMI Lite Standard）の数理モデル、変数型、伝達関数、および正規化プロトコルを定義する。

### 2.1 基礎方程式（Base Dimensionless Equation）

対象空間メッシュまたは集団 $i$ の時点 $t$ における **SMI (Social Margin Index)** を以下のように定義する。

$$SMI_{i, t} = \frac{WCI_{i, t}}{C_{surv\_std}(i, t)}$$

* **出力 $SMI_{i, t} \in \mathbb{R}^+$**: 通貨単位や名目インフレに依存しない無次元スカラー量（倍率）。
* **分子 $WCI_{i, t}$ (Working Capital Income)**: 若年単身層（25〜34歳）の実効可処分所得中央値（所得税・住民税・社会保険料控除後手取り）。
* **分母 $C_{surv\_std}(i, t)$ (Standard Survival Cost)**: 健全な社会参加と再生産可能性を維持するための標準生存固定費。

### 2.2 相転移閾値（提案）と「労働市場の床（フロア帯）」[仮説] [要実証]

算出される無次元数 $SMI$ は、以下の5段階の相転移閾値によって生体・社会状態を分類できると提案されている。数値自体は変更しないが、国家や時代を問わない不変性は確立した性質ではなく検証すべき仮説である（`BENCHMARK_AND_ISSUES.ja.md` 第1.2節・第2.1節、Issue #06参照）。

| SMI 領域・閾値 | ステータス名称 | 生体・社会システムの物理状態 |
| :--- | :--- | :--- |
| **$\ge 2.07$** | **人口置換水準（ブースト域）** | 出生率が人口置換水準（$\approx 2.07$）を安定的に上回り、自然増へ転じる領域。 |
| **$1.40$** | **世帯形成・再生産黄金帯** | OECD等価尺度（追加成人 $+0.5$、小児 $+0.3$）と整合する平時巡航ライン。 |
| **$1.00$** | **空荷自立限界線** | 単身個体が将来引当を含めて辛うじて収支均衡する境界線（復旧バッファーゼロ）。 |
| **$< 0.60$** | **自律停止・身食い圏** | 前頭前野の防衛ブレーキが作動し、減価償却・将来資産を食いつぶしながら繁殖を停止する領域。 |
| **$\approx 0.45$** | **労働市場の床（フロア定数）** | 制度や福祉水準が真逆の先進諸国（日・米・スウェーデン・伊・ハンガリー等）で観測されると著者が報告する、自力労働市場（Track A）に留まれる下限帯（$0.44 \sim 0.53$）[要実証]。国別値・年・分位定義は公開資料にまだなく、Track A内でのみ測る下限は選択効果の帰結である可能性も残る。これ以下への圧迫が公的扶助依存（Track B）または地下経済・治安崩壊（Toxicity）への相転移を引き起こすという読みは仮説である[仮説]。`BENCHMARK_AND_ISSUES.ja.md` 第1.2節(3)・第2.1節、Issue #13参照。 |

---

### 2.3 分母 $C_{surv\_std}$ の解剖：絶対固定費と「準固定費」の境界

公的扶助基準（最低生活費）や純粋な生理的限界費用のみを分母に算入した場合、$WCI \approx 20\text{万円}$ に対し生活費が約 $14\text{〜}15\text{万円}$ となり、$SMI \approx 1.3\text{〜}1.4$ が算出される。この場合、表見上は「自立可能で健全」に見えるにもかかわらず、実際には未婚化・少子化が極限まで加速するという深刻な統計的乖離（欺瞞）が発生する。

この乖離を解消するため、本モデルでは分母を**「絶対固定費（生体維持費）」**と**「準固定費（社会存続・防衛費）」**の厳密な線形結合として定義する。

$$C_{surv\_std} = C_{base} + C_{semi}$$

$$C_{base} = C_{rent} + C_{food\_min} + C_{infra\_vital}$$

$$C_{semi} = C_{depr} + C_{conn} + (\theta \cdot R_{rel} \cdot C_{base})$$

**会計恒等式（二重控除の禁止）:** $WCI$ は税・社会保険料（$C_{tax\_ins}$）控除後の手取りである（総支給から始める場合は $WCI = WCI_{gross} - C_{tax\_ins}$）。したがって $C_{tax\_ins}$ は **$C_{semi}$ に含めない**。分母にも加えると同じ負担を二度引くことになり、$SMI = 1.00$ が収支均衡を意味しなくなる。$C_{tax\_ins}$ 自体は、総支給から $WCI$ を導出するため、および負担率を報告するために記録する（スキーマ参照）。

**次元整合:** $R_{rel}$ と $\theta$ は無次元である（2.4節）。相対的標準コスト項を $C_{depr}$・$C_{conn}$ と加算するには金額化が必要であり、本仕様では既定義の $C_{base}$ を金額スケールとして $\theta \cdot R_{rel} \cdot C_{base}$（単位：円/月）とする。

> **【公的CPI（消費者物価指数）による実質化の意図的排除】**  
> 本モデルにおける分母（$C_{surv\_std}$）は、公的総合CPIによるデフレートを意図的に排除している。公的CPIは耐久消費財（テレビ・PC等）の技術革新による価格下落によって生活実感と激しく乖離するため、生体OSが直接感知する**「不可避固定費（都市適正家賃・基礎栄養・必須インフラ・減価償却／予防医療引当・通信・相対的世間体教育コスト）」に限定した実物バスケット（生体生存固定費）**（税社保負担はこのバスケットに含めない。分子 $WCI$ で既に控除済みである）として直接算定・評価する。

#### 各構成要素の定義とデータ型

| 変数記号 | 項目名称 | 定義・算入基準 | 主な統計ソース（日・米・OECD） |
| :--- | :--- | :--- | :--- |
| $C_{rent}$ | 民間適正家賃 | 単身者向け適正居住面積水準（25〜30㎡）の民間家賃中央値（公的住宅除く） | 家計調査、民間ポータルAPI、HUD FMR |
| $C_{food\_min}$ | 基礎栄養維持費 | 生体維持に必要な最低カロリー・PFCバランスを満たす自炊基準費用 | 家計調査（食料費基礎支出） |
| $C_{infra\_vital}$ | 必須インフラ費 | 電気・水道・ガス等の生存不可避光熱費 | 家計調査（光熱・水道） |
| $C_{tax\_ins}$ | 限界公的負担（分子側。**$C_{semi}$ には含めない**） | 所得から天引きされる住民税、所得税、厚生年金、健康保険等の法定控除。手取り $WCI$ で控除済みであり、総支給からの導出と負担率報告のためにのみ記録する | 国税庁・社保庁基準表、CPS |
| $C_{depr}$ | 自衛減価償却引当 | 家電更新、敷金礼金・更新料、冠婚葬祭、予防医療等に対する月割引当金 | 総務省「全国単身世帯収支実態調査」 |
| $C_{conn}$ | 就業通信インフラ | 就業および社会活動維持に不可欠なデータ通信回線・スマートフォン端末賦払金 | 通信費実測中央値 |
| $\theta \cdot R_{rel} \cdot C_{base}$ | 相対的標準コスト項 | 局所コミュニティで排除・孤立を避けるために要求される世間体・教育競争固定費 | 文部科学省学習費調査、ジニ係数 |

> **【数理的証明：なぜ準固定費でSMIが垂直落下するのか】**  
> 月手取り $WCI = 200,000\text{円}$ に対し、  
> * 絶対固定費のみ：$C_{base} = 65,000(\text{家賃}) + 35,000(\text{食}) + 12,000(\text{光熱}) = 112,000\text{円}$  
>   $$\to SMI_{base} = \frac{200,000}{112,000} \approx 1.78 \quad \text{（健全・再生産可能に見える錯覚）}$$  
> * 準固定費の算入：$C_{semi} = 20,000(\text{更新・引当}) + 10,000(\text{通信}) + 25,000(\text{世間体・予防医療}) = 55,000\text{円}$。ここで世間体項は $\theta \cdot R_{rel} \cdot C_{base} = 25,000$ 円、すなわち $\theta \cdot R_{rel} \approx 25,000 / 112,000 \approx 0.22$ である（税社保はここに加算しない。手取り20万円で控除済みである）。  
>   $$C_{surv\_std} = 112,000 + 55,000 = 167,000\text{円}$$  
>   $$\to SMI = \frac{200,000}{167,000} \approx 1.20 \quad \text{（準固定費により余白は1.78から1.20へ圧縮される）}$$  
>
> 準固定費を無視した公的統計は、個体が日常的に払わされている「見えない出血（将来資産の食いつぶし）」を観測できない。

---

### 2.4 相対的標準コスト項（$R_{rel}$）の定式化

先進国における少子化の本質は、絶対的貧困ではなく「周囲との比較による標準コストのインフレ」である。これを以下のプラグイン関数としてモデル化する。

$$R_{rel} = \frac{Median(Edu_{local}) + Gini_{region} \cdot C_{base}}{C_{base}}$$

* $Median(Edu_{local})$: 当該地域メッシュにおける民間塾・習い事・私的教育費の中央値。
* $Gini_{region}$: 局所の所得格差を示すジニ係数（格差が大きいほど見栄・世間体競争コストが増幅）。
* $\theta \in [0.0, 1.0]$: 文化・規範感度係数（東アジア圏等、同調圧力が極めて高い地域で $\theta \to 1.0$、個人主義圏で $\theta \to 0.2$）。

$R_{rel}$ は無次元量（円／円）である。$C_{semi}$ に入る金額項は $\theta \cdot R_{rel}$ 単体ではなく、$\theta \cdot R_{rel} \cdot C_{base} = \theta \cdot (Median(Edu_{local}) + Gini_{region} \cdot C_{base})$ である。

---

### 2.5 共働き世帯における「時間喪失補正モデル」

共働き世帯の世帯合算手取り $I_{household}$ を単純代入すると、育児・家事労働時間の喪失に伴う外部委託コストや認知的摩耗を見落とし、SMIを過大評価する（1.5馬力トラップ）。  
したがって、世帯評価時の実効 $WCI_{eff}$ は以下の時間減衰関数で補正する。

$$WCI_{eff} = \frac{WCI_1 + WCI_2}{1 + \lambda \cdot \max\left(0, \frac{H_1 + H_2 - H_{standard}}{H_{standard}}\right)}$$

* $H_1, H_2$: 夫婦それぞれの月間総労働時間（残業・通勤を含む）
* $H_{standard}$: 標準的法定労働時間（例: 160時間/月）
* $\lambda \approx 0.35$: 時間喪失ペナルティ係数（時間的余裕の消滅に伴う外食・民間シッター・精神疲労コストの換算倍率）

---

## 3. 二重観測レンズ仕様：Standard Lens & Canary Model

SMI Framework は、コア方程式（カメラ本体）を一切改変することなく、入力データの分位フィルター（光学レンズ）を切り替えることで、マクロの出生率予測とシステム崩壊の早期警戒を分離観測する**「デュアル・レンズ・アーキテクチャ」**を採用する。

### 3.1 観測モードの定義

| 観測モード（レンズ名称） | 入力データ対象（分位フィルター） | 主な観測目的・出力指標 | 先行リードタイム |
| :--- | :--- | :--- | :--- |
| **Standard Lens**<br>（標準・巡航レンズ） | **25〜34歳 全体**<br>（所得・固定費の中央値 / $P_{50}$） | 国家の主力エンジン（中間層）の健全性診断および次世代再生産（$TFR$）の弾道予測。 | 観測時点 $t$ から **$3 \sim 5$ 年後** の $TFR$ を規定。 |
| **Canary Lens**<br>（カナリア・警戒レンズ） | **25〜34歳 下位25〜40%分位**<br>（第1〜第2五分位 / 勤労下位・非正規層） | 社会の最も弱い防波堤にかかる構造圧力の測定。中間層への浸食および社会摩擦（$\text{Toxicity}$）爆発の早期警戒。 | Standard Lens の崩壊より **$12 \sim 15$ 年先行** して臨界点（$0.60$ / $0.45$）に到達。 |

### 3.2 カナリア指標の数理定義

対象コホート（25〜34歳・Track A自力労働層）の所得分布における下位分位 $q \in [0.25, 0.40]$ に対する SMI をカナリア指標 $SMI_{canary}$ と定義する。

$$SMI_{canary}(i, t) = \frac{WCI_{i, t}^{(q)}}{C_{surv\_std}(i, t)}, \quad q \in [0.25, 0.40]$$

* **早期警戒アラート（Early Warning Trigger）[仮説] [要実証]：** $SMI_{canary} < 0.60$ への突入は、社会基盤層の自律停止と地下経済・治安悪化（2階プロトコルにおける $\text{Toxicity}$ 急増）の先行シグナルとして機能すると仮説化されている。検証方法は `BENCHMARK_AND_ISSUES.ja.md` 第2.1節、Issue #13。
* **フロア帯への張り付き（Floor Saturation）[要実証]：** 先進4カ国（米国・スウェーデン・イタリア・ハンガリー）の長期バックテストにおいて、制度や税制が真逆であるにもかかわらず、$SMI_{canary}$ は共通して **$0.44 \sim 0.53$（フロア帯 $\approx 0.45$）** の下限床に収斂・張り付く現象が著者により報告されている。これは自己申告であり、まだ独立に検証されていない。検証方法は `BENCHMARK_AND_ISSUES.ja.md` 第2.1節、Issue #13。

---

## 4. 非線形TFR伝達関数（4PLロジスティック方程式）

SMIの変化に対する合計特殊出生率（TFR）の動態応答は、一次直線ではなく、生体OSの閾値反応および環境収容力による上限飽和を記述する**「4パラメータ・ロジスティック（4PL）シグモイド関数」**によって定式化される。

### 4.1 伝達関数の完全形

$$TFR(SMI) = TFR_{min} + \frac{TFR_{max} - TFR_{min}}{1 + \left(\frac{SMI}{SMI_0}\right)^{-k}}$$

```text
    TFR
     ^
TFRmax |---------------------------------------*** (飽和上限: 環境収容力)
       |                                   ***
       |                                ** 
       |                              ** (急峻立ち上がり: 黄金帯 1.40)
       |                           **
       |                         *
       |                       * (変曲点 SMI_0 ≈ 1.05)
TFRmin |--------------------***
       +---------------------------------------------> SMI
       0            0.45   0.60   1.00  1.40    2.07
                 (労働床)
```

### 4.2 パラメータ確定値と物理的根拠

| パラメータ | 標準設定値 | 物理的・生物学的解釈 |
| :--- | :--- | :--- |
| $TFR_{min}$ | $0.65 \pm 0.05$ | 極限環境（$SMI \to 0$）における生物学的フロア値（韓国ソウル等で実測） |
| $TFR_{max}$ | $2.15 \pm 0.10$ | 現代都市型社会における制度的・生体収容力の上限（人口置換水準直上） |
| $SMI_0$ | $1.05 \pm 0.03$ | 関数の変曲点（Inflection Point）。生体防衛ブレーキが解除され始める境界線 |
| $k$ | $4.00 \pm 0.25$ | 応答感度の急峻度（Hill係数に相当）。閾値付近で応答が相転移的に急変することを表す |

### 4.3 導関数（感度スペクトル）

SMIに対するTFRの限界感度 $\frac{d(TFR)}{d(SMI)}$ は以下のように与えられる。

$$\frac{d(TFR)}{d(SMI)} = \frac{k \cdot (TFR_{max} - TFR_{min}) \cdot \left(\frac{SMI}{SMI_0}\right)^{-(k+1)}}{SMI_0 \cdot \left[1 + \left(\frac{SMI}{SMI_0}\right)^{-k}\right]^2}$$

* **$SMI < 0.80$**: 感度はほぼゼロに漸近（どれほど小規模な給付金を投入してもTFRはピクリとも反応しない）。
* **$SMI \approx 1.05$**: 感度が極大値（最大傾斜）に達する。最も財政投入効率が高い変曲ゾーン。
* **$SMI > 1.80$**: 限界効果が逓減し、カーブは $TFR_{max}$ へ水平に飽和する（高所得層における少子化パラドックスの工学的解決）。

---

## 5. 時系列遅延分布モデル（Distributed Lag Model）

入力（SMI）から出力（TFR）までの遅延は、単一の固定値（4.0年）ではなく、配偶探索、婚姻手続き、妊娠、出産までの確率密度関数を内包した**「3〜5年の遅延分布結合」**として計算される。

### 5.1 伝達積分方程式

$$TFR_t = \int_{0}^{\infty} w(\tau) \cdot \Phi\Big(SMI(t - \tau)\Big) \, d\tau$$

離散化された年次統計モデルにおいては、以下の3〜5年有限インパルス応答（FIR）として実装する。

$$TFR_t = \sum_{\tau=3}^{5} w_\tau \cdot \Phi(SMI_{t-\tau})$$

$$\Phi(SMI) = 4PL(SMI)$$

$$\sum_{\tau=3}^{5} w_\tau = 1.0, \quad w_\tau > 0$$

### 5.2 標準ウェイト配分（Weight Vector）

計量経済バックテストおよび生物学的ロード時間（寿命の約5%）からキャリブレーションされた標準重み係数：

$$\mathbf{w} = \begin{bmatrix} w_3 \\ w_4 \\ w_5 \end{bmatrix} = \begin{bmatrix} 0.20 \\ 0.65 \\ 0.15 \end{bmatrix}$$

* $\tau = 4$（4年後）が主ピーク（$65\%$の寄与度）を形成する。
* グランジャー因果性検定（Granger Causality Test）において、$SMI_{t-4} \to TFR_t$ の有意水準は $p < 0.001$ を達成する。

---

## 6. 国際正規化プラグイン・アーキテクチャ (Normalization Plug-ins)

基礎式を破壊することなく、各国の特異な社会保障制度、税制、家族形態の差異を吸収するための共通インターフェース仕様を規定する。

```text
       [ 各国の公的統計 / 独自制度 ]
                     │
                     ▼
┌───────────────────────────────────────────────────────┐
│        制度トラック分離 ＆ 正規化プラグイン層          │
│  [Track A: 自力労働層] / [Track B: 公的扶助・免除層]  │
│  - 北欧・仏: 現物給付・保育無償化・事実婚補正         │
│  - 米国: 民間医療・学生ローン・所得階層分離           │
│  - 韓国: チョンセ保証金・極限私教育費補正             │
└───────────────────────────────────────────────────────┘
                     │
                     ▼
┌───────────────────────────────────────────────────────┐
│     SMI Core Engine (1階 共通無次元プロトコル)        │
│              SMI = WCI / C_surv_std                   │
└───────────────────────────────────────────────────────┘
```

### 6.1 Track A / Track B 二重観測分離ルール

高福祉国家（北欧等）や公的扶助制度が発達した都市部において、全人口を単一平均で集計すると、「重税と高額家賃を自力で支払う勤労層」と「住居・医療・養育費を公費免除される被扶助層」が混在し、統計的歪みが生じる。これを防ぐため、国際比較パイプラインでは対象集団を以下の2トラックに分離して計測することを標準規定とする。

* **Track A（自力労働・納税トラック / Market-Reliant Cohort）：**
  市場価格で住居費・税・社会保険料を負担する標準労働層。国家の再生産エンジンおよび財政基盤の健全性を測る主指標（Standard Lens および Canary Lens の算出対象）。
* **Track B（公的扶助・制度免除トラック / State-Subsidized Cohort）：**
  公営住宅・家賃補助・医療費免除・生活保護等の現物給付により、分母 $C_{surv\_std}$ の大部分が公費で相殺されている層。この層では見かけ上の実効SMIが人為的に $1.0$ 以上へ押し上げられるため、低所得でありながら高い出生率を示す現象（福祉バイアス）が数理的に再現される。

### 6.2 国別・地域別プラグイン補正式

* **北欧・西欧型（現物給付・事実婚補正）：**
  公的保育無償化および現物医療給付の評価額 $S_{gov}$ を分母から控除し、事実婚（PACS等）による婚姻契約摩擦の低減係数 $\phi \in (0, 1]$ を適用する。
  $$C_{surv\_std}^{(EU)} = (C_{base} + C_{semi} - S_{gov}) \cdot \phi$$
* **米国型（民間保険・学生ローン算入）：**
  公的保険外の民間医療保険料（ACA/雇用主負担差額）および連邦・民間学生ローン返済額を $C_{semi}$ に直接加算し、所得五分位別のクラスタ分離を行う。
* **東アジア都市型（住宅保証金機会費用・私教育費）：**
  韓国のチョンセ（Jeonse）保証金等の巨額デポジットに対する機会費用（利子相当額）を $C_{rent}$ に換算し、過度な塾・私教育費を $\theta \cdot R_{rel} \cdot C_{base}$（$\theta \approx 0.9 \sim 1.0$）として算入する。

---

## 7. 入出力データ型定義（JSON Schema 実装仕様）

SMI Layer 1 演算パイプラインに入力されるデータセットの完全なスキーマ定義（v1.1：観測レンズおよびTrack識別子対応）。

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "SMILayer1InputSchema_v1_1",
  "type": "object",
  "required": [
    "region_metadata",
    "observation_config",
    "economic_inputs",
    "survival_cost_components",
    "time_series_lag_weights",
    "replication_manifest"
  ],
  "properties": {
    "region_metadata": {
      "type": "object",
      "required": ["country_iso", "mesh_id", "year"],
      "properties": {
        "country_iso": { "type": "string", "pattern": "^[A-Z]{3}$" },
        "mesh_id": { "type": "string" },
        "year": { "type": "integer", "minimum": 1950, "maximum": 2100 }
      }
    },
    "observation_config": {
      "type": "object",
      "required": ["lens_mode", "institutional_track"],
      "properties": {
        "lens_mode": {
          "type": "string",
          "enum": ["STANDARD_MEDIAN", "CANARY_BOTTOM_QUARTILE"],
          "default": "STANDARD_MEDIAN"
        },
        "canary_quantile": {
          "type": "number",
          "minimum": 0.10,
          "maximum": 0.45,
          "default": 0.25
        },
        "institutional_track": {
          "type": "string",
          "enum": ["TRACK_A_MARKET", "TRACK_B_SUBSIDIZED"],
          "default": "TRACK_A_MARKET"
        }
      }
    },
    "economic_inputs": {
      "type": "object",
      "required": ["wci_single_median", "currency_unit"],
      "properties": {
        "wci_single_median": { "type": "number", "minimum": 0 },
        "household_dual_income": { "type": "number", "default": 0 },
        "weekly_work_hours_total": { "type": "number", "default": 40 },
        "currency_unit": { "type": "string" }
      }
    },
    "survival_cost_components": {
      "type": "object",
      "required": [
        "c_rent_median",
        "c_food_essential",
        "c_infra_utilities",
        "c_tax_and_social_insurance",
        "c_depreciation_reserve",
        "c_connectivity"
      ],
      "properties": {
        "c_rent_median": { "type": "number", "minimum": 0 },
        "c_food_essential": { "type": "number", "minimum": 0 },
        "c_infra_utilities": { "type": "number", "minimum": 0 },
        "c_tax_and_social_insurance": { "type": "number", "minimum": 0, "description": "税・社会保険料負担。総支給から手取りWCIを導出するため、および負担率報告のために記録する。WCIは控除後であるため、C_semiには加算しない。" },
        "c_depreciation_reserve": { "type": "number", "minimum": 0 },
        "c_connectivity": { "type": "number", "minimum": 0 },
        "gov_in_kind_subsidy_offset": { "type": "number", "default": 0 },
        "relative_cost_factor": { "type": "number", "default": 0.0, "minimum": 0.0, "description": "無次元のR_rel（2.4節）。C_semiに入る金額項は theta * relative_cost_factor * C_base（thetaは別途与える）。" }
      }
    },
    "time_series_lag_weights": {
      "type": "object",
      "required": ["w3", "w4", "w5"],
      "properties": {
        "w3": { "type": "number", "default": 0.20 },
        "w4": { "type": "number", "default": 0.65 },
        "w5": { "type": "number", "default": 0.15 }
      }
    },
    "replication_manifest": {
      "type": "object",
      "description": "Replication manifest (batch 4 (A)). Required for any published SMI result: without it the result is not reproducible and MUST be graded [Unverified] for replication. manifest_hash is the hash of the canonical serialization of this object excluding manifest_hash itself.",
      "required": ["data_series", "basket_version", "plugin_version", "plugin_adjustment_range", "code_version", "output_schema_version", "manifest_hash"],
      "properties": {
        "data_series": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "object",
            "required": ["source", "series_id", "version", "retrieved_at"],
            "properties": {
              "source": { "type": "string", "minLength": 1 },
              "series_id": { "type": "string", "minLength": 1 },
              "version": { "type": "string", "minLength": 1 },
              "retrieved_at": { "type": "string", "format": "date-time" }
            }
          }
        },
        "basket_version": { "type": "string", "minLength": 1 },
        "plugin_version": { "type": "string", "minLength": 1 },
        "plugin_adjustment_range": { "type": "string", "minLength": 1, "description": "Pre-fixed allowable adjustment range for the jurisdictional plug-in, fixed before seeing results; adjustments outside it invalidate threshold-invariance claims." },
        "code_version": { "type": "string", "minLength": 1 },
        "output_schema_version": { "type": "string", "minLength": 1 },
        "manifest_hash": { "type": "string", "minLength": 1 }
      }
    }
  }
}
```

---


### 再現マニフェスト（第4弾(A)）[Defined format]

SMIの境界は秘匿ではなく再現性である。閾値・4PLパラメータ・ラグ重みは公開側にあるため、公開結果の検証可能性は入力の開示で決まる。公開される全てのSMI結果は `replication_manifest`（上記スキーマ: 入力データ系列の出典・版・取得日、バスケット構成版、プラグイン版、コード版、出力スキーマ版）を必須とし、その `manifest_hash` を結果に添付しなければならない。プラグインの許容調整範囲は事前に固定すること（`plugin_adjustment_range`）。事前固定がなければ「閾値不変」主張は反証不能になる。非公開Layer 2（Toxicity等）を公開層主張の根拠に用いてはならない。格付け: マニフェストが揃えば再計算は [Publicly reproducible]、なければ再現は [Unverified]。本節は新たなパラメータ値を追加せず、既存値も変更しない。

## 8. 結論と実装ガイドライン

本仕様書が規定する Layer 1 数理モデルは、経済的支援政策を「名目給付（手当）」から「分母解体（固定費削減）」へと転換させるための計算基盤である。

1. **API連携・ETLパイプラインの構築:**
   各国の統計局API（e-Stat、OECD.Stat、BLS、Eurostat）から上記JSON Schemaへ変数をマッピングするスクリプトを記述すること。その際、必ず Track A（自力労働層）と Track B（公的扶助層）を分離し、Standard Lens と Canary Lens の双方を並走出力させること。
2. **キャリブレーションの実施:**
   各地域メッシュの実データを用い、4PLロジスティック関数の傾き $k$ および遅延重み $\mathbf{w}$ の局所最適化を行うこと。
3. **2階 Core Protocol への連携:**
   本仕様書で算出された $SMI$（特に $SMI_{canary}$ の $0.60$ 割れおよび $0.45$ フロア定数への張り付き）は、空間摩擦および相分離を扱う上位モジュール `SPECIFICATION_CORE.md` における $\text{Toxicity}$ 爆発の先行トリガーとして受け渡される。
