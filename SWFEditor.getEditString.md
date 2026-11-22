 * class [[SWFEditor]] function getEditString(string $name): string|null|false

# 説明

テキストフィールド（ダイナミックテキスト / 入力テキスト。DefineEditText タグ）の、初期テキストを返します。

`$name` には、テキストフィールドに付けた変数名を渡します。変数名が一致するフィールドが無ければ、`$name` を 10 進のキャラクター ID（たとえば `"2"`）としても探します。ID として探すのは、`$name` の全体が 10 進の数字（1〜5 桁）のときだけです（v2.3 から。v2.2 までは、`"5th"` が ID 5 のフィールドに、数字で始まらない名前が ID 0 のフィールドに一致しました）。

# 引数

 * string $name: テキストフィールドの変数名、またはキャラクター ID

# 戻り値

 * string: 初期テキスト（SWF に入っているバイト列のまま）
 * `null`: フィールドは見つかったが、初期テキストが無い
 * `false`: 一致するフィールドが無い

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
var_dump($swf->getEditString('textvar'));      // 変数名で
var_dump($swf->getEditString('2'));            // キャラクター ID で
var_dump($swf->getEditString('no_such_name'));
```

# 実行結果

```
string(7) "ABCDEFG"
string(7) "ABCDEFG"
bool(false)
```

# 備考

 * 同じ変数名のフィールドが複数あれば、ファイルの先頭から最初のものを返します。
 * 文字列は変換しません。SWF 6 以降は UTF-8、SWF 5 以前は作った環境のエンコーディング（日本語なら Shift_JIS）です。→ [[Basics]]
 * 変数名とキャラクター ID は、[[SWFEditor.getTagDetail]]（`variable_name`、`edit_id`）や [[SWFEditor.swfInfo]] で調べられます。
 * スタティックテキスト（DefineText / DefineText2）は対象外です。
 * コマンドラインのサンプル: `sample/swfgeteditstring.php`

# 関連

 * [[SWFEditor.replaceEditString]]
 * [[SWFEditor.getTagDetail]]
 * [[Basics]]
