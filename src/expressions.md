# 式 {#expressions}

## ブロック {#blocks}

ブロック式では、他のスタイル規則に基づいて1行で書く条件を満たす場合を除き、最初の`{`の後と最後の`}`の前に改行を入れなければなりません。

ブロックの前にあるキーワード（`unsafe`や`async`など）は、開き波括弧と同じ行に置き、キーワードと開き波括弧の間にスペースを1つ入れなければなりません。ブロックの内容はインデントしてください。

```rust
fn block_as_stmt() {
    a_call();

    {
        a_call_inside_a_block();

        // ブロック内のコメント
        the_value
    }
}

fn block_as_expr() {
    let foo = {
        a_call_inside_a_block();

        // ブロック内のコメント
        the_value
    };
}

fn unsafe_block_as_stmt() {
    a_call();

    unsafe {
        a_call_inside_a_block();

        // ブロック内のコメント
        the_value
    }
}
```

ブロックに属性がある場合は、ブロックの前の独立した行に置いてください。

```rust
fn block_as_stmt() {
    #[an_attribute]
    {
        #![an_inner_attribute]

        // ブロック内のコメント
        the_value
    }
}
```

どちらの波括弧と同じ行にもコメントを書かないようにしてください。

空のブロックは`{}`と書いてください。

以下の場合は、ブロックを1行に書いてください。

- 式の位置（文の位置ではない）で使われているか、文の位置にあるunsafeブロックである
- 単一行の式を1つ含み、文を含まない
- コメントを含まない

単一行のブロックでは、開き波括弧の後と閉じ波括弧の前にスペースを入れてください。

例：

```rust
fn main() {
    // 単一行
    let _ = { a_call() };
    let _ = unsafe { a_call() };

    // 1行にすることは許されない
    // 文の位置。
    {
        a_call()
    }

    // 文を含む
    let _ = {
        a_call();
    };
    unsafe {
        a_call();
    }

    // コメントを含む
    let _ = {
        // コメント
    };
    let _ = {
        // コメント
        a_call()
    };

    // 複数行
    let _ = {
        a_call();
        another_call()
    };
    let _ = {
        a_call(
            an_argument,
            another_arg,
        )
    };
}
```

## クロージャ {#closures}

最初の`|`の前には余分なスペースを入れないでください（ただし、クロージャの前に`move`などのキーワードが付いている場合を除きます）。2つ目の`|`とクロージャの式の間にはスペースを入れてください。`|`の間では関数定義の構文を使用しますが、可能な場合は型を省略してください。

可能であれば、囲みの`{}`なしでクロージャを使用してください。戻り値の型がある場合、文がある場合、クロージャ内にコメントがある場合、または本体の式が複数行にわたる制御フロー式である場合は、`{}`を付けてください。波括弧を使う場合は、上記のブロックの規則に従ってください。例：

```rust
|arg1, arg2| expr

move |arg1: i32, arg2: i32| -> i32 {
    expr1;
    expr2
}

|| Foo {
    field1,
    field2: 0,
}

|| {
    if true {
        blah
    } else {
        boo
    }
}

|x| unsafe {
    expr
}
```

## 構造体リテラル {#struct-literals}

構造体リテラルが*小さい*場合は、1行にフォーマットし、末尾のカンマを使わないでください。そうでない場合は、複数行に分割し、各フィールドをブロックインデントしたそれぞれの行に置き、末尾にカンマを付けてください。

各`field: value`のエントリでは、コロンの後にのみスペースを入れてください。

開き波括弧の前にはスペースを入れてください。単一行の形式では、開き波括弧の後と閉じ波括弧の前にスペースを入れてください。

```rust
Foo { field1, field2: 0 }
let f = Foo {
    field1,
    field2: an_expr,
};
```

関数型レコード更新構文はフィールドと同様に扱いますが、決して末尾にカンマを付けてはいけません。`..`の後にスペースを入れないでください。

```rust
let f = Foo {
    field1,
    ..an_expr
};
```

## ユニットリテラル {#unit-literals}

ユニットリテラル`()`の開き丸括弧と閉じ丸括弧の間では決して改行しないでください。これは、閉じ丸括弧が最大行幅を超える場合でも適用されます。

