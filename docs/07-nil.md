---
title: nil・false・空の文字列のちがい(Ruby に null はない)
nav_order: 7
summary: nil は世界に1つだけの「何もない」オブジェクト。false や空の文字列とのちがい、nil が出てくる場面と防ぎ方
keywords: [nil, false, true, null, "\"\"", 空文字列, NilClass, FalseClass, nil?, empty?, object_id, NoMethodError, "&.", ぼっち演算子, "||=", None, undefined]
checked: 2026-11-29
verified: 未確認
thirdparty: []
source: AI(Claude)が試した(Ruby 3.3.10。ほかの言語との比較は Node.js 26.13.1・Python 3.12.3)。自分では未確認
---

# nil・false・空の文字列のちがい(Ruby に null はない)

## 要点

- `nil` は「**何もない**」、`false` は「**いいえ**」、`""` は「**中身が空の文字列**」。3つとも別のもの
- if で偽になるのは `nil` と `false` だけ。`""` は文字列なので**真**
- Ruby に `null` はない。ほかの言語の `null` にあたるのが `nil`
- `nil` は、値がないときに新しく作られるのではなく、**最初から1つだけ存在しているオブジェクト**。値がないとき、Ruby はその1つを返している

## 3つのちがい

| 値 | 意味 | クラス | if での判定 |
|---|---|---|---|
| `nil` | 何もない(値がない) | `NilClass` | 偽 |
| `false` | いいえ(真偽値の偽) | `FalseClass` | 偽 |
| `""` | 中身が空の文字列(文字列はある) | `String` | **真** |

- `nil` は「箱に何も入っていない」、`""` は「箱に、中身が空の文字列が入っている」という感じ
- `nil` と `false` は、どちらも if で偽になるが、別のもの。`nil == false` は `false`
- `""` は文字列なので、if では真になる(if の判定は [06-if.md](06-if.md) を参照)

## Ruby に null はない

```ruby
null
# => NameError (undefined local variable or method `null' for main)
```

`null` と書くと、「そんな変数もメソッドもない」というエラーになる。ほかの言語の `null` にあたるのが、Ruby の `nil`。

## nil は世界に1つだけのオブジェクト

`nil` は、ちゃんとしたオブジェクト。`NilClass` というクラスのオブジェクトで、メソッドも持っている。

```ruby
nil.class    # => NilClass
nil.to_s     # => ""
nil.to_a     # => []
nil.to_i     # => 0
nil.inspect  # => "nil"
```

そして、`nil` は**プログラム全体で1つだけ**。いろいろな場面で出てくる `nil` を比べると、どれも同じものだとわかる。

```ruby
a = [1, 2][5]        # 配列の範囲の外
b = { a: 1 }[:b]     # ハッシュにないキー
def nothing; end
c = nothing          # 何も返さないメソッド

p [a.object_id, b.object_id, c.object_id, nil.object_id]
# => [4, 4, 4, 4]
```

`object_id` は、オブジェクトごとにちがう背番号のようなもの。3つの場面の `nil` は、どれも同じ番号だった。そのたびに新しく作られているのではなく、**同じ1つの `nil` が使い回されている**。

`nil` を自分で作ることもできない。

```ruby
NilClass.new
# => NoMethodError (undefined method `new' for class NilClass)
```

たとえると、`nil` は「空っぽ」と書かれた札が、世界に1枚だけあるようなもの。配列の外を見たとき、ハッシュにキーがなかったとき、メソッドが何も返さなかったときに、Ruby は毎回**その1枚の札**を渡してくれる。

つまり `nil` は、「オブジェクトが存在しない」ことを表す、**それ自体はちゃんと存在する、ただ1つのオブジェクト**。「何もない」こともオブジェクトで表すのは、「すべてがオブジェクト」という Ruby の考え方の表れといえる。

- `true` と `false` も同じで、それぞれ世界に1つだけ
- 文字列はちがう。`"abc"` を2回書くと、中身が同じでも別のオブジェクトになり、`object_id` もちがう

## nil が出てくる場面

自分で書かなくても、`nil` はあちこちで出てくる。

| 場面 | 例 | 結果 |
|---|---|---|
| 配列の範囲の外 | `[1, 2][5]` | `nil` |
| ハッシュにないキー | `{ a: 1 }[:b]` | `nil` |
| 見つからなかった | `"abc".index("z")` | `nil` |
| 何も返さないメソッド | `def nothing; end` を呼ぶ | `nil` |
| 代入していないインスタンス変数 | `@y` | `nil` |
| `puts` の戻り値 | `puts "hi"` | `nil` |

## nil でよくあるエラー

```ruby
nil.upcase
# => NoMethodError (undefined method `upcase' for nil)
```

Ruby でいちばんよく見るエラーの1つ。「文字列が入っているつもりの変数に、実は `nil` が入っていた」ときに出る。上の表のように、思わぬところで `nil` が返ってくるのが原因。

### 防ぎ方

```ruby
name = nil
name&.upcase   # => nil(name が nil なら、エラーにせず nil を返す)

