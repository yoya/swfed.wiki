 * class [[SWFEditor]] function setActionVariables(array $vars): bool

# 説明

ActionScript の変数に値を設定するアクションを、SWF の先頭のフレームに埋め込みます。PHP から Flash へ値を渡す、いちばん簡単な方法です。

配列の `キー => 値` 1 組ごとに、`キー = "値";` に当たるアクション（Push、Push、SetVariable）を作り、配列の順に並べます。それを、最初のフレームの最初の DoAction タグの先頭に入れます。最初のフレームに DoAction タグが無ければ、新しい DoAction タグを作ります。

# 引数

 * array $vars: `変数名 => 値` の連想配列。キーも値も、文字列に変換されます

# 戻り値

 * bool: 成功すると `true`
 * `false`: 何も読み込んでいない / キーか値が 65533 バイトを超える

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
var_dump($swf->setActionVariables(array('user_name' => 'yoya', 'score' => 100)));
$swf->disasmActionData($swf->getActionData(1));
```

# 実行結果

```
bool(true)
    Push Data(String)user_name
    Push Data(String)yoya
    Set Variable
    Push Data(String)score
    Push Data(String)100
    Set Variable
    Push Data(String)textvar
    Push Data(String)inputvar
    Get Variable
    Set Variable
    End
```

# 備考

 * 値はすべて文字列として設定されます。
 * 埋め込んだアクションは、最初のフレームの、元からあるアクションより前に実行されます。元のアクションが同じ変数に代入していれば、そちらが後になります。
 * テキストフィールドの変数名と同じ名前の変数に設定すれば、そのテキストフィールドに値が表示されます。
 * 文字列は変換しません。SWF 5 以前で日本語を渡すなら、Shift_JIS に変換してください。→ [[Basics]]
 * **キーと値に、NUL バイト（`"\0"`）を含めないでください。** v2.2 では、NUL より後ろのバイトが、アクションの続きとして書き込まれます（issue #145）。利用者の入力を渡す場合は、先に NUL を取り除いてください。
 * タグが 1 つ増えることがあるので、呼んだあとはタグインデックスがずれます。
 * コマンドラインのサンプル: `sample/swfsetactionvariables.php`

# 関連

 * [[SWFEditor.replaceActionStrings]]
 * [[SWFEditor.disasmActionData]]
 * [[SWFEditor.replaceEditString]]