## タプルリテラル {#tuple-literals}

可能な場合は単一行の形式を使用してください。開き丸括弧と最初の要素の間や、最後の要素と閉じ丸括弧の間にスペースを入れないでください。要素はカンマとそれに続くスペースで区切ってください。

単一行の形式が不可能な場合は、タプルを複数行にわたって書き、タプルの各要素をブロックインデントしたそれぞれの行に置き、末尾にカンマを付けてください。

```rust
(a, b, c)

let x = (
    a_long_expr,
    another_very_long_expr,
);
```

## タプル構造体リテラル {#tuple-struct-literals}

識別子と開き丸括弧の間にスペースを入れないでください。それ以外は、タプルリテラルの規則に従ってください。

```rust
Foo(a, b, c)

let x = Foo(
    a_long_expr,
    another_very_long_expr,
);
```

## 列挙型リテラル {#enum-literals}

各種の構造体リテラルのフォーマット規則に従ってください。列挙型がプレリュードにある場合を除き、列挙型の名前を修飾名として使うことを優先してください。

```rust
Foo::Bar(a, b)
Foo::Baz {
    field1,
    field2: 1001,
}
Ok(an_expr)
```

## 配列リテラル {#array-literals}

小さい配列リテラルは1行に書いてください。開き角括弧と最初の要素の間や、最後の要素と閉じ角括弧の間にスペースを入れないでください。要素はカンマとそれに続くスペースで区切ってください。

繰り返し初期化子を使う場合は、セミコロンの後にのみスペースを入れてください。

`vec!`や同様の配列風マクロを使う場合にも同じ規則を適用してください。そのようなマクロには常に角括弧を使用してください。例：

```rust
fn main() {
    let x = [1, 2, 3];
    let y = vec![a, b, c, d];
    let a = [42; 10];
}
```

複数行に分割しなければならない配列で、繰り返し初期化子を使う場合は、`;`の前ではなく後で改行してください。それ以外の場合は、以下の関数呼び出しの規則に従ってください。いずれの場合も、初期化子の内容をブロックインデントし、開き角括弧の後と閉じ角括弧の前に改行を入れてください。

```rust
fn main() {
    [
        a_long_expression();
        1234567890
    ]
    let x = [
        an_expression,
        another_expression,
        a_third_expression,
    ];
}
```

## 配列のアクセス、インデックス、スライス {#array-accesses-indexing-and-slicing}

角括弧の前後にスペースを入れないでください。可能な場合は改行を避けてください。対象の式と開き角括弧の間では決して改行しないでください。インデックスの式を後続の行に改行しなければならない場合や、インデックスの式自体が複数行にわたる場合は、インデックスの式をブロックインデントし、開き角括弧の後と閉じ角括弧の前に改行を入れてください。

例：

```rust
fn main() {
    foo[42];
    &foo[..10];
    bar[0..100];
    foo[4 + 5 / bar];
    a_long_target[
        a_long_indexing_expression
    ];
}
```

## 単項演算 {#unary-operations}

単項演算子とそのオペランドの間にスペースを入れないでください（つまり、`! x`ではなく`!x`とします）。ただし、`&mut`の後にはスペースを入れなければなりません。単項演算子とそのオペランドの間での改行は避けてください。

## 二項演算 {#binary-operations}

二項演算子の前後にはスペースを入れてください（つまり、`x+1`ではなく`x + 1`とします）（`=`や、`+=`、`*=`などの他の代入演算子も含みます）。

比較演算子については、`T op U`に対して`&T op &U`も実装されているため、`t: &T`と`u: U`がある場合は、`t op &u`よりも`*t op u`を優先してください。一般に、式の中では、必要な場合（例えば不必要に高コストな操作を避けるためなど）を除き、参照を取るよりも参照外しを優先してください。

丸括弧は惜しまず使用し、優先順位を理由に必ずしも省略しないでください。ツールは丸括弧を自動的に挿入したり削除したりすべきではありません。優先順位を示すためにスペースを使わないでください。

改行する場合は、後続の各行をブロックインデントしてください。代入演算子の場合は演算子の後で改行し、それ以外のすべての演算子の場合は演算子を後続の行に置いてください。各部分式はそれぞれ独立した行に置いてください。

