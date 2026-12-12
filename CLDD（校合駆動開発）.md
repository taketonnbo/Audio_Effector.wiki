# CLDD（Collation-Driven Development / 校合駆動開発）

本ページは、Audio Effector プロジェクトで導入する AI エージェント時代の開発手法 **CLDD（Collation-Driven Development / 校合駆動開発）** の概要・基本原則・運用フローをまとめたものです。

> **唯一のテーマ：「人間の認知負荷を減らす」**  
> **核心：「仕様書とソースコードの比較」ではなく、「原典（Canon）」と「異本（Variant）」の比較（校合）によって、機能追加も不具合検出も駆動する。**

---

## 1. 背景とコンセプト

従来の開発では、機能追加の抜け漏れ確認や不具合調査の際に **「仕様書とソースコード」を直接比較** していました。しかし、コードベースと仕様書が大きくなるほどノイズが増え、人間にとってもエージェントにとっても認知負荷と見落としが増大します。

また、AI エージェントに仕様書（Spec）を直接編集させる自律開発ループでは、反復改修の過程で仕様書自体が実装都合に合わせて書き換わり、**「本来の要件を満たしているか（Spec Drift）」が分からなくなる** 課題があります。

CLDD は、文献学において **「原典（Canon）」と「異本（Variant）」を突き合わせて差分・誤写を見つける作業＝「校合（Collation）」** の考え方をソフトウェア開発へ応用します。

- **実装と異本（As-Is）の同期** はエージェントが自動で引き受ける。
- **機能追加**（原典にあって異本にない差分＝実装すべき対象）も、**不具合検出**（原典と異本の食い違い＝要件違反・デグレ）も、ソースコードを直接突き合わせるのではなく **「原典（To-Be） vs 異本（As-Is）」の校合** を起点として駆動する。

---

## 2. 3 層構造（原典・異本・実装）

| 層 | 役割 | 編集・確定権限 | 性質 | Audio Effector での対象 |
| :--- | :--- | :--- | :--- | :--- |
| **原典（Canon）** | 要件定義・不変条件・受け入れ基準 | **人間のみ確定可**<br>（エージェントは Read-Only） | **To-Be**<br>（本来あるべき姿） | `設計/原典/`（`共通/`・`機能要件/`） |
| **異本（Variant）** | 基本設計・詳細設計（機能仕様・UI 仕様・詳細設計等） | **エージェントが更新**<br>（コードと自動同期） | **As-Is**<br>（今のコードの実態） | `設計/基本設計/`・`設計/詳細設計/` |
| **実装（Code）** | プロダクションコード＋テスト | **エージェントが更新** | **事実（実行体）** | `AudioEffector.*` |

※ 原典の執筆基準（書くこと／書かないこと・粒度判定・要件 ID ルール）の正本は [[原典（Canon）テンプレート]] を参照してください。

---

## 3. 書き込み権限の分離（ドラフトは AI、確定は人間）

- **確定済み原典（`設計/原典/`）**：人間（開発者）のみが編集・確定できる領域。エージェント単独での直接変更は禁止し、検証ツール（`tools/check_canon_guard.py` / `tools/verify_loop.ps1`）で機械的にブロックします。
- **原典ドラフト（`設計/原典_draft/`）**：エージェントが既存仕様書や実装から抽出した「原典のたたき台」や「原典改定提案（RFC）」を出力する一時領域。人間が査読・修正して確定（`設計/原典/` へ昇格）します。

---

## 4. 校合（原典 vs 異本）を中核としたワークフロー

```text
                原典（Canon：To-Be / 人間が確定）
                              ▲
                              │  【校合（Collation）：原典 vs 異本の比較】
                              │   ・原典にあって異本にない  ──▶ 機能追加（未実装の実装）
                              │   ・原典と異本が食い違う    ──▶ 不具合検出（要件違反・デグレ）
                              │   ・異本にあって原典にない  ──▶ 仕様逸脱 or 原典への逆輸入候補
                              ▼
                異本（Variant：As-Is / エージェントが維持）
                              ▲
                              │  自動同期（spec_map.json / sync-specs）
                              ▼
                実装（Code ＋ Tests / エージェントが実装）
```

### ① 機能追加（順方向：原典 → 校合 → 実装・異本更新）
1. 人間が **原典** に新要件を追加・確定する。
2. **原典と異本を比較（校合）** し、「原典にあって異本にない差分（未実装要件）」を明確化する。
3. エージェントがその差分を埋める形で実装し、異本を最新の As-Is に同期する。完了後、再び原典と異本を校合して要件漏れがないことを確認する。

### ② 不具合検出（校合：As-Is 同期 → 原典 vs 異本の比較）
ソースコードと仕様書を直接突き合わせるのではなく、次の手順で不具合を検出します。

