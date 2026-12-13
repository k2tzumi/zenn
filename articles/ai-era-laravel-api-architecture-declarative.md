---
title: "AI時代のLaravel APIアーキテクチャで変えたこと・変わらなかったこと 2日目：宣言的に書く"
emoji: "🏗️"
type: "tech"
topics: ["php", "laravel", "doctrine", "openapi", "ai"]
published: false
publication_name: "litalico"
# published_at: 2026-12-18 00:00 # 予約公開する場合はコメントを外し、published: true にする
---

:::message
この記事は[LITALICO Advent Calendar 2026](https://qiita.com/advent-calendar/2026/litalico)のシリーズ 6 の 12/18 分の記事になります。
3 日連続のシリーズ「AI 時代の Laravel API アーキテクチャで変えたこと・変わらなかったこと」の 2 日目です。

- [1日目：境界の引き方](https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-boundaries)
- [2日目：宣言的に書く](https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-declarative)（この記事）
- [3日目：機械と文章で守る、そして変わらなかったこと](https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-guardrails)
:::

## はじめに

LITALICO では、障害福祉事業所向けの新しい SaaS の開発にあたり、AI と一緒に開発することを前提に PHP のアーキテクチャを見直しました。その中身を 3 日間に分けて紹介しています。

1 日目は「境界の引き方」でした。マイクロサービスからモジュラーモノリスにまとめ、境界は Deptrac で守り、コンテキストをまたぐ副作用はドメインイベントで宣言する、という話です。

https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-boundaries

2 日目の今日は、その境界の中のコードを**どう書いているか**を紹介します。

### 対象読者

- PHP/Laravel で業務システムを開発している方
- Eloquent から Doctrine への移行や、宣言的なスキーマ管理に興味がある方
- OpenAPI を起点とするスキーマ駆動開発に興味がある方

## 宣言的に書ける技術を選ぶ

新しいプロダクトでは、「どうやるか」を手順として書く場面を減らし、「何をしたいか」を宣言すれば仕組みのほうが処理してくれる技術を選ぶようにしました。

手続きが減ると、コードに残るのは意図だけになります。意図だけが書かれたコードは、AI と人の双方にとって読みやすく、書きやすいものです。今日は、永続化・DB スキーマ・API 定義の 3 つの領域で、手続きから宣言へ移った例を紹介します。

## Active Record から Data Mapper へ

既存のプロダクトでも、クリーンアーキテクチャを採用していました。ドメインモデルは Domain 層に置き、永続化は Infrastructure 層に任せる構成です。

ところが ORM には、Laravel 標準の Eloquent を使っていました。Eloquent は Active Record パターンの ORM で、モデルがそのままテーブルの 1 行を表し、自分自身を保存する責務も持っています。永続化の詳細をドメインから切り離したいクリーンアーキテクチャとは、もともと相性が良くありません。

この移行の詳しい背景は、こちらの登壇資料で紹介しています。本記事では要点だけを書きます。

https://www.docswell.com/s/katzumi/5MQL9N-beyond-activerecord-into-datamapper

そのため、Infrastructure 層の Repository の中で、ドメインモデルと Eloquent モデルの間で値を詰め替える処理を毎回書いていました。

```php:Before（Eloquent・イメージ）
public function save(Contract $contract): void
{
    DB::transaction(function () use ($contract) {
        // ドメインモデル → Eloquent モデルへ詰め替え
        $model = EloquentContract::firstOrNew(['code' => $contract->getCode()]);
        $model->facility_code = $contract->getFacilityCode();
        $model->started_on = $contract->getStartedOn();
        // ...（プロパティの数だけ続く）
        $model->save();

        // 子のデータは差分を取らずに Delete → Insert
        EloquentContractItem::where('contract_id', $model->id)->delete();
        foreach ($contract->getItems() as $item) {
            EloquentContractItem::create([
                'contract_id' => $model->id,
                'name' => $item->getName(),
                // ...
            ]);
        }
    });
}
```

永続化は手続きの塊でした。子のデータは差分を計算するのが大変なので、「いったん全部消して入れ直す」実装になりがちです。この Delete → Insert は MySQL（InnoDB）の GAP ロックを引き起こし、同時に複数の更新が走るとデッドロックが発生していました。

新しいプロダクトでは、Data Mapper パターンの ORM である[Doctrine ORM](https://www.doctrine-project.org/projects/orm.html)を採用しました。

Data Mapper では、ドメインモデルは永続化について何も知らない、ただの PHP クラスです。テーブルとの対応づけ（マッピング）は Infrastructure 層の XML に宣言します。値の詰め替えは書きません。

```php:Contract.php（ドメインモデル・イメージ）
/**
 * 契約（集約ルート）
 */
class Contract
{
    /** @var Collection<int, ContractItem> */
    private Collection $items;

    public function changeItems(array $items): void
    {
        // ドメインルールの検証と状態の変更だけを書く
        // ...
    }
}
```

```xml:Contract.dcm.xml（マッピング・イメージ）
<entity name="App\Contract\Domain\Models\Contract\Contract" table="contracts">
    <id name="id" type="bigint" column="id">
        <generator strategy="AUTO"/>
    </id>
    <field name="code" type="code" column="code"/>
    <one-to-many field="items" target-entity="ContractItem" mapped-by="contract">
        <cascade>
            <cascade-all/>
        </cascade>
    </one-to-many>
</entity>
```

「XML を手で書くのが大変そう」と感じた方もいるでしょう。実際には、ほとんど手で書いていません。後述するように DB スキーマも宣言的に管理しているので、AI にテーブル定義とドメインモデルを渡せば、その対応づけである XML を書いてくれます。宣言的なものどうしをつなぐ作業は、AI が得意とするところです。

UseCase では、集約ルートを取り出して変更し、リポジトリに渡すだけです。

```php:UseCase（イメージ）
$contract = $this->contractRepository->findByCode($code);
$contract->changeItems($items);
$this->contractRepository->save($contract);
```

Doctrine は **Unit of Work** という仕組みを持っています。読み込んだエンティティの状態を追跡し、保存のときに「何が変わったか」を計算して、必要な INSERT/UPDATE/DELETE だけを発行します。Delete → Insert を手で書く必要はなく、更新されるのは変わった行だけです。

さらに、保存・更新・削除の処理はリポジトリ共通の trait にまとめました。そのため、個々のリポジトリで CRUD を実装することはほとんどありません。リポジトリに書くのは、業務に応じた検索のクエリくらいです。

## テストデータも Fixture で宣言する

Doctrine を採用したことで、テストデータの用意も宣言的になりました。Doctrine の[data-fixtures](https://github.com/doctrine/data-fixtures)を使い、テストデータを Fixture クラスとして宣言しています。

data-fixtures には `addReference`/`getReference` という仕組みがあります。ある Fixture で作ったエンティティに名前を付けて登録し、別の Fixture からその名前で参照できます。

```php:ContractFixture.php（イメージ）
class ContractFixture extends AbstractFixture implements DependentFixtureInterface
{
    public function load(ObjectManager $manager): void
    {
        // 別の Fixture で登録済みの事業所を名前で参照する
        $facility = $this->getReference('facility-default', Facility::class);

        $contract = new Contract($facility->getCode(), /* ... */);
        $manager->persist($contract);
        $manager->flush();

        // ほかの Fixture やテストから参照できるように名前を付ける
        $this->addReference('contract-default', $contract);
    }

    public function getDependencies(): array
    {
        return [FacilityFixture::class];
    }
}
```

テストデータの依存関係を宣言しておけば、必要なデータを順番に用意する手続きはライブラリが処理します。インフラ層のテストでは、同じ Fixture をいくつものテストで使い回せるようになりました。

## 集約ルートを意識せざるを得なくなった

Doctrine に移行して一番良かったのは、コード量やデッドロックが減ったこと以上に、**設計時に意識するポイントが変わった**ことです。

Unit of Work は、集約ルートを単位にして保存します。そのため、Doctrine を使うと「どこまでを 1 つの集約として扱うか」を意識せざるを得ません。

Eloquent で書いていた頃は、クリーンアーキテクチャを採用していても、気がつくと「このデータをどう保存するか」を考えていました。Doctrine では永続化の手続きが消えたので、考える問いが次のように変わりました。

- どこが集約ルートか
- 集約の中で守るべきルールは何か
- 集約の外に伝えるべき出来事（ドメインイベント）は何か

永続化の実装に気を取られなくなったことで、DDD 本来のドメイン設計へ集中できています。

## DB スキーマも宣言的に

DB スキーマの管理には[Atlas](https://atlasgo.io/)を使っています。

開発時は、テーブルごとの `CREATE TABLE` 文を「あるべき姿」として宣言的に管理します。マイグレーションファイルを古い順に追いかけなくても、今のスキーマが一目でわかります。

```sql:schema/tables/contracts.sql（イメージ）
CREATE TABLE `contracts`
(
    `id`                   bigint unsigned NOT NULL AUTO_INCREMENT COMMENT "ID",
    `code`                 varchar(19)     NOT NULL COMMENT "契約コード",
    `tenant_isolation_key` char(10)        NOT NULL COMMENT "テナント分離キー",
    `version`              int unsigned    NOT NULL DEFAULT 1 COMMENT "バージョン(楽観ロック用)",
    PRIMARY KEY (`id`),
    UNIQUE INDEX `uk_contracts_code` (`code`)
) COMMENT = "契約";
```

一方、本番環境に反映するときは、宣言的スキーマと前回のリリースとの差分から、マイグレーション用の SQL を生成します。ここは AI の支援を受けて、より安全な SQL を目指しています。

1. リリース PR で、スキーマに変更があると「マイグレーションが必要」、危険な変更（大きなテーブルへの ALTER など）を含むと「安全性にリスクあり」のラベルが自動で付く
2. AI エージェント用のスキル（手順書）で、差分のマイグレーション SQL を生成する。リスクのラベルが付いている場合は、AI が SQL の安全性をレビューして改善案を出し、人と合意してから PR にする
3. CI で「マイグレーション SQL を順に適用したスキーマ」と「宣言的スキーマから直接作ったスキーマ」を比べ、ずれがないことを確認する
4. 本番では、改ざん検出・排他制御・途中からの再開といった自社の運用要件に合わせて作った適用コマンドで、生成したマイグレーション SQL を流す

Atlas は、開発時の宣言的スキーマ管理と差分 SQL の生成に使い、本番への適用は自社の運用に合わせたコマンドで行う、という役割分担です。開発中のスキーマ管理のしやすさと、本番環境への安全なマイグレーション適用を両立できる構成です。

## API 定義を起点にしたスキーマ駆動開発

API の定義には、[swagger-php](https://github.com/zircote/swagger-php)の Attribute を使っています。そのうえで、社内で開発した OSS の[eg-r2](https://github.com/litalico-engineering/eg-r2)を組み合わせています。eg-r2 の詳細は、こちらの記事で紹介しています。

https://zenn.dev/litalico/articles/what-is-eg-r2

eg-r2 は、swagger-php の Attribute から次の 2 つを自動生成します。名前の由来は「Easy な 2 つの R」です。

- **R**equest validation（リクエストのバリデーション）
- **R**outing generation（ルーティングの生成）

たとえばリクエストは、FormRequest クラスのプロパティに OpenAPI のスキーマを宣言するだけです。`rules()` メソッドは書きません。

```php:CreateContractRequest.php（イメージ）
#[Schema(
    schema: 'CreateContractRequest',
    required: ['facilityCode', 'startedOn', 'items'],
)]
class CreateContractRequest extends FormRequest
{
    #[Property(property: 'facilityCode', type: 'string', pattern: '^[0-9]+$')]
    public string $facilityCode;

    #[Property(property: 'startedOn', type: 'string', format: 'date')]
    public string $startedOn;

    #[Property(
        property: 'items',
        type: 'array',
        items: new Items(ref: ContractItemSchema::class),
        minItems: 1,
    )]
    public array $items;
}
```

Controller には、パスやメソッドに加えて、認証・認可の要件も Attribute で宣言します。

```php:ContractController.php（イメージ）
#[Post(
    path: '/contracts',
    operationId: 'createContract',
    security: [['jwtAuthorize' => ['contract:write']]],
    requestBody: new RequestBody(content: new JsonContent(ref: CreateContractRequest::class)),
    responses: [new OAResponse(response: 201, content: new JsonContent(ref: CreateContractResponse::class))],
)]
public function create(CreateContractRequest $request, CreateContractUseCase $useCase): JsonResponse
{
    // ...
}
```

ここからルーティングファイルが自動生成されます。

```php:routes/oas.php（自動生成・イメージ）
Route::post('/contracts', 'create')
    ->name('createContract')
    ->middleware(['jwt.cookie', 'verify.scope:contract:write']);
```

`security` に書いた要件は、eg-r2 が対応するミドルウェアに変換します。この例では、認証のミドルウェアと、「契約の書き込み」スコープを持っているかを検証する認可のミドルウェアが、協調して動くように組み込まれます。

SaaS では、「誰が、どの事業所の、どのデータを操作できるか」という認可の設計がとても重要です。以前は、ルーティングファイルにミドルウェアを手で書き並べていました。今は、API ごとの認可スコープを API 定義の中で宣言するだけです。認可の要件は OpenAPI の定義にもそのまま載るので、ドキュメントとしても確認できます。

API 定義を書いた時点で、ルーティング・バリデーション・認可・ドキュメントがそろいます。API とユースケースの対応も、Controller の Attribute を見れば宣言的にわかります。

## I/F 定義だけの段階でも「動く」API にする

スキーマ駆動開発で効いているのが、I/F 定義段階のモックです。

まず API の I/F（リクエストとレスポンスのスキーマ）だけを定義した PR を作ります。このとき Controller は UseCase を呼ばず、eg-r2 の `ResponseExampleGenerator` でスキーマどおりのレスポンスを返します。

```php:I/F定義段階の Controller（イメージ）
public function create(CreateContractRequest $request): JsonResponse
{
    $openApi = (new Generator(new NullLogger()))->generate([__DIR__ . '/Responses'])
        ?? throw new LogicException('OpenAPI スキーマの生成に失敗しました');
    $example = (new ResponseExampleGenerator($openApi))
        ->generateForClass(CreateContractResponse::class);

    return response()->json($example, Response::HTTP_CREATED);
}
```

フロントエンドは、この時点からスキーマどおりのレスポンスを返す API を相手に開発を始められます。同じ PR に、ステータスコードと必須プロパティの存在を確かめる API シナリオテストも追加します。バックエンドの本実装が終わったら、モックのコードは削除して UseCase に置き換えます。

この「I/F 定義段階ではスキーマどおりのレスポンスを返す」「同じ PR でシナリオテストを足す」「本実装でモックを消す」という進め方も、ルールとして文章にしています。もとはレビューでの指摘でした。それを AI も読める規約に昇格させた経緯は、3 日目で紹介します。

この API 定義は、型定義やドキュメント、テストまでつながるワンソースにもなっています。これについては次の節で紹介します。

## API 定義をワンソースに、バージョンは機械で連動させる

前述のとおり、API の定義は swagger-php の Attribute に書いています。この Attribute を唯一の情報源（ワンソース）にして、次のものをすべて生成・検証しています。

```mermaid
flowchart LR
    A[swagger-php の Attribute] --> B[OpenAPI 定義]
    A --> R[ルーティング / バリデーション]
    B --> C[TypeScript の型定義]
    B --> D[API ドキュメント]
    B --> E[シナリオテストでのスキーマ検証]
    B --> F[破壊的変更の検出]
```

- OpenAPI の定義から[openapi-typescript](https://github.com/openapi-ts/openapi-typescript)で TypeScript の型定義を生成し、npm パッケージとして GitHub Packages に公開する
- OpenAPI の定義から HTML の API ドキュメントを生成する
- runn へ OpenAPI の定義を渡し、シナリオテストのたびにリクエストとレスポンスがスキーマどおりかを検証する
- [oasdiff](https://github.com/oasdiff/oasdiff)で前のバージョンとの差分を取り、破壊的な変更を検出する

API の定義を書き換えれば、型・ドキュメント・テストの検証基準がまとめて変わります。手で同期を取る箇所がないので、定義と実装、フロントエンドとバックエンドの食い違いが起きにくくなりました。

このワンソースをバージョンでつないでいるのが[tagpr](https://github.com/Songmu/tagpr)です。tagpr は、リリース用の PR を自動で作り、マージされるとタグを打ってくれるツールです。新しいプロダクトでは、リリース PR に変更の性質を表すラベルが自動で付くようにしています。

| ラベル | 意味 |
|---|---|
| `tagpr:openapi-changed` | API の定義が変わった |
| `tagpr:openapi-breaking` | API に破壊的な変更がある（oasdiff で検出） |
| `tagpr:migration-required` | DB のマイグレーションが必要 |
| `tagpr:migration-safety-risk` | マイグレーションの安全性にリスクがある |

tagpr でリリースすると、API と同じバージョン番号で型のパッケージが GitHub Packages に公開されます。

以前は、フロントエンドとバックエンドのどのバージョンを組み合わせるかを、開発者が細かく管理していました。今は API のバージョンと型のバージョンが連動しているので、フロントエンドは「どのバージョンの API に対応しているか」を `package.json` の 1 行で示せます。人だけでなく AI も、同じバージョンを手がかりにフロントエンドとバックエンドをつなげるようになりました。

共通ライブラリも同じ考え方です。以前は git submodule で取り込んでいて、どの状態を使っているかはコミットハッシュでしか確認できませんでした。今は Composer のパッケージにして、tagpr でバージョンを厳密に管理しています。

## 番外：フロントエンドと BFF

PHP の話からは少し外れますが、フロントエンドも同じ考え方で見直しました。

- フロントエンドの技術スタックを Vue/Nuxt から React/Next.js に変更した
- 以前は PHP で BFF（Backend for Frontend）の API を別に持っていたが、Next.js の React Server Components（RSC）に BFF の役割を持たせた

React を選んだのは、AI の学習データは React のほうが多いだろうという予想と、React のほうが宣言的に書けるという設計思想の 2 点が理由です。

:::message
**ここは変えていない**
宣言的な記述によって永続化などの手続きコードが減った分、ドメインのモデリングに時間を使えるようになりました。ドメインモデルを中心に据える方針は、以前から変わりません。
:::

## 今日のまとめ

今日紹介した技術は、どれもあるべき姿や関係を宣言する技術です。

| 領域 | 宣言するもの |
|---|---|
| 永続化 | ドメインとテーブルの対応（Doctrine の XML マッピング） |
| テストデータ | データとその依存関係（data-fixtures） |
| DB スキーマ | テーブルのあるべき姿（Atlas） |
| API | エンドポイント、バリデーション、認可（swagger-php と eg-r2） |

宣言的な仕組みは、整えるまでに手間がかかります。XML のマッピングも、テーブルごとのスキーマ定義も、手で書いていた頃は負担でした。今はその多くを AI が引き受けてくれます。宣言的なものどうしをつなぐ作業は、AI が得意とするところです。

手続きのコードが減った分、人はドメインの設計に時間を使えるようになりました。

## 明日は最終日「機械と文章で守る」

AI はコードを速く、大量に書いてくれます。では、そのコードを人がすべて目で確かめられるでしょうか。明日は最終日、3 日目「機械と文章で守る、そして変わらなかったこと」です。

最終日もぜひ読みに来てください。

https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-guardrails
