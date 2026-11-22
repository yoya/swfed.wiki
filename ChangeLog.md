# TODO

要望を頂いた項目は優先度が上がるかもしれません。

## 次回予定

## 優先度高め

 * エラーの整理 (なるべく PHP 側にエラーを出す、PHP 側で補足出来るエラーは debug モードに閉じ込める)
　(swfed-1.x とは並行して進める)
   * → 2.2 で、swfed.error_output（stderr / warning / none）と SWFEditor::getLastError() を追加
 * ~~replaceActionStrings の文字列書き換え対象にボタンアクション内の文字列も追加。~~ → 2.2 で対応
 * setFrameRate((float) $rate);
 * setBackgroundColor($red, $green, $blue);
 * deformeShape($shape_id) メソッドの追加。
 * insertMovieClip($target, $frame_num, $name, $x, $y, $matrix = array())
 * insertTagData($seqno, $tagdata);

## 優先度低め or ライフワーク

 * JPEG replace 時に strip (不要なセグメント削除)
 * ~~replacePNG の bpp=16 対応。(bpp=8 に落とすだけ)~~ → 2.2 で対応
 * DefineShape4 の parse に失敗する事のある不具合を修正する。(babyprincess top.swf で発見)
 * getFrameCountInfo(); の実装
    => array('min' =>..., 'max'=>..., 'lcm'=>..., 'list'=>...)
 * getMovieClip の実装
 * replaceShapeColor($shape_id, $old_color, $new_color);
      ${old|new}_color = array('red' => ..., 'green' => ..., 'blue' => ...), '');
 * setBackgroundColor($red, $green, $blue);
 * get(Jpeg|PNG|GIF)Data の premultiplied mode の指定
 * コードの整理 (swf_tag_remove(swf, tag), swf_tag_append(swf, prev, tag, next) にまとめる)

 * 標準エラーをなるべく PHP の警告へ移す。(debugモードを作る)
 * replaceActionVaribles(array(key => value, key2 => value2, ...)) の実装 ＜ replaceActionStrings を作ったけど、思ったより使いにくかった。。。

## 怪しい

 * purgeUselessContents で音声にリンクしたボタンが機能しなくなる不具合を修正。(不具合報告は受けていませんが、DefineButtonSound の仕様を考慮していないので、対処が必要)

## 研究中

 * configure で gif, png 取りこめない場合の警告を分かり易くする (config.m4 で出来る？)
   * → 2.2 で、見つからない場合は警告を出して、その機能なしでビルドするようにした
 * Windows の公式 PHP や WAMPP で使えるように。(PHP のソース毎 build するのは可能)
   * → 2.2 で config.w32 を書き直し、CI（php-windows-builder）でビルド・テストしている
 * MP3 入れ替え。(DefineSound の nsampling の算出方法が分からない)
 * フォントの抽出/入れ替え (DefineFont)

## 懸念

# trunk

## 新機能/変更

## 不具合修正

## 保留

## 没

 * replaceMovieClip で合成した SWF 同士で重複する depth をずらす処理を入れました。 ＜ sprite 内で depth が正しければ OK のはずなのでボツ。

# リリース履歴

GitHub のリリース: https://github.com/yoya/swfed/releases

## 2.3 (v2_03)

信頼できない入力への対策と、失敗の扱いの修正。2.2 の再レビューで見つかった問題（issue #144〜#160、#178〜#181）を直しました。新しい機能はありません。

### 動作が変わる点

 * 展開後の大きさが memory_limit を超える画像（DefineBitsLossless / 2、DefineBitsJPEG3 / 4 のアルファ、PNG、GIF）を拒否する。今までどおり無制限にするには swfed.max_uncompressed_size=-1 → [[Configuration]]
 * output() が、読み込んだタグのヘッダの形式（long / short）を保つ。無編集の出力が入力とバイト単位で一致するようになった（短いタグ 1 個につき 4 バイト増える）。出力の md5 などに依存している場合は注意 → [[SWFEditor.output]]
 * 壊れたタグを含むスプライトは、getTagDetail() / rebuild() が false になり、読み込んだときのデータのまま出力される
 * 使用中のタグに解析できないものがあると、purgeUselessContents() は何も消さずに false を返す（replaceMovieClip() の unused_cid_purge も同じ） → [[SWFEditor.purgeUselessContents]]
 * DefineBitsJPEG3 / 4 のアルファが展開できないと、rebuild() などが失敗する（今までは成功してアルファが消えていた）
 * replaceEditString() / getEditString() は、名前の全体が 10 進の数字のときだけ CID として比べる → [[SWFEditor.getEditString]]
 * CI は、master への push と PR で走る（PR の無いブランチへの push では走らない）

