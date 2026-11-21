 * class [[SWFEditor]] function getTagList(): array

# 説明

SWF の最上位のタグの一覧を返します。ファイルに並んでいる順に、タグ 1 個につき 1 つの連想配列が入っています。配列の添字が、そのタグの「タグインデックス」です。

| キー | 型 | 意味 |
|---|---|---|
| `code` | int | タグの種類を表す番号 |
| `tag` | int | `code` と同じ（古い名前） |
| `tagName` | string | タグの名前。swfed が知らない種類のタグには、このキーがありません |
| `length` | int | タグヘッダを除いた、タグ本体のバイト数 |
| `detail` | bool | [[SWFEditor.getTagDetail]] で詳細を取れるタグなら `true`。取れないタグには、このキーがありません |

# 引数

 * (無し)

# 戻り値

 * array: タグごとの連想配列の配列。何も読み込んでいなければ、空の配列

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
foreach ($swf->getTagList() as $index => $tag) {
    printf("[%d] %s(%d) length=%d%s\n", $index, $tag['tagName'] ?? 'Unknown', $tag['code'],
           $tag['length'], isset($tag['detail']) ? ' detail' : '');
}
```

# 実行結果

```
[0] SetBackgroundColor(9) length=3
[1] DoAction(12) length=28 detail
[2] DefineFont2(48) length=25
[3] DefineEditText(37) length=45 detail
[4] PlaceObject2(26) length=9 detail
[5] ShowFrame(1) length=0
[6] End(0) length=0
```

# 備考

 * スプライト（DefineSprite）の中のタグは、一覧に入りません。スプライト全体で 1 つのタグです。
 * タグを削除・挿入するメソッド（[[SWFEditor.removeTag]]、[[SWFEditor.setActionVariables]]、[[SWFEditor.replaceMovieClip]]、[[SWFEditor.purgeUselessContents]]）を呼ぶと、タグインデックスはずれます。そのあとは、一覧を取り直してください。
 * 編集したタグの `length` は、組み立て直したあとの長さです。

# 関連

 * [[SWFEditor.getTagDetail]]
 * [[SWFEditor.getTagData]]
 * [[SWFEditor.swfInfo]]
 * [[Tags]]
 * [[Basics]]
