 * class [[SWFEditor]] function output(): string|false

# 説明

SWFEditor の中の SWF を、バイナリデータとして書き出します。

ファイルの形式はヘッダに従います（`FWS` / `CWS` / `ZWS`）。読み込んだときの形式のままですが、[[SWFEditor.setHeaderInfo]] で変えられます。圧縮には [[SWFEditor.setCompressLevel]] のレベルを使います。ヘッダのファイル長は、計算し直します。

編集していないタグは、読み込んだときのバイト列をそのまま書き出します。編集したタグだけを、解析済みのデータから組み立て直します。

# 引数

 * (無し)

# 戻り値

 * string: SWF のバイナリデータ
 * `false`: 何も読み込んでいない / 圧縮に失敗した / liblzma なしのビルドで `ZWS` を書こうとした

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$swf->replaceJpegData(1, file_get_contents('5.jpg'));
$data = $swf->output();
echo substr($data, 0, 3), " ", strlen($data), " bytes\n";
// Web で返すなら:
// header('Content-Type: application/x-shockwave-flash');
// echo $data;

$empty = new SWFEditor();
var_dump($empty->output());
```

# 実行結果

```
FWS 79423 bytes
bool(false)
```

# 備考

 * 何度でも呼べます。呼んでも SWFEditor の中身は変わりません。
 * 何も編集していなければ、出力は、たいてい入力とバイト単位で一致します。タグのヘッダの形式（short / long）も、読み込んだときのままです（v2.3 から。v2.2 までは、短いタグの long 形式のヘッダを short 形式に書き直していました）。ヘッダのファイル長は計算し直すので、ファイル長が正しくない SWF や、圧縮した SWF（圧縮のしかたが違う）は一致しません。
 * 書き出せないタグがあると、`false` を返します（v2.2 までは、そのタグを長さ 0 で書き出していました）。

# 関連

 * [[SWFEditor.input]]
 * [[SWFEditor.setHeaderInfo]]
 * [[SWFEditor.setCompressLevel]]
 * [[SWFEditor.rebuild]]
