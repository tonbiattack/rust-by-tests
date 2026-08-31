# Rust by Tests 教材拡張ガイド

## 目的

Rust by Tests は、Rustの言語仕様・標準ライブラリ・代表的な機能の挙動を、実行可能なテストやコンパイル結果から理解する教材とします。

単なる「Rustの難しいところ集」ではなく、以下の3種類を扱います。

- **Pitfall**: 間違えやすい、予想と結果がズレやすい挙動
- **Behavior**: Rustを使ううえで重要な仕様・標準APIの挙動
- **Concept**: Rust固有の考え方を、テストやコンパイル結果から理解できるテーマ

ただし、一般的な文法入門サイトにはしません。

## 最重要方針

Rustでは「実行時の挙動」だけでなく、**コンパイルできる / できないこと自体が重要な仕様**です。

そのため、通常の実行テストに加えて、コンパイル失敗を教材として扱うことを許容します。

例:

- move後の値を使えない
- mutable borrowとimmutable borrowを同時に成立させられない
- lifetimeが不足する参照を返せない
- `Send` / `Sync` 制約を満たさない型をthreadへ渡せない

可能なら `trybuild`、compile-fail doctest、または同等の仕組みを使い、**期待するコンパイルエラーも再現可能なテストとして固定**してください。

## テーマ選定基準

以下のいずれかに該当するものを教材対象とします。

### Pitfall

- 見た目から所有権移動の有無を判断しにくい
- `Copy` と move の差
- `String` と `&str` の違い
- `Option` / `Result` の扱いでミスしやすい
- iteratorのlazy evaluation
- `Rc` / `Arc` / `RefCell` / `Mutex` の違い
- `async` のFutureが実行されるタイミング

### Behavior

- ownership / borrowing
- pattern matching
- enum
- trait
- iterator
- collection
- error handling
- smart pointer
- thread / channel
- async / await

など、Rustを実務で使ううえで重要な挙動。

### Concept

Rust特有の設計思想を、コードで観測できるものを優先します。

例:

- ownership
- borrowing
- lifetime
- zero-cost abstraction
- algebraic data type
- trait based polymorphism
- interior mutability
- shared ownership
- fearless concurrency

## 優先テーマ

### Priority A: Rustらしさが強い

最優先で追加を検討してください。

- ownership: move
- `Copy` trait
- borrow / mutable borrow
- borrow checker
- lifetime
- `String` / `&str`
- slice
- `Option<T>`
- `Result<T, E>`
- `?` operator
- enum + pattern matching
- `match`
- `if let` / `let else`
- trait
- trait bound
- generic
- associated type
- `Box<T>`
- `Rc<T>`
- `Arc<T>`
- `RefCell<T>`
- interior mutability
- `Mutex<T>` / `RwLock<T>`
- `Send` / `Sync`
- thread
- channel

### Priority B: 標準API・実務で重要

- `Vec<T>`
- `HashMap<K, V>`
- ownershipを伴うcollection操作
- `Iterator`
- `map` / `filter` / `collect`
- iteratorのlazy evaluation
- `IntoIterator`
- `From` / `Into`
- `TryFrom` / `TryInto`
- `AsRef`
- `Borrow`
- `Deref`
- `Drop`
- closure capture
- `Fn` / `FnMut` / `FnOnce`
- error source chain
- custom error
- `Default`
- `Clone`
- `PartialEq` / `Eq`
- `PartialOrd` / `Ord`
- `Hash`

### Priority C: 発展テーマ

- async / await
- Future
- task polling
- pinning
- `Pin`
- `Cow`
- phantom type
- `PhantomData`
- newtype pattern
- typestate pattern
- macro_rules!
- procedural macroは仕組みの理解価値が高い場合のみ
- unsafe Rust

`unsafe` は重要ですが、単なる危険コード集にはしません。safe Rustが何を保証していて、どの保証をunsafe側が引き受けるのかを観測できるテーマだけを扱います。

## 入れないテーマ

以下は原則追加しません。

- `let x = 1` のような単純な変数宣言
- 単純な四則演算
- `if` / `for` の基本構文だけを説明する内容
- Cargoコマンドの紹介だけの内容
- 外部crateの使い方だけを説明する内容
- フレームワーク依存のチュートリアル
- コンパイルエラーを大量に並べるだけで、仕様理解につながらない内容

## 他言語版からの移植について

Java / Go / TypeScript / Python版のテーマを機械的に移植しないでください。

例えば「null」をそのままRustへ持ち込むのではなく、Rustでは `Option<T>` として、

- 値がない状態を型でどう表すか
- `Some` / `None` をどう分岐するか
- `unwrap` と安全な処理の違い

といったRust固有の問いへ置き換えます。

同様に、例外ではなく `Result`、GC前提の共有参照ではなく ownership / `Rc` / `Arc` など、Rustらしいモデルを優先してください。

## 各教材の基本構成

可能な限り、各テーマを以下で構成してください。

1. 最小のSource
2. 実行可能なTest、またはcompile-fail test
3. 期待結果
4. なぜその結果になるのか
5. 実務での注意点
6. Pitfall / Behavior / Concept の分類

実行時テーマは `cargo test` で検証できるようにしてください。

コンパイル失敗テーマは、単なるコメントではなく、可能な限り自動テストで期待する失敗を固定してください。

## テーマ追加時の判断基準

追加前に以下を確認してください。

- このテーマでRustの理解が一段深くなるか
- テストまたはコンパイル結果として観測できるか
- 一つのテーマに焦点を絞れているか
- 外部サービスなしで再現できるか
- Rust固有の価値があるか
- 既存教材と重複していないか

一つでも弱い場合は、追加を見送るかテーマを絞ってください。

## 完了条件

教材を実装する場合は、最低限以下を満たしてください。

- `cargo test` が成功する
- compile-fail教材がある場合、その期待結果も自動検証される
- `cargo fmt --check` が成功する
- `cargo clippy` で重大な警告がない
- SourceとTestが対応している
- 教材サイトを作る場合、表示コードと実際の検証コードを一致させる
- README / 学習ガイド / メタデータが実装と一致する

## 最終判断

テーマ数を増やすこと自体を目的にしないでください。

**「このコードまたはコンパイル結果を見ることで、Rustの型・所有権・メモリ安全性・並行処理の理解が一段深くなるか」**

を最終的な追加基準とします。
