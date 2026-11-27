# Shion's Curry Delight 設計書

| 項目 | 内容 |
|---|---|
| Mod名 | Shion's Curry Delight |
| modid | `shions_curry_delight`（記号・大文字不可のため） |
| 対象 | Minecraft 1.20.1 / Forge / Java 17 |
| 前提Mod | Farmer's Delight 1.20.1-1.3.4（必須。開発では libs に入れて参照） |
| 連携Mod | TofuCraftReload 1.20.1-5.18.4.1（任意。無くても単体で動作する） |
| バージョン | 設計書 v1.0（2026-11-27、フェーズ3完了時点の実装に合わせて整理） |
| Modバージョン | 1.0.0 |

---

## 1. コンセプト

スパイスを育て、カレー粉とカレールーを作り、ルー＋肉・野菜＋炊いた米で
いろいろなカレーを作れるようにする、Farmer's Delight のアドオン。

```
村のチェストで植え付けアイテムを入手
↓ 栽培
スパイス4種（唐辛子・ターメリック・クミン・コリアンダー）
↓ クラフト台（不定形）
カレー粉
↓ 調理鍋（＋小麦＋ミルクボトル）
カレールー ×8
↓ 調理鍋（＋主材料＋野菜＋炊いた米、容器：ボウル）
カレー 5種
```

---

## 2. アイテム一覧

### 2.1 スパイスと植え付けアイテム

| アイテムID | 日本語名 | 植え付けに使うもの | 備考 |
|---|---|---|---|
| `shions_curry_delight:chili_pepper` | 唐辛子 | 唐辛子の種（別アイテム） | 豆腐クラフトの唐辛子と相互互換（§6） |
| `shions_curry_delight:chili_pepper_seeds` | 唐辛子の種 | これ自体 | 唐辛子からは種を取り出せる（§4.4） |
| `shions_curry_delight:turmeric` | ターメリック | ターメリック自体（根で増える） | |
| `shions_curry_delight:cumin` | クミン | クミン自体（種そのものがスパイス） | |
| `shions_curry_delight:coriander` | コリアンダー | コリアンダー自体（種そのものがスパイス） | |

唐辛子は実をそのまま植えるのではなく、**種から育てる**（決定事項）。
豆腐クラフトも同じ方式（`tofucraft:chili` → `tofucraft:seeds_chili`）。

### 2.2 中間素材

| アイテムID | 日本語名 | 英語名 |
|---|---|---|
| `shions_curry_delight:curry_powder` | カレー粉 | Curry Powder |
| `shions_curry_delight:curry_roux` | カレールー | Curry Roux |

### 2.3 カレー（完成品・5種）

すべてボウル入り料理。栄養バランスは5種統一（決定事項）：

| 項目 | 値 |
|---|---|
| 空腹度回復 | **12**（肉ゲージ6本分） |
| 隠し満腹度回復 | **20**（FoodProperties換算では saturationMod ≒ 0.83） |
| 付与効果 | **Comfort（`farmersdelight:comfort`）3分 = 3600 tick** |
| スタック | ボウル料理のため16（FDのボウル料理に準拠） |

※ 隠し満腹度は仕様上、食後の空腹度を超えては蓄積されない点に注意
（空腹状態から食べた場合は実効12が上限。それでも設定値としては20とする）。

| アイテムID | 日本語名 |
|---|---|
| `shions_curry_delight:chicken_curry_rice` | チキンカレーライス |
| `shions_curry_delight:beef_curry_rice` | ビーフカレーライス |
| `shions_curry_delight:pork_curry_rice` | ポークカレーライス |
| `shions_curry_delight:vegetable_curry_rice` | 野菜カレーライス |
| `shions_curry_delight:seafood_curry_rice` | シーフードカレーライス |

### 2.4 スパイス袋（圧縮ブロック）

スパイス4種は9個を1袋に圧縮できる（§4.5）。袋は **設置できるブロック**
として実装し、FD の米袋（`farmersdelight:rice_bag`）と同じ方式・見た目の
系統にする。

