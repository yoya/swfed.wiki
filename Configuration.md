# 設定（php.ini）

swfed には、2 つの ini 設定があります。どちらも、php.ini のほか、`ini_set()`、`.htaccess`、`.user.ini` などで設定できます（`PHP_INI_ALL`）。

| 設定 | 既定値 | 内容 |
|---|---|---|
| `swfed.error_output` | `stderr` | ライブラリのエラーメッセージの出力先 |
| `swfed.max_uncompressed_size` | `0` | 圧縮された SWF の、展開後のサイズの上限 |

今の値は、`php --ri swfed` や `ini_get()` で見られます。

## swfed.error_output

ライブラリ（C の部分）が出すエラーメッセージを、どこに出すかを決めます。

| 値 | 行き先 |
|---|---|
| `stderr`（既定） | プロセスの標準エラー出力 |
| `warning` | PHP の `E_WARNING`（メッセージ 1 つにつき 1 回） |
| `none` | どこにも出さない（[[SWFEditor.getLastError]] でだけ取れる）。`off` も同じ |

 * 大文字小文字は区別しません（`Off`、`Warning`）。
 * php.ini に `swfed.error_output = Off` や `None` と書くと、PHP が空文字列に変換しますが、これも `none` として扱います。
 * 知らない値は、`E_WARNING` になります。`ini_set()` は `false` を返して、前の値のままにします。php.ini に書いた場合は、`stderr` になります。
 * どの設定でも、[[SWFEditor.getLastError]] でメッセージを取れます。

```ini
; php.ini の例: メッセージは PHP のエラーログに出す
swfed.error_output = warning
```

詳しい動作と例は [[Errors]] を見てください。

## swfed.max_uncompressed_size

圧縮された SWF（`CWS` / `ZWS`）や、タグの中の画像・渡された画像を展開するときの、展開後のサイズの上限（バイト）です。

swfed は、メモリを C の `malloc()` で確保します。PHP の `memory_limit` では制限されません。圧縮された SWF は、ヘッダに「展開後のサイズ」を持っていて、小さなファイルでも、大きなサイズを名乗れます。この設定は、それを読み込む前に止めるためのものです。

| 値 | 上限 |
|---|---|
| `0`（既定） | `memory_limit` の値。`memory_limit` が無制限（`-1`）なら、無制限 |
| 正の数（`64M` のような書き方も可） | その値 |
| `-1` | 無制限 |

ヘッダのファイル長が上限を超えていると、[[SWFEditor.input]] と [[SWFEditor.replaceMovieClip]] は、`E_WARNING` を出して `false` を返します。

```php
<?php
ini_set('swfed.max_uncompressed_size', '32K');
$swf = new SWFEditor();
var_dump($swf->input($compressed_swf));   // 展開後が 71470 バイトの CWS
```

```
Warning: SWFEditor::input(): SWF file_length(71470) exceeds the limit(32768) of swfed.max_uncompressed_size in ...
bool(false)
```

 * 非圧縮の SWF（`FWS`）は、対象外です（入力そのものの大きさで決まるため）。
 * v2.3 から、次の展開にも上限がかかります。v2.2 までは、SWF 全体の展開だけでした。
   * DefineBitsLossless / 2 の画像データと、DefineBitsJPEG3 / 4 のアルファの展開。超えると、そのタグの解析が失敗します
   * [[SWFEditor.replacePNGData]] / [[SWFEditor.replaceGIFData]] / [[SWFEditor.replaceBitmapData]] に渡した PNG / GIF のデコード後の大きさ（GIF は、論理画面と全フレームの合計）。超えると `false` を返します
 * 既定では、展開後の大きさが `memory_limit` を超える画像を扱えません。v2.2 までと同じく無制限にするには、`-1` にします。

## 信頼できない入力を扱うとき

利用者がアップロードした SWF や画像を swfed に渡す場合は、次の点に注意してください。v2.2 以前を使っている場合は、v2.3 に上げてください（展開のメモリの上限、JPEG の処理時間、NUL を含む値などを直しています。issue #144〜#147、#156、#157、#181）。

 * **メモリ**: `swfed.max_uncompressed_size` を、扱う画像に見合った大きさにしてください。この設定がかからない処理もあるので、プロセスのメモリを OS の側でも制限する（`ulimit -v`、コンテナのメモリ上限、php-fpm の `rlimit` など）ことをおすすめします。
 * **時間**: `max_execution_time` は、拡張モジュールの中の処理を止められません。
 * **ActionScript に渡す値**: [[SWFEditor.setActionVariables]] と [[SWFEditor.replaceActionStrings]] の値は、最初の NUL バイトで切れます。

 * **出力する場所**: 利用者の SWF を、自分のサイトと同じドメインから配信すると、その SWF の中のスクリプトが、サイトの権限で動くことがあります。別のドメインから配信するのが安全です。

## 関連

 * [[Errors]]
 * [[Install]]
 * [[FAQ]]
