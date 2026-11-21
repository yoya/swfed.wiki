# やりたいこと別の使い方

よくある使い方を、目的別にまとめます。使っているファイルは、リポジトリの `src/tests/` にあります。`<?php` で始まる例は、v2.2 で実際に動かして確かめています。

先に [[Basics]] を読んでおくと、分かりやすいです。

## SWF の中身を調べる

何を入れ替えるにも、まず ID や名前を調べます。

```shell
php sample/swfdump.php src/tests/negimiku.swf
```

プログラムから調べるなら、[[SWFEditor.getTagList]] と [[SWFEditor.getTagDetail]] を使います。

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
foreach ($swf->getTagList() as $index => $tag) {
    if (! isset($tag['detail'])) {
        continue;
    }
    $d = $swf->getTagDetail($index);
    if (isset($d['image_id'])) {
        $size = $swf->getBitmapSize($d['image_id']);
        echo "画像 {$d['image_id']}: {$size['width']}x{$size['height']} ({$tag['tagName']})\n";
    } elseif (isset($d['name'])) {
        echo "インスタンス名 {$d['name']}: キャラクター {$d['character_id']} を配置\n";
    } elseif (isset($d['variable_name'])) {
        echo "テキスト {$d['edit_id']}: 変数 {$d['variable_name']}\n";
    }
}
```

```
画像 1: 320x240 (DefineBitsJPEG)
画像 3: 219x238 (DefineBitsJPEG3)
画像 5: 219x233 (DefineBitsJPEG3)
インスタンス名 miku: キャラクター 7 を配置
```

ブラウザで調べたい場合は、`www/` のデモが使えます。→ [[Demo]]

## 画像を差し替える

[[SWFEditor.replaceBitmapData]] に、キャラクター ID と、画像ファイルの中身を渡します。JPEG・PNG・GIF を自動で判別します。

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
// 新しい画像の大きさに、シェイプ（画像の枠）を合わせる
$swf->setShapeAdjustMode(SWFEditor::SHAPE_BITMAP_RECT_RESIZE);
if (! $swf->replaceBitmapData(1, file_get_contents('5.jpg'))) {
    exit("replaceBitmapData failed: " . SWFEditor::getLastError() . "\n");
}
file_put_contents('/tmp/out.swf', $swf->output());
```

画像の大きさが元と違うときの動作は、[[SWFEditor.setShapeAdjustMode]] で選びます。

| やりたいこと | モード |
|---|---|
| 元と同じ大きさの画像しか使わない | 指定不要 |
| 枠（シェイプ）の大きさはそのままで、新しい画像をそこに収める | `SHAPE_BITMAP_MATRIX_RESCALE` |
| 枠を、新しい画像の大きさにする | `SHAPE_BITMAP_RECT_RESIZE` |

透明度つきの画像にするには、

 * PNG（アルファつき）を渡す。または
 * JPEG と、アルファのデータ（1 ピクセル 1 バイト）を渡す（[[SWFEditor.replaceJpegData]]）。写真のような画像は、こちらのほうが小さくなります。

ID が分からない・変わるかもしれない場合は、画像の大きさで指定することもできます。

```php
$swf->replaceBitmapData(array('width' => 320, 'height' => 240), $image);
```

## 画像を取り出す

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('colorformat.swf'));
foreach ($swf->getTagList() as $index => $tag) {
    if (! in_array($tag['code'], array(6, 21, 35, 90, 20, 36))) {
        continue;
    }
    $id = $swf->getTagDetail($index)['image_id'];
    if (in_array($tag['code'], array(20, 36))) {     // DefineBitsLossless / 2
        file_put_contents("/tmp/$id.png", $swf->getPNGData($id));
    } else {                                          // DefineBitsJPEG〜4
        file_put_contents("/tmp/$id.jpg", $swf->getJpegData($id));
    }
}
```

JPEG3 / 4 の透明度は、[[SWFEditor.getJpegAlpha]] で別に取り出します。

## テキストを差し替える

ダイナミックテキスト（テキストフィールド）の初期テキストは、変数名で指定して差し替えます。

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
$info = $swf->getHeaderInfo();
$encoding = ($info['version'] >= 6) ? 'UTF-8' : 'SJIS-win';   // SWF 5 以前は Shift_JIS
$swf->replaceEditString('textvar', mb_convert_encoding('こんにちは', $encoding, 'UTF-8'));
```

 * ActionScript が変数に値を代入している場合は、表示がそちらで上書きされます。その場合は、次の「変数を渡す」方法を使います。
 * フォントに無い文字は表示されません。

## PHP から Flash に変数を渡す

方法は 2 つあります。

**(1) [[SWFEditor.setActionVariables]]**: 変数への代入を、SWF の先頭に埋め込みます。SWF の側に準備は要りません。

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
$swf->setActionVariables(array(
    'user_name' => 'yoya',
    'score'     => 100,
));
```

**(2) [[SWFEditor.replaceActionStrings]]**: ActionScript の中の文字列を置き換えます。SWF を作るときに、目印の文字列を書いておきます。ボタンやムービークリップのイベントの中、スプライトの中のスクリプトにも使えます。

```php
// Flash 側のスクリプト:  url = "__URL__";  getURL(url);
$swf->replaceActionStrings(array(
    '__URL__' => 'http://example.com/next?user=123',
));
```

どちらも、文字コードは変換しません（SWF 5 以前は Shift_JIS に変換して渡します）。値に NUL バイトを含めないでください。

## アニメーション（ムービークリップ）を差し替える

テンプレートの SWF に、インスタンス名を付けたムービークリップを置いておき、その中身を別の SWF で置き換えます。

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
// インスタンス名 "miku" のムービークリップを、saitama.swf の内容にする。
// 第 3 引数 true: 元の中身が使っていた、不要になった画像やシェイプを削除する
if (! $swf->replaceMovieClip('miku', file_get_contents('saitama.swf'), true)) {
    exit("replaceMovieClip failed: " . SWFEditor::getLastError() . "\n");
}
```

