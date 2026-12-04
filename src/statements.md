# 文 {#statements}

## let文 {#let-statements}

`:`の後と、`=`の両側に（それらが存在する場合）スペースを入れてください。セミコロンの前にはスペースを入れないでください。

```rust
// コメント。
let pattern: Type = expr;

let pattern;
let pattern: Type;
let pattern = expr;
```

可能であれば、宣言を1行にフォーマットしてください。それが不可能な場合、宣言が2行に収まるなら、`=`の後で分割してみてください。式はブロックインデントしてください。

```rust
let pattern: Type =
    expr;
```

それでも最初の行が1行に収まらない場合は、`:`の後で分割し、ブロックインデントを使用してください。`:`の後で改行しても型が複数行を必要とする場合は、[結合規則](expressions.html#combinable-expressions)に従い、型の最初の行を`:`と同じ行に置いてください。

```rust
let pattern:
    Type =
    expr;
```

例：

```rust
let Foo {
    f: abcd,
    g: qwer,
}: Foo<Bar> =
    Foo { f, g };

let (abcd,
    defg):
    Baz =
{ ... }
```

式が複数行にわたる場合、式の最初の行が残りのスペースに収まるなら、それは`=`と同じ行に置き、式の残りの部分はそれ以上インデントしません。最初の行が収まらない場合は、式を後続の行に置き、ブロックインデントしてください。式がブロックであり、かつ型またはパターンが複数行にわたる場合は、開き波括弧を新しい行に、インデントせずに置いてください（これにより、ブロックの内部と型が区別されます）。そうでない場合、開き波括弧は`=`の後に続けます。

例：

```rust
let foo = Foo {
    f: abcd,
    g: qwer,
};

let foo =
    ALongName {
        f: abcd,
        g: qwer,
    };

let foo: Type = {
    an_expression();
    ...
};

let foo:
    ALongType =
{
    an_expression();
    ...
};

let Foo {
    f: abcd,
    g: qwer,
}: Foo<Bar> = Foo {
    f: blimblimblim,
    g: blamblamblam,
};

let Foo {
    f: abcd,
    g: qwer,
}: Foo<Bar> = foo(
    blimblimblim,
    blamblamblam,
);
```

### elseブロック（let-else文） {#else-blocks-let-else-statements}

let文は`else`要素を含むことができ、その場合はlet-else文になります。この場合、`else`ブロックより前の要素（つまり`let pattern: Type = initializer_expr`の部分）には、常に[他のlet文](#let-statements)について説明したものと同じフォーマット規則を適用してください。

以下のすべてが真である場合は、let-else文全体を1行にフォーマットしてください。

* 文全体が*短い*
* `else`ブロックが単一行の式のみを含み、文を含まない
* `else`ブロックがコメントを含まない
* `else`ブロックより前のlet文の要素を1行にフォーマットできる

```rust
let Some(1) = opt else { return };
```

そうでない場合、let-else文にはいくつかの改行が必要です。

let-else文を複数行に分割する場合、`else`と`{`の間では決して改行せず、`}`の前では常に改行してください。

`else`より前のlet文の要素を1行にフォーマットできるものの、let-else全体は1行に置く条件を満たさない場合は、`else {`を初期化式と同じ行にスペースを1つ挟んで置き、`{`の後で改行してください。閉じ波括弧`}`は`let`に揃えてインデントし、内部のブロックはさらに1段インデントしてください。

```rust
let Some(1) = opt else {
    return;
};

let Some(1) = opt else {
    // nope
    return
};
```

`else`より前のlet文の要素を1行にフォーマットできるものの、`else {`が同じ行に収まらない場合は、`else`の前で改行してください。

```rust
    let Some(x) = some_really_really_really_really_really_really_really_really_really_long_name
    else {
        return;
    };
```

初期化式が複数行にわたる場合は、以下のすべてが真である場合に限り、`else`キーワードとブロックの開き波括弧（つまり`else {`）を、初期化式の終わりと同じ行にスペースを1つ挟んで置いてください。

* 初期化式が1つ以上の閉じ丸括弧、閉じ角括弧、閉じ波括弧で終わっている
* その行に他に何もない
* その行のインデントレベルが、最初の`let`キーワードと同じである

例：

```rust
let Some(x) = y.foo(
    "abc",
    fairly_long_identifier,
    "def",
    "123456",
    "string",
    "cheese",
) else {
    bar()
}
```

そうでない場合は、`else`キーワードと開き波括弧を、初期化式の終わりの次の行に置き、`else`キーワードを`let`キーワードと同じインデントレベルにしてください。

例：

```rust
fn main() {
    let Some(x) = abcdef()
        .foo(
            "abc",
            some_really_really_really_long_ident,
            "ident",
            "123456",
        )
        .bar()
        .baz()
        .qux("fffffffffffffffff")
    else {
        return
    };

    let Some(aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa) =
        bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
    else {
        return;
    };

    let LongStructName(AnotherStruct {
        multi,
        line,
        pattern,
    }) = slice.as_ref()
    else {
        return;
    };

    let LongStructName(AnotherStruct {
        multi,
        line,
        pattern,
    }) = multi_line_function_call(
        arg1,
        arg2,
        arg3,
        arg4,
    ) else {
        return;
    };
}
```

## 文の位置にあるマクロ {#macros-in-statement-position}

文の位置でマクロを使用する場合は、区切り文字として丸括弧または角括弧を使い、セミコロンで終えてください。名前、`!`、区切り文字、`;`の前後にスペースを入れないでください。

```rust
// コメント。
a_macro!(...);
```

## 文の位置にある式 {#expressions-in-statement-position}

式とセミコロンの間にスペースを入れないでください。

```
<expr>;
```

文の位置にあるすべての式は、ブロックで終わる場合やブロックの値として使われる場合を除き、セミコロンで終えてください。

例：

```rust
{
    an_expression();
    expr_as_value()
}

return foo();

loop {
    break;
}
```

式がvoid型を持つ場合は、値を伝播させることができる場合でもセミコロンを使用してください。例：

```rust
fn foo() { ... }

fn bar() {
    foo();
}
```