### 信頼できない入力への対策

 * DefineBitsLossless（format 5）の展開後のデータが足りないと、未初期化のヒープが getPNGData() / output() に出る
 * setActionVariables() / replaceActionStrings() の値の NUL より後ろが、別の Push の値として書き込まれる（値は最初の NUL で切れるようにした）
 * 画像の展開・変換で確保するメモリに上限がない（小さい入力で数 GB）
 * JPEG のセグメント数の 2 乗の時間がかかる
 * png_size() の計算が符号付き整数であふれる／JPEG のスキャンデータが末尾の 0xFF 1 バイトだけだと、セグメントの長さが -1 になる／シェイプのエッジの座標の累積が int の範囲を超える

### 不具合の修正

 * replaceMovieClip() のあと、そのスプライトに removeTag($i, $j) をすると、それより前のタグも消える
 * 書き出せないタグが長さ 0 のタグとして出力され、output() が成功する
 * replaceActionStrings(): 失敗したあと、アクションの中に途中まで置換した状態が残る／スプライト内の失敗が true になる
 * スプライト内の壊れたタグ以降が黙って捨てられる
 * applyShapeRectFactor() / applyShapeMatrixFactor() が、範囲外の値で成功を返して壊れた値を書く
 * replaceBitmapData() の条件に色を指定しても、サイズが合う JPEG が一致する
 * 解析できないシェイプ・スプライト・配置タグがあると、purgeUselessContents() が使用中のビットマップやシェイプを消す
 * シェイプの NewStyles などの書き出しの失敗が無視され、壊れたシェイプが出力される
 * replaceBitmapData() の警告文、swfInfo() の ClipDepth の表示（clip_depth=）
 * README（日本語・英語）を実装に合わせた

回帰テストを追加し、src/tests は 109 件から 132 件になった。

## 2.2 (v2_02)

LZMA 圧縮 SWF 対応と、置換・図形・ボタンの不具合修正。

### 対応

 * LZMA 圧縮の SWF（ZWS）の読み書き（liblzma がある場合）
 * DefineBitsJPEG4 をビットマップとして扱う（置換で DeblockParam を引き継ぐ）
 * DefineShape4 / DefineMorphShape2 を図形タグとして扱う
 * 15bit 色（format=4）の DefineBitsLossless の読み込みと PNG 変換
 * replaceActionStrings() が、ボタンのアクションと、PlaceObject2 / PlaceObject3 の onClipEvent（clipActions）の文字列も置換する
 * INI swfed.max_uncompressed_size: 圧縮 SWF の展開後サイズの上限 → [[Configuration]]
 * INI swfed.error_output と SWFEditor::getLastError(): エラーメッセージの出力先を選べる。メッセージを PHP から取れる → [[Errors]]
 * clone した SWFEditor が、SWF データも複製する（複製元と状態を共有しない）
 * swfInfo() の出力を PHP の出力バッファに通す（ob_start() で受け取れる）
 * Windows でビルド・テストできるよう config.w32 を書き直した
 * PHP 7.2 未満では configure を止める。CI は PHP 7.2・8.0・8.3〜8.5、UBSan、valgrind、Windows（PHP 8.3）
 * README.md に、要件・ビルド手順・API リファレンスを追加した（日本語版と英語版）
 * デモ（www/）が、Flash Player なしで Flapp で SWF を表示する → [[Demo]]

