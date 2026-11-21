# SWFEditor って？

 * Flash の実行ファイル SWF を書き換える為の PHP extension です。主に Flash Lite を想定しています。
 * 初め、SWFReader と SWFWriter で分けて作っていたのですが、両方の機能を持つ意味で SWFEditor という名前にしました。

# 何が出来るのか

 * SWF を解析したい
   * [swfInfo](SWFEditor.swfInfo) をお使い下さい。プログラムから値を使うなら [getTagList](SWFEditor.getTagList) と [getTagDetail](SWFEditor.getTagDetail) です。
   * リポジトリの www を利用するのもお勧めです。→ [[Demo]]

 * 画像を入れ替えたい。
   * [replaceBitmapData](SWFEditor.replaceBitmapData) 又は、replace{[Jpeg](SWFEditor.replaceJpegData)|[PNG](SWFEditor.replacePNGData)|[GIF](SWFEditor.replaceGIFData)}Data をお使い下さい

 * 変数を渡したい
   * [setActionVariables](SWFEditor.setActionVariables) か [replaceActionStrings](SWFEditor.replaceActionStrings) をお使い下さい。

 * ダイナミックテキストの文字を変えたい
   * [replaceEditString](SWFEditor.replaceEditString) をお使い下さい。

 * 音声を入れ替えたい
   * [replaceMLDData](SWFEditor.replaceMLDData) をお使い下さい。(MLD, SMAF に対応してます。mp3 は今のところ未対応)

 * アニメーションを入れ替えたい
   * [replaceMovieClip](SWFEditor.replaceMovieClip) をお使い下さい。

 * やりたいこと別の使い方は [[Recipes]]、その他の機能や詳細については Wiki のメソッド一覧([[SWFEditor]])をご覧下さい。

# 対応している環境

## PHP のどのバージョンで動きますか

 * v2.0 以降は、PHP 7.2 以降です（PHP 8.5 まで CI で確認しています）。
 * PHP 5 で使う場合は、v1.x 以前を使って下さい。
 * → [[Install]]

## ActionScript 3 の SWF は扱えますか

 * 画像の入れ替えなど、ActionScript に関係しない機能は使えます。
 * ActionScript 3 のコード（DoABC タグ）は解釈しません。そのまま出力されます。[setActionVariables](SWFEditor.setActionVariables) や [replaceActionStrings](SWFEditor.replaceActionStrings) は、ActionScript 1 / 2 用です。
 * [replaceMovieClip](SWFEditor.replaceMovieClip) は、DoABC や SymbolClass を含む SWF を、中身として入れられません。
 * タグごとの対応は [[Tags]] にあります。

