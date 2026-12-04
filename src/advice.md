# その他のスタイルに関する助言 {#other-style-advice}

## 式 {#expressions}

可能な限り、Rustの式指向の性質を活用してください。

```rust
// こう書く
let x = if y { 1 } else { 0 };
// こうは書かない
let x;
if y {
    x = 1;
} else {
    x = 0;
}
```

## 名前 {#names}

- 型は`UpperCamelCase`とします。
- 列挙型のバリアントは`UpperCamelCase`とします。
- 構造体のフィールドは`snake_case`とします。
- 関数名とメソッド名は`snake_case`とします。
- ローカル変数は`snake_case`とします。
- マクロ名は`snake_case`とします。
- 定数（`const`およびイミュータブルな`static`）は`SCREAMING_SNAKE_CASE`とします。
- 名前が予約語（`crate`など）であるために使用できない場合は、生識別子（`r#crate`）を使うか、末尾にアンダースコアを付けて（`crate_`）ください。単語の綴りを変えないでください（`krate`）。

### モジュール {#modules}

可能な限り`#[path]`アノテーションは避けてください。
