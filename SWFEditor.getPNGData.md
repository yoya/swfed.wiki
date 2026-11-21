 * class [[SWFEditor]] function getPNGData(int $image_id): string|false

# 説明

ロスレスのビットマップ（DefineBitsLossless、DefineBitsLossless2）の画像を、PNG ファイルとして取り出します。

| SWF の中の形式 | PNG |
|---|---|
| format 3（パレット） | パレットの PNG。DefineBitsLossless2 は、透明度を tRNS に入れる |
| format 4（15 ビット RGB） | RGB の PNG（1 チャンネル 8 ビットに広げる） |
| format 5（24 / 32 ビット） | DefineBitsLossless は RGB、DefineBitsLossless2 は RGBA の PNG |

# 引数

 * int $image_id: ビットマップのキャラクター ID

# 戻り値

 * string: PNG ファイルのデータ
 * `false`: その ID のロスレスのタグが無い（JPEG のビットマップは [[SWFEditor.getJpegData]]） / 変換に失敗した

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('colorformat.swf'));
foreach (array(1, 2, 3, 4) as $id) {
    $png = $swf->getPNGData($id);
    if ($png === false) {
        echo "$id: false\n";                    // 4 は DefineBitsJPEG2
        continue;
    }
    $size = getimagesizefromstring($png);
    echo "$id: ", strlen($png), " bytes, {$size[0]}x{$size[1]} ", $size['mime'], "\n";
}
```

# 実行結果

```
1: 145 bytes, 50x50 image/png
2: 176 bytes, 50x100 image/png
3: 113 bytes, 100x50 image/png
4: false
```

# 備考

 * libpng 付きでビルドした場合だけ使えます（`php --ri swfed` の「PNG support」）。
 * SWF の中の DefineBitsLossless2 は、色にアルファを掛けた値（premultiplied alpha）を持っています。PNG にするときに、元の色に戻します。
 * コマンドラインのサンプル: `sample/swfgetpngdata.php`

# 関連

 * [[SWFEditor.replacePNGData]]
 * [[SWFEditor.getJpegData]]
 * [[SWFEditor.getBitmapSize]]