| ブロックID | 日本語名 | 圧縮元 |
|---|---|---|
| `shions_curry_delight:chili_pepper_bag` | 唐辛子の袋 | 唐辛子 ×9 |
| `shions_curry_delight:turmeric_bag` | ターメリックの袋 | ターメリック ×9 |
| `shions_curry_delight:cumin_bag` | クミンの袋 | クミン ×9 |
| `shions_curry_delight:coriander_bag` | コリアンダーの袋 | コリアンダー ×9 |

モデルは通常のキューブ（`cube_bottom_top`）を採用。側面は麻布＋スパイスの
エンブレム、上面は開口部に中身の粒が見える表現とした（当初は袋型の専用
モデルも試したが、見た目の都合でキューブに統一。2026-11-27）。

---

## 3. 作物と種の入手

### 3.1 作物

| 作物ブロックID | 植えるもの | 収穫物 | 成長段階 |
|---|---|---|---|
| `chili_pepper_crop` | 唐辛子の種 | 唐辛子（完熟時は種も追加ドロップ、幸運で増加） | 8段階（age 0-7） |
| `turmeric_crop` | ターメリック | ターメリック | 8段階 |
| `cumin_crop` | クミン | クミン | 8段階 |
| `coriander_crop` | コリアンダー | コリアンダー | 8段階 |

- 植え付けは耕地（Farmland）。骨粉対応、水・明るさ条件はバニラ作物に準拠。
- 唐辛子の種は `forge:seeds` タグと `minecraft:villager_plantable_seeds` 相当の
扱いにする（豆腐クラフトの `tofucraft:seeds_chili` と同じ登録方式）。
- 実装はバニラ `CropBlock` の継承（`SpiceCropBlock`）で、
`getBaseSeedId()` のみをオーバーライドする。成長はバニラの randomTick
そのままで、tick 処理の追加やブロックエンティティは持たない
（マルチサーバーでも負荷にならない構成。2026-11-27 にコード再確認済み）。
- 骨粉はバニラ仕様で1回につき age +2〜5 のため、2〜3回で完熟する。
8段階のまま採用（2026-11-27 確定）。
- 作物モデルには `"render_type": "minecraft:cutout"` の明示が必須
（無いとソリッド描画になりテクスチャが黒く表示される。FD の作物モデルも
全て明示している。2026-11-27 に実機で確認）。

### 3.2 種（植え付けアイテム）の入手方法

**村の家のチェストから確率で入手する。入手難易度は低めに設定する。**

- 実装方式：Forge のグローバルルートモディファイアで、
バニラの村の家チェスト（`minecraft:chests/village/village_plains_house`、
`village_taiga_house`、`village_snowy_house`、`village_savanna_house`、
`village_desert_house`）にアイテムを追加する。村タイプ5種 × アイテム4種で
モディファイアは全20件
  - GLMの型は自前シリアライザ `shions_curry_delight:add_item`
  （コード側で登録。`loot/AddItemModifier` ＋ `registry/ModLootModifiers`）
  - テーブルIDは `chests/village/village_○○_house` が正しい
  （当初 `chests/village_○○_house` と誤記し、存在しないテーブルを
  参照していたため抽選が空振りしていた。2026-11-27に実機確認で判明）
  - 当初 `forge:add_table` / `forge:add_item` で実装したが、いずれも
  デコードエラーで動作しなかった。**Forge 1.20.1 には `forge:` 名前空間の
  GLMシリアライザが登録されていない**のが原因（FD・豆腐クラフトとも
  自前シリアライザを登録していることを jar 解析で確認。2026-11-27）
- 確率：植え付けアイテム4種それぞれ **50%の確率で1個** を追加
（1チェストから1種以上出る確率は約94%。序盤で無理なく揃う想定）
  - 当初は「25%で1〜2個」だったが、個数は1個に変更し、代わりに確率を
  50%へ引き上げた（2026-11-27、ユーザーの要望）
