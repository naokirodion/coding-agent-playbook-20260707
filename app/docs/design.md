# 詳細設計: ワンタップ実データ診断 MVP

本書は [one-pager.md](../one-pager.md)（事業ブリーフ）を入力とした **MVP の詳細設計**。実装が着手できる技術仕様へ落とす。

本 MVP は **ブラウザ完結の SPA** とする: backend も AWS も持たず、診断計算・サンプルデータ生成・外部連携のモックをすべてフロント（ブラウザ）内で完結させる。one-pager の「MVP スコープ（開発1日）」＝「診断エンジン」＋「同意フローのモック」を最短で成立させ、デモ画面をそのまま事業提案の説得材料にすることを狙う。実 API 接続・本番基盤は本番フェーズ（範囲外、§10）とし、その差し替え点を本書で明示する。

## 1. スコープ

one-pager の「MVP スコープ（開発1日）」を技術仕様化する。

| 区分 | 内容 |
|------|------|
| 作る | 診断エンジン（30分値 × 市場価格の料金計算 + 過去12ヶ月バックテストの月次グラフ）/ 同意フローのモック（電話番号 → SMS認証 → データ提供同意 → 取得中 → 診断結果 → 申込 → 完了）/ プレフィル申込フォーム。すべて単一の React SPA に収める |
| モック | SMS 認証・スマートメーター30分値・契約マスタ・市場価格を **ブラウザ内のモックモジュール**が擬似する（サーバなし）。SMS は固定コードで通す |
| 範囲外 | backend / API サーバ・AWS などのデプロイ基盤・電力データ管理協会への加入・実 API 接続・実 SMS 送信・申込の永続化/送信・認証/認可基盤・DB |

## 2. アーキテクチャ全体像

サーバを持たないため、全レイヤーがブラウザ内にある。step machine が UI を進め、各 step は診断エンジンとモックモジュールを直接呼ぶ。

```mermaid
flowchart TB
    subgraph browser["ブラウザ（Vite React SPA）"]
        direction TB
        app["App（useReducer の step machine）"]
        steps["steps/*（画面ごとのコンポーネント）"]
        chart["components/DiffChart（Recharts）"]
        engine["lib/diagnosis（純関数の診断エンジン）"]
        mock["lib/mock（30分値/市場価格/契約を決定的生成）"]
        plans["lib/plans（現行/市場連動プランの定数）"]

        app --> steps
        steps --> chart
        steps --> mock
        steps --> engine
        engine --> plans
    end

    real["本番フェーズ: 実 API（協会 / JEPX / SMS）"]

    mock -. 本番フェーズで差し替え .-> real
```

データの流れ: step が進むと `lib/mock` が 30分値・市場価格・契約マスタを決定的に生成 → `lib/diagnosis` が `lib/plans` の定数と突き合わせて月次バックテストを計算 → 結果を `result` step が Recharts で描画する。frontend の外に計算はない（サーバがない）。

**本番境界（seam）**: MVP は `lib/mock` の生成関数を各 step から直接呼ぶ。本番フェーズでは、この `lib/mock` 呼び出しを**新設する BFF（backend）経由の fetch** に差し替える（ブラウザから協会/JEPX/SMS の実 API を直接叩くことは資格情報秘匿・CORS の観点で不可 — §10）。MVP ではアダプタ抽象を挟まず割り切るため、差し替え時は呼び出し箇所を書き換える前提とし、`lib/mock` の関数シグネチャを「後で実装が置き換わる境界」として意識して設計する。

## 3. 技術スタック（2026-07 時点で最新安定版を想定）

| 層 | 採用 | 備考 |
|----|------|------|
| ビルド/dev | **Vite 8.x**（Rolldown ベース）+ `@vitejs/plugin-react` | 単一 SPA。dev server + `vite build` で静的資産を出すだけ |
| UI | **React 19.x** + **TypeScript** | step machine は `useReducer`。`"strict": true` |
| チャート | **Recharts 3.x** | 宣言的 SVG。月次12点の棒グラフ（現行 vs 市場連動）に最適 |
| テスト | **Vitest** | 診断エンジン（純関数）と生成関数（決定性）を単体テスト |

