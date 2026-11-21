# 紹介

swfed は、Flash の SWF ファイルを書き換える PHP extension です。
`SWFEditor` というクラスを 1 つ提供します。SWF を文字列から読み込み、タグ単位で調べたり、画像やテキストを入れ替えたりして、文字列として書き出せます。

![image](https://github.com/user-attachments/assets/87227756-6dec-4dee-ab52-e2fa9422f319)

主に Flash Lite（ケータイ向け Flash）のコンテンツを、サーバー側で動的に生成するために作られました。あらかじめ作っておいた SWF をテンプレートにして、利用者ごとに画像・文字・変数を差し替える、という使い方です。

この wiki は、v2.2（2026 年 11 月）の実装に合わせて書いています。

# 機能

 * 画像の入れ替え・取り出し
   * ビットマップを JPEG / PNG / GIF の画像で差し替える（透明度つきも可）
   * ビットマップを JPEG / PNG として取り出す
   * 画像の大きさが変わるときに、それを貼っているシェイプを自動で合わせる
 * テキストフィールド（ダイナミックテキスト）の初期テキストの入れ替え
 * ActionScript 1 / 2
   * 変数への代入を埋め込む（PHP から Flash へ値を渡す）
   * バイトコードの中の文字列を置き換える（ボタン・クリップイベントの中も）
   * バイトコードの逆アセンブル表示
 * ムービークリップの中身を、別の SWF で置き換える
 * シェイプの取り出し・入れ替え・拡大縮小
 * サウンドの取り出し、デバイスサウンド（MLD、SMAF など）への入れ替え
 * SWF のヘッダの読み書き、FWS / CWS（zlib）/ ZWS（LZMA）の相互変換
 * 使われていないシェイプやビットマップの削除（サイズ削減）
 * タグ単位の取り出し・入れ替え・削除
 * SWF 全体の解析結果のダンプ

swfed が中身を解釈しないタグ（フォント、スタティックテキスト、ActionScript 3 の DoABC など）は、そのまま出力にコピーされます。対応状況は [[Tags]] にまとめています。

# かんたんな例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('input.swf'));
// キャラクター ID が 1 のビットマップを差し替える（JPEG / PNG / GIF を自動判別）
$swf->replaceBitmapData(1, file_get_contents('new.jpg'));
header('Content-Type: application/x-shockwave-flash');
echo $swf->output();
```

ID は、`php sample/swfdump.php input.swf` や、[[SWFEditor.getTagList]] / [[SWFEditor.getTagDetail]] で調べられます。

# ドキュメント

| ページ | 内容 |
|---|---|
| [[Install]] | 動作環境、ビルド、インストール |
| [[Basics]] | 基本的な考え方（タグと ID、単位、文字コード、編集のしくみ） |
| [[Recipes]] | やりたいこと別の使い方 |
| [[SWFEditor]] | class SWFEditor のメソッド一覧（各メソッドのページへ） |
| [[Errors]] | 戻り値、エラーメッセージ、警告、例外 |
| [[Configuration]] | php.ini の設定（`swfed.error_output`、`swfed.max_uncompressed_size`） |
| [[Tags]] | SWF のタグごとの対応状況 |
| [[Demo]] | `www/` のデモ（ブラウザで SWF を解析・画像を差し替え） |
| [[Internals]] | ソースコードの構成と、内部のしくみ |
| [[FAQ]] | よくある質問 |
| [[ChangeLog]] | リリース履歴、TODO |
| [[Policy]] | 設計ポリシー |
| [[SWF]] | SWF フォーマットの資料 |

# 動作環境

 * PHP 7.2 以降（PHP 8.5 まで確認）。PHP 5 には対応していません（v1.x までを使ってください）
 * Linux、macOS、*BSD などの Unix 系 OS、または Windows
 * zlib（必須）、libpng・giflib・liblzma（任意。無いと PNG / GIF / LZMA 圧縮 SWF の機能が使えない）

JPEG の処理には libjpeg を使っていません（JPEG のセグメントを、自前で並べ替えているだけです）。

詳しくは [[Install]] を見てください。

# ダウンロード

 * https://github.com/yoya/swfed （ソースコード）
 * https://github.com/yoya/swfed/releases （リリース）

# デモ

 * `www/` 以下に、SWF を解析して画像を差し替えるデモがあります。→ [[Demo]]
 * 過去の記事（作者の日記）
   * http://diary.awm.jp/~yoya/?20080331#200803311 画像入れ替え
   * http://diary.awm.jp/~yoya/?20080514#200805141 画像入れ替え (透明度付き)
   * http://diary.awm.jp/~yoya/?20101027#201010270 画像入れ替え (枠合わせ)
   * http://diary.awm.jp/~yoya/?20101130#201011300 アクションのバイトコード
   * http://diary.awm.jp/~yoya/?20110203#201102030 シェイプ入れ替え
   * http://diary.awm.jp/~yoya/?20110319#201103190 ムービークリップ入れ替え
   * http://diary.awm.jp/~yoya/?20110623#201106231 ビットマップ入れ替え

# 既知の問題

v2.2 の再レビューで見つかった問題を、issue に登録しています（#144〜#160）。信頼できない SWF や画像を扱う場合は、特に次の点に注意してください。

 * 小さい入力で、大きなメモリや長い時間を使わせることができます（#146、#147）。→ [[Configuration]]
 * `setActionVariables()` / `replaceActionStrings()` の値に NUL バイトを含めないでください（#145）。
 * 一覧: https://github.com/yoya/swfed/issues

# 課題

 * JPEG セグメントで不要な部分をコピーしない
 * shape デフォルメ機能 (サイズ削減)
 * shape, bitmap uniq 機能 (サイズ削減)
 * そのほかは [[ChangeLog]] の TODO を見てください

# 過去の情報

このプロジェクトは、以前は SourceForge.jp（OSDN）で公開していました。次のページは、もう見られないかもしれません。

 * http://pwiki.awm.jp/~yoya/?swfed
 * https://osdn.jp/projects/swfed/
 * http://app.awm.jp/swfed/ （デモ）
