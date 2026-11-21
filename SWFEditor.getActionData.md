 * class [[SWFEditor]] function getActionData(int $index): string|false

# 説明

タグインデックスで指定した DoAction / DoInitAction タグから、ActionScript 1 / 2 のバイトコード（アクションの並び）を取り出します。DoInitAction の場合、先頭のスプライト ID は含みません。

取り出したバイトコードは、[[SWFEditor.disasmActionData]] で読める形に表示できます。

# 引数

 * int $index: タグインデックス（0 から）

# 戻り値

 * string: アクションのバイトコード
 * `false`: `$index` が範囲外 / アクションのタグでない / バイトコードが壊れている

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
$action = $swf->getActionData(1);               // DoAction
echo strlen($action), " bytes: ", bin2hex(substr($action, 0, 12)), "...\n";
$swf->disasmActionData($action);
var_dump($swf->getActionData(0));               // SetBackgroundColor
```

# 実行結果

```
28 bytes: 960900007465787476617200...
    Push Data(String)textvar
    Push Data(String)inputvar
    Get Variable
    Set Variable
    End
bool(false)
```

# 備考

 * スプライトの中・ボタン・クリップイベント（onClipEvent）のアクションは、このメソッドでは取り出せません。[[SWFEditor.swfInfo]] では表示されます。
 * ActionScript 3（DoABC タグ）は対象外です。

# 関連

 * [[SWFEditor.disasmActionData]]
 * [[SWFEditor.setActionVariables]]
 * [[SWFEditor.replaceActionStrings]]
