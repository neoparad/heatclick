# UGOKI LINK v2 — 多変量解析・機械学習対話接続・仮説検証閉ループ 統合設計書 v2.1

- **作成日**: 2026-12-09（v2.1：同日、再レビュー N1〜N9 を本文へ反映）
- **v2 からの変更点**: 変更した箇所には「(N1)」のように指摘番号を付けた。一覧は §9 末尾。数式と数値例は机上の導出で、§8 の合成データ検証はまだ 1 項目も実施していない。
- **対象ブランチ**: `feat/ugokilink-v2`（正本：`docs/proposals/2026-11-19-ugokilink-master-architecture-v2.md` / `packages/contract/schema/canonical.ts`）
- **統合元（全 4 資料を完全統合）**:
  1. 元設計書ドラフト：`docs/proposals/2026-12-08-ugokilink-multivariate-ml-analysis-design.md`
  2. Claude Code 敵対的レビュー（コミット `6bd5325`）：C1〜C6 / H1〜H9 / M1〜M7（計 22 件）・§5 7 論点裁定・盲点 6 件
  3. Claude Code 改訂案 Rev.1（コミット `ef19d5d`）：A 節（十分統計量ロールアップ）＋解析強化 5 点（改訂 1〜5）＋G/H/I 節
  4. Rev.1 カウンターレビュー（R1〜R6）：`cookieless` 破綻修正・Ridge CCA 層化 CV 修正・ClickHouse エンジン整合・欠損 LCP 完全ケース分離・2 段信頼度重みゼロ除算回避・偽改修マッチング窓厳密化
  5. Claude Code 再レビュー（コミット `9d94af2`）：N1〜N9 ＋補足 6 点＋ §8 追加検証 5 条件
- **ステータス**: 統合設計書 v2.1（実装着手前に §8 の合成データ検証基準を全項目パスさせることを必須ゲートとする）

---

## 0. 目的・設計境界・非目標

### 0.1 目的
UGOKI LINK v2 × LINKTH CRAWL が同一ページ・区画に結合する高次元データ（**行動テレメトリ × ページ構造・SEO/AIO × 成果・実験結果**）に対して、以下 3 段階の分析・検証ループを**既存の安全性・プライバシー・認識論的規律を一切損なわずに**統合設計する。

1. **基盤＋Phase 1（封印済み十分統計量と多変量解析エンジン）**: 封印時に十分な統計量（和と積和）を固定 ISO 週グリッドで事前計算し、測定誤差補正つきページ間共分散・ページ内／間分解・PCA/EFA・構造×行動 Ridge CCA・因果段統制つき成果関連解析（二項 GLM）・改修前後 Stacked DiD（偽改修較正つき）を読み取り専用で提供する。
2. **Phase 2（機械学習モデルの対話接続）**: エッジ配信用 50 KB 整数木とサーバー専用説明モデルを明確に分離し、相関グループ単位の介入型 SHAP・行動セグメント比較・多変量異常検知・メタ解析予測区間つき関連レンジを提供する。
3. **Phase 3（発見 → 事前登録実験 → 的中実績較正・継続学習の閉ループ）**: `inferred` の発見から事前登録済み実験（`proven`）への抜け道をすべて塞ぎ、実験結果（`inconclusive` 含む）をメタ解析による見立て較正へ還流し、純度基準を満たす無作為化実験のみを LoRA 継続学習へ流す。

### 0.2 非目標（スコープ外）
競合製品比較・市場ポジショニング・価格設計・開発工数・スケジュール・体制配分は本書の対象外とし、純粋に数理・統計・因果推論・プライバシー・セキュリティ・既存コード契約との整合のみを規定する。

---

## 1. 全フェーズ共通の不変条件（認識論・プライバシー・セキュリティ）

### 1.1 計算・描画・解釈の物理分離（C4 解決）
- **数値計算は 100% 決定論的カーネル（事前計算バッチ）が行う**。任意コード実行（Python Code Interpreter / `eval` / `new Function`）は全フェーズを通じて禁止する。
- **LLM には数字を一切書かせない（C4 構造化スロット方式）**:
  - 既存の `verifyExplanationNumbers`（±0.05 許容・変数紐付けなし）および `verifyAnswerNumericReferences`（負符号欠落）は多変量出力（負荷量 100 値超・符号反転・序数）に対して機能しない。
  - したがって LLM の出力形式を構造化スロット列に固定する：
    ```ts
    interface StructuredInterpretationSlot {
      readonly claim_type: 'axis_summary' | 'association_note' | 'contrast_note' | 'caveat' | 'hypothesis';
      readonly subject_ref: string;        // 許可済み metric_id / axis_id / cluster_id / change_type
      readonly stat_ref: string;           // VerifiedMetricValue の参照キー
      readonly direction: 'positive' | 'negative' | 'near_zero' | 'mixed';
      readonly observation_phrase_id: string; // 閉じた観測語彙 ID のみ
      readonly mechanism_class?: string;   // 閉じた zod 列挙（未知は 'unclassified'）
    }
    ```
  - 実際の数値・符号・無次元単位（相関係数・負荷量・正準相関・ICC・対数相対比）・序数トークン（第 1 軸等）は、すべて**描画層が `VerifiedMetricValue` から機械的に埋め込む**。
  - 検証ゲートは「`(subject_ref, stat_ref)` の実在」「`direction` と実値符号の完全一致」「未登録スロット・自由記述数値のゼロ」を要求し、違反時はフェイルクローズで決定論テンプレート出力へフォールバックする。
  - **`direction` の判定規則（再レビュー補足）**: `positive` / `negative` は参照先の 90% 区間が 0 を含まず、かつ符号が一致する場合のみ。`near_zero` は 90% 区間が 0 を含む場合のみ。`mixed` は §3.2(1) の `sign_reversal` 統計量を参照するスロットに限る。区間を持たない統計量は `direction` を持てない。
  - **`mechanism_class` 列挙の監査**: 列挙値とその表示文言は、ビルド時テストで `UNKNOWABLES_LEDGER` の `triggerKeywords` と突き合わせ、心理状態・意図にあたる語を含む値を登録不可にする。
  - 併せて `pre-llm-filter.ts` の `verifyAnswerNumericReferences` の正規表現（負符号・全角・漢数字）も一般 `/v1/ask` 向けに改修する。

### 1.2 意味ラベル捏造と保存型プロンプト注入の封鎖（H6, H9 解決）
- **因子・主成分・正準軸・クラスタの名称は LLM に付けさせない**:
  - 負荷量上位（絶対値降順・区間が 0 をまたがない変数）から決定論的に合成する（例：`中央滞在(+)・深部到達(+)・離脱(-)`）。
- **観測不能領野（`UNKNOWABLES_LEDGER`）の拡張と強制**:
  - `UNKNOWABLES_LEDGER` に「心理状態・購買意欲・ユーザー意図」の項目を追加する。
  - ツール名・スキーマから因果断定語彙（`drivers` / `effects`）を排除し、`associations` / `change_contrasts` / `association_and_prior_bounds` へ統一する。
- **保存型プロンプト注入の遮断（H9）**:
  - ページ本文やレビュー由来の外部テキストに潜む指示文が、後段の分類や RAG を汚染する経路を断つ。
  - `classifyChangeSemantics` の `intervention_class` は **zod の閉じた列挙へ射影**し、未知語は必ず `'unclassified'` とする。
  - **`HypothesisLedger`・`SegmentRegistry.name`・RAG コンテキストには LLM 生成の自由文章を一切保存しない**。永続化するのは構造化事実・閉じた列挙・決定論ラベルのみとする。

### 1.3 高次元差分・再構成攻撃と開示契約の封鎖（H5, BlindSpot 1, 5 解決）
高次元統計（回帰係数・固有値・クラスタ統計）を通じた情報抽出を、回数制限ではなく**「差分を取る自由度そのものを構造的に消す」**設計で封じる。

1. **固定 ISO 週グリッド＋封印世代凍結（A.4 / H5）**:
   - 分析窓は ISO 週境界に揃えた **4 週・8 週・13 週** のみ。任意の開始日・終了日や任意のページ部分集合フィルタは受け付けない。
   - 行集合と計算結果は `(tenant_id, site_id, build_seq, window_id, preset_id, kernel_version)` の決定的な関数として封印バッチで事前計算・キャッシュ保存し、対話ツールは保存済み結果を読むだけにする。
2. **許可リストの一元整合**:
   - 解析行列に入力する全指標は、ページ単位で開示可能な指標として `ALLOWED_METRICS_BY_PUBLIC_VIEW` 相当の台帳へ登録必須とする。未登録指標は入力不可。
3. **分子側 k-匿名性（H5-3）**:
   - 行ゲート（分母側）に加え、指示変数（成果・怒りクリック・JS エラー等）の**分子が `1 .. k-1`（`1..9`）のセル**は個別ページ値として返却禁止（`0` または `k` 以上のみ開示、1〜9 は事後平均置換または列除外）。
4. **出力丸め・極値排除・ガード永続化**:
   - 公開する相関・負荷量・寄与率は小数第 2 位（または有効 2〜3 桁）へ丸め、同一 `(build_seq, window_id, preset_id)` にはキャッシュから完全同一値を返す。
   - 1 セッション極値で決まる `max_distance` / `density_threshold` はクラスタ応答から削除する（H5-5）。
   - ガード状態（および同一 `build_seq` での探索試行回数 `exploratory_query_count` — BlindSpot 5）はインスタンス内メモリではなく永続ストアで REST / MCP / `/v1/ask` / `/api/chat` 全サーフェス共有とする。
   - **封印カタログ全体での多重性補正（再レビュー補足）**: 結果はすべて事前計算なので、検定の総数は封印時に確定する。同一 `(build_seq, window_id)` の全プリセット × 全カーネルの検定を 1 つのファミリーとして BH-FDR（$q < 0.05$）をかけ、`EvidenceRef.family_size` に総数を刻む。`exploratory_query_count` は補助の記録として残す。検定どうしは独立でないので、実現 FDR が $q$ を超えないことを §8(9) で確認し、超える場合は Benjamini–Yekutieli に切り替える。
   - **重なる窓での出現・消滅への対処**: 週ごとの再封印で 4 週窓は 75% 重なる。強調表示は「重ならない隣接 2 窓（同じ長さ）の両方で、同符号かつ補正後に有意」を条件とし、片方だけの場合は `single_window_only` として強調しない。
