# lgpwmng

自治体業務システム向けのログイン情報入力補助を行う Chrome 拡張（Manifest V3）です。

汎用パスワードマネージャの再実装ではなく、**自治体業務システムに多い「複数項目・複数アカウントのログイン画面」へ、安全かつ素早く認証情報を入力する**ことに特化しています。

- 外部 API・クラウド・CDN を一切利用しません（閉域環境で動作します）
- 認証情報は Web Crypto API（PBKDF2 + AES-GCM）で暗号化して端末内にのみ保存します
- ログインボタンの自動押下は行いません。最終的なログイン操作は利用者が行います

現在のバージョン: v0.6.0 — 各バージョンの変更内容は [release-note.md](release-note.md) を参照してください。

- 利用ガイド（サービス登録・複数アカウント・バックアップ・アカウント共有）: [docs/user-guide.md](docs/user-guide.md)
- プライバシーポリシー: [PRIVACY.md](PRIVACY.md) / <https://yantkys.github.io/lgpwmng/privacy.html>
- 動作確認用デモ（Reviewer Demo）: <https://yantkys.github.io/lgpwmng/reviewer-demo.html>
- 開発・配布の情報: [8. 開発者向け情報](#8-開発者向け情報)

---

## 1. lgpwmng とは

自治体の業務システムでは、次のようなログイン画面が珍しくありません。

- ID / パスワード以外に、自治体コード・団体コード・所属コード・職員番号・第二パスワード・PIN などの入力欄がある
- 同一ドメイン配下でも、パス違いで別システムのログイン画面になっている
- 1 つのシステムに「通常業務用」「管理者用」など複数のアカウントを使い分ける必要がある

Chrome 標準のパスワード管理はこうした画面を想定していないため、
「入力欄の一部しか自動入力されない」「アカウントを取り違える」といった問題が起こります。

lgpwmng は、**サービス単位で任意の入力項目を定義**し、
**登録済みの値をまとめて入力する**ことでこれを補完します。

Chrome 標準のパスワード管理との違いは、[利用ガイドの 7.](docs/user-guide.md#7-chrome-標準パスワードマネージャとの違い) にまとめています。

## 2. 想定利用環境

| 項目 | 内容 |
| --- | --- |
| ブラウザ | Google Chrome / Chromium 116 以上（Manifest V3） |
| OS | Windows / macOS / Linux（拡張が動作する環境） |
| ネットワーク | 閉域（LGWAN 等）で利用可能。拡張は外部通信を行いません |
| 配布方法 | Chrome ウェブストア（公開準備中）、または組織内での手動配布 |
| 権限 | `activeTab` / `scripting` / `storage` のみ |

`<all_urls>` などの広範な恒久権限は要求しません。ページへのアクセスは、
**利用者が拡張アイコンを操作したタイミング**に限られます（常駐 content script はありません）。

## 3. インストール方法

### 3.1 Chrome ウェブストアから

公開準備中です。公開後は、ストアのページからインストールできます。
申請に必要な資料と手順は [docs/webstore/checklist.md](docs/webstore/checklist.md) にまとめています。

### 3.2 手動で読み込む（組織内配布・開発時）

1. 本リポジトリの内容を、端末内の任意のフォルダへ配置します（例: `C:\tools\lgpwmng`）。
2. Chrome で `chrome://extensions` を開きます。
3. 右上の **デベロッパーモード** を有効にします。
4. **パッケージ化されていない拡張機能を読み込む** をクリックし、`manifest.json` があるフォルダを選択します。
5. ツールバーに lgpwmng のアイコンが表示されれば読み込み完了です（必要に応じてピン留めしてください）。

> 組織内へ展開する場合は、フォルダごと配布するか、`npm run package` で生成される
> `dist/lgpwmng-webstore-v<version>.zip`（リリースタグの workflow が GitHub Release へ添付します）を展開したものを配布してください。
> 内容は同じです。署名済み CRX での配布は、実機での導入可否が**未検証**です
> （[docs/internal-crx-distribution.md](docs/internal-crx-distribution.md)）。

## 4. 基本的な使い方

### 4.1 データ利用への同意とマスターパスワードの設定（初回のみ）

1. 拡張アイコンをクリックします。
2. **「lgpwmng のデータ利用について」** が表示されます。扱う情報（現在のページの URL・入力欄の
   情報・入力済みの値）と、外部送信しないことを確認し、「同意して利用を開始」を押します。
   - **同意するまで、現在のタブの URL を取得しません。** ページへのコード注入も行いません。
   - 同意の記録は開示バージョンだけで、認証情報は含みません。2 回目以降は表示されません。
     現在の状態は設定ページの「この拡張について」で確認できます。
3. マスターパスワード（8 文字以上）を 2 回入力し、「設定する」を押します。

登録した認証情報はこのパスワードから導出した鍵で暗号化されます。
**マスターパスワードは保存されないため、忘れると登録済みの認証情報を復元できません。**

### 4.2 ログイン画面の登録（初回のみ）

1. 業務システムのログイン画面で、ユーザーID・パスワードなどをいつもどおり入力します。
2. 拡張アイコン →「このログイン画面を設定」をクリックします。
3. 設定ページに、ページ上の入力欄が候補として表示されます。項目名は自動で推定されますが**初期値です**。
   必ず内容を確認し、サービス名・URL 条件・アカウントを確認して「保存」を押します。
   新規登録のとき、ログイン画面に入力済みだった値は「標準ユーザー」アカウントの初期値になります。

URL 条件の考え方、複数の項目・アカウント、frame / iframe の画面などは [利用ガイド](docs/user-guide.md#2-サービス登録方法) を参照してください。

### 4.3 ログイン情報の入力

1. 対象のログイン画面を開いた状態で、拡張アイコンをクリックします。
2. 現在の URL に対応するサービスが判定され、アカウント一覧が表示されます。
3. アカウントを選び、「ログイン情報を入力」を押します。
4. 登録済みの項目に値が入力されます。**ログインボタンは押されません**ので、内容を確認のうえ利用者自身がログイン操作を行ってください。

入力の直前に、現在のタブの URL が選択中のサービスの登録条件に一致するかを再確認します。
popup を開いた後にページが遷移した場合など、条件に一致しなくなっていれば **1 項目も入力しません**。
入力結果は項目ごとに表示されます。警告（入力欄を特定できない等）の意味は [利用ガイドの 1.](docs/user-guide.md#1-入力結果の見方) を参照してください。

管理者区分のアカウントは、既定では選択されず、使用の確認が必要です（[利用ガイドの 3.3](docs/user-guide.md)）。
マスターパスワードの変更、バックアップ・復元、アカウント共有は、設定ページ（拡張アイコン →「サービス一覧」）の
「マスターパスワード / バックアップ」タブから行います（[利用ガイド](docs/user-guide.md)）。

## 5. ドキュメント

| 知りたいこと | 場所 |
| --- | --- |
| サービス登録・複数アカウント・マスターパスワード・バックアップ・アカウント共有の詳細 | [docs/user-guide.md](docs/user-guide.md) |
| 取り扱う情報・保存方法・外部送信しないこと | [PRIVACY.md](PRIVACY.md) / <https://yantkys.github.io/lgpwmng/privacy.html> |
| 各バージョンの変更内容・Vault の形式変更の有無 | [release-note.md](release-note.md) |
| Chrome ウェブストアの申告資料・申請チェックリスト | [docs/webstore/](docs/webstore/)（入口は [checklist.md](docs/webstore/checklist.md)。[single-purpose](docs/webstore/single-purpose.md) / [permissions](docs/webstore/permissions.md) / [privacy-practices](docs/webstore/privacy-practices.md) / [remote-code](docs/webstore/remote-code.md) / [listing-ja](docs/webstore/listing-ja.md)） |
| 審査用テスト手順・Reviewer Demo | [docs/webstore-review.md](docs/webstore-review.md) / <https://yantkys.github.io/lgpwmng/reviewer-demo.html> |
| 庁内テスト配布（署名済み CRX + IIS）の検証手順 | [docs/internal-crx-distribution.md](docs/internal-crx-distribution.md) |

## 6. セキュリティ上の注意

実装上の方針:

- `chrome.storage.local` には **暗号化済み Vault のみ** を保存します（平文保存はしません）。
- 鍵導出は PBKDF2-SHA256（310,000 回、16 バイトソルト）、暗号化は AES-GCM 256bit。独自暗号は実装していません。
- アンロック中の導出鍵は `chrome.storage.session`（`TRUSTED_CONTEXTS`）にのみ保持し、ブラウザ終了時に破棄されます。
  復号済みの Vault は Service Worker のメモリ上にのみ存在し、永続化しません。
- ページ側（content script 相当の注入コード）へ Vault 全体を渡しません。
  **入力が必要になった項目の値だけ**を、入力実行時に引数として渡します。
- 常駐 content script は登録せず、利用者が拡張を操作したときだけ `chrome.scripting` で注入します。
- **入力直前に URL を二重に確認します。** background で現在のタブ URL を取得して照合し、
  さらに注入したコード自身がページの `location` を再確認します。URL を取得できない場合も入力しません。
- **秘密項目は入力欄の特定が確実な場合のみ入力します。** 識別情報の一致が弱い場合、通常項目は警告付きで
  入力しますが、パスワード等の秘密項目は入力せず、設定の更新を促します。
- 秘密情報を `console` へ出力しません。ページ走査結果に入力欄の値は含めません。
- **初回の同意を得るまで、ページに関わる処理を一切行いません。** URL の取得・走査・入力の各要求は、
  画面側だけでなく Service Worker 側でも同意済みかを確認します。

利用上の注意:

- **端末の管理が前提です。** OS アカウントを共有している端末では、ロック状態でも
  暗号化ファイル自体は取得され得ます。共有端末での利用は避けてください。
- マスターパスワードは十分な長さのものを設定し、他システムと使い回さないでください。
- 席を離れる際は「ロック」を実行してください（一定時間で自動的にロックする設定はありません）。
- 拡張のデベロッパーモード読み込みは、フォルダの改変が拡張の挙動に直結します。
  配布フォルダは書き込み権限を制限してください。
- 入力先が意図した入力欄か、入力後に必ず目視で確認してください。

## 7. 既知の制限

利用前に知っておく必要がある制約のみを挙げます。

- **Shadow DOM 内の入力欄には対応していません。** 走査の候補に現れないため、
  Shadow DOM でログインフォームを構成している画面では登録できません。
- **画面遷移型（ID 入力 → 次画面でパスワード）のログイン**は、1 つのサービスとしてまとめて
  入力できません。画面ごとに別サービスとして登録し、画面ごとに入力してください。
- **入力欄が JavaScript で動的に生成される画面**では、入力欄が表示された状態で
  「このログイン画面を設定」を実行してください。表示されていない入力欄は候補に現れません。

## 8. 開発者向け情報

ビルド工程・依存パッケージはありません（`package.json` に依存関係なし、ツールは Node 標準のみ）。
`src/` を直接編集して動作を確認できます。

### 8.1 ファイル構成

```text
manifest.json               拡張定義（権限は activeTab / scripting / storage のみ）
icons/                      アイコン
LICENSE                     MIT License（対象範囲は「15. ライセンス」）
src/
  lib/
    bytes.js                Base64・UTF-8 変換
    crypto.js               PBKDF2 / AES-GCM（Web Crypto API）
    model.js                Vault のデータモデルと正規化
    match.js                URL（origin + pathname）によるサービス判定
    frame.js                frame / iframe 識別情報の正規化・比較
    url.js                  URL 解釈・パス正規化（match.js / frame.js 共用）
    capture.js              走査候補と取得済み現在値（capture）の対応付け
    share.js                アカウント共有（選択抽出・検証・インポート計画・マージ）のロジック
    messages.js             拡張内メッセージ種別
  background/
    service-worker.js       メッセージ処理・注入の実行
    consent.js              データ利用への初回同意の記録・確認
    vault-store.js          暗号化保存・ロック状態管理・バックアップ/共有の入出力
    page-agent.js           ページ内で実行する走査 / 入力 / 現在値取得 / 強調表示処理
  ui/
    ui.css                  共通スタイル（popup を含む全画面で共用）
    fluent.css              設定画面・ログイン画面設定向けの見た目の規則（body.fluent 配下に限定。popup には適用しない）
    dom.js                  DOM ヘルパー
    download.js             JSON ファイルのダウンロード補助（バックアップ／共有で共用）
    account-editor.js       アカウント一覧・値編集の共通 UI（options / setup 共用）
  popup/                    popup（アカウント選択と入力）
  options/                  設定ページ（サービス編集・パスワード・バックアップ・アカウント共有）
    service-editor.js       サービス 1 件分の編集 UI
    share-panel.js          アカウント共有の UI（共有用エクスポート／インポート）
  setup/                    ログイン画面設定ページ（入力欄の対応付け）
test/                       自動テスト（`npm test` / node:test。ブラウザ不要）
tools/                      公開用 ZIP の生成・CRX の検証・公開ドキュメントの生成（Node 標準のみ）
docs/                       GitHub Pages で公開するドキュメントと審査用デモ
  webstore/                 Chrome ウェブストアの申告資料・掲載文案・チェックリスト
PRIVACY.md                  プライバシーポリシー（docs/privacy.html の出典）
```

### 8.2 開発時の読み込みと確認

- 読み込み: [3.2](#32-手動で読み込む組織内配布開発時) と同じ手順で、リポジトリのルート（`manifest.json` のあるフォルダ）を読み込みます。
  コードを変更したら `chrome://extensions` で拡張を再読み込みしてください。
- テスト: `npm test`（`node --test`。ブラウザ不要、CI は Node.js 22）。

  | ファイル | 主な内容 |
  | --- | --- |
  | `test/match.test.js` / `test/model.test.js` | URL 判定、データモデル |
  | `test/capture.test.js` | 入力欄候補と取得済み現在値の対応付け |
  | `test/consent.test.js` | 初回の同意の記録・確認 |
  | `test/vault-store.test.js` / `test/share.test.js` | 暗号化保存、マスターバックアップ、アカウント共有 |
  | `test/package.test.js` | 公開準備の静的検査（権限、外部通信・リモートコードがないこと、公開用 ZIP の内容、申告資料とプライバシーポリシーの整合、バージョン整合） |
  | `test/internal-crx.test.js` | CRX の検証ツールと、CRX 生成 workflow の安全条件 |

### 8.3 配布物の作成

| 目的 | コマンド / 仕組み | 成果物 |
| --- | --- | --- |
| Chrome ウェブストア用 ZIP | `npm run package`（GitHub Actions の `webstore-package` でも生成・検証） | `dist/lgpwmng-webstore-v<version>.zip`（`dist/` は Git 管理外） |
| 庁内テスト用の署名済み CRX | リリースタグ `v*` で `internal-crx` workflow が生成し、GitHub Release へ ZIP とともに添付 | `lgpwmng-v<version>.crx`（署名鍵は GitHub Secrets に固定で保管。鍵の作成・保管・手順は [docs/internal-crx-distribution.md](docs/internal-crx-distribution.md)） |
| `docs/privacy.html` | `npm run docs`（`PRIVACY.md` から生成。内容の一致はテストが検査） | `docs/privacy.html` |

公開用 ZIP の対象は `manifest.json` / `icons/` / `src/` / `LICENSE` のみで、`test/` `docs/` `tools/` などの開発用ファイルは含まれません
（許可リストは `tools/webstore-package.mjs` の `PACKAGE_ROOTS`）。CRX はこの ZIP を展開して作るため、中身は同一です。
署名鍵（秘密鍵）はリポジトリ・ログ・成果物に含めず、Pull Request の実行にも渡しません。
Chrome ウェブストアへの申請作業は [docs/webstore/checklist.md](docs/webstore/checklist.md) に従います。
**IIS のリンクからの任意インストールが可能かは、実機で未検証です。**

### 8.4 変更時の注意

- **Vault の形式**（`src/lib/model.js` の `schemaVersion`、現在 3）を変えた場合は、[release-note.md](release-note.md) に明記します。
- **権限・外部通信**: 権限は `activeTab` / `scripting` / `storage` のみです。広範な URL 権限、外部通信、外部 URL の参照、
  文字列からのコード生成、`console` 出力は `test/package.test.js` が禁止しています。
- **データ利用の同意**: 扱う情報の内容を変えた場合は、同意のバージョン（`src/background/consent.js` の `CONSENT_VERSION`）を上げて再同意を求めます。
- **ページへ注入するコード**（`src/background/page-agent.js`）は `chrome.scripting.executeScript` で文字列化されるため、外部の変数・`import` を参照しない自己完結した実装にします。
- **スタイル**: `src/ui/ui.css` は popup を含む全画面で共用です。設定画面・ログイン画面設定向けの見た目は `src/ui/fluent.css`（`body.fluent` 配下に限定）に置き、popup へ影響させません。
- **バージョン**: `manifest.json` の `version`・本書の「現在のバージョン」・`release-note.md` の先頭の見出しを揃えます（`npm test` が検査）。
  画面のバージョン表示は manifest から取得し、ソースへ直書きしません。
- **ストアへの申告・プライバシーポリシー**: 取り扱う情報や挙動を変えたときは、`PRIVACY.md`（変更後は `npm run docs`）と
  `docs/webstore/` の申告資料も合わせて更新し、実際の挙動と食い違わせないでください。

## 9. ライセンス

このリポジトリの自作成果物は [MIT License](LICENSE)（Copyright (c) 2026 YanTKYS）で提供します。
他の開発者・自治体が、利用・改変・再配布できます。

**MIT の対象**

- 拡張本体（`manifest.json` / `src/`）、`test/`、`tools/`、`.github/`
- 自作の文書（README・PRIVACY.md・release-note.md・`docs/` の資料と審査用デモ）
- `icons/`（青 `#1b64c4` の角丸正方形に白の南京錠を配した 4 サイズ）

**MIT の対象外（このライセンスを適用しません）**

- 利用者のデータ: 登録した認証情報、暗号化 Vault、マスターバックアップ、共有用ファイル
- 組織固有の URL・設定・サービス定義
- CRX の署名鍵（秘密鍵）。リポジトリには置かず、GitHub Secrets で管理します
- Chrome 本体、Chrome ウェブストア、GitHub などの外部製品・サービス（各提供元の条件に従います）
- 第三者の商標・ロゴ・素材（現在このリポジトリには含まれていません。含める場合は、元のライセンスと著作権表示を残します）

**第三者のコード・素材の確認結果（v0.6.0 時点）**

- 外部ライブラリ: ありません（`package.json` に依存関係なし。実行時に使うのは Web Crypto API と Chrome 拡張 API、ツールは Node 標準のみ）。
  ビルド済み・minify 済みの第三者コードも含みません。
- フォント: Segoe UI などの OS 付属フォント名を CSS で指定するだけで、フォントファイルは同梱・配信していません。
- 外部の CDN・Web フォント・外部通信: ありません。

配布物（`npm run package` で作る公開用 ZIP と、その ZIP から作る庁内テスト用 CRX）には、直下に `LICENSE` を同梱します。
