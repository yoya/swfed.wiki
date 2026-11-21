 * class [[SWFEditor]] function printTagData(string $tagdata): bool

# 説明

`$tagdata`（完全な 1 つのタグ。たとえば [[SWFEditor.getTagData]] の結果）を解析して、[[SWFEditor.swfInfo]] と同じ書式で表示します。SWF 全体でなく、特定のタグだけを見たいときに使います。

# 引数

 * string $tagdata: タグ（タグヘッダ + 本体）

# 戻り値

 * bool: 成功すると `true`
 * `false`: `$tagdata` が完全なタグでない

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$swf->printTagData($swf->getTagData(10));       // PlaceObject2
```

# 実行結果

```
tag=PlaceObject2(26)  length=14
    (clipact,clipdepth,name,ratio,coltrans,mat,cid,move)=(0,0,1,0,0,1,1,0)
    character_id=7
    (has_scale=no)  (has_rotate=no)
    translate=(39.95,28.00):bits=11
    name=miku
```

# 備考

 * 表示は PHP の出力を通るので、`ob_start()` で受け取れます。
 * コマンドラインのサンプル: `sample/swfprinttagdata.php`

# 関連

 * [[SWFEditor.swfInfo]]
 * [[SWFEditor.getTagData]]