```rust
foo_bar
    + bar
    + baz
    + qux
    + whatever
```

他の二項演算子よりも、代入演算子（`=`または`+=`など）で改行することを優先してください。

### キャスト（`as`） {#casts-as}

`as`キャストは二項演算子と同様にフォーマットしてください。特に、`as`の前後には常にスペースを入れ、改行する場合は`as`の前で（決して後ではなく）改行し、後続の行をブロックインデントしてください。右辺の型は、型の規則を使ってフォーマットしてください。

ただし、他の二項演算子とは異なり、改行が必要な一連の`as`キャストを連ねる場合で、最初の`as`の前で改行すれば残りが次の行に収まるときは、後続の`as`の前では改行せず、一連の型をすべて同じ行に置いたままにしてください。

```rust
let cstr = very_long_expression()
    as *const str as *const [u8] as *const std::os::raw::c_char;
```

後続の行でも改行が必要な場合は、他の二項演算子と同様に、各`as`の前で改行してブロックインデントしてください。

## 制御フロー {#control-flow}

`if`式や`while`式に余分な丸括弧を含めないでください。

```rust
if true {
}
```

は、

```rust
if (true) {
}
```

よりも優れています。

算術式や論理式が理解しやすくなる場合は、余分な丸括弧を含めてください（`(x * 15) + (y * 20)`は問題ありません）。

## 関数呼び出し {#function-calls}

関数名と開き丸括弧の間にスペースを入れないでください。

引数とその後に続くカンマの間にスペースを入れないでください。

引数とその前にあるカンマの間にはスペースを入れてください。

呼び出し対象の式の中では改行しないことを優先してください。

引数のない関数呼び出し（`func()`のような引数なしの関数呼び出し）では、丸括弧の内側で決して改行せず、丸括弧の間に決してスペースを入れないでください。引数のない関数呼び出しは常に単一行の呼び出しとして書き、決して複数行の呼び出しにしないでください。これは、閉じ丸括弧が最大行幅を超える場合でも適用されます。

### 単一行の呼び出し {#single-line-calls}

関数名と開き丸括弧の間、開き丸括弧と最初の引数の間、最後の引数と閉じ丸括弧の間にスペースを入れないでください。

最後の引数の後にカンマを付けないでください。

```rust
foo(x, y, z)
```

### 複数行の呼び出し {#multi-line-calls}

関数呼び出しが*小さく*ない場合、そうしないと最大幅を超えてしまう場合、またはいずれかの引数や呼び出し対象が複数行である場合は、呼び出しを複数行にわたってフォーマットしてください。この場合、各引数をブロックインデントしたそれぞれの行に置き、開き丸括弧の後と閉じ丸括弧の前で改行し、末尾にカンマを付けてください。

```rust
a_function_call(
    arg1,
    a_nested_call(a, b),
)
```

## メソッド呼び出し {#method-calls}

呼び出しについては関数の規則に従ってください。

`.`の前後にスペースを入れないでください。

```rust
x.foo().bar().baz(x, y, z);
```

## マクロの使用 {#macro-uses}

マクロが他の構文要素と同様にパースできる場合は、それらの構文要素と同様にフォーマットしてください。例えば、マクロの使用`foo!(a, b, c)`は（`!`を無視すれば）関数呼び出しと同様にパースできるため、関数呼び出しの規則を使ってフォーマットしてください。

スタイルガイドは、言語や標準ライブラリにある特定のマクロについては個別のフォーマットを定義しています。スタイルガイドは、たとえ言語や標準ライブラリのマクロに似ていても、サードパーティのマクロのフォーマットは定義しません。

### フォーマット文字列マクロ {#format-string-macros}

フォーマット文字列を受け取るマクロでは、他のすべての引数が*小さい*場合、フォーマット文字列より前の引数を収まるなら1行にフォーマットし、フォーマット文字列より後の引数も収まるなら1行にフォーマットし、フォーマット文字列はそれ単独の行に置いてください。引数が小さくない場合や収まらない場合は、関数と同様に各引数をそれぞれ独立した行に置いてください。例：

