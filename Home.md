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
- *ビルド・テストルール（準備中）*
- *パフォーマンス最適化ガイドライン（準備中）*

### 4. 設計・ドキュメント
- [[CLDD（校合駆動開発）]] — 人間の認知負荷最小化を目的とし、仕様書とソースの比較ではなく「原典（Canon：To-Be）と異本（Variant：As-Is）の比較（校合）」によって機能追加・不具合検出を駆動する開発手法の概要
- [[仕様書同期・メンテナンスルール]] — 仕様書の「書くこと／書かないこと」（Single Source of Truth）、コード↔仕様書対応マップ（`spec_map.json`）、同期チェックスクリプト（`check_spec_sync.py`）の運用ルール
- **仕様書テンプレート（CLDD 準拠）**
  - [[原典（Canon）テンプレート]]
  - [[ユースケース仕様書テンプレート]]
  - [[機能仕様書テンプレート]]
  - [[画面設計UI仕様書テンプレート]]
  - [[詳細設計書テンプレート]]
  - [[主要オブジェクト仕様書テンプレート]]
  - [[デザインシステム仕様書テンプレート]]

---

## クイックリンク（GitHub）
- [Issues 一覧（Open）](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aissue+is%3Aopen)
  - [バックエンド (`area:backend`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aarea%3Abackend)
  - [フロントエンド (`area:frontend`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aarea%3Afrontend)
  - [UIデザイン (`area:ui-design`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aarea%3Aui-design)
  - [仕様・設計 (`area:spec`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aarea%3Aspec)
  - [OOUI プロジェクト (`ooui`)](https://github.com/taketonnbo/Audio_Effector/issues?q=is%3Aopen+label%3Aooui)
- [Pull Requests 一覧](https://github.com/taketonnbo/Audio_Effector/pulls)
