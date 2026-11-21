 * class [[SWFEditor]] function replaceJpegData(int $image_id, string $jpegdata [, string $alphadata]): bool

# 説明

ビットマップ `$image_id` を、JPEG の画像で置き換えます。対象は、どの種類のビットマップタグ（JPEG でもロスレスでも）でもかまいません。タグの種類は、次のようになります。

| `$alphadata` | 置き換え後のタグ |
|---|---|
| 無し（または `''`） | DefineBitsJPEG2 |
| あり | DefineBitsJPEG3（元が DefineBitsJPEG4 なら、DefineBitsJPEG4 のまま） |

`$alphadata` は、[[SWFEditor.getJpegAlpha]] と同じ形式（1 ピクセル 1 バイト、幅 × 高さ バイト、非圧縮）です。swfed が zlib で圧縮して入れます。

# 引数

 * int $image_id: 置き換えるビットマップのキャラクター ID
 * string $jpegdata: JPEG ファイルのデータ
 * string $alphadata: アルファのデータ（省略可）

# 戻り値

 * bool: 成功すると `true`
 * `false`（タグは元のまま残ります）: その ID のビットマップが無い / `$jpegdata` が JPEG でない（SOI が無い、セグメントが壊れている、SOF・SOS が無い）

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$jpeg = file_get_contents('5.jpg');

var_dump($swf->replaceJpegData(1, $jpeg));
echo json_encode($swf->getTagDetail(2)), " ", $swf->getTagList()[2]['tagName'], "\n";

// 透明度つき: 左半分を透明にする
$size = getimagesizefromstring($jpeg);
$alpha = str_repeat(str_repeat("\x00", $size[0] / 2) . str_repeat("\xff", $size[0] - $size[0] / 2), $size[1]);
var_dump($swf->replaceJpegData(3, $jpeg, $alpha));
echo json_encode($swf->getTagDetail(5)), " ", $swf->getTagList()[5]['tagName'], "\n";

var_dump($swf->replaceJpegData(1, 'not a jpeg'));
```

# 実行結果

```
bool(true)
{"image_id":1,"jpeg_data_len":22722} DefineBitsJPEG2
bool(true)
{"image_id":3,"jpeg_data_len":22722,"alpha_data_len":120000} DefineBitsJPEG3
bool(false)
```

# 備考

 * JPEG の EOI（終端）より後ろのデータは捨てます。
 * `$alphadata` の長さは検査しません。画像の「幅 × 高さ」バイトを渡してください。
 * 新しい画像の大きさが元と違うとき、シェイプ側をどう合わせるかは [[SWFEditor.setShapeAdjustMode]] で決めます。
 * `$alphadata` に `null` を渡すと、PHP 8.1 以降では `E_DEPRECATED` になります。アルファが無いときは、引数を省略してください。
 * プログレッシブ JPEG は、Flash Player のバージョンによっては表示できません。ベースライン JPEG が安全です。
 * 画像の形式を自動で判別するなら [[SWFEditor.replaceBitmapData]] を使います。
 * コマンドラインのサンプル: `sample/swfreplacejpegdata.php`

# 関連

 * [[SWFEditor.getJpegData]]
 * [[SWFEditor.getJpegAlpha]]
 * [[SWFEditor.replaceBitmapData]]
 * [[SWFEditor.setShapeAdjustMode]]
