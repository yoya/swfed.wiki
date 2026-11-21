 * class [[SWFEditor]] function replaceBitmapData(int|array $target, string $bitmapdata [, ?string $alphadata [, bool|array $options]]): bool

# 説明

ビットマップを、JPEG・PNG・GIF のどれかの画像で置き換えます。画像の形式は、データの先頭から自動で判別します。中では、[[SWFEditor.replaceJpegData]]、[[SWFEditor.replacePNGData]]、[[SWFEditor.replaceGIFData]] と同じ処理をします。画像の入れ替えは、ふつうはこのメソッドだけで足ります。

`$target` には、キャラクター ID か、条件の配列を渡します。条件の配列を渡すと、指定したキーのすべてに合う、ファイルの先頭から最初のビットマップを置き換えます。

| キー | 条件 |
|---|---|
| `width`、`height` | 幅・高さ（ピクセル）が一致 |
| `red`、`green`、`blue` | 左上のピクセルの色が、±10 の範囲で一致（色を比べるのは、ロスレスのビットマップだけ） |

`$options` は、bool（`without_converting` と同じ意味）か、次のキーを持つ配列です。

 * `without_converting`（bool）: 画像を変換せず、ファイルのバイト列をそのまま DefineBitsJPEG2 タグに入れます。PNG や GIF をこの形で入れた SWF は、SWF 8（Flash Player 8）以降でないと表示できません。`$alphadata` と `rgb15` は無視します。
 * `rgb15`（bool）: [[SWFEditor.replacePNGData]] と同じ。

# 引数

 * int|array $target: キャラクター ID、または条件の配列
 * string $bitmapdata: JPEG / PNG / GIF ファイルのデータ
 * ?string $alphadata: アルファのデータ（JPEG のときだけ使う。[[SWFEditor.replaceJpegData]] と同じ形式）
 * bool|array $options: オプション（省略可）

# 戻り値

 * bool: 成功すると `true`
 * `false`（タグは元のまま残ります）: 対象のビットマップが無い / 画像を読めない
 * `false` と `E_WARNING`: 画像の形式が分からない（Unknown Bitmap Format） / 条件に合うビットマップが無い / キャラクター ID が範囲外

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('colorformat.swf'));
$names = function () use ($swf) {
    $r = array();
    foreach ($swf->getTagList() as $i => $t) {
        if (isset($t['detail']) && ($d = $swf->getTagDetail($i)) && isset($d['image_id'])) {
            $r[] = $d['image_id'] . ':' . str_replace('DefineBits', '', $t['tagName']);
        }
    }
    return implode(' ', $r);
};
echo $names(), "\n";

// ID で指定。形式は自動判別
var_dump($swf->replaceBitmapData(1, file_get_contents('5.jpg')));
var_dump($swf->replaceBitmapData(2, file_get_contents('negimiku001.png')));
var_dump($swf->replaceBitmapData(3, file_get_contents('inasahama.gif')));
// 条件で指定: 幅 100、高さ 100 の最初のビットマップ
var_dump($swf->replaceBitmapData(array('width' => 100, 'height' => 100), file_get_contents('5.jpg')));
// PNG を変換せずに入れる（SWF 8 以降用）
var_dump($swf->replaceBitmapData(5, file_get_contents('negimiku001.png'), null, array('without_converting' => true)));
echo $names(), "\n";
```

# 実行結果

```
1:Lossless2 2:Lossless 3:Lossless2 4:JPEG2 5:Lossless 6:Lossless 7:Lossless
bool(true)
bool(true)
bool(true)
bool(true)
bool(true)
1:JPEG2 2:Lossless2 3:Lossless 4:JPEG2 5:JPEG2 6:JPEG2 7:Lossless
```

# 備考

 * 新しい画像の大きさが元と違うとき、シェイプ側をどう合わせるかは [[SWFEditor.setShapeAdjustMode]] で決めます。
 * PNG / GIF は、それぞれ libpng / giflib 付きでビルドした場合だけ使えます（`without_converting` なら、無くても入れられます）。
 * コマンドラインのサンプル: `sample/swfreplacebitmapdata.php`、`sample/swfreplacebitmapdata2.php`（オプションつき）

# 関連

 * [[SWFEditor.replaceJpegData]]
 * [[SWFEditor.replacePNGData]]
 * [[SWFEditor.replaceGIFData]]
 * [[SWFEditor.setShapeAdjustMode]]
 * [[SWFEditor.getBitmapSize]]
