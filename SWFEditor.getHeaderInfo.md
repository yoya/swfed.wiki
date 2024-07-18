 * class [SWFEditor] function getHeaderInfo()

# 説明

SWF のヘッダを取得します。

 * boolean compress (CWS の時に true, FWS の時は false)
 * int version
 * int x_min, y_min, x_max, y_max (0.35 から) 

# 引数

 * 無し

# 戻り値

 * mixed $header_info;

# 使用例

```php:
<?php
$swf = new SWFEditor();
$swf->input($swfdata);
foreach ($swf->getHeeaderInfo() as $key => $value) {
    echo "$key=$value\n";
}
```

# 備考

 * frame_rate も要望があれば対応します。

# 参考

 * http://svn.sourceforge.jp/svnroot/swfed/trunk/sample/swfgetheaderinfo.php

# 関連

 * [[SWFEditor.setHeaderInfo]]
