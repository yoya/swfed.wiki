 * class [[SWFEditor]] function disasmActionData(string $actiondata): bool

# 説明

ActionScript 1 / 2 のバイトコード（[[SWFEditor.getActionData]] の結果など）を逆アセンブルして、1 行に 1 アクションずつ表示します。

読み込んである SWF とは関係なく、渡したデータだけを表示します。

# 引数

 * string $actiondata: アクションのバイトコード

# 戻り値

 * bool: 常に `true`

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
$swf->setActionVariables(array('name' => 'swfed'));
$swf->disasmActionData($swf->getActionData(1));
```

# 実行結果

```
    Push Data(String)name
    Push Data(String)swfed
    Set Variable
    Push Data(String)textvar
    Push Data(String)inputvar
    Get Variable
    Set Variable
    End
```

# 備考

 * 表示は PHP の出力を通るので、`ob_start()` で受け取れます。
 * 表示の書式は、バージョンによって変わることがあります。

# 関連

 * [[SWFEditor.getActionData]]
 * [[SWFEditor.swfInfo]]
