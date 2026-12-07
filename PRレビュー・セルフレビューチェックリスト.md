# PRレビュー・セルフレビューチェックリスト

本ページは、**PR 作成前のセルフレビュー（内部レビュー）** および **PR 作成後のコードレビュー** で共通利用するチェック一覧です。  
本プロジェクトの各種ルール（`.agents/rules/`）および設計書（`設計/`）に定義された必須基準を集約しています。

---

## クイック検証コマンド（レビュー前後に実行）

セルフレビュー・PR レビュー時は、まず以下の統合検証ハーネスを実行してください（詳細は `.agents/rules/loop_engineering_rules.md` / `.agents/rules/build_rules.md` 参照）。

```powershell
# 推奨: 統合検証ハーネス（隔離ビルド・全5テストプロジェクト・仕様書同期・XAML検証・DDD検証等を一括実行）
.\tools\verify_loop.ps1 -Full

# コミット粒度・変更行数の確認（巨大単一コミットになっていないか確認）
git log develop..HEAD --stat
```

個別に実行する場合は以下を使用します：

```powershell
# 1. 隔離ビルド＆全単体テスト（Artifacts Output Layout で出力先を分離）
dotnet build AudioEffector.sln -p:UseArtifactsOutput=true -p:ArtifactsPath="$(Get-Location)\.agent_build"
dotnet test AudioEffector.sln -p:UseArtifactsOutput=true -p:ArtifactsPath="$(Get-Location)\.agent_build" --no-build
Remove-Item -Recurse -Force -Path '.agent_build' -ErrorAction SilentlyContinue

# 2. XAML バインディング静的検証・固定インデクサチェック（XAML 変更時は必須）
python tools/check_equivalence.py --indexer

# 3. 仕様書同期チェック（変更コードに対応する異本仕様書の更新漏れ確認）
python tools/check_spec_sync.py --base develop --strict
```

---

## 1. Git・ブランチ・PR 運用ルール
> 参照: `.agents/rules/branch_operation_rules.md` / `git_operation_rules.md` / `issue_pr_rules.md`

- [ ] **Base ブランチが `develop` である**（`main` への直接 PR / マージは禁止）
- [ ] **作業ブランチが最新の `develop` から派生し、命名規則に従っている**（`<Type>/<Issue番号>-<簡潔な説明>` 例: `feat/103-all-songs-view`）
- [ ] **コミット粒度が適切に分割されている（巨大単一コミットの禁止）**
  - 機能実装・UI 実装・DI/結合・テスト追加・リファクタリング・ドキュメント更新など、**異なる種類やレイヤーの変更を 1 コミットに混ぜていないこと**
  - `git add .` による一括コミットではなく、意味のある単位でファイルを指定して分割コミットしていること
  - **目安**: 1 コミットで 500〜1,000 行超・複数レイヤーにまたがる巨大な変更になっていないこと（新規画面＋ViewModel＋DI 連携＋単体テストを 1 コミットにまとめる等は NG）
  - `git log develop..HEAD --stat` を見て、レビュアーが変更のストーリーや意図を順に追える構成になっていること
- [ ] **コミットメッセージが規約に準拠している**
  - 形式: `<Type>: <Emoji> #<Issue番号> <Subject>`
  - 日本語・現在形・20〜30 文字目安で変更内容が具体的に分かること
  - コミットの種別と `Type`（`feat` / `fix` / `test` / `refactor` / `docs` / `chore` 等）が一致していること
- [ ] **PR タイトルが命名規則に従っている**
  - `[機能追加]` / `[バグ修正]` / `[UI改修]` / `[リファクタ]` など半角 `[]` プレフィックスを使用（`feat:` 等の英語プレフィックスは使用しない）
- [ ] **PR 本文に必須項目が記載されている**
  - 先頭に Issue リンク（`Closes #<Issue番号>` または `Resolves #<Issue番号>`）
  - 概要 / 対応内容 / 確認事項（チェックリスト）
- [ ] **不要ファイル・追跡対象外ファイルが混入していない**（`bin/`, `obj/`, `.agent_build/`, `*.log`, 一時ファイル `pr_desc.md` 等）

---

## 2. アーキテクチャ・責務分離・DI・ライフサイクル
> 参照: `設計/詳細設計/アーキテクチャ/アーキテクチャ全体設計書.md`

- [ ] **4 層アーキテクチャの依存方向を遵守している**
  - `Domain` 層に WPF・NAudio・TagLib・ファイル I/O 等の外部依存を持ち込んでいないこと
  - `Presentation` 層・`Application` 層から `Infrastructure` 層の具象クラスへ直接依存していないこと
  - 新規ファイルの配置ディレクトリと名前空間（`AudioEffector.<Layer>.*`）が規約通りであること
- [ ] **DI コンテナ登録とライフサイクルが適切である**（`DependencyInjection.cs`）
  - 新規 ViewModel / Service の登録漏れがないこと
  - Singleton として共有されるインスタンスを別クラスから安易に `Dispose()` していないこと
