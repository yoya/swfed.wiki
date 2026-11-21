 * class [[SWFEditor]] function setCompressLevel(int $level): bool

# 説明

[[SWFEditor.output]] が使う圧縮のレベルを設定します。次の圧縮に使われます。

 * `CWS` の SWF 全体の zlib 圧縮
 * `ZWS` の SWF 全体の LZMA 圧縮（プリセット。`-1` は LZMA の既定）
 * swfed が組み立て直すビットマップタグの中の zlib データ（DefineBitsLossless / 2 の画像、DefineBitsJPEG3 / 4 のアルファ）

# 引数

 * int $level: `-1`（zlib の既定。初期値）、または `0`（無圧縮）〜 `9`（最高圧縮）

# 戻り値

 * bool: 成功すると `true`
 * `false`（`E_WARNING`）: 範囲外の値

# 使用例

```php
<?php
$data = file_get_contents('negimiku.swf');
foreach (array(1, -1, 9) as $level) {
    $swf = new SWFEditor();
    $swf->input($data);
    $swf->setCompressLevel($level);
    $swf->setHeaderInfo(array('compress' => true, 'version' => 6));
    echo "level $level: ", strlen($swf->output()), " bytes\n";
}
```

# 実行結果

```
level 1: 70579 bytes
level -1: 70529 bytes
level 9: 70525 bytes
```

# 備考

 * 設定は SWFEditor オブジェクトごとで、input の前に呼んでもかまいません。`clone` にも引き継がれます。
 * 編集していないビットマップタグの中身は、圧縮し直しません。全部を圧縮し直すには、先に [[SWFEditor.rebuild]] を呼びます。

# 関連

 * [[SWFEditor.setHeaderInfo]]
 * [[SWFEditor.output]]
 * [[SWFEditor.rebuild]]
