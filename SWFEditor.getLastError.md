 * class [[SWFEditor]] function static getLastError(): ?string

# 説明

直前の SWFEditor のメソッド呼び出しの間に、ライブラリが出したエラーメッセージを返します。複数あれば、1 行に 1 つずつ入っています。

メソッドが `false` を返した理由を知るのに使います。static メソッドなので、`SWFEditor::getLastError()` の形で呼びます。

# 引数

 * (無し)

# 戻り値

 * string: エラーメッセージ（複数なら改行で区切られる）
 * `null`: メッセージが無い

# 使用例

```php
<?php
ini_set('swfed.error_output', 'none');  // stderr には出さず、getLastError() だけで受け取る

$swf = new SWFEditor();
if ($swf->input('This is not a SWF.') === false) {
    echo "[", SWFEditor::getLastError(), "]\n";
}

$swf->input(file_get_contents('textvar.swf'));
var_dump($swf->getEditString('no_such_variable'));
var_dump(SWFEditor::getLastError());   // メッセージなしで false を返すメソッドもある

var_dump($swf->getPNGData(2));          // 2 は DefineEditText。ビットマップではない
var_dump(SWFEditor::getLastError());
```

# 実行結果

```
[swf_object_input: unknown magic Thi]
bool(false)
NULL
bool(false)
NULL
```

# 備考

 * すべてのメソッドは、開始時にメッセージを消します（引数の誤りですぐ戻る場合も）。前の呼び出しのメッセージが残ることはありません。
 * `clone` も消します。コンストラクタと getLastError 自身は消しません。
 * `swfed.error_output` の設定には関係なく、常に取れます。
 * メソッドが引数について出す PHP の警告（範囲外の ID など）は、ここには入りません。
 * メッセージの文面は、バージョンによって変わることがあります。

# 関連

 * [[Errors]]
 * [[Configuration]]
