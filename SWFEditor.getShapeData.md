 * class [[SWFEditor]] function getShapeData(int $shape_id): string|false

# 説明

キャラクター ID が `$shape_id` のシェイプ（DefineShape、DefineShape2、DefineShape3、DefineShape4、DefineMorphShape、DefineMorphShape2）のタグ全体（タグヘッダと本体）を返します。

取り出したデータは、[[SWFEditor.replaceShapeData]] で、同じ SWF や別の SWF のシェイプと入れ替えられます。

# 引数

 * int $shape_id: シェイプのキャラクター ID

# 戻り値

 * string: シェイプのタグのバイト列
 * `false`: その ID のタグが無い / シェイプではない

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$shape = $swf->getShapeData(2);
echo strlen($shape), " bytes, code=", unpack('v', $shape)[1] >> 6, "\n";
var_dump($swf->isShapeTagData($shape));
var_dump($swf->getShapeData(1));               // 1 はビットマップ
```

# 実行結果

```
55 bytes, code=2
bool(true)
bool(false)
```

# 備考

 * シェイプがビットマップで塗られている場合、データの中にはビットマップの ID だけが入っています。ビットマップ自体は含みません。
 * コマンドラインのサンプル: `sample/swfgetshapedata.php`

# 関連

 * [[SWFEditor.replaceShapeData]]
 * [[SWFEditor.isShapeTagData]]
 * [[SWFEditor.getTagDataByCID]]
