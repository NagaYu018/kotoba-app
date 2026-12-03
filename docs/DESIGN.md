# DESIGN

## データモデル（src/App.tsx）
```ts
type TextPosition = { x: number; y: number }          // 0〜100 (%)
type TextStyle = { fontFamily; fontSize; fontWeight; color; fontStyle; lineHeight; textAlign; letterSpacing }
type TextElement = { position: TextPosition; style: TextStyle }
type Background = { type: 'color'; value: string } | { type: 'image'; url: string }
type OverlayImage = { id; url; position: TextPosition; size; opacity; zIndex }
type Quote = { id; text; source; background; textLayout: TextElement; sourceLayout: TextElement; overlayImages: OverlayImage[] }
```

## 設計判断
- 画面はキャンバス型。`.app` 直下の要素はすべて `position: absolute`、中心基準は `translate(-50%, -50%)`
- 位置は % で保持（画面サイズ非依存）
- 画面端での見切れは許容（ユーザーが見て調整する）。ただし折り返しは不可（`white-space: nowrap`）
- `Background` と `DragTarget` は `type` を持つ判別可能ユニオン
- `overlayImages` は Quote の中に配列で持つ（1言葉に属する1対多。DB化時は別テーブル＋quote_id）
- ref と state の使い分け：`draggingTarget`・`dragOffset` は ref（再描画不要）、`activeTarget` は state（選択枠の表示に必要）
- 子要素のイベントは `e.stopPropagation()` で親の選択解除と衝突させない
- 画像は当面 Base64 dataURL（バックエンド導入後は R2 へ）
- 全機能が揃うまで細部の磨き込みは後回し

## 環境
WSL（Kali）+ zsh、エディタは Neovim(LazyVim)、複数端末で作業 → 作業前 `git pull`、終了時 `git add . && git commit && git push`。Claude Code はCLI。