1. **As-Is 同期**: 調査対象の異本を実コードから最新化し、「今のコードが実際にやっていること」の正確な写し鏡にする。
2. **独立コンテキストでの校合（`collate-specs`）**: 原典（To-Be）の要件 ID ごとに異本（As-Is）を突合し、次の 4 つへ分類する。
   - **一致（Match）**: 原典通り
   - **乖離（Divergence）**: 原典と異なる挙動が実装されている（**不具合候補**）
   - **未実装（Missing）**: 原典の要件・不変条件が欠落している（**機能追加・修正対象**）
   - **未定義挙動（Undocumented in Canon）**: 異本にはあるが原典に未記載（勝手な仕様逸脱、または原典への逆輸入候補）
3. **原因層の切り分け**: 校合で全項目が「一致」しているのに現象が再現する場合は、ドキュメントの抽象度より下の **実装層バグ**（非同期競合・境界値・計算ミス・フレームワーク固有挙動等）として即座にデバッグへ絞り込めます。

### ③ 逆輸入（逆方向：バイブコーディング → 異本 → 原典）
最初から完璧な要件定義を書く認知負荷を避けるため、**バイブコーディングによる試作・探索を許容**します。  
動くものを作って異本へ反映した後、エージェントに `distill-canon` スキルで本質だけを抽出させて原典ドラフトを作成し、人間が査読・確定することで原典へ逆輸入します。

---

## 5. `設計/` ディレクトリ構成・テンプレート一覧

### 5.1 `設計/` フォルダ階層

```text
設計/
├── index.md
├── toc.yml
├── spec_map.json
│
├── 原典/                          ← 【Canon：To-Be / 人間のみ確定可（直下は index.md のみ）】
│   ├── index.md
│   ├── 共通/                      （00_プロジェクト憲法.md / 01_ドメインルール.md）
│   └── 機能要件/                  （機能領域 <AREA> ごとの軽量要件定義）
│
├── 原典_draft/                    ← 【エージェント生成ドラフト・改定提案置き場】
│   └── README.md
│
├── 基本設計/                      ← 【Variant：As-Is / 外部仕様・概念・UI】
│   ├── 機能仕様/                  （原典 機能要件と 1 対 1）
│   ├── ユースケース/              （ApplicationService と 1 対 1）
│   ├── 主要オブジェクト/          （純粋 Domain モデルと 1 対 1）
│   ├── 画面設計/                  （独立画面・ペイン・共通ダイアログ）
│   └── デザインシステム/          （トークン・共通コントロール）
│
└── 詳細設計/                      ← 【Variant：As-Is / 内部構造・技術・非機能】
    ├── 機能別/                    （機能仕様と 1 対 1：フローチャート必須）
    ├── アーキテクチャ/            （全体・4 層・データモデル/永続化 等）
    └── 非機能設計/                （パフォーマンス.md、ログ出力.md 等）
```

### 5.2 全ドキュメント共通の記載ルール（正本）

すべての原典・異本ドキュメントに共通する記載ルールは以下の通りです（各カテゴリ固有のファイル作成単位・記載方針は 5.3 節の各テンプレートを正本とします）。

- **依存方向は「異本 → 原典」の一方向**: 原典から異本へのリンクは記載しません（原典は参照されるのみ）。
- **全ドキュメント共通で書かないこと**:
  - **末尾への変更履歴ログ・同期ログ**（Issue 番号や「テーマトークン同期」「内部型同期」等の履歴は Git / PR を正本とする）。
  - **異本間の「関連仕様書」セクション**（相互リンクのメンテナンスコスト・誤記を防止する）。
  - **変更がほぼない普遍原則・静的規約**（アクセシビリティ・テスト方針・コーディング規約・自動検証ツール一覧等は原典または `.agents/rules/`・Wiki 側で管理し、異本では管理しない）。

### 5.3 仕様書テンプレート一覧（サブページ）

各カテゴリのファイル作成単位（粒度）・固有の記載方針・標準テンプレートは、以下のサブページを正本とします（原典要件 ID `CN-*-*` の命名・採番ルールは [[原典（Canon）テンプレート]] 参照）。

| カテゴリ | 位置づけ | 役割 | テンプレート |
| :--- | :---: | :--- | :--- |
| **原典（Canon）** | 原典 | 憲法・ドメインルール・機能ごとの軽量要件定義（To-Be） | [[原典（Canon）テンプレート]] |
| **主要オブジェクト** | 異本 | DDD ドメインモデルの責務・属性・ドメインアクション | [[主要オブジェクト仕様書テンプレート]] |
| **ユースケース** | 異本 | 実装済みユースケースと Application 層公開 API の対応 | [[ユースケース仕様書テンプレート]] |
| **機能仕様** | 異本 | ユーザー視点の具体的な振る舞い・境界値（原典と 1 対 1 校合） | [[機能仕様書テンプレート]] |
| **画面設計（UI仕様）** | 異本 | 画面構成・レイアウト・状態表現・インタラクション | [[画面設計UI仕様書テンプレート]] |
| **詳細設計** | 異本 | 機能別内部構造・アーキテクチャ・非機能設計 | [[詳細設計書テンプレート]] |
| **デザインシステム** | 異本 | セマンティックトークン・共通コントロールスタイルの制約 | [[デザインシステム仕様書テンプレート]] |

---

