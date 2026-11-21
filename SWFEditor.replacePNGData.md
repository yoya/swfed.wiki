 * class [[SWFEditor]] function replacePNGData(int $image_id, string $pngdata [, array $options]): bool

# 説明

ビットマップ `$image_id` を、PNG の画像で置き換えます。対象は、どの種類のビットマップタグでもかまいません。タグの種類は、PNG の形式で決まります。

| PNG | 置き換え後 |
|---|---|
| パレット | format 3。透明度（tRNS）があれば DefineBitsLossless2、なければ DefineBitsLossless |
| RGB | DefineBitsLossless、format 5（`rgb15` を指定すると format 4） |
| RGB + アルファ | DefineBitsLossless2、format 5 |

グレースケールは RGB に変換し、1 チャンネル 16 ビットは 8 ビットに減らします。グレースケールや RGB の PNG の透明度（tRNS）は、アルファチャンネルになります。

オプション:

 * `rgb15`（bool）: RGB の PNG を、15 ビットカラー（format 4）で入れます。サイズは小さくなりますが、色数が減ります。RGB 以外の PNG では無視します（エラーメッセージが出ます）。

# 引数

 * int $image_id: 置き換えるビットマップのキャラクター ID
 * string $pngdata: PNG ファイルのデータ
 * array $options: オプション（省略可）

# 戻り値

 * bool: 成功すると `true`
 * `false`（タグは元のまま残ります）: その ID のビットマップが無い / PNG として読めない / 幅か高さが 65535 を超える

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('colorformat.swf'));
echo json_encode($swf->getTagDetail(4)), " ", $swf->getTagList()[4]['tagName'], "\n";
var_dump($swf->replacePNGData(4, file_get_contents('negimiku001.png')));
echo json_encode($swf->getTagDetail(4)), " ", $swf->getTagList()[4]['tagName'], "\n";
var_dump($swf->replacePNGData(4, 'not a png'));
```

# 実行結果

```
{"image_id":4,"jpeg_data_len":809} DefineBitsJPEG2
bool(true)
{"image_id":4,"format":5,"width":219,"height":238} DefineBitsLossless2
bool(false)
```

# 備考

 * libpng 付きでビルドした場合だけ使えます。
 * `$options` を渡すなら配列でなければなりません（`null` は `TypeError`）。
 * 新しい画像の大きさが元と違うとき、シェイプ側をどう合わせるかは [[SWFEditor.setShapeAdjustMode]] で決めます。
 * コマンドラインのサンプル: `sample/swfreplacepngdata.php`

# 関連

 * [[SWFEditor.getPNGData]]
 * [[SWFEditor.replaceBitmapData]]
 * [[SWFEditor.replaceGIFData]]
 * [[SWFEditor.setShapeAdjustMode]]
