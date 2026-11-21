 * class [[SWFEditor]] function isShapeTagData(string $tagdata): bool

# 説明

`$tagdata` が、シェイプのタグ（DefineShape、DefineShape2、DefineShape3、DefineShape4、DefineMorphShape、DefineMorphShape2）かどうかを返します。

見るのはタグヘッダ（種類と長さ）だけです。読み込んである SWF とは関係なく、渡したデータだけで判定します。

# 引数

 * string $tagdata: タグ（タグヘッダ + 本体）

# 戻り値

 * bool: シェイプの完全なタグなら `true`

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
var_dump($swf->isShapeTagData($swf->getTagDataByCID(2)));   // DefineShape
var_dump($swf->isShapeTagData($swf->getTagDataByCID(1)));   // DefineBitsJPEG
var_dump($swf->isShapeTagData('not a tag'));
```

# 実行結果

```
bool(true)
bool(false)
bool(false)
```

# 備考

 * 保存しておいたタグのデータを、[[SWFEditor.replaceShapeData]] に渡してよいか確かめるのに使えます。

# 関連

 * [[SWFEditor.isBitmapTagData]]
 * [[SWFEditor.getShapeData]]
 * [[SWFEditor.replaceShapeData]]
