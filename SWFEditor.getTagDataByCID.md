 * class [[SWFEditor]] function getTagDataByCID(int $cid): string|false

# 説明

キャラクター ID が `$cid` の定義タグ（シェイプ、ビットマップ、スプライト、テキストなど）を探して、タグ全体（タグヘッダと本体）を返します。[[SWFEditor.getTagData]] の、ID で指定する版です。

# 引数

 * int $cid: キャラクター ID（0〜65535）

# 戻り値

 * string: タグのバイト列
 * `false`: その ID のタグが無い

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$data = $swf->getTagDataByCID(7);              // DefineSprite
echo strlen($data), " bytes, code=", unpack('v', $data)[1] >> 6, "\n";
var_dump($data === $swf->getTagData(9));       // タグインデックス 9 と同じタグ
var_dump($swf->getTagDataByCID(100));
```

# 実行結果

```
61 bytes, code=39
bool(true)
bool(false)
```

# 備考

 * 探すのは最上位のタグだけです。
 * 範囲外の `$cid`（負の数、65536 以上）は、`E_WARNING` を出して `false` を返します。

# 関連

 * [[SWFEditor.replaceTagDataByCID]]
 * [[SWFEditor.getTagContentsByCID]]
 * [[SWFEditor.getTagData]]