### 不具合の修正

 * 壊れた SWF・引数で、クラッシュ・範囲外アクセス・リークする不具合
   * 途中で切れた SWF の input() を失敗にし、失敗しても既存のタグ・ヘッダを壊さない
   * SOF の短い JPEG で swfInfo() が範囲外を読む／パレット外の index を持つ GIF・PNG・Lossless を受け付ける／Lossless→PNG 変換の二重解放
   * replaceTagData() / replaceMovieClip() などが、先頭・末尾のタグで落ちる／入れ子の DefineSprite で深さの二乗のメモリを確保する／失敗経路でリークする
   * 引数の数や型の誤りを、catch できるエラーにし、戻り値の型・失敗時の戻り値（true を返さない）をそろえた
 * replaceMovieClip(): CID を付け替えたときに参照側が追従しない／複数のビットマップを使うシェイプの画像／RemoveObject の CharacterId／差し込む SWF のタグを捨てたりルートへ移す／unused_cid_purge
 * 図形: applyShapeRectFactor() / applyShapeMatrixFactor() が図形をゆがめる、壊す／NewStyles の NumFillBits / NumLineBits
 * ボタン・ClipActions・DefineEditText: 複数のボタンレコードや BlendMode / FilterList を持つボタン、ClipActions 付きの PlaceObject2 が rebuild() で壊れる／WasStatic / AutoSize の保持
 * アクション・文字列: 文字列の長さが変わったときの分岐先・関数サイズ／setActionVariables() に 64KB 超の値／Push Data の Float / Double／disasmActionData() の出力／replaceEditString() が同じ変数名の 2 つ目以降を置換しない
 * 画像: replaceJpegData()（リスタートマーカー付き JPEG・JPEG でないデータ）／getPNGData() の premultiplied alpha／グレースケール・16bit・tRNS 付きの replacePNGData()／replaceBitmapData() の未初期化値／展開後のサイズが足りない Lossless
 * purgeUselessContents() が、PlaceObject3 / ExportAssets / SymbolClass から参照されるタグを消す
 * getTagList() の length、getHeaderInfo() の端数、setCompressLevel() の範囲外の値、DefineSound の CID と sound_rate、getTagDetail() のキーの末尾 NUL
 * ビルド: Homebrew（/opt/homebrew）や macOS SDK の環境、libpng / giflib なしのビルド
 * デモ（www/）: 反射型 XSS、/tmp 直下のユーザー間共有ディレクトリ、PHP 7 以降で swfimagereplace.php がアップロードを拒否する不具合

## 2.1 (v2_01)

 * giflib 5.1〜6 対応
 * 壊れた SWF の入力でプロセスが落ちる事のある不具合の修正
 * focal gradation を正しく read/write/dump しない不具合の修正
 * CXFORM / CXFORMWITHALPHA の parse 不具合修正
 * Action, Button, Text タグの文字列処理の不具合修正
 * DefineBits(画像系)のファジング対策
 * bitstream の不具合修正。(汎用的なAPIとして扱う場合の不具合なので実害はない)
 * setHeaderInfo の不具合修正
 * get〜Data でバイナリを返した後 free せずメモリリークする不具合の修正
 * 未初期化の SWFEditor 呼び出しで seg.fault する不具合を修正

## 2.0 (v2_00)

 * PHP 8.3 に対応しました。PHP 5 の対応は廃止しました。

## 1.01 (v1_01)

 * getTagDetail が PHP7, 8 で seg.fault する不具合の修正
 * www/index.php の preg_replace /e が PHP7 で廃止されている。preg_replace_callback を使って改修。

