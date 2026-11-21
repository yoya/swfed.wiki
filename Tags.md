# タグごとの対応状況

SWF のタグを、swfed がどう扱うかの一覧です（v2.2）。番号は、タグの種類を表す番号（[[SWFEditor.getTagList]] の `code`）です。

どのタグも、swfed が触らなければ、読み込んだときのバイト列のまま出力されます。swfed が知らない種類のタグ（ActionScript 3 の DoABC、動画、新しいフォントのタグなど）も、そのまま通ります。

## 中身を解析して、編集できるタグ

| 番号 | タグ | 対応するメソッド |
|---|---|---|
| 6 | DefineBitsJPEG（DefineBits） | [getJpegData](SWFEditor.getJpegData)、[replaceBitmapData](SWFEditor.replaceBitmapData) ほか画像のメソッド、[getBitmapSize](SWFEditor.getBitmapSize) |
| 21 | DefineBitsJPEG2 | 同上 |
| 35 | DefineBitsJPEG3 | 同上、[getJpegAlpha](SWFEditor.getJpegAlpha) |
| 90 | DefineBitsJPEG4 | 同上（置換でアルファを付けたときは、DeblockParam を引き継ぐ） |
| 8 | JPEGTables | DefineBitsJPEG の取り出し・ムービークリップの置換で使う |
| 20 | DefineBitsLossless | [getPNGData](SWFEditor.getPNGData)、[replaceBitmapData](SWFEditor.replaceBitmapData) ほか画像のメソッド、[getBitmapSize](SWFEditor.getBitmapSize) |
| 36 | DefineBitsLossless2 | 同上 |
| 2 | DefineShape | [getShapeData](SWFEditor.getShapeData)、[replaceShapeData](SWFEditor.replaceShapeData)、[applyShapeMatrixFactor](SWFEditor.applyShapeMatrixFactor)、[applyShapeRectFactor](SWFEditor.applyShapeRectFactor)、ビットマップ置換時の自動調整（[setShapeAdjustMode](SWFEditor.setShapeAdjustMode)） |
| 22 | DefineShape2 | 同上 |
| 32 | DefineShape3 | 同上 |
| 83 | DefineShape4 | 同上 |
| 46 | DefineMorphShape | [getShapeData](SWFEditor.getShapeData)、[replaceShapeData](SWFEditor.replaceShapeData)（拡大縮小と自動調整は対象外） |
| 84 | DefineMorphShape2 | 同上 |
| 37 | DefineEditText | [getEditString](SWFEditor.getEditString)、[replaceEditString](SWFEditor.replaceEditString) |
| 12 | DoAction | [setActionVariables](SWFEditor.setActionVariables)、[replaceActionStrings](SWFEditor.replaceActionStrings)、[getActionData](SWFEditor.getActionData) |
| 59 | DoInitAction | [replaceActionStrings](SWFEditor.replaceActionStrings)、[getActionData](SWFEditor.getActionData) |
| 7 | DefineButton | [replaceActionStrings](SWFEditor.replaceActionStrings)（ボタンのアクション） |
| 34 | DefineButton2 | 同上 |
| 4 | PlaceObject | 配置の情報（[getTagDetail](SWFEditor.getTagDetail)） |
| 26 | PlaceObject2 | 同上、インスタンス名（[replaceMovieClip](SWFEditor.replaceMovieClip)）、クリップアクション（[replaceActionStrings](SWFEditor.replaceActionStrings)） |
| 39 | DefineSprite | [replaceMovieClip](SWFEditor.replaceMovieClip)、[removeTag](SWFEditor.removeTag)（中のタグ）、[replaceActionStrings](SWFEditor.replaceActionStrings)（中のアクション） |
| 14 | DefineSound | [getSoundData](SWFEditor.getSoundData)、[replaceMLDData](SWFEditor.replaceMLDData) |

 * これらは、[[SWFEditor.swfInfo]] で中身が表示され、[[SWFEditor.rebuild]] で組み立て直されます。
 * [[SWFEditor.getTagDetail]] が値を返すのは、このうち、JPEGTables とボタン（7、34）を除いたものです。

## 中身は解析しないが、必要な部分だけ読み書きするタグ