- 一度入手すれば栽培と §4.4 の種取りで自給できるため、初回入手のみの関門とする

---

## 4. レシピ

### 4.1 カレー粉（クラフト台・不定形）

- 種類：`minecraft:crafting_shapeless`
- 材料：唐辛子 ×1、ターメリック ×1、クミン ×1、コリアンダー ×1
- 成果物：カレー粉 ×1
- **唐辛子だけはアイテムID直指定ではなくタグ指定にする**（§6）。
他3種は当面このMod専用なのでアイテム直指定でよい。

```json
{
"type": "minecraft:crafting_shapeless",
"ingredients": [
{ "tag": "shions_curry_delight:chili_peppers"},
{ "item": "shions_curry_delight:turmeric"},
{ "item": "shions_curry_delight:cumin"},
{ "item": "shions_curry_delight:coriander"}
],
"result": { "item": "shions_curry_delight:curry_powder", "count": 1}
}
```

### 4.2 カレールー（Farmer's Delight 調理鍋）

- 種類：`farmersdelight:cooking`
- 材料：カレー粉 ×1、小麦 ×1、ミルクボトル ×1
- 牛乳は **ミルクボトル**（`farmersdelight:milk_bottle`）を使う。
牛乳バケツはスタックできないため不採用。
- 指定は `farmersdelight:milk_bottle` 直指定とする
（`#forge:milk` タグだと牛乳バケツも許容してしまうため）。
- 成果物：**カレールー ×8**
- 容器：なし（ルーはそのまま取り出せる素材アイテムとする）
- 調理時間・経験値：200 tick / 1.0 exp（FDの既存鍋レシピ準拠）
- **ミルクボトルの空き瓶は鍋から排出される**（§7 検証済み）。
プレイヤーは瓶を回収して再利用できる。

```json
{
"type": "farmersdelight:cooking",
"ingredients": [
{ "item": "shions_curry_delight:curry_powder"},
{ "item": "minecraft:wheat"},
{ "item": "farmersdelight:milk_bottle"}
],
"result": { "item": "shions_curry_delight:curry_roux", "count": 8},
"cookingtime": 200,
"experience": 1.0
}
```

### 4.3 カレー 5種（Farmer's Delight 調理鍋）

共通ルール：

- 種類：`farmersdelight:cooking`、容器は **ボウル**（`minecraft:bowl`）
- 共通材料：カレールー ×1、**炊いた米**（`farmersdelight:cooked_rice`）×1
- 生米（`farmersdelight:rice`）ではなく炊いた米を使う（決定事項）
- **炊いた米のボウルは鍋から排出される**（§7 検証済み）。
容器スロットのボウルと合わせて実質ボウル消費は1個で済む。
- 調理鍋の材料枠は最大6枠なので、1レシピの材料は合計6個以内
- **主材料の肉は「生肉」と「生の切り身」の両方に対応し、焼いたものは非対応**
（決定事項）。1枠に複数候補を持てる Ingredient の配列形式
（どれか1つを入れればよい）で実装する。

| カレー | 材料（共通：ルー＋炊いた米 に加えて） |
|---|---|
| チキン | 鶏肉枠［生鶏肉 `minecraft:chicken` ／ 生の鶏肉切り身 `farmersdelight:chicken_cuts`］、ニンジン、玉ねぎ、ジャガイモ |
| ビーフ | 牛肉枠［生牛肉 `minecraft:beef` ／ ひき肉 `farmersdelight:minced_beef`］、ジャガイモ、ニンジン、玉ねぎ |
| ポーク | 豚肉枠［生豚肉 `minecraft:porkchop` ／ 生ベーコン `farmersdelight:bacon`］、ジャガイモ、ニンジン、玉ねぎ |
| 野菜 | ニンジン、ジャガイモ、玉ねぎ、キャベツ |
| シーフード | 魚枠［生タラ `minecraft:cod` ／ 生サーモン `minecraft:salmon` ／ 生タラ切り身 `farmersdelight:cod_slice` ／ 生サーモン切り身 `farmersdelight:salmon_slice`］、玉ねぎ、トマト |

