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

## コマンド
`npm run dev` / `npm run build` / `npx tsc --noEmit`

## 規約
- 型名は単数形PascalCase、プロパティはcamelCase（`OverlayImage` / `overlayImages`）
- stateは直接変更せず、スプレッド構文で新しいオブジェクトを作る
- 位置・サイズは px ではなく %