| 番号 | タグ | 扱い |
|---|---|---|
| 70 | PlaceObject3 | キャラクター ID とインスタンス名を読む（[replaceMovieClip](SWFEditor.replaceMovieClip)、[purgeUselessContents](SWFEditor.purgeUselessContents)）。クリップアクションの文字列を置き換える（[replaceActionStrings](SWFEditor.replaceActionStrings)） |
| 56 | ExportAssets | 書き出されている ID を読む（[purgeUselessContents](SWFEditor.purgeUselessContents)、[replaceMovieClip](SWFEditor.replaceMovieClip)） |
| 76 | SymbolClass | 同上（purgeUselessContents） |
| 10、48、75、91 | DefineFont、DefineFont2、DefineFont3、DefineFont4 | キャラクター ID だけ（ムービークリップの置換での ID の振り直し） |
| 11、33 | DefineText、DefineText2 | キャラクター ID と、参照しているフォントの ID（同上） |
| 13、62、73、88 | DefineFontInfo、DefineFontInfo2、DefineFontAlignZones、DefineFontName | 参照しているフォントの ID（同上） |
| 17、23 | DefineButtonSound、DefineButtonCxform | 参照しているボタン・サウンドの ID（同上） |
| 60、61 | DefineVideoStream、VideoFrame | キャラクター ID、参照している ID（同上） |
| 74、78 | CSMTextSettings、DefineScalingGrid | 参照している ID（同上） |
| 87 | DefineBinaryData | キャラクター ID（同上） |
| 3、5、15 | FreeCharacter、RemoveObject、StartSound | 参照している ID（同上） |

## 名前を表示するだけのタグ

[[SWFEditor.getTagList]] の `tagName` と、[[SWFEditor.swfInfo]] の表示に、名前が出ます。中身は読みません。

0 End、1 ShowFrame、9 SetBackgroundColor、18 SoundStreamHead、19 SoundStreamBlock、24 Protect、28 RemoveObject2、43 FrameLabel、69 FileAttributes、777 Reflex

上の 2 つの表のタグにも名前が付きますが、次のものは v2.2 では名前が付きません: DefineButtonCxform (23)、DefineVideoStream (60)、VideoFrame (61)、DefineFontInfo2 (62)、PlaceObject3 (70)、SymbolClass (76)、DefineScalingGrid (78)、DefineBinaryData (87)、DefineFont4 (91)。ExportAssets (56) は `Export` という名前で出ます。

名前の付かないタグは、`tagName` のキーが無く、swfInfo では `Unknown` と表示されます。

## スプライトの中のタグ

スプライト（DefineSprite）の中には、制御タグ（PlaceObject2、ShowFrame、DoAction など）が入っています。

 * [[SWFEditor.swfInfo]] は、中のタグも表示します。
 * [[SWFEditor.replaceActionStrings]] は、中の DoAction・PlaceObject2 / 3 のクリップアクションも対象にします。
 * [[SWFEditor.removeTag]] は、第 2 引数で、中のタグを削除できます。
 * タグインデックスやキャラクター ID で指定するメソッドは、最上位のタグだけを対象にします。

## ムービークリップの置換での振り分け

[[SWFEditor.replaceMovieClip]] は、入れる側の SWF のタグを、次のように振り分けます。

| 扱い | タグ |
|---|---|
| スプライトの前に挿入（定義） | 2 DefineShape、6 DefineBitsJPEG、7 DefineButton、10 DefineFont、11 DefineText、13 DefineFontInfo、14 DefineSound、17 DefineButtonSound、20 DefineBitsLossless、21 DefineBitsJPEG2、22 DefineShape2、23 DefineButtonCxform、32 DefineShape3、33 DefineText2、34 DefineButton2、35 DefineBitsJPEG3、36 DefineBitsLossless2、37 DefineEditText、39 DefineSprite、46 DefineMorphShape、48 DefineFont2、56 ExportAssets、59 DoInitAction、60 DefineVideoStream、62 DefineFontInfo2、73 DefineFontAlignZones、74 CSMTextSettings、75 DefineFont3、78 DefineScalingGrid、83 DefineShape4、84 DefineMorphShape2、87 DefineBinaryData、88 DefineFontName、90 DefineBitsJPEG4、91 DefineFont4 |
| スプライトの中に入れる（制御） | 0 End、1 ShowFrame、3 FreeCharacter、4 PlaceObject、5 RemoveObject、12 DoAction、15 StartSound、18 SoundStreamHead、19 SoundStreamBlock、26 PlaceObject2、28 RemoveObject2、43 FrameLabel、45 SoundStreamHead2、61 VideoFrame、66 SetTabIndex、70 PlaceObject3、89 StartSound2 |
| 捨てる（ムービー単位） | 8 JPEGTables（DefineBitsJPEG に組み込む）、9 SetBackgroundColor、24 Protect、41 ProductInfo、58 EnableDebugger、63 DebugID、64 EnableDebugger2、65 ScriptLimits、69 FileAttributes、77 Metadata、86 DefineSceneAndFrameLabelData、93 EnableTelemetry、777 Reflex |
| 置換を失敗にする | 上のどれでもないタグ（57 ImportAssets、71 ImportAssets2、76 SymbolClass、82 DoABC、swfed が知らないタグなど） |

## 関連

 * [[SWFEditor]]（メソッド一覧）
 * [[Internals]]
 * [[SWF]]（SWF フォーマットの資料）