- [ ] **イベント購読・リソースの解放漏れがない**
  - `IDisposable` の実装およびイベント購読解除（`-=`）が漏れなく行われていること（`CA2000` 対策）
  - 匿名ラムダで長期ライフサイクルのイベントを購読したままリークさせていないこと
- [ ] **イベントとサービスの二重呼び出し・副作用競合がない**
  - ViewModel 間のイベント通知先（例: `MainViewModel` → `PlayerControlViewModel`）と呼び出し元で、同一のサービス処理（例: `IAudioService.SetPlaylist` 等）を重複実行していないこと
  - 再生状態・シャッフル状態・選択状態などが複数箇所で矛盾していないこと

---

## 3. コーディング規約・静的解析・XML ドキュメント
> 参照: `.editorconfig` / `Directory.Build.props`

- [ ] **ビルドエラー 0・警告 0 である**（`CS1591`, `SA1600`, `SA1611`, `SA1615`, `CA1806`, `CA2000` 等）
- [ ] **すべての `public` な型・メソッド・プロパティ・イベントに日本語 XML コメントがある**
  - 末尾の句点（「。」）は付けない
  - 引数があるメソッドは `<param>`、戻り値があるメソッドは `<returns>` を漏れなく記載（`<exception>` / `<value>` は不要）
- [ ] **命名規則に準拠している**
  - インフラ層の非同期メソッドは末尾 `Async` 必須
  - `private` フィールドは `_camelCase`、定数（`const` / `static readonly`）は `UPPER_SNAKE_CASE`
- [ ] **Null 安全と不変性が守られている**
  - `<Nullable>enable</Nullable>` のもとで不要な `!`（null 免除演算子）に頼らず安全に処理されていること
  - 外部公開コレクションは必要に応じて `IReadOnlyList<T>` 等で保護されていること
- [ ] **ソート・比較ロジックの対称性と安定性**
  - 昇順・降順の切り替え時にタイブレーカー（セカンダリソート）が抜けて順序が不安定になっていないこと
  - 文字列比較・書式化に適切な `StringComparison` / `CultureInfo` を指定していること

---

## 4. パフォーマンス最適化（WPF / UI / メモリ）
> 参照: `設計/詳細設計/非機能設計/パフォーマンス.md`

- [ ] **UI スレッドの保護（Throttling / Debouncing / バッチ化）**
  - 高頻度イベントや `ObservableCollection.CollectionChanged` の連続発火（1 件ずつ `Add` される一括読み込み等）で、毎回フル再構築する $O(N^2)$ の UI フリーズが発生しないこと
  - `UpdateSourceTrigger=PropertyChanged` によるリアルタイム検索等で、1 文字入力ごとに重い再計算が走らないようデバウンスを適用していること
- [ ] **不要なプロパティ変更通知を抑止している**
  - `INotifyPropertyChanged` は視覚的な変化を伴う有意な差分がある場合のみ発行すること
  - 同一参照のエイリアスプロパティ等に対して無意味な `OnPropertyChanged` を連発していないこと
- [ ] **大量コレクション表示で UI 仮想化が有効になっている**
  - 親 `ScrollViewer` の内側に `ItemsControl` を配置していないこと（仮想化無効化の禁止）
  - `ListBox` / `ListView` を使用し、以下の 4 属性が指定されていること：
    - `VirtualizingPanel.IsVirtualizing="True"`
    - `VirtualizingPanel.VirtualizationMode="Recycling"`
    - `VirtualizingPanel.ScrollUnit="Pixel"`
    - `ScrollViewer.CanContentScroll="True"`
- [ ] **非表示パネル・オーバーレイの描画抑止**
  - 初期非表示・格納状態のパネルやドロワーは `Visibility="Collapsed"` とし、画面外描画・バインディング起動を抑止していること
- [ ] **高負荷エフェクトの排除**
  - スクロールするリスト行や毎フレーム更新される動的要素に `DropShadowEffect` / `BlurEffect` / `VisualBrush` を使用していないこと
- [ ] **画像リソースのメモリ管理**
  - `BitmapSource` / `BitmapImage` はバックグラウンド生成時に必ず `Freeze()` を呼び出していること
- [ ] **安全な UI ディスパッチ**
  - `Dispatcher` 呼び出し前に `HasShutdownStarted || HasShutdownFinished || CheckAccess()` をガードしていること

---

## 5. UI / XAML・デザインシステム・インタラクション
> 参照: `設計/基本設計/デザインシステム/01_デザイントークン仕様書.md` / `.agents/rules/ui_spec_rules.md` / `tools/check_equivalence.py`

- [ ] **ダークテーマ・ライトテーマ両方で視認性が保たれている**
  - 任意のカラーコード（`#161920`, `#404040`, `White` 等）を XAML に直書きせず、`{DynamicResource ...}` のデザイントークンを使用していること
  - アルバムアート等の暗いオーバーレイ上に配置するアクセント色は、`NeonCyanBrush` ではなく `AlwaysNeonCyanBrush` を使用していること
- [ ] **タイポグラフィ・スペーシング・角丸トークンに準拠している**
  - 4px ベースグリッド、定義済みフォントスケール、角丸トークン（`Radius.Small = 4`, `Radius.Medium = 8` 等）に沿っていること
  - UI 文言の言語（日本語 / 英語）が画面内で統一されていること
