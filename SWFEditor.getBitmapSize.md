 * class [[SWFEditor]] function getBitmapSize(int $bitmap_id): array|false

# 説明

ビットマップ（DefineBitsJPEG〜4、DefineBitsLossless / 2）の幅と高さを、ピクセルで返します。

# 引数

 * int $bitmap_id: ビットマップのキャラクター ID

# 戻り値

 * array: `['width' => int, 'height' => int]`
 * `false`: その ID のビットマップが無い / 大きさを読み取れない（壊れた JPEG など）

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('colorformat.swf'));
foreach (array(1, 2, 4, 8) as $id) {
    $size = $swf->getBitmapSize($id);
    echo "$id: ", $size ? "{$size['width']}x{$size['height']}" : 'false', "\n";   // 8 はシェイプ
}
```

# 実行結果

```
1: 50x50
2: 50x100
4: 100x50
8: false
```

# 備考

 * コマンドラインのサンプル: `sample/swfgetbitmapsize.php`

# 関連

 * [[SWFEditor.getTagDetail]]
 * [[SWFEditor.replaceBitmapData]]
