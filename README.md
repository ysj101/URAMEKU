# ウラメク — 見えているのは、ほんの一部。

**新聞・雑誌コラージュの世界で、限られた調査予算で証拠を集め、資料を照合・検算し、根拠に基づく記事を作る推理ゲーム。**

> これは「GitHubに置ける開発スターター一式」です。**本番公開可能な完成アプリではありません。** 画像の一部は正式アート承認前、既存試作は統合UIテスト前です。

## 何が入っている？

- MVPの実装タスク（GitHub Issue化可能な**45件**）：[`docs/MVP_IMPLEMENTATION_TASKS.md`](docs/MVP_IMPLEMENTATION_TASKS.md)
- 本番化・配信のタスク（**46件**）：[`docs/PRODUCTION_RELEASE_TASKS.md`](docs/PRODUCTION_RELEASE_TASKS.md)
- 事件7件（標準2件・難関5件）・調査資料40件のゲームデータ：`data/cases/`
- ロゴ・アイコン・UI・背景・事件資料サムネイル・図鑑・音：`public/assets/`
- C-2正本の比較画像と編集用の素材：`design/`
- 各アセットの実在パスとSHA256：[`assets.manifest.json`](assets.manifest.json)
- 収録済みと未完成の分類：[`qa/coverage.json`](qa/coverage.json)
- 静的な操作試作：`prototype/`

## 試作の起動

```bash
python3 -m http.server 8000
```

ブラウザで <http://localhost:8000/prototype/> にアクセス。`file://` ではJSON fetchが制限されるため、ローカルHTTPサーバーで起動。

試作は React/Vite の完成実装ではありません。ブランドとパスをウラメク用に更新したうえで、既存のゲームロジックを保持しています。

## 開発環境

Node.js 26（`.nvmrc`）と npm を使用します。

```bash
npm ci               # 依存の再現インストール
npm run lint         # ESLint
npm run typecheck    # TypeScript 型検査
npm run format:check # Prettier 整形チェック（npm run format で修正）
npm run test         # Vitest（単体テスト）
npm run check        # 上記をまとめて実行
npm run dev          # Vite 開発サーバー（http://localhost:5173）
npm run build        # production ビルド（dist/）
npm run preview      # dist/ をローカル配信して確認
```

`public/` 配下のアセットと `manifest.webmanifest` はビルド時にそのまま `dist/` へコピーされます。

### コミットと PR のメールアドレス保護

公開リポジトリに個人のメールアドレスを残さないため、コミットの author / committer のメール欄、コミットメッセージ全文、PR の題名と本文に **許可リスト以外のアドレスが入っていたら失敗** します。ファイルの中身は調べません。判定は末尾一致で、既定の許可リストは `@users.noreply.github.com`・`noreply@github.com`・`support@github.com`・`noreply@anthropic.com` です（`EMAIL_ALLOWLIST` 環境変数で差し替え可）。一致したアドレスは `@` より前を伏せて表示します。

- **ローカル**: 通常の clone では `npm ci` / `npm install` の `prepare` が `.githooks/` を有効にし、`commit-msg` フックが作成前のコミットを止めます。黙って書き換えることはしません。linked worktree と `.git` のない配布物では Git 設定を変更しないので、`git -c core.hooksPath=.githooks commit ...` を使うか、元の clone で一度 install してください。
- **CI**: 既存の `CI` ジョブの最初のステップとして同じ検査を実行します。`CI` は main のブランチ保護で必須チェックなので、失敗するとマージできません。squash merge のメッセージも main への push 時に検査します。

```bash
scripts/check-email-privacy.sh                    # origin/main..HEAD
scripts/check-email-privacy.sh BASE_SHA..HEAD_SHA # 任意の範囲
PR_TITLE='変更の題名' PR_BODY='変更の説明' scripts/check-email-privacy.sh
```

このフックはこのリポジトリだけを守ります。全リポジトリをまとめて守るには、GitHub の Settings → Emails で「Keep my email addresses private」と「Block command line pushes that expose my email」を有効にし、Git に `git config --global user.useConfigOnly true` を設定してください。

### 公開 URL とベースパス（MVP-004）

| 用途 | URL | `base` |
| --- | --- | --- |
| 本番 | GitHub Pages プロジェクトサイト `https://<owner>.github.io/URAMEKU/` | `/URAMEKU/` |
| 開発・プレビュー | `http://localhost:5173/` など（ルート配信） | `/` |

`vite.config.ts` の `base` は環境変数 `VITE_BASE_PATH` で切り替えます（未設定なら `/`、先頭・末尾のスラッシュは自動で補われます）。シェルから直接渡すか、`.env.production` に書きます。

