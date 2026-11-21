 * class [[SWFEditor]] function isBitmapTagData(string $tagdata): bool

# 説明

`$tagdata` が、ビットマップのタグ（DefineBitsJPEG、DefineBitsJPEG2、DefineBitsJPEG3、DefineBitsJPEG4、DefineBitsLossless、DefineBitsLossless2）かどうかを返します。

見るのはタグヘッダ（種類と長さ）だけです。読み込んである SWF とは関係なく、渡したデータだけで判定します。

# 引数

 * string $tagdata: タグ（タグヘッダ + 本体）

# 戻り値

 * bool: ビットマップの完全なタグなら `true`

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
var_dump($swf->isBitmapTagData($swf->getTagDataByCID(1)));  // DefineBitsJPEG
var_dump($swf->isBitmapTagData($swf->getTagDataByCID(3)));  // DefineBitsJPEG3
var_dump($swf->isBitmapTagData($swf->getTagDataByCID(2)));  // DefineShape
```

# 実行結果

```
bool(true)
bool(true)
bool(false)
```

# 関連

 * [[SWFEditor.isShapeTagData]]
 * [[SWFEditor.getTagDataByCID]]