5. **外部 LLM 境界の完全遮断（H5-4）**:
   - `POST /v1/ask` は引き続き `assertSelfHostedProviderOnly`（自己ホストモデルまたは決定論ベースラインのみ、外部商用 LLM / Jev 禁止）。
   - **外部チャット経路では数値を外部モデルに渡さない（N7）**: v2 の「決定論テンプレート要約を外部モデルへ返す」方式は、数値入りの文章を外部モデルが言い換え、その出力を §1.1 で無効と判定した旧検証器が検査することになるので廃止する。既存 `/api/chat`（Vercel AI Gateway 経由の外部 LLM）の薄いアダプタは次の 2 つに分けて返す。
     1. **利用者向けの描画部品**: 数値・表・決定論テンプレート文を含む。ツール結果としてそのまま画面へ出し、外部モデルの入力には含めない。
     2. **外部モデル向けの返り値**: 結果の参照 ID、`analysis_unit`、ステータス、数字を含まない構造化スロット（`subject_ref` / `direction` / `observation_phrase_id`）だけ。
   - 外部モデルが書いた文章に数字トークン（半角・全角・漢数字）が 1 つでもあれば、その文を捨てて描画部品だけを返す。外部送信が禁止されたテナントでは `/v1/ask` 経路へ誘導する。
6. **削除要求の伝播（BlindSpot 1）**:
   - `workers/link-eraser` による削除でロールアップが再構築されると `build_seq` が進む。
   - 旧 `build_seq` の事前計算解析キャッシュは即座に失効させ、旧世代を参照する `EvidenceRef` は `TombstonedEvidenceRef`（`reason: 'erased'`）へ遷移させる。削除対象データを含む説明用モデルは `excluded_for_deletion` とし説明停止・再学習対象とする。
   - **進行中の実験が凍結した参照の扱い（再レビュー補足）**: 削除要求のたびに事前登録の根拠（`analysis_ref_digest` / `x_e`）が失効すると、実験が根拠を失う。事前登録の方向と成功基準はロック済みなので実験は継続し、台帳には新世代で再計算した `x_e` を追記する（旧値は上書きしない）。新旧の差が丸め幅を超えたら `prereg_basis_shifted` を立て、§5.3(B) の較正には新世代の値を使う。台帳が保持するのは集計値だけで、個人に結びつく値は持たない。削除済みの人を含む集計値を台帳に残してよいかは法務判断であり、本書では決めない。
7. **係数からの再構成の上限（再レビュー補足）**:
   - プリセットは固定なので、同じ成果・同じ行集合に対して公開される係数の総数は封印時に数えられる。§3.2(5) の全プリセット合計が $N/2$ を超える組み合わせは封印時に拒否する（$N$ は行数）。

### 1.4 同意モード別の開示ゲートと誤差計算（BlindSpot 2・R1・N1・N4 解決）

v2 は「何人ぶんの行動が混ざっていれば出してよいか（開示ゲート）」と「ページ平均がどれだけぶれるか（誤差計算の標本数）」を同じ量で扱っていた。この 2 つを分ける（N1）。

#### (a) 開示ゲート

`cookieless`（Option B の `bihadashop.jp` / `link-th.co.jp` 既定）では訪問者もセッションも識別できない（`tel.U13`、`lib/link/allocator/allocator.ts` の T1 は `visitor` / `session` 単位を許可しない）。PV 数は人数の下限にならず、3 人でも 200 PV・10 日を作れる。したがって `cookieless` では、PV 数のゲートに加えて**ページ単位の値を返さない**ことで守る。

| サイトの同意実態（行内比率で判定） | 行採用ゲート | ページ単位の値の開示 | 応答への明示ラベル |
| :--- | :--- | :--- | :--- |
| **識別子あり主体**（`units_identified >= 10` かつ `pvs_identified / n_pv >= 0.80`） | `n_pv >= 50` かつ `units_identified >= 10` | 可（分子側 k は §1.3 第 3 項） | `k_basis: 'identified_units'` |
| **`cookieless` 主体**（上記以外） | `n_pv >= 200` かつ `active_days >= 10`（PV のあった日数）。タブ単位の識別子を収集している場合は加えて `tab_units >= 10` | **不可**。ページ横断の集計（相関行列・負荷量・正準軸・変更種別ごとの集計）だけを返す。ページのスコア、個別ページの値、事象ごとの $\hat\delta_i$ は返さない | `k_basis: 'pv_or_tab_units_not_people'`（`tel.U13` 併記） |

- `cookieless` 側のゲートは「10 人以上」を保証しない。ラベルでそのことを明示する。人数の保証が必要な場合は、同意モード `session` 以上（`tel.G10`）でしか得られない。
- タブ単位の識別子は、現時点の正準スキーマに列が無い（`canonical.ts` を `tab_id` 等で検索して 0 件）。収集するかどうかは本書では決めず、無い場合は `active_days` と PV 数だけで判定する。
- `cookieless` でページ横断の集計だけを返す方式が開示方針として十分かどうかは方針判断であり、本書は既定値として置くにとどめる。

#### (b) 誤差計算（ページ平均の標本誤差共分散 $V_i$）

v2 の「人数で割れば保守側」は、訪問が特定の人に集中すると成り立たない（N4）。100 PV・10 人で 1 人が 91 PV を占める場合、同じ人の訪問が完全に似ていれば有効標本数は $n^2 / \sum_u m_u^2 = 10000 / 8290 \approx 1.2$ で、10 ではない。そこで人数で割るのをやめ、訪問者をまとまりとした誤差共分散を封印時に直接求める。

**識別子あり主体**: ページ $i$ の訪問者 $u = 1..U_i$ について、PV 数を $m_u$、PV 変換値の和を $S_u$ とする。ページ平均 $m_i = S_i / n_i$ の誤差共分散は

$$V_i^{\text{unit}} = \frac{U_i}{U_i - 1} \cdot \frac{1}{n_i^2} \sum_{u=1}^{U_i} (S_u - m_u\, m_i)(S_u - m_u\, m_i)^\top$$

展開すると $\sum_u S_u S_u^\top$、$\sum_u m_u S_u$、$\sum_u m_u^2$ の 3 つがあれば計算できる。いずれも識別子を含まない集計値なので、§2.2(2) の `rollup_page_window_units` に窓ごとに保存する（訪問者は日をまたぐので日次では加算できない）。

- 識別子のない PV が同じ行に混ざる場合（2 割以下）は、その PV を 1 件ずつ別のまとまりとして上の式に入れる。まとまりを小さく見積もるので $V_i$ は下限寄りになる。
- 感度として $V_i^{\text{pv}} = C_i / n_i$（全 PV が独立）を必ず併記し、結論が変わる場合は `deff_sensitivity_warning` を立てる。
- §3.1 の重みに使う有効標本数は $n_{\text{eff},i} = \operatorname{tr}(C_i) / \operatorname{tr}(V_i^{\text{unit}})$ と定義する。
- ラベルは `unit_basis: 'identified_units_cluster_robust'`。

**`cookieless` 主体**: まとまりを観測できないので、集中の度合いは**仮定**として置く（v2 の「保守上限 $d_{\max}$」は上限ではなく、データから確かめる手段もない）。

- $V_i = d \cdot C_i / n_i$ を $d \in \{1, 4, 16\}$ の 3 通りで計算する（既定の仮定は `d_assumed = 4`）。タブ単位の識別子がある場合は、$d = 1$ の代わりにタブをまとまりとした上の式を使う。
- 強調表示は $d = 1$ と $d = 4$ で結論が一致する場合だけ。食い違えば `cookieless_deff_sensitivity_warning`。$d = 16$ で結論が変わる場合は `fragile_under_heavy_concentration` を併記する。
- $d = 4$ で `psd_clip_share > 0.10` なら、誤差補正なしの記述相関へ降格する。
- ラベルは `unit_basis: 'cookieless_deff_assumed'`（`tel.U13` 併記）。1 人が訪問の大半を占めるページは `cookieless` では検出できないことを応答の注記に固定で入れる。

---

## 2. 基盤層：封印済み十分統計量ロールアップと解析指標台帳（C1, H2, M3, Rev.1 A, R3, R4 解決）

### 2.1 解析指標台帳（Analysis Metric Ledger）の新設
`FeatureDefinition`（`lib/link/ml/foundation/contracts.ts`）はセッション判定時点のサービング特徴量契約であり、ページ集計解析とは単位・時点が異なる（C1）。また `encoding: 'hash_u64'` のような非数値ハッシュや、正規表現による成果変数除外漏れ（`exit_rate` / `form_complete` 等 — H2）を防ぐため、専用の **解析指標台帳（`def_ver` 管理）** を新設する。

```ts
export type CausalTier = 'T0_exogenous' | 'T1_structure' | 'T2_acquisition' | 'T3_behaviour' | 'T4_outcome';
export type AnalysisScaleKind = 'positive_skewed' | 'indicator' | 'outcome';
export type MissingnessBlock = 'core_always_present' | 'vitals_observed_subset';

export interface AnalysisMetricSpec {
  readonly metric_id: string;
  readonly def_ver: number;
  readonly scale_kind: AnalysisScaleKind;
  readonly causal_tier: CausalTier;
  readonly missingness_block: MissingnessBlock;
  /** PV 単位の固定決定論変換（データ依存 Winsorize / Rank-Gauss 選択を禁止 — M3） */
  readonly pv_transform:
    | { readonly kind: 'log1p_capped'; readonly cap: number }
    | { readonly kind: 'indicator_01' }
    | { readonly kind: 'outcome_01' }
    | { readonly kind: 'outcome_log1p_capped'; readonly cap: number };
  readonly allowed_for_page_disclosure: true; // 許可リスト未登録の指標は定義不可（H5）
}
```

- **データ依存の前処理を廃止（M3）**: パーセンタイルによる Winsorize や Rank-Gauss の任意切替は置かず、PV 単位で台帳の固定上限 $c$ を用いた $\log(1 + \min(v, c))$ または $0/1$ 変換を封印時に適用する。
- **`pvs` の役割固定（H2 / M3）**: `pvs` は重み・規模フィルタ専用とし、特徴量ブロックや統制ブロック $Z$ へは入れない。
- **成果変数の除外判定（H2）**: 名前の正規表現（`OUTCOME_FEATURE_PATTERNS`）に依存せず、台帳の **`causal_tier === 'T4_outcome'`** および機械的連動指標（`exit_rate` 等は `T3_behaviour` でも成果回帰の禁止ペア表に明記）で機械判定する。

### 2.2 正準スキーマ（`packages/contract/schema/canonical.ts`）への追加

#### (1) `rollup_page_feature_daily`（ClickHouse `ReplacingMergeTree(build_seq)` — 反レビュー R3・R4 修正済み）
- **キー**: `(tenant_id, site_id, day_local, page_id, skel_fp, def_ver)`
  - 正準スキーマに実在する `skel_fp`（`UInt64`）を構造指紋とする（`css_fp` の切替は行を分けず変更フラグ列 `css_fp_changed` として §3.2(6) で使用）。
