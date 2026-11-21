 * class [[SWFEditor]] function replaceTagData(int $index, string $tagdata): bool

# 説明

タグインデックスで指定したタグを、`$tagdata` のタグで置き換えます。`$tagdata` は、完全な 1 つのタグ（タグヘッダと本体。たとえば [[SWFEditor.getTagData]] の結果）でなければなりません。

タグの種類が変わってもかまいません。調べるのはタグヘッダ（種類と長さ）だけで、本体の中身は調べません。

# 引数

 * int $index: 置き換えるタグのタグインデックス（0 から）
 * string $tagdata: 新しいタグ（タグヘッダ + 本体）

# 戻り値

 * bool: 成功すると `true`
 * `false`: `$index` が範囲外 / `$tagdata` が完全なタグでない（長さが足りない）

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
echo bin2hex($swf->getTagData(0)), "\n";      // SetBackgroundColor: 白
// SetBackgroundColor(9)、長さ 3、RGB = (0x33, 0x66, 0x99)
$tag = pack('v', (9 << 6) | 3) . "\x33\x66\x99";
var_dump($swf->replaceTagData(0, $tag));
echo bin2hex($swf->getTagData(0)), "\n";
var_dump($swf->replaceTagData(0, "\x43"));      // タグとして短すぎる
```

# 実行結果

```
4302ffffff
bool(true)
4302336699
bool(false)
```

# 備考

 * キャラクター ID はそのまま使われます。別の SWF から持ってきた定義タグを入れるときは、ID がぶつからないか確かめるか、[[SWFEditor.replaceTagDataByCID]] を使ってください。
 * タグを 1 つ増やす（挿入する）メソッドはありません。

# 関連

 * [[SWFEditor.getTagData]]
 * [[SWFEditor.replaceTagDataByCID]]
 * [[SWFEditor.removeTag]]
