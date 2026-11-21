 * class [[SWFEditor]] function getHeaderInfo(): array

# 説明

SWF のヘッダの値を、連想配列で返します。

| キー | 型 | 意味 |
|---|---|---|
| `compress` | bool | 圧縮されていれば（`CWS` / `ZWS`）`true`、非圧縮（`FWS`）なら `false` |
| `lzma` | bool | LZMA 圧縮（`ZWS`）なら `true` |
| `version` | int | SWF バージョン |
| `x_min`, `y_min`, `x_max`, `y_max` | int\|float | ステージの矩形（ピクセル）。整数でないときは float |

# 引数

 * (無し)

# 戻り値

 * array: 上の表のキーを持つ連想配列

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
print_r($swf->getHeaderInfo());

$swf->input(file_get_contents('saitama_lzma.swf'));
$info = $swf->getHeaderInfo();
echo "version=", $info['version'], " lzma=", var_export($info['lzma'], true), "\n";
```

# 実行結果

```
Array
(
    [compress] => 
    [lzma] => 
    [version] => 4
    [x_min] => 0
    [y_min] => 0
    [x_max] => 240
    [y_max] => 240
)
version=4 lzma=true
```

# 備考

 * フレームレートとフレーム数は返しません（[[SWFEditor.swfInfo]] では表示されます）。
 * input の前は、すべて 0 / `false` です。
 * SWF の中の値は twip（1 ピクセル = 20 twip）です。
 * 文字列のエンコーディングを決めるのに `version` を使います。→ [[Basics]]

# 関連

 * [[SWFEditor.setHeaderInfo]]
 * [[Basics]]
