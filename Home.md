# 紹介

Flash の SWFファイルを書き換える php extension です、
SWFファイル内の画像やテキスト等の抽出/入れ替え機能があります。
![image](https://github.com/user-attachments/assets/87227756-6dec-4dee-ab52-e2fa9422f319)

詳しくは↓こちらで。
- http://pwiki.awm.jp/~yoya/?swfed

# 機能

 * SWFファイル内の画像やテキストを入れ替えられます
    * ビットマップ画像をJPEG/PNG 画像で差し替え (PNG グレー形式は未対応)
 * テキストボックスのテキスト入れ替え
 * ActionCode asm/disasm 機能も導入中です
 * 音声も MIDI 系ファイル(SMAF 等)は対応しています。 MP3 は未対応です。
 * FWS/CWS 変換 (zlib 圧縮形式)
 * タグで分解した結果の dump も出来ます

# リリースメモ

[[ChangeLog]]

# 動作環境

 * Unix OS 上の PHP(5.x系) で独自 extension の追加が許される環境 (v0.65 で PHP7 対応予定)
 * zlib, libpng, giflib を利用してます (今のところ JPEG は jpeglib 無しで力ずくに処理)

# プログラム

```php:
<?php
$swf = new SWFEditor();
$swf->input($swfdata);
$swf->replaceJpegData(1, $jpegdata);
echo $swf->output();
```

 * これで SWF に image_id 1 で埋まってる画像を差し替える事が出来ます。

 * その他サンプルコード
   * http://svn.sourceforge.jp/svnroot/swfed/trunk/sample/

# API

* class [[SWFEditor]] メソッド一覧

# デモ
 * http://app.awm.jp/swfed/
 * http://diary.awm.jp/~yoya/?20080331#200803311 画像入れ替え
 * http://diary.awm.jp/~yoya/?20080514#200805141 画像入れ替え (透明度付き)
 * http://diary.awm.jp/~yoya/?20101027#201010270 画像入れ替え (枠合わせ)

# ダウンロード

 * http://sourceforge.jp/projects/swfed/files/ release
 * http://sourceforge.jp/projects/swfed/scm/git/swfed current

# インストール

 * swfed-?.??.tar.gz をもってきて伸張 
 * src 以下で phpize & configure & make

```shell:
cd src
phpize
./configure
make
```
 * modules/swfed.so を php の extension dir にコピー
```shell:
make install
```
 * php.ini に extension=swfed.so を追加

 * apache 上で動かす場合
{{{
apachectl stop ; sleep 1 ; apachectl start
}}}

# 課題

 * JPEG セグメントで不要な部分をコピーしない
 * zlib 圧縮率を変更
 * tag 入れ替え機能強化。(cid で指定できるように
 * shape デフォルメ機能 (サイズ削減)
 * shape, bitmap uniq 機能 (サイズ削減)

# 資料

 * [[SWF]]

# その他

 * [[Policy]]
 * [[FAQ]]