```rust
println!(
    "Hello {} and {}",
    name1, name2,
);

assert_eq!(
    x, y,
    "x and y were not equal, see {}",
    reason,
);
```

## フィールドとメソッド呼び出しのチェーン {#chains-of-fields-and-method-calls}

チェーンとは、フィールドアクセス、メソッド呼び出し、try演算子`?`の使用、またはそれらの組み合わせの連続です。例：`a.b.c().d`や`foo?.bar().baz?`。

チェーンが「小さい」もので、かつ1行にフォーマットすることが可能であれば、1行にフォーマットしてください。複数行にフォーマットする場合は、チェーン内の各フィールドアクセスやメソッド呼び出しをそれぞれ独立した行に置き、`.`の前と`?`の後で改行してください。後続の各行はブロックインデントしてください。

```rust
let foo = bar
    .baz?
    .qux();
```

最初の要素の最後の行の長さとそのインデントの合計が、2行目のインデント以下である場合は、収まるなら1行目と2行目を結合してください。この規則を再帰的に適用してください。

```rust
x.baz?
    .qux()

x.y.z
    .qux()

let foo = x
    .baz?
    .qux();

foo(
    expr1,
    expr2,
).baz?
    .qux();
```

### 複数行の要素 {#multi-line-elements}

チェーン内のいずれかの要素が複数行にわたってフォーマットされる場合は、その要素とそれ以降のすべての要素をそれぞれ独立した行に置いてください。

```rust
a.b.c()?
    .foo(
        an_expr,
        another_expr,
    )
    .bar
    .baz
```

上の例では、チェーンと関数呼び出しによるブロックインデントがあることに注意してください。

一部の要素を複数行にし、一部の要素を1行にするよりも、チェーン全体を複数行のスタイルにして各要素を1行にフォーマットすることを優先してください。例：

```rust
// より良い
self.pre_comment
    .as_ref()
    .map_or(false, |comment| comment.starts_with("//"))

// より悪い
self.pre_comment.as_ref().map_or(
    false,
    |comment| comment.starts_with("//"),
)
```

## 制御フロー式 {#control-flow-expressions}

このセクションでは、`for`式と`loop`式、および`if`式と`while`式とそれらの部分式の変種を扱います。これには、単一の`let`部分式を持つもの（つまり`if let`と`while let`）や、「let-chain」（1つ以上の`let`部分式と1つ以上のbool型の条件を持つもの、つまり`if a && let Some(b) = c`）も含まれます。

