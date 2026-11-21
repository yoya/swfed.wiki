 * class [[SWFEditor]] function replaceTagDataByCID(int $cid, string $tagdata): bool

# 説明

キャラクター ID が `$cid` の定義タグを、`$tagdata` のタグ（タグヘッダと本体）で置き換えます。

`$tagdata` の中のキャラクター ID は、`$cid` に書き換えられます。そのため、別の SWF から [[SWFEditor.getTagDataByCID]] で取り出したタグを、ID を気にせずに入れられます。タグの種類は変わってもかまいません。

# 引数

 * int $cid: 置き換えるタグのキャラクター ID
 * string $tagdata: 新しいタグ（タグヘッダ + 本体）

# 戻り値

 * bool: 成功すると `true`
 * `false`: その ID のタグが無い / `$tagdata` が完全なタグでない

# 使用例

```php
<?php
// colorformat.swf のビットマップ 4（JPEG）を、negimiku.swf のビットマップ 1 として入れる
$from = new SWFEditor();
$from->input(file_get_contents('colorformat.swf'));
$tag = $from->getTagDataByCID(4);

$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
print_r($swf->getBitmapSize(1));
var_dump($swf->replaceTagDataByCID(1, $tag));
print_r($swf->getBitmapSize(1));
```

# 実行結果

```
Array
(
    [width] => 320
    [height] => 240
)
bool(true)
Array
(
    [width] => 100
    [height] => 50
)
```

# 備考

 * 書き換えられるのは、タグ自身の ID だけです。タグが参照している別のキャラクターの ID（シェイプが使うビットマップなど）は、そのままです。
 * ビットマップは [[SWFEditor.replaceBitmapData]]、シェイプは [[SWFEditor.replaceShapeData]]、スプライトは [[SWFEditor.replaceMovieClip]] のほうが簡単です。

# 関連

 * [[SWFEditor.getTagDataByCID]]
 * [[SWFEditor.replaceTagContentsByCID]]
 * [[SWFEditor.replaceTagData]]
