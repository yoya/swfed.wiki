 * class [[SWFEditor]] function replaceMovieClip(string $target, string $swfdata [, bool $unused_cid_purge]): bool

# 説明

ムービークリップ（スプライト）の中身を、別の SWF の内容で、まるごと置き換えます。

`$target` には、置き換えたいムービークリップのインスタンス名を渡します。そのインスタンス名で配置（PlaceObject2 / PlaceObject3）されているスプライト（DefineSprite）を探し、その中身を、`$swfdata` のメインタイムラインで置き換えます。入れ子のムービークリップは、`"parent/child"` のように `/` で区切って指定します。

`$swfdata` の各タグは、次のように振り分けられます。

 * **定義タグ**（シェイプ、ビットマップ、フォント、テキスト、サウンド、ボタン、スプライト、ExportAssets、DoInitAction など）: スプライトの前（最上位）に挿入します。キャラクター ID は、元の SWF の ID とぶつからないように振り直し、それを参照している側も合わせて書き換えます。
 * **制御タグ**（ShowFrame、PlaceObject / 2 / 3、RemoveObject / 2、DoAction、StartSound、SoundStreamHead / Block、FrameLabel、End など）: スプライトのタイムラインになります。フレーム数は、ShowFrame の数になります。
 * **ムービー単位のタグ**（SetBackgroundColor、FileAttributes、Metadata、Protect など）と、`$swfdata` のヘッダ（ステージの大きさ、フレームレート）: 捨てます。
 * `$swfdata` の JPEGTables は、それを使う DefineBitsJPEG タグに組み込みます（DefineBitsJPEG2 になります）。

# 引数

 * string $target: インスタンス名（入れ子は `/` 区切り）
 * string $swfdata: 中身にする SWF のバイナリデータ
 * bool $unused_cid_purge: `true` なら、置き換えのあとに [[SWFEditor.purgeUselessContents]] を実行する（省略時は `false`）

# 戻り値

 * bool: 成功すると `true`
 * `false`（元の SWF は変更しません）: `$target` のインスタンスが無い・スプライトでない / `$swfdata` を読めない / `$swfdata` に、スプライトへ入れられないタグがある（DoABC、SymbolClass、ImportAssets、swfed が知らない種類のタグ、スプライトの中のスプライト定義） / `$swfdata` のタグが、`$swfdata` に無いキャラクターを参照している

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('negimiku.swf'));
echo count($swf->getTagList()), " tags, ", json_encode($swf->getTagDetail(9)), "\n";

// インスタンス名 miku のムービークリップを、saitama.swf のアニメーションにする
var_dump($swf->replaceMovieClip('miku', file_get_contents('saitama.swf')));
foreach ($swf->getTagList() as $index => $tag) {
    if ($tag['code'] == 39) {
        echo count($swf->getTagList()), " tags, [$index] ", json_encode($swf->getTagDetail($index)), "\n";
    }
}
var_dump($swf->replaceMovieClip('no_such_instance', file_get_contents('saitama.swf')));
```

# 実行結果

```
13 tags, {"sprite_id":7,"frame_count":19}
bool(true)
15 tags, [11] {"sprite_id":7,"frame_count":40}
bool(false)
```

# 備考

 * 元のスプライトが使っていたシェイプやビットマップは、SWF に残ります。要らなければ、第 3 引数を `true` にするか、あとで [[SWFEditor.purgeUselessContents]] を呼んで削除します。
 * インスタンス名は、[[SWFEditor.getTagDetail]] の `name` や [[SWFEditor.swfInfo]] で調べられます。インスタンス名の付いていないムービークリップは指定できません。
 * 同じスプライトを複数の場所に配置している場合、そのすべての表示が変わります（スプライトの定義を書き換えるため）。
 * ステージの大きさやフレームレートは、元の SWF のものが使われます。`$swfdata` を作るときに合わせておいてください。
 * `$swfdata` の SWF バージョンは見ません。元の SWF より新しいバージョンの機能（タグ、ActionScript）を使っていると、正しく動かないことがあります。
 * 圧縮された `$swfdata` には、[[SWFEditor.input]] と同じく `swfed.max_uncompressed_size` の上限がかかります。
 * タグが増えるので、呼んだあとはタグインデックスがずれます。
 * コマンドラインのサンプル: `sample/swfreplacemovieclip.php`

# 関連

 * [[SWFEditor.purgeUselessContents]]
 * [[SWFEditor.getTagDetail]]
 * [[SWFEditor.swfInfo]]
 * [[Tags]]
