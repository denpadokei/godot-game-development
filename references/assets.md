# 無料で使える Godot アセットと入手先

Godot で「一から作る」ときの素材入手先。すべて**無償**で、ライセンスを確認したものを載せる。
アセット探しより先に、**何に使うか**（灰BOX／仮素材／最終素材）を決めると選びやすい。

## 目次

- [まずライセンスを読む](#まずライセンスを読む)
- [入手先一覧](#入手先一覧)
- [特におすすめのパック](#特におすすめのパック)
- [選び方と導入のチェック](#選び方と導入のチェック)

## まずライセンスを読む

「無料」と「自由に使える」は別。ダウンロード前に必ず表記を確認する。

| ライセンス | 商用 | 改変 | クレジット |
| --- | --- | --- | --- |
| CC0 / パブリックドメイン | OK | OK | 不要 |
| MIT / Boost | OK | OK | 著作権表示を残す（コード） |
| CC-BY | OK | OK | **要** |
| CC-BY-SA / OGA-BY | OK | OK | 要＋同一ライセンス継承 |
| GPL / LGPL | 要確認 | 要確認 | コードのライセンス互換性を確認 |
| CC-BY-NC | **不可** | OK | 要（商用販売できない） |

itz.io や OpenGameArt は**パックごとにライセンスが違う**。CC0 限定で探すか、個別ページの表記を読む。

## 入手先一覧

| 入手先 | 内容 | ライセンス | URL |
| --- | --- | --- | --- |
| **Godot Asset Library (AssetLib)** | アドオン、スクリプト、シェーダー、テンプレート、デモ。エディタの AssetLib タブから直接入れられる | すべて無料・オープンソース（MIT / GPL / Boost など）。**ページにライセンス欄あり** | https://godotengine.org/asset-library/asset |
| **Kenney** | 2D / 3D / UI / 音 / パーティクル / フォント。世界各国の.game jam でも定番 | 各アセットページで **CC0** 表記 | https://kenney.nl/assets |
| **itch.io — free + Godot タグ** | 3D ローポリ、アニメーション、Godot 専用シェーダーなど。数が多い | 作品ごと（CC0 が多いが要確認） | https://itch.io/game-assets/free/tag-godot |
| **OpenGameArt** | 2D アート、3D、テクスチャ、音楽、効果音。CC0 で絞り込み可 | 作品ごと（CC0 / CC-BY / SA など） | https://opengameart.org |
| **Godot 公式デモプロジェクト** | 公式サンプル。実装パターンの参考として最良 | **MIT** | https://github.com/godotengine/godot-demo-projects |
| **Google Fonts / Noto CJK** | Noto Sans JP など日本語フォント。7 ウェイト | SIL Open Font License | https://fonts.google.com/noto/fonts / https://github.com/notofonts/noto-cjk |

`CC0` はクレジット不要で商用・改変自由。「ありがとう」を書く余裕があれば書くが、義務ではない。

## 特におすすめのパック

| パック | 何に使うか | ライセンス | URL |
| --- | --- | --- | --- |
| **Kenney UI Pack / Interface Sounds / UI Audio** | ボタン・パネル・クリック音。UI の仮組みからそのまま仕上げまで | CC0 | https://kenney.nl/assets |
| **Kenney Particle Pack** | `GPUParticles2D` / `CPUParticles2D` のテクスチャ。命中や着地の火花・土煙に | CC0 | https://kenney.nl/assets |
| **Quaternius — Universal Animation Library** | 120+ の人型アニメ。Godot / Unity / Unreal 用に書き出し済み、root motion あり／なし | **CC0**（個人・教育・商用 OK） | https://quaternius.itch.io/universal-animation-library |
| **KayKit — Adventurers / Dungeon / Platformer** | ローポリのキャラ・小路・ダンジョン。FBX / glTF で Godot に読み込める | **CC0**（無加工の再販売と自作宣言は不可） | https://kaylousberg.itch.io/kaykit-adventurers |
| **Godot 公式デモ** | 2D / 3D / 物理 / シェーダー / UI の実装例。完整地を理解したいとき | MIT | https://github.com/godotengine/godot-demo-projects |
| **Noto Sans JP** | 日本語 UI の文字。細い書体は機能文字に向かないので中太以上を選ぶ | OFL | https://fonts.google.com/noto/fonts |

Godot の AssetLib で「Kenney」と検索すると、UI Audio / Interface Sounds / Particle Pack などが CC0 のまま入れられる。

## 選び方と導入のチェック

1. **まず灰BOXで遊びを決める**。素材は動きが固まってから入れる（`workflow.md` 参照）
2. ダウンロード前にライセンス欄をスクショかメモで残す。後で消えると困る
3. 画像はピクセル密度、3D はスケールと軸を合わせる。混在すると「貼り付けた」ように見える
4. 音は `pitch_scale` を少し揺らすと連続使用でも疲れない（`animation-feedback.md` 参照）
5. 文字はテクスチャに焼き込まず、フォントファイルとして入れる（`ui-design.md` 参照）
6. Godot 公式デモはブランチを自分のバージョンに合わせる（`master` は次期 4.x、`3.x` は 3.x 用）
7. 商用リリース前に、使ったアセットとライセンスの一覧を README かクレジット画面に残す

## ライセンス確認の落とし穴

- 「無料ダウンロード」は「商用利用 OK」を意味しない。特に itch.io の pay-what-you-want は**無料で取得してもライセンスが変わるとは限らない**
- CC-BY は表記が必須。ゲーム内のクレジット画面か README に作者名と URL を載せる
- GPL のコードを組み込むと、自作部分のライセンスに影響する可能性がある。ライブラリは AssetLib のライセンス欄を読む
- 「同じ色のパーティクル」と色情報の二重化は別の話（`ui-design.md` 参照）

## 出典

- Godot Engine, [About the Asset Library](https://docs.godotengine.org/en/stable/community/asset_library/what_is_assetlib.html) / [Using the Asset Library](https://docs.godotengine.org/en/stable/community/asset_library/using_assetlib.html) — 全アセット無料・オープンソースライセンス、カテゴリ／サポートレベル／バージョン／ライセンスで絞り込み、Featured / Community / Testing
- Kenney, [Assets](https://kenney.nl/assets) — 2D / 3D / UI / Audio / Particles、CC0 表記
- Quaternius, [Universal Animation Library](https://quaternius.itch.io/universal-animation-library) — 120+ アニメ、CC0
- Kay Lousberg, [KayKit Adventurers](https://kaylousberg.itch.io/kaykit-adventurers) — CC0、無加工の再販売不可
- Godot Engine, [godot-demo-projects](https://github.com/godotengine/godot-demo-projects) — MIT、ブランチとインポート手順
- itch.io, [Top free game assets tagged Godot](https://itch.io/game-assets/free/tag-godot) — 無料 Godot タグのアセット一覧
- OpenGameArt, https://opengameart.org — ライセンス別の絞り込み
- Google Fonts, [Noto fonts](https://fonts.google.com/noto/fonts) / notofonts, [noto-cjk](https://github.com/notofonts/noto-cjk) — Noto Sans JP、OFL
