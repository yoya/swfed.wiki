 * class [[SWFEditor]] function getTagData(int $index): string|false

# 説明

タグインデックスで指定したタグ全体（タグヘッダと本体）を、[[SWFEditor.output]] が書き出すのと同じバイト列で返します。

取り出したタグは、[[SWFEditor.replaceTagData]] で（別の SWF にも）入れられます。[[SWFEditor.printTagData]] で中身を表示できます。

# 引数

 * int $index: タグインデックス（0 から）

# 戻り値

 * string: タグのバイト列
 * `false`: `$index` が範囲外

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
$data = $swf->getTagData(0);       // SetBackgroundColor
echo bin2hex($data), "\n";
// 先頭 2 バイト（リトルエンディアン）の上位 10 ビットがタグの番号、下位 6 ビットが長さ
$header = unpack('v', $data)[1];
echo "code=", $header >> 6, " length=", $header & 0x3f, "\n";
var_dump($swf->getTagData(100));
```

# 実行結果

```
4302ffffff
code=9 length=3
bool(false)
```

# 備考

 * 長さが 63 バイト以上のタグは、ヘッダが 6 バイト（下位 6 ビットが `0x3f`、続く 4 バイトが長さ）になります。
 * スプライトの中のタグは指定できません。
 * キャラクター ID で指定するなら [[SWFEditor.getTagDataByCID]]、シェイプなら [[SWFEditor.getShapeData]] が使えます。

# 関連

 * [[SWFEditor.replaceTagData]]
 * [[SWFEditor.getTagDataByCID]]
 * [[SWFEditor.printTagData]]
 * [[SWFEditor.getTagList]]