name = "taro"
name&.upcase   # => "TARO"
```

`&.` は「ぼっち演算子」(safe navigation operator)と呼ばれる。左側が `nil` のときは、メソッドを呼ばずに `nil` を返す。

```ruby
count = nil
count ||= 0
p count   # => 0(count が nil なら 0 を入れる)
```

`||=` は、初期値を入れるときによく使う。

### 落とし穴:`||=` は false も上書きする

```ruby
flag = false
flag ||= true
p flag   # => true(false が true に書きかわった)
```

`||=` は「偽なら入れる」なので、`nil` だけでなく `false` も上書きする。`false` を「まだ決まっていない」ではなく「いいえ」という意味で使っているときは、注意がいる。

## 調べ方

| 調べたいこと | 書き方 |
|---|---|
| nil かどうか | `x.nil?` |
| nil か false か(偽かどうか) | `if x` / `unless x` |
| 空の文字列かどうか | `x.empty?` |
| nil か空の文字列か | <code>x.nil? &#124;&#124; x.empty?</code> |

AI(Claude)が試した結果:

| 値 | `nil?` | if での判定 |
|---|---|---|
| `nil` | `true` | 偽 |
| `false` | `false` | 偽 |
| `""` | `false` | 真 |
| `0` | `false` | 真 |

- 空白だけの文字列 `"  "` は、`empty?` では空と判定されない(`false`)
- `nil.to_s.empty?` は `true`(`nil.to_s` が `""` になるため)

## ほかの言語では？

| 言語 | 「値がない」を表すもの | 配列の範囲の外を見ると | 値がないものにメソッドを呼ぶと |
|---|---|---|---|
| Ruby | `nil`(1種類) | `nil` が返る | `NoMethodError` |
| JavaScript | `null` と `undefined`(2種類) | `undefined` が返る | `TypeError` |
| Python | `None`(1種類) | `IndexError`(エラー) | `AttributeError` |

- JavaScript には `null` と `undefined` の2種類がある(`null == undefined` は `true`、`null === undefined` は `false`)。Ruby は `nil` の1種類だけ
- Python も、Ruby と同じように `None` は1つだけ(`None is None` は `True`)
- 配列の範囲の外を見ると、Ruby と JavaScript は「値がない」ことを表す値を返すが、Python はエラーになる
- JavaScript と Python では、`0` や `""` は偽になる。Ruby では真

## メモ

- この記事の Ruby のコードは Ruby 3.3.10 で確かめた。ほかの言語の比較は Node.js 26.13.1・Python 3.12.3 で確かめた
- `object_id` の番号(4)は、Ruby のバージョンなどによって変わることがある。大事なのは、どの `nil` も同じ番号になること
- 関連:if の判定は [06-if.md](06-if.md)、`puts` の戻り値が `nil` になることは [01-hello-world.md](01-hello-world.md)
