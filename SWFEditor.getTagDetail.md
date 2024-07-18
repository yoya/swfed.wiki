 * class [[SWFEditor]] function getTagDetail($seqno) 

# 説明

SWF タグの少し細かい情報を取得します。

# 引数

 * int $seqno (SWF 中の何番目の tag か。0 数えで)

# 戻り値

 * mixed (...); (or boolean false:失敗) 

# 使用例

```php:
$swf = new SWFEditor();
$swf->input($swfdata);
foreach ($swf->getTagList() as $seqno => $tagInfo) {
    var_dump($tagInfo);
    if (empty($tagInfo['detail']) === false) {
        var_dump($swf->getTagDetail($seqno));
    }
}
```

# 備考

 * (Sprite タグ中のタグは指定できません)

= 関連 =

 * [[SWFEditor.getTagList]]
 * [[SWFEditor.getTagData]]