**バージョンの扱い**: 上表は設計時点（2026-07）の **baseline（採用する major/minor）**で、これを契約とする。実装着手時に行うのは「同 major 内の最新 patch/minor を確認して lockfile に exact 固定する」ことであり、**major を勝手に上げない**（上げる場合は本書を更新して差分を明示）。

## 4. リポジトリ構成

backend / mock サーバを持たないため monorepo（npm workspaces）にはせず、**単一 Vite パッケージ**とする。内部をモジュール分割し、診断エンジンと生成ロジックを UI から独立させてテスト可能にする。

```
app/
  docs/design.md          # 本書
  one-pager.md            # 入力の事業ブリーフ
  index.html
  package.json
  tsconfig.json
  vite.config.ts
  src/
    main.tsx              # エントリ
    App.tsx               # step machine（useReducer）+ 全 step の束ね
    lib/
      types.ts            # ドメイン型（§5）
      rng.ts              # seeded PRNG（mulberry32 相当、§7）
      mock.ts             # 30分値/市場価格/契約マスタの決定的生成（§7）
      plans.ts            # 現行/市場連動プランの定数（§5）
      diagnosis.ts        # 診断エンジン（純関数、§6）
    steps/
      PhoneStep.tsx
      SmsStep.tsx
      ConsentStep.tsx
      FetchingStep.tsx
      ResultStep.tsx
      ApplicationStep.tsx
      DoneStep.tsx
    components/
      Stepper.tsx         # 進捗インジケータ
      DiffChart.tsx       # Recharts の月次バックテスト棒グラフ
    styles.css
  test/
    diagnosis.test.ts     # 診断エンジンの計算検証
    mock.test.ts          # 生成の決定性（同 seed で同結果）
```

`lib/` 配下は React 非依存の純 TS にし、`src/steps` / `src/components`（React）から呼ぶ。これにより計算ロジックを UI と切り離してテストできる。

## 5. ドメインモデル / データモデル（src/lib/types.ts）

```ts
// 30分値（スマートメーターの計量値、1コマ = 30分）
interface ConsumptionReading {
  ts: string;        // ISO8601。コマ開始時刻（例 2025-07-01T13:30:00+09:00）
  kwh: number;       // そのコマの消費電力量 [kWh]
}

// 市場スポット価格（JEPX 相当、30分コマ単位）
interface MarketPrice {
  ts: string;        // ConsumptionReading.ts と1対1
  yenPerKwh: number; // そのコマの市場価格（エリアプライス）[円/kWh]
}

// 現行プラン（従量電灯B 相当）
interface CurrentPlan {
  name: string;
  basicYenPerMonth: number;  // 基本料金（契約アンペアで決まる固定額）[円/月]
  energyYenPerKwh: number;   // 従量単価（MVP は段階を畳んだ実効単価の固定値）[円/kWh]
}

// 市場連動プラン
interface MarketPlan {
  name: string;
  basicYenPerMonth: number;  // 基本料金 [円/月]
  marginYenPerKwh: number;   // 市場価格に上乗せするマージン [円/kWh]
}

// 契約マスタ（申込フォームのプレフィル用、制度経由で取得される想定）
interface ContractInfo {
  holderName: string;        // 契約名義
  contractAmpere: number;    // 契約電力 [A]
  supplyPointId: string;     // 供給地点特定番号（モック値）
  address: string;
}
```

**月境界・タイムゾーン**: すべて JST（+09:00）で扱う。月の帰属はコマ開始時刻の年月で決める。サンプルは**固定窓の12ヶ月（2025-06 〜 2026-05）**で生成する（実行日に依存させず再現性を保ちつつ、**未来日のコマを含めない** = 設計時点 2026-07 で進行中の月を窓に入れると "過去実績" の主張が崩れるため、最終完了月までで切る）。窓を更新する場合も「最終完了月まで」の原則を守る。

**プランの取得元**: `CurrentPlan` / `MarketPlan` は外部データからは取得しない（スマートメーターの 30分値や契約マスタには「現行の料金単価」が含まれないため）。MVP では両者を **`src/lib/plans.ts` の定数**として持つ:
- `CurrentPlan` = **想定する典型的な従量電灯B**（基本料金・実効従量単価を固定値で仮置き。本来はユーザー入力 or 現行明細から取るが MVP では代表値で割り切る）
- `MarketPlan` = **提供する市場連動商品**（基本料金・マージンは自社商品の定義値）

