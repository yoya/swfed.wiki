 * class [[SWFEditor]] function replaceGIFData(int $image_id, string $gifdata): bool

# 説明

ビットマップ `$image_id` を、GIF の画像で置き換えます。対象は、どの種類のビットマップタグでもかまいません。

置き換え後は、パレット形式（format 3）の DefineBitsLossless になります。GIF に透明色があれば、DefineBitsLossless2 になります。アニメーション GIF は、最初の 1 枚だけを使います。

# 引数

 * int $image_id: 置き換えるビットマップのキャラクター ID
 * string $gifdata: GIF ファイルのデータ

# 戻り値

 * bool: 成功すると `true`
 * `false`（タグは元のまま残ります）: その ID のビットマップが無い / GIF として読めない

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('colorformat.swf'));
var_dump($swf->replaceGIFData(4, file_get_contents('inasahama.gif')));
echo json_encode($swf->getTagDetail(4)), " ", $swf->getTagList()[4]['tagName'], "\n";
```

# 実行結果

```
bool(true)
{"image_id":4,"format":3,"width":176,"height":132,"colormap_count":256} DefineBitsLossless
```

# 備考

 * giflib 付きでビルドした場合だけ使えます（`php --ri swfed` の「GIF support」）。
 * 画像の大きさは、GIF の論理画面の大きさになります。最初のフレームがそれより小さい場合、周りは透明色（無ければ背景色）で埋めます。
 * コマンドラインのサンプル: `sample/swfreplacegifdata.php`

# 関連

 * [[SWFEditor.replaceBitmapData]]
 * [[SWFEditor.replacePNGData]]
 * [[SWFEditor.setShapeAdjustMode]]
