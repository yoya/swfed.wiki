 * class [[SWFEditor]] function getJpegData(int $image_id): string|false

# 説明

JPEG のビットマップ（DefineBitsJPEG、DefineBitsJPEG2、DefineBitsJPEG3、DefineBitsJPEG4）の画像を、ふつうの JPEG ファイルの形で取り出します。

SWF の中の JPEG は、圧縮用のテーブル（DQT、DHT）が別のタグ（JPEGTables）に分かれていたり、セグメントの並びが独特だったりします。getJpegData は、それを画像ビューアで開ける JPEG に組み立て直します。→ [[SWF-JPEG]]

# 引数

 * int $image_id: ビットマップのキャラクター ID

# 戻り値

 * string: JPEG ファイルのデータ
 * `false`: その ID の JPEG のタグが無い（ロスレスのビットマップは [[SWFEditor.getPNGData]]）

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$jpeg = $swf->getJpegData(1);
echo strlen($jpeg), " bytes, ", bin2hex(substr($jpeg, 0, 2)), "...", bin2hex(substr($jpeg, -2)), "\n";
$size = getimagesizefromstring($jpeg);
echo $size[0], "x", $size[1], " ", $size['mime'], "\n";
// file_put_contents('1.jpg', $jpeg);
var_dump($swf->getJpegData(2));                // 2 はシェイプ
```

# 実行結果

```
14769 bytes, ffd8...ffd9
320x240 image/jpeg
bool(false)
```

# 備考

 * 透明度（アルファ）は JPEG には入りません。[[SWFEditor.getJpegAlpha]] で別に取り出します。
 * SWF 8 以降の DefineBitsJPEG2 / 3 には、PNG や GIF のデータがそのまま入っていることがあります。
 * コマンドラインのサンプル: `sample/swfgetjpegdata.php`

# 関連

 * [[SWFEditor.getJpegAlpha]]
 * [[SWFEditor.replaceJpegData]]
 * [[SWFEditor.getPNGData]]
 * [[SWF-JPEG]]
