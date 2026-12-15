# ゲームを面白くするノウハウ（Game Feel / Juice）

このファイルは「コードは動くけど、遊んでいてつまらない」を直すためのものだ。
 graphical な派手さではなく、**操作と結果の対応が気持ちいいか**を扱う。

## 目次

- [面白さの構造](#面白さの構造)
- [レスポンスを速くする](#レスポンスを速くする)
- [1 アクションに 3 つの感覚](#1-アクションに-3-つの感覚)
- [Godot 4 の演出レシピ](#godot-4-の演出レシピ)
- [ペーシングと難易度](#ペーシングと難易度)
- [仕上げのチェックリスト](#仕上げのチェックリスト)

## 面白さの構造

面白いゲームには、数秒〜数分で回る小さなループがある。

```text
操作（意図） → 結果（変化） → 報酬（達成・音・表示） → 次の操作
```

ループが回るための 4 条件:

1. **意図がある** — プレイヤーが「こうしたい」と思える操作が用意されている。
2. **結果が即座** — 入力と画面の変化がほぼ同時。遅れると「操作が効かない」と感じる。
3. **結果が判別できる** — 当たった / 避けた / 取れたが、説明なしで分かる。
4. **変化がある** — 毎回同じだと飽きる。少しだけずらす（音のピッチ、敵の間合い、配置）のが効く。

「面白くしたい」と言われたら、まずこの 4 つのどれが欠けているかを特定する。演出を足す前に、ここを直すほうが効くことが多い。

## レスポンスを速くする

操作のもたつきは、たいてい「入力が無視された」ではなく「受け付けたけど結果が遅れた」で起きる。

- **入力バッファ**: 着地直前にジャンプボタンを押しても、0.1 秒ほど前に押した分を覚えておき、着地した瞬間に発動させる。
- **coyote time**: 足が地面を離れた直後（0.1 秒程度）もジャンプを受け付ける。崖から落ちたときの「押したのに跳ばなかった」を消せる。
- **先行入力**: アニメーション中でも次の入力を受け付け、完了したら即座に遷移する。
- **停止を速く**: 動き出しと同じくらい止まりも速いと、操作が「軽い」と感じられる。

どれも「公平さを少しだけ犠牲にして、気持ちよさを取る」設計だ。プラットフォーマーやアクションでは定番。

```gdscript
extends CharacterBody2D

const COYOTE_TIME := 0.1
const JUMP_BUFFER := 0.12

@export var jump_speed: float = -400.0

var _coyote: float = 0.0
var _buffer: float = 0.0

func _physics_process(delta: float) -> void:
    velocity += get_gravity() * delta

    if is_on_floor():
        _coyote = COYOTE_TIME
    else:
        _coyote -= delta

    if Input.is_action_just_pressed("jump"):
        _buffer = JUMP_BUFFER
    else:
        _buffer -= delta

    if _buffer > 0.0 and _coyote > 0.0:
        velocity.y = jump_speed
        _buffer = 0.0
        _coyote = 0.0

    velocity.x = Input.get_axis("move_left", "move_right") * 300.0
    move_and_slide()
```

## 1 アクションに 3 つの感覚

「当たった」ことを伝えるのに、文字を出すだけでは弱い。次のうち 2〜3 個を重ねると一気に気持ちよくなる。

| 感覚 | 手段 | Godot 4 のノード / API |
| --- | --- | --- |
| 見た目 | 潰れる・伸びる、白フラッシュ、パーティクル | `Tween`、`CPUParticles2D`、`AnimationPlayer` |
| 動き | 画面が揺れる、一瞬止まる、カメラが寄る | `Camera2D.offset`、`Engine.time_scale` |
| 音 | 効果音、音程の変化、BGM の一時停止 | `AudioStreamPlayer` / `AudioStreamPlayer2D` |
| 触覚 | ゲームパッドの振動 | `Input.start_joy_vibration()` |

同じ効果音を毎回そのまま鳴らすと機械的に聞こえる。`pitch_scale` を少しだけランダムにすると「生きた」当たり判定になる。

## Godot 4 の演出レシピ

以下は Godot 4 の公式 API に基づく。`create_tween()` と `AudioStreamPlayer.play()` の形はドキュメントで確認済み。

### ヒットストップ（当てた瞬間の時間停止）

```gdscript
# 攻撃が当たったときに呼ぶ。time_scale を下げて世界を一瞬スローにする。
func hit_stop(duration: float = 0.08, slow: float = 0.05) -> void:
    Engine.time_scale = slow
    # 第 4 引数 ignore_time_scale = true なので、この timer は実時間で進む。
    await get_tree().create_timer(duration, true, false, true).timeout
    Engine.time_scale = 1.0
```

`Engine.time_scale` を戻すのを忘れるとゲーム全体がスローままになる。`await` のあとに必ず復元すること。連続ヒットで多重呼び出しされる場合は、呼び出し前に `Engine.time_scale == 1.0` を確認するか、タイマーを 1 本にまとめる。

### 画面揺れ

```gdscript
@onready var camera: Camera2D = $Camera2D

func shake(amount: float = 8.0, duration: float = 0.2) -> void:
    var tween := create_tween()
    for i in 5:
        var offset := Vector2(randf_range(-amount, amount), randf_range(-amount, amount))
        tween.tween_property(camera, "offset", offset, duration / 5.0)
    tween.tween_property(camera, "offset", Vector2.ZERO, 0.05)
```

揺れは「大きく長く」より「小さく短く」。0.1〜0.2 秒で十分伝わる。常に揺れていると酔いの原因になる。

### squash & stretch（潰れる・伸びる）

```gdscript
@onready var sprite: Sprite2D = $Sprite2D

func squash() -> void:
    var tween := create_tween()
    tween.tween_property(sprite, "scale", Vector2(1.3, 0.7), 0.08) \
        .set_trans(Tween.TRANS_QUAD).set_ease(Tween.EASE_OUT)
    tween.tween_property(sprite, "scale", Vector2.ONE, 0.15) \
        .set_trans(Tween.TRANS_ELASTIC).set_ease(Tween.EASE_OUT)
```

跳ぶときは縦に伸ばす（`Vector2(0.8, 1.25)`）、着地と攻撃命中は横に潰す。体積が変わらないようにすると自然に見える。

### 音のバリエーション

```gdscript
@onready var hit_sound: AudioStreamPlayer = $HitSound

func play_hit() -> void:
    hit_sound.pitch_scale = randf_range(0.92, 1.08)
    hit_sound.play()
```

同じ音を `AudioStreamPlayer` で同時に複数鳴らしたい場合は `max_polyphony` を設定する。BGM を一瞬だけ小さくする（ダッキング）と、命中音が前に出る。

### 即リスタート

```gdscript
func retry() -> void:
    get_tree().reload_current_scene()
```

失敗から再挑戦までの時間が長いと、プレイヤーの学習が止まる。リスタートはボタン 1 つ、演出 0.3 秒以内を目安にする。

## ペーシングと難易度

面白さは「難しさ」ではなく「変化」から生まれる。一定の難易度を保つより、波を作る。

```text
難易度
  ▲              ┌──┐        ┌────┐
  │      ┌──┐    │  │   ┌──┐ │    │
  │  ┌───┘  └────┘  └───┘  └─┘    │
  └────────────────────────────────▶ 時間
    導入  反復   変化  休息  挑戦  達成
```

- **導入**: 新しい要素を 1 つだけ、安全な状況で出す。
- **反復**: 同じパターンを少しずつ変化させて「型」を覚えさせる。
- **変化**: 組み合わせを変えて、覚えた型を崩す。
- **休息**: 報酬や安心できる区間。ここがないと疲れる。
- **挑戦**: 習熟を試す。失敗しても直前まで戻れるようにする。

報酬は「毎回同じ」より「たまに大きい」ほうがハマる（間欠強化）。ただし、ランダムに渡しすぎると不公平に感じるので、最低限の保証を入れる。

プレイヤーのスキルと課題の難易度が釣り合うと「フロー」に入る。難しすぎると不安、簡単すぎると退屈になる。両方の兆候が出たら数値を動かす。

## 外部の定番ノウハウ 10 選（出典付き）

ネット上で繰り返し語られている定番を、Godot 4 の操作に翻訳してまとめる。出典は末尾。

| # | ノウハウ | 内容 | Godot 4 での置き換え |
| --- | --- | --- | --- |
| 1 | レスポンス → 空間 → ポリッシュの順 | Steve Swink の 3 分類。反応が遅いゲームは演出を足しても良くならない。 | まず `_physics_process()` と入力、最後に Tween / 音 |
| 2 | Coyote time と入力バッファ（150ms 未満） | 崖を離れた直後と着地直前の入力を救う。「押したのに跳ばない」を消す。 | `is_on_floor()` + `Input.is_action_just_pressed()` |
| 3 | ヒットストップ 40〜80ms | 重い命中で数フレーム止める。アニメーションより重みが伝わる。 | `Engine.time_scale` + `create_timer(..., ignore_time_scale=true)` |
| 4 | 画面揺れは小さく短く、強さはイベント次第 | 拳銃とロケットで同じ揺れにしない。常に揺らすと酔いと意味不明を招く。 | `Camera2D.offset` を tween、0.1〜0.2 秒 |
| 5 | Squash & stretch | 跳ぶとき縦に伸ばし、着地で横に潰す。Disney のアニメーション原則から。 | `Sprite2D.scale` を tween。当たり判定の形状は触らない |
| 6 | 線形補間ではなくイージング | 現実のものは等速で動かない。UI・カメラ・移動に慣性を持たせる。 | `Tween.set_trans()` / `set_ease()` |
| 7 | 音が重みの半分を運ぶ | 音のないパンチはほぼ存在しない。照明より先に効果音を入れる。 | `AudioStreamPlayer.pitch_scale` を微ランダム化、`max_polyphony` |
| 8 | 演出はコア操作のエコー。頻度が高いほど簡素に | 演出をランダムに足さない。跳跃ゲームなら跳びと着地に揃える。 | 同じアクションに同じ演出を統一、走るたびに揺らさない |
| 9 | 当たったら粒子・フラッシュ・ノックバック | 着地の土煙、衝突の火花、一瞬の白フラッシュで「当たった」を即伝える。 | `CPUParticles2D` + 色 tween + velocity の反動 |
| 10 | 灰BOXで先に作り、他人の手で再テスト。変数は 1 つずつ | 感じは見て判断できず、遊んでしか分からない。自分の手は無意識に補正する。 | F6 実行、`@export` を触る、1 変数だけ変えて再遊戯 |

出典（いずれも 2026-12-15 に確認）:

- GameAnalytics, [Squeezing more juice out of your game design!](https://www.gameanalytics.com/blog/squeezing-more-juice-out-of-your-game-design) — イージング、音、hold、trails の注意、freq に応じた演出の簡素化、Jelly Jump / The Floor Is Jelly の事例
- Egmatic, [How to Make Your Game Feel Good: Game Feel and Juice](https://egmatic.com/blog/how-to-make-your-game-feel-good) — Swink の 3 分類、coyote / buffer 150ms、hit-stop 40〜80ms、症状→修正表、1 変数ずつ、アクセシビリティ
- Godot Engine, [Using CharacterBody2D/3D](https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html) — coyote-time への言及、move_and_slide と delta の扱い
- Vlambeer / Jan Willem Nijman, [The Art of Screenshake](https://www.youtube.com/watch?v=AJdEqssNZ-U) — 約 30 の演出トリック（GameAnalytics 記事内で紹介）
- 古典として名が挙がるもの: Martin Jonasson & Petri Purho「Juice It or Lose It」(2012)、Steve Swink『Game Feel』、Disney の 12 原則

## 仕上げのチェックリスト

リリース前に、以下を 1 つずつ確認する。

- [ ] 操作してから 1 フレーム以内に画面が反応する
- [ ] 当たった / 取れた / 失敗したことが、説明なしで分かる
- [ ] 主要なアクションに、見た目・動き・音のうち 2 つ以上が付いている
- [ ] 跳躍に coyote time と入力バッファがある（該当ジャンル）
- [ ] 効果音のピッチがわずかに変化する
- [ ] 失敗から 1 秒で再挑戦できる
- [ ] 難易度に山と谷がある
- [ ] 新しい要素を出すとき、同時に増やすのは 1 つだけ
- [ ] 調整値が `@export` で Inspector から触れる
- [ ] 教えずに遊ばせたとき、操作方法で迷う人がいない
