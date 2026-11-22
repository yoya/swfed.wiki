 * class [[SWFEditor]] function applyShapeRectFactor(int $shape_id, float $scale_x, float $scale_y, int $trans_x, int $trans_y): bool

# 説明

シェイプの輪郭（線と領域）と、シェイプの外接矩形を、拡大縮小して移動します。

拡大縮小は、外接矩形の左上の角を基準にします。そのあと、（`$trans_x`、`$trans_y`）ピクセル移動します。

塗りの変換行列は変わりません。塗りも一緒に変えるなら、[[SWFEditor.applyShapeMatrixFactor]] も呼びます。

# 引数

 * int $shape_id: シェイプのキャラクター ID
 * float $scale_x, float $scale_y: 横・縦の倍率（1.0 で変化なし）
 * int $trans_x, int $trans_y: 移動量（ピクセル）

# 戻り値

 * bool: 成功すると `true`
 * `false`（何も変更しません）: その ID の DefineShape / 2 / 3 / 4 が無い / 拡大した線が、1 本の線として表せる長さ（±65535 twip）を超える / 結果が SWF の値の範囲（31 ビット）に収まらない。倍率が有限の数でない場合と、移動量が ±53687091 ピクセルを超える場合は、`E_WARNING` も出します

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
ob_start(); $swf->printTagData($swf->getShapeData(2)); $info = ob_get_clean();
echo strtok(strstr($info, 'rect='), "\n"), "\n";

var_dump($swf->applyShapeRectFactor(2, 0.5, 0.5, 0, 0));       // 半分の大きさにする
ob_start(); $swf->printTagData($swf->getShapeData(2)); $info = ob_get_clean();
echo strtok(strstr($info, 'rect='), "\n"), "\n";

var_dump($swf->applyShapeRectFactor(2, 1000, 1000, 0, 0));     // 線が長くなりすぎる
```

# 実行結果

```
rect=(0, 31)-(239, 210) (f_size=14)
bool(true)
rect=(0, 31)-(119, 120) (f_size=13)
bool(false)
```

# 備考

 * ビットマップを入れ替えるときに、輪郭を新しい画像の大きさに合わせるなら、[[SWFEditor.setShapeAdjustMode]] の `SHAPE_BITMAP_RECT_RESIZE` が使えます。
 * DefineMorphShape / 2 は対象外です（`false`）。
 * コマンドラインのサンプル: `sample/swfapplyshaperect.php`

# 関連

 * [[SWFEditor.applyShapeMatrixFactor]]
 * [[SWFEditor.setShapeAdjustMode]]
