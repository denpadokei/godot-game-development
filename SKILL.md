---
name: godot-game-development
description: Godot 4 で一からゲームを作るときに使う、企画からビルドまでの全体ワークフローと「ゲームを面白くする」ノウハウのガイド。Unity ではなく Godot を選んだ場合に参照する。GDScript / C# のコード定型、CharacterBody2D による操作、シーンとシグナル、Tween / ヒットストップ / 画面揺れなどのゲームフィール演出、当たりやアニメーションへのフィードバック、HUD / メニューの情報設計とアクセシビリティ、プレイテスト、エクスポート（Windows / Web）を扱う。「ゲームを作りたい」「Godot で実装して」「動きが気持ちよくない」「面白くしたい」「ゲームフィールを改善して」「UI が分かりにくい」「HUD を改善して」「色だけに頼らない設計にして」「無料アセットを探して」「CC0 の素材は？」「レベルを量産したい」「書き出して配布したい」といった依頼では、明示的に Skill 名が出ていなくても必ず使う。
license: MIT
metadata:
  version: "1.0.0"
  engine: "Godot 4.x"
  canonical_source: "https://docs.godotengine.org/en/stable/"
---

# Godot ゲーム開発

この Skill は「一からゲームを作る」人のためのものだ。

ゲーム作りで一番難しいのは「コードが動くこと」ではなく「遊んでいて面白いこと」だ。したがって、実装テクニックを教える前に、いつも次を優先する。

1. プレイヤーが**何をしているつもりか**（意図）
2. その操作が**画面と音にどう返ってくるか**（フィードバック）
3. その繰り返しが**数秒で気持ちよく回るか**（コアロープ）

## 最初に確認すること

いきなりコードを書かない。以下が未定なら、短い質問で確認する。ただし、ユーザーが既に決めていることを再度聞かない。

| 項目 | デフォルト |
| --- | --- |
| 2D / 3D | 未指定なら 2D（最初のゲームとして意図が読みやすい） |
| 言語 | 未指定なら GDScript（セットアップが軽い）。C# は .NET ビルドが必要 |
| ジャンル / コア操作 | 「1 つの操作で 1 分遊べる」を目安に具体化する |
| 出力先 | 未指定なら Windows（デスクトップ） |

Godot のバージョンは 4.x を前提にする。3.x 固有の `KinematicBody2D` は `CharacterBody2D` に読み替える。`$Node.position` のような `$` による子ノード参照は 4 でも有効なので、そのまま使ってよい。

## 開発の全体フロー

フェーズを飛ばさず、左から右へ進む。各フェーズの詳細は `references/workflow.md` を読む。

| # | フェーズ | 成果物 | 詳細 |
| --- | --- | --- | --- |
| 1 | コンセプト | 1〜2 文の説明とコア操作 | `references/workflow.md#1-コンセプト` |
| 2 | スコープ決定 | 垂直スライス（1 画面・1 ルール・1 分） | 同上 |
| 3 | プロジェクト設定 | Input Map、フォルダ構成、Git 設定 | 同上 |
| 4 | プロトタイプ（灰BOX） | 図形だけで動く「動き」 | `references/game-feel.md` |
| 5 | ルール実装 | ステートマシン、シグナル、当たり判定 | `references/gdscript-patterns.md` |
| 6 | プレイテスト | 迷いの記録と調整値 | `references/workflow.md#6-プレイテスト` |
| 7 | ポリッシュ | 演出・音・UI の仕上げ | `references/game-feel.md` |
| 8 | ビルド / 配布 | エクスポート済み実行ファイル | `references/export.md` |

## 面白さの原則（常に意識する）

ゲームの面白さは「操作 → 結果 → 報酬 → 次の操作」のループが短く回ることから生まれる。実装の前に、必ずこのループを言葉にする。

- **意図が通る**: 入力してから 1 フレーム以内に何かが起きる。遅延は「もたつき」として感じられる。
- **結果が読める**: 当たった・避けた・取れたが一瞬で分かる。文字や色だけに頼らず、動きと音で伝える。
- **上達が見える**: 同じ操作が徐々に上手くなる。難易度は「導入 → 反復 → 変化 → 挑戦」の波で上げる。
- **失敗が安い**: やり直しは 1 秒以内。死んだ理由をプレイヤーが説明できるようにする。
- **緊張と緩和**: ずっと難しいと疲れる。安全地帯と報酬の間で波を作る。

具体的な演出レシピ（ヒットストップ、画面揺れ、squash & stretch、入力バッファ、coyote time、音のピッチ変化）は `references/game-feel.md` を読む。ここには Github ではなく公式ドキュメントで確認した Godot 4 のコードが載っている。

## 実装の基本形

 Godot 4 で最初に書くべき動き。公式ドキュメントの platformer サンプルに基づく。

```gdscript
extends CharacterBody2D

@export var move_speed: float = 300.0
@export var jump_speed: float = -400.0

func _physics_process(delta: float) -> void:
    velocity += get_gravity() * delta
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_speed
    var direction := Input.get_axis("move_left", "move_right")
    velocity.x = direction * move_speed
    move_and_slide()
```

この基本形から外れるときの落とし穴:

- `move_and_slide()` は内部で delta を考慮する。**velocity に delta を掛けない**。重力などの加速度には掛ける。
- 移動は `_process()` ではなく `_physics_process()` で書く。
- 入力アクション名は `ui_left` のような汎用名ではなく `move_left` / `jump` / `attack` のように意味のある名前を Project Settings の Input Map で先に作る。
- 数値は `@export` にして Inspector から触れるようにする。コードを書き換えずに遊びながら調整できることが面白さへの近道だ。

ステートマシン、シグナルによる疎結合、当たり判定、セーブ、オブジェクトプールなどの定型は `references/gdscript-patterns.md` を参照する。

## コードを書いた後の確認

1. F6 でシーンを実行し、意図した操作が 1 フレームで反映されるか見る。
2. 調整値を Inspector で動かして、気持ちよさの勾配を確認する。
3. 教えずに別の人（または別セッション）に遊ばせ、どこで迷うかを記録する。
4. エクスポート前に必ずエクスポート先と同じバージョンで開き直す。

プレイテストの具体的な手順と計測項目は `references/workflow.md#6-プレイテスト` を参照。

## リファレンス

- `references/workflow.md` — 企画〜リリース後のフェーズ別チェックリスト
- `references/game-feel.md` — ゲームを面白くするノウハウと Godot 4 の演出コード
- `references/animation-feedback.md` — 当たり・跳び・着地など 1 動作へのフィードバックの層構造と、アニメーション設定の検証
- `references/ui-design.md` — HUD の情報階層、UI のレスポンス基準、色だけに依存しない設計、Godot 4 の Control/Theme 実装
- `references/assets.md` — 無償で使える Godot アセット（AssetLib / Kenney / itch.io / 公式デモ / Noto Sans JP）とライセンス確認
- `references/gdscript-patterns.md` — GDScript のコード定型とよくあるバグ
- `references/export.md` — エクスポートテンプレートの導入と Windows / Web 書き出し

公式ドキュメントが最新版へのよりどころだ。API の詳細が怪しいときは推測で書かず、`https://docs.godotengine.org/en/stable/` または Context7 で確認する。