キーワード、最初の句、ブロックの開き波括弧は、収まる場合はすべて1行に置いてください。ブロックには通常の[ブロックのフォーマット](#blocks)の規則を適用してください。

`else`要素がある場合は、閉じ波括弧、`else`、それに続く句、開き波括弧をすべて同じ行に置き、`else`キーワードの前後にスペースを1つずつ入れてください。

```rust
if ... {
    ...
} else {
    ...
}

if let ... {
    ...
} else if ... {
    ...
} else {
    ...
}
```

制御行を改行する必要がある場合は、`if`式や`while`式の中で収まらない`let`部分式については`=`の後で、`for`式については`in`の前で改行することを優先してください。次の行はブロックインデントすべきです。何らかの理由で制御行が改行される場合、開き波括弧はインデントせずに独立した行に置くべきです。例：

```rust
while let Some(foo)
    = a_long_expression
{
    ...
}

for foo
    in a_long_expression
{
    ...
}

if a_long_expression
    && another_long_expression
    || a_third_long_expression
{
    ...
}

if let Some(a) = b
    && another_long_expression
    && a_third_long_expression
{
    // ...
}

if let Some(relatively_long_thing)
    = a_long_expression
    && another_long_expression
    && a_third_long_expression
{
    // ...
}

if some_expr
    && another_long_expression
    && let Some(relatively_long_thing) =
        a_long_long_long_long_long_long_really_reallllllllllyyyyyyy_long_expression
    && a_third_long_expression
{
    // ...
}
```

let-chainの制御行は、2つの句のみで構成され、1つ目の左辺のオペランドがリテラルまたは`ident`（任意の数の前置単項演算子が前に付いていてもよい）であり、2つ目の右辺のオペランドが単一行の`let`句である場合に限り、1行にフォーマットすることが許されます。それ以外の場合は、制御行を改行し、上記の規則に従ってフォーマットしなければなりません。例：

```rust
if a && let Some(b) = foo() {
    // ...
}

if true && let Some(b) = foo() {
    // ...
}

let operator = if !from_hir_call && let Some(p) = parent {
    // ...
};

if let Some(b) = foo()
    && a
{
    // ..
}

if foo()
    && let Some(b) = bar
{
    // ...
}

if gen_pos != GenericArgPosition::Type
    && let Some(b) = gen_args.bindings.first()
{
    // ..
}
```

最初の句が複数行にわたり、1つ以上の閉じ丸括弧、閉じ角括弧、閉じ波括弧で終わり、その行に他に何もなく、かつその行が制御フロー式の最初の行のインデントより深くインデントされていない場合は、ブロックの開き波括弧を、前にスペースを入れて同じ行に置いてください。例：

```rust
if !self.config.file_lines().intersects(
    &self.codemap.lookup_line_range(
        stmt.span,
    ),
) {  // 開き波括弧は最初の句と同じ行に置く。
    ...
}
```

### 単一行の`if else` {#single-line-if-else}

`if else`または`if let else`が、式の文脈で現れ（つまり独立した文ではなく）、`else`句を1つだけ含み、かつ*小さい*場合は、1行に置いてください。

```rust
let y = if x { 0 } else { 1 };

// 複数行にしなければならない例。
let y = if something_very_long {
    not_small
} else {
    also_not_small
};

if x {
    0
} else {
    1
}
```

## match {#match}

判別対象の式の内部では改行しないことを優先してください。開き波括弧の後と閉じ波括弧の前では常に改行してください。matchのアームは1段ブロックインデントしてください。

```rust
match foo {
    // アーム
}

let x = match foo.bar.baz() {
    // アーム
};
```

matchのアームには、ブロックを使わない場合に限り、末尾のカンマを付けてください。

matchのアームのパターンを決して`|`で始めないでください。

```rust
match foo {
    // こうしないこと。
    | foo => bar,
    // これも。
    | a_very_long_pattern
    | another_pattern
    | yet_another_pattern
    | a_fourth_pattern => {
        ...
    }
}
```

こちらを優先してください。

```rust
match foo {
    foo => bar,
    a_very_long_pattern
    | another_pattern
    | yet_another_pattern
    | a_fourth_pattern => {
        ...
    }
}
```

可能な場合は、matchのアームの左辺（`=>`より前）を分割することは避けてください。matchのアームの右辺を同じ行に置く場合は、（ブロックが空である場合を除き）決してブロックを使わないでください。

右辺が複数の文で構成される場合、行コメントがある場合、または行の始まりが左辺と同じ行に収まらない場合は、ブロックを使用してください。単一のマクロ呼び出しを含む右辺のブロックは、その展開形に末尾のセミコロンが含まれる可能性があるため、平坦化しないでください。

ブロックのアームの本体はブロックインデントしてください。

例：

```rust
match foo {
    foo => bar,
    a_very_long_pattern | another_pattern if an_expression() => {
        no_room_for_this_expression()
    }
    foo => {
        // コメント。
        an_expression()
    }
    foo => {
        let a = statement();
        an_expression()
    }
    bar => {}
    // 最後の項目に末尾のカンマ。
    foo => bar,
    baz => qux!(),
    lorem => {
        ipsum!()
    }
}
```

本体が行コメントを含まない単一の式であり、制御フロー式でもない場合は、左辺と同じ行から始めてください。そうでない場合は、ブロックの中に置かなければなりません。例：

```rust
match foo {
    // 結合可能な式。
    foo => a_function_call(another_call(
        argument1,
        argument2,
    )),
    // 結合可能でない式
    bar => {
        a_function_call(
            another_call(
                argument1,
                argument2,
            ),
            another_argument,
        )
    }
}
```

### 改行 {#line-breaking}

matchのアームの右辺にブロック形式を使うことで左辺の改行を避けられる場合は、そうしてください。

```rust
    // 次の行が最大幅に収まらないと仮定する
    a_very_long_pattern | another_pattern => ALongStructName {
        ...
    },
    // こちらを優先する
    a_very_long_pattern | another_pattern => {
        ALongStructName {
            ...
        }
    }
    // パターンを分割するよりも。
```

本体のブロック形式を使わずに`=>`の後で改行することは決してしないでください。

左辺を分割しなければならず、かつ`if`句がある場合は、`if`の前で改行してブロックインデントしてください。この場合、常にブロックの本体を使い、本体を新しい行から始めてください。

```rust
    a_very_long_pattern | another_pattern
        if expr =>
    {
        ...
    }
```

パターンを改行する必要がある場合は、パターンの各句を追加のインデントなしでそれぞれ独立した行に置き、`|`の前で改行してください。`if`句がある場合は、上記の形式を使用してください。

```rust
    a_very_long_pattern
    | another_pattern
    | yet_another_pattern
    | a_forth_pattern => {
        ...
    }
    a_very_long_pattern
    | another_pattern
    | yet_another_pattern
    | a_forth_pattern
        if expr =>
    {
        ...
    }
```

パターンが複数行であり、最後の行の幅がインデントよりも小さい場合は、`if`句を新しい行に置かないでください。例：

```rust
    Token::Dimension {
         value,
         ref unit,
         ..
    } if num_context.is_ok(context.parsing_mode, value) => {
        ...
    }
```

パターン内のすべての句が*小さい*ものの、パターン全体が1行に収まらない場合は、1行にできるだけ多くの句を置いて、パターンを複数行にわたってフォーマットしてください。この場合も、`|`の前で改行してください。

```rust
    foo | bar | baz
    | qux => {
        ...
    }
```

パターンの句が1行に収まり、かつ以下の文法における「small」に一致する場合、その句は*小さい*と定義します。

```
small:
    - small_no_tuple
    - unary tuple constructor: `(` small_no_tuple `,` `)`
    - `&` small

small_no_tuple:
    - single token
    - `&` small_no_tuple
```

例えば、`&&Some(foo)`は一致しますが、`Foo(4, Bar)`は一致しません。

## 結合可能な式 {#combinable-expressions}

関数呼び出しが単一の引数を持ち、その引数が複数行にわたってフォーマットされる場合、結果が収まるなら、外側の呼び出しを単一行の呼び出しであるかのようにフォーマットしてください。丸括弧で区切られた、複数行でブロックインデントされた部分式のリストを持つ同様の式（例えば、マクロやタプル構造体リテラル）にも、同じ結合の挙動を適用してください。例：

```rust
foo(bar(
    an_expr,
    another_expr,
))

let x = foo(Bar {
    field: whatever,
});

foo(|param| {
    action();
    foo(param)
})

let x = combinable([
    an_expr,
    another_expr,
]);

let arr = [combinable(
    an_expr,
    another_expr,
)];
```

この挙動を再帰的に適用してください。

複数の引数を持つ関数で、最後の引数が明示的なブロックを持つ複数行のクロージャであり、他にクロージャの引数がなく、すべての引数とクロージャの最初の行が1行目に収まる場合は、同じ結合の挙動を使用してください。

```rust
foo(first_arg, x, |param| {
    action();
    foo(param)
})
```

## 範囲 {#ranges}

範囲にスペースを入れないでください。例：`0..10`、`x..=y`、`..x.len()`、`foo..`。

上限と下限の両方を持つ範囲を書く場合で、範囲の内部で改行しなければならないときは、範囲演算子の前で改行し、2行目をブロックインデントしてください。

```rust
a_long_expression
    ..another_long_expression
```

優先順位を示すために、いずれかの境界が複合式である場合は、それを丸括弧で囲んでください。例：`..(x + 1)`、`(x.f)..(x.f.len())`、`0..(x - 10)`。

## 16進数リテラル {#hexadecimal-literals}

16進数リテラルには大文字と小文字のどちらを使ってもかまいませんが、同じリテラルの中で混在させてはいけません。プロジェクトはすべてのリテラルで同じ大文字・小文字を使うべきですが、私たちはどちらを推奨することもしません。

## パターン {#patterns}

パターンは、それに対応する式と同様にフォーマットしてください。matchのアームにおけるパターンの追加のフォーマットについては、`match`のセクションを参照してください。
