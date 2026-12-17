# 情報科学演習 I,II レポート　テンプレート

- 目次
  - [1.基本的な使い方](#1-基本的な使い方)
  - [2.具体的な作業内容](#2-具体的な作業内容)
    - [2.1 自分用のリモートリポジトリの作成](#21-自分用のリモートリポジトリの作成)
    - [2.2 執筆環境の起動](#22-執筆環境の起動)
    - [2.3 レポート作成ワークフロー](#23-レポート作成ワークフロー)
    - [2.4 完成・提出完了](#24-完成提出完了)
    - [2.5 Webサーバ（www-st）への公開](#25-webサーバwww-stへの公開)
  - [3.レポートの書き方 (index.html の更新)](#3-レポートの書き方-indexhtml-の更新)
    - [3.1 情報科学演習x のレポートとしての注意事項](#31-情報科学演習x-のレポートとしての注意事項)
    - [3.2 日本語的な注意事項](#32-日本語的な注意事項)
    - [3.3 HTML的な注意事項](#33-html的な注意事項)
    - [3.4 textlintによるチェック](#34-textlintによるチェック)
    - [3.5 HTML品質検証](#35-html品質検証)
    - [3.6 品質レポートの見方](#36-品質レポートの見方)
  - [4.おまけ](#4-おまけ)

## 1. 基本的な使い方

**Step 1: リポジトリ準備**
1. 自分のレポートリポジトリを作成（自動セットアップ推奨）
2. VS Code + DevContainerで開発環境を構築

**Step 2: レポート作成サイクル**
1. **draft ブランチで作業** → `0th-draft` から始まり、PR 作成のたびに次稿ブランチが自動作成される
2. **レポート作成** → `index.html`を編集、リアルタイム品質チェック
3. **Pull Request提出** → 前稿ブランチ（初回は `main`）を base にして提出、自動品質検証・レビュー対象登録
4. **フィードバック対応** → 指摘に対応し、次稿ブランチで改稿を続ける

**Step 3: 完成・提出**
- 🔄 修正必要な場合、次稿ブランチで改善継続
- ✅ 承認後、`final`タグを付けて提出完了

### 📋 提出フローの特徴
- **品質保証**: 自動的なHTML/日本語チェック
- **段階的改善**: ドラフト版による反復改善
- **透明性**: すべての変更履歴・コメントが記録
- **効率性**: VS Codeでのリアルタイムフィードバック

> この draft PR サイクル（PR はマージせずクローズ・次稿ブランチ自動作成などの共通ルール）の全体像は [STUDENT-WORKFLOW.md](https://github.com/smkwlab/latex-ecosystem/blob/main/docs/STUDENT-WORKFLOW.md)、GitHub Desktop とブラウザの操作手順は [GITHUB-DESKTOP-GUIDE.md](https://github.com/smkwlab/latex-ecosystem/blob/main/docs/GITHUB-DESKTOP-GUIDE.md) にまとまっています。
> 本 README は情報科学演習レポート固有の手順を説明します。

## 2. 具体的な作業内容

### 2.1 自分用のリモートリポジトリの作成

#### 🚀 方法1: 自動セットアップ（推奨）

**前提条件:**

Docker Desktop・GitHub Desktop・GitHub CLI (gh) が必要です。
インストール方法と、Windows で必要な WSL の準備は
[リポジトリ作成の前提条件](https://github.com/smkwlab/student-repo-management/blob/main/docs/PREREQUISITES.md) を参照してください。

**準備:**

GitHub CLI にログインしているか確認してください：

```bash
gh auth status
```

`Logged in to github.com` と表示されれば、そのまま次へ進みます（`gh auth login` をやり直す必要はありません）。
表示されない場合や `gh` コマンドが見つからない場合は、[リポジトリ作成の前提条件](https://github.com/smkwlab/student-repo-management/blob/main/docs/PREREQUISITES.md) を参照してください。

**リポジトリ作成:**

```bash
bash <(curl -fsSL https://repo-setup.smkwlab.net) ise
```

> 💡 短縮 URL `https://repo-setup.smkwlab.net` は安定版（最新の v1 系）の `setup.sh` を配信します。
> 末尾の `ise` が文書タイプとして渡されます。

**実行手順:**
1. 上記コマンドを実行（macOS のターミナルまたは Windows の WSL 内）
2. 学籍番号・課題種別・レポート番号を入力
3. 自動でリポジトリ作成・セットアップ完了

#### 方法2: 手動セットアップ
1. ブラウザで[このリポジトリー](https://github.com/smkwlab/ise-report-template)にアクセスし `Use this template`  ボタンをクリック
1. リポジトリ作成画面になる
   - `Owner` は `smkwlab` のまま
   - `Repository name` は、 `k99rs999-ise-report1` のように自分の学籍番号を入れ、さらに情報科学演習I(あるいはII)のレポートであることが分かるような名前にする
     - 前期の **情報科学演習I** と後期の **情報科学演習II** では別のリポジトリーを作る
   - 公開範囲は `Private` のまま
1. `Create repository from template` ボタンをクリック

### 2.2 執筆環境の起動

1. 作成されたリポジトリーの画面で `Code` → `Open with GitHub Desktop` をクリックしてクローン
2. `Open in Visual Studio Code` で VS Code を開き、DevContainer 環境を開始
3. `Current Branch` が `0th-draft` になっていることを確認

セットアップ完了時点で、`main`（テンプレート・最終版管理用）と `0th-draft`（初回作業用）のブランチが作成済みである。

クローン・ブランチ切り替え・commit & push・PR 作成の操作手順は [GITHUB-DESKTOP-GUIDE.md](https://github.com/smkwlab/latex-ecosystem/blob/main/docs/GITHUB-DESKTOP-GUIDE.md) を参照。

### 2.3 レポート作成ワークフロー

各稿で次を繰り返す。

1. **レポート編集**: `index.html` を編集（保存時に textlint・HTML 検証が自動実行）。
   必要に応じて画像・CSS を追加してよい
2. **プレビュー確認**: Live Preview で表示を確認
3. **commit & push**: GitHub Desktop で変更をコミットし、`Push origin` で反映
4. **Pull Request 提出**: タイトルは現在のブランチ名（例: `1st-draft`）、説明欄に変更点・工夫点を記述
   - **base は前稿ブランチ**にする（例: `base: 0th-draft` ← `compare: 1st-draft`）。
     最初の `0th-draft` の PR だけ `base: main`
   - PR 提出後、次稿ブランチが自動作成され、PR 画面に品質レポートが生成される
5. **フィードバック対応**: PR のコメント・指摘を確認して修正し、自動作成された次稿ブランチで次の稿へ進む

サイクル全体のルール（PR はマージせずクローズ、など）は [STUDENT-WORKFLOW.md](https://github.com/smkwlab/latex-ecosystem/blob/main/docs/STUDENT-WORKFLOW.md) にまとまっている。

### 2.4 完成・提出完了

教員の OK 判定後、最新コミットに **`final`** タグを付けて push すると提出完了である。
タグの付け方は [GITHUB-DESKTOP-GUIDE.md の「タグを付ける」](https://github.com/smkwlab/latex-ecosystem/blob/main/docs/GITHUB-DESKTOP-GUIDE.md#8-タグを付ける) を参照。

### 2.5 Webサーバ（www-st）への公開

レポートは学科のWebサーバ（www-st）にも公開する。
公開のタイミングは担当教員の指示に従うこと。

公開先ディレクトリは科目ごとに異なる。

- **情報科学演習I（前期）**: `~/public_html/semi3a/`
- **情報科学演習II（後期）**: `~/public_html/semi3b/`

```bash
# HTML・CSS・画像を自分の public_html にアップロード
# （user は自分のアカウント名に置き換える。情報科学演習IIでは semi3a を semi3b にする）
scp *.html *.css *.png user@www-st.cse.kyusan-u.ac.jp:public_html/semi3a/

# 公開されたことを確認
curl -I https://www-st.cse.kyusan-u.ac.jp/~user/semi3a/
```

ブラウザで `https://www-st.cse.kyusan-u.ac.jp/~user/semi3a/` を開いて表示を確認してもよい。

## 3. レポートの書き方 (index.html の更新)

### 3.1 情報科学演習x のレポートとしての注意事項

- 情報科学演習I のレポートにおけるプログラミングテストに関する記述では、すべての問題について記述すること
- 情報科学演習II のレポートにおいては、チームメンバーについても記述すること

### 3.2 日本語的な注意事項

- である体で書くこと
- 長い文を書かず、適切に文を分割すること
  - 「が」で続けるのは良くない
- 適切な内容で段落を分割すること
- 文の途中に箇条書きを入れないこと
- すべての図や表は本文中で参照すること
- まとめは感想ではない。
  - 今後の課題を除いて、それ以前の本文で記述されていないことを、まとめに書いてはいけない

### 3.3 HTML的な注意事項

- title 要素と h1 要素にレポートのタイトルを記述
- header 要素中の author クラスが指定された p 要素に著者情報を記述
- 報告書本体は h2 以下のレベル (h2, h3, h4,...) で構造を作る 各 hX 要素には自動で採番される
  - h2 の構成については、このまま変更なしで問題ないと思われる
- 日本語のレポートらしくするために p 要素については先頭行の行頭に空白が入るようにしてある
  - しかし、これが気に入らない場合はスタイルを変更してよい
- 図や表にはキャプションを入れる。
  入れ方は[sample-index.html](../sample-index.html)を参考にすること
- プログラムを記述する際には、< の後に空白を入れるように注意すること。
 空白がないと HTML の開始タグと誤認識され表示が乱れる。
- 段落を書くときも、1文1行で記述すること
  - 差分が見やすいし、編集指示も出しやすい

### 3.4 textlintによるチェック

このリポジトリは`textlint`による機械的な表記のチェック機能をインストール済み。
情報科学演習用に最適化された設定で、レポートの品質向上を支援する。

1. `VS Code`でファイルを保存すると`問題`ウィンドウに`textlint`の実行結果が表示される
2. 指摘内容にしたがって文章を推敲すること
3. 情報科学演習特有の用語（プログラミング、アルゴリズム等）が適切に処理される
4. 学術文書向けに文章長制限を100文字に設定済み
5. URL・メールアドレスは文章長チェックから除外される

### 3.5 HTML品質検証

Pull Request作成時に自動的にHTML品質検証が実行される。

**検証項目:**
- **W3C HTML5準拠チェック**: 標準的なHTML構文の検証
- **HTMLHint品質チェック**: セマンティックHTMLの推奨事項
- **アクセシビリティチェック**: 画像のalt属性、見出し構造の確認
- **CSS構文チェック**: スタイルファイルの基本的な構文検証

**確認方法:**
1. Pull Request作成後、`Actions`タブで検証結果を確認
2. 検証完了後、PR画面下部に品質レポートが自動生成される
3. ⚠️ 警告がある場合は、指摘内容を確認して修正すること

### 3.6 品質レポートの見方

Pull Request作成時に以下の情報を含む詳細レポートが生成される。

**📊 HTML Quality Report**
- **検証結果**: 各品質チェックの実行状況
- **ファイル分析**: 処理されたHTMLファイル数、CSSファイル数
- **品質ガイドライン**: 改善のための具体的な指針
- **設定ファイル**: 使用している品質設定の説明

**対応方法:**
- ✅マークの項目: 問題なし
- ⚠️マークの項目: 確認・修正推奨
- エラーが表示された場合: 該当箇所を修正して再提出

## 4. 開発環境・品質管理システム

### 4.1 DevContainer開発環境

このテンプレートは、**VS Code + DevContainer**による統一開発環境を提供する。

**環境構成**：
- **Base OS**: Alpine Linux（軽量・高速）
- **Node.js**: textlint・品質ツール実行
- **Extensions**: HTML/CSS/Japanese入力支援
- **自動設定**: 開くだけで全ツールが利用可能

**利用方法**：
1. VS Codeで「Dev Containers: Reopen in Container」を実行
2. 自動的に開発環境が構築される
3. ファイル保存時に自動品質チェック実行
4. リアルタイムフィードバックによる高品質レポート作成

### 4.2 統合品質管理システム

このテンプレートには、レポートの品質を自動的に検証するシステムが組み込まれている。

#### 📝 リアルタイム品質チェック（VS Code内）
- **textlint**: 日本語文書検証（である調、文長制限、専門用語）
- **HTML5 Validator**: W3C準拠チェック
- **Live Preview**: 即座な表示確認

#### 🔍 Pull Request時自動検証
- **W3C HTML5準拠チェック**: 標準的なHTML構文の検証
- **HTMLHint品質チェック**: セマンティックHTMLの推奨事項
- **アクセシビリティチェック**: 画像alt属性、見出し構造
- **CSS構文チェック**: スタイルファイルの基本的な構文検証

#### 📊 自動品質レポート生成
- Pull Request作成時に詳細な品質分析レポートを自動生成
- 改善点の具体的な指針を提供
- 段階的品質向上のための継続フィードバック
