 * class [[SWFEditor]] function swfInfo() 

# 説明

SWF の解析結果を標準出力(STDOUT)に出力します。

3 引数

 * (無し)

# 戻り値

 * (無し)

# 使用例

```php:
<?php
$swfdata = file_get_contents("test.swf");

$swf = new SWFEditor();
$swf->input($swfdata);

$swf->swfInfo();
```

# 実行結果

```
magic=CWS  version=6  file_length=2902016
 rect=(0, 0)-(800, 545) (f_size=15)
frame_rate=30.0  frame_count=1183
[0] tag=SetBackgroundColor(9)  length=3
[1] tag=JPEGTables(8)  length=574
    jpeg_data_size=574
＜略＞
```

# 参考

 * http://svn.sourceforge.jp/svnroot/swfed/trunk/sample/swfdump.php

# 備考

 * 表示フォーマットは変更される可能性があります。常に改善中です。
