 * class [[SWFEditor]] function convertBitmapDataToJpegTag(): bool

# 説明

SWF の中のすべてのロスレスのビットマップ（DefineBitsLossless、DefineBitsLossless2）を、「PNG のデータをそのまま持つ DefineBitsJPEG2 タグ」に変換します。

SWF 8 以降では、DefineBitsJPEG2 タグの中に、JPEG の代わりに PNG や GIF を入れられます。PNG の圧縮のほうが、ロスレスタグの圧縮（生のピクセルを zlib で圧縮）より小さくなることが多いので、ファイルサイズを減らせます。画質は変わりません。

# 引数

 * (無し)

# 戻り値

 * bool: 常に `true`（変換できなかったビットマップは、元のまま残します）

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('colorformat.swf'));
$count = function () use ($swf) {
    $c = array();
    foreach ($swf->getTagList() as $t) {
        if (strpos($t['tagName'] ?? '', 'DefineBits') === 0) {
            $c[$t['tagName']] = ($c[$t['tagName']] ?? 0) + 1;
        }
    }
    return json_encode($c);
};
echo $count(), "\n";
var_dump($swf->convertBitmapDataToJpegTag());
echo $count(), "\n";
```

# 実行結果

```
{"DefineBitsLossless2":2,"DefineBitsLossless":4,"DefineBitsJPEG2":1}
bool(true)
{"DefineBitsJPEG2":7}
```

# 備考

 * 変換後の SWF は、SWF 8（Flash Player 8）以降でないと表示できません。Flash Lite 1.x / 2.x 向けには使えません。ヘッダのバージョンは変えないので、必要なら [[SWFEditor.setHeaderInfo]] で上げてください。
 * libpng 付きでビルドした場合だけ変換されます。
 * 最上位のタグだけが対象です。
 * コマンドラインのサンプル: `sample/swfconvertbitmapdatatojpegtag.php`

# 関連

 * [[SWFEditor.replaceBitmapData]]
 * [[SWFEditor.purgeUselessContents]]
 * [[SWFEditor.setCompressLevel]]
