# 内部のしくみ

swfed のソースコードを読む・直す人のための説明です（v2.3）。使うだけなら、読む必要はありません。

## 全体の構成

```
PHP のスクリプト
    │  new SWFEditor / $swf->input() ...
    ▼
php_swfed.c           PHP との橋渡し（引数の検査、戻り値、ini、エラーの受け渡し）
    │  swf_object_*()
    ▼
swf_object.c          SWF 全体（ヘッダ + タグのリスト）に対する操作
    │  swf_tag_*()
    ▼
swf_tag.c             タグ 1 個に対する共通の操作（切り出し、書き出し、種類ごとの処理の呼び分け）
    │  detail handler
    ▼
swf_tag_*.c           タグの種類ごとの解析・組み立て（shape, jpeg, lossless, edit, action, sprite, place, button, sound）
    │
    ▼
bitstream.c ほか      ビット単位の読み書き、SWF の基本的な構造体（RECT, MATRIX, 色 ...）、画像の変換
```

`php_swfed.c` より下（`swf_*.c`、`bitstream.c` など）は、PHP に依存しない C のライブラリです。libc と zlib（と、任意で libpng・giflib・liblzma）だけを使います。

## ソースファイル

`src/` の下にあります。

| ファイル | 内容 |
|---|---|
| `php_swfed.c`、`php_swfed.h` | PHP 拡張の本体。`SWFEditor` クラスの全メソッド、ini、モジュールの初期化 |
| `php_swfed.stub.php` | メソッドの定義（引数と戻り値の型）。ここから arginfo を生成する |
| `php_swfed_arginfo.h`、`php_swfed_legacy_arginfo.h` | 生成された arginfo（PHP 8 用 / PHP 7 用） |
| `swf_object.c` | SWF 全体の操作: input / output、タグの検索・置換・削除、ムービークリップの置換、不要な素材の削除、アクション文字列の置換の振り分け |
| `swf_header.c` | SWF のヘッダ（シグネチャ、バージョン、ファイル長、ステージの矩形、フレームレート、フレーム数） |
| `swf_tag.c` | タグの共通処理と、タグの種類の表（`swf_tag_info_table`） |
| `swf_tag_shape.c` と `swf_shape_*.c`、`swf_styles*.c`、`swf_fill_style*.c`、`swf_line_style*.c`、`swf_gradient*.c`、`swf_morph_shape_with_style.c` | シェイプ（DefineShape〜4、DefineMorphShape / 2）: スタイル、塗り、線、シェイプレコード |
| `swf_tag_jpeg.c`、`swf_jpeg.c`、`jpeg_segment.c` | JPEG のビットマップ（DefineBitsJPEG〜4、JPEGTables）。JPEG のセグメントの分解と並べ替え |
| `swf_tag_lossless.c`、`swf_png.c`、`swf_gif.c` | ロスレスのビットマップ（DefineBitsLossless / 2）と、PNG・GIF との変換 |
| `bitmap_util.c` | 画像の形式の判別、JPEG / PNG / GIF の大きさの読み取り |
| `swf_tag_edit.c` | テキストフィールド（DefineEditText） |
| `swf_tag_action.c`、`swf_action.c` | DoAction / DoInitAction と、ActionScript のバイトコード（解析、文字列の置換、分岐先の補正、逆アセンブル） |
| `swf_tag_sprite.c` | スプライト（DefineSprite）。中にタグのリストを持つ |
| `swf_tag_place.c` | PlaceObject / PlaceObject2、PlaceObject3 の必要な部分、クリップアクション |
| `swf_tag_button.c`、`swf_button_record.c`、`swf_button_condaction.c` | ボタン（DefineButton / DefineButton2） |
| `swf_tag_sound.c` | サウンド（DefineSound） |
| `swf_rect.c`、`swf_matrix.c`、`swf_cxform.c`、`swf_cxformwithalpha.c`、`swf_rgb.c`、`swf_rgba.c`、`swf_argb.c`、`swf_xrgb.c` | SWF の基本的な構造体（矩形、変換行列、色変換、色） |
| `bitstream.c` | ビット単位・バイト単位の読み書きをするバッファ |
| `trans_table.c` | キャラクター ID の対応表（ID の振り直し、使われている ID の記録） |
| `y_keyvalue.c` | キーと値の表（PHP の配列を、ライブラリに渡すため） |
| `swf_debug.c`、`swf_output.h` | ライブラリの出力（表示とエラーメッセージ）を、ハンドラに渡すしくみ |
| `swf_define.h` | 共通の定義（タグの種類を判定するマクロなど） |
| `config.m4`、`config-lib.m4`、`version-lib.m4`、`config.w32` | ビルドの設定（Unix / Windows） |
| `tests/*.phpt` | テスト |

## データ構造

SWF 1 つは、`swf_object_t` です。ヘッダと、タグの双方向リストを持ちます。

```c
typedef struct swf_object_ {
    swf_header_t header;              // シグネチャ（FWS / CWS / ZWS）、バージョン、ファイル長
    swf_header_movie_t header_movie;  // ステージの矩形、フレームレート、フレーム数
    swf_tag_t *tag_head, *tag_tail;   // タグのリスト
    unsigned shape_adjust_mode;       // setShapeAdjustMode()
    unsigned compress_level;          // setCompressLevel()
} swf_object_t;

typedef struct swf_tag_ {
    int code;                         // タグの種類
    unsigned long length;             // 本体の長さ
    int length_longformat;            // ヘッダが long 形式か
    unsigned char *data;              // 読み込んだままの本体（編集済みなら NULL）
    void *detail;                     // 解析した結果（解析していなければ NULL）
    struct swf_tag_ *prev, *next;
} swf_tag_t;
```