- [ ] **XAML バインディングエラー・スコープ不整合・固定インデクサがない**
  - `python tools/check_equivalence.py --indexer` で新規の警告が出ていないこと
  - `ContextMenu`（`PlacementTarget.Tag` 経由）や `RelativeSource` のパスがすべて有効であること
- [ ] **レイアウト崩れ・ズレがない**
  - 別 `Grid` でヘッダーとリストを分ける場合、縦スクロールバー表示時にカラム位置がズレないこと
- [ ] **ユーザー入力・コマンド制御の安全性**
  - `MouseDoubleClick` 等のイベントハンドラで `e.OriginalSource` を検証し、子ボタン（お気に入り等）・スクロールバー・余白のダブルクリックによる誤動作を防いでいること
  - `RelayCommand` の `CanExecute` 条件が非同期処理の結果で変化する場合、`CommandManager.InvalidateRequerySuggested()` で再評価を促していること
- [ ] **実データ供給経路との結合が完結している**
  - 画面に表示・検索・ソート対象としているプロパティ（例: `Track.Genre` 等）が、実アプリの読み込み・スキャン処理（`LibraryViewModel.LoadLibrary()` 等）で実際に設定されていること

---

## 6. テスト品質・仕様書同期
> 参照: `.agents/rules/test_rules.md` / [[CLDD（校合駆動開発）]]

- [ ] **テスト配置・命名・フォーマット規約を遵守している**
  - プロダクションの 5 プロジェクトと 1 対 1 対称なテストプロジェクト（`AudioEffector.Domain.Tests` / `AudioEffector.Application.Tests` / `AudioEffector.Infrastructure.Tests` / `AudioEffector.McpServer.Tests` / `AudioEffector.Tests`）配下に、対称のディレクトリ・名前空間・ファイル名（`<対象クラス名>Tests.cs`）で配置
  - xUnit 使用、`// Arrange` / `// Act` / `// Assert` コメント明記、テスト対象変数名は `sut`
  - メソッド名は `テスト対象の処理_テスト事前条件_期待される結果`（日本語）、各テストに日本語 `<summary>` XML コメント付与
- [ ] **重要パスと境界値がテストされている**
  - 正常系だけでなく、空コレクション・`null`・`CanExecute` 境界値・`Dispose()` 後のイベント非発火・異常系が検証されていること
  - 新規・改修 View がある場合、可能であれば実 View + 実 ViewModel に `BindingErrorTraceListener` を適用してバインディングエラー 0 件を検証していること
- [ ] **テストコードの安全なリソース解放と独立性**
  - `IDisposable` な `sut` / 依存オブジェクトは末尾直書きではなく `using`（または `try/finally`）で確実に破棄していること
  - STA スレッドで `System.Windows.Application` を扱うテストは `finally` で `Dispatcher.CurrentDispatcher.InvokeShutdown()` を呼んでいること
  - テストを通す目的だけでプロダクションコードを不適切に改変していないこと
- [ ] **設計書・仕様書との整合性が取れている**
  - `python tools/check_spec_sync.py --base develop --strict` を実行し、変更コードに紐づく主要仕様書（Primary）の更新漏れがないこと
  - 仕様・UI・永続化・アーキテクチャ境界に変更がある場合は、`設計/` 配下の正本仕様書が [[CLDD（校合駆動開発）]] に従って更新されていること
  - 完全に新しい画面・独立機能カテゴリを新設した場合（通常の改修や補助クラス追加は不要）は、`設計/spec_map.json` へワイルドカード単位で登録し、`python tools/check_spec_sync.py --validate` が通ること
  - PR 本文に「仕様書同期結果（更新ファイル一覧、または更新不要の理由）」およびスコープ外事項（後続 Issue 化項目）が明記されていること

---

## 7. レビュー指摘の重要度基準

PR レビュー時に指摘を分類する際は、以下の 4 段階を基準とします。

| 重要度 | ラベル | 判定基準 | 対応方針 |
| :--- | :--- | :--- | :--- |
| 🔴 **Critical** | マージブロッカー | クラッシュ、データ破損、UI フリーズ（$O(N^2)$ 等）、イベント多重発火による状態破綻、セキュリティ問題 | **マージ前に必須修正** |
| 🟠 **High** | 重大な不具合・機能欠損 | 実運用で機能が動作しない（データ未ロード等）、誤操作による意図しない挙動、明確な仕様違反 | **原則マージ前に修正** |
| 🟡 **Medium** | 品質・保守性・UX 改善 | コミット粒度の過大、**仕様・UI・永続化変更に伴う該当仕様書の未更新**、テーマ視認性低下、レイアウトズレ、デバウンス欠如、ソート不安定、`CanExecute` 連動漏れ、設計の軽微な不整合 | 修正推奨（大きい場合は後続 Issue 化も可） |
| 🟢 **Low** | 軽微・提案 (Nitpick) | テスト拡充提案、`using` 化、文言・コメントの微調整、PR 記述形式の統一 | 任意対応 / 次回反映 |

---

← [[ホームに戻る|Home]]
