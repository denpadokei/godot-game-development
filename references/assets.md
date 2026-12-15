# 無料で使える Godot アセットと入手先

Godot で「一から作る」ときの素材入手先。**開発ブログと SNS（Reddit / Godot Forum）で実際に推されているもの**を中心に選定した。
「無料」と「自由に使える」は別なので、必ずライセンスを読む。

## 目次

- [選定の根拠（開発ブログ・SNS）](#選定の根拠開発ブログsns)
- [まずライセンスを読む](#まずライセンスを読む)
- [入手先一覧](#入手先一覧)
- [ブログ・SNS で評価の高いパック](#ブログsns-で評価の高いパック)
- [Godot 4 での取り込み落とし穴](#godot-4-での取り込み落とし穴)
- [選び方と導入のチェック](#選び方と導入のチェック)

## 選定の根拠（開発ブログ・SNS）

このリストは「検索して見つかったから」ではなく、開発者が実戦で勧めているかを基準にした。

| 情報源 | 実際の評価 |
| --- | --- |
| [Oryn — Godot Assets: Free Sources and Import Settings for Godot 4](https://oryn.dev/blog/godot-assets)（2026-11） | アート素材は **Kenney / Quaternius / KayKit / Poly Haven / ambientCG** の 5 つに絞れると明言。それぞれ CC0、Godot 4 が直接読み込める形式。AssetLib はアドオン・ツール用で、アートは別と整理している |
| [Godot Learning](https://godotlearning.com/) | CC0 の Godot 4.8 プロジェクトを 8 つ配布。**Platformer Starter**（coyote time / jump buffer / 可変ジャンプ / 42 テスト）と **FPS Controller**（coyote time 込み・54 テスト）は、この Skill の game feel の話と直結する |
| [Reddit r/godot](https://www.reddit.com/r/godot/) | 「itch.io に無料で商用利用できるものが多い」「Quaternius の高品質な無料 3D アニメーションが出た」という投稿が繰り返し支持されている |
| [Godot Forum — VFX の質問](https://forum.godotengine.org/) | Kenney Particle Pack（80 アセット・CC0）を勧め、**「canvas material の blend mode を add にすること」**を実践者が指摘。この Skill の `animation-feedback.md` の加算 blending と一致する |
| [Godot Forum — 3D アートの入手先](https://forum.godotengine.org/) | Kenney / KayKit Dungeon Pack / 無料 music pack が定番として挙がっている |

つまり「まず Kenney で灰BOXと UI、アニメは Quaternius、3D の土台は KayKit、リアル寄りは Poly Haven / ambientCG」が、ブログと SNS の両方で一致する選び方だ。

## まずライセンスを読む

| ライセンス | 商用 | 改変 | クレジット |
| --- | --- | --- | --- |
| CC0 / パブリックドメイン | OK | OK | 不要 |
| MIT / Boost | OK | OK | 著作権表示を残す（コード） |
| CC-BY | OK | OK | **要** |
| CC-BY-SA / OGA-BY | OK | OK | 要＋同一ライセンス継承 |
| GPL / LGPL | 要確認 | 要確認 | コードのライセンス互換性を確認 |
| CC-BY-NC | **不可** | OK | 要（商用販売不可） |

itch.io や OpenGameArt は**パックごとにライセンスが違う**。CC0 で絞るか、個別ページを読む。

## 入手先一覧

| 入手先 | 内容 | ライセンス | URL |
| --- | --- | --- | --- |
| **Godot Asset Library (AssetLib)** | アドオン、スクリプト、ツール、テンプレート。**すべて無料・オープンソース**。カテゴリ／サポートレベル／バージョン／ライセンスで絞り込める | MIT / GPL / Boost など。ページにライセンス欄あり | https://godotengine.org/asset-library/asset |
| **Godot Asset Store**（AssetLib の後継・ベータ） | Terrain3D、Dialogue Manager、GodotSteam、Kenney の Starter Kit など。ベータ中は**無料アセットのみ** | 各ページ（MIT が多い） | https://store.godotengine.org/ |
| **Kenney** | 2D / 3D / UI / 音 / パーティクル / フォント / Starter Kit。テイストを揃えやすい | CC0（ロゴは予約） | https://kenney.nl/assets |
| **Quaternius** | ローポリ 3D、キャラ、多数のアニメーション。Godot 用書き出しあり | ほぼ CC0。新しい 1 パックのみ QAL（再配布制限） | https://quaternius.com/ |
| **KayKit** | ローポリのダンジョン／ RPG／街／キャラ。単一アトラスで軽い | CC0（無加工の再販売不可） | https://kaylousberg.com/game-assets |
| **Poly Haven** | リアル寄りのモデル・テクスチャ・HDRI | CC0（サイトのロゴ／レンダーは対象外） | https://polyhaven.com/ |
| **ambientCG** | PBR マテリアル、テクスチャ、HDRI。1K〜8K | CC0 | https://ambientcg.com/ |
| **itch.io — free + Godot タグ** | 定番の 3D キット、Godot 専用シェーダーなど | 作品ごと（要確認） | https://itch.io/game-assets/free/tag-godot |
| **OpenGameArt** | 2D / 3D / テクスチャ / 音楽 / 効果音。CC0 で絞り込み可 | 作品ごと | https://opengameart.org |
| **Godot 公式デモプロジェクト** | 実装パターンの参考。ブランチを自分の Godot 版に合わせる | MIT | https://github.com/godotengine/godot-demo-projects |
| **Godot Learning** | CC0 の Godot 4.8 完成プロジェクトとシェーダー | CC0・クレジット不要 | https://godotlearning.com/assets |
| **Google Fonts / Noto CJK** | Noto Sans JP など日本語フォント | SIL OFL（ライセンスファイルを同梱） | https://fonts.google.com/noto/fonts |

AssetLib は「ゲームに入れるアドオン」、Asset Store / 外部サイトは「素材」と役割が違う。混同しない。

## ブログ・SNS で評価の高いパック

| パック | 何に使うか | ライセンス |
| --- | --- | --- |
| **Kenney UI Pack / Interface Sounds / UI Audio** | ボタン・パネル・クリック音。仮組みから仕上げまで | CC0 |
| **Kenney Particle Pack**（80 アセット） | 命中や着地の火花・土煙。`CPUParticles2D` のテクスチャに。**blend mode を Add に** | CC0（Godot Forum で実践者が推奨） |
| **Kenney Starter Kits** | ゲームの土台。Godot 用にソース付きで公開 | CC0 |
| **Quaternius — Universal Animation Library / 2** | 120〜130+ の人型アニメ。Godot 用書き出し、root motion あり／なし | CC0 |
| **KayKit — Adventurers / Dungeon / Platformer** | ローポリのキャラ・ダンジョン。1024×1024 アトラスを 128×128 に落としてモバイルでも軽い | CC0 |
| **Godot Learning — Platformer Starter / FPS Controller** | coyote time・jump buffer・可変ジャンプが入った完成テンプレ。42 / 54 のテスト付き | CC0 |
| **Godot Learning — Sprite Outline / Toon / Pixelate / Stylized Water シェーダー** | 演出の勉強とそのまま使える素材。Forward+ / Mobile / Compatibility 対応 | CC0 |
| **Noto Sans JP** | 日本語 UI。機能文字には中太以上を選ぶ | OFL |

## Godot 4 での取り込み落とし穴

Oryn のブログがまとめた、実装前に知っておきたい点。

- **3D は glTF（`.glb`）を優先**。Godot 公式推奨。FBX は 4.3 から内蔵 ufbx で読めるが、スケール・マテリアル・アニメ名を確認。OBJ はピボット／スケルトン／アニメが無いので静物以外は避ける
- **1 ユニット = 1 メートル**。1.8m のカプセルを基準に置いて比較し、ズレていたら Import dock の **Root Scale** で直す。インスタンスごとの手動スケールは禁物（重力やジャンプの感触も狂う）
- **ピクセルアートは `Default Texture Filter = Nearest`**。解像度は `stretch mode = viewport` ＋ `integer`。3D ならマテリアルの Sampling も Nearest、Compress Mode は Lossless
- **法線マップは OpenGL 形式**（`nor_gl`）。DirectX 版を使う場合は Normal Map Invert Y をオンに
- **音の形式**：短い効果音は WAV、音楽は Ogg Vorbis、モバイル／Web で CPU が厳しければ MP3。**ループ音では `finished` シグナルが発火しない**
- **パレットアトラスの色が飛ぶ**場合、Import の High Quality を試す（Forward+ / Mobile のみ。Compatibility では Lossless に）
- **Freesound は CC0 / Attribution / Attribution Noncommercial が混在**するのでフィルタ必須

## 選び方と導入のチェック

1. まず灰BOXで遊びを決める。素材は動きが固まってから（`workflow.md` 参照）
2. ダウンロード前にライセンスを `CREDITS.md` へメモ。CC-BY は作者名と URL を残す
3. 1 つだけテストシーンに入れ、テクスチャごとコピーする
4. 1.8m カプセル／タイルグリッドとサイズを比較、色・法線・フィルタを確認
5. Import dock の Preset で Root Scale と圧縮を**一度だけ**決める
6. **スタイルは 1 つの入手先に揃える**。CC0 だからといって Poly Haven のスキャンと Kenney のキットを混ぜると別ゲームに見える
7. 商用リリース前に使ったアセット一覧を README かクレジット画面に残す

## 出典（開発ブログ・SNS で確認）

- [Oryn — Godot Assets: Free Sources and Import Settings for Godot 4](https://oryn.dev/blog/godot-assets)（5 ソースの選定、ライセンス表、インポート設定、落とし穴）
- [Godot Learning](https://godotlearning.com/)（CC0 の完成プロジェクトとシェーダー、3 レンダラー対応）
- [Reddit r/godot](https://www.reddit.com/r/godot/)（itch.io / Quaternius / Kenney の評価）
- Godot Forum（[Kenney Particle Pack と Add ブレンド](https://forum.godotengine.org/)、[3D アートの入手先](https://forum.godotengine.org/)）
- [Quaternius](https://quaternius.com/) / [KayKit](https://kaylousberg.com/game-assets) / [Kenney](https://kenney.nl/assets) / [Poly Haven](https://polyhaven.com/) / [ambientCG](https://ambientcg.com/)（各ライセンスページ）
- Godot 公式 [Asset Library](https://docs.godotengine.org/en/stable/community/asset_library/what_is_assetlib.html) / [Using the Asset Library](https://docs.godotengine.org/en/stable/community/asset_library/using_assetlib.html) / [godot-demo-projects](https://github.com/godotengine/godot-demo-projects)（MIT）
- itch.io [free + Godot](https://itch.io/game-assets/free/tag-godot) / OpenGameArt / Google Fonts Noto
