---
title: "「頑張らないスキーマ駆動開発」のその後――eg-r2 が 9API・600エンドポイントに広がるまで"
emoji: "📣"
type: "tech"
topics: ["openapi", "laravel", "PHP", "スキーマ駆動開発"]
publication_name: "litalico"
published_at: 2026-12-20 00:00
published: true
---

:::message
この記事は[LITALICO Advent Calendar 2026](https://qiita.com/advent-calendar/2026/litalico)のシリーズ 1 の 12/20 分の記事になります。
:::

こんにちは。 [@katzumi](https://zenn.dev/katzumi)です。

2024 年 9 月に「[頑張らないスキーマ駆動開発を支える『eg-r2』を公開しました](https://zenn.dev/litalico/articles/what-is-eg-r2)」という記事で、Laravel 向けのライブラリ eg-r2 を紹介しました。あれから 2 年あまりの間に、eg-r2 は 1.0.0 から 2.1.0 まで 16 回リリースしています。

この記事では、その間に足した機能と、それぞれを足すことになった経緯を、プロダクトでの使い方とあわせて紹介します。

## eg-r2 とは（おさらい）

eg-r2 は、swagger-php の Attribute で書いた OpenAPI 仕様から、次の 2 つを自動で作る Laravel 向けのライブラリです。

- **R**equest validation：FormRequest の `rules()`
- **R**outing：ルートファイル

API 仕様書と実装を同じコードから作るので、両者がずれません。

```php:CreateOrderRequest.php
#[Schema(required: ['name', 'quantity'])]
final class CreateOrderRequest extends FormRequest
{
    use RequestRuleGeneratorTrait;        // rules() を生成する
    use FormRequestPropertyHandlerTrait;  // 検証済みの値をプロパティに入れる

    #[Property(property: 'name', type: 'string', maxLength: 100)]
    public string $name;

    #[Property(property: 'quantity', type: 'integer', minimum: 1)]
    public int $quantity;
}
```

```console:ターミナル
php artisan eg-r2:generate-route   # Controller の #[Get] / #[Post] などから routes/oas.php を生成する
```

詳しくは前回の記事をご覧ください。

## 使われる場所が増えました

前回の記事の時点では、eg-r2 を使っていたのは、Rezept as a Service の 3 つの API（合わせて 200 弱のエンドポイント）でした。その後、新しく立ち上げた API でも採用が続き、今は社内の 9 の API が eg-r2 を使っています。

| 年 | 新しく eg-r2 を入れた API | エンドポイント数 |
|---|---|---|
| 2024 | Rezept as a Service の 3 つの API | 約 200 |
| 2025 | 3 つの API（シフト管理、新しいプロダクトの中核 API など） | 約 250 |
| 2026 | 3 つの API（制度改定に合わせた新しい世代の API など） | 約 170（立ち上げ中の API を含む） |
| **合計** | **9 の API** | **600 を超える** |

数は 2026 年 12 月時点のものです。

前回の記事から 2 年で、eg-r2 がルーティングとバリデーションを生成するエンドポイントは 3 倍になりました。新しい API の多くは、立ち上げから 1 か月以内に eg-r2 を入れています。仕様書とコードを同じ場所に書く進め方は、もうチームでは当たり前になりました。

使う人と API が増えると、前回の記事の時点では見えていなかった課題も出てきました。以下、課題ごとに足した機能を紹介します。

## リリースの全体像

| 版 | 時期 | 主な変更 |
|---|---|---|
| 1.0.1〜1.3.1 | 2025-01〜05 | PHP 8.4・Laravel 12 への対応、不具合の修正 |
| 1.4.0 | 2026-02 | nullable で null が来たとき、スキーマの `default` を使う |
| 1.4.1 | 2026-03 | PHP 8.5 への対応 |
| **1.4.2** | 2026-03 | **`attributes()` の自動生成（エラーメッセージの日本語化）** |
| 1.4.3 | 2026-04 | Laravel 13 への対応 |
| **1.4.4** | 2026-05 | **OpenAPI の `security` からミドルウェアを生成** |
| **1.5.0 / 1.5.1** | 2026-07 | **`operationId` からルート名を生成（`route:cache` への対応）**、Laravel 11 のサポート終了 |
| **1.5.2** | 2026-09 | **レスポンスのサンプル値の生成** |
| 1.5.3 | 2026-10 | `Property` を継承した独自 Attribute を認識する |
| **2.0.0** | 2026-11 | **OpenAPI 3.1 への対応** |
| 2.1.0 | 2026-12 | PHP 8.6 への対応 |

太字の 5 つを、以下で詳しく紹介します。

## 1. バリデーションのエラーメッセージを日本語にする（1.4.2）

### 課題

eg-r2 で `rules()` は自動で作れるようになりました。ところがエラーメッセージに出る項目名は、Laravel の初期設定ではキー名のままです。

```json:エラーレスポンス（初期設定）
{ "billingMonth": ["billing month は必須です。"] }
```

これを「請求年月は必須です。」と表示するには、FormRequest に `attributes()` を書く必要があります。

```php:CreateInvoiceRequest.php（手で書く場合）
public function attributes(): array
{
    return [
        'billingMonth' => '請求年月',
        'items' => '明細',
        'items.*.productCode' => '明細の :position 行目の「商品コード」',
    ];
}
```

ただ、日本語の項目名は OpenAPI の `description` にすでに書いてあります。`attributes()` を手で書くと、同じ情報を 2 か所で管理することになります。片方だけ直して、仕様書とエラーメッセージで項目名が食い違うことも起こりえます。eg-r2 は二重管理をなくすためのライブラリなので、ここも 1 か所で管理したいと考えました。

### 解決：`RequestAttributesGeneratorTrait`

trait を 1 つ足すと、`#[Property]` の `description` から `attributes()` を作ります。

```php:CreateInvoiceRequest.php
final class CreateInvoiceRequest extends FormRequest
{
    use RequestRuleGeneratorTrait;
    use RequestAttributesGeneratorTrait;   // ← 追加
    use FormRequestPropertyHandlerTrait;

    #[Property(property: 'billingMonth', description: '請求年月', type: 'string')]
    public string $billingMonth;

    #[Property(
        property: 'items',
        description: '明細',
        type: 'array',
        items: new Items(properties: [
            new Property(property: 'productCode', description: '商品コード', type: 'string'),
        ]),
    )]
    public array $items;
}
```

生成される `attributes()` は次のとおりです。

```php:生成される attributes()
[
    'billingMonth'        => '請求年月',
    'items'               => '明細',
    'items.*'             => '明細の各項目',
    'items.*.productCode' => '明細の :position 行目の「商品コード」',
]
```

配列の中の項目には `:position` を付けます。これで「明細の 3 行目の「商品コード」は必須です。」のように、何行目に問題があるかまで伝えられます。文言のひな形は言語ファイル（`ja`/`en`）で切り替えられ、`vendor:publish` で上書きもできます。

### 実際の使い方：共通の基底 trait にまとめる

プロダクトでは、3 つの trait をまとめた基底 trait を共通ライブラリに置き、各 API の FormRequest はそれを use するだけにしています。

```php:BaseRequest.php
trait BaseRequest
{
    use FormRequestPropertyHandlerTrait;
    use RequestRuleGeneratorTrait;
    use RequestAttributesGeneratorTrait;

    // バリデーションエラー時のレスポンス形式なども、ここで共通化している
    protected function failedValidation(Validator $validator): void { /* ... */ }
}
```

### おまけ：よく使う型を独自 Attribute にする（1.5.3）

「15〜19 桁の数字」「YYYYMM 形式の年月」のような、プロダクト内で何度も出てくる型は、`Property` を継承した Attribute にしています。

```php:SkuProperty.php
#[Attribute(Attribute::TARGET_PROPERTY | Attribute::TARGET_PARAMETER | Attribute::IS_REPEATABLE)]
final class SkuProperty extends Property
{
    public function __construct(string $property, string $description = '商品コード', bool $nullable = false)
    {
        parent::__construct(
            property: $property,
            description: $description,
            type: 'string',
            pattern: '^[0-9]{15,19}$',
            minLength: 15,
            maxLength: 19,
            nullable: $nullable,
        );
    }
}

// 使う側
#[SkuProperty(property: 'productCode')]
public string $productCode;
```

ところが当初の eg-r2 は、Reflection で `Property` クラスそのものの Attribute しか探していませんでした。そのため、継承した Attribute からは `rules()` や `attributes()` が作られず、エラーメッセージが英語のキー名のままになる不具合がありました。1.5.3 で `ReflectionAttribute::IS_INSTANCEOF` を使って継承クラスも拾うようにし、2.0.0 では `Schema`/`Parameter` の継承クラスにも広げました。

## 2. OpenAPI の security から認可のミドルウェアを作る（1.4.4）

### 課題

プロダクトでは、「どの API を誰が呼べるか」の認可の仕組みを作ることになりました。API ごとに必要なスコープ（例：`order:write`）を決め、ログイン中のユーザーがそのスコープを持っているかを、ミドルウェアで確かめる方式です。

ここで問題になったのが、eg-r2 が生成するルートファイルです。ルートファイルは自動生成なので、手でミドルウェアを書き足しても、次に生成し直すと消えてしまいます。グループ全体にミドルウェアをかけることはできますが、API ごとに違うスコープを渡すことはできません。

とはいえ「この API にはこのスコープが必要」というのは API 仕様の一部で、OpenAPI にも `security` という書き場所があります。そこで、`security` に書いた内容からミドルウェアを生成することにしました。これなら「仕様書では保護されているのに、実装では誰でも呼べた」ということも起きません。

### 解決：`security.mapping`

`config/eg_r2.php` に、OpenAPI のセキュリティスキーム名と Laravel のミドルウェアの対応を書きます。

```php:config/eg_r2.php
'security' => [
    'mapping' => [
        'cookieAuth' => [
            'auth.jwt_cookie',            // 1. 認証：Cookie の JWT を検証する
            'authorize.scope:{scopes}',   // 2. 認可：スコープを検査する
        ],
    ],
    // mapping にないスキームが出てきたとき：ignore / warning / error
    'undefined_scheme_policy' => 'error',
    // OR 条件（requirement が複数）のとき：error / warning_first / warning_skip
    'multiple_requirements_policy' => 'warning_skip',
],
```

`{scopes}` の部分は、OpenAPI に書いたスコープで置き換わります。Controller 側では、いつもどおり swagger-php で `security` を書くだけです。

```php:OrderController.php
#[SecurityScheme(securityScheme: 'cookieAuth', type: 'apiKey', in: 'cookie', name: 'access_token')]
abstract class Controller {}

final class OrderController extends Controller
{
    #[Get(path: '/orders', operationId: 'listOrders', security: [['cookieAuth' => ['-']]])]
    public function index(/* ... */) {}

    #[Post(path: '/orders', operationId: 'createOrder', security: [['cookieAuth' => ['order:write']]])]
    public function create(/* ... */) {}
}
```

`php artisan eg-r2:generate-route` を実行すると、次のルートファイルができます。

```php:routes/oas.php
Route::as('api.order.')->group(static function (): void {
    Route::controller(OrderController::class)->group(static function (): void {
        Route::get('/orders', 'index')->name('listOrders')
            ->middleware(['auth.jwt_cookie', 'authorize.scope:-']);
        Route::post('/orders', 'create')->name('createOrder')
            ->middleware(['auth.jwt_cookie', 'authorize.scope:order:write']);
    });
});
```

ほかにも次の書き方ができます。

- 1 つの requirement に複数のスキームを書くと AND 条件として扱い、`'bearerAuth&&apiKeyAuth' => [...]` のように組み合わせ用のミドルウェアを割り当てる
- ミドルウェアは config の記述順で並ぶので、認証 → 認可の順番を保証できる

### 実際の使い方：スコープの指定漏れを防ぐ

認可のミドルウェアはプロダクト側で実装しています。簡略化すると次のような作りです。

```php:AuthorizeScopeMiddleware.php
final class AuthorizeScopeMiddleware
{
    public function handle(Request $request, Closure $next, string ...$requiredScopes): mixed
    {
        // スコープを書き忘れた API は、通さずに 400 で落とす
        if ($requiredScopes === []) {
            abort(400, 'Security scopes are required.');
        }

        // '-' は「認証だけ必要で、スコープの検査はしない」API を表す
        if ($requiredScopes === ['-']) {
            return $next($request);
        }

        // ユーザーに許可されたスコープと、API が要求するスコープを突き合わせる
        // （説明用に簡略化しています。実際はロール定義なども組み合わせて判定しています）
        $granted = $this->permissions->grantedScopesFor($request->user());
        if (array_diff($requiredScopes, $granted) !== []) {
            abort(403);
        }

        return $next($request);
    }
}
```

スコープが不要な API にも、明示的に `-` を書くルールにしています。`security: [['cookieAuth' => []]]` のように空のまま書くと 400 エラーになるので、書き忘れと「意図的にスコープ不要」を区別できます。

導入後は、既存の API へ順番にスコープを設定していきました。仕様書（Redoc）にも同じスコープが表示されるので、フロントエンドや QA のメンバーも「この API には何の権限が必要か」を仕様書で確かめられるようになりました。

ただ、この `['-']` や `['order:write']` という書き方は、OpenAPI 3.0 の仕様に沿っていませんでした。これは 5 章で触れます。

## 3. route:cache できるようにする（1.5.0 / 1.5.1）

### 課題

API の応答を速くするため、本番環境で Laravel の `php artisan route:cache` を使うことにしました。ところが、eg-r2 が生成したルートファイルではキャッシュが作れませんでした。

```text:route:cache の実行結果
LogicException: Unable to prepare route [orders/{id}] for serialization.
Another route has already been assigned name [api.order.].
```

原因は、生成するルートにルート名を付けていなかったことです。グループには `Route::as('api.order.')` で名前の接頭辞を付けていましたが、ルートごとの `->name()` がないため、同じ Controller のルートがすべて同じ名前になっていました。`route:cache` はルート名の重複を許さないので、ここで失敗していました。

### 解決：operationId をルート名にする

OpenAPI の `operationId` は、API 全体で一意であることが仕様で決まっています。そこで、これをそのままルート名にしました。`operationId` がない場合は Controller のメソッド名を使います。

```diff:routes/oas.php
- Route::get('/orders/{id}', 'show');
+ Route::get('/orders/{id}', 'show')->name('showOrder');
```

1.5.1 では、`namespaces` の設定キーが `.` で終わっていないと `api.ordershowOrder` のように名前がくっついてしまう問題を直しました。今は常に `api.order.showOrder` という階層の名前になります。

`route()` ヘルパーでも、`operationId` を使って URL を組み立てられるようになりました。

### おまけ：Laravel 11 のサポート終了（1.5.0）

同じ 1.5.0 で、Laravel 11 のサポートをやめました。Laravel 11 のセキュリティサポートは 2026-03-12 に終わっています。さらに Composer 2.9 から、セキュリティ勧告のあるバージョンを依存解決から外す機能（`policy.advisories.block`）が入りました。これで Laravel 11 の全バージョンが解決できなくなり、CI の `composer update` が通らなくなりました。今は Laravel 12/13 をサポートしています。

## 4. I/F を定義した直後からモックサーバーとして動かす（1.5.2）

### 課題

私たちのチームでは、API を次の 2 段階で作っています。

1. I/F 定義：Controller・Request・Response のクラスに swagger-php で仕様を書き、仕様書を公開する
2. I/F 実装：中身のロジックを書く

eg-r2 のおかげで、1 の時点でもうルーティングとリクエストのバリデーションは動いています。ただし、レスポンスは仮の値でした。I/F 定義の段階では中身がないので、Controller はとりあえずの固定値を返しており、OpenAPI のスキーマとずれていました。

そのせいで、次のことに困っていました。

- フロントエンドは OpenAPI のスキーマから TypeScript の型を作っている。しかし実際に API を呼ぶと型どおりのレスポンスが返ってこないので、I/F 定義の段階の API では開発を進められなかった
- [runn](https://github.com/k1LoW/runn)で書いている API のシナリオテストも、I/F 実装が終わるまで書き始められなかった

I/F を定義した直後からスキーマどおりのレスポンスを返せれば、フロントエンドとバックエンドを並行して進められます。

### 解決：`ResponseExampleGenerator`

Response クラスに書いた OpenAPI のスキーマから、スキーマどおりのサンプル値を作るクラスを追加しました。

```php:OrderResponse.php
#[Schema]
final class OrderResponse
{
    #[Property(property: 'id', type: 'integer', minimum: 1)]
    public int $id;

    #[Property(property: 'status', type: 'string', enum: OrderStatus::class)]
    public OrderStatus $status;

    #[Property(property: 'orderedAt', type: 'string', format: 'date-time')]
    public string $orderedAt;

    #[Property(property: 'items', type: 'array', minItems: 1, maxItems: 3, items: new Items(ref: OrderItemResponse::class))]
    public array $items;
}
```

```php:サンプル値の生成
$openApi   = (new \OpenApi\Generator())->generate([base_path('app/Http/Responses')]);
$generator = new ResponseExampleGenerator($openApi);

$example = $generator->generateForClass(OrderResponse::class);
// ['id' => 42, 'status' => 'shipped', 'orderedAt' => '2026-12-01T10:23:45+09:00', 'items' => [[...], [...]]]
```

- `minimum`/`maximum`、`minLength`/`maxLength`、`pattern`、`minItems`/`maxItems`、`enum` などの制約を守った値を作る
- `date`/`date-time`/`email`/`uuid` の format に対応
- `$ref`、`allOf`、`oneOf`/`anyOf` も解決する
- `example` を書いてあればそれを優先する。項目名や format ごとの独自ルールは config で指定できる
- テストで結果を固定したいときは、シードを指定した `Random\Randomizer` を渡せる

### 実際の使い方：I/F 定義の PR でスキーマどおりのレスポンスを返す

eg-r2 本体が提供するのは「スキーマからサンプル値を作る」部分だけです。エンドポイントへの割り当ては、プロダクト側で I/F 定義の Controller に組み込んでいます。

```php:OrderController.php（I/F 定義の段階）
use Litalico\EgR2\Services\ResponseExampleGenerator;
use OpenApi\Generator;
use Psr\Log\NullLogger;

final class OrderController extends Controller
{
    #[Get(path: '/orders/{id}', operationId: 'showOrder', /* ... */)]
    public function show(ShowOrderRequest $request): JsonResponse
    {
        // I/F 定義の段階：UseCase はまだ呼ばず、スキーマから作ったサンプル値を返す
        // Responses だけを走査すると @OA\Info がないという警告が出るので、NullLogger で抑える
        $openApi = (new Generator(new NullLogger()))->generate([__DIR__ . '/Responses'])
            ?? throw new LogicException('OpenAPI スキーマの生成に失敗しました');
        $example = (new ResponseExampleGenerator($openApi))->generateForClass(ShowOrderResponse::class);

        return response()->json($example, Response::HTTP_OK);
    }
}
```

リクエストのバリデーションとルーティングは eg-r2 ですでに動いているので、I/F 定義の PR がマージされた時点で、バリデーションと認可が効いていて、スキーマどおりのレスポンスを返す API が開発環境に出ていることになります。フロントエンドは、生成した TypeScript の型どおりのレスポンスを受け取りながら画面を作れます。

あわせて、I/F 定義の PR では runn のシナリオテスト（`200_example.yml`）も同じ PR で追加するルールにしました。値はランダムなので完全一致はさせず、ステータスコードと必須の項目があることを確かめます。

```yaml:200_example.yml
desc: 注文の詳細を取得できること（I/F 段階のためスキーマの例を返す。本実装のときに期待値を見直す）
steps:
  showOrder:
    req:
      /orders/1:
        get: {}
    test: |
      current.res.status == 200
      && current.res.body.id != null
      && current.res.body.status != ""
```

I/F 実装の PR では、Controller の中身を UseCase の呼び出しに置き換え、シナリオテストの期待値を本物の値に見直します。以前は I/F 実装が終わってから書いていたシナリオテストを、I/F 定義の時点で書き始められるようになりました。

このルールは、AI のコードレビューで使う指示ファイル（GitHub Copilot の instructions）にも書いています。I/F 定義の PR が空の配列 `[]` を返していたり、シナリオテストがなかったりすると、レビューで指摘されます。

## 5. OpenAPI 3.1 に対応する（2.0.0）

### 課題：スコープの書き方が OpenAPI 3.0 の仕様違反だった

2 章で、`security: [['cookieAuth' => ['order:write']]]` と書いてスコープを指定しました。実はこの書き方は、OpenAPI 3.0 では仕様違反です。

OpenAPI 3.0 の Security Requirement Object では、配列にスコープを書けるのは `oauth2` と `openIdConnect` だけです。それ以外の type では「the array MUST be empty」と決められています。私たちの認証は Cookie に入れた JWT なので、スキームの type は `apiKey`（`in: cookie`）です。OpenAPI で Cookie 認証を表せる type はこれしかありません。OpenAPI が想定していない書き方を前提に、eg-r2 でミドルウェアを生成していたわけです。

チームでは、直し方として 3 つの案を比べました。

| | 案 1：スコープ用の独自 Attribute | 案 2：拡張フィールド `x-required-scopes` | 案 3：OpenAPI 3.1 に移行 |
|---|---|---|---|
| 仕様への準拠 | OpenAPI の外で管理する | 準拠（拡張フィールド） | 準拠（標準のフィールド） |
| 仕様書（Redoc）での表示 | されない | 表示に工夫が要る | 今と同じ |
| Controller の書き換え | 全部 | 全部 | 不要 |
| 影響範囲 | 小さい | 中くらい | 生成される OpenAPI 全体 |

案 1 は、スコープが仕様書に表示されなくなるので見送りました。フロントエンドや QA のメンバーも仕様書でスコープを確かめているからです。

調べてみると、OpenAPI 3.1.0 で Security Requirement Object の仕様が変わっていました。

> For other security scheme types, the array MAY contain a list of role names which are required for the execution, but are not otherwise defined or exchanged in-band.
> — [OpenAPI Specification v3.1.0](https://spec.openapis.org/oas/v3.1.0#security-requirement-object)

3.1 では、`oauth2` 以外の type でも配列に role 名を書けます。もともと 2017 年に「API Key 認証でもスコープを書けるようにしてほしい」という要望（[OAI/OpenAPI-Specification#1366](https://github.com/OAI/OpenAPI-Specification/issues/1366)）があり、議論の末に 3.1 で取り込まれたものです。公式の書き方例（[Non-OAuth Scopes](https://learn.openapis.org/examples/v3.1/non-oauth-scopes.html)）もあります。

3.1 へ上げれば、今のスコープの書き方は仕様どおりの記述として扱えます。これが案 3 を選んだ理由です。

### もう 1 つの壁：nullable

3.1 への移行は以前から話に出ていましたが、影響が大きいのでずっと見送っていました。3.1 では JSON Schema との互換性が上がった一方で、`nullable: true` がなくなり、`type` に `'null'` を含める書き方に変わったからです。

```php:nullable の書き方
// OpenAPI 3.0
#[Property(property: 'note', type: 'string', nullable: true)]
// OpenAPI 3.1
#[Property(property: 'note', type: ['string', 'null'])]
```

一番大きい API だけでも `nullable: true` が 400 か所以上ありました。しかも、当時の eg-r2 は `$schema->nullable` を読み、`$schema->type` を文字列として比べていたので、`type` が配列になると次のように壊れます。

- `nullable` のルールが作られない
- `string`/`integer` などの型のルールが作られない
- 配列やオブジェクトの中を辿らなくなり、ネストした項目のルールと項目名が作られない

### 解決：`SchemaTypeResolver` と nullable enum

2.0.0 では、`type` を直接読まずに `SchemaTypeResolver` を通して判定するようにしました。

- `isNullable()`：`nullable: true`、または `type` に `'null'` が含まれていれば true
- `baseType()`：`'null'` を除いた型

3.0 の書き方の挙動は変わらないので、移行中に 3.0 と 3.1 の書き方が混ざっていても動きます。

もう 1 つ厄介だったのが enum です。3.1 では `type` と `enum` が別々に評価されるので、null を許す enum は `enum` の値にも `null` を含める必要があります。swagger-php では `enum: [Status::class, null]` と書けますが、当時の eg-r2 はこの配列をそのまま `Rule::in()` に渡していました。その結果、正しい値が弾かれ、逆に enum のクラス名の文字列が通ってしまう状態でした。2.0.0 では、配列の中の enum クラスを値へ展開しています。

```php:nullable な enum の書き方
// 3.0
#[Property(property: 'status', type: 'string', nullable: true, enum: Status::class)]
// 3.1
#[Property(property: 'status', type: ['string', 'null'], enum: [Status::class, null])]
public ?Status $status = null;
```

`type` だけを書き換えて `enum: Status::class` のままにすると、「PHP のプロパティは nullable なのに、スキーマは null を許さない」状態になります。このときは `Nullable definitions are different in property and schema.` という例外を出すので、書き換え漏れに気づけます。

### なぜメジャーバージョンを上げたのか

2.0.0 から、eg-r2 は OpenAPI 3.1 を前提にしています。3.0 の書き方は今も動きますが、nullable と enum の扱いが変わるので、互換性のない変更としてメジャーバージョンを上げました。

eg-r2 を 2.0.0 に上げたうえで、プロダクトの API でも OpenAPI のバージョンを 3.1.0 に上げました。100 以上のファイルで nullable を書き換えています。

## まとめ

この 2 年で、eg-r2 が OpenAPI から生成するものは次のように増えました。

- リクエスト：バリデーションに加えて、エラーメッセージの項目名
- ルーティング：ルートに加えて、ルート名と認可のミドルウェア
- レスポンス：サンプル値（モック）

どれも、API やメンバーが増えるなかで二重管理になっている箇所に気づき、そのたびに足してきたものです。

## 謝辞

最後に、[@tyamahori](https://github.com/tyamahori)さんに感謝を伝えさせてください。

PHP や Laravel の新しいバージョンが出るたびに、いつも真っ先に対応の PR を作ってくれたのが @tyamahori さんでした。

- PHP 8.4/8.5/8.6 への対応（1.0.1/1.1.0/1.4.1/2.1.0）
- Laravel 12/13 への対応（1.2.0/1.4.3）
- 依存ライブラリの更新（1.3.0）

eg-r2 が新しいバージョンにすぐ追随できているのは、@tyamahori さんのおかげです。

機能面でも、2024 年に起票したまま手を付けられていなかった「nullable のときに default 値を使う」Issue を実装してくれました（1.4.0）。この記事の 4 章で紹介したレスポンスのサンプル値の生成も、Issue の提案を受けて @tyamahori さんが形にしてくれたものです（1.5.2）。

LITALICO を離れた後も、変わらずコントリビュートを続けてくれています。本当にありがとうございます。

eg-r2 は OSS として公開しています。Issue や PR をお待ちしています。

https://github.com/litalico-engineering/eg-r2
