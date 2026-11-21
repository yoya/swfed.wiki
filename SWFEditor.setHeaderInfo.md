 * class [[SWFEditor]] function setHeaderInfo(array $header_info): bool

# 説明

SWF のヘッダを書き換えます。[[SWFEditor.getHeaderInfo]] と同じキーのうち、配列にあるものだけを設定します。ほかのキーは無視します。

ファイルの形式は、`compress` と `lzma` の組み合わせで決まります。

| 指定 | 結果 |
|---|---|
| `compress => false` | `FWS`（`lzma => true` を一緒に指定しても） |
| `lzma => true` | `ZWS` |
| `compress => true`（`lzma` なし） | `CWS`。すでに `ZWS` なら `ZWS` のまま |
| `lzma => false` | `ZWS` は `CWS` になる。`CWS` と `FWS` はそのまま（`compress => true` も指定すれば `CWS`） |

そのため、getHeaderInfo の配列のキーを 1 つだけ変えて、そのまま渡せます。

# 引数

 * array $header_info: `compress`, `lzma`, `version`, `x_min`, `y_min`, `x_max`, `y_max` のうち、変えたいもの

# 戻り値

 * bool: 成功すると `true`
 * `false`（`E_WARNING` を出し、何も変更しません）: `version` が 0〜255 の範囲外 / 矩形の値が範囲外 / liblzma なしのビルドで `lzma => true`

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));   // FWS, version 4
echo strlen($swf->output()), " bytes (FWS)\n";

// zlib 圧縮にする。CWS は SWF 6 以降なので、バージョンも上げる
var_dump($swf->setHeaderInfo(array('compress' => true, 'version' => 6)));
$cws = $swf->output();
echo substr($cws, 0, 3), " ", strlen($cws), " bytes\n";

// ステージの大きさを変える（ピクセル）
$swf->setHeaderInfo(array('x_max' => 480, 'y_max' => 320));
$info = $swf->getHeaderInfo();
echo $info['x_max'], "x", $info['y_max'], "\n";
```

# 実行結果

```
71446 bytes (FWS)
bool(true)
CWS 70529 bytes
480x320
```

# 備考

 * `compress` を設定しても、バージョンは自動では変わりません。圧縮した SWF には、バージョン 6 以降（`CWS`）、13 以降（`ZWS`）が必要です。
 * バージョンを上げると、Flash Player の動作が変わることがあります（SWF 6 以降は文字列が UTF-8、SWF 7 以降は ActionScript の変数名の大文字小文字を区別、など）。
 * ステージの矩形を変えても、中のシェイプなどは拡大縮小されません。
 * コマンドラインのサンプル: `sample/swfsetheaderinfo.php`、`sample/swfcompress.php`

# 関連

 * [[SWFEditor.getHeaderInfo]]
 * [[SWFEditor.setCompressLevel]]
 * [[SWFEditor.output]]
