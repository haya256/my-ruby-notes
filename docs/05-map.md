---
title: map で配列をまるごと変換する
nav_order: 5
summary: 要素を1つずつ変換して新しい配列を作る map の使い方と、each とのちがい
keywords: [map, collect, "map!", each, filter_map, with_index, transform_values, to_h, Enumerable, 配列, ハッシュ, Range, "&:"]
checked: 2026-11-29
verified: 未確認
thirdparty: []
source: AI(Claude)が試した(Ruby 3.3.10)。自分では未確認
---

# map で配列をまるごと変換する

## 要点

- `map` は、配列の要素を1つずつブロックに渡して、**ブロックの結果を集めた新しい配列**を作るメソッド。もとの配列は変わらない
- `each` は「1つずつ何かをする」、`map` は「1つずつ変換した結果がほしい」ときに使う
- 配列のほか、範囲(`1..5`)やハッシュにも使える。ハッシュに使うと、結果は配列になる

## 基本

```ruby
a = [1, 2, 3]
b = a.map { |x| x * 2 }
p b   # => [2, 4, 6]
p a   # => [1, 2, 3]  もとの配列は変わらない
```

要素の1つずつに、ブロックの中の処理をかけて、その結果を並べる。

```
[1,  2,  3]
 ↓   ↓   ↓    { |x| x * 2 }
[2,  4,  6]
```

ブロックの最後の式の値が、新しい配列の要素になる。`|x|` の書き方については [04-block-params.md](04-block-params.md) を参照。

## each とのちがい

いちばんまちがえやすいところ。

```ruby
a = [1, 2, 3]
a.map  { |x| x * 2 }   # => [2, 4, 6]  ブロックの結果を集めて返す
a.each { |x| x * 2 }   # => [1, 2, 3]  もとの配列をそのまま返す(ブロックの結果は捨てる)
```

| メソッド | 返すもの | 使いどころ |
|---|---|---|
| `each` | もとの配列 | 1つずつ**何かをする**(表示する、保存する) |
| `map` | ブロックの結果を集めた新しい配列 | 1つずつ**変換した結果がほしい** |

### よくあるまちがい:map の中で puts する

```ruby
p [1, 2, 3].map { |x| puts x * 2 }
# 画面には 2 4 6 と出るが、結果は [nil, nil, nil]
```

`puts` は `nil` を返すので、結果が `nil` だらけになる(`puts` の戻り値は [01-hello-world.md](01-hello-world.md) を参照)。表示したいだけなら `each`、結果がほしいなら `map` を使う。

## いろいろな使い方

| 書き方 | 結果 | ポイント |
|---|---|---|
| <code>[1, 2, 3].map { &#124;x&#124; "No.#{x}" }</code> | `["No.1", "No.2", "No.3"]` | 数字から文字列へ、のように**型が変わってもよい** |
| <code>[1, 2, 3].map { &#124;x&#124; x.even? }</code> | `[false, true, false]` | true / false の配列にもなる |
| <code>(1..5).map { &#124;x&#124; x * x }</code> | `[1, 4, 9, 16, 25]` | 範囲(Range)にも使える |
| `%w[apple banana].map(&:upcase)` | `["APPLE", "BANANA"]` | <code>{ &#124;s&#124; s.upcase }</code> の短い書き方 |
| `["1", "2"].map(&:to_i)` | `[1, 2]` | 文字列を数字に変換するときによく使う |

### 番号もいっしょに受けとる(with_index)

```ruby
%w[a b c].map.with_index { |s, i| "#{i}:#{s}" }      # => ["0:a", "1:b", "2:c"]
%w[a b c].map.with_index(1) { |s, i| "#{i}:#{s}" }   # => ["1:a", "2:b", "3:c"]
```

`with_index(1)` のように数を渡すと、その数から数えはじめる。

### &:メソッド名 の書き方

`map(&:upcase)` は、`map { |s| s.upcase }` と同じ意味。「各要素の、そのメソッドを呼んだ結果を集める」ときの短い書き方で、よく使われる。

## ハッシュに使うと

```ruby
h = { apple: 100, banana: 200 }
h.map { |name, price| "#{name}:#{price}" }   # => ["apple:100", "banana:200"]
```

キーと値の2つを受けとれる。ただし、**結果はハッシュではなく配列**になる。

ハッシュのままにしたいときは、次のどちらかを使う。

```ruby
h.map { |name, price| [name, price * 2] }.to_h   # => {:apple=>200, :banana=>400}
h.transform_values { |price| price * 2 }         # => {:apple=>200, :banana=>400}
```

- `map` で `[キー, 値]` の配列を作り、`to_h` でハッシュに戻す
- 値だけを変えるなら、`transform_values` のほうが簡単

## 仲間のメソッド

| メソッド | やること |
|---|---|
| `collect` | `map` の別名。まったく同じ |
| `map!` | `!` つきは、**もとの配列を書きかえる**。<code>c = [1, 2, 3]; c.map! { &#124;x&#124; x * 10 }</code> で、`c` 自体が `[10, 20, 30]` になる |
| `filter_map` | 条件に合うものだけを変換する。結果が `nil` や `false` の要素は入らない |

`filter_map` の例:

```ruby
(1..6).filter_map { |x| x * 10 if x.even? }   # => [20, 40, 60]
(1..6).select(&:even?).map { |x| x * 10 }    # => [20, 40, 60] 同じ結果
```

`x.even?` が false のときは `if` の結果が `nil` になるので、その要素は入らない。

## ブロックを渡さないと

```ruby
p [1, 2, 3].map   # => #<Enumerator: [1, 2, 3]:map>
```

エラーにはならず、**Enumerator**(1つずつ取り出すための入れ物)が返る。上の `map.with_index` は、このしくみを使っている。

## どこにあるメソッド？

```ruby
Array.instance_method(:map).owner   # => Array
Hash.instance_method(:map).owner    # => Enumerable
Range.instance_method(:map).owner   # => Enumerable
```

- 配列(Array)には、`map` が直接用意されている
- ハッシュ(Hash)や範囲(Range)の `map` は、**Enumerable** というモジュールから来ている。Enumerable は「1つずつ取り出せるもの」に共通のメソッドの集まりで、`each` が使えるクラスに組みこむと、`map` や `select` などがまとめて使えるようになる
- そのため、配列以外でも同じ書き方で `map` が使える

## メモ

- この記事のコードは Ruby 3.3.10 で確かめた。ハッシュの表示(`{:apple=>200}`)は Ruby 3.3 での形
- 関連:`|x|` の書き方は [04-block-params.md](04-block-params.md)、`puts` と `p` のちがいは [01-hello-world.md](01-hello-world.md)