タグは、`data`（生のバイト列）と `detail`（解析結果）の 2 つを持てます。

| `data` | `detail` | 状態 | 出力するとき |
|---|---|---|---|
| あり | なし | 読み込んだまま | `data` をそのまま書く |
| あり | あり | 解析したが、変更していない（表示や検索のため） | `data` をそのまま書く |
| なし | あり | 編集済み | `detail` から組み立てる |

編集するメソッドは、`detail` を作って（まだ無ければ）書き換え、`data` を解放します。これが「編集したタグだけを組み立て直す」しくみです。

## タグの種類ごとの処理（detail handler）

タグの種類ごとの処理は、関数ポインタの表（`swf_tag_detail_handler_t`）にまとめてあります。

| 関数 | 役割 |
|---|---|
| `create` | 空の detail を作る |
| `input` | `data` を解析して、detail に入れる |
| `output` | detail から、タグの本体を組み立てる |
| `get_cid` / `replace_cid` | キャラクター ID を読む / 書き換える |
| `print` | swfInfo 用に表示する |
| `destroy` | detail を解放する |

`swf_tag.c` の `swf_tag_info_table` が、タグの番号・名前・handler を対応させています。新しい種類のタグに対応するには、handler を書いて、この表に足します。

`swf_tag_create_input_detail()` が、「detail が無ければ作って解析する」処理です。多くの操作は、最初にこれを呼びます。

## 処理の流れ

**input**（`swf_object_input()`）

 1. ヘッダを読む。`CWS` なら zlib、`ZWS` なら LZMA で、本体を展開する。
 1. タグを 1 つずつ切り出す（種類と長さを読み、本体を `data` にコピーする）。中身は解析しない。
 1. 全部成功したら、それまでのタグのリストと入れ替える（失敗したら、元のまま）。

**output**（`swf_object_output()`）

 1. ヘッダを書く。
 1. タグを順に書く（`swf_tag_build()`）。`data` があればそのまま、無ければ handler の `output` で組み立てる。
 1. ファイル長を書き直し、必要なら圧縮する。

**ビットマップの置換**（`swf_tag_replace_jpeg_data()` など）

作業用のタグで新しい detail を作り、変換が成功したときだけ、元のタグと入れ替えます。失敗しても、元のタグは変わりません。

**ムービークリップの置換**（`swf_object_replace_movieclip()`）

 1. インスタンス名から、スプライトのタグを探す。
 1. 入れる側の SWF を、別の `swf_object_t` として読む。
 1. 入れられないタグ・定義の無い参照が無いかを、先に確かめる。
 1. 元の SWF で使われている ID を `trans_table` に記録し、入れる側の定義タグに、ぶつからない ID を割り当てる。
 1. 定義タグはスプライトの前に、制御タグはスプライトの中に移す。その際、ID と、ID への参照を書き換える。

## 出力とエラーの受け渡し

ライブラリの中の `printf()` と `fprintf(stderr, ...)` は、マクロで `swf_printf()` / `swf_fprintf()` に置き換えられています（`swf_define.h`、`swf_output.h`）。これらは、`swf_set_output_handler()` で登録されたハンドラに、文字列を渡します。ハンドラが無ければ、ふつうに stdout / stderr に出ます。

`php_swfed.c` は、モジュールの初期化でハンドラを登録します。

 * 表示（swfInfo など）と、stderr・warning 向けのエラーメッセージは、いったんバッファにためて、メソッドがライブラリから戻ったあとで書き出します（`swfed_flush_pending()`）。ライブラリの処理の途中で PHP のコード（出力バッファのコールバック、エラーハンドラ）が動くと、その中から同じオブジェクトを書き換えられてしまうためです。
 * エラーメッセージは、同時に、getLastError 用にも保存します。

メソッドは `SWFED_METHOD()` マクロで定義されていて、「開始時に前回のエラーを消す」「終了時にたまった出力を書き出す」処理が、すべてのメソッドに入ります。

## PHP のオブジェクト

`SWFEditor` オブジェクトは、`swf_object_t` へのポインタを、オブジェクトの構造体の中に持っています（プロパティではありません）。

 * `create_object` で確保し、`free_obj` で解放します。
 * `clone` は、いったん output して、新しいオブジェクトに input します（`clone_obj`）。
 * `serialize()` は禁止しています。
 * メモリは `malloc()` / `free()` で管理します。PHP の `memory_limit` の対象にはなりません。

## テストと CI

 * `src/tests/*.phpt`（v2.3 で 132 個）。`make test` で実行します。
 * GitHub Actions（`.github/workflows/ci.yml`）: `.docker/` の Dockerfile で、PHP 7.2 / 8.0 / 8.3 / 8.4 / 8.5、UBSan、valgrind。
 * `.github/workflows/windows.yml`: Windows の PHP 8.3（NTS / TS）。

不具合を直すときは、それを再現するテストを足すようにしています。SWF を手で組み立てる小さな関数（`tag()`、`swf()`）を、テストの中に書く形が多いです。

## 関連

 * [[Tags]]（タグごとの対応状況）
 * [[SWF]]、[[SWF-JPEG]]（フォーマットの資料）
 * [[Policy]]（設計ポリシー）
