 * class [[SWFEditor]] function replaceEditString(string $name, string $text): bool

# 説明

テキストフィールド（DefineEditText タグ）の初期テキストを、`$text` に置き換えます。

`$name` の指定のしかたは [[SWFEditor.getEditString]] と同じです（変数名、またはキャラクター ID）。一致するフィールドが複数あれば、すべてを置き換えます。

# 引数

 * string $name: テキストフィールドの変数名、またはキャラクター ID
 * string $text: 新しい初期テキスト。空文字列なら、初期テキストを無くす

# 戻り値

 * bool: 成功すると `true`
 * `false`: 一致するフィールドが無い

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
var_dump($swf->replaceEditString('textvar', 'Hello, swfed!'));
var_dump($swf->getEditString('textvar'));

// SWF 5 以前で日本語を入れるなら、Shift_JIS に変換して渡す
$info = $swf->getHeaderInfo();
$encoding = ($info['version'] >= 6) ? 'UTF-8' : 'SJIS-win';
$swf->replaceEditString('textvar', mb_convert_encoding('こんにちは', $encoding, 'UTF-8'));
echo "version ", $info['version'], ": ", bin2hex($swf->getEditString('textvar')), "\n";
```

# 実行結果

```
bool(true)
string(13) "Hello, swfed!"
version 4: 82b182f182c982bf82cd
```

# 備考

 * 書き換えるのは、テキストフィールドの「初期テキスト」です。ActionScript がそのあとで変数に値を代入していれば、表示はそちらで上書きされます（その場合は [[SWFEditor.setActionVariables]] や [[SWFEditor.replaceActionStrings]] を使います）。
 * 表示できるのは、そのテキストフィールドのフォントに埋め込まれている文字（またはデバイスフォントで表示できる文字）だけです。swfed はフォントを変更しません。
 * 文字列は NUL で終わるので、NUL バイトを含む文字列は、そこで切れます。
 * コマンドラインのサンプル: `sample/swfreplaceeditstring.php`

# 関連

 * [[SWFEditor.getEditString]]
 * [[SWFEditor.setActionVariables]]
 * [[SWFEditor.replaceActionStrings]]
 * [[Basics]]
