 * class [[SWFEditor]] function getJpegAlpha(int $image_id): string|false

# 説明

透明度つきの JPEG のビットマップ（DefineBitsJPEG3、DefineBitsJPEG4）の、アルファチャンネルを取り出します。

返すのは、zlib を展開したあとのデータです。1 ピクセルにつき 1 バイト（0 = 透明、255 = 不透明）が、左上から右下へ並んでいます。長さは「幅 × 高さ」バイトです。

# 引数

 * int $image_id: ビットマップのキャラクター ID

# 戻り値

 * string: アルファのデータ（幅 × 高さ バイト）
 * `false`: その ID のタグが DefineBitsJPEG3 / 4 でない / アルファのデータが無い

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$alpha = $swf->getJpegAlpha(3);
$size = $swf->getBitmapSize(3);
echo strlen($alpha), " bytes = {$size['width']} x {$size['height']}\n";
echo "first pixel: ", ord($alpha[0]), "\n";
var_dump($swf->getJpegAlpha(1));               // 1 は DefineBitsJPEG。アルファは無い
```

# 実行結果

```
52122 bytes = 219 x 238
first pixel: 0
bool(false)
```

# 備考

 * そのまま [[SWFEditor.replaceJpegData]] の第 3 引数に渡せます。
 * コマンドラインのサンプル: `sample/swfgetjpegalphadata.php`

# 関連

 * [[SWFEditor.getJpegData]]
 * [[SWFEditor.replaceJpegData]]
