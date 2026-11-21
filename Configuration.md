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

圧縮された SWF（`CWS` / `ZWS`）を読み込むときの、展開後のサイズの上限（バイト）です。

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
var_dump($swf->input($compressed_swf));   // 展開後が 71446 バイトの CWS
```

```
Warning: SWFEditor::input(): SWF file_length(71446) exceeds the limit(32768) of swfed.max_uncompressed_size in ...
bool(false)
```

 * 非圧縮の SWF（`FWS`）は、対象外です（入力そのものの大きさで決まるため）。
 * この上限がかかるのは、SWF 全体の展開だけです。

## 信頼できない入力を扱うとき

利用者がアップロードした SWF や画像を swfed に渡す場合は、次の点に注意してください。v2.2 では、上の設定だけでは防げないものがあります（issue #144〜#147）。

 * **メモリ**: タグの中の画像（DefineBitsLossless、DefineBitsJPEG3 のアルファ）の展開と、PNG / GIF の変換には、上限がありません。小さなファイルが、数 GB のメモリを使うことがあります（#146）。アップロードのサイズを制限するだけでは防げないので、プロセスのメモリを OS の側で制限する（`ulimit -v`、コンテナのメモリ上限、php-fpm の `rlimit` など）ことをおすすめします。
 * **時間**: セグメントの多い JPEG で、処理時間が長くなることがあります（#147）。`max_execution_time` は、拡張モジュールの中の処理を止められません。
 * **ActionScript に渡す値**: [[SWFEditor.setActionVariables]] と [[SWFEditor.replaceActionStrings]] の値からは、NUL バイトを取り除いてください（#145）。

    ```php
    $value = str_replace("\0", '', $user_input);
    ```

 * **出力する場所**: 利用者の SWF を、自分のサイトと同じドメインから配信すると、その SWF の中のスクリプトが、サイトの権限で動くことがあります。別のドメインから配信するのが安全です。

## 関連

 * [[Errors]]
 * [[Install]]
 * [[FAQ]]
