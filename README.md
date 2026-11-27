# Shion's Curry Delight

スパイスを育ててカレーを作る、Farmer's Delight のアドオン Mod です。

Grow spices, make curry roux, and cook five kinds of curry rice.
An addon for Farmer's Delight.

![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-green)
![Forge](https://img.shields.io/badge/Forge-47.x-orange)

## 内容

- **スパイス4種**：唐辛子、ターメリック、クミン、コリアンダー
  - 植え付けアイテムは村の家のチェストから入手できます
  - 唐辛子は種から育てます（実から種を取り出すことも可能）
- **カレー粉**：スパイス4種をクラフト台で合成
- **カレールー**：カレー粉＋小麦＋ミルクボトルを調理鍋で調理（8個生成）
- **カレー5種**：チキン、ビーフ、ポーク、野菜、シーフード
  - ルー＋主材料＋野菜＋炊いた米を調理鍋で調理（容器：ボウル）
  - 栄養は5種統一：空腹度12、隠し満腹度20、Comfort 3分
- **スパイス袋**：スパイス9個を1袋に圧縮できる、設置可能なブロック

## 遊び方

```
村のチェストで植え付けアイテムを入手
→ スパイスを栽培
→ スパイス4種でカレー粉
→ カレー粉＋小麦＋ミルクボトル（調理鍋）でカレールー
→ ルー＋肉・野菜＋炊いた米（調理鍋）でカレー
```

## 動作環境

| 項目 | バージョン |
|---|---|
| Minecraft | 1.20.1 |
| Forge | 47.x |
| Farmer's Delight（必須） | 1.20.1-1.3.2 以降（1.3.4 で動作確認） |
| Java（ビルド時） | 17 |

### 任意連携

- **TofuCraftReload**（1.20.1-5.18.4.1 以降）
  唐辛子が相互互換になります。豆腐クラフトの唐辛子をこの Mod の
  レシピに使えるほか、この Mod の唐辛子も豆腐クラフト側の
  レシピ（豆板醤、南蛮漬け等）で使えるようになります。
  未導入でも単体で動作します。

## ビルド方法

1. JDK 17 を用意する
2. Forge MDK 1.20.1-47.4.28 のプロジェクトにソースを配置する
   （詳しい手順は SETUP.md を参照）
3. Farmer's Delight の jar を `libs/` に入れる
4. ビルドする

```
gradlew.bat build
```

`build/libs/` に `shions_curry_delight-1.0.0.jar` が生成されます。

## 設計書

仕様の詳細は [DESIGN.md](DESIGN.md) を参照してください。

## ライセンス

All Rights Reserved（仮。公開時に確定します）