- **エンジンと列型の整合（R3）**: 封印バッチが日次・`(page_id, skel_fp)` ごとに完全集計した確定行を `build_seq` 付きで書き出すため、`SimpleAggregateFunction` は使わず **通常の `UInt64` / `Float64` / `Array(Float64)` 列** を持つ `ReplacingMergeTree(build_seq)` とする。読み出し時は必ず最新 `build_seq`（`argMax(..., build_seq)` または `FINAL`）を取ってから期間合算する。
- **欠損指標の完全ケース分離（R4）**: LCP / INP のように一部 PV（Safari やバックグラウンドタブ等）で欠損する指標に対し、周辺平均と共通積和を混ぜると Cauchy–Schwarz 不等式が破れて負の分散や $|r|>1$ を起こす。そのためロールアップ内部を 2 ブロックへ物理分離する：
  1. **常時行動コア（欠損 0%）**: `n_pv`, `s_core Array(Float64)`（長さ $M_c$）, `q_core Array(Float64)`（上三角長さ $M_c(M_c+1)/2$）
  2. **Vitals 完全ケース層（LCP・INP が揃った PV のみ）**: `n_vitals`, `s_vitals Array(Float64)`（コア＋Vitals の長さ $M_v$）, `q_vitals Array(Float64)`（上三角長さ $M_v(M_v+1)/2$）
  - これにより 135 列の物理列肥大化と台帳更新時の `ALTER TABLE` を回避しつつ、欠損率 `vitals_missing_rate = 1 - n_vitals / n_pv` 自体も補助変数として開示できる（M3）。
  - ※ PV 変換値 $x$ が `[0, 20]` 程度に有界であるため `Float64` での積和計算は十分精度を保つが、§8 合成データ検証で桁落ち上限も確認する。

#### (2) `rollup_page_window_units`（ClickHouse `ReplacingMergeTree(build_seq)`）
- **キー**: `(tenant_id, site_id, window_id, page_id, skel_fp)`
- **列**: `units_identified UInt64`, `pvs_identified UInt64`, `pvs_cookieless UInt64`, `active_days UInt16`, `tab_units UInt64`（タブ単位の識別子を収集している場合のみ。無ければ 0）, `build_seq UInt64`
- **訪問者をまとまりとした誤差計算用の列（N4）**: `sum_sq_unit_pvs UInt64`（$\sum_u m_u^2$）, `h_unit_core Array(Float64)`（$\sum_u m_u S_u$、長さ $M_c$）, `g_unit_core Array(Float64)`（$\sum_u S_u S_u^\top$ の上三角）。Vitals 完全ケース層にも同じ 3 列（`sum_sq_unit_vitals` / `h_unit_vitals` / `g_unit_vitals`）を持つ。いずれも訪問者識別子を含まない集計値で、封印バッチが訪問者ごとに集計してから合算する。
- ユニーク訪問者数と上の 3 列は日を跨いで加算できないため、固定 ISO 週グリッド（4/8/13 週）の **`window_id` ごとに封印バッチで確定**する（C1 / A.2）。

#### (3) `dim_pages` 拡張と時点結合（C1 / H4 / D.5）
- `dim_pages.template_role`（閉じた列挙：`home | category | product | article | lp | form | checkout | other`）を CRAWL ページ種別分類から封印時に付与する。
- CRAWL 構造スナップショットは有効期間 `(valid_from_utc, valid_to_utc)` を持ち、解析行の PV 期間を覆うスナップショットのみを時点結合する（未来の構造変更のリークを物理遮断 — H4 / D.5）。
- **構造側の欠損（再レビュー補足）**: クロール失敗などで期間を覆うスナップショットが無い行は、行動だけを使うカーネル（§3.2(1)〜(3)）には残し、構造を使うカーネル（§3.2(4)(5)(6)）からは外す。外した件数 `crawl_missing_rows` と、外した行と残した行の行動指標の差（Hedges g と 90% 区間）を応答に必ず含める。クロールに失敗しやすいページ（JS が重い等）は行動も違うので、この差が大きい場合は `structure_coverage_bias_warning` を立てる。

#### (4) `analysis_precomputed_artifacts`（事前計算キャッシュ）
- **キー**: `(tenant_id, site_id, build_seq, window_id, preset_id, kernel_version)`
- **固定プリセット設計**: 全ページ版（`all_pages`）および有効行数要件を満たす `template_role` 単位プリセット、さらにドメイン固定の特徴量プリセット（`behaviour_core`, `ux_vitals`, `structure_behaviour_cca` 等）のみを封印バッチで計算・保存する。
- 対話ツールは事前計算済みアーティファクトを読み出すのみとし、**数千回の並べ替え検定・ブートストラップも対話応答時間に影響させない（M5）**。

---

## 3. Phase 1 設計：測定誤差補正つき多変量解析エンジン

### 3.1 共通推定基盤：測定誤差補正つきページ間共分散（C2, C3, Rev.1 改訂 1, R1, R4, R5 解決）

ページ水準での logit 変換および「経験ベイズ縮約→相関→対数重み」の二重歪みを**全面廃止**する（C2・C3 解決）。代わりに PV 単位変換の十分統計量 $(n_i, S_i, Q_i)$（完全ケースブロック単位）から直接ページ平均と標本誤差共分散を算出する：

$$m_i = \frac{S_i}{n_i}, \qquad C_i = \frac{Q_i - n_i\, m_i m_i^\top}{n_i - 1}$$

ページ平均の標本誤差共分散 $V_i$ は §1.4(b) で定める（識別子あり：訪問者をまとまりとした $V_i^{\text{unit}}$、`cookieless`：$d \cdot C_i / n_i$ の 3 通り）。v2 の $V_i = C_i / n_{\text{eff},i}$（人数で割る）は廃止した（N4）。

任意の固定重み $w_i$（$\sum_i w_i = 1$）に対する誤差補正済みページ間共分散推定量は次式で与える：

$$\hat\mu = \sum_i w_i m_i, \qquad \hat\Sigma^{B} = \frac{\sum_i w_i (m_i - \hat\mu)(m_i - \hat\mu)^\top \;-\; \sum_i w_i (1 - w_i)\, V_i}{1 - \sum_i w_i^2}$$

- **2 段信頼度重み（反復なし・ゼロ除算防御つき — B.3 & R5 解決）**:
  1. **第 1 段（均等重み $w_i = 1/N$）**: 暫定 $\hat\Sigma^{B}_{(1)}$ の対角 $\hat\tau_j^2$ とページ内分散 $\bar\sigma_j^2$（§3.2(1)）、誤差分散平均 $\bar v_j$ を算出。
  2. **事前指標フィルタ（R5・N3）**: $\hat\tau_j^2 \le 0$ の指標と、信頼性ゲート $R_j = \hat\tau_j^2 / (\hat\tau_j^2 + \bar v_j) < 0.50$ の指標（`low_reliability`）を**第 2 段より前に除外**する（ゼロ除算・負 $\kappa_j$ 防止）。
     - v2 にあった「級内相関 $\mathrm{ICC}_j < 0.05$ で除外」は**廃止**した（N3）。ページの成果率が 1〜3% に散る指標は、ページ間分散が約 $2.5 \times 10^{-5}$、ページ内分散が約 $0.0196$ で $\mathrm{ICC} \approx 0.0013$ になり、怒りクリック・JS エラー・成果のような低率の指標が必ず落ちる。一方で 2,000 PV あれば $R_j \approx 0.72$ で、ページ差は十分に測れている。除外の判定は $R_j$ だけで行い、ICC は記述値として返す。
  3. **第 2 段**: 通過指標のみで $\kappa = \operatorname{median}_j (\bar\sigma_j^2 / \hat\tau_j^2)$ を求め、飽和信頼度重み $w_i \propto n_{\text{eff},i} / (n_{\text{eff},i} + \kappa)$ で $\hat\Sigma^B$ を再推定する（$n_{\text{eff},i}$ は §1.4(b) の定義）。低率の指標が入ると $\bar\sigma_j^2 / \hat\tau_j^2$ は指標間で 2 桁以上違うので、$\kappa$ を通過指標の第 1 四分位・第 3 四分位に置き換えた再推定を感度として併記する。
- **非正定値化への対処とゲート**:
  - $\hat\Sigma^B$ の負の固有値は微小正値 $\epsilon$ にクリップし、`psd_clip_share = Σ|負の固有値| / trace` を記録する。
  - `psd_clip_share > 0.10` の場合は雑音支配とみなし、行列全体を `insufficient_data` とする。
  - 相関化後に $|\hat r_{jk}| > 1$ となったペアは $\pm 1$ にクリップし、強調対象から外す。
- **推定対象の明示と感度チェック（BlindSpot 4 & R5）**:
  - 主計算の推定対象は **`estimand: 'reliability_weighted_pages'`** と明記する（実サイトでは PV 水準とページ特性が相関し得るため、「全ページ均等」とは区別して誠実に表現する）。
  - 感度チェックは **「全ページ均等（`equal_pages`）対 PV 比例（`pv_weighted`）」** の正準／主成分部分空間の主角度および Tucker 一致係数で行い、$\min_k \phi_k < 0.85$ の場合に「主力ページとロングテールで構造が異なる」旨の警告を立てる。
- **改修前後行の保持とページ単位クラスタリング（H4 & BlindSpot 3）**:
  - 期間中に `skel_fp` が切り替わったページを除外せず、ゲートを通過する `(page_id, skel_fp)` 行を両方残す。
  - すべてのブートストラップは **`template_role` 層化かつ `page_id` 単位のクラスター抽出**で行い、同一ページの改修前後行を同一リサンプル単位として扱う。

### 3.2 Phase 1 の 6 つの決定論カーネル（すべて R0・事前計算キャッシュ読み取り専用）

#### (1) `analyze_within_between`（ページ内／ページ間分解 — Rev.1 改訂 2 & BlindSpot 6）
- ページ内共分散：$\hat\Sigma^W = \frac{\sum_i (Q_i - n_i m_i m_i^\top)}{\sum_i (n_i - 1)}$、ページ間共分散：$\hat\Sigma^B$（§3.1）。
- 各指標ペアについて $r^W_{jk}$・$r^B_{jk}$ とそれぞれのページクラスターブートストラップ 90% 区間を返す。
- **符号逆転フラグ `sign_reversal`**: 両方の 90% 区間が 0 を含まず符号が逆のペアにのみ強く発火させ、定型的な生態学的誤謬警告の空文化を防ぐ（BlindSpot 6）。
- 各指標の級内相関 $\mathrm{ICC}_j = \hat\tau_j^2 / (\hat\tau_j^2 + \bar\sigma_j^2)$ を記述値として返す。ページ間解析（PCA / EFA / CCA）からの除外には使わない（N3。除外は §3.1 の信頼性 $R_j$ で判定する）。
- 単位は `analysis_unit: 'pv_within_page'`（個人ではなく PV 単位であることを構造化明示）。`evidence.level = 'inferred'` 上限。

