---
title: Spinel で Ruby を機械語の実行ファイルにする
nav_order: 9
summary: Matz さんが作っている Ruby の AOT コンパイラ。AOT の意味、しくみ、できないこと、試し方
keywords: [Spinel, spinel, AOT, Ahead-Of-Time, JIT, YJIT, コンパイラ, コンパイル, スクリプト言語, 機械語, 実行ファイル, 型推論, Matz, まつもとゆきひろ, C, Prism, GC, eval, RBS, マイコン]
checked: 2026-12-26
verified: 未確認
thirdparty: [Spinel]
source:
  - AI(Claude)が試した(Spinel 21cb0442、Ruby 3.3.6、Linux)。自分では未確認
  - https://github.com/matz/spinel
  - https://github.com/matz/spinel/blob/master/docs/limitations.md
  - https://github.com/matz/spinel/blob/master/docs/newlib.md
  - https://gihyo.jp/article/2026/05/rubykaigi-2026-keynote-report-day3
---

# Spinel で Ruby を機械語の実行ファイルにする

> Spinel は、Rubyの公式機能ではありません。Ruby の生みの親の Matz(まつもとゆきひろ)さんが作っていますが、ふつうの Ruby 本体とは別のプロジェクトです。この記事は、公式リポジトリの説明と、AI(Claude)が Linux で試した結果をまとめたもので、自分では未確認です。

## 要点

- **Spinel** は、Ruby のコードを**動かす前に**機械語の実行ファイルへ変換するコンパイラ(AOT コンパイラ)。MIT ライセンス
- できた実行ファイルは、Ruby が入っていないパソコンでも動く。計算の多いプログラムでは、ふつうの Ruby よりずっと速い
- そのかわり、`eval` のような「実行中にプログラムを作る」書き方はコンパイルできない。どんな Ruby のコードでも動くわけではない

## AOT とは

**Ahead-Of-Time**(前もって)の略。動かす前に、機械語まで変換しておくこと。

| 方式 | いつ機械語にするか | 例 |
|---|---|---|
| VM で実行 | しない。バイトコードを読みながら実行する | ふつうの Ruby、PicoRuby |
| JIT(Just-In-Time) | 動かしている最中に、よく使う部分だけ | Ruby の YJIT |
| **AOT** | 動かす前に、全部 | Spinel、C、Rust |

「スクリプト言語」か「コンパイル言語」かは、言語そのものというより、**どう動かすか**のちがい。ふつうの Ruby も、実行のたびに裏でバイトコードへ変換している。

## しくみ

```
Ruby のコード
  ↓ 構文を読む(Prism)
  ↓ プログラム全体の型を推論する
C のコード
  ↓ C コンパイラ(gcc など)
実行ファイル
```

Ruby では変数に型を書かないので、`a + b` が足し算か文字列の連結かは、呼ばれ方を見ないとわからない。Spinel は**プログラム全体を読んで**、どこにどんな型が来るかを調べてから変換する。

```ruby
def add(a, b)
  a + b
end
p add(1, 2)       # => 3
p add("a", "b")   # => "ab"
```

このように両方の型で呼んでいても、コンパイルして動いた。

## 試し方

gem では配られていない(`gem install spinel` では入らない)。リポジトリを取ってきてビルドする。

```bash
git clone https://github.com/matz/spinel.git
cd spinel
make deps
make
```

C コンパイラと make が必要。次のような `fib.rb` を用意する。

```ruby
def fib(n)
  if n < 2
    n
  else
    fib(n - 1) + fib(n - 2)
  end
end

puts fib(34)
```

コンパイルして動かす。

```bash
./spinel fib.rb
./fib
```

結果は `5702887`。AI(Claude)が試したときは、次のとおりだった。

| 動かし方 | かかった時間 |
|---|---|
| `ruby fib.rb`(Ruby 3.3.6、YJIT なし) | 約0.44秒 |
| `./fib`(Spinel) | 約0.002秒 |

ただし `fib` は、C コンパイラが計算の多くをコンパイルのときに済ませてしまう、特別に差が出る例。公式の README にも、その注意が書かれている。README の28個の計測では、Ruby 4.0.9 + YJIT と比べて**平均で約9.6倍**(2026-12-02 の計測。幾何平均)で、ファイルの読みこみが中心の処理では3倍弱にとどまる。

## できること・できないこと

| 書き方 | Spinel では |
|---|---|
| クラス、継承、ブロック、`begin` / `rescue`、正規表現 | 使える |
| GC(使い終わったメモリの自動の片づけ) | ある |
| `Thread` | 使える。ふつうの Ruby とちがい、複数の CPU で本当に同時に動く |
| `send(:upcase)` のように、名前が決まっている `send` | 使える |
| `eval("1 + 2")` | **コンパイルできない** |
| 名前が実行中に決まる `define_method` | コンパイルできない |
| 名前が実行中に決まる `send`、`method_missing` | 一部だけ使える |
| 文字コード | UTF-8 / ASCII だけ |
| とても大きい整数 | そのままだとエラーになることがある(下の説明) |

`eval` を使うと、コンパイルのときに断られて、実行ファイルは作られない。

ふつうの Ruby では、整数はいくらでも大きくなれる。Spinel では、64ビットの PC で `9223372036854775807 + 1` のような計算をすると `RangeError` になる。ふつうの Ruby と同じにしたいときは `--int-overflow=promote` をつける。

コンパイルできても、ふつうの Ruby とまったく同じに動く保証はない、と公式の説明にも書かれている。

### Rails は動く？

Rails は、実行中にメソッドを作るしくみを多く使うので、そのままコンパイルするのはむずかしい。Rails アプリを、Spinel でコンパイルできる形の Ruby に書きかえる [roundhouse](https://github.com/rubys/roundhouse) という別のプロジェクトがある。

## マイコンでも使える？

おもな対象は Linux と macOS。OS のないマイコン(Arm Cortex-M、ESP32-S3 など)向けの対応もあるが、**有志が手入れしているもの**で、最新版に追いついていないことがある、と書かれている。

PicoRuby と組み合わせて、重い処理だけを Spinel で機械語にし、PicoRuby から呼び出す方法も説明されている。

はじめからマイコンのために作られているコンパイラは、[10-bareruby.md](10-bareruby.md) を参照。

## メモ

- 開発がとても速く、できること・できないことは変わりやすい。この記事は 2026-12-26 の版(`21cb0442`)で確かめた
- 名前のついた最初の版は `2026.09.12`。版の名前は日付になっている
- 数か月前の記事には「`Thread` は使えない」と書かれているものもある。今の版では使える
- AI(Claude)が動かして確かめたのは、`fib`、`add`、`tr`、`map`、`rescue`、`send(:upcase)`、`eval` が断られること、大きい整数のエラー。`Thread` やマイコンでの動作は試していない
- 関連:Prism と VM のしくみは [03-uiapruby.md](03-uiapruby.md)
