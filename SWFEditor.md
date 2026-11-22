class SWFEditor

swfed が提供する、ただ 1 つのクラスです。メソッド名をクリックすると、説明のページに移ります。

各ページの「使用例」は、実際に動かして確かめたものです（「実行結果」は、v2.3 での出力です。[[SWFEditor.getSoundData]] と [[SWFEditor.replaceMLDData]] は v2.2 での出力です）。使っているファイル（`negimiku.swf`、`colorformat.swf`、`textvar.swf`、`saitama.swf`、`5.jpg`、`negimiku001.png`、`inasahama.gif`）は、リポジトリの `src/tests/` にあります。

先に [[Basics]] を読むと、引数の「タグインデックス」と「キャラクター ID」の違いが分かります。

# 生成

```php
$swf = new SWFEditor();
```

 * 引数はありません。空の（何も読み込んでいない）エディタができます。
 * `clone $swf` で、読み込んだ SWF と設定を含めた、独立したコピーを作れます。
 * `serialize()` はできません（例外になります）。保存するなら、[output](SWFEditor.output) の結果を保存してください。

# 入出力

 * function [input](SWFEditor.input)(string $swfdata): bool
 * function [output](SWFEditor.output)(): string|false

# 解析・ダンプ

 * function [swfInfo](SWFEditor.swfInfo)(): bool
 * function [getTagList](SWFEditor.getTagList)(): array
 * function [getTagDetail](SWFEditor.getTagDetail)(int $index): array|false
 * function [printTagData](SWFEditor.printTagData)(string $tagdata): bool

# ヘッダ

 * function [getHeaderInfo](SWFEditor.getHeaderInfo)(): array
 * function [setHeaderInfo](SWFEditor.setHeaderInfo)(array $header_info): bool

# タグ

 * function [getTagData](SWFEditor.getTagData)(int $index): string|false
 * function [replaceTagData](SWFEditor.replaceTagData)(int $index, string $tagdata): bool
 * function [getTagDataByCID](SWFEditor.getTagDataByCID)(int $cid): string|false
 * function [replaceTagDataByCID](SWFEditor.replaceTagDataByCID)(int $cid, string $tagdata): bool
 * function [getTagContentsByCID](SWFEditor.getTagContentsByCID)(int $cid): string|false
 * function [replaceTagContentsByCID](SWFEditor.replaceTagContentsByCID)(int $cid, string $contents): bool
 * function [removeTag](SWFEditor.removeTag)(int $index, ?int $index_in_sprite = null): bool
 * function [isShapeTagData](SWFEditor.isShapeTagData)(string $tagdata): bool
 * function [isBitmapTagData](SWFEditor.isBitmapTagData)(string $tagdata): bool

# 画像（ビットマップ）

 * function [replaceBitmapData](SWFEditor.replaceBitmapData)(int|array $target, string $bitmapdata [, ?string $alphadata [, bool|array $options]]): bool
 * function [getBitmapSize](SWFEditor.getBitmapSize)(int $bitmap_id): array|false
 * function [getJpegData](SWFEditor.getJpegData)(int $image_id): string|false
 * function [getJpegAlpha](SWFEditor.getJpegAlpha)(int $image_id): string|false
 * function [replaceJpegData](SWFEditor.replaceJpegData)(int $image_id, string $jpegdata [, string $alphadata]): bool
 * function [getPNGData](SWFEditor.getPNGData)(int $image_id): string|false
 * function [replacePNGData](SWFEditor.replacePNGData)(int $image_id, string $pngdata [, array $options]): bool
 * function [replaceGIFData](SWFEditor.replaceGIFData)(int $image_id, string $gifdata): bool
 * function [convertBitmapDataToJpegTag](SWFEditor.convertBitmapDataToJpegTag)(): bool

# シェイプ

 * function [getShapeData](SWFEditor.getShapeData)(int $shape_id): string|false
 * function [replaceShapeData](SWFEditor.replaceShapeData)(int $shape_id, string $shapedata): bool
 * function [applyShapeMatrixFactor](SWFEditor.applyShapeMatrixFactor)(int $shape_id, float $scale_x, float $scale_y, float $rotate_rad, int $trans_x, int $trans_y): bool
 * function [applyShapeRectFactor](SWFEditor.applyShapeRectFactor)(int $shape_id, float $scale_x, float $scale_y, int $trans_x, int $trans_y): bool
 * function [setShapeAdjustMode](SWFEditor.setShapeAdjustMode)(int $mode): bool
 * function [getShapeIdListByBitmapRef](SWFEditor.getShapeIdListByBitmapRef)(int $bitmap_id): array

# テキスト

 * function [getEditString](SWFEditor.getEditString)(string $name): string|null|false
 * function [replaceEditString](SWFEditor.replaceEditString)(string $name, string $text): bool

# サウンド

 * function [getSoundData](SWFEditor.getSoundData)(int $sound_id): string|false
 * function [replaceMLDData](SWFEditor.replaceMLDData)(int $sound_id, string $mlddata): bool

# アクション（ActionScript 1 / 2）

 * function [setActionVariables](SWFEditor.setActionVariables)(array $vars): bool
 * function [replaceActionStrings](SWFEditor.replaceActionStrings)(array $map): bool
 * function [getActionData](SWFEditor.getActionData)(int $index): string|false
 * function [disasmActionData](SWFEditor.disasmActionData)(string $actiondata): bool

# ムービークリップ（スプライト）

 * function [replaceMovieClip](SWFEditor.replaceMovieClip)(string $target, string $swfdata [, bool $unused_cid_purge]): bool

# その他

 * function [setCompressLevel](SWFEditor.setCompressLevel)(int $level): bool
 * function [rebuild](SWFEditor.rebuild)(): bool
 * function [purgeUselessContents](SWFEditor.purgeUselessContents)(): bool
 * static function [getLastError](SWFEditor.getLastError)(): ?string
 * function _destroy_and_exit(): bool （互換のために残っているだけで、何もしません）

# 定数

[setShapeAdjustMode](SWFEditor.setShapeAdjustMode) に渡します。

| 定数 | 値 |
|---|---|
| `SWFEditor::SHAPE_BITMAP_NONE` | 0 |
| `SWFEditor::SHAPE_BITMAP_MATRIX_RESCALE` | 1 |
| `SWFEditor::SHAPE_BITMAP_RECT_RESIZE` | 2 |
| `SWFEditor::SHAPE_BITMAP_TYPE_TILLED` | 4 |

# 引数の名前について

PHP の関数定義（スタブ）での引数の名前は、この wiki の説明用の名前と違うものがあります（たとえば、ビットマップやサウンドの ID の引数が `$index`）。名前付き引数で呼ぶ場合は、`php --rc SWFEditor` で実際の名前を確かめてください。
