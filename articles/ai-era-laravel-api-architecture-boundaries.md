---
title: "AI時代のLaravel APIアーキテクチャで変えたこと・変わらなかったこと 1日目：境界の引き方"
emoji: "🏗️"
type: "tech"
topics: ["php", "laravel", "ddd", "architecture", "ai"]
published: false
publication_name: "litalico"
# published_at: 2026-12-17 00:00 # 予約公開する場合はコメントを外し、published: true にする
---

:::message
この記事は[LITALICO Advent Calendar 2026](https://qiita.com/advent-calendar/2026/litalico)のシリーズ 6 の 12/17 分の記事になります。
3 日連続のシリーズ「AI 時代の Laravel API アーキテクチャで変えたこと・変わらなかったこと」の 1 日目です。

- [1日目：境界の引き方](https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-boundaries)（この記事）
- [2日目：宣言的に書く](https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-declarative)
- [3日目：機械と文章で守る、そして変わらなかったこと](https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-guardrails)
:::

## はじめに

LITALICO では、障害福祉事業所向けの SaaS を複数開発しています。
今回、既存のプロダクトとは別のサービス種類に向けて、新しいプロダクトを開発することになりました。対応する業務領域は違いますが、システムに求められる特性は基本的に同じです。

新しいプロダクトは、既存プロダクトのアーキテクチャやコア業務のドメイン設計をベースにしつつ、今回の業務に合わせて作り変えました。既存システムのリプレースではなく、並行して動く別プロダクトという位置づけです。

障害福祉の領域にはさまざまなサービスがあり、今後も同じような SaaS が増えていく可能性が高いと考えています。そこで今回のプロダクトは、**これから増えていくプロダクトの新しい基盤にする**ことも目的にして、アーキテクチャを見直しました。
そして見直しの前提にしたのが「AI と一緒に開発すること」です。

このプロダクトは、アーキテクチャカンファレンス 2026 で弊社 CTO が登壇した際に、レセプト（請求）基盤を使う新しいプロダクトとして発表したものです。そのレセプト基盤については、こちらの記事で紹介しています。

https://zenn.dev/litalico/articles/domain-distillation

<!-- TODO: 登壇資料・アーカイブが公開されていればリンクカードを置く -->

登壇では、AI と一緒に開発するという観点までは扱いませんでした。このシリーズでは、その観点からアーキテクチャの中身を、3 日間に分けて現場の目線で紹介します。

先に結論を書いておきます。

:::message
**設計思想そのものは変えず、「書き方」と「守り方」を変えました。**
手続き的に書いていた部分を宣言的にし、人の規律に頼っていたルールを機械（ツール）で強制できるようにしています。
:::

3 日間の内容は次のとおりです。

| 日 | テーマ |
|---|---|
| 1日目（この記事） | 境界の引き方 |
| 2日目 | 宣言的に書く |
| 3日目 | 機械と文章で守る、そして変わらなかったこと |

1 日目の今日は、すべての土台になる「境界の引き方」です。

### 対象読者

- PHP/Laravel で業務システムを開発している方
- AI を前提にした開発で、アーキテクチャの何を見直すべきか考えている方
- モジュラーモノリス、DDD、スキーマ駆動開発に興味がある方

## 境界の引き方

### マイクロサービスからモジュラーモノリスへ

既存のプロダクトは、マイクロサービスで構成されていました。業務ごとに API のリポジトリがあり、サービス同士は REST API を呼び合って連携していました。

```mermaid
sequenceDiagram
    participant UI
    participant A as サービスA
    participant B as サービスB
    participant C as サービスC
    UI->>A: 更新リクエスト
    A->>B: API呼び出し
    B->>C: API呼び出し
    C-->>B: レスポンス
    B-->>A: レスポンス
    A-->>UI: レスポンス
```

人間だけで開発していた頃は、この構成で大きな問題はありませんでした。ところが AI と共同で開発し始めると、リポジトリが分かれていること自体が負担になってきました。

- リポジトリごとに instructions などを用意する必要があり、**AI 向けのルールが分散して**内容がずれていく
- AI は作業中のリポジトリの外を見渡せないので、**モジュールをまたぐ依存や処理を追いにくい**。フローの途中が別リポジトリの API 呼び出しになっていると、その先で何が起きるのかを、AI だけでなく人も追いきれない

そこで新しいプロダクトでは、**モジュラーモノリス**を採用しました。業務の単位（境界付きコンテキスト）ごとにモジュールを分け、関係の深いモジュールを、後述する観点で決めた範囲ごとに 1 つのリポジトリにまとめています。目的は、AI のルールとモジュール間のつながりを、1 つのリポジトリの中で見渡せるようにすることです。

```text
packages/
├── Billing/            # 請求
├── Contract/           # 契約
├── Settlement/         # 債権債務
│   ├── Application/    # Controller / UseCase / Request / Response
│   ├── Domain/         # ドメインモデル / Repository インターフェース
│   └── Infrastructure/ # ORM マッピング / Repository 実装
├── OperationHistory/   # オペレーション履歴
└── Shared/             # コンテキスト共通
```

副次的な効果もありました。同じリポジトリの中にあるモジュール同士では、API を呼び合う「API のピタゴラスイッチ」がなくなりました。1 つのトランザクションで制御できるので安定性が上がり、ネットワーク越しの呼び出しが減った分パフォーマンスも良くなりました。

:::message
1 つのリポジトリにまとめてはいますが、モジュール間の境界は明確に残しています。各モジュールは、将来いつでも別リポジトリに切り出せる状態を保つ方針です。
:::

### すべてを1つにはまとめない

とはいえ、完全なモノレポにはしていません。今は API のリポジトリを 3 つに分けています。分けるかどうかは、次の観点で判断しています。

| 観点 | 考え方 |
|---|---|
| 負荷特性 | 負荷の掛かり方が違うモジュールを同じ単位でスケールさせない |
| デプロイ頻度 | 品質特性ごとに分け、AI 駆動でデプロイ頻度を上げる領域を定義する |
| 認知負荷 | モジュールは今後も増える見込み。別チームが独立して開発できる単位に分け、1つのリポジトリの認知負荷を上げすぎない |

AI がコード全体を見渡せる単位にまとめつつ、開発チームごとの認知負荷が高くなりすぎないよう、この 3 つに分割しました。

### 境界は Deptrac で守る

モジュラーモノリスには弱点があります。同じリポジトリにあると、別モジュールのクラスを簡単に `use` できてしまうことです。マイクロサービスならネットワークが強制的に境界を作ってくれますが、モノリスではそれがありません。

AI はコンテキスト内に便利なクラスを見つけると、モジュールの境界を気にせずそのまま参照してしまいます。人間でも、レビューで見落としがちなポイントです。

そこで、アーキテクチャテストのツール[Deptrac](https://github.com/deptrac/deptrac)を導入しました。レイヤーとモジュールの依存ルールを YAML で宣言しておき、CI で違反を検出します。

```yaml:deptrac.yaml（イメージ）
deptrac:
  paths:
    - ./packages
  layers:
    - name: SettlementApplication
      collectors:
        - type: directory
          value: packages/Settlement/Application/.*
    - name: SettlementDomain
      collectors:
        - type: directory
          value: packages/Settlement/Domain/.*
    - name: SettlementInfrastructure
      collectors:
        - type: directory
          value: packages/Settlement/Infrastructure/.*
    # ... 他のコンテキストも同様に定義
  ruleset:
    # Application → Domain ← Infrastructure
    SettlementApplication:
      - SettlementDomain
      - SharedDomain
    SettlementInfrastructure:
      - SettlementDomain
      - SharedDomain
    SettlementDomain:
      - SharedDomain   # Domain は外側の層にも、他のコンテキストにも依存しない
```

ポイントは次の 3 つです。

- 層の向きは `Application → Domain ← Infrastructure` とし、Domain は他の層に依存しない
- コンテキストの境界をまたぐ直接の依存は許可しない（`Shared` だけは共通で参照できる）
- 層ごとに使ってよいライブラリを決める。たとえば ORM は Infrastructure 層でのみ許可し、Domain 層からは使えない

ルールを破るコードは、AI が書いても人が書いても CI で落ちます。レビューで「ここ、境界を越えていませんか？」と指摘するより、ずっと確実です。

### コマンドはイベントで、クエリはリポジトリで

では、別のコンテキストのデータを使いたい場合や、あるコンテキストでの操作をきっかけに別のコンテキストでも処理したい場合はどうするか。Deptrac で直接の依存を禁じているので、UseCase から別コンテキストの UseCase を呼ぶことはできません。

そこで、コンテキストをまたぐ処理を 2 種類に分けて、経路を決めました。

| 種類 | 経路 |
|---|---|
| 副作用（コマンド）：別のコンテキストのデータを変更する | ドメインイベント経由 |
| 参照（クエリ）：別のコンテキストのデータを読む | リポジトリ経由 |

参照は、共有の場所に定義したリポジトリのインターフェースを通して読みます。副作用は、Laravel Queue を使った**ドメインイベント**で依頼します。ここでは、副作用をイベントで処理する仕組みを紹介します。

例として、「請求を取り消す」操作を考えます。この操作が完了すると、別のコンテキストで次の処理が必要になります。

- 関連する債権債務を削除する
- 請求状態の参照用データを更新する
- オペレーション履歴を記録する

オペレーション履歴とは、「誰が、いつ、どの操作をしたか」の記録です。障害福祉の事業所では、利用者の記録や請求のデータを複数の職員で分担して入力・確認します。同じデータを別の職員が続けて触ることも多いため、データごとに「最後に誰がどの操作をしたか」を残し、画面で確認できるようにしています。作業の重複や行き違いを防ぐための仕組みです。

イベントのクラスは、どの副作用を必要とするかをインターフェースで宣言します。

```php:InvoiceCancelled.php（イメージ）
/**
 * 請求取消完了イベント
 */
class InvoiceCancelled extends OperationContextEvent implements
    SettlementDeleteRequestedInterface,      // 債権債務を削除してほしい
    BillingStatusUpdateRequestedInterface,   // 請求状態を更新してほしい
    ShouldQueue                              // 非同期で処理する
{
    use Queueable;

    public function __construct(
        OperationContext $operationContext,
        private readonly SettlementDeletePayload $settlementDeletePayload,
        private readonly BillingStatusUpdatePayload $billingStatusUpdatePayload,
    ) {
        parent::__construct($operationContext);
    }

    public function getSettlementDeletePayload(): SettlementDeletePayload
    {
        return $this->settlementDeletePayload;
    }

    // ...
}
```

リスナーは、イベントの具象クラスではなくインターフェースを受け取ります。

```php:DeleteSettlementListener.php（イメージ）
readonly class DeleteSettlementListener
{
    public function __construct(
        private DeleteSettlementUseCase $useCase,
    ) {
    }

    public function handle(SettlementDeleteRequestedInterface $event): void
    {
        ($this->useCase)($event->getSettlementDeletePayload());
    }
}
```

発行する側の UseCase は、イベントを投げるだけです。誰が購読しているかを知る必要はありません。

```php
event(new InvoiceCancelled(/* ... */));
```

```mermaid
flowchart LR
    U[UseCase] -- event --> E((InvoiceCancelled))
    E -- Queue --> L1[債権債務を削除するリスナー]
    E -- Queue --> L2[請求状態を更新するリスナー]
    E -- Queue --> L3[オペレーション履歴を記録するリスナー]
```

この仕組みは、処理の共通化にも効いています。たとえばオペレーション履歴は、ほぼすべての操作で記録が必要です。そこで、イベントの基底クラス（ここでは `OperationContextEvent`）を継承するだけで、履歴を記録するリスナーが動くようにしました。各 UseCase に「最後に履歴を保存する」処理を書く必要はありません。

### イベントの置き場所は、境界の広さに合わせて育てる

イベントやリポジトリのインターフェースをどこに定義するかは、またぐ境界の広さで決めています。

| またぐ範囲 | 定義する場所 |
|---|---|
| 同じリポジトリ内のコンテキスト間 | リポジトリ内の `Shared` パッケージ |
| リポジトリ間 | 共通ライブラリ（common モジュール） |

最初は `Shared` に置いておき、別のリポジトリからも購読したくなった時点で共通ライブラリに移します。リポジトリをまたぐ連携も、API の呼び合いではなく、共通ライブラリに置いたイベントという契約で疎結合にしています。

### イベントは「モジュールをまたぐ副作用」の目印になる

イベントにして一番良かったのは、**モジュールをまたぐ処理を宣言的に書けるようになった**ことです。

AI にモジュールをまたぐ処理を手続き的に書かせると、UseCase の中に別コンテキストの処理が順番に並びがちです。動くことは動きますが、どこからどこまでがその UseCase の責務で、どこからが副作用なのかが読み取りにくくなります。

イベントにすると、「ここから先はモジュールをまたぐ副作用だ」という区切りがコード上に現れます。イベントがどのインターフェースを実装しているかを見れば、どんな副作用が起きるのかが一覧できます。この意識は、AI だけでなく人間にも共有されるようになりました。

イベント設計のルール（リスナーごとにインターフェースを定義する、など）も文章にして、AI が参照できるようにしています。これについては 3 日目で紹介します。

### 外部ライブラリとの境界：依存バージョンはすべて固定する

外部ライブラリとの依存も、境界の 1 つとして管理しています。新しいプロダクトでは、`composer.json` のバージョンを `^` などの範囲指定ではなく、すべてパッチバージョンまで固定しています。

```json:composer.json（抜粋）
"require": {
    "php": "^8.5",
    "laravel/framework": "v13.39.0",
    "lcobucci/jwt": "5.6.0"
}
```

`composer.lock` を見れば実際のバージョンはわかります。それでも `composer.json` で固定するのには、3 つの理由があります。

- 巨大な lock ファイルを読ませなくても `composer.json` を見ればバージョンがわかるので、AI のトークンを節約できる
- 意図しないバージョンが入り込む余地を減らし、サプライチェーン攻撃に備えられる
- バージョンアップは Dependabot の PR として自動で届くので、「誰かが気づいたら上げる」という人任せのセキュリティ対応から抜け出せる

:::message
**ここは変えていない**
業務の単位で境界を引き、どのモジュールを安定させるかという設計判断は、マイクロサービス時代から同じです。今回は、その境界を守る手段をネットワークから静的解析ツールに変えました。
:::

## 明日は「宣言的に書く」

今日は、モジュラーモノリスへの移行と、Deptrac とドメインイベントによる境界の守り方を紹介しました。

では、その境界の中のコードは、どう書いているのか。明日は 2 日目「宣言的に書く」です。

明日もぜひ読みに来てください。

https://zenn.dev/litalico/articles/ai-era-laravel-api-architecture-declarative