診断は「mock が生成した 30分値・市場価格・契約マスタ」＋「plans の定数」を入力にエンジンを実行する。`ContractInfo` は申込プレフィル用で、料金計算の入力には使わない（契約電力＝アンペアは将来の基本料金推定に使えるが MVP では `CurrentPlan.basicYenPerMonth` の固定値を採用）。

**表示上の整合（重要）**: one-pager は「現行契約との料金差」と言うが、MVP の比較対象は上記の**想定現行プラン（代表値）**であり、ユーザー本人の現行契約単価ではない。画面文言はこれを偽らない — 比較は「想定現行プラン（従量電灯B相当）との比較」と表記し、結果画面に「※現行料金は従量電灯B相当の想定プランによる試算です」の注記を必ず置く（§8）。本人の現行単価での正確な差額は、現行単価の取得（ユーザー入力 or 明細連携）が入る本番フェーズで成立する。

## 6. 診断エンジン仕様（src/lib/diagnosis.ts）

純関数として実装し UI から独立させる（教材として計算式を明示。テスト可能）。

### コマ単位の料金（従量部分）
```
current_slot = kwh × currentPlan.energyYenPerKwh
market_slot  = kwh × (marketPrice.yenPerKwh + marketPlan.marginYenPerKwh)
```

### 月次集計（`MonthlyResult`）
各月 `m` について:
```
current_energy[m] = Σ current_slot   (その月のコマ)
market_energy[m]  = Σ market_slot
current_total[m]  = current_energy[m] + currentPlan.basicYenPerMonth
market_total[m]   = market_energy[m]  + marketPlan.basicYenPerMonth
diff[m]           = current_total[m] - market_total[m]   // 正 = 市場連動が安い
kwh[m]            = Σ kwh
isSpike[m]        = diff[m] < 0
                    // その月は市場連動が「総額で」高い = 高騰月。
                    // 従量だけでなく基本料金差も含めた総額で比較し、画面文言と一致させる
```

`isSpike` は「市場連動が**総額で**高くなる月」を指す（基本料金差を含む）。従量の実効単価だけで判定すると基本料金差を無視して画面の「市場連動が高くなる」表示とズレるため、`diff[m] < 0` を唯一の基準にする。

### 年間サマリー（`DiagnosisResult`）
```
annualCurrent = Σ current_total[m]
annualMarket  = Σ market_total[m]
annualDiff    = annualCurrent - annualMarket   // 正 = 年間で安くなる
annualDiffPct = annualDiff / annualCurrent
```

### 出力型
```ts
interface MonthlyResult {
  month: string;        // "2025-06"
  kwh: number;
  currentTotal: number;
  marketTotal: number;
  diff: number;
  isSpike: boolean;
}
interface DiagnosisResult {
  monthly: MonthlyResult[];   // 12要素、時系列昇順
  annualCurrent: number;
  annualMarket: number;
  annualDiff: number;
  annualDiffPct: number;
}
```

**バックテストの定義**: `monthly` をそのまま月次グラフに出す。高騰月（`isSpike`）も除外せず表示し、ツールチップ/色で示す。「平均では安いが高騰月は高い」という実態を隠さないことが one-pager の差別化の核。

## 7. モックデータ生成（src/lib/mock.ts, src/lib/rng.ts）

外部連携（協会 30分値・契約マスタ・SMS、JEPX 市場価格）はブラウザ内のモックで擬似する。サーバはない。

### 決定的生成（seeded PRNG）
`Math.random()` は使わず **seeded PRNG（mulberry32 相当、`src/lib/rng.ts`）** を使う。固定シードから乱数列が決まるため、リロードしても同じ数字が出る（デモ再現性）。

- **消費 30分値**（`ConsumptionReading[]`）: 日内カーブ（朝 7-9時・夕 18-22時ピーク）× 季節係数（夏 7-9月 / 冬 12-2月 高）× 平日/休日係数 × 小ノイズ。契約40A の単身〜2人世帯（年間 ~3,500-4,500 kWh）。窓は固定 2025-06 〜 2026-05。
- **市場価格**（`MarketPrice[]`）: ベース（~10-15円/kWh）+ 日内変動（夕方ピーク）+ **高騰月**（冬 1-2ヶ月で一部コマが 40-80円/kWh）。one-pager の「高騰月も隠さず提示」を成立させる。値の意味論は JEPX 実構造（48コマ/日・エリアプライス・円/kWh）に合わせる。
- **契約マスタ**（`ContractInfo`）: 申込プレフィル用の固定値を返す。

