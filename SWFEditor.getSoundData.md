 * class [[SWFEditor]] function getSoundData(int $sound_id): string|false

# 説明

サウンド（DefineSound タグ）のデータを取り出します。

返すのは、タグの中の音声データの部分（フォーマットやサンプル数のフィールドより後ろ）を、そのまま取り出したものです。形式の変換はしません。MP3 の場合は、先頭の 2 バイトが SeekSamples というフィールドで、その後ろが MP3 のフレームです。

# 引数

 * int $sound_id: サウンドのキャラクター ID

# 戻り値

 * string: 音声データ
 * `false`: その ID の DefineSound が無い

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('sound.swf'));   // DefineSound を持つ SWF
echo json_encode($swf->getTagDetail(1)), "\n";
$data = $swf->getSoundData(1);
echo strlen($data), " bytes: ", bin2hex(substr($data, 0, 6)), "...\n";
var_dump($swf->getSoundData(2));
```

# 実行結果

```
{"sound_id":1,"format":2,"rate":1,"is_16bits":1,"is_stereo":0,"sound_samples_count":1152,"sound_data_len":34}
34 bytes: 0000fffb9000...
bool(false)
```

# 備考

 * フォーマット（`format`: 0 = 非圧縮、1 = ADPCM、2 = MP3、3 = 非圧縮リトルエンディアン、15 = デバイスサウンド など）とレートは、[[SWFEditor.getTagDetail]] で調べます。
 * ストリーミングサウンド（SoundStreamHead / SoundStreamBlock）は対象外です。
 * コマンドラインのサンプル: `sample/swfgetsounddata.php`

# 関連

 * [[SWFEditor.replaceMLDData]]
 * [[SWFEditor.getTagDetail]]
