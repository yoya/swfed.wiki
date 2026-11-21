 * class [[SWFEditor]] function removeTag(int $index, ?int $index_in_sprite = null): bool

# 説明

タグを 1 つ削除します。

 * 引数が 1 つのとき: タグインデックス `$index` の、最上位のタグを削除します。
 * 引数が 2 つのとき: `$index` は DefineSprite でなければなりません。そのスプライトの中の、`$index_in_sprite` 番目（0 から）のタグを削除します。

# 引数

 * int $index: タグインデックス（0 から）
 * ?int $index_in_sprite: スプライトの中での位置（0 から）。`null` か負の数なら、指定なしと同じ

# 戻り値

 * bool: 成功すると `true`
 * `false`: インデックスが範囲外 / `$index_in_sprite` を指定したのに、`$index` のタグが DefineSprite でない

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
echo count($swf->getTagList()), " tags\n";
var_dump($swf->removeTag(1));                   // DoAction を削除
echo count($swf->getTagList()), " tags\n";

$swf->input(file_get_contents('negimiku.swf'));
echo json_encode($swf->getTagDetail(9)), "\n"; // DefineSprite
var_dump($swf->removeTag(9, 0));                // スプライトの中の最初のタグを削除
var_dump($swf->removeTag(0, 0));                // 0 番目は SetBackgroundColor。スプライトではない
```

# 実行結果

```
7 tags
bool(true)
6 tags
{"sprite_id":7,"frame_count":19}
bool(true)
bool(false)
```

# 備考

 * 削除すると、それより後ろのタグのタグインデックスが 1 つずつ前にずれます。
 * 削除するタグを参照しているタグ（そのキャラクターを配置する PlaceObject2 など）は、そのまま残ります。
 * スプライトの中の ShowFrame を削除しても、スプライトの `frame_count` は変わりません。
 * PHP のスタブでは、2 番目の引数の名前が `$index_sprint` になっています（名前付き引数で呼ぶときの名前）。
 * v2.2 では、[[SWFEditor.replaceMovieClip]] で中身を入れ替えた直後のスプライトに対して使うと、指定したタグより前のタグも消えます（issue #148）。

# 関連

 * [[SWFEditor.getTagList]]
 * [[SWFEditor.replaceTagData]]
 * [[SWFEditor.purgeUselessContents]]
