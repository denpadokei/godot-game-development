# GDScript の定型とよくあるバグ

Godot 4 の GDScript で繰り返し出てくる形をまとめる。コードを書く前に、ここに該当する型がないか確認する。

## 目次

- [安心して書ける基本](#安心して書ける基本)
- [シグナルで疎結合にする](#シグナルで疎結合にする)
- [ステートマシン](#ステートマシン)
- [当たり判定](#当たり判定)
- [データ駆動にする](#データ駆動にする)
- [オートロード（シングルトン）](#オートロードシングルトン)
- [セーブ](#セーブ)
- [オブジェクトプール](#オブジェクトプール)
- [よくあるバグ](#よくあるバグ)

## 安心して書ける基本

```gdscript
extends CharacterBody2D

# 調整値は Inspector に出す。コードを書き換えずに遊びながら触れる。
@export var move_speed: float = 300.0
@export_range(0.0, 1.0, 0.01) var hit_stop_time: float = 0.08

# 子ノードへの参照は _ready() 以降で使う。
@onready var sprite: Sprite2D = $Sprite2D
@onready var hit_sound: AudioStreamPlayer = $HitSound

func _ready() -> void:
    pass  # ここで初期化する。@onready の参照はこの時点で有効。

func _physics_process(delta: float) -> void:
    velocity.x = Input.get_axis("move_left", "move_right") * move_speed
    move_and_slide()
    sprite.flip_h = velocity.x < 0.0
```

`@export` は数値、色、ノードパス、リソースに使える。仕上げで「この数値をいじりたい」と思ったら、その場で `@export` に追加する。

## シグナルで疎結合にする

相手のノードを直接触ると、シーン構成を変えたときに壊れる。起きたことをシグナルで外に出す。

```gdscript
# Player.gd
signal health_changed(current: int, maximum: int)
signal died

var health: int = 3:
    set(value):
        health = maxi(0, mini(value, 3))
        health_changed.emit(health, 3)
        if health == 0:
            died.emit()

func take_damage(amount: int = 1) -> void:
    health -= amount
```

```gdscript
# HUD.gd
@onready var player: Node = $"../Player"

func _ready() -> void:
    player.health_changed.connect(_on_health_changed)
    player.died.connect(_on_died)

func _on_health_changed(current: int, maximum: int) -> void:
    $HealthBar.value = current
```

シグナルは「起きたこと」を伝えるだけで、「相手に何をさせるか」は受け手が決める。これで Player を差し替えても HUD が壊れない。

エディタでシグナルを接続した場合、スクリプト側に `func _on_プレイヤー_died()` のような非 ASCII の名前が付くことがある。名前が読みづらければ手書きの `connect()` に切り替える方が安全だ。

## ステートマシン

`if` の条件が増えてきたら、状態を列挙で管理する。

```gdscript
enum State { IDLE, RUN, JUMP, HURT, DEAD }

var state: State = State.IDLE

func _physics_process(delta: float) -> void:
    match state:
        State.IDLE, State.RUN:
            _handle_movement(delta)
            if Input.is_action_just_pressed("jump") and is_on_floor():
                _change_state(State.JUMP)
        State.JUMP:
            _handle_air(delta)
            if is_on_floor():
                _change_state(State.IDLE)
        State.HURT:
            _handle_hurt(delta)
        State.DEAD:
            pass

func _change_state(next: State) -> void:
    if state == next:
        return
    var previous := state
    state = next
    _on_exit_state(previous)
    _on_enter_state(next)
```

ポイントは「状態が変わった瞬間」に処理をまとめること。入ったときの演出（表情、音、Ease）を `_on_enter_state()` に書くと、演出の付け忘れが減る。

## 当たり判定

```gdscript
# Coin.gd — 取られる側
signal collected

func _on_area_2d_body_entered(body: Node2D) -> void:
    if not body.is_in_group("player"):
        return
    collected.emit()
    queue_free()
```

- 当たったかどうかだけ知りたい → `Area2D` の `body_entered` / `area_entered`
- 物理的に押し合いたい → `CharacterBody2D` の `move_and_slide()` / `RigidBody2D`
- グループ（`add_to_group("player")`）で「誰に当たったか」を判別すると、クラス名の判定より柔軟だ。

シグナルは接続を忘れると静かに何も起きない。接続したかを `_ready()` で確認する癖をつける。

## データ駆動にする

敵やアイテムの種類を増やすたびにシーンを複製すると、管理が破綻する。`Resource` に数値をまとめる。

```gdscript
# EnemyData.gd
class_name EnemyData
extends Resource

@export var display_name: String = "スライム"
@export var max_health: int = 3
@export var speed: float = 80.0
@export var damage: int = 1
```

インスペクタで `.tres` として保存し、シーンには `EnemyData` を差し込む。調整はデータ側だけで済む。

## オートロード（シングルトン）

Project Settings → Autoload で追加したノードは、どのシーンからでも名前で参照できる。BGM、セーブ、ゲーム全体の状態に向いている。

```gdscript
# AudioManager.gd — Autoload に登録
extends Node

func play_sfx(stream: AudioStream, pitch: float = 1.0) -> void:
    var player := AudioStreamPlayer.new()
    player.stream = stream
    player.pitch_scale = pitch
    player.finished.connect(player.queue_free)
    add_child(player)
    player.play()
```

使いどころを絞る。オートロードを増やしすぎると「どこが状態を持っているか」が分からなくなる。ゲーム状態は 1 つ、音は 1 つ、あとはシーンに閉じ込めるのが目安だ。

## セーブ

Godot 4 では `FileAccess` と `JSON` を使う。

```gdscript
const SAVE_PATH := "user://save.json"

func save_game(data: Dictionary) -> void:
    var file := FileAccess.open(SAVE_PATH, FileAccess.WRITE)
    if file == null:
        push_error("セーブできません: %s" % error_string(FileAccess.get_open_error()))
        return
    file.store_string(JSON.stringify(data))

func load_game() -> Dictionary:
    if not FileAccess.file_exists(SAVE_PATH):
        return {}
    var file := FileAccess.open(SAVE_PATH, FileAccess.READ)
    var parsed = JSON.parse_string(file.get_as_text())
    return parsed if parsed is Dictionary else {}
```

`res://` は書き込めない（エクスポート後は読み取り専用）。書き込みは `user://` を使う。

## オブジェクトプール

弾やパーティクルを毎回 `instantiate()` / `queue_free()` すると、激しい場面で GC のように重くなる。使い回す。

```gdscript
var pool: Array[Node2D] = []

func get_bullet() -> Node2D:
    for bullet in pool:
        if not bullet.visible:
            return bullet
    var bullet := preload("res://scenes/bullet.tscn").instantiate()
    add_child(bullet)
    pool.append(bullet)
    return bullet
```

必要になる前に作っておくのは「先読み」だ。最初の 1 発だけ重い、という問題も消える。

## よくあるバグ

| 症状 | 原因 | 直し方 |
| --- | --- | --- |
| 移動がカクつく、速さがフレームレートで変わる | `_process()` で動かしている | `_physics_process()` に移す |
| 移動が極端に遅い / 速い | `move_and_slide()` の前に `velocity * delta` を掛けている | velocity に delta を掛けない（内部で処理される） |
| 重力だけおかしい | 重力に delta を掛けていない | `velocity += get_gravity() * delta` のように掛ける |
| 子ノードが null | `_ready()` 前に `@onready` の参照を使った | 初期化を `_ready()` 以降に移す |
| シグナルが届かない | `connect()` 忘れ、またはemit 前に queue_free した | 接続を `_ready()` で確認、emit の順番を見直す |
| 画面がスローまま戻らない | `Engine.time_scale` を戻し忘れた | `await` のあとに必ず `1.0` を代入 |
| エクスポート後にセーブが動かない | `res://` に書き込んでいる | `user://` に変える |
| 日本語が豆腐になる（Web） | ICU データ未導入 | エクスポートテンプレートの ICU Data を入れる |
| シーンが開けない | パスが壊れた | シーンを移動する前に Git で差分を見る |
