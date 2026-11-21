 * class [[SWFEditor]] function swfInfo(): bool

# 説明

SWF のヘッダと、すべてのタグの解析結果を、読みやすい形で表示します。SWF の中に何が入っているか（画像やシェイプの ID、インスタンス名、テキストの変数名など）を調べるのに使います。

表示は PHP の出力（`echo` と同じ）を通るので、`ob_start()` で文字列として受け取れます。

# 引数

 * (無し)

# 戻り値

 * bool: 常に `true`

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
$swf->swfInfo();
```

# 実行結果

```
magic=FWS  version=4  file_length=156
 rect=(0, 0)-(240, 240) (f_size=14)
frame_rate=10.0  frame_count=1
[0] tag=SetBackgroundColor(9)  length=3
[1] tag=DoAction(12)  length=28
    action_record =
        action list:
        Push Data(String)textvar
        Push Data(String)inputvar
        Get Variable
        Set Variable
        End
[2] tag=DefineFont2(48)  length=25
[3] tag=DefineEditText(37)  length=45
    edit_id=2
        rect=(-2, -2)-(164, 37) (f_size=13)
    text=1 wwrap=1 multi=1 pass=0 ro=1 col=1 maxlen=0 font=1
    font_class=0 auto_size=0 was_static=0
    layout=1 no_sel=0 border=0
    font_id=1 font_height=28  color=#0066cc(ff)
    align=0 (left,right)_margine=(0,0) indent=0 leading=40
    variable_name=textvar
    initial_text=ABCDEFG
[4] tag=PlaceObject2(26)  length=9
    (clipact,clipdepth,name,ratio,coltrans,mat,cid,move)=(0,0,0,0,0,1,1,0)
    character_id=2
    (has_scale=no)  (has_rotate=no)
    translate=(30.95,71.25):bits=12
[5] tag=ShowFrame(1)
[6] tag=End(0)
```

# 備考

 * 表示の書式は、バージョンによって変わることがあります。プログラムから値を使うなら、[[SWFEditor.getTagList]] と [[SWFEditor.getTagDetail]] を使ってください。
 * スプライト（DefineSprite）の中のタグも、字下げして表示します。
 * 解析できないタグがあっても止まりません。エラーメッセージは [[SWFEditor.getLastError]] と、`swfed.error_output` の出力先に出ます。
 * コマンドラインからは `php sample/swfdump.php input.swf` で同じ表示が得られます。

# 関連

 * [[SWFEditor.getTagList]]
 * [[SWFEditor.getTagDetail]]
 * [[SWFEditor.printTagData]]