## 1.00

 * PHP8 に対応しました。thanks! > @withgod 
 * www/ 以下 PHP サンプルの XSS 脆弱性を修正しました
 * macOS + homebrew でビルド出来なくなっていたので対処しました (ulong がないとか zilb が /usr/local/opt/zlib にしかないとか
 * libpng の都合で make test が通らなくなっていたので対応。テスト画像 PNG から iCCP を削除。


## 0.65

 * PHP7 に対応しました。thanks! > @withgod 
 * chunk の間に(0xff以外の)ゴミがある JPEG でも replace 出来るようにしました。

## 0.64

 * giflib5.0 でコンパイル出来なくなっていたので修正しました。thank you! > tota
   * https://github.com/tota/freebsd-ports/commit/1707116375bf84c3060da90db37635715f18e8c4

## 0.63

 * giflib5 でもコンパイル出来るよう対応しました。thank you! > antoine
   * http://src.mouf.net/ports/revision?rev=375669

## 0.62

 * 64bit機で seg.fault の起こる可能性があり、その対処リリースです。
   *  影響を受ける function は次の通りです。
 getTagDada, replaceTagData,removeTag, printTagData, getShapeData, replaceShapeData, setShapeAdjustMode, getJpegAlpha, replacePNGData, replaceGIFData, getSoundData, replaceMovieClip, isShapeTagData, isBitmmapTagData.

## 0.61

* DoS 脆弱性の不具合対応です。64bit機で問題が発生する事が確認されています。

### 不具合
 * SWF の action record は仕様上 0 終端ですが、この 0終端が無い場合に、正しく処理出来ません。以下の３パターンの障害を確認しています。
   * 32bit機: 該当の action tag が無いものとして動作する。
   * 64bit機: (apache) max execution time までループします。
   * 64bit機: (cli) メモリを食いつぶして止まるか、seg.faiult で落ちます。

## 0.60

 * replaceBitmapData や replacePNGData の第二引数に透明度付きパレット形式PNGを渡した際、その画像サイズが大きすぎる等して作業バッファが作成できなかった時に、メモリがリークする不具合を修正しました。

## 0.59

 * setShapeAdjustMode で SWFEditor::SHAPE_BITMAP_MATRIX_RESCALE を指定して画像を入れ替えた際に、素材SWFの構造によっては "swf_tag_shape_apply_matrix_factor: unknown fill_style->type=0" の文字列が標準エラー出力(apache だと error.log)される不具合を修正しました。
 * www/index.php の解析ツールの投稿ファイル上限に upload_max_filesize が反映されていなかった不具合を修正しました。

## 0.58

 * setShapeAdjustMode で SWFEditor::SHAPE_BITMAP_MATRIX_RESCALE, SWFEditor::SHAPE_BITMAP_TYPE_TILLED を指定して画像を入れ替えた際に、別の画像も影響を受ける事がある不具合を修正しました。SWF 的には１つの DefineShape から複数の DefineBis 系タグを参照している場合に問題が発生します。
 * 動的テキスト(DefineEditText)でフォントを指定した SWF を replaceMovieClip に渡した場合に、文字が意図しないフォントで表示される不具合を修正しました。

## 0.57

以下の条件で発生する可能性のある seg.fault の不具合修正です。

 *  グラフィックシンボルで10個以上の画像をまとめた(画像のみを普通のシンボルでまとめた場合も同様)SWF に以下の操作を行った場合。
   *  setShapeAdjustMode で NONE 以外を指定した後で、replace*Data(画像系全て)を実行した場合。
   * 画像を10個持つグラフィックシンボル(Shape Tag) に対して getTagDetail を実行した場合。
 * ボタンシンボルで10個以上の画像をまとめた SWF に対して、purgeUselessContents を実行した場合。

Windows での build の対応もあります。
 * Windows でコンパイルが出来なくなっていたのを修正しました。
 * Windows GIF 系のメソッドを呼ぶとプロセスが異常終了する不具合を修正しました。> http://d.hatena.ne.jp/yoya/20120404/swfed

## 0.56

* 雛形 SWF にα値が0(完全透明)のピクセルを持つ画像を含まれる場合、replaceBitmapData で色指定で画像を入れ替えた時に、プロセスが異常終了する事のある不具合を修正しました。

## 0.55

 * １つの SWFEditor オブジェクトに対して replaceMovieClip を複数回呼ぶと seg.fault する事のある不具合を修正しました。
 * 途中で途切れた SWF を渡すと swf.fault する事のある不具合を修正しました。

## 0.54

 * メモリリークを修正しました。(0.52 でのエンバグで、ボタンに ActionScript が割り当てられるとリークする事があります)
 * CharacterId (image_id や sprite_id 等)に NULL を渡した時に、PHP  の警告(Warning)が出るようにしました。
 * 稀なケースですが、bitstream の警告エラーが表示される可能性のある不具合を修正しました。

## 0.53

  * php-5.3.10 でコンパイル出来ない不具合を修正しました。
  * replacePNGData が動かない不具合を修正しました。
  * ボタンがある時に purgeUselessContents と swfInfo メソッドで失敗する不具合を修正しました。

いずれも致命的な不具合の為、swfed-0.52 は欠番とします。
すみません。すみません。すみません。

## 0.52 (NG)

### 新機能
 * replacePNGData と replaceBitmapData に rgb15 オプションを追加しました。PNG24 を渡した場合、R,B,G を各々 5bit で保存する事で画像サイズを減らします。減色と組み合わせてお使い下さい。

### 不具合修正

 * purgeUselessContents で画像を割り当てたボタンが機能しなくなる不具合を修正しました。 (ボタンが参照する画像を誤って削ってしまい、画像が表示出来なくなり、かつ、ボタンが反応しなくなっていました)

## 0.51

 * getPNGData, convertBitmapDataToJpegTag にて、パレット形式(format=3)の Lossless 画像から透明度情報が抜け落ちた PNG が生成される不具合を修正しました。
   * この不具合では透明のはずの場所が黒く表示されます。 

## 0.50

 * convertBitmapDataToJpegTag を実装しました
   * SWF 内の Lossless 画像を PNG に変換して DefineBitsJPEG2 として格納し直します。
 * getEditString  の不具合修正
   * initial_text が入っていない時に seg.fault 発生
   * variable_name が先頭部分文字列一致で取得出来てしまう (本来は完全文字列一致)
 * replaceGifData (又は replaceBitmapData で GIF 画像を渡した時)
   * setAdjustMode を指定してこれらの関数を使った時に、意図しない動きをする不具合を修正しました。

### 不具合

 * palette 形式の Lossless を PNG に変換すると透明度の情報が抜け落ちます。 (0.51 で修正しました)

## 0.49

 * replaceBitmapData の機能拡張
   * 第四引数に (boolean) $without_converting を追加しました。これを true にすると (SWFv8 以降の仕様に則り) PNG/GIF/JPEG を変換せずに DefineBitsJPEG2 に格納します。
   * (携帯の Flash Player では表示できないので、特殊な場合以外使わないで下さい)

## 0.48

 * input をしない、または失敗した後に、setActionVariables を実行すると Seg.fault する不具合を修正しました。
 * libpng 1.40 対応。png_check_sig が削除されたので png_sig_cmp を使うようにしました。

## 0.47

 * setActionVariables, replaceActionStrings に文字列以外の型の値を渡すと、Seg.fault する不具合を修正しました。
 * Windows SDK でコンパイル出来るようにしました。参考) http://d.hatena.ne.jp/yoya/20110810/swfed
 * ビット処理を幾分か高速化しました。
 * www/～ の解析ツールでベクター画像一覧が MacOSX で表示できなかった問題を修正しました。 