#### (2) `analyze_correlation_matrix`（相関・収縮偏相関 — C5, H3, H8）
- $\hat\Sigma^B$ ベースの相関行列および Ledoit–Wolf 収縮偏相関。
- **帰無分布と多重性（N2）**: v2 の「`template_role` 層内でページ行を入れ替える並べ替え検定」は廃止した。行を入れ替えるとデータ側の「同じ PV 由来の誤差の相関」は壊れるが、補正で引く $V_i$ の非対角は残るので、帰無分布の中心が $-\sum_i w_i (1 - w_i) V_{i,jk}$ の側へずれる。滞在とスクロールのように PV 単位で正に相関する指標では、真の相関が 0 でも正の相関として有意になる。代わりに次のとおりとする。
  - **相関（周辺）の検定**: §3.2(3) の平行分析と同じ生成 $m_i^* \sim N(\hat\mu_{r(i)}, \mathrm{diag}(\hat\tau^2) + V_i)$ を固定シードで **10,000 回**行い（$\hat\mu_{r(i)}$ はページ $i$ の `template_role` の平均）、各回に実データと同じ誤差補正・同じ重みを通して $\hat r_{jk}$ の帰無分布を作る。$V_i$ の非対角を残したまま生成するので、補正後の中心は 0 に戻る。回数を 10,000 にするのは、1,000 回では p 値の最小刻みが約 0.001 で、100 対を超える BH の先頭の閾値に届かないため。
  - **検定する量**: 検定統計量は、`template_role` ごとの平均を引いてから層内でプールした誤差補正相関とする（生成側の $\hat\tau^2$ も層内のページ間分散）。種別の違いだけで生じる相関は帰無仮説の側に入るので、種別をまたいだ全体の相関は記述値として併記するだけで検定しない。
  - **収縮偏相関**: 検定はしない。ページクラスターブートストラップの 90% 区間つきで返し、強調表示は「対応する周辺相関が上の検定と FDR を通過し、かつ偏相関の 90% 区間が 0 を含まない」対に限る。
  - 多重性は §1.3 第 4 項の封印カタログ全体の BH-FDR（$q < 0.05$）で管理する（H3 / H8）。
- 時間前後半での一致チェックはページ間独立標本ではないため、`within_page_noise_robust` という補助フラグに留める（C5）。

#### (3) `analyze_pca` & `analyze_factor_analysis`（PCA / EFA — H3, H6, Rev.1 B.5）
- **入力**: `causal_tier === 'T3_behaviour'`（`T4_outcome` 物理除外、`R_j >= 0.5` 通過指標、固定プリセットのみ；データ駆動の変数選定を行う場合はページを 2 分割し片方で選定・もう片方で推定 — H3）。
- **平行分析（Rev.1 B.5）**: 「真のページ間共分散が対角」の帰無仮説 $m_i^* \sim N(\hat\mu, \mathrm{diag}(\hat\tau^2) + V_i)$ を固定シード生成し、ページ内誤差相関の漏れ込みを差し引いた基準固有値（95 パーセンタイル）を超える成分数 $K$ を採用。
- **EFA 厳格前提と Heywood 処理（H3）**:
  - Bartlett 検定を関所に使わない（小標本でも常に棄却されるため）。
  - $N \ge 100$ を標準 EFA ゲートとし、$30 \le N < 100$ かつ KMO >= 0.60 の場合は「小標本記述 EFA（全負荷量に 90% CI 必須・CI が $\pm 0.3$ を跨ぐ負荷量はマスク）」とする。
  - Heywood ケース（共通性 $\ge 0.995$）発生時は $K$ を減らして再試行する p-hacking を禁止し、**即座に `analyze_pca` へ降格**する。
- **安定性判定（H3）**: 個別固有ベクトル回転不安定（近接固有値）を誤棄却しないよう、**部分空間の主角度（principal angles）** および **Bootstrap 下側 5% 点の Tucker 一致係数 $\phi_{0.05} \ge 0.85$** をゲートとする。
- **事後射影と軸命名（H6）**: 成果指標（`T4`）は主成分・因子スコアに対する事後射影のみ。軸名は負荷量上位変数からの決定論合成とし、LLM に命名させない。

#### (4) `analyze_structure_behavior`（構造 → 行動 リッジ正準相関 — Rev.1 改訂 5 & 反レビュー R2 解決）
- $X$（$N \times p$）：`T1_structure` 指標（二値フラグは有病率ゲート $\min(n_1, n_0) \ge 8$ — M4）。ルールベース監査項目と LLM 読解由来フラグ（`readSectionMeaning`、`inferred`）を出力上で明確に区別。
- $Y$（$N \times q$）：`T3_behaviour` 指標（`R_j >= 0.5`、`T4_outcome` 除外）。
- 両方を `template_role`（`T0_exogenous`）で残差化・標準化し、行動側のみ誤差補正済み $\hat\Sigma^B_{yy}$ を用いて次式で SVD（ヤコビ固有値分解）を実行する（交差共分散 $S_{xy}$ は行動誤差と構造が無相関のため補正不要）：
  $$\tilde S_{xx} = S_{xx} + \lambda_x I, \qquad \tilde S_{yy} = \hat\Sigma^{B}_{yy} + \lambda_y I, \qquad M = \tilde S_{xx}^{-1/2}\, S_{xy}\, \tilde S_{yy}^{-1/2}$$
- **正則化パラメータ $(\lambda_x, \lambda_y)$ の交差検証（反レビュー R2 修正）**:
  - 同一 `template_role` 内の対応を問う解析であり、かつ `template_role` 数は 3〜6 種と少数であるため、CV は **`template_role` で層化した K 分割（Stratified K-Fold）× 同一 `page_id` グループ化** とする（4 種別以上・各 15 ページ以上ある場合に限り、Leave-One-Template-Out を副次診断 `cross_template_generalization` として併記）。
- **ゲートと出力**:
  - 規模：$N \ge 40$ かつ $p \le N / 4$、検証側正準相関の 95% 下限 > 0。
  - 有意性：`template_role` 層内並べ替え検定（固定シード 1,000 回、第 1 対から逐次検定）。**入れ替えるのは構造側 $X$ の行だけ**とし、行動側 $Y$・重み $w_i$・$V_i$ はページに付けたまま動かさない（N2）。こうすると行動側の誤差補正 $\hat\Sigma^B_{yy}$ は入れ替えの前後で変わらず、$S_{xy}$ には誤差補正の項が無いので、§3.2(2) で起きた帰無分布のずれは生じない。
  - 安定性：ページクラスターブートストラップによる正準部分空間の主角度。
  - 出力：構造・行動それぞれの負荷量と 90% CI、検証側正準相関、**冗長性指数** $Rd_k = d_k^2 \cdot \frac{1}{q}\sum_j \mathrm{corr}(y_j, \eta_k)^2$、成果指標への事後射影。軸名は決定論合成。

#### (5) `analyze_outcome_associations`（旧 `analyze_linear_drivers` — C3, C5, H2, H6, R2 解決）
- **目的変数とモデル**: 率・件数系の成果（`cvr` 等）はページ水準変換せず、分子・分母を直接扱う **リッジ罰則つきロジスティック回帰に、ページ間のばらつきを見込んだ重みを付けたもの** とする（連続成果は §3.1 の重みによる加重 Ridge）。
  - **重み（N6）**: v2 の「二項 GLM（過分散時は準二項）」は、ページの重みが PV 数に比例する。50,000 PV のページは 50 PV のページの 1,000 倍の重みを持ち、係数は事実上 PV 比例の関連になって §3.1 の `reliability_weighted_pages` と食い違う。準二項は誤差の幅を変えるだけで係数を変えない。そこでページ $i$ の重みを
    $$\omega_i = \frac{n_i}{1 + (n_i - 1)\,\hat\rho}$$
    とする（ベータ二項の分散に対応する Williams の重み）。$\hat\rho$ はページ間の過分散で、重みなしの当てはめの Pearson カイ二乗から積率法で求め、重みを付け直して再当てはめする手順を固定 2 回で打ち切る。$n_i$ が大きいと $\omega_i$ は $1/\hat\rho$ で頭打ちになり、PV の多いページどうしはほぼ等しい重みになる。
  - $\hat\rho \le 0$（過分散なし）の場合は通常の二項の重みに戻し、`overdispersion: 'none'` を返す。
  - 感度として PV 比例（$\omega_i = n_i$）の係数を併記し、符号が変わる係数には `weighting_sensitive` を立てる。
- **因果段統制（H2）**: 関心変数ブロックの段 $k$ に対し、統制ブロック $Z$ には厳密に $k$ 未満の段（例：`T1` 構造の総合関連を見るなら $Z = T_0$ のみ）だけを許可する。`pvs` の統制投入と `exit_rate` のような成果と機械的連動する変数の混入を禁止する。
  - 常に **「総合の関連（$Z = T_0$ のみ）」** と **「媒介条件づけ関連（$Z = T_0 + T_2/T_3$）」** の 2 モデルを並べて差を提示し、合流点・媒介バイアスを可視化する。
- **検証ゲート（C5 & R2）**: 時間分割ではなく **`template_role` 層化・`page_id` グループ化 K 分割 CV** の out-of-sample デビアンス改善（$\Delta D^2_{\text{oos}} > 0.01$ かつ $Z$ のみのベースラインを上回ること）を必須ゲートとし、未達時は係数ランキングを返さず `insufficient_data` とする。検証側のデビアンスも学習側と同じ重み $\omega_i$ で計算する（N6）。
- **公開する係数の総数**: §1.3 第 7 項の上限（同じ成果・同じ行集合で全プリセット合計 $N/2$ 以下）を封印時に検査する。

