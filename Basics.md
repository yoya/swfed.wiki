# 基本的な考え方

swfed を使う前に知っておくと良いことを、まとめています。

## SWF はタグの並び

SWF ファイルは、ヘッダ（バージョン、ステージの大きさ、フレームレートなど）と、「タグ」の並びでできています。タグには、大きく分けて 2 種類あります。

 * **定義タグ**: 素材（キャラクター）を定義します。シェイプ、ビットマップ、テキスト、サウンド、スプライト（ムービークリップ）など。それぞれが、SWF の中で重ならない番号（キャラクター ID）を持ちます。
 * **制御タグ**: 素材を画面に置く（PlaceObject2）、消す（RemoveObject2）、フレームを区切る（ShowFrame）、スクリプトを実行する（DoAction）など。

たとえば、画像が表示されるまでには、「ビットマップ（定義）」←「それを塗りに使うシェイプ（定義）」←「そのシェイプを置く PlaceObject2（制御）」という参照の関係があります。

SWF の中身は、[[SWFEditor.swfInfo]] や `sample/swfdump.php` で見られます。

## タグインデックスとキャラクター ID

メソッドがタグを指定する方法は、2 つあります。混同しやすいので注意してください。

| | タグインデックス | キャラクター ID（CID） |
|---|---|---|
| 意味 | 最上位のタグの並びの中での位置（0 から） | 定義タグが持つ ID（1〜65535） |
| 調べ方 | [[SWFEditor.getTagList]] の配列の添字 | [[SWFEditor.getTagDetail]] の `image_id`、`shape_id`、`sprite_id`、`edit_id`、`sound_id` |
| 変わるとき | タグを削除・挿入すると、後ろがずれる | 変わらない |
| 使うメソッド | getTagDetail、getTagData、replaceTagData、removeTag、getActionData | それ以外の、ID を受け取るメソッドすべて |

 * どちらも、対象は最上位のタグです。スプライト（DefineSprite）の中のタグは、タグインデックスでは数えません。
 * 負の数や大きすぎる数は、`E_WARNING` を出して `false` を返します（タグインデックスは 0〜2147483647、キャラクター ID は 0〜65535）。

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
foreach ($swf->getTagList() as $index => $tag) {       // $index がタグインデックス
    if (isset($tag['detail'])) {
        $detail = $swf->getTagDetail($index);
        if (isset($detail['image_id'])) {              // これがキャラクター ID
            echo "tag index $index: bitmap id {$detail['image_id']}\n";
        }
    }
}
```

## 単位

 * 大きさと位置（[[SWFEditor.getHeaderInfo]]、[[SWFEditor.getBitmapSize]]、`$trans_x` / `$trans_y` 引数）は、ピクセルです。
 * SWF の中では、twip（1 ピクセル = 20 twip）で持っています。[[SWFEditor.swfInfo]] の表示には、twip のものと、ピクセルに直したものがあります。
 * 角度はラジアンです。

## 文字列と文字コード

**swfed は、文字コードを変換しません。** 渡す文字列も、返ってくる文字列も、SWF に入っているバイト列そのままです（テキストフィールドの文字列、ActionScript の文字列と変数、インスタンス名、変数名）。

SWF の仕様では、文字列のエンコーディングは SWF のバージョンで決まります。

| SWF バージョン | エンコーディング |
|---|---|
| 6 以降 | UTF-8 |
| 5 以前（Flash Lite 1.x は SWF 4） | 作った環境のもの。日本語なら Shift_JIS |

バージョンを調べて、自分で変換してください。

```php
<?php
$info = $swf->getHeaderInfo();
$encoding = ($info['version'] >= 6) ? 'UTF-8' : 'SJIS-win';

// 取り出すとき
echo mb_convert_encoding($swf->getEditString('title'), 'UTF-8', $encoding);
// 入れるとき
$swf->replaceEditString('title', mb_convert_encoding('新しいタイトル', $encoding, 'UTF-8'));
$swf->setActionVariables(array('name' => mb_convert_encoding('名前', $encoding, 'UTF-8')));
```

 * SWF の文字列は NUL（`"\0"`）で終わります。NUL バイトを含む文字列は渡さないでください。
 * 表示できる文字は、そのテキストフィールドのフォントによります（埋め込みフォントに無い文字は表示されません）。

## 編集のしくみ

[[SWFEditor.input]] は、SWF をタグに切り分けるだけで、タグの中身は解析しません。各タグは、次の 2 つの状態のどちらかです。

 * **読み込んだまま**: 元のバイト列を持っている。[[SWFEditor.output]] は、それをそのまま書き出す。
 * **編集済み**: 中身を解析したデータを持っていて、元のバイト列は捨ててある。output は、解析したデータからタグを組み立て直す。

編集するメソッドは、対象のタグだけを解析して書き換え、「編集済み」にします。そのため、

 * 触っていないタグは、swfed が中身を理解できないタグであっても、そのまま出力されます。
 * 編集したタグは、内容は同じでも、バイト列としては元と変わることがあります（数値を表すビット数の選び方、zlib の圧縮結果など）。
 * [[SWFEditor.rebuild]] は、解釈できるタグを全部「編集済み」にします。

## 失敗したとき

ほとんどのメソッドは、失敗すると `false` を返します。例外は投げません。理由は [[SWFEditor.getLastError]] で取れます。→ [[Errors]]

ビットマップの置換（replaceBitmapData など）が失敗したときは、対象のタグは元のまま残ります。

複数のタグを書き換えるメソッド（[[SWFEditor.replaceActionStrings]] など）が途中で失敗した場合は、一部だけが書き換わっていることがあります。確実にやり直すには、元の SWF を input し直してください。

## 1 つのリクエストの中での流れ

```php
<?php
// テンプレートの SWF を読む（APCu などにキャッシュしてもよい）
$template = file_get_contents('/path/to/template.swf');

$swf = new SWFEditor();
if (! $swf->input($template)) {
    error_log('swfed: ' . SWFEditor::getLastError());
    http_response_code(500);
    exit;
}
$swf->setShapeAdjustMode(SWFEditor::SHAPE_BITMAP_RECT_RESIZE);
$swf->replaceBitmapData(1, $user_image);
$swf->setActionVariables(array('user_name' => $user_name));

header('Content-Type: application/x-shockwave-flash');
echo $swf->output();
```

 * SWFEditor オブジェクトは、リクエストをまたいで保存できません（`serialize()` は例外になります）。テンプレートのバイト列を保存しておいて、毎回 input します。input は軽い処理です。
 * 同じテンプレートから何通りも作るときは、input 済みのオブジェクトを `clone` して使えます。

## 関連

 * [[Recipes]]（やりたいこと別の使い方）
 * [[SWFEditor]]（メソッド一覧）
 * [[Tags]]（タグごとの対応状況）
 * [[SWF]]（SWF フォーマットの資料）
