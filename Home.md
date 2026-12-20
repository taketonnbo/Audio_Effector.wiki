# Audio Effector Wiki

**Audio Effector** プロジェクトの開発ルール・ガイドライン・運用ナレッジをまとめるインデックス（ホーム）ページです。  
各種ルールは、このページからカテゴリごとに枝分かれする形で管理します。

---

## 目次

### 1. プロジェクト管理・Issue / PR 運用
- [[Issue作成ルール]] — Issue の記載フォーマット、タイトル規則、ラベル体系・フィルタリング方法
- [[PRレビュー・セルフレビューチェックリスト]] — PR 作成前の内部レビューおよび PR レビュー時の統合チェック一覧・重要度基準
- *Pull Request 作成ルール（準備中）*

### 2. Git・開発ワークフロー
- *ブランチ運用ルール（準備中）*
- *コミット・Git操作ルール（準備中）*

### 3. 開発・品質管理
- [[テスト仕様]] — テスト戦略、5 テストプロジェクト 1 対 1 対称配置、単体テスト見送り基準、カバレッジ目標、正本ルールリンク
- [[受け入れ条件（リリース）]] — 自動検証・校合作業・システムテストの 2 軸を目安にしたリリース判定基準（Go / No-Go）
- [[静的解析・コーディング規約]] — XML ドキュメントコメント制約、Roslyn / StyleCop 選定方針、C# 命名規則・コードスタイル、自動検証ルールリンク
- [[CI・CDパイプライン]] — GitHub Actions CI/CD の概要、必須ゲートと可視化・監視の切り分け、各 `.github/workflows/*.yml` の一覧
- *ビルド・デバッグ運用ルール（準備中）*
- *パフォーマンス最適化ガイドライン（準備中）*

### 4. 設計・ドキュメント
- [[CLDD（校合駆動開発）]] — 人間の認知負荷最小化を目的とし、「原典（Canon：To-Be）と異本（Variant：As-Is）の校合」によって機能追加・不具合検出を駆動する開発手法、および SSOT・異本同期（`spec_map.json` / `check_spec_sync.py`）の運用ルール
- [[アーキテクチャ選定メモ（ADR）]] — 設計検討・採用見送り判断の簡潔な経緯メモ（参考）
- **仕様書テンプレート（CLDD 準拠）**
  - [[原典（Canon）テンプレート]]
  - [[ユースケース仕様書テンプレート]]
  - [[機能仕様書テンプレート]]
  - [[画面設計UI仕様書テンプレート]]
  - [[詳細設計書テンプレート]]
  - [[主要オブジェクト仕様書テンプレート]]
  - [[デザインシステム仕様書テンプレート]]

### 5. AI エージェント運用
- [[AIエージェントルール・スキル一覧]] — リポジトリ内の運用ルール（`.agents/rules/`）および標準ワークフロースキル（`.agents/skills/`）の役割分担・一覧・ユースケース別リファレンス

---

## クイックリンク（GitHub）
- [Issues 一覧（Open）](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aissue+is%3Aopen)
  - [バックエンド (`area:backend`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aarea%3Abackend)
  - [フロントエンド (`area:frontend`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aarea%3Afrontend)
  - [UIデザイン (`area:ui-design`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aarea%3Aui-design)
  - [仕様・設計 (`area:spec`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aarea%3Aspec)
  - [OOUI プロジェクト (`ooui`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aooui)
- [Pull Requests 一覧](https://github.com/taketonnbo/Audio_Effector/pulls)