## 0.46

 * replaceJpegData に渡す JPEG データの EOI の後に表示と無関係なデータが続く場合に処理を諦める不具合を修正しました。(偽装ツール等で変換した JPEG 等が相当します)
   * SWF の JPEG 処理で SOS,RST の後ろは並び替えが不要なので、SOS,RST と EOI はひとかたまりで処理します。
   * 但し、データの最後が EOI でない場合は、今まで通り EOI まで走査して、その後ろに不正なデータがある場合は無い物として処理します。
 * getPNGData で取得した画像に不適当なガンマ値がつく問題を修正。
   * getPNGData で取得した画像が本来より明るいor(稀に)位画像に変わる事がありました。
 * 処理の高速化
   * JPEG 変換と CID 取得処理を改造。bitstream もわずかに改善

## 0.45

 * replaceTagContentsByCID の後、高確率で sef.fault が発生する不具合を修正しました。

## 0.44

 * replaceActionStrings で 1つの Push 命令で複数の値を扱うバイトコードに対応しました。> yoshikids さん thx!
 * configure で libpng と giflib を必須にしました。(今までオプション扱いでした)
   * configure で giflib, libpng が見つからない場合にエラー停止します。(今までは警告のみ)

## 0.43

memory leak 修正対応のリリースです。

 * replaceActionStrings や (DoAction タグがある時に) rebuild を呼ぶと (output 時に) memory leak する不具合を修正しました。
 * DoAction タグのバイナリ再構築で free 抜けがあった為です。上記メソッドを読んだ回数 × (24 byte + malloc の管理領域 + 構造体の隙間) 分 leak します。
 * replaceShapeData の引数で(0.37 以前の形式を含め) 0.38 以降の正しい Shapeデータ形式以外を渡すと memory leak する不具合を修正しました。

## 0.42

 * replaceBitmapData を実装しました。
  * 画像 replace 系メソッドの高機能版です。(1)JPEG/PNG/GIF いずれを渡しても大丈夫です。(2) サイズや色の組み合わせの条件で入れ替える画像を指定出来ます。
   * replaceBitmapData($condition, $bitmapdata, [$jpegalphadata]);
 例1) $condition = array('width' => ..., 'height' => ...);
 例2) $condition = array('red' => ..., 'green' => ..., 'blue' => ...);

