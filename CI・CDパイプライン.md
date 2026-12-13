# CI・CD パイプライン

**Audio Effector** リポジトリにおける GitHub Actions ベースの CI/CD パイプラインの概要と設定ファイルの入口をまとめます。

> [!NOTE]
> 各ジョブの具体的なコマンド・引数・トリガー条件の正本（SSoT）は、リポジトリ内の **CI 設定ファイル（`.github/workflows/*.yml`）** で管理します。本ページでは全体方針とファイル構成の概要のみを記載します。

---

## 1. 全体方針

- **ローカル検証との責務分離**:
  - 開発プロセス系チェック（仕様書同期・DDD 境界・コミット規約・原典保護等）はローカルの統合検証ハーネス（`tools/verify_loop.ps1`）で実施します。
  - GitHub Actions の必須ゲートは **「コードが壊れていないこと（ビルド・警告 0・全単体テスト）」** と **「ライセンス違反がないこと」** に絞り、開発テンポと品質を両立します。
- **軽量運用と段階実行**:
  - `epic/**` 向けの子 Issue PR では起動せず、`develop` / `main` 向けの PR・Push を中心に実行します。
  - カバレッジ可視化・NuGet 脆弱性チェックは **非ブロッキング（レポート・監視専用）** とし、緊急修正等の PR マージを意図せず妨げない運用とします。
  - `Release` 構成の発行確認（`dotnet publish`）は `main` 向け PR / `main` Push / 手動実行に限定し、LGPL 遵守のため `PublishSingleFile=true` は使用しません。

---

## 2. 設定ファイル（YAML）および関連スクリプト一覧

### GitHub Actions ワークフロー（`.github/workflows/`）

| ファイルパス | 役割（概要） | 主なトリガー | 必須ゲート |
| :--- | :--- | :--- | :---: |
| [`.github/workflows/ci.yml`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.github/workflows/ci.yml) | 基本 CI・カバレッジ可視化・`main` 向け Release 発行確認（`Build & Test` / `License Sync` / `Release Publish Check`） | `develop`・`main` 向け PR / Push、手動実行（`workflow_dispatch`） | `Build & Test` / `License Sync` |
| [`.github/workflows/security.yml`](https://github.com/taketonnbo/Audio_Effector/blob/develop/.github/workflows/security.yml) | NuGet パッケージ（推移的依存含む）の既知脆弱性チェック・定期監視（`NuGet Vulnerability Check`） | `develop`・`main` 向け PR / Push、週次定期（毎週月曜 08:00 JST / `develop` 対象）、手動実行 | 非ブロッキング |

### 連携スクリプト（`tools/`）

| ファイルパス | 用途 |
| :--- | :--- |
| [`tools/check_license_sync.py`](https://github.com/taketonnbo/Audio_Effector/blob/develop/tools/check_license_sync.py) | サードパーティライセンス記載同期・LGPL 静的結合リスク・`bin/` DLL 誤追跡チェック |
| [`tools/format_coverage_summary.py`](https://github.com/taketonnbo/Audio_Effector/blob/develop/tools/format_coverage_summary.py) | Cobertura XML から本番 5 プロジェクト別 Line / Branch カバレッジを集計し Step Summary へ出力 |
| [`tools/format_nuget_vulnerability_report.py`](https://github.com/taketonnbo/Audio_Effector/blob/develop/tools/format_nuget_vulnerability_report.py) | `dotnet list package --vulnerable --format json` の結果を解析し Step Summary 出力・警告アノテーション発行 |
| [`tools/verify_loop.ps1`](https://github.com/taketonnbo/Audio_Effector/blob/develop/tools/verify_loop.ps1) | ローカル全 10 ゲート統合検証ハーネス（開発プロセス系チェックの正本） |

---

## 3. 実行結果・レポートの確認場所

- **プロジェクト別カバレッジ表 / 脆弱性チェック結果**:
  - 対象 PR の Checks → 各ジョブの **Details** → 左メニューの **Summary**（または **Actions** タブ → 対象 Run の **Summary**）
- **詳細 HTML カバレッジレポート / Release 確認用 ZIP**:
  - 同じ **Summary** 画面下部の **Artifacts** セクション（`coverage-report` / `AudioEffector-Release-Publish`、保持期間 14 日）

---

## 4. 関連 Issue / PR

- 構築 Epic: [#971](https://github.com/taketonnbo/Audio_Effector/issues/971)（子 Issue: `#972` / `#973` / `#974` / `#975`、統合 PR: [#981](https://github.com/taketonnbo/Audio_Effector/pull/981)）
- インストーラー・リリース公開基盤（別責務）: [#757](https://github.com/taketonnbo/Audio_Effector/issues/757) / [#759](https://github.com/taketonnbo/Audio_Effector/issues/759)