玉ねぎは `farmersdelight:onion`、キャベツは `farmersdelight:cabbage`、
トマトは `farmersdelight:tomato` を使う。野菜類は可能なら FD が使う
`forge:crops/*` タグ指定に寄せる。

### 4.4 唐辛子の種取り（クラフト台・不定形）

豆腐クラフトの `tofucraft:seeds_chili` レシピに倣う：

- 唐辛子（タグ `#shions_curry_delight:chili_peppers`）×1 → 唐辛子の種 ×1
- これにより豆腐クラフトの唐辛子からも自Modの種が作れ、栽培に接続できる

### 4.5 スパイス袋（圧縮／展開）

FD の米袋・クレートと同じレシピ形式にする：

- 圧縮：クラフト台の定形クラフトでスパイスを3×3に9個並べる → 袋 ×1
  - 唐辛子の袋だけは材料にタグ `#shions_curry_delight:chili_peppers` を使い、
    豆腐クラフトの唐辛子でも詰められるようにする（混在も可）
  - 他3種は各アイテム直指定
- 展開：袋 ×1 の不定形クラフト → スパイス ×9
  - 唐辛子の袋を開けると自Modの唐辛子 ×9 になる
    （袋経由で自Modの唐辛子に統一される仕様とする）
- 袋はブロックとして設置でき、破壊すると袋アイテムとして回収できる

---

## 5. 依存関係

- Farmer's Delight：**必須依存**（`mods.toml` で mandatory 指定）。
調理鍋レシピ、炊いた米、ミルクボトル、米・玉ねぎ等の作物を流用する。
- TofuCraftReload：**任意依存**。コード依存は持たず、データ（タグ＋
レシピ上書き）だけで連携する（§6）。`mods.toml` では ordering = AFTER
を指定し、データパックの読み込み順を豆腐クラフトより後にする（§6.3）。
- JEI：任意。鍋レシピ・不定形レシピは既存のレシピタイプなので、
専用対応なしでも JEI に表示される想定。

---

## 6. 豆腐クラフトとの唐辛子相互互換

検証対象：TofuCraftReload-1.20.1-5.18.4.1 の jar 内容（2026-11-26）。

### 6.1 検証で判明した事実

- 豆腐クラフトの唐辛子のアイテムIDは **`tofucraft:chili`**（`chili_pepper` ではない）
- 種は **`tofucraft:seeds_chili`**。唐辛子1個 → 種1個の不定形レシピがある
- 唐辛子作物 `tofucraft:chili_crop`（age 0-7）は唐辛子をドロップする
- 豆腐クラフトは唐辛子を Forge 共通タグ（`forge:crops/*`）に**登録していない**
（種だけが `forge:seeds` に登録されている）
- 豆腐クラフト側で唐辛子を使うレシピは**全てアイテム直指定**
（`{ "item": "tofucraft:chili"}`）。対象は次の6件：
`seeds_chili`、`doubanjiang`、`nanban`、`nanbantofu`、`hell_mabou`、
`hell_red_soup`（hell_red_soup は唐辛子2枠）

### 6.2 自Mod側のレシピで豆腐の唐辛子を使えるようにする

レシピでは唐辛子をアイテムIDで直指定せず、必ずタグ経由で参照する。

1. 受け皿タグ `data/shions_curry_delight/tags/items/chili_peppers.json`：
自Modの唐辛子 ＋ `tofucraft:chili`（`"required": false` を付け、
豆腐クラフト未導入でもエラーにしない）

```json
{
"replace": false,
"values": [
"shions_curry_delight:chili_pepper",
{ "id": "tofucraft:chili", "required": false}
]
}
```

2. Forge 共通タグ `forge:crops/chili_pepper` にも両方の唐辛子を登録する
（豆腐側エントリは `required: false`）。共通タグで材料を指定する
他Modのレシピでも両方の唐辛子が使えるようになる。
3. 自Modのレシピ（カレー粉 §4.1、種取り §4.4）は
`#shions_curry_delight:chili_peppers` を参照する。

