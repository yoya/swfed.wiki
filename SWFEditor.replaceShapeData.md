 * class [[SWFEditor]] function replaceShapeData(int $shape_id, string $shapedata): bool

# 説明

キャラクター ID が `$shape_id` のシェイプを、`$shapedata` のシェイプで置き換えます。`$shapedata` は、シェイプの完全なタグ（[[SWFEditor.getShapeData]] の結果。別の SWF のものでもよい）です。

 * `$shapedata` の中のシェイプ ID は、`$shape_id` に書き換えられます。
 * タグの種類は、`$shapedata` のもの（DefineShape〜DefineShape4 など）になります。
 * 新しいシェイプが塗りに使っているビットマップの ID は、そのまま使われます。

# 引数

 * int $shape_id: 置き換えるシェイプのキャラクター ID
 * string $shapedata: 新しいシェイプのタグ（タグヘッダ + 本体）

# 戻り値

 * bool: 成功すると `true`
 * `false`: `$shape_id` のタグが無い・シェイプではない / `$shapedata` をシェイプとして解析できない

# 使用例

```php
<?php
// シェイプ 2 を、シェイプ 6 の形にする
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
echo json_encode($swf->getTagDetail(3)), "\n";
$shape = $swf->getShapeData(6);
var_dump($swf->replaceShapeData(2, $shape));
echo json_encode($swf->getTagDetail(3)), "\n";  // shape_id は 2 のまま、中身は 6 のもの
```

# 実行結果

```
{"shape_id":2,"fill_styles.count":2,"line_styles.count":0,"bitmap_ref":[1]}
bool(true)
{"shape_id":2,"fill_styles.count":2,"line_styles.count":0,"bitmap_ref":[5]}
```

# 備考

 * 別の SWF のシェイプを入れるとき、それがビットマップで塗られていれば、同じ ID のビットマップが入れ先の SWF に無いと、正しく表示されません。
 * `$shapedata` がシェイプのタグでない場合は、「ID の無いシェイプ本体」（swfed 0.37 以前の getShapeData の形式）として読もうとします。
 * コマンドラインのサンプル: `sample/swfreplaceshapedata.php`

# 関連

 * [[SWFEditor.getShapeData]]
 * [[SWFEditor.replaceTagDataByCID]]
 * [[SWFEditor.getShapeIdListByBitmapRef]]