#### (6) `analyze_change_contrasts`（改修前後 Stacked DiD・変更観測台帳 — H4, Rev.1 改訂 3, R6, N8 解決）
- **事象**: ページ $i$ で `skel_fp` が新指紋へ過半切替した最初の日 $t_i$（`css_fp` のみの変更は別フラグで分類）。
- **窓**: 前窓 $[t_i - g - L,\ t_i - g)$、ギャップ窓 $[t_i - g,\ t_i)$、後窓 $[t_i + w,\ t_i + w + L)$（既定 $L=14$, $w=3$, $g=7$）。事前傾向の検査用に、前々窓 $[t_i - g - 2L,\ t_i - g - L)$ も使う。
- **直前の落ち込み**: $d_i = \bar y_{i,\text{gap}} - \bar y_{i,\text{pre}}$（ギャップ窓と前窓の差）。改修は成績が落ちた直後に行われやすく、何もしなくても元へ戻る分（平均への回帰）が改善に見える。v2 は偽事象を $d$ の三分位で揃えていたが、改修が「落ち込み下位 5%」で起きる場合、その平均は $-2.06\sigma$、下位三分位の平均は $-1.09\sigma$ で、差 $0.97\sigma \times (1 - \text{持続係数})$ が見かけの改善として残る（N8）。そこで $d$ を連続値のまま、対照の選び方・推定式・偽事象の 3 か所すべてで使う。
- **対照**: 同一 `template_role` で $[t_i - g - 2L,\ t_i + w + L]$ に切替が無いページのうち（v2 の $t_i - g - L - w$ から延長。前々窓に切替のある対照が事前傾向の検査を汚すため）、$d$ が事象ページに近い順に 5 ページ以上（許容幅は同じ種別の無改修ページにおける $d$ の標準偏差の 0.5 倍以内。5 ページに満たない事象は `no_comparable_controls` として集計から外し、外した件数を返す）。事象ごとに取り直す Stacked DiD：
  $$\hat\delta_i = (\bar y_{i,\text{post}} - \bar y_{i,\text{pre}}) - \frac{1}{|\mathcal{C}_i|}\sum_{c \in \mathcal{C}_i} (\bar y_{c,\text{post}} - \bar y_{c,\text{pre}})$$
- **落ち込みの残差調整**: 許容幅の中でも $d$ は完全には揃わないので、残りを回帰で引く。
  $$\hat\delta_i^{\text{adj}} = \hat\delta_i - \hat\beta\,\bigl(d_i - \bar d_{\mathcal{C}_i}\bigr)$$
  $\hat\beta$ は、同じ `template_role` の無改修ページ・日（偽の基準日）について「後窓と前窓の差」を「ギャップ窓と前窓の差」に回帰した傾き。両辺が同じ前窓の平均を含むことによる機械的な相関も、無改修ページで同じ形で現れるので $\hat\beta$ に含まれて一緒に引かれる。主たる推定値は $\hat\delta_i^{\text{adj}}$ とし、$\hat\delta_i$ を併記する。
- **変更種別集約**: 時点結合した新旧 CRAWL スナップショットのフラグ差分。単一フラグ集計は「そのフラグだけが変わった事象が 8 件以上」に限り、複数同時変更は差分組み合わせ全体を 1 種別とする。
- **偽改修 1,000 回較正と事前傾向検査（Rev.1 D.3・R6・N8）**:
  - 切替の無いページ・日から、`template_role` が同じで、$d$ が実事象に近いもの（対照と同じ許容幅）を 1,000 件、固定シードで抽出する。三分位での一致は使わない。偽事象にも実事象と同じ対照選び・同じ残差調整を通す。
  - 前窓と前々窓での差の差が偽事象帰無分布の 90% 範囲を外れた種別は `pretrend_violation` として出力抑止する。
  - **多重性**: 変更種別 × 指標の全組み合わせについて、偽事象の帰無分布から p 値を出し、§1.3 第 4 項の封印カタログ全体の BH-FDR に含める（v2 には記載が無かった）。
- **証拠レベル・呼称・還流（D.4 & R6）**:
  - `ev.U1` に従い、較正・事前傾向の両方通過時のみ対照比の観測差を **`observed` 上限**（未達は `inferred`、`proven` 禁止）。
  - 因果誤読を避けるため、外部出力フィールド名は **`observed_post_change_contrast`**（非因果）とし、単一フラグへの原因帰属は `inferred` 上限、成果の見込み件数等の断定値は一切出さない（D-07）。
  - `cookieless` 主体のサイトでは、§1.4(a) に従い事象ごとの $\hat\delta_i$ を返さず、変更種別ごとの集計だけを返す。
  - `HypothesisLedger` へは `source: 'before_after_observed'` で記録（`dataset-builder.ts` で LoRA 教師から除外済み）。

### 3.3 健全な降格梯子（H3 解決）
「弱い証拠ほど下の緩い関所をすり抜けて何らかの結論が出る」構造を廃止する。降格時は**理由・実測値・閾値**を必ず返し、下段へ降りるほど**主張を弱める（強調なし・ランキングなし・区間つき記述のみ）**：
```
[EFA (N>=100 推奨 / 30<=N<100 は記述CI付き)]
   --(KMO < 0.60 or Heywood or φ_0.05 < 0.85)--> [PCA (部分空間主角度 + φ_0.05 >= 0.85)]
   --(N < max(20, 3P) or 安定性未達)-----------> [誤差補正相関 (§3.2(2) の生成による検定 + BH-FDR q < 0.05、偏相関は区間のみ)]
   --(FDR 未達 or N < 15)----------------------> [区間つき記述比較のみ (Hedges g / 四分位差は各群 >= 8、強調表示なし)]
   --(行ゲート未達)----------------------------> [insufficient_data (不足件数と解消条件を明示)]
```

---

## 4. Phase 2 設計：機械学習モデルの対話接続（H1, M1, M2, M7 解決）

### 4.1 配信エッジ木とサーバー専用説明モデルの完全分離（H1 解決）
- `lib/link/ml/foundation/int8-tree-runtime.ts` の 50 KB 整数木は配信の腕選択方策モデル（`chosen_arm_index` 出力、ReLU `dense_layer` あり、被覆件数なし）であり、**説明対象から完全に除外する**。
- ページ要因説明用には、**サーバー専用の勾配ブースティング期待値モデル**（既存の `lp-detector.ts` の `expectation_treeshap` 思想を拡張）をオフラインバッチで学習・管理する。
  - 学習単位：Phase 1 と同一の `(page_id, skel_fp)` 集計行列、同一の `template_role` 層化・`page_id` グループ化 CV。
  - レジストリ状態は `MlModelRegistry` の実列挙（`challenger | champion | rolled_back | excluded_for_deletion`）に完全準拠し、対話ツールは **`champion` 状態かつ校正ゲート通過モデルのみ**を参照する。

### 4.2 4 つの ML 対話ツール（R0 読み取り専用・事前計算または軽量推論のみ）

#### (1) `explain_ml_associations`（旧 `explain_ml_drivers` — H1, N9 解決）
- サーバー専用 `champion` モデルに対し、**相関クラスタ単位（クラスタ内 $|r| > 0.70$ をグルーピング）の介入型（Interventional）SHAP** と **グループ並べ替え重要度（Grouped Permutation Importance）** を併用する。
- **規模ゲート（N9）**: 学習単位はページ行なので、行数 $N \ge 200$ かつ特徴量グループ数 $\le N / 20$ を満たさない場合はモデルを学習せず、§3.2(5) の結果へ降格する（理由と実測値を返す）。
- **当てはまり・安定性の二重ゲート（N9）**:
  1. **当てはまり**: v2 の `ECE` / `AUC` はセッション単位の二値分類用の指標で、ページ行の率・連続値を予測するこのモデルには定義が合わない。`template_role` 層化・`page_id` グループ化 CV の検証側で、(a) デビアンス（連続値は二乗誤差）が「`template_role` だけのベースライン」より 0.02 以上改善し、(b) 予測値に対する実測値の較正の傾きが $[0.8, 1.2]$ に入ること、の両方を要求する。重みは §3.2(5) と同じ $\omega_i$。未達時は説明を自動停止。
  2. **安定性**: 乱数シードだけを変える再学習は、学習設定が決定的なら 5 回とも同じモデルになり、順位の一致は必ず 1 になる。標本の揺れを測るため、**`template_role` 層化・`page_id` 単位の再抽出で $B = 20$ 回**学習し直す。Kendall $\tau$ は順位全体の指標でグループ単位の可否は決められないので、グループごとに「上位 $k$（既定 5）に入った頻度」を数え、**頻度 0.80 以上のグループだけ**を表示する。順位は 5〜95% の区間で返し、単一の順位は返さない。再抽出間の Kendall $\tau$ の中央値は全体の診断値として併記する（0.70 未満なら `ranking_unstable`）。
- 証拠レベルは `inferred` 上限。

#### (2) `inspect_behavior_clusters`（H5-5, M7, H9 解決）
- `lib/link/models/segments/ml-segments.ts`（`centroid_ml` / `density_ml`）の登録済みセグメントを返す。
- 1 セッション極値で決まる `max_distance` / `density_threshold` は非開示（H5-5）。
- **第 2 期間再現の機械定義（M7）**: 呼び出し側申告の真偽値 `outcomeDifferenceReplicatedInSecondPeriod` を廃し、「第 1 期間・第 2 期間の双方で同一符号かつ両方の 95% CI が 0 を含まない」場合にのみシステム側で `outcome_replicated_second_window = true` を発行する。
- クラスタ名は決定論ラベルとし、`SegmentRegistry.name` へ LLM 自由文を保存しない（H9）。

#### (3) `detect_behavioral_anomalies`（M1 解決）
- **アクター照合の粒度修正**: 月粒度の `access_bot_lt` ではなく、日次集計（`v_pub_ai_actor_daily` / 日次ボット集計）を使用する。
- **統計量と多重性**: 曜日・季節性残差に対する **Hotelling $T^2$ の $F$ 分布換算＋自己相関補正** を用い、多重性は **1 日の中のページ間**に対する BH-FDR で制御する（日々届く検定を日をまたいでまとめる BH は、H8 と同じ理由で成り立たない。保証するのは「その日の検知のうち誤報の割合」であり、応答にその旨を明示する）。基準期間の日数が指標数の 3 倍に満たないページは $T^2$ の $F$ 換算が不安定なので、指標ごとの検定へ降格する。日次 PV が少ないページ（日次 `n_pv < 30`）は週次集計またはサイト単位検知へ自動切替する。
- **排他優先分類の廃止**: 計測欠損（`v_loss_ledger_daily` / `degrade_level`）・ボット急増・構造変更（`skel_fp` / `css_fp`）と行動異常は**排他にせず全要因を併記**し、同時発生した実害を隠蔽しない。

#### (4) `query_association_and_prior_bounds`（旧 `simulate_sensitivity_bounds` — M2, Rev.1 改訂 4 解決）
- 直接の単点予測・見込み成果件数は引き続き全面禁止（`DirectOutcomePredictionProhibitedError` / `ProjectedLiftBelowProvenError`）。
- 返却する 3 層（すべて `inferred` 上限・相対幅のみ・LLM 非経由）：
  1. **同時分布支持域チェック（M2）**: 単変量 `[p05, p95]` ではなく、**共変量空間での近傍有効数（重み付き近傍ページ数 $N_{\text{local}} \ge 10$）** で外挿を判定。不足時は `out_of_support` として拒否。
  2. **観測関連の幅**: 近傍ページ群における条件付き関連幅（型名を `observational_association_band` と明示）。
  3. **過去実験の予測区間（Rev.1 改訂 4 / M2）**: 懐疑事前分布の流用を廃止し、§5.3(B) のランダム効果メタ解析による **新実験予測区間** $\hat\mu_c \pm t_{k_c - 2,\,0.975}\sqrt{\hat\tau_c^2 + \mathrm{SE}(\hat\mu_c)^2}$（$k_c \ge 5$ ゲート）のみを提示する。