## 0.41

 * replaceActionString (ActionScript 中の文字列を入れ替える)
   * ActionScript2.0 の文字列(変数名やリテラル等)を書き換えます。
   * (ラベルは未対応です。要望があれば対応します)

## 0.40

### 新機能
 * www の dump ツールにビットマップ画像のみ表示するモードを追加しました。

### 不具合修正
 * replaceMovieClip で合成した2つの SWF の CID が合わせて 256 個以上の時に、正しく表示できない不具合を修正しました。
 * www の dump ツールのアップロードのファイルサイズ制限に ini の設定を反映させました。(今までは決め打ち表示なので正しくないです)

## 0.39

 * getShapeData, getTagData でメモリリークする問題を修正しました。
 * printTagData($tagdata) メソッドを実装しました。
 * 小さいサイズに realloc して先頭ポインタが変わる場合に対応出来ていない不具合に対処しました。(稀ですが seg.fault の可能性がありました)

## 0.38

 * getShapeData/replaceShapeData で扱うデータ形式を 0.37 までと 0.38 以降で変更しました。以前の shape データは使えませんので、ご注意下さい。

 * replaceMovieClip でビットマップを張り付けたモーフィング画像を渡すと、表示がおかしくなる不具合を修正しました。
 * removeTag($seqno) を実装しました。 (デバッグや解析用に便利です)

 * replaceShapeData で入れ替え元と後の tag code が異なると正しく動作しない不具合を修正しました。(0.37 以前で get で取得した shape データは replace で利用しないで下さい)
 * rebuild メソッドが実質機能していなかったのを修正しました。
 * 同じオブジェクトで input を複数回呼ぶとメモリリークする不具合を修正しました。

### 不具合

 * getShapeData, getTagData を使う度にメモリリークします。0.39 で修正します。

## 0.37

 * replaceMovieClip インスタンス名指定のターゲットパス形式対応。0.36 では A/B のシンボルを B 指定で入れ替えられましたが、0.37 からは A/B 形式で指定して下さい。
 * getTagDataByCID($cid) replaceTagDataByCID($cid, $tagdata), を実装しました。 (replaceShapeData の代わりに使って下さい)
 * isShapeTagData($tagdata), isBitmapTagData($tagdata) メソッドを実装しました。
 * rebuild メソッドを実装しました。データ編集の有無に関わらずバイナリを再構築します。(サイズがわずかに増減する事があります。処理は重た目です)

 * replaceTagData は tag_code&length フィールドを含む形式を受け付けるようにしました。(getTagData が返すデータ形式に合わせる為)
 * swfInfo で表示するベクター画像の曲線座標の誤りを修正しました。

## 0.36

 * replaceMovieClip から unused_cid_purge の機能を削除しました。 > purgeUselessContents メソッドが代わりになります。
 * purgeUselessContents の実装 (unused_cid_purge フラグの代わりで、かつこのフラグに合った制限事項は解消してます)
 * replaceMovieClip でシンボル内のインスタンス名指定で入れ替え出来るようにしました。
 * replaceMovieClip で version8 移行のベクター画像データ(DefineShape4, DefineMorphShape2)がある場合に壊れた SWF が生成される不具合を修正しました。

 * 複数の画像をグループ化したグラフィックシンボルがある場合の不具合に対応しました。

## 0.35

 * replaceMovieClip で上書きするシンボルから参照されるデータを削除するようにしました。引数指定で削除しない指示も可能です。
 * setCompressLevel メソッドを追加しました。(主に、PNG/GIF 入れ替えの圧縮率に影響します)
 * (get|set)HeaderInfo を拡張しました。FrameRect に対応しました。(x_min, y_min, x_max, y_max をキーに指定します)

## 0.34

### 機能
 * replaceMovieClip で上書きするシンボルから参照されるデータを削除するようにしました。
 * replaceMovieClip で合成した swf 同士で depth が重複させない処理を無効化しました。(意味が無いので)

### 不具合修正
 * replaceMovieClip で上書きするシンボルから参照されるデータを削除する処理が機能していませんでした。
 * replaceMovieClip の合成結果に JPEGTables が2つ入る事のある不具合を修正しました。
 * replaceMovieClip の第２引数にシンボルを含むSWFデータを渡した時に表示がおかしくなる不具合を修正しました。
 * setShapeAdjustMode で SHAPE_BITMAP_MATRIX_RESCALE が機能しなくなっていた不具合を修正しました。 (0.32 でデグレード)
 * zlib compress でサイズが増える場合に対応しました。(*1.001+12 byte のマージンを追加)

