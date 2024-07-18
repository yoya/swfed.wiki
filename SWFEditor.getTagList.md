 * class [[SWFEditor]] function getTagList() 

# 説明

SWF バイナリ中のタグ一覧を取得します。

# 引数

 * 無し

# 戻り値

 * array($tag[, $tag2[, $tag3, ...]]); (or boolean false:失敗) 

# 使用例

```php:
<?php
$swf = new SWFEditor();
$swf->input($swfdata);
foreach ($swf->getTagList() as $seqno => $tagInfo) {
    var_dump($tagInfo);
}
```

# 備考

 * 戻り値のタグ情報にはタグコードと長さ位の情報しか入っていません。
 * もう少し細かい情報を知りたい場合は、getTagDetail をご利用下さい。

# 関連

 * [[SWFEditor.getTagDetail]]
 * [[SWFEditor.getTagData]]

