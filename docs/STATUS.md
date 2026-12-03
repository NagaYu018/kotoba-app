# STATUS（2026-12-03 時点）

※ チャットでのやり取りから作成。リポジトリの実状態は未確認。最初に `git log -3` と `npx tsc --noEmit` で確認すること。

## 完了
- プロジェクト作成、PWA設定（manifest / Service Worker）、GitHub連携
- 言葉・出典の表示、ランダム切替（今の言葉を除外）
- 文字スタイル（フォント・サイズ・太さ・色・斜体・行間・配置・文字間隔）
- 言葉/出典のドラッグ移動（指との相対オフセット保持）、選択枠、空白タップで選択解除
- 背景：色 / 画像アップロード（Base64）
- 重ね画像：型・追加・表示まで

## 作業中：重ね画像のドラッグ移動
`draggingTarget` を `{ type: 'overlay'; id: number }` 対応に変更済み、`handleImagePositionChange` 作成済み。残り:
1. `type DragTarget = 'textLayout' | 'sourceLayout' | { type: 'overlay'; id: number }` を定義し、`draggingTarget` と `activeTarget` の両方に適用（型の重複解消）
2. `handlePointerDown` を DragTarget 対応に（画像は `find` で取得）
3. `handlePointerMove` で overlay のとき `handleImagePositionChange` を呼ぶ
4. JSX の `<img>` に `onPointerDown` と選択枠を追加

## 次
- 画像のサイズ・アスペクト比・透明度・重なり順の編集（サイズ変更はドラッグハンドルも検討）
- デザインテンプレート保存、言葉の保存・一覧・編集・削除（ローカル）

## 既知の注意点
- スライダーは `textLayout` 固定（出典用なし）
- 日本語フォントでは `font-style: italic` がほぼ効かない（仕様として許容）
- ランダムボタンは開発確認用の仮ボタン（画面分割時に移動）
- `App.tsx` に全部入っている。画面分割・コンポーネント分割は全機能が揃ってから