### 6.3 豆腐側のレシピで自Modの唐辛子を使えるようにする

豆腐側レシピは直指定のため、タグだけでは互換にならない。
**レシピ上書き（オーバーライド）で対応する**：

- §6.1 の6レシピと**同じレシピID**のJSONを、自Modの
`data/tofucraft/recipes/` 配下に同梱する
- 内容は原本をそのままコピーし、唐辛子の材料だけを
`{ "tag": "shions_curry_delight:chili_peppers"}` に差し替える
（`hell_red_soup` は2枠とも差し替え。レシピタイプ
`tofucraft:tofu_pot_shapeless` 等の独自フィールドは原本通り維持する）
- 各JSONに `"forge:condition": "forge:mod_loaded"`（tofucraft）相当の
条件を付け、豆腐クラフト未導入時は読み込まれないようにする
- `mods.toml` の任意依存に ordering = AFTER を指定し、自Modの
データが豆腐クラフトより後に読み込まれて上書きが効くようにする

### 6.4 互換の範囲

- 互換対象は「収穫物としての唐辛子アイテム」のみ。
- 作物ブロック・種はModごとに別物とし、植え替え互換はしない
（ただし §4.4 により豆腐の唐辛子から自Modの種は作れる）。

---

## 7. Farmer's Delight 側の検証結果

検証対象：FarmersDelight-1.20.1-1.3.2 の jar 内容（2026-11-26）。
1.3.4 でも再検証済み：data・assets は完全一致し、調理鍋・アイテム登録等の
関連クラスも同一だった。1.3.4 の差分はキャンバス看板・ロープ・トマトの
ブロック関連のみで、本節の仕様はそのまま有効。

- 調理鍋（CookingPotBlockEntity）は調理完了時に各材料の
**残留容器（craftRemainder）を鍋の正面方向に排出する**仕様
（`ejectIngredientRemainder`）。ユーザーの記憶通り。
- `farmersdelight:cooked_rice` は残留容器＝**ボウル**で登録されている
（bowlFoodItem：food＋craftRemainder(BOWL)＋stacksTo(16)）。
→ カレーの材料に使うとボウルが1個排出されて戻ってくる。
- `farmersdelight:milk_bottle` は残留容器＝**ガラス瓶**で登録されている
（drinkItem：craftRemainder(GLASS_BOTTLE)＋stacksTo(16)）。
→ ルー調理で使うとガラス瓶が1個排出されて戻ってくる。
- 鍋レシピの牛乳指定は FD 自身も `#forge:milk` タグを使っているが、
本Modでは §4.2 の通りミルクボトル直指定とする。
- Comfort 効果は `farmersdelight:comfort` として実在する。

---

## 8. プロジェクト構成

```
shions-curry-delight/
├─ build.gradle / gradle.properties # ForgeGradle, Forge 1.20.1-47.4.28
├─ libs/ # FD等の依存jar（flatDir リポジトリ＋ fg.deobf で参照）
├─ src/main/java/com/shion/shionscurrydelight/
│ ├─ ShionsCurryDelight.java # メインクラス
│ ├─ registry/ ModItems, ModBlocks, ModCreativeTabs, ModLootModifiers
│ ├─ block/ SpiceCropBlock
│ ├─ item/ CurryRiceItem
│ └─ loot/ AddItemModifier（村チェスト追加用 GLM）
└─ src/main/resources/
  ├─ META-INF/mods.toml # FD必須・豆腐任意(AFTER)を宣言
  ├─ assets/shions_curry_delight/ # lang (ja_jp / en_us), models, textures
  └─ data/
    ├─ shions_curry_delight/ # recipes, loot_tables, loot_modifiers, tags
    ├─ tofucraft/recipes/ # §6.3 の互換上書きレシピ6件
    └─ forge/ # tags, loot_modifiers/global_loot_modifiers.json
```

