 * class [[SWFEditor]] function input(string $swfdata): bool

# 説明

SWF のバイナリデータを解析して、SWFEditor の中に取り込みます。それまでに読み込んでいた内容は、置き換えられます。

次の 3 つの形式を読めます。

| 先頭 3 バイト | 形式 | 備考 |
|---|---|---|
| `FWS` | 非圧縮 | |
| `CWS` | zlib 圧縮（SWF 6 以降） | |
| `ZWS` | LZMA 圧縮（SWF 13 以降） | liblzma 付きでビルドした場合だけ |

input は、SWF をタグ単位に切り分けるだけです。各タグの中身は、必要になったとき（そのタグを調べる・編集するメソッドを呼んだとき）に初めて解析します。

# 引数

 * string $swfdata: SWF のバイナリデータ

# 戻り値

 * bool: 成功すると `true`
 * 次の場合は `false` を返し、それまでに読み込んでいた内容はそのまま残ります。ヘッダを読めない / 先頭が `FWS`・`CWS`・`ZWS` でない / 展開に失敗した / 途中で切れたタグがある / ヘッダのファイル長より前でデータが終わっている

# 使用例

```php
<?php
$swf = new SWFEditor();
var_dump($swf->input(file_get_contents('negimiku.swf')));

// SWF でないデータ
var_dump($swf->input('This is not a SWF.'));
echo SWFEditor::getLastError(), "\n";

// 失敗しても、前に読み込んだ内容は残っている
echo count($swf->getTagList()), " tags\n";
```

# 実行結果

```
bool(true)
bool(false)
swf_object_input: unknown magic Thi
13 tags
```

# 備考

 * 最後の `End` タグが無いことだけは、エラーにしません。
 * 圧縮された SWF（`CWS` / `ZWS`）は、ヘッダにある展開後のサイズが `swfed.max_uncompressed_size`（既定は `memory_limit`）を超えると、`E_WARNING` を出して `false` を返します。→ [[Configuration]]
 * liblzma なしのビルドでは、`ZWS` は `false` になります（`php --ri swfed` で確認できます）。
 * 失敗の理由は [[SWFEditor.getLastError]] で取れます。→ [[Errors]]

# 関連

 * [[SWFEditor.output]]
 * [[SWFEditor.getLastError]]
 * [[Errors]]
