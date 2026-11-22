 * class [[SWFEditor]] function applyShapeMatrixFactor(int $shape_id, float $scale_x, float $scale_y, float $rotate_rad, int $trans_x, int $trans_y): bool

# 説明

シェイプの「塗り」の変換行列を書き換えます。対象は、そのシェイプの中のビットマップ塗りとグラデーション塗りの、すべての行列です。

拡大縮小（`$scale_x`、`$scale_y`）、回転（`$rotate_rad` ラジアン）、移動（`$trans_x`、`$trans_y` ピクセル）の順に適用します。

シェイプの輪郭（形と大きさ）は変わりません。輪郭の中で、画像やグラデーションの見え方だけが変わります。

# 引数

 * int $shape_id: シェイプのキャラクター ID
 * float $scale_x, float $scale_y: 横・縦の倍率（1.0 で変化なし）
 * float $rotate_rad: 回転角（ラジアン。0 で回転なし）
 * int $trans_x, int $trans_y: 移動量（ピクセル）

# 戻り値

 * bool: 成功すると `true`
 * `false`: その ID の DefineShape / 2 / 3 / 4 が無い（DefineMorphShape / 2 は対象外）
 * `false`（何も変更しません）: 結果が SWF の値の範囲（31 ビット）に収まらない。倍率や回転が有限の数でない場合と、移動量が ±53687091 ピクセルを超える場合は、`E_WARNING` も出します

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
$before = $swf->getShapeData(2);
// 塗りを 0.5 倍にして、右に 10 ピクセルずらす
var_dump($swf->applyShapeMatrixFactor(2, 0.5, 0.5, 0, 10, 0));
var_dump($swf->getShapeData(2) !== $before);
var_dump($swf->applyShapeMatrixFactor(100, 1, 1, 0, 0, 0));   // そんなシェイプは無い
```

# 実行結果

```
bool(true)
bool(true)
bool(false)
```

# 備考

 * ビットマップを入れ替えるときに、塗りの倍率を自動で合わせるなら、[[SWFEditor.setShapeAdjustMode]] の `SHAPE_BITMAP_MATRIX_RESCALE` が使えます。
 * 単色の塗りには、何もしません。
 * コマンドラインのサンプル: `sample/swfapplyshapematrix.php`

# 関連

 * [[SWFEditor.applyShapeRectFactor]]
 * [[SWFEditor.setShapeAdjustMode]]
