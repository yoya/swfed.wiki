 * class [[SWFEditor]] function replaceTagContentsByCID(int $cid, string $contents): bool

# 説明

キャラクター ID が `$cid` の定義タグの「中身」（キャラクター ID より後ろ）を、`$contents` に置き換えます。[[SWFEditor.getTagContentsByCID]] の逆です。

タグの種類と ID は変わりません。`$contents` の中身は調べません。

# 引数

 * int $cid: キャラクター ID
 * string $contents: 新しい中身（ID の後ろの部分）

# 戻り値

 * bool: 成功すると `true`
 * `false`: その ID のタグが無い

# 使用例

```php
<?php
// シェイプ 2 の中身を、シェイプ 6 のものにする（どちらも DefineShape）
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$contents = $swf->getTagContentsByCID(6);
var_dump($swf->replaceTagContentsByCID(2, $contents));
var_dump($swf->getTagContentsByCID(2) === $contents);
echo json_encode($swf->getTagDetail(3)), "\n";  // shape_id は 2 のまま
```

# 実行結果

```
bool(true)
bool(true)
{"shape_id":2,"fill_styles.count":2,"line_styles.count":0,"bitmap_ref":[5]}
```

# 備考

 * タグの種類は変わらないので、同じ種類のタグの中身を渡してください（DefineShape の中身を DefineShape3 に入れる、などはできません）。種類ごと入れ替えるなら [[SWFEditor.replaceTagDataByCID]] を使います。

# 関連

 * [[SWFEditor.getTagContentsByCID]]
 * [[SWFEditor.replaceTagDataByCID]]
