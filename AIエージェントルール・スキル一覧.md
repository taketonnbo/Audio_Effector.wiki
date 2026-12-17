# AIエージェント ルール・スキル一覧（Rules / Skills）

**Audio Effector** リポジトリに整備されている AI エージェント向けの運用ルール（`.agents/rules/`）および標準ワークフロースキル（`.agents/skills/`）の一覧と役割分担をまとめます。

> [!NOTE]
> 各ルール・スキルの詳細な手順・コマンド・制約条件の正本（SSoT）は、リポジトリ内の [`AGENTS.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/AGENTS.md)、`.agents/rules/*.md`、および `.agents/skills/*/SKILL.md` で管理します。本ページは全体像と各正本ファイルへの入口（インデックス）を提供します。

---

## 1. 全体構成（Rules と Skills の役割分担）

| 配置先 | 対象数 | 役割 |
| :--- | :---: | :--- |
| [`AGENTS.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/AGENTS.md) | 1 | プロジェクト全体地図・最重要ガードレール・全ルール／スキル／設計書への入口 |
| [`.agents/rules/`](https://github.com/taketonnbo/Audio_Effector/tree/develop/.agents/rules) | 9 | エージェントが常時または該当作業時に遵守すべき **制約・規約（Must / What）** |
| [`.agents/skills/`](https://github.com/taketonnbo/Audio_Effector/tree/develop/.agents/skills) | 17 | 特定の開発・レビュー・テスト・仕様同期タスクを一貫実行するための **標準手順（How）** |

---

## 2. Rules 一覧（`.agents/rules/` 全 9 件）

| ファイル名 | タイトル | 主な内容（概要） | 関連 Wiki |
| :--- | :--- | :--- | :--- |
| [`branch_operation_rules.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/branch_operation_rules.md) | ブランチ運用ルール | 単一 Issue / Epic 開発フロー、ブランチ命名規則、派生元・マージ先ルール | — |
| [`git_operation_rules.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/git_operation_rules.md) | Git 操作ルール | コミットメッセージ形式、適切なコミット粒度、`.gitignore`・作業ツリー管理 | — |
| [`issue_pr_rules.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/issue_pr_rules.md) | Issue / PR 作成ルール | 5 セクション構成、ラベル運用、Epic サブ Issue 紐づけ、レビュー重要度基準、`gh` CLI 文字化け防止、バグ管理・回帰確認運用 | [[Issue作成ルール]]<br>[[PRレビュー・セルフレビューチェックリスト]] |
| [`build_rules.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/build_rules.md) | ビルド・検証ルール | デバッグ実行を阻害しない隔離ビルド（`.agent_build/`）、タイムアウト設定、一時ディレクトリ削除 | [[CI・CDパイプライン]] |
| [`test_rules.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/test_rules.md) | テストコード作成ルール | 5 テストプロジェクト 1 対 1 対称配置、`Unit`/`Integration` Trait 峻別、命名・XML コメント、モック/フェイク・WPF/非同期フレーク対策 | [[テスト仕様]] |
| [`system_test_rules.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/system_test_rules.md) | システムテスト運用ルール | Windows-MCP 実画面テストの安全制約、`%APPDATA%` 退避必須原則、シナリオ管理、原寸 PNG エビデンスおよび備考集計規約 | — |
| [`loop_engineering_rules.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/loop_engineering_rules.md) | ループエンジニアリング運用ルール | 自律開発ループ時の必須ガードレール（全 10 ゲート、Verifier 保護、停止条件、ロールバック、コンテキスト分離、改善ループ） | — |
| [`cldd_rules.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/cldd_rules.md) | CLDD（校合駆動開発）運用ルール | 原典（Canon：To-Be）と異本（Variant：As-Is）の権限分離、3 桁要件 ID 規約、異本 7 カテゴリ作成基準、Gate 10 機械保護 | [[CLDD（校合駆動開発）]] |
| [`ui_spec_rules.md`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/rules/ui_spec_rules.md) | UI 仕様書作成・XAML 実装ルール | CLDD 画面設計方針、デザインシステム（デザイントークン、共通コントロールスタイル、選択状態ホバー規約）、Markdown/Mermaid 記述標準 | [[画面設計UI仕様書テンプレート]]<br>[[デザインシステム仕様書テンプレート]] |

---

## 3. Skills 一覧（`.agents/skills/` 全 17 件）

### 3.1 自律開発ループ・Epic 実行（2 件）

| スキル名 | タイトル | 用途・概要 |
| :--- | :--- | :--- |
| [`run-dev-loop`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/run-dev-loop/SKILL.md) | 自律開発ループ実行スキル | Issue 着手から実装・統合検証（`tools/verify_loop.ps1`）・修正反復・分割コミット・PR 作成・独立レビュー（`review-pr`）・指摘対応（`address-pr-review`）・再レビュー収束・振り返り改善までを一気通貫で自律反復する標準開発ワークフロー |
| [`run-epic-loop`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/run-epic-loop/SKILL.md) | Epic 自律実行スキル | Epic Issue 配下の複数子 Issue を依存関係・並列グループに従って順次・並列に完遂させる外側ループ（Outer Loop）。`tools/epic_tracker.py` による進捗追跡と Inner Loop（`run-dev-loop`）を統括 |

### 3.2 Issue / PR / ブランチ運用（6 件）

| スキル名 | タイトル | 用途・概要 |
| :--- | :--- | :--- |
| [`generate-detailed-issue`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/generate-detailed-issue/SKILL.md) | 詳細 Issue 作成・更新スキル | コードベース・原典・異本・既存 Issue の事前調査を行い、5 セクション必須構成・ラベル選定・Epic サブ Issue 紐づけ・文字化け防止手順に従って GitHub Issue を新規作成・更新 |
| [`create-pr-from-issue`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/create-pr-from-issue/SKILL.md) | PR 作成スキル | Issue 内容の読み取りから実装・適切な粒度での分割コミット・セルフレビュー・命名規則に従った PR 作成までを一貫実行 |
| [`review-pr`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/review-pr/SKILL.md) | PR レビュー・セルフレビュースキル | GitHub PR のコードレビューおよび PR 作成前セルフレビューを実施。規約・コミット粒度・設計書・パフォーマンス・テスト品質を検証し、必要に応じて PR へインラインコメントを投稿 |
| [`address-pr-review`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/address-pr-review/SKILL.md) | PR レビュー対応スキル | PR のレビュー指摘コメントを網羅取得し、コードベースと照合して妥当性を判定したうえで修正・ビルド/テスト検証・分割コミット＆プッシュ・各コメントへの返信までを一貫実行 |
| [`close-completed-issues`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/close-completed-issues/SKILL.md) | 完了済み Issue 監査・クローズ＆Epic 進捗更新スキル | オープン中の GitHub Issue を全件棚卸しし、マージ済み PR・`origin/develop`・実コードと照合して対応済み通常 Issue を安全にクローズ。オープン中 Epic Issue はクローズせず本文の進捗記載を最新化 |
| [`cleanup-branches`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/cleanup-branches/SKILL.md) | ブランチ整理・マージ済みブランチ削除スキル | `origin/develop`・worktree・GitHub PR 状態と照合してマージ済みの不要なローカル／リモートブランチを安全に削除し、ローカル `develop` を最新化 |

### 3.3 テスト・検証（2 件）

| スキル名 | タイトル | 用途・概要 |
| :--- | :--- | :--- |
| [`run-system-test`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/run-system-test/SKILL.md) | Windows-MCP システムテスト実行スキル | Windows-MCP を用いて実画面システムテストを安全かつ再現可能に一貫実行（`%APPDATA%` 退避・隔離ビルド起動・対象ウィンドウ限定操作・原寸 PNG エビデンス・備考記録・終了時復元／異常時リカバリ・`report.md` 自動生成・ユーザー確認付きバグ Issue 起票連携） |
| [`check-equivalence`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/check-equivalence/SKILL.md) | 新旧等価性・デグレ検証スキル | リファクタリング前後における XAML バインディング網羅性・ViewModel 公開 API・モデル／エンティティプロパティの新旧等価性およびデグレを自動検証 |

### 3.4 CLDD 設計・仕様書作成・校合（6 件）

| スキル名 | タイトル | 用途・概要 |
| :--- | :--- | :--- |
| [`collate-specs`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/collate-specs/SKILL.md) | 原典 vs 異本 校合スキル | CLDD の中核ワークフロー。異本（As-Is）を実コードと同期したうえで独立コンテキストにより原典（To-Be）の 3 桁要件 ID 単位で突合し、4 分類校合レポート出力・原因層切り分け・次アクション分岐を実施 |
| [`sync-specs`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/sync-specs/SKILL.md) | 異本仕様書同期・監査スキル | 実コードと `設計/` 配下の異本仕様書（As-Is）の乖離を検出・棚卸しして最新化（確定済み原典 `設計/原典/` は自動同期で書き換えない） |
| [`distill-canon`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/distill-canon/SKILL.md) | 原典ドラフト抽出・逆輸入スキル | 異本（設計書）から人間が数分で本質を把握できる軽量な原典ドラフトまたは改定提案（RFC）を `設計/原典_draft/` へ抽出・蒸留 |
| [`create-functional-spec`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/create-functional-spec/SKILL.md) | 機能仕様書作成スキル | CLDD 異本（As-Is）としての機能仕様書を作成（原典領域と 1 対 1 校合可能な 2 セクション構成・原典リンク・3 桁要件 ID アンカー） |
| [`create-ui-spec`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/create-ui-spec/SKILL.md) | 画面設計（UI 仕様書）作成スキル | CLDD 異本（As-Is）としての画面設計 UI 仕様書を作成（3 分類ファイル作成単位・6 セクション構成・トークン名と適用箇所のみの記述） |
| [`create-detailed-design`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/create-detailed-design/SKILL.md) | 詳細設計書作成スキル | CLDD 異本（As-Is）としての詳細設計書を作成（機能別・アーキテクチャ・非機能の 3 種別、依存フローチャート必須、最大 6 アクター固定順シーケンス図、データモデル・永続化設計） |

### 3.5 ループ基盤メンテナンス・棚卸し（1 件）

| スキル名 | タイトル | 用途・概要 |
| :--- | :--- | :--- |
| [`audit-loop-infra`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.agents/skills/audit-loop-infra/SKILL.md) | ループ基盤・ルール・スキル定期棚卸しスキル | ループ基盤（`AGENTS.md`・`.agents/rules/`・`.agents/skills/`・`tools/`・`設計/spec_map.json`）および改善バックログ（GitHub Epic `#371`）を横断監査し、陳腐化・重複・肥大化のトリアージレポートとスリム化提案を出力（既定は読み取り専用） |

---

## 4. ユースケース別クイックリファレンス

| やりたいこと | 起点となるスキル | 主に参照されるルール |
| :--- | :--- | :--- |
| 単一 Issue を着手〜PR 収束まで一貫実装する | `run-dev-loop` | `loop_engineering_rules`, `branch_operation_rules`, `build_rules`, `test_rules`, `git_operation_rules`, `issue_pr_rules` |
| Epic 配下の複数子 Issue を順次・並列に推進する | `run-epic-loop` | `loop_engineering_rules`, `branch_operation_rules`, `issue_pr_rules` |
| PR のレビューまたは指摘対応を行う | `review-pr` / `address-pr-review` | `issue_pr_rules`, `git_operation_rules`, `build_rules`, `test_rules` |
| Windows-MCP で実画面のシステムテストを実行する | `run-system-test` | `system_test_rules`, `build_rules`, `issue_pr_rules` |
| 実コードと異本仕様書の乖離を解消・校合する | `sync-specs` / `collate-specs` | `cldd_rules`, `ui_spec_rules` |
| 設計書から原典ドラフト（RFC）を起案する | `distill-canon` | `cldd_rules` |
| 完了済み Issue の整理や不要ブランチ削除を行う | `close-completed-issues` / `cleanup-branches` | `issue_pr_rules`, `branch_operation_rules` |
| ルール・スキル・ツール基盤の陳腐化を棚卸しする | `audit-loop-infra` | `loop_engineering_rules` |