### 不具合

 * この機能が動いていませんでした → replaceMovieClip で上書きするシンボルから参照されるデータを削除するようにしました。

## 0.33

 0.32 同様実験リリースです。安定版はもう少しお待ち下さい。

 * replaceMovieClip で合成した SWF 同士で重複する CID をずらす処理について、MovieClip が nest した場合にも対応しました。
 * replaceMovieClip で合成した SWF 同士で重複する depth をずらす処理を入れました。(実験的に入れています、必要なければ削除)
 * 0.32 で getShapeIdListByBitmapRef が機能しなくなっていたので修正しました。(undefined symbol: swf_tag_shape_bitmap_get_cid の警告が出ます)
 * applyShapeRectFactor, applyShapeMatrixFactor で移動距離が1/20で動作する不具合を修正しました。
 * replaceTagData で seg.fault する事がある不具合を修正しました。
 * 形式のおかしい tag を処理する際に seg.fault する事がある不具合を修正しました。

## 0.32

 今回、大量にコードを書き換えた為、品質的に不安があります。
 replaceMovieClip を試す目的以外では 0.31 以前をお使い下さい。

 * replaceMovieClip を実装しました。(実験レベルです)
 * setActionVariables を呼びすぎると ActionScript が動かなくなる問題を修正しました。

## 0.31

 * Web(swfed/www)で表示する画像一覧に SHAPE の画像を追加。(bitmap を張る shape は未対応)
 * getTagDetail, swfInfo, replaceShapeData の何れかを呼んだ後で getShapeData を呼ぶと正しくないデータが取れるのを修正。

## 0.30

 * 透明色を含まない GIF89a を replaceGIFData に渡した場合に、colortable 256個目の色が透明になる不具合を修正しました。

## 0.29
 ( php -i で 0.28 と表示されます。済みません…)

 * getShapeData, replaceShapeData を実装しました。
 * getTagContentsByCID, replaceTagContentsByCID を実装しました。

 * 詳細はこちらをご覧ください。↓
http://d.hatena.ne.jp/yoya/20110203/swfed

## 0.28

 * 稀に Seg.fault で落ちる不具合を修正。(環境によっては高い確率で落ちる) 
   * JPEG タグを含む SWF を入れ替えたり dump したりする処理で、意図しない free が動いていた。

## 0.27

 * 0.26 の不具合修正リリース

## 0.26 (NG)

 (不具合が含まれます。0.27 以降をお使いください)

 * setActionVariables($params) : ActionScript変数を初期化する機能
   *  http://faces.jp/2008/08/flash_1.html
 * replacePNGData に透明度付きPNGを渡した際に、意図しない色が透明になる事がある不具合を修正。
   * tRNS から透明度情報を読む際に、１つ大目にカン違いしていて余計に１色分透明にしていました。

## 0.25

 * replaceJpegData に GIF を渡すとPHPごと落ちる事がある不具合を

## 0.24

 * getShapeIdListByBitmapRef($image_id) : image_id を指す Shapeタグ一覧取得
 * getBitmapSize($image_id) : image_id に対応する画像の縦横サイズを得る
 * replacePNGdata で JPEGタグの image_id を指定した時にたまにPHPごと落ちる不具合の修正

### その他
 * php -i で SWF Editor のバージョンを確認できるようにしました。(今までなくて済みません)

詳細はこちらをご覧ください。↓
 * http://d.hatena.ne.jp/yoya/20101101/swfed

## 0.23

 * サイズの異なる画像で入れ替えた場合に枠に合わない問題に、(JPEG に加えて) GIF, PNG にも対応しました。
 * replaceJPEGData, replaceGIFData, replacePNGdata の3つで有効な、setShapeAdjustMode メソッドを実装しました。

使い方は、0.22 の(JPEG のみ有効だった)adjustShapeBitmap と同じです。

尚、adjustShapeBitmap メソッドは削除しました。(名前が分かりにくいので、setShapeAdjustMode に変更)

詳細はこちらをご覧ください。↓
 * http://d.hatena.ne.jp/yoya/20101027/swfed

