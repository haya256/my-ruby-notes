---
title: Hello World をやってみる
nav_order: 1
summary: Ruby で最初のプログラムを動かす(ruby コマンド・irb・-e)
keywords: [Hello World, puts, print, p, irb, ruby -e, はじめて, 文字列, 式展開]
checked: 2026-11-29
verified: 一部自分で確認
thirdparty: []
source: 自分で確認したのは手順 0〜1(ruby -v、ruby hello.rb)。ほかは AI(Claude)が試した(Ruby 3.3.10、WSL の Linux、rbenv)
---

# Hello World をやってみる

## 要点

- `puts "Hello, World!"` の1行だけで動く。`main` 関数やセミコロンはいらない
- 動かし方は3つ:ファイルに書いて `ruby hello.rb`、1行だけなら `ruby -e '...'`、ためしながらなら `irb`
- 画面に出す命令は `puts`(改行あり)・`print`(改行なし)・`p`(中身がわかる形で出す)の3つを覚えておく

## 手順

### 0. Ruby が入っているか確かめる

```bash
ruby -v
```

```
ruby 3.3.10 (2025-10-23 revision 343ea05002) [x86_64-linux]
```

バージョンが出ればOK。rbenv を使っていて `rbenv: ruby: command not found` と出たら、使うバージョンが設定されていない。`rbenv versions` で入っているバージョンを見て、`rbenv global 3.3.10`(自分のユーザー全体)か `rbenv local 3.3.10`(そのフォルダだけ。`.ruby-version` ができる)で設定する。

### 1. ファイルに書いて動かす

`hello.rb` という名前で、次の1行だけのファイルを作る。

```ruby
puts "Hello, World!"
```

```bash
ruby hello.rb
```

```
Hello, World!
```

- Ruby のファイルの拡張子は `.rb`
- 日本語もそのまま書ける(ファイルは UTF-8 で保存する)。`puts "こんにちは、世界"` → `こんにちは、世界`

### 2. ファイルを作らずに1行だけ動かす(`-e`)

```bash
ruby -e 'puts "Hello, World!"'
```

ちょっと試したいときに便利。

### 3. irb で対話的に動かす

`irb` と打つと、1行ずつ入力して、すぐに結果が見られる画面になる。

```
>> puts "Hello, World!"
Hello, World!
=> nil
```

- `Hello, World!` が画面に出た文字、`=> nil` が `puts` という式の**戻り値**(`puts` はいつも `nil` を返す)
- やめるときは `exit`(または Ctrl+D)

## 出し方の3つのちがい

| 書き方 | 出力 | 戻り値 | 使いどころ |
|---|---|---|---|
| `puts "Hello"` | `Hello` のあとに改行 | `nil` | ふつうに表示する |
| `print "Hello"` | `Hello`(改行しない) | `nil` | 続けて出したいとき |
| `p "Hello"` | `"Hello"`(引用符つき) | 渡したもの(`"Hello"`) | デバッグで中身を確かめる |

AI(Claude)が試した結果:

```bash
ruby -e 'print "Hello"; print "World"; puts'
# => HelloWorld

ruby -e 'p "Hello, World!"'
# => "Hello, World!"
```

## 一歩すすんで:`"` と `'` のちがい

```bash
ruby -e 'puts "Hello, #{1+1}"'
# => Hello, 2

ruby -e "puts 'Hello, #{1+1}'"
# => Hello, #{1+1}
```

- `"`(ダブルクォート)の中では `#{ }` の中の式が計算されて埋めこまれる(**式展開**)
- `'`(シングルクォート)の中では、書いたとおりの文字になる

## メモ

- 引用符を閉じ忘れると、`SyntaxError` で止まる。Ruby 3.3 では、どこが悪いかを矢印つきで教えてくれる
  ```
  expected a closing delimiter for the string literal
  > 1  puts "Hello
  bad.rb:1: unterminated string meets end of file (SyntaxError)
  ```
- `ruby -e` を使うときは、外側を `'`、中の文字列を `"` にすると、シェル(bash)とぶつかりにくい。外側を `"` にすると、中の `$` や `` ` `` をシェルが先に読んでしまうので注意(`#{...}` はそのまま Ruby に渡ることを AI(Claude)が試した)
- この記事は WSL(Linux)+ rbenv の Ruby 3.3.10 で、手順 0〜1 を自分で確認し、ほかは AI(Claude)が試した。Windows のコマンドプロンプトでは引用符の扱いがちがうので、`-e` の書き方が変わる(未確認)