## Flash Player が無いのに、どうやって結果を確認しますか

 * JavaScript で書かれた SWF プレーヤーが使えます。www のデモは [Flapp](https://github.com/yoya/Flapp) を読み込みます。→ [[Demo]]
 * 表示せずに中身だけ確かめるなら、[swfInfo](SWFEditor.swfInfo)（`sample/swfdump.php`）で十分なことも多いです。

# 生成された SWF について

## 何も入れ替えてないのにサイズが変わります

 * Zlib の圧縮レベルによって変わります（[setCompressLevel](SWFEditor.setCompressLevel)）
 * ツールによっては無駄にサイズを使う事があります
   * http://twitter.com/yoya/status/43241717050253312
 * 逆にツールによって本来必要なサイズが削られてる事もあって(Player によって表示出来たり出来なかったり)、swfed が補正した結果サイズが増える可能性もあります。
 * 編集していないタグの中身は、読み込んだバイト列のまま出力します。ただし v2.2 では、短いタグのヘッダの形式が変わることがあります（issue #158）。

## JPEG を埋め込んだ場所が赤く表示される

 * プログレッシブ JPEG は未対応なので、そうでないか確認して下さい。(SWF 自体が対応していないので、埋め込む場合はプログレッシブ外しの変換をする必要がある)
 * 元々表示出来ない JPEG を渡しても赤くなります。

## 透明度指定が無視される

 * 透明画像は5枚までしか透過しないので、重ねすぎていないかご確認を。(Flash Lite Player の機能制限)

## 画像を入れ替えたら、大きさや位置がおかしい

 * 元と違う大きさの画像を入れると、そのままでは、元の画像と同じ倍率で貼られます。[setShapeAdjustMode](SWFEditor.setShapeAdjustMode) で、枠（シェイプ）を画像に合わせるか、画像を枠に合わせるかを指定して下さい。

## 文字化けします / 日本語が表示されません

 * swfed は文字コードを変換しません。SWF 5 以前（Flash Lite 1.x は SWF 4）の文字列は Shift_JIS、SWF 6 以降は UTF-8 です。渡す前に変換して下さい。→ [[Basics]]
 * テキストフィールドに埋め込まれたフォントに無い文字は、表示されません。

## 圧縮したら、ケータイで再生できなくなりました

 * 圧縮（CWS）は SWF 6 以降の機能です。Flash Lite 1.x では再生できません。[setHeaderInfo](SWFEditor.setHeaderInfo) で `compress => false` にして下さい。

# 特定の機能が動かない

## メソッドが false を返します

 * 直後に `SWFEditor::getLastError()` を呼ぶと、理由が分かります。→ [[Errors]]
 * 既定では、同じメッセージが標準エラー出力（Apache なら error_log）にも出ています。

## PNG や GIF に関連する機能が動かない

 * `php --ri swfed` で各々の対応状況が出ます。「PNG support => no」のように出る場合は configure 実行時に PNG や GIF のライブラリを認識出来ていません。ライブラリ（と、そのヘッダ）をインストールするか、ディレクトリをオプションで指定して、ビルドし直して下さい。→ [[Install]]

## LZMA 圧縮の SWF（ZWS）を読めません

 * liblzma（xz）付きでビルドする必要があります。`php --ri swfed` の「LZMA (ZWS) support」を確認して下さい。

## 「exceeds the limit ... of swfed.max_uncompressed_size」という警告が出ます

 * 圧縮された SWF の、展開後のサイズが、上限を超えています。上限の既定値は `memory_limit` です。大きな SWF を扱うなら、`swfed.max_uncompressed_size` を設定して下さい。→ [[Configuration]]

# 処理が重たい

## input メソッドが重たい

 * input メソッドは tag 毎に chunk 分割してるだけなので、ファイルI/Oを疑った方が良いです。例えば同じディレクトリに大量のファイルがあるとか、HDD の寿命が切れそうだとか。

## メモリを大量に使います

 * swfed は、PHP の `memory_limit` の外でメモリを確保します。大きな画像を含む SWF や、大きな画像への入れ替えでは、展開した画像の分のメモリを使います。
 * 信頼できない入力を扱う場合の注意は、[[Configuration]] にまとめています。

# Segmentation fault が起きる

 * swfed 以外の extension や PHP 自体の build に問題がある事もあるので、swfed.so を外しても発生するか確認して下さい。
 * 再現する SWF とプログラムを [issue](https://github.com/yoya/swfed/issues) に登録するか、作者に送れば、なる早で治します。こちらの手元で再現出来ないと時間がかかりますが。。

# build 出来ません

## configure が zlib を見つけられない

 * zlib は必須です。ヘッダ付きのパッケージ（debian なら zlib1g-dev、centos なら zlib-devel）をインストールして下さい。

## libpng / giflib / liblzma が無いと言われる

 * v2.x では、これらは任意です。無い場合は、警告が出て、その機能（PNG / GIF / LZMA 圧縮の SWF）が使えない状態でビルドされます。使いたい場合は、libpng-dev のようなパッケージをインストールして下さい。
 * インストールしてあるのに見つからない場合は、`--with-png-dir=DIR` などで場所を指定します。→ [[Install]]

# 他のツールで良くない？

## swfmill 使えばよくない？

 * swfmill はコマンドラインツール。swfed は PHP extension
   * 外部コマンドとして exec するとか、daemon 化して通信するとか工夫が必要
   * なので、Web で晒して大量にアクセスされる状況で使うと負荷が厳しそう
 * swfmill は何でも書き換えられそうだけど、swfed は画像とテキストしか処理出来ない
 * SWF と XML との相互変換なので重たそう
 * でも、XML に落とす前の内部データ形式があるはずなので、そことの php binding が出来ると swfed の存在意義はなくなりそうｗ
 * http://labo.e-2.co.jp/data/php-study33-swfmill-php.pdf ←これ、よさそうですね ＾＾；

## ming 使えばよくない？

 * ming は一から構築するもの。swfed は一部だけ差し替えるもの
 * ming に loadSWFfile のような機能が付いたら swfed の存在意義は殆ど無くなりますｗ
   * loadSWFfile 機能をつけようとした事はありますが、枝場の修正では無理そうなので諦めました
   * 画像入れ替えしか考えてなかった当時としては over spec でしたし
 * swfed の方が設計上は必要な処理が少ないのでパフォーマンスに有利そうだけど…
   * ming は実装の出来が良いので、実際に測定して比較する必要があります (CPU,memory両方の観点で)