### 受け入れ条件（生成パラメータ × プラン定数の組で担保）
「高騰月を隠さず提示」は one-pager の差別化の核であり、パラメータ次第で潰れてはならない。`isSpike` は月次**総額**判定（§6）のため、一部コマが 40-80円/kWh でも月次総額では逆転しない組み合わせがあり得る。そこで生成パラメータ（seed・季節係数・高騰コマ比率）と `plans.ts` の定数（基本料金・単価・マージン）の組は、以下を**テストで固定**する（`test/diagnosis.test.ts`）:

1. 固定窓12ヶ月のうち **`isSpike === true` の月が 1ヶ月以上**存在する（高騰月がグラフに必ず現れる）
2. **`annualDiff > 0`**（年間では市場連動が安い）— 「平均では安いが高騰月は高い」という one-pager の提示構造を成立させる
3. 同一 seed で 2 回生成した結果が完全一致する（決定性、`test/mock.test.ts`）

パラメータ調整でこの条件を満たす組を実装時に確定し、テストが緑である限り「高騰月あり・年間では得」のデモ構造が壊れない。

### モックの擬似する外部連携（関数として）
| モック関数（例） | 擬似する外部 | 振る舞い |
|------------------|-------------|----------|
| `sendSms(phone)` | SMS 送信 | 受付のみ（実送信なし） |
| `verifySms(code)` | SMS 認証 | 固定コード（例 `123456`）で通す |
| `submitConsent()` | 協会 同意 | 同意 ID 相当を返す |
| `fetchReadings()` | 協会 30分値 | 12ヶ月分の `ConsumptionReading[]` を決定的生成 |
| `fetchContract()` | 協会 契約マスタ | `ContractInfo` を返す |
| `fetchMarketPrice()` | JEPX 市場価格 | 12ヶ月分の `MarketPrice[]` を決定的生成 |

これらは各 step から直接呼ぶ（§2 の本番境界）。生成が重い場合でも12ヶ月×48コマ/日程度なので同期生成で問題ないが、`fetching` step で「取得中」の演出を挟むため、意図的に短い遅延（`setTimeout` 相当）を入れてもよい。

## 8. 画面フロー / 状態遷移（App.tsx + src/steps）

単一ページ内の step state machine（`useReducer`）。各 step は必要なモック関数と診断エンジンを呼ぶ。

```mermaid
stateDiagram-v2
    direction LR
    PhoneInput: phone-input（電話番号入力）
    SmsVerify: sms-verify（SMS 認証）
    Consent: consent（データ提供同意）
    Fetching: fetching（取得 + 診断）
    Result: result（診断結果）
    Application: application（申込フォーム）
    Done: done（申込完了・終端）

    [*] --> PhoneInput
    PhoneInput --> SmsVerify: 送信
    SmsVerify --> Consent: コード一致
    SmsVerify --> PhoneInput: エラーで戻る
    Consent --> Fetching: 同意
    Fetching --> Result: 取得完了
    Result --> Application: 申込へ
    Application --> Done: 申込送信
    Done --> [*]
```

`done` は明示的な終端 state（reducer の最後の step）。「申込フォームで送信 → どこにも遷移できず黙ってフォームに留まる」を避けるため、完了画面を独立 step として持つ。

| step | 役割 | 呼ぶモック / 挙動 |
|------|------|-------------------|
| `phone-input` | 電話番号入力（本人確認の入口） | 形式バリデーション → `sendSms(phone)` |
| `sms-verify` | SMS 認証コード入力 | `verifySms(code)`（固定コードで通す） |
| `consent` | データ提供同意 | 提供先 / 利用目的 / 提供期間 を明示 → `submitConsent()` |
| `fetching` | 30分値・契約情報の取得中 | `fetchReadings()` + `fetchMarketPrice()` + `fetchContract()` → `diagnose()`。スピナー表示 |
| `result` | 診断結果 | `DiagnosisResult` を表示。年間料金差 + 月次バックテストグラフ（Recharts）+ 高騰月注記 |
| `application` | 申込フォーム | `ContractInfo` でプレフィル。送信で `done` へ |
| `done` | 申込完了画面 | 「お申し込みを受け付けました」等。終端 state（戻り先なし） |

