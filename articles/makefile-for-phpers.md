---
title: "AI 時代に見直したい Makefile - PHPer のための Makefile 入門"
emoji: "🛠️"
type: "tech"
topics: ["php", "makefile", "phpunit", "phpstan", "ai"]
publication_name: "litalico"
# published_at: 2026-12-XX 00:00
published: false
---

:::message
この記事は[LITALICO Advent Calendar 2026](https://qiita.com/advent-calendar/2026/litalico)のシリーズ X の 12/XX 分の記事になります。
:::

## はじめに

PHP のプロジェクトで「依存関係の管理」と聞くと、多くの方は Composer を思い浮かべるでしょう。この記事で扱うのは、もう 1 つの依存関係です。テストや静的解析の前に何を済ませておく必要があるか、という作業の間の依存関係です。

皆さんのプロジェクトでは、次のような作業をどう管理しているでしょうか。

- `git pull` で `composer.lock` が変わったら、`composer install` をやり直す
- クラスを追加・移動したら、オートローダーを作り直す
- PHPStan の前に、拡張が読む型情報のファイルを生成しておく
- Controller や Request を変えたら、ルーティングや OpenAPI の定義を作り直す
- シナリオテストの前に、ローカルの DB にスキーマを適用しておく
- formatter で整形してから、静的解析を流す

README に手順を書いている、`composer.json` の scripts にまとめている、毎回思い出して手で実行している、などさまざまでしょう。

PHP はコンパイルが不要な言語ですが、こうして並べてみると、実行の前に済ませておく作業は意外と多くあります。しかも、それぞれに順番があります。

### 依存関係を管理しないと起きること

この順番が崩れたり、前の作業を忘れたりすると、次のようなことが起きます。

- `composer install` を忘れて、ほかの人が追加したライブラリのクラスが見つからずにテストが落ちる
- オートローダーを作り直し忘れて、追加したクラスが `Class not found` になる
- 型情報のファイルが古いまま PHPStan を実行して、直したはずのエラーが消えない
- OpenAPI の定義を作り直し忘れて、古いスキーマに対してテストが通ってしまう
- 静的解析のあとに formatter をかけて、手元では通ったのに CI で落ちる
- 失敗の原因が、コードの不具合なのか前準備の漏れなのか、すぐに判断できない

一番困るのは、4 つ目のように**本当は失敗するはずのテストが通ってしまう**ケースです。前準備の漏れに気づかないまま、変更がマージされてしまいます。

かといって、毎回すべての作業をやり直すと時間がかかります。時間がかかる手順は、だんだん省略されるようになります。

### Make をタスクランチャーとして使う

私たちのプロジェクトでは、これらの作業と依存関係をすべて Makefile に書いています。Make は、作業の間の依存関係を書いておくと、古くなったものだけを正しい順番でやり直してくれます。

Makefile は C や Go のビルドで使うもの、という印象を持つ方も多いでしょう。この記事では、PHPer の皆さんに Make を**タスクランチャー**として使ってもらうことを目標に、LITALICO で開発している PHP（Laravel）のプロジェクトの Makefile を紹介します。

AI のコーディングエージェントと開発するようになって、Makefile に作業をまとめておく良さを改めて感じています。その話も後半で書きます。

同じアドベントカレンダーのシリーズ 6 の記事では、AI と開発するためのハーネスの 1 つとして Makefile を短く紹介しました。この記事は、その中身を掘り下げたものです。

https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-guardrails

### 対象読者

- PHP のプロジェクトで、linter・formatter・テストの実行手順を整理したい方
- 前準備の漏れで、テストや静的解析の結果に悩まされたことがある方
- Makefile を見たことはあるが、自分で書いたことはない方
- AI のコーディングエージェントに、検証の手順を伝えやすくしたい方

## 私たちのプロジェクトの依存関係

私たちのプロジェクトでは、ファイルの依存関係が次のようになっています。

```mermaid
flowchart LR
    CJ[composer.json] --> CL[composer.lock]
    CL --> VI[vendor/composer/installed.json]
    PS[PHP のソース] --> H[ファイル一覧のハッシュ]
    H --> AL[autoload_classmap.php]
    CT[Controller] --> RT[routes/oas.php]
    RQ[Request / Response] --> OA[OpenAPI 定義]
    RT --> OA
    OA --> DOC[API ドキュメント]
    SQL[テーブル定義の SQL] --> DB[ローカル DB へのスキーマ適用]
    EM[連携先 API のバージョン] --> EO[連携先 API の OpenAPI 定義]
    OA --> ST[API シナリオテスト]
    DB --> ST
    EO --> ST
```

ルーティングと OpenAPI の定義は、Controller などに書いた swagger-php の Attribute から自動生成しています（[eg-r2](https://github.com/litalico-engineering/eg-r2)という OSS を使っています）。そのため、Controller を変えたらルーティングを作り直し、Request を変えたら OpenAPI の定義を作り直す必要があります。

OpenAPI の定義は、API ドキュメントのほかに、API シナリオテストでも使っています。リクエストとレスポンスがスキーマどおりかの検証と、連携先 API のモックです。そのため、テストを実行する前に定義を最新にしておく必要があります。

この依存関係を人が覚えておくのは大変です。AI のコーディングエージェントに毎回説明するのも現実的ではありません。そこで、これをすべて Makefile に書いています。

## Make の基本

Makefile は、次の形のルールを並べたものです。

```makefile:Makefile（書き方）
ターゲット: 前提条件
	レシピ（ターゲットを作るコマンド）
```

Make は、**ターゲットのファイルが前提条件のファイルより古いとき（または存在しないとき）だけ**、レシピを実行します。比べているのはファイルの更新日時だけです。

Composer の例で見てみます。

```makefile:Makefile（抜粋）
COMPOSER_LOCK_FILE := composer.lock
COMPOSER_CACHE_SRCS := ./vendor/composer/installed.json

$(COMPOSER_LOCK_FILE): composer.json
	@composer update --lock
	@touch $@

$(COMPOSER_CACHE_SRCS): $(COMPOSER_LOCK_FILE)
	@composer install
	@touch $@
```

- `composer.json` が `composer.lock` より新しければ、lock ファイルを更新する
- `composer.lock` が `vendor/composer/installed.json` より新しければ、`composer install` を実行する

`$@` はターゲット自身を表す変数です。コマンドを実行しても、ファイルの更新日時は変わらない場合があります。そのため、最後に `touch` で更新日時を進めています。

ほかのターゲットの前提条件に `$(COMPOSER_CACHE_SRCS)` を書いておけば、`git pull` で `composer.lock` が変わったときだけ、自動で `composer install` が走ります。「pull したら composer install してね」と伝える必要がなくなります。

ファイルを作らないタスク（`lint` や `test` など）は、`.PHONY` に書いておきます。同じ名前のファイルがあっても、常に実行されるようになります。

```makefile:Makefile（抜粋）
.PHONY: help clean test lint check
```

## `make` だけで使い方がわかるようにする

最初におすすめしたいのが、`make` を引数なしで実行したときに、使えるターゲットの一覧を表示する設定です。

```makefile:Makefile（抜粋）
.DEFAULT_GOAL := help

help:
	@grep -E '^[a-zA-Z_/%.-]+:.*?## .*$$' Makefile | \
	  sort | \
	  awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-30s\033[0m %s\n", $$1, $$2}'

lint: ## Run Linter
	# ...

check: ## Run minimal checks for AI agents and local development (SCOPE=<path> to filter)
	# ...
```

ターゲットの行末に `## 説明` を書いておくと、`help` がそれを拾って一覧にします。

```console
$ make
check                          Run minimal checks for AI agents and local development (SCOPE=<path> to filter)
clean                          Clean all generated files
lint                           Run Linter
openapi-sync                   Regenerate route and OpenAPI spec (recommended)
scenario-test                  Launch runn
stan                           Run PHPStan
test                           Run PHPUnit tests (TESTSUITE=<name> to filter)
...
```

説明はターゲットと同じ行に書くので、ターゲットの追加と同時に書けます。新しく入ったメンバーや AI のエージェントには、まず `make` を実行してもらえば、使えるコマンドがわかります。

## オートローダーは「ファイルの増減」だけで作り直す

`composer dump-autoload` は、クラスを追加・削除・移動したときに必要です。ファイルの中身を変えただけなら必要ありません。

単純に「PHP のファイルが更新されたら作り直す」と書くと、1 行直すたびに `dump-autoload` が走ってしまいます。そこで、**PHP ファイルの一覧のハッシュ**を中間ファイルにしています。

```makefile:Makefile（抜粋・簡略化）
PHP_SRCS_FIND_CMD := find packages app config database routes tests -name '*.php'
PHP_SRCS := $(shell $(PHP_SRCS_FIND_CMD))
PHP_FILES_HASH := .stamps/.php_files.hash
COMPOSER_AUTOLOAD_OBJ := ./vendor/composer/autoload_classmap.php

$(PHP_FILES_HASH): $(PHP_SRCS)
	@$(PHP_SRCS_FIND_CMD) | (command -v md5sum >/dev/null 2>&1 && md5sum || md5 -r) > $@.tmp
	@if [ ! -f $@ ] || ! cmp -s $@ $@.tmp; then \
		mv $@.tmp $@; \
	else \
		rm $@.tmp; \
	fi

$(COMPOSER_AUTOLOAD_OBJ): $(PHP_FILES_HASH)
	@composer dump-autoload
```

ハッシュのファイルは、中身が変わったときだけ置き換えています。ファイルの中身を変えただけなら一覧は変わらないので、ハッシュのファイルの更新日時も変わらず、`dump-autoload` は走りません。

`md5sum` と `md5 -r` を切り替えているのは、Linux（コンテナや CI）と macOS の両方で動かすためです。

## スタンプファイルで linter の再実行を省く

PHPStan のような静的解析は、成功しても何もファイルを作りません。そのままでは Make が「前回から変わったか」を判断できません。

そこで、成功したら空のファイル（スタンプファイル）を `touch` で作るようにしています。

```makefile:Makefile（抜粋・簡略化）
STAMP_DIR := .stamps
PHPSTAN_STAMP := $(STAMP_DIR)/phpstan.stamp
DOCTRINE_TYPE_SRCS := $(shell find packages -path '*/Infrastructure/Doctrine/Types/*Type.php')

$(STAMP_DIR):
	@mkdir -p $@

$(PHPSTAN_STAMP): $(COMPOSER_CACHE_SRCS) $(COMPOSER_AUTOLOAD_OBJ) $(PHP_SRCS) $(DOCTRINE_TYPE_SRCS) | $(STAMP_DIR)
	@phpstan analyse -c phpstan.neon && touch $@

stan: $(PHPSTAN_STAMP) ## Run PHPStan
```

- `&& touch $@` なので、解析が失敗したときはスタンプが更新されず、次回も実行される
- 前提条件に `$(COMPOSER_CACHE_SRCS)` を入れているので、ライブラリを更新したら解析し直す
- PHPStan の Doctrine 拡張が使う型の定義（`DOCTRINE_TYPE_SRCS`）も前提条件に入れている
- `| $(STAMP_DIR)` は「順序だけの前提条件」で、ディレクトリがなければ作るが、ディレクトリの更新日時は比較しない

PHP のファイルを何も変えていなければ、`make stan` は一瞬で終わります。Rector と PHP CS Fixer も同じ形にしています。

PHP CS Fixer や PHPMD、Deptrac は、ツール自体にもキャッシュの仕組みがあります。Make のスタンプでツールを動かすかどうかを決め、動かしたときはツールのキャッシュで解析するファイルを減らしています。

## linter を並列に実行する

`make lint` は次のように書いています。

```makefile:Makefile（抜粋）
NPROC := $(shell nproc 2> /dev/null || sysctl -n hw.ncpu 2> /dev/null || echo 4)

lint: ## Run Linter
	@$(MAKE) rector fixer
	@$(MAKE) -j $(NPROC) -k stan deptrac phpmd
```

- 1 行目：Rector と PHP CS Fixer は**ファイルを書き換える**ので、順番に実行する
- 2 行目：PHPStan、Deptrac、PHPMD は**ファイルを読むだけ**なので、CPU のコア数だけ並列に実行する

`-k`（`--keep-going`）を付けると、どれか 1 つが失敗しても残りのツールは最後まで実行されます。PHPStan のエラーを直したあとに、PHPMD のエラーに初めて気づく、という往復が減ります。

formatter を先に実行しているのは、整形で変わった行の静的解析をやり直さないためです。

## コード生成も依存関係に入れる

ルーティングや OpenAPI の定義のように、ソースから生成するファイルも同じ書き方で管理できます。

```makefile:Makefile（抜粋・簡略化）
ROUTES_SRCS = $(shell find packages -path '*/Application/*Controller.php') config/eg_r2.php
ROUTES_OBJ := routes/oas.php
OAS_SRCS = $(ROUTES_SRCS) \
  $(shell find packages -path '*/Application/*/Requests/*.php') \
  $(shell find packages -path '*/Application/*/Responses/*.php')
OAS_OBJ := storage/api-docs/api-docs.json

$(ROUTES_OBJ): $(COMPOSER_AUTOLOAD_OBJ) $(ROUTES_SRCS)
	@php artisan eg-r2:generate-route

$(OAS_OBJ): $(OAS_SRCS) $(ROUTES_OBJ) $(COMPOSER_AUTOLOAD_OBJ)
	@php artisan l5-swagger:generate && \
		bun x --yes @stoplight/spectral-cli lint $@

openapi-sync: $(ROUTES_OBJ) $(OAS_OBJ) ## Regenerate route and OpenAPI spec (recommended)
```

Controller を変えればルーティングと OpenAPI の定義が、Response だけを変えれば OpenAPI の定義だけが作り直されます。どれも変えていなければ、何も実行されません。

OpenAPI の定義を生成したあとには、[Spectral](https://github.com/stoplightio/spectral)で定義そのものの lint もかけています。生成と検査を 1 つのレシピにしているので、lint を通らない定義はテストやドキュメントの生成に使われません。

## OpenAPI の定義をテストにも使う

生成した OpenAPI の定義は、API シナリオテスト（[runn](https://github.com/k1LoW/runn)）でも使っています。テストが OpenAPI の定義に依存しているので、これも Makefile の依存関係に入れています。

### 自分の API の定義で、リクエストとレスポンスを検証する

runn の `--http-openapi3` オプションに OpenAPI の定義を渡すと、テストで送ったリクエストと、返ってきたレスポンスがスキーマどおりかを検証してくれます。

```makefile:Makefile（抜粋・簡略化）
RUNN_OPTIONS := --scopes read:parent,run:exec --http-openapi3 req:$(OAS_OBJ)

tests/scenario/%: $(APPLY_SCHEMA_STATUS) $(OAS_OBJ) $(EXT_OAS_OBJS) ## Launch runn with specific yaml file
	@runn run $@ $(RUNN_OPTIONS)
```

```console
$ make tests/scenario/Contract/CreateContract/201_example.yml
```

`%` はパターンルールで、任意の文字列に一致します。シェルのタブ補完でテストのパスを入力すれば、Make が前提条件を順にたどり、必要な前準備を済ませてからそのテストだけを実行します。

- ローカル DB へのスキーマの適用（`$(APPLY_SCHEMA_STATUS)`）
- 自分の API の OpenAPI の定義の生成（`$(OAS_OBJ)`）
- 連携先 API の OpenAPI の定義の取得（`$(EXT_OAS_OBJS)`、詳しくは次の節）

前提条件に `$(OAS_OBJ)` を書いているので、Request や Response のクラスを変えたあとにテストを実行すると、定義が作り直されてから検証されます。

### 連携先の API の定義で、モックを立てる

私たちの API は、社内の別の API を呼び出しています。シナリオテストでは本物の連携先を呼ばず、連携先の OpenAPI の定義からモックサーバーを立てて使っています。

連携先の定義は、連携先のリポジトリが GitHub のリリースに添付しているファイルを取得しています。使うバージョンは、`composer.json` の形式のマニフェストに書いています。

```json:docs/openapi/external/composer.json（イメージ）
{
  "require": {
    "example/partner-api": "1.2.3"
  }
}
```

```makefile:Makefile（抜粋・簡略化）
EXT_OAS_MANIFEST := docs/openapi/external/composer.json
EXT_OAS_OBJS := docs/openapi/external/partner-api.json

$(EXT_OAS_OBJS): $(EXT_OAS_MANIFEST)
	@# マニフェストからバージョンを読み、そのリリースのアセットをダウンロードする
	@./scripts/download-api-doc.sh $(EXT_OAS_MANIFEST) $@

sync-external-openapi: $(EXT_OAS_OBJS) ## Sync external OpenAPI specs
```

バージョンを `composer.json` の形式で書いているのは、Dependabot に更新の PR を作ってもらうためです。Dependabot がマニフェストのバージョンを上げると、マニフェストの更新日時が定義のファイルより新しくなります。次にテストを実行したときに、Make が新しいバージョンの定義を取り直します。

連携先の API の新しいバージョンでもこちらの API が動くかを、Dependabot の PR のテストで確かめられます。

## `SCOPE` で検査の範囲を絞る

プロジェクトが大きくなると、すべてのファイルに静的解析とテストをかけるのは時間がかかります。変更したところだけを確かめたい場面のために、`make check` というターゲットを用意しています。

```console
$ make check SCOPE=packages/Contract/Application/CreateContract
```

`SCOPE` に渡したパスに対して、次の処理を順番に実行します。

```makefile:Makefile（抜粋・簡略化）
SCOPE ?= packages

check: $(COMPOSER_CACHE_SRCS) $(COMPOSER_AUTOLOAD_OBJ) ## Run minimal checks (SCOPE=<path> to filter)
	@rector process $(SCOPE)
	@php-cs-fixer fix $(SCOPE)
	@deptrac analyse
	@phpstan analyse $(SCOPE) -c phpstan.neon
	@phpmd analyze --ruleset=phpmd.xml $(SCOPE)
	@phpunit $(SCOPE)
```

Rector、PHP CS Fixer、PHPStan、PHPMD、PHPUnit は、どれもコマンドの引数にパスを渡せます。Make の変数 `SCOPE` で同じパスを渡すだけで、すべてのツールの範囲がそろいます。Deptrac はモジュール間の依存を見るツールなので、範囲を絞らずに全体を検査しています。

`?=` は「値が渡されていなければ、この値を使う」という代入です。`make check` だけなら `packages` 全体が対象になります。

実際の Makefile では、もう少し工夫を入れています。

- `SCOPE` が `tests/scenario` から始まるときは、自分の API と連携先 API の OpenAPI の定義を最新にしてから runn を実行する
- 出力はいったん一時ファイルに書き出し、成功したら 1 行だけ、失敗したら末尾の 100 行だけを表示する

2 つ目は、AI のコーディングエージェントのための工夫です。ツールのログを全部表示すると、AI のコンテキストがすぐに埋まってしまいます。失敗の原因がわかる範囲だけを返すようにしています。

## テストは本体のコードの隣に置く

`phpunit $(SCOPE)` でテストの範囲を絞れるのは、テストを本体のコードと同じディレクトリに置いているからです。

Laravel の標準では、テストは `tests/` ディレクトリにまとめて置きます。私たちのプロジェクトでは、本体のコードの隣に `Test` ディレクトリを作り、そこにテストを置いています。

```text:ディレクトリ構成
packages/Contract/
├── Application/
│   └── CreateContract/
│       ├── CreateContractController.php
│       ├── Requests/
│       ├── Responses/
│       ├── UseCases/
│       │   └── CreateContractUseCase.php
│       └── Test/
│           └── CreateContractUseCaseTest.php
└── Domain/
    └── Models/
        └── Contract/
            ├── Contract.php
            └── Test/
                └── ContractTest.php
```

テストの名前空間も、本体と同じ構造の末尾に `Test` を付けた形にそろえています。

この配置にして、次のことが楽になりました。

- `SCOPE` に機能のディレクトリを渡すと、その機能のコードとテストをまとめて検査できる
- クラスのテストは隣の `Test` ディレクトリにあるので、人や AI がテストを探さずに済む
- 機能をディレクトリごと削除すると、テストも一緒に消える

PHPUnit の設定では、`Test.php` で終わるファイルをテストとして集めています。コンテキスト（モジュール）ごとに testsuite を分けているので、`make test TESTSUITE=Contract` のように、モジュール単位でも実行できます。

```xml:phpunit.xml（抜粋・簡略化）
<testsuites>
    <testsuite name="Contract">
        <directory suffix="Test.php">./packages/Contract</directory>
    </testsuite>
    <testsuite name="Settlement">
        <directory suffix="Test.php">./packages/Settlement</directory>
    </testsuite>
</testsuites>
<source>
    <include>
        <directory suffix=".php">./packages</directory>
    </include>
    <exclude>
        <directory suffix="Test.php">./packages</directory>
    </exclude>
</source>
```

テストと本体が同じディレクトリにあるので、カバレッジの計測対象（`<source>`）からはテストのファイルを除外しています。PHPStan と PHPMD の設定でも、`*Test.php` を解析の対象から外しています。

## `--covers` で、クラス名からテストを選ぶ

パスで絞る方法のほかに、**クラス名からテストを選ぶ**方法もあります。PHPUnit 10 以降の `--covers` オプションです。

```console
$ vendor/bin/phpunit --covers 'App\Contract\Domain\Models\Contract\Contract'
```

このコマンドは、`Contract` クラスを確かめるテストだけを実行します。テストがどのディレクトリにあっても選ばれます。

### `#[CoversClass]` を付けておく

`--covers` で選ばれるのは、`#[CoversClass]` でそのクラスを宣言しているテストです。私たちのプロジェクトでは、ほぼすべてのテストクラスに付けています。

```php:ContractTest.php（イメージ）
#[CoversClass(Contract::class)]
class ContractTest extends TestCase
{
    // ...
}
```

PHPUnit 13 のソースで仕組みを確かめました。

1. `#[CoversClass(Contract::class)]` を付けたテストには、PHPUnit が内部用のグループを付ける。グループ名は `__phpunit_covers_` にクラス名を小文字にしてつなげたもの
2. `--covers` に渡したクラス名も小文字にされ、同じグループに属するテストだけが実行される

クラス名の大文字・小文字は区別されません。ただし、先頭に `\` を付けると一致しないので注意してください。

`phpunit --help` では、次のように説明されています。

```console
$ vendor/bin/phpunit --help
...
  --covers <name>    Only run tests that intend to cover <name>
```

### Make のターゲットにする

`--covers` もターゲットにしておくと、`make` の一覧から使い方がわかるようになります。

```makefile:Makefile に追加する例
test-covers: $(COMPOSER_CACHE_SRCS) $(COMPOSER_AUTOLOAD_OBJ) ## Run tests covering a class (COVERS=<FQCN>)
	@phpunit --covers '$(COVERS)'
```

```console
$ make test-covers COVERS='App\Contract\Domain\Models\Contract\Contract'
```

パスで絞る `make check` と、クラス名で絞る `make test-covers` は、次のように使い分けられます。

| 絞り方 | 使う場面 | 必要なもの |
|---|---|---|
| パス（`make check SCOPE=...`） | 変更した機能のディレクトリをまとめて検査する | テストを本体の隣に置く |
| クラス名（`make test-covers COVERS=...`） | 変更したクラスのテストを、置き場所に関係なく実行する | `#[CoversClass]` を付ける |

`#[CoversClass]` の本来の役割は、カバレッジの計測です。テストが確かめるクラスを宣言しておくと、たまたま実行されただけのクラスがカバー済みとして数えられません。どのクラスのテストかがコードを読めばわかるので、`--covers` を使わない場合も付けています。

## AI のコーディングエージェントとの相性

ここまでの仕組みは、AI のコーディングエージェントと開発するときにも役立っています。

### AI への指示が短くなる

リポジトリの `AGENTS.md`（AI 向けの指示ファイル）には、検証についてはほぼ次のことしか書いていません。

- コマンドはすべて Makefile のターゲットとして実行する
- 変更したら `make check SCOPE=<変更したパス>` を実行し、通るまで直す
- 最後に `make lint` を 1 回実行する

どのツールをどの順に実行するか、その前に何を準備するかは Makefile に書いてあるので、AI への指示はこれだけで済みます。手順を説明する文章がない分、AI のコンテキストも節約できます。

### 依存関係を宣言的に書ける

Makefile のいちばんの強みは、依存関係を宣言的に書けることだと考えています。

書くのは「このファイルは、これらのファイルから、このコマンドで作る」という関係だけです。どの順番で実行するか、どれを省くか、どれを並列にできるかは Make が決めます。

同じことをシェルスクリプトで書くと、実行の順番と「前回から変わったか」の判定を自分で書くことになります。タスクが増えるたびに、既存の手順のどこに差し込むかを考えなければなりません。Makefile なら、新しいターゲットを 1 つ足すときに書くのはそのターゲットの前提条件だけです。

この形式は、AI に書き足してもらうときにも扱いやすいです。以前の Makefile は、Make に詳しい一部のメンバーが保守していました。今は AI に相談しながら、チームの誰でも手を入れています。

### 古くからある形式だから、どこでも動き、AI もよく知っている

Make は 1970 年代からあるツールです。多くの Linux の環境や CI のランナーには最初から入っていて、macOS でも Xcode のコマンドラインツールを入れれば使えます。私たちのプロジェクトでも、開発用のコンテナ、CI、開発者の手元で同じ Makefile を使っています。タスクを実行するためだけに、新しいツールをインストールする必要がありません。

また、公開されているリポジトリには Makefile がたくさんあるので、AI もこの形式をよく知っています。AI に Makefile のターゲットを頼んで、書き方で困ったことはほとんどありません。

PHP では Composer の scripts を使う方法もありますし、新しいタスクランナーもたくさんあります。それでも Makefile は、依存関係を宣言でき、どこでも動き、AI も書き慣れています。AI と開発する今、もう一度見直してよいツールだと個人的には考えています。

## ハマりやすいところ

最後に、PHPer が Makefile を書くときにつまずきやすい点をまとめます。

- レシピの行頭はタブにする。スペースだとエラーになるので、エディタの設定で Makefile だけタブにしておく
- シェルの変数や awk の `$1` を使うときは、Make に展開されないように `$$` と書く
- レシピは 1 行ごとに別のシェルで動く。`cd` や変数の代入を次の行に引き継ぎたいときは、`\` で行をつなげる
- `nproc` と `sysctl`、`md5sum` と `md5` のように、Linux と macOS でコマンドの違うものがある
- `-j` で並列に実行すると、前提条件に書いていない順番は保証されない。並列にするときは前提条件を正しく書く

## まとめ

PHP のプロジェクトでも、Composer、オートローダー、コード生成、静的解析、テストの間に依存関係があります。この記事では、その依存関係を Makefile に書いて、必要な処理だけを必要な順に実行する方法を紹介しました。

Makefile は古い形式ですが、依存関係を宣言的に書けて、どこでも動きます。AI にも書いてもらいやすいので、AI と開発するプロジェクトにも向いていると感じています。

いきなり全部を書く必要はありません。`help` ターゲットと、普段使っている linter を 1 つ `lint` ターゲットにするところから試してみてください。