レシピ・タグ等のJSONは手書きで管理する（DataGen は使用しない）。

---

## 9. 開発フェーズ

| フェーズ | 内容 | 状態 |
|---|---|---|
| 0 | 環境構築：Forge MDK セットアップ、FD導入して動作確認（jar検証は完了）。エディタは **VS Code**（`gradlew genVSCodeRuns` で起動構成を生成。手順は SETUP.md） | ✅ 完了 |
| 1 | MVP：アイテム登録（スパイス4種・唐辛子の種・カレー粉・ルー・カレー5種）、全レシピ、唐辛子タグ互換＋豆腐側レシピ上書き | ✅ 完了（実機確認済み） |
| 2 | 作物：スパイス4種の作物ブロック、村チェストへのルート追加 | ✅ 完了（実機確認済み） |
| 3 | 仕上げ：テクスチャ（FD準拠の画風）、日本語・英語 lang、スパイス袋ブロック4種 | ✅ 完了（実機確認済み） |

---

## 10. 決定・検証の履歴

v0.1 → v0.2 で解消した事項：

- ✅ 豆腐クラフトの唐辛子ID = `tofucraft:chili`（jar検証）
- ✅ 豆腐側レシピは直指定 → レシピ上書き方式に決定（§6.3）
- ✅ 種の入手 = 村の家チェストから確率（各種25%で1〜2個）
- ✅ 炊いた米のボウルは鍋から排出される（jar検証）
- ✅ ミルクボトルのガラス瓶は鍋から排出される（jar検証）
- ✅ 主材料は生肉＋生の切り身の両対応、焼いたものは非対応
- ✅ 唐辛子は種から育てる（種アイテムを新設）
- ✅ 栄養バランス = 空腹度12／隠し満腹度20／Comfort 3分で統一

v0.2 → v0.3 で解消した事項：

- ✅ テクスチャの画風 = Farmer's Delight 準拠（統一感を優先）
- ✅ 進捗（アドバンスメント）= **当面なし**。料理の難易度が高くないため
  誘導の意味が薄い。将来のアップデートでの追加はあり得る
- ✅ 圧縮 = クレートではなく **スパイス袋**（9個→1袋、設置可能なブロック、
  FDの米袋方式で展開も可能）に決定（§2.4 / §4.5）

v0.3 → フェーズ2実装時（2026-11-27）の実装方式の確定：

- ✅ 村チェストへの追加方式は自前シリアライザ `shions_curry_delight:add_item`
  （村5種 × アイテム4種＝20件）に確定。`forge:add_table` / `forge:add_item` は
  Forge 1.20.1 にシリアライザが登録されておらず使用不可だった（FD jar の
  解析で、各Modが自前登録する方式だと判明）。個数は1個とし、確率は
  25%→50%に引き上げ（§3.2）
- ✅ カレーの調理鍋レシピに容器（ボウル）を必須化
  （`"container": {"item": "minecraft:bowl"}`。ボウルなしで受け取れるのは
  不自然というユーザーの判断。当初データで指定が漏れていたものを修正）

フェーズ3完了時（2026-11-27）の確定事項：

- ✅ テクスチャ一式を作成（アイテム12点、作物4種×8段階、袋4種）
- ✅ 成長段階は8段階で確定（骨粉2〜3回で完熟するバニラ仕様を了承）
- ✅ 袋ブロックのモデルは通常のキューブに統一（§2.4）
- ✅ 作物モデルへの `render_type: cutout` 明示が必須と判明（§3.1）

残っている暫定値（動作に支障はないが公開時に見直す）：

- カレーの調理時間 200 tick / 経験値 1.0（FD準拠の仮値）
- 袋ブロックの硬さ 0.8 / 音は羊毛（仮値）
- mods.toml の license は All Rights Reserved（公開時に最終決定）

今後のアップデート候補：進捗の追加、カレーの種類追加、
TofuCraft 互換の製品環境での再テスト。
