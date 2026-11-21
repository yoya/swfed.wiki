 * class [[SWFEditor]] function getShapeIdListByBitmapRef(int $bitmap_id): array

# 説明

ビットマップ `$bitmap_id` を塗りに使っているシェイプの、キャラクター ID の一覧を返します。

ビットマップを入れ替えると、どのシェイプの見た目が変わるかを調べるのに使います。

# 引数

 * int $bitmap_id: ビットマップのキャラクター ID

# 戻り値

 * array: シェイプの ID の配列。使っているシェイプが無ければ、空の配列

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
foreach (array(1, 3, 5, 99) as $bitmap_id) {
    echo "bitmap $bitmap_id: shape ", json_encode($swf->getShapeIdListByBitmapRef($bitmap_id)), "\n";
}
```

# 実行結果

```
bitmap 1: shape [2]
bitmap 3: shape [4]
bitmap 5: shape [6]
bitmap 99: shape []
```

# 備考

 * 逆向き（シェイプが使っているビットマップ）は、[[SWFEditor.getTagDetail]] の `bitmap_ref` で分かります。
 * コマンドラインのサンプル: `sample/swfgetshapeidlistbybitmapref.php`

# 関連

 * [[SWFEditor.getTagDetail]]
 * [[SWFEditor.setShapeAdjustMode]]
 * [[SWFEditor.replaceBitmapData]]
