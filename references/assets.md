# 欲しい機能は、作る前に探す（Godot の無料アセット）

このファイルの目的は**車輪の再発明を避けること**だ。機能が欲しくなったら、まず下の表で既存品を確認する。自前実装は「既存が無い／ライセンスが合わない／性能や見た目が合わない」ときの最後の手段にする。

## 目次

- [やりたいこと → 使うもの](#やりたいこと--使うもの)
- [自前実装に戻る判断基準](#自前実装に戻る判断基準)
- [選定の根拠（開発ブログ・SNS）](#選定の根拠開発ブログsns)
- [ライセンスの読み方](#ライセンスの読み方)
- [入手先一覧](#入手先一覧)
- [導入前に確認すること](#導入前に確認すること)

## やりたいこと → 使うもの

| やりたいこと | 使うもの | ライセンス | 自前実装を避けられる理由 |
| --- | --- | --- | --- |
| 人型キャラの走る・攻撃・死にアニメ | **Quaternius — Universal Animation Library / 2**（120〜130+ アニメ、Godot 用書き出し、root motion あり／なし） | CC0 | 人型リグへのリターゲットまで済み。作るのは数日単位 |
| キャラの追加モーション（走・ダッシュ・農作業） | **KayKit Character Animations** | CC0 | KayKit のキャラと同じリグでそのまま再生できる |
| プラットフォーマーの気持ちいい操作 | **Godot Learning — Platformer Starter**（coyote time / jump buffer / 可変ジャンプ / 42 テスト） | CC0 | `game-feel.md` で説明している調整が最初から入っている |
| FPS の移動・照準 | **Godot Learning — FPS Controller**（coyote time 込み / 54 テスト） | CC0 | 入力アクションとテストまで同梱 |
| カメラ追従・切替・演出 | **Phantom Camera**（Cinemachine 風カメラアドオン）／ Godot 公式デモ | MIT | Timeline や blend を自作する必要がない |
| 会話・選択肢・ノベル | **Dialogue Manager**（Godot 4.6+）／ **Dialogic 2**（Godot 4.5+） | 両方 MIT | エディタで分岐を書ける。ランタイムも付属 |
| セーブ／ロード、スロット、クラッシュセーフ書き込み | **MIT のセーブシステム**（Msumri/save-manager など） | MIT | `user://` の JSON を自前でシリアライズする前に確認 |
| インベントリ・クラフト・ドラッグ＆ドロップ | Godot Asset Library の **Inventory** 系アドオン | ページごとに確認 | 自作するとスロット構造と UI で何日も消費する |
| 3D 地形 | **Terrain3D**（Godot Asset Store） | MIT と掲載 | 高さマップ・スプラットマッピングを自作しない |
| Steam 連携（実績／ワークショップ） | **GodotSteam**（Asset Store） | ページで確認 | ネイティブバインディングを自前で書かない |
| UI のボタン・パネル・アイコン・クリック音 | **Kenney UI Pack / Interface Sounds / UI Audio** | CC0 | `ui-design.md` の focus 表示も揃っている |
| 日本語 UI の文字 | **Noto Sans JP**（Google Fonts / Noto CJK） | SIL OFL | 7 ウェイト。ライセンスファイルを同梱するだけ |
| 命中・着地の火花／土煙 | **Kenney Particle Pack**（80 アセット） | CC0 | Add ブレンド設定と一緒に使う（`animation-feedback.md`） |
| トゥーン／アウトライン／ピクセル化／水面 | **Godot Learning のシェーダー**（Toon / Sprite Outline / Pixelate / Stylized Water） | CC0 | 3 レンダラー対応済み、 パラメータも公開されている |
| 剣の軌跡・爆弾の尾 | **Godot Learning — Trail3D Effects** | CC0 | Trail3D の設定例がシーンで入っている |
| 3D の灰BOXレベル | **Godot Learning — Prototype Kit**／ Kenney Prototype Textures | CC0 | 1m グリッド・コリジョン付きで当日ブロックできる |
| リアルなテクスチャ／HDRI／スカイ | **Poly Haven**／ **ambientCG** | CC0 | 撮影・作成ではなく選択だけで済む |
| 効果音・BGM | **Kenney Audio**／ **Freesound**（CC0 で絞る） | CC0 / 要確認 | 短い音は WAV、音楽は Ogg ですぐ使える |
| 実装パターンの参考 | **Godot 公式デモプロジェクト**／ **Godot Learning** | MIT / CC0 | 完成プロジェクトを読む方が速い |

表中のライセンスは 2026-12-16 時点の各ページ表記。使う直前に再度確認する。

## 自前実装に戻る判断基準

既存品があっても、次に当てはまるなら自前でよい。そうでなければ使う。

- ライセンスが配布形態と衝突する（GPL をクローズド製品に入れる、CC-BY-NC を商用で使う など）
- ゲームの**中核の気持ちよさ**そのもので、調整値を自分の手で持つべきもの（例: 独自のダッシュ感）
- 使う機能の 5% しか使わないのにバイナリや依存が大幅に増える
- 既存アドオンが対象 Godot 版と合わない／更新が止まっていて直せない

「自分で作った方が勉強になる」は退役後に別プロジェクトでやればいい。リリースを目指すなら使う。

## 選定の根拠（開発ブログ・SNS）

| 情報源 | 内容 |
| --- | --- |
| [Oryn — Godot Assets: Free Sources and Import Settings for Godot 4](https://oryn.dev/blog/godot-assets)（2026-11） | アート素材は Kenney / Quaternius / KayKit / Poly Haven / ambientCG の 5 つに絞れると明言。AssetLib はツール用、アートは別と整理 |
| [Godot Learning](https://godotlearning.com/) | CC0 の完成プロジェクト。coyote time 付き Platformer Starter / FPS Controller がこの Skill の方針と一致 |
| [Reddit r/godot](https://www.reddit.com/r/godot/) | itch.io の無料・商用可、Quaternius の無料アニメが繰り返し推奨されている |
| [Godot Forum](https://forum.godotengine.org/) | Kenney Particle Pack と Add ブレンドの設定を実践者が指摘。3D では Kenney / KayKit が定番 |
| [Godot Asset Store](https://store.godotengine.org/) / [Asset Library](https://docs.godotengine.org/en/stable/community/asset_library/what_is_assetlib.html) | ベータの Store は無料のみ。Dialogue Manager（MIT）や Phantom Camera（MIT）などが並ぶ |

## ライセンスの読み方

| ライセンス | 商用 | 改変 | クレジット |
| --- | --- | --- | --- |
| CC0 / パブリックドメイン | OK | OK | 不要 |
| MIT / Boost | OK | OK | 著作権表示を残す（コード） |
| CC-BY | OK | OK | **要** |
| CC-BY-SA / OGA-BY | OK | OK | 要＋同一ライセンス継承 |
| GPL / LGPL | 要確認 | 要確認 | ライセンス互換性を確認 |
| CC-BY-NC | **不可** | OK | 商用販売不可 |

itch.io と OpenGameArt はパックごとに違う。Quaternius もほぼ CC0 だが**新しい 1 パックだけ QAL**（再配布制限）なので個別ページを読む。

## 入手先一覧

| 入手先 | 主な用途 | URL |
| --- | --- | --- |
| Godot Asset Library | アドオン・スクリプト・ツール（すべて無料・OSS） | https://godotengine.org/asset-library/asset |
| Godot Asset Store（後継・ベータ） | 上記のアドオン類。ベータ中は無料のみ | https://store.godotengine.org/ |
| Kenney | 2D / 3D / UI / 音 / パーティクル / フォント（CC0） | https://kenney.nl/assets |
| Quaternius | ローポリ 3D とアニメ（ほぼ CC0） | https://quaternius.com/ |
| KayKit | ローポリ RPG / ダンジョン / 街（CC0） | https://kaylousberg.com/game-assets |
| Poly Haven / ambientCG | リアル寄りのテクスチャ・HDRI（CC0） | https://polyhaven.com/ / https://ambientcg.com/ |
| itch.io（free + Godot） | 定番 3D キット、Godot 専用シェーダー | https://itch.io/game-assets/free/tag-godot |
| OpenGameArt | 2D / 3D / 音（ライセンス別） | https://opengameart.org |
| Godot 公式デモ | 実装例（MIT） | https://github.com/godotengine/godot-demo-projects |
| Godot Learning | CC0 の完成プロジェクトとシェーダー | https://godotlearning.com/assets |
| Google Fonts / Noto CJK | 日本語フォント（OFL） | https://fonts.google.com/noto/fonts |

## 導入前に確認すること

1. 欲しい機能を一言で書き、上の表で既存品を探す
2. ライセンスを `CREDITS.md` にメモ（CC-BY は作者名と URL）
3. 1 つだけテストシーンへ入れ、テクスチャごとコピー
4. 3D は 1.8m カプセルと比較し、ズレたら Import dock の Root Scale で一度だけ直す
5. glTF（`.glb`）を優先。FBX はスケール／マテリアル／アニメ名を確認。OBJ は静物以外は避ける
6. ピクセルアートは `Default Texture Filter = Nearest`、法線は OpenGL 形式（`nor_gl`）
7. ループ音では `finished` シグナルが発火しないことに注意
8. **スタイルは 1 つの入手先に揃える**。CC0 でも混ぜると別ゲームに見える

## 出典

- [Oryn — Godot Assets: Free Sources and Import Settings for Godot 4](https://oryn.dev/blog/godot-assets)（5 ソース、ライセンス、import 設定）
- [Godot Learning](https://godotlearning.com/)（CC0 の完成プロジェクトとシェーダー）
- [Dialogue Manager](https://store.godotengine.org/)（MIT）、[Dialogic 2](https://github.com/dialogic-godot/dialogic)（MIT）、[Phantom Camera](https://godotengine.org/asset-library/asset)（MIT）、[MIT セーブシステム](https://codingquests.io/resources/) / [Msumri/save-manager](https://github.com/Msumri/save-manager)
- [Reddit r/godot](https://www.reddit.com/r/godot/) / [Godot Forum](https://forum.godotengine.org/)（SNS 上の推奨と実践知）
- [Kenney](https://kenney.nl/assets) / [Quaternius](https://quaternius.com/) / [KayKit](https://kaylousberg.com/game-assets) / [Poly Haven](https://polyhaven.com/) / [ambientCG](https://ambientcg.com/)（各ライセンス）
- Godot 公式 [Asset Library](https://docs.godotengine.org/en/stable/community/asset_library/what_is_assetlib.html) / [godot-demo-projects](https://github.com/godotengine/godot-demo-projects)（MIT）
