 * class [[SWFEditor]] function input(string $swddata) 

# 説明

SWF バイナリデータを SWFEditor クラスの中に取り込みます。

# 引数

 * string $swfdata (SWFバイナリデータ)

# 戻り値

 * boolean $result (true:成功, false:失敗)

# 使用例

```php:
<?php
$swfdata = file_get_contents("test.swf");

$swf = new SWFEditor();
$swf->input($swfdata);

// (やりたい事) //
```

# 関連 

 * [[SWFEditor.output]]