---

## 5. Phase 3 設計：発見 → 事前登録実験 → 的中実績較正・継続学習の閉ループ

### 5.1 `inferred → proven` 境界の抜け道完全封鎖（C6, H9 解決）
既存コード監査（C6）で判明した実装上の抜け道を以下の通り塞ぐ：

1. **`proven` 検証の一元化**:
   - `evaluateProvenVerdict`（`lib/link/evidence/proven-verdict.ts`）で `integrityStatus === 'unverified'` を明示的な阻止理由に追加する。
   - Phase 3 Step 5 の入力は、必ず **`ResponseEnvelope` 検証（`isPassingProvenPredicate`）を通過し `integrity_status === 'pass'` が確定したレコードのみ**とする。
2. **事前分類ロックのサーバー強制（`classifyChangeSemantics`）**:
   - `first_assignment_at_ms` を**必須引数**に変更し、省略による時刻検査バイパスを物理削除する。
   - `classified_at_ms` は呼び出し側申告を廃し**サーバー時刻で発番**する。
   - `intervention_class` は閉じた zod 列挙へ射影する（未知は `'unclassified'` — H9）。
3. **`HypothesisLedger` の追記専用・永続化とスキーマ拡張**:
   - メモリ上 Map・上書き可能な `recordOutcome` を**追記専用（append-only・永続化）**へ改める。
   - ページ単位仮説を扱えるよう `target_scope`（`site | page_set | section | cluster`）を導入し、`target_sec_fp` / `cluster_id` 必須制約を緩和する。
   - 必須凍結項目：`prereg_hash`, `w1_end`, `analysis_ref_digest`, `lord_allocation_id`, `x_e`（事前登録時の標準化見立て。見立てが無い候補は `null`）, `prediction_source_kind ∈ {cross_sectional, within_page_change, model_importance, none}`（見立ての出所）, `selection_mechanism ∈ {ranked, lottery}`（選び方）, `selection_provenance`（その候補が実験に選ばれる確率 $\pi_e$ と候補母集団の ID）, `predicate`, `integrity_status`, `verdict_label`。
   - v2 は `source_kind` に `exploration_lottery` を並べていたが、抽選は「選び方」であって「見立ての出所」ではない。同じ項目に入れると、順位で選ばれた実験と抽選で選ばれた実験が別の出所として扱われ、§5.3(B) の傾きを識別できない（N5）。2 つの項目に分けた。
   - 時間窓分離：`first_assignment_at_ms > w1_end` を事前登録ロック時に機械検証する。
4. **判定ラベル 7 種 → 台帳 3 種写像表の明文化（C6）**:
   | `proven-verdict.ts` 判定ラベル | `HypothesisLedger` 記録区分 | 備考 |
   | :--- | :--- | :--- |
   | `superior` / `non_inferior` / `equivalent` | 事前登録成功基準と一致すれば `success`、未達なら `failure` | 事前登録時の方向・非劣性マージンに機械照合 |
   | `harmful` | `failure` | 事前登録方向と逆の有意悪化 |
   | `inconclusive` / `futile` / `invalid` | `inconclusive` | 検出力不足・無効は `failure` へ誤分類しない |
5. **LoRA 教師データの純度統一（C6）**:
   - `HypothesisLedger` と `dataset-builder.ts` のソース名を **`randomised_experiment_outcome`** に統一する。
   - LoRA 教師データとして許可する predicate は **`visitor_randomised` / `page_randomised` / `multi_site` のみ**とし、`lab_randomised`・`bandit_replay`・`before_after_observed` は物理除外する。

### 5.2 干渉検出・逐次多重性・探索抽選枠（H7, H8, Rev.1 E.5 解決）
- **スピルオーバー（SUTVA 違反）の事前機械検出（H7）**:
  - `page_randomised` 実験の事前登録前に、直近窓の共訪問行列から「介入ページ群と対照ページ群の双方を閲覧したセッション比率」を算出する。
  - **共訪問率 > 5% なら `page_randomised` を自動拒否**し、共訪問＋内部リンクグラフのコミュニティ単位ランダム化または `visitor_randomised` へ切り替える。
  - **`cookieless` では共訪問率を「観測不能」として扱う（N1）**: `cookieless` では訪問者もセッションもつなげないので（`allocator.ts` の T1、`pre-llm-filter.ts` は同モードで `v_pub_funnel_agg` を拒否）、共訪問行列は作れない。これを 0% と読むと関所が素通しになる。`cookieless` 主体のサイトでは共訪問率を `covisit_unobservable` とし、ページ単位の `page_randomised` を**既定で拒否**する。代替の `visitor_randomised` も同じ理由で使えない。許可するのは、CRAWL の内部リンクグラフだけで作ったページ群（コミュニティ）を割付単位とする無作為化に限る。その場合、判定の解析単位はページ群とし（ページを独立な標本として数えない）、既存の「3 波・6 対以上」の条件はページ群の数に対して課す。タブ単位の識別子がある場合に計算できるタブ内の共訪問率は下限でしかないが、それだけで 5% を超えるなら同じく拒否する。
  - `page_randomised` で許可する主要成果は**ページ内で完結する指標（到達・ページ内クリック・離脱）に限定**し、判定時にはサイト合計成果の保存チェック（カニバリゼーション監視）を自動実行する。
- **逐次多重性管理の一本化（H8）**:
  - 逐次実験に対する BH 法の適用を廃止し、既存の **`lib/link/evidence/experiment-engine.ts` の二重台帳 LORD++** に一本化する。`HypothesisLedger` は LORD++ の割当 ID（`lord_allocation_id`）と消費アルファを参照保持し、判定関数の `alpha` 呼び出し側申告を廃止する。
- **探索抽選枠（H7 & Rev.1 E.5）**:
  - 実験枠の一定割合（既定 20%）を無作為抽選に充てる。**抽選の母集団は、各出所（`cross_sectional` / `within_page_change` / `model_importance`）の候補全体とし、順位の低い候補も含める**（N5）。抽選で選ばれた候補も、その出所の見立て $x_e$ と `prediction_source_kind` を保持する。v2 のように「観測順位と無関係な候補（`lp-detector.ts` の 5 生成器等）」だけから引くと、その候補には Phase 1/2 の見立てが無いので、較正には 1 件も寄与しない。
  - 見立てを持たない候補（`lp-detector.ts` の生成器など）も母集団に入れてよいが、`prediction_source_kind: 'none'` として §5.3(B) のメタ解析にだけ使い、較正の回帰には入れない。
  - 各候補が実験に選ばれる確率 $\pi_e$（順位枠で確定採用なら 1、それ以外は抽選確率）を `selection_provenance` に凍結記録する。母集団の全候補で $\pi_e > 0$ であることを事前登録時に機械検査する。これにより、順位上位だけに偏った標本でも、$1/\pi_e$ の重みで母集団全体についての傾き $b$ を推定できる。
- **的中率の誠実な表示（H7）**:
  - `HypothesisLedger` の的中率は、「決着件数分母」だけでなく **「事前登録全件（`inconclusive` 含む）を分母にした率」** を必ず併記する。

### 5.3 検証済み知識の 3 還流先（M6 & Rev.1 改訂 4 解決）
旧設計の「Step 5(B) 特徴量自動審査への実験結果還流」は予測損失基準（`contracts.ts`）と因果効果の範疇混同にあたるため**削除**し（M6）、以下の 3 系統へ整理する：

```
[Step 4: Causal Verdict (isPassingProvenPredicate && integrity === 'pass')]
   ├── (A) 構造化ナレッジ（HypothesisLedger：構造化事実のみ、LLM 自由文禁止）
   ├── (B) 観測見立ての的中実績・メタ解析較正（Rev.1 改訂 4：全健全実験の (ŷ_e, s_e) を使用）
   └── (C) LLM 継続学習 LoRA（STRICTLY visitor/page/multi_site の randomised_experiment_outcome のみ）
```

#### (B) 観測見立ての的中実績・メタ解析較正（Rev.1 改訂 4）
- **対象**: `visitor_randomised` / `page_randomised` / `multi_site` かつ `integrity_status === 'pass'` の全実験（**`inconclusive` を除外せず全件投入**し、決着選別バイアスを防ぐ）。
- **種別ごとのランダム効果メタ解析**: 実験の対数相対比 $\hat y_e$ と標準誤差 $s_e$ に対し、$\hat y_e \sim N(\mu_c, \tau_c^2 + s_e^2)$ の異質性分散 $\tau_c^2$ を **Paule–Mandel 法** で推定する。
  - 変更種別 $c$ の新実験に対する予測区間：
    $$\hat\mu_c \pm t_{k_c - 2,\,0.975}\ \sqrt{\hat\tau_c^2 + \mathrm{SE}(\hat\mu_c)^2}$$
  - ゲート：$k_c \ge 5$（未達は全種別統合へフォールバック、それも $k < 5$ なら非表示）。
  - 用途：① Step 2 の**必要標本数・MDE 計算**（選択後で過大な Phase 1 係数の代わりに使用 — H7 解決）、② §4.2(4) `query_association_and_prior_bounds` の第 3 層。
- **出所別の見立て較正（N5）**: 出所 `prediction_source_kind` ごとに（`none` を除く）、重み $\dfrac{1}{\pi_e\,(\hat\tau^2 + s_e^2)}$ の線形回帰 $\hat y_e = a + b\,x_e$ を当てはめ、傾き $b$・符号一致率（Wilson 95% CI）・順位相関を算出する。$\pi_e$ は §5.2 の選択確率で、順位で選ばれた実験と抽選で選ばれた実験を同じ回帰に入れる。
  - 符号一致率は、未決着を含む全実験の点推定 $\hat y_e$ の符号と $x_e$ の符号で数える（決着した実験だけで数えると選別になる）。
  - 公開ゲート（テナント内のみ、3 条件すべて）：
    1. 健全な実験（`integrity_status === 'pass'`）が **30 件以上**。v2 の「決着 30 件以上」は、同じ節の「未決着も全件投入」と食い違うので、決着かどうかを問わない件数に改めた。
    2. そのうち抽選で選ばれた実験が **10 件以上**。
    3. 実験に入った $x_e$ の標準偏差が、候補母集団の $x_e$ の標準偏差の **0.5 倍以上**（順位上位だけに固まっていないことの検査）。
  - ゲート通過時のみ Phase 1/2 の応答へ `track_record: { prediction_source_kind, k, k_lottery, sign_agreement, wilson, slope, slope_ci }` を添付し、未達時は `not_available` と不足している条件を返す。

---

## 6. 契約・スキーマ・既存コード改修一覧（G 節統合）

