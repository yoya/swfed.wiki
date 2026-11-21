 * class [[SWFEditor]] function setShapeAdjustMode(int $mode): bool

# 説明

ビットマップを別の大きさの画像に入れ替えたときに、そのビットマップを使っているシェイプを、どう調整するかを設定します。

設定は、そのあとの [[SWFEditor.replaceBitmapData]]、[[SWFEditor.replaceJpegData]]、[[SWFEditor.replacePNGData]]、[[SWFEditor.replaceGIFData]] に効きます。

| 定数 | 値 | 入れ替えたビットマップを使う各シェイプに対して |
|---|---|---|
| `SWFEditor::SHAPE_BITMAP_NONE` | 0 | 何もしない（初期値）。新しい画像は、元の画像と同じ倍率で貼られる |
| `SWFEditor::SHAPE_BITMAP_MATRIX_RESCALE` | 1 | 塗りの倍率を「元のサイズ ÷ 新しいサイズ」倍する。新しい画像が、元の画像と同じ領域に収まる |
| `SWFEditor::SHAPE_BITMAP_RECT_RESIZE` | 2 | シェイプの輪郭と外接矩形を「新しいサイズ ÷ 元のサイズ」倍する。シェイプが、新しい画像の大きさになる |
| `SWFEditor::SHAPE_BITMAP_TYPE_TILLED` | 4 | クリップ（1 枚だけ表示）のビットマップ塗りを、タイル（繰り返し）の塗りに変える |

値はビットの組み合わせなので、`|` で複数指定できます。

# 引数

 * int $mode: 上の定数、またはその組み合わせ

# 戻り値

 * bool: 常に `true`（値の検査はしません）

# 使用例

```php
<?php
$jpeg = file_get_contents('5.jpg');   // negimiku.swf のビットマップ 1 (320x240) とは違う大きさ
foreach (array('SHAPE_BITMAP_NONE', 'SHAPE_BITMAP_MATRIX_RESCALE', 'SHAPE_BITMAP_RECT_RESIZE') as $name) {
    $swf = new SWFEditor();
    $swf->input(file_get_contents('negimiku.swf'));
    $swf->setShapeAdjustMode(constant("SWFEditor::$name"));
    $swf->replaceJpegData(1, $jpeg);
    ob_start(); $swf->printTagData($swf->getShapeData(2)); $info = ob_get_clean();   // ビットマップ 1 を使うシェイプ
    echo "$name: ", trim(strtok(strstr($info, 'rect='), "\n")), "\n";
}
$size = $swf->getBitmapSize(1);
echo "new bitmap: {$size['width']}x{$size['height']}\n";
```

# 実行結果

```
SHAPE_BITMAP_NONE: rect=(0, 31)-(239, 210) (f_size=14)
SHAPE_BITMAP_MATRIX_RESCALE: rect=(0, 31)-(239, 210) (f_size=14)
SHAPE_BITMAP_RECT_RESIZE: rect=(0, 31)-(299, 255) (f_size=14)
new bitmap: 400x300
```

# 備考

 * 設定は SWFEditor オブジェクトごとで、変更するまで保たれます。input の前に呼んでもかまいません。
 * 大きさは、置換の前後のビットマップの幅と高さから求めます。大きさが分からない場合は、調整しません（エラーメッセージが出ます）。
 * `sample/` のスクリプトと `www/` のデモは、`SHAPE_BITMAP_RECT_RESIZE` を使っています。

# 関連

 * [[SWFEditor.replaceBitmapData]]
 * [[SWFEditor.applyShapeMatrixFactor]]
 * [[SWFEditor.applyShapeRectFactor]]
 * [[SWFEditor.getShapeIdListByBitmapRef]]
