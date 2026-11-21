# インストール

## 必要なもの

| | 必須 | 無い場合 |
|---|---|---|
| PHP 7.2 以降と `phpize`（`php-dev` / `php-devel` パッケージなど） | ○ | |
| C コンパイラ、make、autoconf | ○ | |
| zlib（ヘッダ付き） | ○ | `configure` が止まります |
| libpng（ヘッダ付き） | | PNG の入出力（getPNGData、replacePNGData など）が使えません |
| giflib（ヘッダ付き） | | GIF の入力（replaceGIFData など）が使えません |
| liblzma（xz。ヘッダ付き） | | LZMA 圧縮の SWF（ZWS）を読み書きできません |

 * Debian / Ubuntu: `apt-get install php-dev zlib1g-dev libpng-dev libgif-dev liblzma-dev`
 * macOS（Homebrew）: `brew install php zlib libpng giflib xz pkg-config`

OS は、Linux、macOS、*BSD などの Unix 系、または Windows です。

CI（GitHub Actions）では、Linux の PHP 7.2 / 8.0 / 8.3 / 8.4 / 8.5 と、Windows の PHP 8.3（NTS / TS）で、ビルドとテストをしています。Linux では、UBSan と valgrind を使ったテストも走らせています。

PHP 5 には対応していません。PHP 5 で使う場合は、v1.x 以前のリリースを使ってください。

## ビルド

```shell
git clone https://github.com/yoya/swfed.git
cd swfed/src
phpize
./configure
make
make test
sudo make install
```

`make install` は、`modules/swfed.so` を PHP の extension ディレクトリにコピーします。

## 有効にする

`php.ini`（または `conf.d` ディレクトリのファイル）に、次の行を足します。

```ini
extension=swfed
```

Apache（mod_php）や php-fpm で使う場合は、再起動してください。

## 確認

```shell
$ php --ri swfed

swfed

SWF Editor support => enabled
SWF Editor version => 2.2
SWF Editor PNG support => yes
SWF Editor GIF support => yes
SWF Editor LZMA (ZWS) support => yes

Directive => Local Value => Master Value
swfed.max_uncompressed_size => 0 => 0
swfed.error_output => stderr => stderr
```

「PNG support」「GIF support」「LZMA (ZWS) support」が `no` の場合は、`configure` がそのライブラリを見つけられていません。

インストールせずに試すこともできます。

```shell
php -d extension=$PWD/modules/swfed.so ../sample/swfdump.php tests/negimiku.swf
```

## ライブラリが見つからないとき

`configure` は、次の順でライブラリを探します。

 1. オプションなしでコンパイラが見つけられるもの（システムのディレクトリ、macOS SDK）
 1. `pkg-config`
 1. `/usr/local`、`/usr`、`/opt/homebrew`、`/opt/local` の下

別の場所にある場合は、インストール先（`include/` と `lib/` があるディレクトリ）を指定します。

| オプション | ライブラリ |
|---|---|
| `--with-zlib-dir=DIR` | zlib（`DIR/include/zlib.h`） |
| `--with-png-dir=DIR` | libpng（`DIR/include/png.h` または `DIR/include/libpng/png.h`） |
| `--with-gif-dir=DIR` | giflib（`DIR/include/gif_lib.h` または `DIR/include/giflib/gif_lib.h`） |
| `--with-lzma-dir=DIR` | liblzma（`DIR/include/lzma.h`） |

`--without-png-dir`、`--without-gif-dir`、`--without-lzma-dir` を付けると、そのライブラリなしでビルドします。

たとえば、Apple Silicon の Homebrew で、`./configure` だけでは見つからない場合:

```shell
./configure --with-zlib-dir=$(brew --prefix zlib) --with-png-dir=$(brew --prefix) \
            --with-gif-dir=$(brew --prefix) --with-lzma-dir=$(brew --prefix xz)
```

`configure` を何度もやり直すときは、`make clean` や `phpize --clean` をしてから、やり直してください。

## Windows

`src/config.w32` があります。PHP の Windows 用のビルド環境（php-sdk）で、`--enable-swfed` を付けてビルドします。zlib は必須、libpng と giflib は任意です。LZMA（ZWS）は、Windows のビルドでは使えません。

CI では、[php/php-windows-builder](https://github.com/php/php-windows-builder) を使って、zlib と libpng 付きでビルドしています（`.github/workflows/windows.yml`）。

## Docker

リポジトリの `.docker/` に、CI が使っている Dockerfile があります。手元に PHP の開発環境が無くても、ビルドとテストができます。

```shell
docker build -t swfed -f .docker/Dockerfile.php83 .
docker run --rm swfed
```

| ファイル | 内容 |
|---|---|
| `Dockerfile.php72`、`php80`、`php83`、`php84`、`php85` | その PHP でビルドして `make test` |
| `Dockerfile.ubsan` | UndefinedBehaviorSanitizer 付きでビルドしてテスト |
| `Dockerfile.valgrind` | valgrind の下でテスト（メモリエラー、リーク） |

## テスト

`make test` で、`src/tests/*.phpt`（v2.2 で 109 個）を実行します。テストは、各メソッドの使い方の例にもなっています。

## 関連

 * [[Configuration]]（php.ini の設定）
 * [[FAQ]]
 * リポジトリの `README.md`、`doc/install.txt`