## 0.22 (NG)

(adjustShapeBitmap は setShapeAdjustMode に改名しました。0.23 以降をお使い下さい)

サイズの異なる画像で入れ替えた場合に
枠と合わず表示が変になる問題への対応です。

 * applyShapeRectFactor がまともに動作するようになりました
 * applyShapeMatrixFactor のメモリリークを修正しました。

adjustShapeBitmap を実装しました。(replaceJPEGData のみ対応)
 * 以下の３つの選択肢があります。
 * SWFEditor::SHAPE_BITMAP_RECT_RESIZE
 * SWFEditor::SHAPE_BITMAP_MATRIX_RESCALE
 * SWFEditor::SHAPE_BITMAP_TYPE_TILLED

詳細はこちらをご覧ください。↓
 * http://d.hatena.ne.jp/yoya/20101027/swfed

## 0.21

### 新機能
 * applyShapeMatrixFactor メソッドを追加しました。
 * 画像の(枠内)スケール/回転/移動のツールです。
 * applyShapeRectFactor メソッドを追加しました (こちらはまだ実験的な機能です)
 * 画像の枠のスケール/移動のツールです 

### 不具合修正
 * bpp = 8 未満の GIF で入れ替えができない不具合を修正しました。
 * スレッドセーフを要求する環境でコンパイル出来ない問題を修正しました

### その他
 * swfInfo の表示を色々改良
 * swfInfo に DefineShape1,2,3 DefineMorphShape の詳細表示を追加
 * Lossless の処理を少し高速化 (恐らく効果は誤差範囲ですが…)

## 0.20

* method 名が global function としても見える不具合を修正しました。

## 0.19

 * getEditString で正しい長さの文字列を取得できない問題を修正しました (変数名より長い文字列だと途中で切れていました)
 *  libpng, giflib がリンクできない事のある不具合を対処しました
 *  getTagData を実装しました
 * swfInfo で DefineSprite の中身を表示させました
 *  print 表示の細かい変更を行いました (TWIPS からpixel に単位変更等)
 * エラーメッセージを幾つか改良しました

## 0.18
## 0.17
## 0.16
## 0.15
## 0.14
## 0.13
## 0.12
## 0.11
## 0.10 
## 0.09 
## 0.08

 * replacePNGData で 256 full に使った palette 画像で一色変わる不具合を修正。

## 0.07

 * replaceMLDData 実装。

## 0.06

 * getSoundData  実装。

## 0.05

 * swfInfo の dump 対象に DefineSound を追加

## 0.04

 * Lossless format=3 PNG 吸い出しのメモリリーク修正

## 0.03

 * Lossless format=3 を PNGとして吸い出す機能対応

## 0.02

 * Lossless format=5 を PNGとして吸い出す機能対応

## 0.01

 * sourceforge.jp での initial release

## 2008/07/23

 * tar ball で公開
 * DefineLossless format = 3 (palette)不具合修正

## 2008/07/22

 * DefineJPEG  の入れ替えで正しくない chunk の並びが入る不具合を修正。DefineJPEG2,3 対応時のデグレード
   * http://diary.awm.jp/~yoya/?20080722#200807220

## 2008/06/03

 * DoAction の対応コード追加
   * http://diary.awm.jp/~yoya/?20080603#200806030

## 2008/05/14

 * replaceJpegData  の DefineJPEG3(alpha データ)対応。
   * http://diary.awm.jp/~yoya/?20080514#200805140

## 2008/04/13

 * getJpegData で抽出した画像がビューアで表示出来ない不具合を修正
   * http://diary.awm.jp/~yoya/?20080413#200804130

## 2008/04/11

 * getTagDetail
   * http://diary.awm.jp/~yoya/?20080411#200804110

## 2008/04/07

 * DefineEditText dump 対応
   * http://diary.awm.jp/~yoya/?20080407#200804070
 
## 2008/04/02

 * DefineJPEG2, DefineJPEG3 dump 対応
   * http://diary.awm.jp/~yoya/?20080402#200804020

## 2008/04/01

 * CWS 対応
   * http://diary.awm.jp/~yoya/?20080401#200804010

## 2008/03/31

 * initial release 〜 dump と JPEG画像入れ替え (DefineJPEG のみ, 2,3 未対応)
   *  http://diary.awm.jp/~yoya/?20080331#200803311