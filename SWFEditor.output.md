 * class [[SWFEditor]] function output() 

# 説明

SWF バイナリデータを
SWFEditor クラス中のデータから構築した SWF データを取得します。

# 引数

 * (無し)

# 戻り値

 * string $swfdata (SWFバイナリデータ、エラー時は FALSE が返ります)

# 使用例

```php:
<?php
$swfdata = file_get_contents("test.swf");

$swf = new SWFEditor();
$swf->input($swfdata);
// (やりたい事) //
header('Content-type: application/x-shockwave-flash');
echo $swf->output();
```

# 関連

 * [[SWFEditor.input]]
