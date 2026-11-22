 * class [[SWFEditor]] function rebuild(): bool

# 説明

swfed が中身を解釈できるすべてのタグを解析し、読み込んだときのバイト列を捨てます。これで [[SWFEditor.output]] は、それらのタグを、解析したデータから組み立て直して書き出します。

次のような場合に使います。

 * [[SWFEditor.setCompressLevel]] を、既存のビットマップにも効かせたい
 * swfed が SWF を正しく解析・再構築できるかを確かめたい（テスト用）

# 引数

 * (無し)

# 戻り値

 * bool: 成功すると `true`
 * `false`: 解析できないタグがあった（そのタグで止まります。それより前のタグは解析済みになります）

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$before = $swf->output();
var_dump($swf->rebuild());
$after = $swf->output();
echo strlen($before), " => ", strlen($after), " bytes\n";

// 組み立て直した結果を、もう一度読める
$check = new SWFEditor();
var_dump($check->input($after));
```

# 実行結果

```
bool(true)
71470 => 72077 bytes
bool(true)
```

# 備考

 * 出力は、たいてい入力とバイト単位では一致しません（数値を表すビット数の選び方や、zlib の圧縮結果が違うため）。表示される内容は変わりません。
 * 壊れたタグを含むスプライトと、アルファを展開できない DefineBitsJPEG3 / 4 も、解析できないタグです（v2.3 から。v2.2 までは、壊れた部分やアルファを捨てて `true` を返していました）。
 * ふつうの編集では、呼ぶ必要はありません。編集するメソッドが、必要なタグだけを解析します。
 * swfed が解釈しないタグ（フォント、テキスト、ActionScript 3 の `DoABC` など）は、そのまま残ります。→ [[Tags]]

# 関連

 * [[SWFEditor.output]]
 * [[SWFEditor.setCompressLevel]]
 * [[Tags]]
