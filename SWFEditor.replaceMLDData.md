 * class [[SWFEditor]] function replaceMLDData(int $sound_id, string $mlddata): bool

# 説明

サウンド（DefineSound タグ）のデータを、MLD（i モードのメロディ）などの「デバイスサウンド」のデータで置き換えます。Flash Lite 1.x で、端末の音源を鳴らすためのものです。

データを入れ替えるのと同時に、タグのフィールドを、デバイスサウンド用の値にします（フォーマット 15、レート 0、8 ビット、モノラル、サンプル数 0）。

# 引数

 * int $sound_id: サウンドのキャラクター ID
 * string $mlddata: MLD（または SMAF などのデバイスサウンド）のデータ

# 戻り値

 * bool: 成功すると `true`
 * `false`: その ID の DefineSound が無い

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('sound.swf'));
echo json_encode($swf->getTagDetail(1)), "\n";
var_dump($swf->replaceMLDData(1, file_get_contents('sound.mld')));
echo json_encode($swf->getTagDetail(1)), "\n";
```

# 実行結果

```
{"sound_id":1,"format":2,"rate":1,"is_16bits":1,"is_stereo":0,"sound_samples_count":1152,"sound_data_len":34}
bool(true)
{"sound_id":1,"format":15,"rate":0,"is_16bits":0,"is_stereo":0,"sound_samples_count":0,"sound_data_len":24}
```

# 備考

 * データの中身は検査しません。端末が再生できる形式のデータを渡してください。
 * MP3 など、ふつうの音声データへの入れ替えには対応していません。
 * コマンドラインのサンプル: `sample/swfreplacemlddata.php`

# 関連

 * [[SWFEditor.getSoundData]]
 * [[SWFEditor.getTagDetail]]
