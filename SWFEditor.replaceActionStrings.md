 * class [[SWFEditor]] function replaceActionStrings(array $map): bool

# 説明

ActionScript 1 / 2 のバイトコードの中の文字列を、別の文字列に置き換えます。`$map` の各キーについて、キーと完全に一致する文字列を、対応する値に置き換えます。

SWF を作るときに、差し替えたい場所に目印の文字列（たとえば `"__USER_NAME__"`）を書いておき、それを実際の値に置き換える、という使い方をします。

対象は、次の場所にある、`Push`（文字列の値）、`ConstantPool`（定数プール）、`GetURL`（URL とターゲット）の文字列です。

 * DoAction / DoInitAction タグ
 * ボタン（DefineButton / DefineButton2）のアクション
 * PlaceObject2 / PlaceObject3 のクリップアクション（onClipEvent）
 * 以上の、スプライト（DefineSprite）の中にあるもの

文字列の長さが変わっても、分岐（Jump / If）の飛び先、関数（DefineFunction / DefineFunction2）や With・Try のブロックの長さは、自動で直します。

# 引数

 * array $map: `置き換える文字列 => 新しい文字列` の連想配列

# 戻り値

 * bool: 成功すると `true`（一致する文字列が 1 つも無くても `true`）
 * `false`: バイトコードが壊れている / 置き換えの結果、1 つのアクションが 65535 バイトを超える / 分岐の飛び先が 16 ビットに収まらなくなる

# 使用例

```php
<?php
$swf = new SWFEditor();
$swf->input(file_get_contents('textvar.swf'));
$swf->disasmActionData($swf->getActionData(1));
var_dump($swf->replaceActionStrings(array('inputvar' => 'another_variable')));
$swf->disasmActionData($swf->getActionData(1));
```

# 実行結果

```
    Push Data(String)textvar
    Push Data(String)inputvar
    Get Variable
    Set Variable
    End
bool(true)
    Push Data(String)textvar
    Push Data(String)another_variable
    Get Variable
    Set Variable
    End
```

# 備考

 * 置き換えるのは、文字列の全体が一致したものだけです。文字列の一部は置き換えません。比較はバイト単位です（大文字小文字も区別します）。
 * 変数名・関数名・プロパティ名も、バイトコードの中では文字列です。キーに、よくある単語（`x` や `name` など）を使うと、意図しない場所まで置き換わります。目印には、ほかと重ならない文字列を使ってください。
 * 文字列は変換しません。SWF 5 以前で日本語を扱うなら、キーも値も Shift_JIS に変換してください。→ [[Basics]]
 * 値は、最初の NUL バイトで切れます（v2.3 から。v2.2 までは、NUL より後ろのバイトが、アクションの続きとして書き込まれていました）。NUL を含むキーは、何にも一致しません。
 * `false` を返したとき、それまでに処理したアクションは置き換わったままです（どれも正しいバイトコードです）。失敗したら、input からやり直してください。
 * ActionScript 3（DoABC タグ）は対象外です。
 * コマンドラインのサンプル: `sample/swfreplaceactionstrings.php`

# 関連

 * [[SWFEditor.setActionVariables]]
 * [[SWFEditor.getActionData]]
 * [[SWFEditor.disasmActionData]]