**同意画面の表示項目**: 提供先事業者名 / 利用目的（プラン診断と切替の提案）/ 取得データ種別（30分値・契約マスタ）/ 提供期間。

**結果画面の構成**（`ResultStep` + `DiffChart`）:
1. ヒーロー: 「年間 約 ¥X 安くなる見込み」（`annualDiff` の符号で文言切替）+ 実効削減率（`annualDiffPct`）
2. 月次バックテスト: 想定現行プラン vs 市場連動 の月次料金を並べた棒グラフ（Recharts `BarChart`）。高騰月をハイライト
3. 注記1: 「高騰月（◯月・◯月）は市場連動が高くなります」を `isSpike` から動的生成
4. 注記2: 「※現行料金は従量電灯B相当の想定プランによる試算です」（固定文言。比較対象が本人の現行契約単価ではないことを偽らない — §5「表示上の整合」）
5. CTA: 申込へ

## 9. スタイル / 状態管理の方針

- 状態は `App.tsx` の `useReducer` に集約（`{ step, phone, consentId, diagnosis, contract }` 相当）。step 間の受け渡しは reducer state のみ。グローバルステート管理ライブラリは使わない（MVP には過剰）。
- スタイルは単一 `styles.css`（またはコンポーネント直近の最小 CSS）。デザインシステムは持ち込まない。
- `annualDiff` の符号でヒーロー文言を分岐（安くなる / 変わらない / 高くなる）。負の diff を隠さない。

## 10. モック範囲と本番境界

| 項目 | MVP（ブラウザ内モック） | 本番フェーズ |
|------|------------------------|-------------|
| SMS 認証 | 固定コードで通す | 協会 STEP4 の SMS 認証 |
| 30分値取得 | `fetchReadings()` が決定的生成 | 協会 API（30分値・過去最長3年） |
| 契約マスタ | `fetchContract()` が返す定数 | 協会 API（契約電力・名義等） |
| 市場価格 | `fetchMarketPrice()`（JEPX 構造準拠の生成） | JEPX スポット実績 |
| 申込 | 完了画面表示のみ（永続化なし） | 申込基盤への連携 |
| 実行基盤 | ブラウザのみ（静的ホスティング可） | backend / API サーバの新設が必要 |

ブラウザから協会/JEPX の実 API を直接叩くのはセキュリティ（会員資格情報の秘匿）・CORS の観点で不可のため、**本番フェーズでは backend（BFF）の新設が前提**であり、`src/lib/mock.ts` の各関数の差し替え先は**その BFF への fetch** になる（§2 の本番境界と同義。MVP は範囲外）。MVP の型（`ConsumptionReading` / `MarketPrice` / `ContractInfo`）は本番の BFF レスポンス形にそのまま流用できるよう素直に定義しておく。

## 11. 制約・非対象（one-pager のリスクを技術制約へ）

- スイッチング以前のデータは取得不可 → MVP では「12ヶ月そろっている」前提の固定窓（§5）で割り切る。期間欠損の UI は範囲外。
- 本人の現行契約単価は制度データに含まれず取得もしない → 比較は想定現行プラン（代表値）で行い、画面にその旨を注記する（§5「表示上の整合」）。本人単価での正確な差額は本番フェーズ。
- 旧型計器・定額電灯はデータ提供対象外 → フォールバック（スクショ/CSV アップロード簡易診断）は MVP 範囲外。
- 認証/認可は持たない（SMS 検証は UI モック、サーバもセッションもない）。本格的な認証基盤・トークン失効管理・永続化・DB は範囲外。
- ブラウザ完結ゆえ、実 API 接続には backend 新設が必要（§10）。MVP はこの seam を「書き換え点」として明示するにとどめ、アダプタ抽象は導入しない。
- 協会の事前登録・審査制は事業/制度の論点で、MVP（ブラウザモック）の技術設計には影響しない。