| 区分 | 対象ファイル・スキーマ | 変更内容 |
| :--- | :--- | :--- |
| **正準スキーマ** | `packages/contract/schema/canonical.ts`（自動生成で `001_clickhouse_v2.sql` 更新） | `rollup_page_feature_daily`（`ReplacingMergeTree(build_seq)`・`core`/`vitals` 分離）、`rollup_page_window_units`（訪問者をまとまりとした誤差計算用の列・`active_days`・`tab_units` を含む — N1 / N4）、`analysis_precomputed_artifacts`、`dim_pages.template_role` & 有効期間を追加 |
| **解析指標台帳** | `lib/link/analytics-multivariate/metric-ledger.ts`（新設） | `def_ver`・`scale_kind`・`causal_tier`・`missingness_block`・固定 PV 変換・開示許可リスト整合を定義 |
| **応答契約** | `packages/contract/response/types.ts`, `lib/link/ask/types.ts` | `analysis_unit`（`page_between` / `pv_within_page` / `page_change_event` / `experiment_meta`）、指標・種別ステータス拡張（`low_reliability`, `pretrend_violation`, `out_of_support`）、無次元数値単位（相関係数・負荷量・正準相関・ICC・対数相対比）、`AskPlan` の行列ツール対応（M7）、`EvidenceRef.exploratory_query_count` と `EvidenceRef.family_size`、`k_basis` / `unit_basis` ラベル、ステータス `covisit_unobservable` / `single_window_only` / `no_comparable_controls` / `prereg_basis_shifted` を追加 |
| **サーフェス・ツール** | `lib/link/surface/openapi.ts`, `lib/link/ask/ask-service.ts` | R0 読み取り専用ツール追加：`analyze_within_between`, `analyze_correlation_matrix`, `analyze_pca`, `analyze_factor_analysis`, `analyze_structure_behavior`, `analyze_outcome_associations`, `analyze_change_contrasts`, `explain_ml_associations`, `inspect_behavior_clusters`, `detect_behavioral_anomalies`, `query_association_and_prior_bounds` |
| **既存安全機構の改修** | `lib/link/evidence/proven-verdict.ts` | `integrityStatus === 'unverified'` の阻止理由追加（C6） |
| **既存安全機構の改修** | `lib/link/ml/llm/tasks.ts` & `lib/link/ml/finetune/dataset-builder.ts` | `HypothesisLedger` 追記専用・必須項目・7→3 写像・ソース名 `randomised_experiment_outcome` 統一・`prediction_source_kind` と `selection_mechanism` の分離（N5）・`classifyChangeSemantics` の `first_assignment_at_ms` 必須化＆サーバー時刻発番＆閉じた列挙（C6, H9） |
| **既存安全機構の改修** | `lib/link/ask/pre-llm-filter.ts` & `lib/link/ml/llm/number-verifier.ts` | 構造化スロット検証導入・`verifyAnswerNumericReferences` の負符号修正・ガード状態永続化（C4, H5） |
| **既存安全機構の改修** | `lib/link/models/segments/ml-segments.ts` | `max_distance` 非開示・第 2 期間再現のシステム自動算出・決定論ラベル化（H5, H9, M7） |
| **既存安全機構の改修** | `packages/contract/ledgers/` | `UNKNOWABLES_LEDGER` へ心理状態・購買意欲・ユーザー意図を追加（H6）。`mechanism_class` 列挙との突き合わせテストを追加 |
| **既存安全機構の改修** | `lib/link/rollout/page-rollout.ts` | 共訪問率ゲートの追加、`cookieless` での `covisit_unobservable` と既定拒否、ページ群単位の割付と解析単位（H7, N1） |
| **既存経路の改修** | `/api/chat` のツールアダプタ（`lib/llm/anthropic.ts` 経由の経路） | 数値入りの描画部品を利用者へ直接返し、外部モデルには参照 ID と数字なしスロットだけを渡す。外部モデル出力の数字トークン検査（N7） |

---

## 7. 既定値とトレードオフ（H 節更新）

| 項目 | 既定値 | 変更した場合の影響 |
| :--- | :--- | :--- |
| 構造指紋 | `skel_fp`（`css_fp` は変更フラグ扱い） | `css_fp` をキーに含めると見た目変更だけで行が分裂し有効行数が減少する |
| 誤差共分散 $V_i$ | 識別子あり：訪問者をまとまりとした $V_i^{\text{unit}}$（感度 $C_i / n_i$ 併記）／`cookieless`：$d \cdot C_i / n_i$ を $d \in \{1, 4, 16\}$（仮定 `d_assumed = 4`） | `d_assumed` を小さくすると誤差補正が弱まり、大きくすると補正過多で `psd_clip_share` が増える。`cookieless` では正しい値をデータから確かめられない |
| `cookieless` の開示 | `n_pv >= 200` かつ `active_days >= 10`、ページ単位の値は返さない | ページ単位の値を返す設定にすると、少人数のページの行動が個別に見える |
| 固定窓グリッド | ISO 週境界の 4 週 / 8 週 / 13 週 | 短い窓を追加すると `rollup_page_window_units` の封印負荷と差分余地が増える |
| 改修前後 DiD 窓 | $L = 14$ 日・$w = 3$ 日・$g = 7$ 日 | 週次周期 2 周を含む最小値。低トラフィックサイトでは $L = 28$ への延長を検討 |
| ゲート慣行値 | 信頼性 $R_j \ge 0.50$、共訪問率 `<= 5%`、`psd_clip_share <= 0.10`、上位 5 入り頻度 `>= 0.80`、対照の許容幅 0.5 SD、係数総数 `<= N/2` | いずれも §8 の合成データ検証で妥当性を実測確認・調整する |

---

## 8. 合成データ検証基準（実装前必須ゲート — I 節＋R1/R2/R4 追加）

実データへ適用する前に、真値が既知の合成データ生成スクリプト＋Jest 検証スイートで**以下 14 項目すべてを合格**させることを実装着手・本番昇格の必須条件とする。

1. **誤差補正つきページ間共分散（改訂 1）**: 真の相関行列に対し 50〜5,000 PV の二項・対数正規標本誤差を乗せ、$N \in \{30, 60, 200\}$ で補正後推定誤差が未補正より小さく、ページクラスターブートストラップ 90% 区間の被覆率が `>= 0.85`。同一訪問者の複数 PV 混入時に、$V_i^{\text{unit}}$ による区間が被覆率を保つこと。また Step 1 で $\hat\tau_j^2 \le 0$ の純ノイズ指標を混ぜてもゼロ除算せず `low_reliability` 除外されること（R5）。
2. **`cookieless` 二系統と非ランダム欠損 LCP（R1・R4）**: `units_identified = 0` の全 `cookieless` サイトで `n_pv >= 200`・`active_days >= 10` の行が採用され、$d \in \{1, 4, 16\}$ の 3 通りが正常動作して 0 行停止しないこと。ページ単位の値が応答に 1 件も含まれないこと。また Safari 相当 30% の非ランダム欠損 LCP を混ぜた場合、完全ケース分離（`core` / `vitals`）により共分散行列の非正定値爆発（`|r| > 1`）が起きないこと。
3. **ページ内／ページ間分離（改訂 2）**: ページ内とページ間で符号が逆の真値で `sign_reversal` が高率に検出され、両方 0 の帰無条件で偽陽性率が `<= 5%`。
4. **改修前後 Stacked DiD（改訂 3・R6）**: 真の効果 0 で「直前成績悪化ページほど改修される」選択バイアスを入れた条件で、未較正では偽陽性が出る一方、落ち込み $d$ の連続値での対照選び・残差調整・1,000 回偽改修較正＋事前傾向検査により偽陽性率が `<= 5%` に収まり、真の効果ありで検出できること。
5. **メタ解析と観測見立て較正（改訂 4）**: 真の $(\mu_c, \tau_c)$ 下で $k \in \{5, 10, 30\}$ の予測区間被覆率が `>= 0.90`。観測順位上位のみ実験した場合は傾き $b$ が識別不能になり、各出所の候補全体から引く 20% 抽選枠と $1/\pi_e$ の重みで回復すること。抽選枠を別の出所として記録した場合（v2 の定義）には回復しないこと。
6. **構造 → 行動 Ridge CCA（改訂 5・R2）**: 4 つの `template_role`（うち 1 種別が全体の 60% を占める不均衡構成）で真の構造→行動軸を 1 本置き、`template_role` 層化・`page_id` グループ化 CV が正常収束すること（$N = 40, 80$）。層内並べ替え検定の帰無偽陽性率が `<= 5%`、二値フラグに 10% 誤分類を入れた際の減衰挙動が想定どおりであること。
7. **構造化スロット検証・意味ラベル・プロンプト注入（C4・H6・H9）**: 負荷量 125 値中の符号反転・未接地数値・`UNKNOWABLES_LEDGER` 語彙（心理・購買意欲・熟読）・ページ本文経由の指示注入が 100% 遮断されること。
8. **`proven` 境界・スピルオーバー・削除伝播（C6・H7・BlindSpot 1）**: `integrityStatus === 'unverified'` / `lab_randomised` / `before_after_observed` が LoRA 学習データに 0 件しか入らないこと、共訪問率 6% の合成サイトで `page_randomised` が自動拒否されること、削除要求による `build_seq` 更新で旧キャッシュが失効し `TombstonedEvidenceRef` になること。

9. **誤差が相関する指標での相関検定（N2）**: ページ内の誤差に相関 0.6、ページ間の真の相関 0 の条件で、§3.2(2) の生成による検定の偽陽性率が `<= 5%`。同じ条件で v2 の行入れ替え検定が 5% を大きく超えることも対照として確認する。封印カタログ全体の BH-FDR について、指標どうしが相関する条件で実現 FDR が `<= 0.05` であること。
10. **低率の指標（N3）**: ページの成果率が 1〜3% に散り、各ページ 2,000 PV の条件で、その指標が除外されず $R_j \ge 0.50$ で採用されること。50 PV では `low_reliability` で除外されること。
11. **訪問の集中（N4）**: 1 人が訪問の 9 割を占めるページを 2 割混ぜた条件で、$V_i^{\text{unit}}$ による 90% 区間の被覆率が `>= 0.85`。同じ条件で「人数で割る」v2 の式は被覆率が下がることを対照として確認する。
12. **PV の偏り（N6）**: 1 ページが全 PV の 6 割を占める条件で、そのページを除いたときの係数の符号と順位が保たれること（重み $\omega_i$）。PV 比例の重みでは入れ替わることを対照として確認する。
13. **落ち込みの裾での選択（N8）**: 真の効果 0 で「落ち込み下位 5% だけが改修される」条件で、$\hat\delta_i^{\text{adj}}$ の偽陽性率が `<= 5%`。三分位合わせ（v2 の定義）では超えることを対照として確認する。
14. **外部チャット経路と `cookieless` の関所（N1・N7）**: 外部モデルへ渡る入力に数値が 0 件であること。外部モデル出力に数字トークンを混ぜた場合に文が捨てられること。`cookieless` の合成サイトで `page_randomised` が `covisit_unobservable` で拒否され、ページ群単位の割付だけが通ること。

