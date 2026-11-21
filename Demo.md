# デモ（www/）

リポジトリの `www/` に、ブラウザで使えるデモがあります。SWF をアップロードして、中のタグを一覧し、画像を差し替えられます。SWF の中身を調べる道具としても使えます。

## 起動

swfed をインストールしてあれば、PHP の組み込みサーバーで動きます。

```shell
cd www
php -S 127.0.0.1:8000
```

インストールしていない場合は、ビルドした `swfed.so` を指定します。

```shell
php -d extension=/path/to/swfed/src/modules/swfed.so -S 127.0.0.1:8000
```

ブラウザで http://127.0.0.1:8000/ を開きます。

## ページ

| ファイル | 内容 |
|---|---|
| `index.php` | SWF をアップロードする。タグの一覧（種類、長さ、[[SWFEditor.getTagDetail]] の内容）を表示する。ビットマップには「replace」のリンクが付く |
| `swfimagelist.php` | SWF の中のビットマップ（とシェイプ）を、画像として一覧する |
| `swfimagereplace.php` | 画像をアップロードして、ビットマップを差し替えた SWF を表示する |
| `swfimage.php`、`swfshape.php` | 一覧から読み込まれる、画像 1 枚・シェイプ 1 個を返すページ |
| `define.php` | 共通の設定と関数 |
| `shapetpl.swf` | シェイプを 1 個だけ表示するための、テンプレートの SWF |

使っているメソッドは、[[SWFEditor.getTagList]]、[[SWFEditor.getTagDetail]]、[[SWFEditor.getJpegData]]、[[SWFEditor.getPNGData]]、[[SWFEditor.getShapeData]]、[[SWFEditor.replaceShapeData]]、[[SWFEditor.replaceJpegData]]、[[SWFEditor.replacePNGData]]、[[SWFEditor.replaceGIFData]]、[[SWFEditor.setShapeAdjustMode]] です。短いので、使い方の例として読めます。

## SWF の表示

今のブラウザには、Flash Player がありません。デモは、JavaScript で書かれた SWF プレーヤー [Flapp](https://github.com/yoya/Flapp) を読み込んで、SWF を表示します（`<flapp-player>` 要素）。`flapp.js` は、コミットを固定して、jsDelivr（CDN）から読み込みます。

| 環境変数 | 内容 |
|---|---|
| `SWFED_PLAYER=none` | プレーヤーを読み込まず、`<object>` / `<embed>` で表示する（Flash Player が使えるブラウザ向け） |
| `SWFED_PLAYER_URL` | 自前の `flapp.js` の URL（`http(s)://...` またはパス）。jsDelivr に届かないネットワーク向け |
| `SWFED_TMP_DIR` | アップロードされたファイルを置くディレクトリ |

```shell
SWFED_PLAYER_URL=/flapp.js php -S 127.0.0.1:8000
```

## アップロードされたファイル

 * システムの一時ディレクトリの下の `swfed-<uid>/` に保存します（`SWFED_TMP_DIR` で変えられます）。
 * ディレクトリは、そのユーザー専用（パーミッション 0700）であることを確かめてから使います。
 * 1 時間たったファイルは、次のアクセスのときに削除します。
 * ファイル名は、中身のハッシュの先頭 16 桁です。URL の `id` がそれです。

## 公開する場合の注意

このデモは、手元で試すためのものです。インターネットに公開する場合は、次の点に注意してください。

 * アップロードされた SWF と画像を、そのまま swfed に渡します。小さなファイルで大きなメモリを使わせることができます（→ [[Configuration]] の「信頼できない入力を扱うとき」）。
 * アップロードのサイズは、PHP の `upload_max_filesize` で制限されます。
 * 差し替えた SWF は、デモと同じドメインから配信されます。

## 関連

 * [[Recipes]]
 * [[Configuration]]
