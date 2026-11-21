# エラーの扱い

swfed のメソッドが、失敗をどう知らせるかをまとめます。

## まとめ

| 起きたこと | 知らせ方 |
|---|---|
| SWF や画像の内容による失敗（壊れている、対象が無い、変換できない） | 戻り値が `false`。理由は [[SWFEditor.getLastError]] |
| 引数の値が範囲外（負のタグインデックス、65535 を超える ID、範囲外の圧縮レベルなど） | `E_WARNING` を出して、戻り値が `false` |
| 引数の型や個数が違う | PHP 8: `TypeError` / `ArgumentCountError` を投げる。PHP 7: 警告を出して `false` または `null` を返す |
| `new` したオブジェクトで `__construct()` をもう一度呼ぶ | `Error` を投げる |
| `serialize()` する | `Exception` を投げる |
| `clone` に失敗する（中の SWF を書き出せない） | `Error` を投げる |

SWF の内容による失敗では、例外を投げません。**戻り値を必ず確かめてください。**

```php
<?php
$swf = new SWFEditor();
if ($swf->input($data) === false) {
    error_log('swfed: input failed: ' . SWFEditor::getLastError());
    exit(1);
}
if ($swf->replaceBitmapData(1, $image) === false) {
    error_log('swfed: replaceBitmapData failed: ' . SWFEditor::getLastError());
}
```

## エラーメッセージ

ライブラリ（C で書かれた部分）は、問題を見つけると、`swf_object_input: unknown magic Thi` のようなメッセージを出します。先頭は、それを出した関数の名前です。

このメッセージは、2 か所に届きます。

 1. [[SWFEditor.getLastError]]: 直前のメソッド呼び出しのメッセージを、いつでも取れます。
 1. `swfed.error_output` で決まる出力先。既定は、プロセスの標準エラー出力（stderr）です。

| `swfed.error_output` | メッセージの行き先 |
|---|---|
| `stderr`（既定） | プロセスの stderr。CLI なら端末、Apache（mod_php）なら error_log、php-fpm なら設定による |
| `warning` | PHP の `E_WARNING`。メッセージ 1 つにつき 1 回。`set_error_handler()` や `error_log` の設定に従う |
| `none`（`off` も同じ） | どこにも出さない。getLastError だけ |

同じ失敗を、3 つの設定で見た例です。

```php
<?php
$swf = new SWFEditor();
foreach (array('stderr', 'warning', 'none') as $mode) {
    ini_set('swfed.error_output', $mode);
    echo "--- $mode\n";
    var_dump($swf->input('This is not a SWF.'));
    echo "getLastError: ", var_export(SWFEditor::getLastError(), true), "\n";
}
```

標準出力:

```
--- stderr
bool(false)
getLastError: 'swf_object_input: unknown magic Thi'
--- warning

Warning: SWFEditor::input(): swf_object_input: unknown magic Thi in example.php on line 6
bool(false)
getLastError: 'swf_object_input: unknown magic Thi'
--- none
bool(false)
getLastError: 'swf_object_input: unknown magic Thi'
```

標準エラー出力（`stderr` のときの 1 行だけ）:

```
swf_object_input: unknown magic Thi
```

注意点:

 * 既定の `stderr` への出力は、PHP の警告ではありません。`error_reporting()`、`@`、エラーハンドラからは見えません。
 * メッセージなしで `false` を返すメソッドもあります（たとえば、対象が見つからないだけの場合）。getLastError が `null` でも、成功とは限りません。
 * 成功（`true`）でも、メッセージが出ることがあります（処理は続けられるが、気になる点があった場合）。
 * メッセージの文面は、バージョンによって変わります。文面で処理を分けないでください。
 * Web アプリケーションでは、`swfed.error_output=none` にして、失敗したときだけ getLastError をログに書く、という使い方がおすすめです。

## getLastError が返すもの

 * 直前の SWFEditor のメソッド呼び出し 1 回分のメッセージです。複数あれば、改行で区切られています。
 * どのメソッドも、開始時にメッセージを消します。成功したメソッドのあとは `null` です。
 * どの SWFEditor オブジェクトのメソッドでも、同じ場所に入ります（static メソッドです）。

## 引数の範囲の警告

```
Warning: SWFEditor::getTagData(): tag_seqno(-1) must be between 0 and 2147483647 in ...
Warning: SWFEditor::getJpegData(): image_id(70000) must be between 0 and 65535 in ...
```

 * これらは PHP の警告なので、`swfed.error_output` の設定には関係なく出ます。getLastError には入りません。
 * 画像の形式が分からない場合の `Unknown Bitmap Format`、条件に合うビットマップが無い場合（どちらも [[SWFEditor.replaceBitmapData]]）、展開後のサイズが上限を超えた場合（[[SWFEditor.input]]、[[SWFEditor.replaceMovieClip]]）も、PHP の警告です。

## 表示するメソッドの出力

[[SWFEditor.swfInfo]]、[[SWFEditor.printTagData]]、[[SWFEditor.disasmActionData]] は、PHP の出力（`echo` と同じ）に表示します。`ob_start()` で文字列として受け取れます。

```php
<?php
ob_start();
$swf->swfInfo();
$info = ob_get_clean();
```

表示の内容と、`stderr` / `warning` 向けのメッセージは、メソッドがライブラリの処理を終えたあとで、まとめて書き出されます。そのため、出力バッファのコールバックやエラーハンドラの中から、同じ SWFEditor のメソッドを呼んでも安全です。

## 失敗したあとの状態

| メソッド | 失敗したとき |
|---|---|
| input | それまでに読み込んでいた内容が残る |
| replaceBitmapData、replaceJpegData、replacePNGData、replaceGIFData | 対象のタグは元のまま |
| replaceMovieClip | SWF は元のまま |
| setHeaderInfo | 何も変更しない |
| replaceActionStrings | 一部のタグだけが書き換わっていることがある |
| rebuild | 失敗したタグより前のタグは、解析済みになっている（内容は変わらない） |

## 関連

 * [[SWFEditor.getLastError]]
 * [[Configuration]]
 * [[FAQ]]