---

## 9. 全レビュー指摘トレーサビリティ表（全 49 項目）

| ID | 指摘・提案の要旨 | 本設計書 v2 での解決箇所 |
| :--- | :--- | :--- |
| **C1** | 入力表・列が正準スキーマ不在（`struct_fp` 等） | §2.1 解析指標台帳・§2.2 `rollup_page_feature_daily`（`skel_fp`）/`rollup_page_window_units`/`dim_pages.template_role` |
| **C2** | 低率指標で EB 縮約不発・logit `-9.21` 貼り付き | §3.1 ページ水準 logit・EB 縮約相関を廃止、PV 単位変換＋誤差補正共分散へ置換 |
| **C3** | 縮約×対数重みの二重歪み・感度チェック不発 | §3.1 測定誤差補正＋2 段信頼度重み＋均等対 PV 比例感度チェック・§3.2(5) リッジ二項 GLM |
| **C4** | `verifyExplanationNumbers` が多変量で破綻・負符号欠落 | §1.1 LLM 数値記述禁止（構造化スロット方式）＋`verifyAnswerNumericReferences` 改修 |
| **C5** | 時間分割再現がページ間独立標本でない | §3.2(2)(5) 層化・ページグループ化 K 分割 CV 必須化＋`within_page_noise_robust` 改名 |
| **C6** | `inferred → proven` 境界の実装上の抜け道 7 点 | §5.1 エンベロープ検証一元化・追記専用台帳・7→3 写像表・`first_assignment_at_ms` 必須・ソース名統一・predicate 限定 |
| **H1** | 50 KB エッジ木は方策モデルで TreeSHAP 対象外 | §4.1 サーバー専用説明モデル完全分離・§4.2(1) 相関グループ介入型 SHAP＋ページ単位の再抽出による上位入り頻度（N9 で改訂） |
| **H2** | 統制ブロック $Z$ の合流点（`pvs`）・媒介変数混入 | §2.1 `causal_tier`（`T0..T4`）・`pvs` 重み専用化・§3.2(5) $k$ 未満統制＆総合/直接 2 モデル併記 |
| **H3** | 小標本経験則・Heywood p-hacking・緩い降格梯子 | §3.2(3) Bartlett 依存廃止・Heywood 即 PCA・部分空間主角度＆$\phi_{0.05} \ge 0.85$・§3.3 記述専用降格 |
| **H4** | 支配的 `struct_fp < 0.80` 除外の成果依存打ち切り | §2.2(3) 時点結合＋§3.1 改修前後両行保持＆ページ単位クラスター抽出＋§3.2(6) Stacked DiD 活用 |
| **H5** | 回帰係数再構成・窓差分・分子 1〜9・外部 chat・`max_distance` | §1.3 固定週グリッド事前計算・許可リスト統一・分子 k ゲート・丸め＆永続ガード・chat は数値を外部モデルに渡さない方式（N7 で改訂）・§4.2(2) `max_distance` 削除 |
| **H6** | 観測不能台帳の抜け道・因子名捏造・`drivers` 呼称 | §1.2 決定論軸名・閉じた語彙・台帳へ心理項目追加・ツール名 `associations` 化 |
| **H7** | `page_randomised` 干渉未検出・探索不足・的中率分母 | §5.2 共訪問率 <= 5% ゲート・ページ内成果限定・サイト合計保存・20% 探索抽選枠・全件分母併記 |
| **H8** | 逐次実験に BH 不可・LORD++ と二重管理 | §5.2 既存 `experiment-engine.ts` LORD++ へ一本化・§3.2(2) 誤差を残した生成による p 値＋封印カタログ全体の BH-FDR（N2 で改訂） |
| **H9** | LLM 自由文の保存による保存型プロンプト注入 | §1.2 閉じた zod 列挙（`unclassified`）・台帳/セグメント名/RAG への LLM 文章保存禁止 |
| **M1** | `access_bot_lt` 月粒度・誤報過多・排他分類隠蔽 | §4.2(3) 日次アクター集計・Hotelling $T^2$ $F$ 換算＋FDR・全要因併記 |
| **M2** | 単変量支持域・懐疑事前分布の予測区間流用 | §4.2(4) 共変量近傍有効数チェック・§5.3(B) メタ解析予測区間へ置換 |
| **M3** | 小標本 Winsorize 無効・Rank-Gauss 自由度・欠損偏り | §2.1 固定変換一意化・`pvs` 重み専用・§2.2(1) 欠損率補助変数化 |
| **M4** | 低有病率二値フラグの重心不安定 | §3.2(4) 有病率ゲート $\min(n_1, n_0) \ge 8$ ＋ Hedges g 区間 |
| **M5** | オンライン 50 ms 計算予算の破綻 | §2.2(4) 封印バッチ事前計算＋キャッシュ読み出し専用化 |
| **M6** | 実験判定の特徴量自動審査（予測損失基準）への混同還流 | §5.3 旧 Step 5(B) を削除し範疇分離 |
| **M7** | 契約列挙・`AskPlan` 行列対応・第 2 期間再現定義の不足 | §4.2(2) 再現の機械定義・§6 応答列挙および `AskPlan` 拡張 |
| **盲点 1** | 削除要求の解析キャッシュ・台帳・モデルへの伝播 | §1.3(6) `build_seq` 失効・`TombstonedEvidenceRef`・`excluded_for_deletion` |
| **盲点 2** | `cookieless`（`tel.U13`）と人数ゲート不整合 | §1.4 開示ゲートと誤差計算の分離（N1・N4 で改訂） |
| **盲点 3** | ページ非独立（テンプレート・回遊） | §3.1・§3.2 `template_role` 層化・`page_id` クラスターブートストラップ＆並べ替え |
| **盲点 4** | 推定対象（ページ均等 vs PV 比例）の未定義 | §3.1 `estimand: 'reliability_weighted_pages'` 明記＋均等 vs PV 比例感度 |
| **盲点 5** | 人間側のプリセット／窓探索試行（研究者自由度） | §1.3(4) `EvidenceRef.exploratory_query_count` 永続刻印 |
| **盲点 6** | 生態学的誤謬警告の定型化・空文化 | §3.2(1) `sign_reversal` 検出ペアへの動的発火 |
| **Rev.1 A / 1〜5** | 十分統計量ロールアップ・誤差補正・内/間分離・Stacked DiD・メタ解析較正・Ridge CCA | §2・§3.1・§3.2(1)(4)(6)・§5.3(B) へ全面統合 |
| **R1** | `cookieless` で `units_lb = 1` となり全行停止・誤差爆発 | §1.4（`n_pv >= 200`・`active_days >= 10`・$d \in \{1,4,16\}$ の感度。N1・N4 で改訂）・§8(2) 検証 |
| **R2** | Ridge CCA（F.2）の `template_role` GroupKFold 破綻 | §3.2(4)(5) `template_role` 層化・`page_id` グループ化 K 分割 CV へ修正・§8(6) 検証 |
| **R3** | ClickHouse `ReplacingMergeTree` と `SimpleAggregateFunction` 矛盾 | §2.2(1) 通常列 / `Array(Float64)` + `argMax(..., build_seq)` へ統一 |
| **R4** | 欠損 LCP のペアワイズ平均ズレによる Cauchy–Schwarz 破綻 | §2.2(1) `core_always_present` / `vitals_observed_subset` 完全ケース分離・§8(2) 検証 |
| **R5** | 2 段信頼度重み Step 1 の $\hat\tau_j^2 \le 0$ ゼロ除算・推定対象記述ズレ | §3.1 事前フィルタ順固定・`reliability_weighted_pages` 明記・§8(1) 検証 |
| **R6** | 偽改修マッチング窓の曖昧さ・`observed` 効果呼称の因果誤読 | §3.2(6) ギャップ窓基準（N8 で連続値の合わせ込みに改訂）・`observed_post_change_contrast` 改名・§8(4) 検証 |
| **N1** | `cookieless` で人数の関所と干渉の関所が素通し | §1.4(a) 開示ゲートの分離とページ単位の値の非開示・§5.2 `covisit_unobservable` と既定拒否・§8(14) 検証 |
| **N2** | 層内の行入れ替え検定が誤差補正つき相関の帰無分布として偏る | §3.2(2) 誤差を残した生成による帰無分布（10,000 回）・偏相関は区間のみ・§3.2(4) 構造側だけの入れ替え・§8(9) 検証 |
| **N3** | ICC 0.05 の関所が低率の指標をすべて落とす | §3.1・§3.2(1)(3)(4) ICC による除外を廃止し信頼性 $R_j$ のみで判定・§8(10) 検証 |
| **N4** | 人数で割る誤差計算は訪問の集中で保守側にならない | §1.4(b) 訪問者をまとまりとした $V_i^{\text{unit}}$・§2.2(2) 列追加・§8(11) 検証 |
| **N5** | 抽選枠が別の出所として定義され較正の傾きを識別できない | §5.1 第 3 項 出所と選び方の分離・§5.2 候補全体からの抽選と $\pi_e$・§5.3(B) $1/\pi_e$ 重みとゲート 3 条件・§8(5) 検証 |
| **N6** | 二項 GLM が PV の多いページに支配される | §3.2(5) 頭打ちになる重み $\omega_i$ と感度併記・§8(12) 検証 |
| **N7** | 外部チャット経路で数値の再記述が復活する | §1.3 第 5 項 描画部品の直接返却と数字なしスロット・§8(14) 検証 |
| **N8** | 偽改修の三分位合わせでは平均への回帰が残る | §3.2(6) 落ち込みの連続値での対照選び・残差調整・対照期間の延長・多重性補正・§8(13) 検証 |
| **N9** | 説明モデルの関所の定義が合わない・再学習が揺れを測らない | §4.2(1) 規模ゲート・検証側の当てはまりと較正の傾き・ページ単位の再抽出と上位入り頻度 |
| **再レビュー補足** | スロットの判定規則・削除と事前登録・封印カタログの多重性と重なる窓・係数の総数・構造側の欠損・異常検知の多重性 | §1.1・§1.3 第 4・6・7 項・§2.2(3)・§4.2(3) |

**v2.1 で数えた項目**: C 6・H 9・M 7・盲点 6・Rev.1 6（A と改訂 1〜5）・R 6・N 9 の計 49 項目（v2 の「全 39 項目」は、当時の合計 40 の数え違い）。「再レビュー補足」は番号を振っていないので合計に含めていない。
