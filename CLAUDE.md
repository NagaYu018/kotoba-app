# Kotoba

好きな言葉（歌詞・セリフ・格言）を自分でデザインして表示・通知するPWA。個人開発兼就活ポートフォリオ。
React + Vite + TypeScript + vite-plugin-pwa。将来 Cloudflare Pages/Workers/D1/R2。

## 進め方（最優先）
- 目的は学習。コードはユーザーが自分で書く。頼まれない限りソースを Edit/Write しない
- 提示するのは方針・コード例・理由。構文は「なぜそう書くか」と他言語にも通じる一般化を添える（ユーザーはC経験あり、たとえはCで）
- 1ステップずつ進め、書き終えたら確認を待つ
- 事実と推測は分けて伝える

## 作業前に読む
- `docs/STATUS.md`（現在地・次の作業）
- 必要なときだけ: `docs/DESIGN.md`（設計判断）、`docs/features.md`（機能・ロードマップ）

## 変更の権限
- ソースや設定などコードの変更は許可制（事前に内容を示して確認する）
- `CLAUDE.md` と `docs/` は確認なしで編集してよい。ただし変更内容は必ず共有する

## Git
- 複数端末で作業する。開始時に `git pull`、終了時に `git status` を確認して commit と push
- commit と push はユーザーが行う（Claude は頼まれたときだけ）

## コマンド
- `npm ci`：`package-lock.json` の通りに依存を入れる
- `npm run dev`：開発サーバー
- `npx tsc -b`：型チェック
- `npm run lint`：ESLint
- `npm run build`：本番ビルド
- `npm run preview`：ビルド結果の確認（Service Worker もこちら）

## 規約
- 型名は単数形PascalCase、プロパティはcamelCase（`OverlayImage` / `overlayImages`）
- stateは直接変更せず、スプレッド構文で新しいオブジェクトを作る
- 要素の位置と画像サイズは %、文字サイズと字間は px
