# godot-game-development

Godot 4 で「一からゲームを作る」ための OpenCode / Claude Code 向け Skill です。
企画からビルドまでの全体ワークフローと、**ゲームを面白くするためのノウハウ**（game feel / juice / フィードバック / 情報設計）をまとめています。

## 何が入っているか

| ファイル | 内容 |
| --- | --- |
| `SKILL.md` | エントリポイント。開発フローの全体像と優先順位、各リファレンスへの導線 |
| `references/workflow.md` | コンセプト → スコープ → 設定 → 灰BOX → 実装 → プレイテスト → 仕上げ → ビルド → リリース後 |
| `references/game-feel.md` | 面白さの構造、coyote time／入力バッファ、ヒットストップ、画面揺れ、外部の定番ノウハウ 10 選 |
| `references/animation-feedback.md` | 当たり演出の 7 レイヤー、接触点／同時フレーム／コントラスト、アニメーションの 3 検証 |
| `references/ui-design.md` | Minimum Viable HUD、情報の階層、レスポンス基準、色だけに依存しない設計、Godot 4 の Control/Theme |
| `references/assets.md` | 無償の Godot アセット（AssetLib / Kenney / itch.io / 公式デモ / Noto Sans JP）とライセンス確認 |
| `references/gdscript-patterns.md` | シグナル、ステートマシン、Resource、セーブ、オブジェクトプール、よくあるバグ |
| `references/export.md` | エクスポートテンプレート、Windows / Web 書き出し、確認チェックリスト |

Godot 4 の API は公式ドキュメント（docs.godotengine.org / Context7）で確認しています。

## インストール

OpenCode の場合:

```bash
git clone https://github.com/denpadokei/godot-game-development.git
cp -r godot-game-development ~/.config/opencode/skills/godot-game-development
```

Claude Code の場合は `~/.claude/skills/godot-game-development` に同じ内容を配置してください。

配置後、「Godot でゲームを作りたい」「動きが気持ちよくない」「UI が分かりにくい」などと依頼すると、この Skill が参照されます。

## 使い方のヒント

- まずは `SKILL.md` の「最初に確認すること」で、2D/3D・言語・コア操作を揃える
- 演出を足す前に、`workflow.md` の「直す順番」（ルール → 操作の分かりやすさ → もたつき → 難易度）を確認する
- 数値は `@export` にして Inspector で触り、1 変数ずつ遊んで決める
- 実装 API が怪しいときは推測せず公式ドキュメントで確認する

## ライセンス

[MIT](LICENSE) — 自由に使ってください。

## 出典

各リファレンスに出典リンクを記載しています。主なもの:

- Godot Engine 公式ドキュメント
- GameAnalytics — Squeezing more juice out of your game design!
- Egmatic — How to Make Your Game Feel Good: Game Feel and Juice
- Makko AI — 2D Hit Effects / Game Animation for People Who Cannot Animate
- StraySpark — Game UI/UX Design Principles
- GameDesign.gg — Designing for Visual Accessibility