## 6. 異本（As-Is）の同期・メンテナンス運用（SSOT）

異本が実コードから乖離するのを防ぐため、以下の仕組みで As-Is 同期を機械的に維持します。

### 6.1 コード ↔ 異本 対応マップ（`設計/spec_map.json`）
- ソースコード変更時に確認すべき異本（**Primary**: 変更有無を必ず確認・同期 / **Related**: 影響時のみ確認）を、リポジトリ内の `設計/spec_map.json` でワイルドカード単位に一元管理します。
- 既存の改修では更新不要とし、**新しい画面や独立機能領域を新設・改名した場合のみ** エントリを更新します。

### 6.2 同期チェックスクリプト（`tools/check_spec_sync.py`）
```powershell
# develop との差分（＋未コミット変更）から未更新の異本をチェック
python tools/check_spec_sync.py --base develop --strict

# 変更予定ファイルから影響異本を逆引き（Issue 作成時等）
python tools/check_spec_sync.py --files <ファイルパス...>

# spec_map.json のパス実在・Markdown リンク切れを検証
python tools/check_spec_sync.py --validate
```

### 6.3 重複記載・リンク切れの禁止
- 1 つの仕様は **正本 1 箇所のみ** に記載し、他ドキュメントへ二重記載しません。
- `* (1).md` などのコピー残骸を残さず、仕様書の新設・改名・削除時は `spec_map.json`・`設計/index.md`・`設計/toc.yml` をあわせて更新します。

---

## 7. リポジトリ内ルール・スキル（実装正本）

AI エージェントおよび開発ループが直接参照・実行するリポジトリ内（`develop`）のルール・スキル・検証ツール一覧です。

### ルール（`.agents/rules/`）
- [.agents/rules/cldd_rules.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/cldd_rules.md) — CLDD 運用ルール正本（3 層構造・権限分離・粒度 3 試験・3 桁要件 ID・全 7 異本カテゴリ作成基準）
- [.agents/rules/loop_engineering_rules.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/loop_engineering_rules.md) — 自律開発ループ・全 10 ゲート統合検証・Verifier 保護（Gate 10 原典保護含む）
- [.agents/rules/ui_spec_rules.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/ui_spec_rules.md) — UI 仕様書・デザインシステム・XAML 自動検証規約
- [.agents/rules/issue_pr_rules.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/issue_pr_rules.md) — Issue / PR 作成基準・原典参照規約

### CLDD 専用スキル（`.agents/skills/`）
- [.agents/skills/distill-canon/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/distill-canon/SKILL.md) — 異本・バイブコーディングからの原典ドラフト抽出（逆輸入・改定 RFC 提案）
- [.agents/skills/collate-specs/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/collate-specs/SKILL.md) — As-Is 同期 → 原典 vs 異本 4 分類校合・原因層切り分け

### 仕様書作成・同期・開発ループ連携スキル（`.agents/skills/`）
- [.agents/skills/create-functional-spec/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/create-functional-spec/SKILL.md) — 機能仕様書（異本 As-Is）作成
- [.agents/skills/create-ui-spec/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/create-ui-spec/SKILL.md) — 画面設計 UI 仕様書（異本 As-Is）作成
- [.agents/skills/create-detailed-design/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/create-detailed-design/SKILL.md) — 詳細設計書（機能別・アーキテクチャ・非機能設計）作成
- [.agents/skills/sync-specs/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/sync-specs/SKILL.md) — 異本（As-Is）仕様書同期
- [.agents/skills/run-dev-loop/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/run-dev-loop/SKILL.md) — 単一 Issue 自律開発ループ（原典確認・Gate 10 保護統合）
- [.agents/skills/run-epic-loop/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/run-epic-loop/SKILL.md) — Epic 外側自律開発ループ
- [.agents/skills/review-pr/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/review-pr/SKILL.md) — 独立 PR レビュー（Gate 10 確認・原典簡易校合統合）
- [.agents/skills/audit-loop-infra/SKILL.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/audit-loop-infra/SKILL.md) — ループ・CLDD 基盤の定期棚卸し監査

### 確定済み原典・自動検証ツール
- [設計/原典/index.md](https://github.com/taketonnbo/Audio_Effector/blob/develop/%E8%A8%AD%E8%A8%88/%E5%8E%9F%E5%85%B8/index.md) — 確定済み原典インデックス
- [tools/check_canon_guard.py](https://github.com/taketonnbo/Audio_Effector/blob/develop/tools/check_canon_guard.py) — 原典無断改変検知・整合検証チェッカー（Gate 10）
- [tools/check_spec_sync.py](https://github.com/taketonnbo/Audio_Effector/blob/develop/tools/check_spec_sync.py) — 異本同期・Markdown 相対リンク切れ検証
- [tools/verify_loop.ps1](https://github.com/taketonnbo/Audio_Effector/blob/develop/tools/verify_loop.ps1) — 全 10 ゲート統合検証ハーネス

---

## 関連ページ

- [[PRレビュー・セルフレビューチェックリスト]] — PR レビュー観点・品質ゲート
