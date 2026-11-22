 * class [[SWFEditor]] function purgeUselessContents(): bool

# 説明

どこからも使われていないシェイプとビットマップを、SWF から削除します。[[SWFEditor.replaceMovieClip]] や [[SWFEditor.replaceShapeData]] のあとに残った、不要な素材を取り除いて、ファイルサイズを減らすのに使います。

削除するのは、次のどれにも当てはまらない、シェイプ（DefineShape〜4、DefineMorphShape / 2）とビットマップ（DefineBits〜、DefineBitsLossless / 2）です。

 * PlaceObject / PlaceObject2 / PlaceObject3 で配置されている（スプライトの中の配置も含む）
 * 使われているシェイプの塗りに使われている（ビットマップ）
 * 使われているボタンの絵として使われている
 * 書き出されている（ExportAssets / SymbolClass。ActionScript から `attachMovie()` や `BitmapData.loadBitmap()` で使うためのもの）

# 引数

 * (無し)

# 戻り値

 * bool: 成功すると `true`
 * `false`（何も削除しません）: 使われているシェイプ・ボタン・スプライト・配置タグの中に、解析できないものがある（何を使っているかが分からないため。v2.3 から。v2.2 までは、そこから使われているビットマップやシェイプも削除していました）

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$swf->replaceMovieClip('miku', file_get_contents('saitama.swf'));
$summary = function () use ($swf) {
    $c = array('shape' => 0, 'bitmap' => 0);
    foreach ($swf->getTagList() as $t) {
        $c['shape'] += in_array($t['code'], array(2, 22, 32, 83));
        $c['bitmap'] += in_array($t['code'], array(6, 21, 35, 20, 36));
    }
    return json_encode($c) . ' ' . strlen($swf->output()) . ' bytes';
};
echo $summary(), "\n";
var_dump($swf->purgeUselessContents());      // 元の miku が使っていた素材が消える
echo $summary(), "\n";
```

# 実行結果

```
{"shape":4,"bitmap":4} 74088 bytes
bool(true)
{"shape":2,"bitmap":2} 17582 bytes
```

# 備考

 * スプライト、フォント、テキスト、サウンド、ボタンなど、ほかの種類のキャラクターは、使われていなくても削除しません。
 * ActionScript が、キャラクター ID やリンケージ名以外の方法で素材を使うことは、ふつうありません。書き出し（リンケージ）の設定があれば残します。
 * タグが減るので、呼んだあとはタグインデックスがずれます。
 * コマンドラインのサンプル: `sample/swfpurgeuselesscontents.php`

# 関連

 * [[SWFEditor.replaceMovieClip]]
 * [[SWFEditor.removeTag]]
 * [[SWFEditor.convertBitmapDataToJpegTag]]
