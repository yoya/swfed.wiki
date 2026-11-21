 * class [[SWFEditor]] function getTagContentsByCID(int $cid): string|false

# 説明

キャラクター ID が `$cid` の定義タグの「中身」を返します。タグ本体から、先頭の 2 バイト（キャラクター ID）を除いた部分です。タグヘッダも含みません。

ID に依存しない形でタグの中身を保存しておき、[[SWFEditor.replaceTagContentsByCID]] で別の ID のタグに入れる、という使い方ができます。

# 引数

 * int $cid: キャラクター ID

# 戻り値

 * string: タグの中身（ID の後ろ）
 * `false`: その ID のタグが無い

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$contents = $swf->getTagContentsByCID(1);      // DefineBitsJPEG: ID の後ろは JPEG のデータ
echo strlen($contents), " bytes, ", bin2hex(substr($contents, 0, 4)), "\n";

$tag = $swf->getTagDataByCID(1);                // タグ全体は、ヘッダ 6 バイト + ID 2 バイト + 中身
var_dump($contents === substr($tag, 6 + 2));
```

# 実行結果

```
14769 bytes, ffd8ffe0
bool(true)
```

# 関連

 * [[SWFEditor.replaceTagContentsByCID]]
 * [[SWFEditor.getTagDataByCID]]