```bash
VITE_BASE_PATH=/URAMEKU/ npm run build                 # GitHub Pages 向けビルド
cp .env.production.example .env.production && npm run build   # .env ファイルで指定する場合
VITE_BASE_PATH=/URAMEKU/ npm run preview               # http://localhost:4173/URAMEKU/ で確認
```

アセット参照のルール:

- `index.html` と CSS 内の `/assets/...`・`/manifest.webmanifest` の絶対参照は、Vite がビルド時に `base` 付きへ書き換えます（`/URAMEKU/assets/...`）。
- TypeScript から画像を参照するときは `src/data/assets.ts` の `assetUrl('characters/shinobu/poses/idle.png')` を使います。内部で `import.meta.env.BASE_URL` を付与するため、`"/assets/..."` を直書きしないでください。
- `public/manifest.webmanifest` の `start_url` / `scope` / `icons[].src` は相対パスで、配置先のベースパスにそのまま追従します。

サブパス配信で 404 が出ないことは `scripts/check_base_path.sh` で確認できます（ビルド → `vite preview` → index.html / JS / CSS / manifest / 画像を curl で検証）。

```bash
scripts/check_base_path.sh            # /URAMEKU/ で検証
scripts/check_base_path.sh /          # ルート配信で検証
```

GitHub Pages への実際のデプロイ（ワークフロー）は次の「公開」節を参照してください。

## 公開

`main` への push（または Actions の手動実行）で `.github/workflows/deploy-pages.yml` が `VITE_BASE_PATH=/URAMEKU/` でビルドし、`npm run smoke:dist`（`dist/` を素の HTTP サーバーで配信して index / manifest / JS / CSS / 全事件の資料画像を検証）を通したうえで GitHub Pages（`https://<owner>.github.io/URAMEKU/`）へ配信します。Pages の有効化（Settings → Pages → Source: GitHub Actions）、デプロイ後の確認コマンド、ロールバック手順は [`docs/DEPLOY.md`](docs/DEPLOY.md)、受入チェックリストは [`docs/qa/mvp-acceptance.md`](docs/qa/mvp-acceptance.md) にあります。デプロイが成功しても、冒頭の注記どおり**本番公開可能な完成アプリではありません**。

## フォルダ概要

```text
.
├── README.md
├── docs/
│   ├── MVP_IMPLEMENTATION_TASKS.md
│   ├── PRODUCTION_RELEASE_TASKS.md
│   ├── ASSET_INVENTORY.md
│   ├── ART_BIBLE.md
│   ├── RELEASE_CRITERIA.md
│   └── ...
├── public/
│   ├── manifest.webmanifest
│   └── assets/
│       ├── brand/ backgrounds/ textures/ characters/
│       ├── ui/ cases/ encyclopedia/ tutorial/
│       ├── effects/ achievements/ audio/ icons/ props/
├── data/ cases/ schema/
├── src/            # React/TS移行向けの画像・音参照ヘルパー
├── prototype/      # 静的JS試作
├── design/          # 正本画像と旧編集データ
├── previews/        # 収録素材のコンタクトシート
├── scripts/         # 品質検査のローカルスクリプト
└── qa/             # 品質検査・不足判定
```

## アート方針

- 正本：[`design/reference/c2-canonical-board.png`](design/reference/c2-canonical-board.png)
- メガ・クロ・ハラダ部長の独立全身ポーズは元から不足。ZIPに存在しないものを存在することにはしない。
- `reactions/` と `icons/` は基準の顔を再作画せず**記号を重ねた表情補助状態**。正式な顔の表情作画とは異なる。
- 構図・アプリアイコン・紙の装飾はSVG/PNGで編集できる。画像内の見出しはゲームのデータ本文の代替にしない。

## 公開判定

`docs/RELEASE_CRITERIA.md` にG0〜G5を定義。ZIPのファイル整合が通ることは、本番ビジュアルの品質、法律上の権利、アプリの実機動作、ストア審査を保証しません。

## 出典・権利

ゲームケースの数値・企業・人物は創作です。配布物にフォントバイナリは含みません。ソースコードとキャラクター画像について第三者に利用許諾するためのLICENSEは未決定です。`docs/LEGAL_ASSET_REVIEW.md` を確認し、公開ライセンスを決めてください。

## 任意の進行計測（JourneyGap）

遊び方・CASE00と画面上のCASE01（内部ID `case-06`）にJourneyGap SDKを組み込み、
既定では計測を無効にしています。ローカルRelayの起動、同意・撤回、収集項目、
実通信テストは [導入・運用手順](docs/JOURNEYGAP.md) を参照してください。
