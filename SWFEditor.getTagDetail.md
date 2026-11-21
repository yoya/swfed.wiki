 * class [[SWFEditor]] function getTagDetail(int $index): array|false

# 説明

タグインデックスで指定したタグを解析して、主な値を連想配列で返します。ID（キャラクター ID）や、インスタンス名・変数名を調べるのに使います。

返すキーは、タグの種類によって違います。

| タグ（番号） | キー |
|---|---|
| DefineBitsJPEG (6)、DefineBitsJPEG2 (21)、DefineBitsJPEG3 (35)、DefineBitsJPEG4 (90) | `image_id`、`jpeg_data_len`、`alpha_data_len`（アルファがあるときだけ） |
| DefineBitsLossless (20)、DefineBitsLossless2 (36) | `image_id`、`format`（3 = パレット、4 = 15 ビット RGB、5 = 32 ビット）、`width`、`height`、`colormap_count`（format 3 だけ） |
| DefineShape (2)、DefineShape2 (22)、DefineShape3 (32)、DefineShape4 (83)、DefineMorphShape (46)、DefineMorphShape2 (84) | `shape_id`、`fill_styles.count`、`line_styles.count`、`bitmap_ref`（塗りに使っているビットマップの ID の配列。無ければキーも無い） |
| DefineSprite (39) | `sprite_id`、`frame_count` |
| DefineEditText (37) | `edit_id`、`variable_name`、`initial_text`（後ろの 2 つは、空でないときだけ） |
| DefineSound (14) | `sound_id`、`format`、`rate`、`is_16bits`、`is_stereo`、`sound_samples_count`、`sound_data_len` |
| DoAction (12)、DoInitAction (59) | `action_list_count`、`action_sprite`（DoInitAction だけ） |
| PlaceObject (4)、PlaceObject2 (26) | `character_id`（PlaceObject2 は、指定があるときだけ）、`depth`、`name`（インスタンス名。あるときだけ） |

# 引数

 * int $index: タグインデックス（[[SWFEditor.getTagList]] の配列の添字。0 から）

# 戻り値

 * array: 上の表のキーを持つ連想配列
 * `false`: `$index` が範囲外 / 表に無い種類のタグ（getTagList に `detail` が無い） / タグが壊れていて解析できない

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
foreach ($swf->getTagList() as $index => $tag) {
    if (isset($tag['detail'])) {
        echo "[$index] ", $tag['tagName'], ": ", json_encode($swf->getTagDetail($index)), "\n";
    }
}
```

# 実行結果

```
[2] DefineBitsJPEG: {"image_id":1,"jpeg_data_len":14769}
[3] DefineShape: {"shape_id":2,"fill_styles.count":2,"line_styles.count":0,"bitmap_ref":[1]}
[4] PlaceObject2: {"character_id":2,"depth":1}
[5] DefineBitsJPEG3: {"image_id":3,"jpeg_data_len":13423,"alpha_data_len":52122}
[6] DefineShape: {"shape_id":4,"fill_styles.count":1,"line_styles.count":0,"bitmap_ref":[3]}
[7] DefineBitsJPEG3: {"image_id":5,"jpeg_data_len":14443,"alpha_data_len":51027}
[8] DefineShape: {"shape_id":6,"fill_styles.count":2,"line_styles.count":0,"bitmap_ref":[5]}
[9] DefineSprite: {"sprite_id":7,"frame_count":19}
[10] PlaceObject2: {"character_id":7,"depth":2,"name":"miku"}
```

# 備考

 * スプライトの中のタグは指定できません。中を見るには [[SWFEditor.swfInfo]] を使います。
 * 文字列（`name`、`variable_name`、`initial_text`）は、SWF に入っているバイト列のままです。SWF 5 以前は Shift_JIS などのことがあります。→ [[Basics]]
 * DefineSound の値は、SWF のフィールドの値そのままです（`format` 2 = MP3、`rate` 0〜3 = 5.5 / 11 / 22 / 44 kHz）。
 * 負の `$index` は、`E_WARNING` を出して `false` を返します。

# 関連

 * [[SWFEditor.getTagList]]
 * [[SWFEditor.getTagData]]
 * [[SWFEditor.swfInfo]]
 * [[Tags]]
