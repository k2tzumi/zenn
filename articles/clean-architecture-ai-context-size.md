---
title: "クリーンアーキテクチャで AI のコンテキストサイズは制御できる（PHP での実践）"
emoji: "🧱"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["php", "cleanarchitecture", "githubcopilot", "claudecode", "deptrac"]
published: false
# published_at: 2026-12-XX 08:00 # 担当日に予約公開する場合（published: true と併用）
# publication_name: xxxx # Publication から投稿する場合
---

:::message
この記事は [LITALICO Advent Calendar 2026](https://qiita.com/advent-calendar/2026/litalico) シリーズ ◯ の ◯ 日目の記事です。
:::

## はじめに

私たちのチームでは、PHP の API をクリーンアーキテクチャで作り、コードは GitHub Copilot や Claude Code に書かせ、PR のレビューにも Copilot を使っています。
しばらく運用してみて、クリーンアーキテクチャのレイヤー分割は、AI に読ませる情報（コンテキスト）の量を抑える仕組みとしてもよく効いていると感じています。

この記事では、次のことを書きます。

1. レイヤーごとに AI 向けのルールファイルを分けると、1 ファイルの作業で読み込まれるルールが全体の一部で済む
2. レイヤー間の依存を deptrac で検査しておくと、AI が決めた範囲の外に依存を広げたときに CI で止まる
3. レイヤーごとにテストの書き方が決まっているので、AI が書くテストの粒度も揃う
4. ドメインがフレームワークから独立しているので、日本語で伝えた仕様がそのままドメインモデルになる

## 前提

| 項目 | 内容 |
|---|---|
| 言語・構成 | PHP 8.3、Composer、PHPUnit。フレームワークは Laravel、ORM は Laravel 標準の Eloquent |
| アーキテクチャ | クリーンアーキテクチャの考え方（依存は内側のドメインに向ける）を、Application / Domain / Infrastructure の 3 層で実装。DDD の境界づけられたコンテキストごとに分ける |
| 依存ルールの検査 | [deptrac](https://github.com/deptrac/deptrac) を CI（GitHub Actions）で実行 |
| コードレビュー | PR で GitHub Copilot のコードレビューを使う |
| コード作成 | GitHub Copilot か Claude Code に、日本語で指示して書かせる |

私たちのチームでは ORM に Doctrine を使っていますが、この記事では多くの Laravel プロジェクトで使われている Eloquent を例にします。Eloquent のモデルを Domain に置かずに分ければ、ORM が違っても内容は変わりません。

ルールの本文は Copilot 用の `.github/instructions/` にだけ書き、Claude Code からは `.claude/rules/` を通してそれを読ませています。やり方は 1 章で書きます。

:::message
以降のサンプルコードは、説明用に作った架空の図書館の貸出管理システムです。
:::

## 0. ディレクトリ構成

先に全体の構成を載せます。境界づけられたコンテキスト（`Lending` が貸出、`Catalog` が蔵書）ごとに、`Application` / `Domain` / `Infrastructure` の 3 つのディレクトリを置いています。
ディレクトリとレイヤーが 1 対 1 で対応しているので、ファイルのパスを見ればどのレイヤーかが分かります。この後の話はすべてこれが前提です。

```text:ディレクトリ構成
.
├── .github/
│   ├── workflows/
│   │   └── ci.yml                    # deptrac・PHPUnit を実行
│   └── instructions/                 # AI 向けルール（レイヤーごとに分割）※正
│       ├── controller.instructions.md
│       ├── usecase.instructions.md
│       ├── domain-model.instructions.md
│       ├── repository.instructions.md
│       └── phpunit.instructions.md
├── .claude/
│   └── rules/                        # Claude Code 用。対象パスと読むべき指示ファイルだけを書く
│       ├── controller.md
│       ├── usecase.md
│       ├── domain-model.md
│       ├── repository.md
│       └── phpunit.md
├── CLAUDE.md                         # Claude Code 用の全体ルール
├── composer.json
├── deptrac.yaml                      # レイヤー間の依存ルール
└── packages/
    └── Library/
        ├── Shared/
        │   └── Domain/               # 全コンテキスト共通の値オブジェクト（日付など）
        ├── Catalog/                  # 蔵書コンテキスト
        │   ├── Application/
        │   ├── Domain/
        │   └── Infrastructure/
        └── Lending/                  # 貸出コンテキスト
            ├── Application/          # 入口：HTTP・UseCase
            │   └── Loan/
            │       ├── LoanController.php
            │       └── UseCases/
            │           ├── ReturnBookUseCase.php
            │           └── Test/
            │               └── ReturnBookUseCaseTest.php
            ├── Domain/               # 業務ルール：フレームワーク・DB に依存しない
            │   └── Models/
            │       └── Loan/
            │           ├── Loan.php
            │           ├── LoanStatus.php
            │           ├── LoanRepositoryInterface.php
            │           └── Test/
            │               └── LoanTest.php
            └── Infrastructure/       # 外部との接続：DB・外部 API
                ├── Eloquent/
                │   └── LoanModel.php # Eloquent のモデル（Domain の Loan とは別のクラス）
                └── Repositories/
                    ├── EloquentLoanRepository.php
                    └── Test/
                        └── EloquentLoanRepositoryTest.php
```

| レイヤー | 置くもの | 依存してよい先 |
|---|---|---|
| Domain | エンティティ、値オブジェクト、Repository のインターフェース | 同じコンテキストの Domain、Shared の Domain |
| Application | Controller、UseCase | Domain、フレームワーク |
| Infrastructure | Eloquent のモデル、Repository の実装、外部 API クライアント | Domain、Eloquent |

Eloquent のモデルは `Illuminate\Database\Eloquent\Model` を継承します。これをそのままドメインモデルにすると、Domain が Laravel に依存し、`Loan` にカラムやリレーションといった DB の都合も入り込みます。
そこで、Eloquent のモデル（`LoanModel`）は Infrastructure に置き、Domain の `Loan` とは別のクラスにしています。両者の詰め替えは Repository の実装で行います（3 章で書きます）。

## 1. ルールファイルをレイヤーごとに分ける

### GitHub Copilot：`.github/instructions/*.instructions.md`

frontmatter の `applyTo` に対象のパスを書きます。Copilot のコードレビューでは、パス別のルールは PR で変更されたファイルに一致するものだけが使われます（リポジトリ全体向けの `.github/copilot-instructions.md` は常に使われます）。

```markdown:.github/instructions/domain-model.instructions.md
---
applyTo: "packages/Library/**/Domain/Models/**/*.php"
---
# ドメインモデル設計ルール

- コンストラクタは private にし、生成は名前付きの static ファクトリで行う
- 業務ルール違反は BusinessRuleException を投げる
- フレームワーク（Illuminate\*）のクラスを参照しない。Eloquent のモデルも Domain には置かない
- 状態を変えるメソッドは、変更できない状態なら例外を投げる
```

```markdown:.github/instructions/usecase.instructions.md
---
applyTo: "packages/Library/**/Application/**/UseCases/*.php"
---
# UseCase 設計ルール

- 1 UseCase = 1 公開メソッド（__invoke）
- 業務判断はドメインモデルに委ね、UseCase に if で書かない
- 更新はトランザクション内で行う
```

ディレクトリがレイヤーと対応しているので、`applyTo` のパスを書くことが、そのままどのレイヤーのルールかを決めることになります。
たとえば `Loan.php` だけを変えた PR では、ドメインモデルのルールでレビューされます。Controller 向けの OpenAPI の書き方や、Repository 向けのクエリのルールは読み込まれません。

:::message
以前の Copilot のコードレビューは、instruction ファイルを先頭 4,000 文字までしか読みませんでした。この制限は 2026 年 6 月に撤廃されています。ただ、GitHub のドキュメントでは今も「1 ファイルは 1,000 行程度までにする。それより長いと応答の品質が落ちることがある」とされています。
:::

### Claude Code：`.claude/rules/*.md` に `paths` を書く

Claude Code では、`.claude/rules/` に置いたファイルの frontmatter に `paths` を書きます。Claude Code が `paths` に一致するファイルを読み書きしたときだけ、そのルールが読み込まれます。`paths` を書かなければ、起動時に常に読み込まれます。

ルールの本文は `.github/instructions/` にだけ書き、`.claude/rules/` には対象のパスと、どの指示ファイルを読めばよいかだけを書いています。

```markdown:.claude/rules/domain-model.md
---
paths:
  - "packages/Library/**/Domain/Models/**/*.php"
---
このパスのファイルを作成・変更する前に、`.github/instructions/domain-model.instructions.md` を読み、その内容に従うこと。
```

Claude Code はこのルールを読んだあとで指示ファイルを開き、本文に従って作業します。本文が 1 か所にしかないので、ルールを変えるときは `.github/instructions/` だけを直せば済みます。`.claude/rules/` 側を直すのは、ファイルを追加したときや、対象のパスを変えたときだけです。

Copilot の `applyTo` と同じ glob を `paths` に書けば、同じパスのファイルに同じルールが当たります。ただし読み込まれるタイミングは違います。Copilot のコードレビューは変更されたファイルで決まりますが、Claude Code は一致するファイルを読んだだけでも読み込み、そのまま会話の中に残します。たとえば UseCase を直すために `Loan.php` を読むと、ドメインモデルのルールも読み込まれます。

Claude Code には、サブディレクトリに `CLAUDE.md` を置いて、そのディレクトリで作業するときだけ読ませる方法もあります。公式ドキュメントでは、ディレクトリごとに担当者が決まりを持つ場合はこちら、同じルールを散らばった多くのパスに当てたい場合は `.claude/rules` が向いている、と使い分けが書かれています。
レイヤーごとのルールは、`Lending` にも `Catalog` にも同じものを当てたいので、`.claude/rules` のほうが合います。`CLAUDE.md` で同じことをすると、コンテキストの数だけ `UseCases/` などに同じファイルを置くことになります。

### 実際にどれくらい減るか

私たちの PHP の API リポジトリには、パス別の instruction（`.github/instructions/`）が 35 本、合計で約 312 KB あります。変更するファイルの種類ごとに、Copilot のコードレビューで適用される instruction を数えてみました。

- サイズはバイト数で、トークン数ではありません。
- 数えたのはパス別の instruction だけです。`copilot-instructions.md` や `AGENTS.md` のように常に読み込まれるファイルは含めていません。
- 1 種類のファイルだけを変えた PR を想定した値です。複数のレイヤーにまたがる PR では、それぞれのルールが合わせて使われます。

| 編集対象 | 適用される instruction | 全体に対するサイズの割合 |
|---|---|---|
| ドメインモデル | 7 本 | 約 20% |
| UseCase | 6 本 | 約 29% |
| Controller | 5 本 | 約 8% |
| Repository 実装 | 6 本 | 約 13% |

全部を 1 つのファイルにまとめていたら、どのレビューでも 312 KB 分のルールを読ませることになります。分けておけば、Controller だけを変えた PR のレビューで使われるのは 1 割弱です。
差分のレイヤーに関係するルールだけが当たるので、Copilot の指摘がそのレイヤーの責務に沿ったものになり、細かいところまで見てもらえています。

なお、この数字は Copilot のコードレビューでの値です。Claude Code では、上で書いたとおり作業中に読んだファイルの分だけルールが増えていくので、これより多くなります。

## 2. deptrac でレイヤー間の依存を検査する

instruction はあくまで指示なので、AI が守らないこともあります。そこでレイヤー間の依存は deptrac で検査しています。deptrac では、クラスをレイヤーに振り分け、レイヤーごとに依存してよい先を書きます。

以下は貸出（Lending）コンテキストの部分の抜粋です。蔵書（Catalog）コンテキストも同じ形で定義します。

```yaml:deptrac.yaml（抜粋）
deptrac:
  paths:
    - ./packages
  exclude_files:
    - '#.*Test\.php$#' # テストコードは検査しない
  layers:
    - name: SharedDomain
      collectors:
        - type: directory
          value: packages/Library/Shared/Domain/.*
    - name: LendingApplication
      collectors:
        - type: directory
          value: packages/Library/Lending/Application/.*
    - name: LendingDomain
      collectors:
        - type: directory
          value: packages/Library/Lending/Domain/.*
    - name: LendingInfrastructure
      collectors:
        - type: directory
          value: packages/Library/Lending/Infrastructure/.*
    - name: CatalogDomain
      collectors:
        - type: directory
          value: packages/Library/Catalog/Domain/.*
    # 使っているライブラリも、どれかのレイヤーに入れる
    - name: Eloquent
      collectors:
        - type: classNameRegex
          value: '/^Illuminate\\Database\\.*/'
    - name: Framework # Eloquent 以外の Laravel
      collectors:
        - type: classNameRegex
          value: '/^Illuminate\\(?!Database\\).*/'
  ruleset:
    LendingDomain:
      - SharedDomain # Domain は Shared の Domain だけ
    LendingApplication:
      - LendingDomain
      - SharedDomain
      - Framework # Application から Eloquent は使わない
    LendingInfrastructure:
      - LendingDomain
      - SharedDomain
      - Eloquent
```

CI では PHPUnit と一緒に実行しています。

```yaml:.github/workflows/ci.yml（抜粋）
- run: composer install --no-interaction
- run: vendor/bin/deptrac analyse --no-progress --fail-on-uncovered
- run: vendor/bin/phpunit
```

この設定で、次のものが CI で検出されます。

- Domain から Framework や Eloquent のクラスを参照している（Eloquent のモデルを Domain に置いた場合も含む）
- Application から Eloquent のモデルを直接使っている（Repository を通さずに DB を触っている）
- 別のコンテキストの Domain を参照している（`LendingDomain` の ruleset に `CatalogDomain` がないので、貸出のドメインから蔵書のドメインは使えない）
- どのレイヤーにも入っていないクラスを参照している（`--fail-on-uncovered`）

deptrac が検査するのは、定義したレイヤーの間の依存です。`--fail-on-uncovered` を付けないと、どのレイヤーにも入っていないクラスへの依存は違反になりません。たとえば上の設定のままで Domain から `Symfony\*` や `GuzzleHttp\*` のクラスを使っても、CI は通ってしまいます。
`--fail-on-uncovered` を付けると、レイヤーに入っていないクラスを参照した時点で CI が落ちます。その代わり、使っているライブラリはすべてどれかのレイヤーに入れておく必要があります。新しいライブラリを入れたら、`deptrac.yaml` にレイヤーを足し、どのレイヤーから使ってよいかを決めることになります。`DateTimeImmutable` のような PHP の組み込みクラスは、既定では対象外です。

ここまで設定すると、`Loan` を直すときに読む必要があるのは `Lending/Domain` と `Shared/Domain` だけ、という状態を CI で保てます。AI がほかのレイヤーやライブラリへの依存を足してしまっても、PR の段階で気付けます。

PR では、次のように分担しています。

| 仕組み | 強制力 | 見るもの |
|---|---|---|
| deptrac（CI） | 違反すると CI が落ちる | 依存の方向、コンテキストの境界 |
| Copilot のコードレビュー | コメントのみ | レイヤーごとの設計ルール（命名、例外、どこに処理を書くか） |
| 人のレビュー | 承認する | 業務仕様と合っているか |

依存の方向のように機械で判定できることは deptrac に任せているので、Copilot と人のレビューはレイヤーの中の設計に時間を使えます。

### レイヤーを細かく分けると、ルールでチェックしやすくなる

レイヤーを細かく分けると、1 つのクラスが受け持つ責務が 1 つに絞られます。Controller はリクエストを受けて UseCase を呼ぶだけ、UseCase は処理の流れを組み立てるだけ、Repository は保存と取得だけ、といった具合です。
責務が 1 つなら、そのクラスが守るべきことも短く書けます。パスごとにルールファイルを分けておけば、「このレイヤーのクラスなら、これを守っているか」をレビューで 1 つずつ確かめられます。

こうしたルールの中には、静的解析では判定できないものがあります。

| ルールの例 | 静的解析（PHPStan など） | AI のレビュー |
|---|---|---|
| Domain から Eloquent のクラスを参照しない | 判定できる（deptrac） | 判定できる |
| UseCase の `__invoke` 以外に public メソッドを作らない | カスタムルールを書けば判定できる | 判定できる |
| 業務判断を UseCase に if で書かず、ドメインモデルに任せる | 判定できない（その if が業務判断かどうかは、コードの意味を読まないと分からない） | 判定できる |
| Repository の検索で、必ず付けるべき条件が漏れていない | 判定しにくい（どの条件が必要かがエンティティごとに違う） | 判定できる（テーブル定義を読んで確かめる手順をルールに書く） |

PHPStan のような静的解析で細かく検査できるものは、そちらで検査したほうが確実です。ただ、「この if は業務判断か」「この検索に必要な条件は何か」のように、コードの意味を読まないと判断できないルールもあります。自然言語で書いたルールを AI に読ませれば、こうした意味のレベルのチェックもレビューで扱えます。
レイヤーを細かく分けてあると、AI が 1 回のレビューで見る範囲とルールが小さくなるので、この種のチェックも安定させやすいと感じています。

## 3. レイヤーごとにテストの書き方が決まっている

### ドメインモデル：モックなしでパターンを並べる

`Loan`（貸出）は外部に依存しない PHP のクラスで、延滞料金の計算と状態の変更を担当します。

```php:packages/Library/Lending/Domain/Models/Loan/Loan.php
<?php

declare(strict_types=1);

namespace Library\Lending\Domain\Models\Loan;

use Library\Shared\Domain\BusinessRuleException;
use Library\Shared\Domain\Date;

final class Loan
{
    private const int LOAN_DAYS = 14;
    private const int FEE_PER_DAY = 10;
    private const int FEE_CAP = 500;

    private function __construct(
        private readonly LoanId $id,
        private readonly BookId $bookId,
        private readonly Date $borrowedOn,
        private LoanStatus $status,
    ) {
    }

    public static function borrow(LoanId $id, BookId $bookId, Date $borrowedOn): self
    {
        return new self($id, $bookId, $borrowedOn, LoanStatus::貸出中);
    }

    /** 保存済みのデータから組み立て直す（Repository の実装から使う） */
    public static function reconstruct(LoanId $id, BookId $bookId, Date $borrowedOn, LoanStatus $status): self
    {
        return new self($id, $bookId, $borrowedOn, $status);
    }

    public function dueOn(): Date
    {
        return $this->borrowedOn->addDays(self::LOAN_DAYS);
    }

    /** 返却日から延滞料金を計算する（1 日 10 円、上限 500 円） */
    public function overdueFee(Date $returnedOn): int
    {
        $dueOn = $this->dueOn();

        // 期限日までに返していれば延滞料金はかからない
        if (!$returnedOn->isAfter($dueOn)) {
            return 0;
        }

        // ここでは返却日が期限日より後なので、日数は 1 以上になる
        $overdueDays = $dueOn->daysUntil($returnedOn);

        return min($overdueDays * self::FEE_PER_DAY, self::FEE_CAP);
    }

    /** @throws BusinessRuleException */
    public function returnBook(Date $returnedOn): void
    {
        if ($this->status !== LoanStatus::貸出中) {
            throw new BusinessRuleException(
                sprintf('%sの貸出は返却できません。', $this->status->value)
            );
        }

        $this->status = LoanStatus::返却済み;
    }

    public function id(): LoanId { return $this->id; }
    public function bookId(): BookId { return $this->bookId; }
    public function borrowedOn(): Date { return $this->borrowedOn; }
    public function status(): LoanStatus { return $this->status; }
}
```

`Date` は `Shared/Domain` に置いた自作の日付の値オブジェクトです。`isAfter()` は指定した日より後かどうか、`daysUntil()` は指定した日までの日数を返します。

依存がないのでモックは使いません。PHPUnit の DataProvider に境界値を並べれば、パターンを一通り確かめられます。

```php:packages/Library/Lending/Domain/Models/Loan/Test/LoanTest.php（抜粋）
#[CoversClass(Loan::class)]
final class LoanTest extends TestCase
{
    /** @return array<string, array{0: string, 1: int}> */
    public static function 返却日と延滞料金の組み合わせ(): iterable
    {
        return [
            '期限内' => ['2026-04-10', 0],
            '期限ちょうど' => ['2026-04-15', 0],
            '1 日延滞' => ['2026-04-16', 10],
            '上限の手前' => ['2026-05-04', 190],
            '上限ちょうど' => ['2026-06-04', 500],
            '上限超え' => ['2026-07-01', 500],
        ];
    }

    #[Test]
    #[DataProvider('返却日と延滞料金の組み合わせ')]
    public function 返却日から延滞料金が計算されること(string $returnedOn, int $expected): void
    {
        $loan = Loan::borrow(new LoanId('L-001'), new BookId('B-001'), new Date('2026-04-01'));

        self::assertSame($expected, $loan->overdueFee(new Date($returnedOn)));
    }

    #[Test]
    public function 返却済みの貸出は返却できないこと(): void
    {
        $loan = Loan::borrow(new LoanId('L-001'), new BookId('B-001'), new Date('2026-04-01'));
        $loan->returnBook(new Date('2026-04-10'));

        $this->expectException(BusinessRuleException::class);

        $loan->returnBook(new Date('2026-04-11'));
    }
}
```

### UseCase：Repository をモックにして処理の流れを確かめる

UseCase は、Repository から取ってきたドメインモデルのメソッドを呼んで保存するだけです。業務上の判断は `Loan` 側に書きます。

```php:packages/Library/Lending/Application/Loan/UseCases/ReturnBookUseCase.php
final class ReturnBookUseCase
{
    public function __construct(
        private readonly LoanRepositoryInterface $loanRepository,
        private readonly TransactionInterface $transaction,
    ) {
    }

    /** @throws BusinessRuleException */
    public function __invoke(LoanId $loanId, Date $returnedOn): int
    {
        $loan = $this->loanRepository->findById($loanId)
            ?? throw new BusinessRuleException('貸出が見つかりません。');

        $this->transaction->execute(function () use ($loan, $returnedOn): void {
            $loan->returnBook($returnedOn);
            $this->loanRepository->save($loan);
        });

        return $loan->overdueFee($returnedOn);
    }
}
```

依存先はインターフェースなので、テストでは Repository をモックにして、保存されるか、貸出が見つからないときに例外になるか、といった流れを確かめます。DB は使いません。

```php:packages/Library/Lending/Application/Loan/UseCases/Test/ReturnBookUseCaseTest.php（抜粋）
#[Test]
public function 貸出が見つからない場合は例外がスローされること(): void
{
    $repository = $this->createMock(LoanRepositoryInterface::class);
    $repository->method('findById')->willReturn(null);
    $repository->expects(self::never())->method('save');

    $useCase = new ReturnBookUseCase($repository, new FakeTransaction());

    $this->expectException(BusinessRuleException::class);

    $useCase(new LoanId('L-999'), new Date('2026-04-10'));
}
```

延滞料金のパターンはドメインのテストで確かめているので、UseCase のテストでは繰り返しません。

### Repository 実装：Eloquent のモデルとドメインモデルを詰め替える

Infrastructure には、`Illuminate\Database\Eloquent\Model` を継承した Eloquent のモデルを置きます。テーブルとの対応だけを書き、業務ルールは書きません。

```php:packages/Library/Lending/Infrastructure/Eloquent/LoanModel.php
<?php

declare(strict_types=1);

namespace Library\Lending\Infrastructure\Eloquent;

use Illuminate\Database\Eloquent\Model;
use Library\Lending\Domain\Models\Loan\LoanStatus;

/** loans テーブルの Eloquent モデル。Domain の Loan とは別のクラス */
final class LoanModel extends Model
{
    protected $table = 'loans';
    protected $keyType = 'string';
    public $incrementing = false;
    protected $guarded = [];

    protected function casts(): array
    {
        return [
            'borrowed_on' => 'date',
            'status' => LoanStatus::class,
        ];
    }
}
```

Repository の実装は、Domain の `LoanRepositoryInterface` を実装し、Eloquent のモデルと `Loan` を詰め替えます。

```php:packages/Library/Lending/Infrastructure/Repositories/EloquentLoanRepository.php
final class EloquentLoanRepository implements LoanRepositoryInterface
{
    public function findById(LoanId $id): ?Loan
    {
        $model = LoanModel::query()->find($id->value());

        if ($model === null) {
            return null;
        }

        return Loan::reconstruct(
            id: new LoanId($model->id),
            bookId: new BookId($model->book_id),
            borrowedOn: new Date($model->borrowed_on->toDateString()),
            status: $model->status,
        );
    }

    public function save(Loan $loan): void
    {
        LoanModel::query()->updateOrCreate(
            ['id' => $loan->id()->value()],
            [
                'book_id' => $loan->bookId()->value(),
                'borrowed_on' => $loan->borrowedOn()->toString(),
                'status' => $loan->status(),
            ],
        );
    }
}
```

詰め替えの手間は増えますが、その分 `Loan` は Eloquent を知らずに済みます。UseCase とドメインのテストで DB がいらないのも、この分け方のおかげです。DB を使うテストは、この Repository の実装に対してだけ書きます。

### AI にテストを書かせるとき

テストの書き方は、レイヤーごとに次の表のように決めて、`phpunit.instructions.md`（Claude Code では対応するルールファイル）に書いています。AI が書くテストもこの形に揃うので、レビューでもこの表に沿って見ています。

| テスト対象 | 読む範囲 | モック | 確かめること |
|---|---|---|---|
| ドメインモデル | そのモデルと値オブジェクト | 使わない | 業務ルールのパターン |
| UseCase | UseCase と依存先のインターフェース | Repository など | 処理の流れと分岐 |
| Repository 実装 | 実装と Eloquent のモデル | 使わない（DB を使う） | 詰め替えと保存・取得 |

業務ルールが集まっているドメインモデルのテストは、読むファイルが少なく、モックもいらないので、AI にパターンを網羅させやすいと感じています。

## 4. 日本語で指示すると、ドメインが独立したまま作られる

AI には「貸出期間は 14 日。延滞料金は 1 日 10 円で、上限は 500 円」のように、業務の言葉で指示しています。

deptrac が見ているのは依存の向きだけなので、延滞料金の計算を UseCase に書いても deptrac の違反にはなりません。計算を `Loan` に書かせるために、UseCase のルールファイルに「業務判断はドメインモデルに委ね、UseCase に if で書かない」と書き、Copilot のレビューでもこのルールで確認しています。
一方で、`Loan` がフレームワークや DB のクラスを使っていないことは deptrac で確かめています。この 2 つで、`Loan` には業務ルールだけが書かれた状態になっています。

メソッド名やテスト名、enum の値（`貸出中`、`返却済み`）にも業務の言葉が残るので、仕様とコードを突き合わせやすくなりました。DDD でいうユビキタス言語を、AI とのやりとりでもそのまま使えている形です。

## おわりに

クリーンアーキテクチャでレイヤーを分けておくと、変更するときに読む範囲が狭くなります。これは人だけでなく AI にも同じように効いていて、私たちのチームでは、ディレクトリをレイヤーに合わせたうえで、ルールファイルをパスで分け、依存を deptrac で検査しています。
同じように AI と一緒に開発しているチームの参考になればうれしいです。

## 参考

- GitHub Docs「Adding repository custom instructions for GitHub Copilot」（`.github/instructions/*.instructions.md` と `applyTo`）
  https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions
- GitHub Docs「Using custom instructions to unlock the power of Copilot code review」（1 ファイル 1,000 行程度までの推奨）
  https://docs.github.com/en/copilot/tutorials/customize-code-review
- GitHub Changelog「Copilot code review: New configurations and controls」（2026-06-12、4,000 文字制限の撤廃）
  https://github.blog/changelog/2026-06-12-copilot-code-review-new-configurations-and-controls/
- Claude Code Docs「Manage Claude's memory」（`.claude/rules` の `paths`）
  https://code.claude.com/docs/en/memory
- Claude Code Docs「Large codebases」（ディレクトリ別 CLAUDE.md と `.claude/rules` の使い分け）
  https://code.claude.com/docs/en/large-codebases
- deptrac
  https://github.com/deptrac/deptrac