入れ子のムービークリップは、`'parent/child'` のように指定します。

## ファイルサイズを減らす

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
echo strlen($swf->output()), " bytes\n";

$swf->purgeUselessContents();                      // 使われていない画像・シェイプを削除
$swf->setCompressLevel(9);                         // 圧縮レベルを最大に
$swf->setHeaderInfo(array('compress' => true, 'version' => 6));  // zlib 圧縮（SWF 6 以降）
echo strlen($swf->output()), " bytes\n";
```

```
71446 bytes
70525 bytes
```

 * 圧縮（CWS）は、SWF 6 以降の Flash Player でないと再生できません。Flash Lite 1.x（SWF 4）では使えません。
 * SWF 8 以降が対象なら、[[SWFEditor.convertBitmapDataToJpegTag]] で、ロスレスの画像を PNG のまま持たせると、小さくなることがあります。
 * 画像は、入れる前に、必要な大きさ・品質に縮小しておくのが、いちばん効きます。

## 圧縮・非圧縮を変換する

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$swf->setHeaderInfo(array('compress' => false));               // FWS（非圧縮）
$swf->setHeaderInfo(array('compress' => true, 'version' => 6)); // CWS（zlib。SWF 6 以降）
$swf->setHeaderInfo(array('lzma' => true, 'version' => 13));    // ZWS（LZMA。SWF 13 以降。liblzma が必要）
```

コマンドラインなら、`sample/swfcompress.php`（`-u` で展開）が使えます。

## シェイプを差し替える

別の SWF から取り出したシェイプを入れます。

```php
<?php
$from = new SWFEditor();
$from->input(file_get_contents('saitama.swf'));
$shape = $from->getShapeData(2);

$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$swf->replaceShapeData(2, $shape);
```

シェイプがビットマップで塗られている場合は、同じ ID のビットマップが、入れ先にも必要です。

## タグを直接いじる

用意されたメソッドで足りない場合は、タグのバイト列を取り出して、自分で加工して戻せます。

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
// 背景色（SetBackgroundColor、タグ 9）を変える
foreach ($swf->getTagList() as $index => $tag) {
    if ($tag['code'] == 9) {
        $swf->replaceTagData($index, pack('v', (9 << 6) | 3) . "\x00\x33\x66");
    }
}
```

タグの中身の形式は、SWF の仕様書を見てください。→ [[SWF]]

## 同じテンプレートから、たくさん作る

```php
<?php
$template = new SWFEditor();
$template->input(file_get_contents('textvar.swf'));
foreach (array('alice', 'bob') as $name) {
    $swf = clone $template;                        // 独立したコピー
    $swf->setActionVariables(array('user_name' => $name));
    file_put_contents("/tmp/$name.swf", $swf->output());
}
```

## コマンドラインのサンプル

`sample/` に、メソッドごとの小さなスクリプトがあります。多くは、結果の SWF を標準出力に書きます。

```shell
php sample/swfreplacebitmapdata.php input.swf 1 new.png > output.swf
```

| スクリプト | 内容 |
|---|---|
| `swfdump.php` | ヘッダとすべてのタグを表示 |
| `swfgetheaderinfo.php`、`swfsetheaderinfo.php` | ヘッダを読む / 変更する |
| `swfcompress.php` | 圧縮する（`-u` で展開） |
| `swfreplacebitmapdata.php`、`swfreplacebitmapdata2.php` | 画像を差し替える（2 はオプションつき） |
| `swfreplacejpegdata.php`、`swfreplacepngdata.php`、`swfreplacegifdata.php` | 形式ごとの差し替え |
| `swfgetjpegdata.php`、`swfgetjpegalphadata.php`、`swfgetpngdata.php`、`swfgetbitmapsize.php` | 画像を取り出す / 大きさを調べる |
| `swfconvertbitmapdatatojpegtag.php` | ロスレス画像を PNG 入りの JPEG タグにする |
| `swfgeteditstring.php`、`swfreplaceeditstring.php` | テキストを読む / 差し替える |
| `swfsetactionvariables.php`、`swfreplaceactionstrings.php` | 変数を渡す / 文字列を置き換える |
| `swfreplacemovieclip.php` | ムービークリップを差し替える |
| `swfgetshapedata.php`、`swfreplaceshapedata.php`、`swfapplyshapematrix.php`、`swfapplyshaperect.php`、`swfgetshapeidlistbybitmapref.php` | シェイプ |
| `swfgetsounddata.php`、`swfreplacemlddata.php` | サウンド |
| `swfremovetag.php`、`swfprinttagdata.php`、`swfpurgeuselesscontents.php`、`swfrebuild.php` | タグの操作 |

## 関連

 * [[SWFEditor]]（メソッド一覧）
 * [[Basics]]
 * [[Errors]]
 * [[FAQ]]
