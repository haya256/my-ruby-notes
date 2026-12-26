---
title: BareRuby:マイコン向けに Ruby を機械語にするコンパイラ
nav_order: 10
summary: VM も GC も使わずに、Ruby の書き方でマイコンを動かす AOT コンパイラ。Spinel・PicoRuby とのちがいと、今の開発の状況
keywords: [BareRuby, bareruby, AOT, コンパイラ, マイコン, 電子工作, Raspberry Pi Pico, RP2040, RP2350, ESP32, Arduino, STM32, PicoRuby, Spinel, UIAPruby, VM, GC, arena, 型推論, uproad, GPIO, Lチカ]
checked: 2026-12-26
verified: 未確認
thirdparty: [BareRuby]
source:
  - https://github.com/uproad/bareruby-prototype
  - https://github.com/uproad/bareruby-prototype/blob/main/HISTORY.md
  - https://github.com/bareruby/bareruby
  - https://rubygems.org/gems/bareruby
  - https://speakerdeck.com/uproad3/bareruby-kumikomimuke-rubyaot-konpaira
  - https://tech.smarthr.jp/entry/2026/05/28/100000
---

# BareRuby:マイコン向けに Ruby を機械語にするコンパイラ

> BareRuby は、Rubyの公式機能ではありません。uproad(すぎうり)さんが開発している、別のプロジェクトです。この記事は公開されている資料とソースをまとめたもので、自分でも AI(Claude)も、動かしてはいません。

## 要点

- **BareRuby** は、機能を絞った Ruby のコードを、マイコン用の機械語に変換するコンパイラ(AOT コンパイラ)。MIT ライセンス
- マイコンの上に **VM も GC も置かない**。型は、コンパイルのときにすべて決める
- まだ開発中。**試作版**は実際のボードで動いているが、本番用の版(gem の 0.1.0)には、まだ機能が入っていない(2026-12-26 時点)

AOT の意味は [09-spinel.md](09-spinel.md) を参照。

## 何のために作っているのか

PicoRuby は、マイコンの上の VM で Ruby のプログラムを動かす。書きやすいかわりに、VM の処理のぶん時間がかかる。BareRuby は、その VM をなくして速くすることをねらっている(作者の発表資料より。資料は検索結果の要約で確かめた)。

```
Ruby のコード
  ↓ 構文を読む → 型を決める       … PC の中
C++ のコード
  ↓ マイコン用の C++ コンパイラ    … PC の中
ファームウェア(.uf2 など)
  ↓ USB で書きこむ
マイコンが直接実行する
```

発表資料(2026年5月ごろ)では C を経由する計画だったが、試作版と本番用の版は、どちらも C++ を作っている。

## コードの例

試作版にある、LED を点滅させる見本([samples/blink.rb](https://github.com/uproad/bareruby-prototype/blob/main/samples/blink.rb))。

```ruby
led = GPIO.new(25, GPIO::OUT)

loop do
  led.write(1)
  sleep_ms(500)
  led.write(0)
  sleep_ms(500)
end
```

`GPIO`・`I2C`・`UART` などの使い方は、**PicoRuby に合わせてある**。PicoRuby 向けに書いたコードを、なるべくそのまま使えるようにするため。

Raspberry Pi Pico では、この見本のプログラム部分は約15KB。例外のしくみを外すと約11KB になる(作者の計測)。

## GC がないと、どうなるのか

ふつうの Ruby は、使い終わったメモリを GC が自動で片づける。便利だが、片づけの間にプログラムが一瞬止まることがあり、モーターの制御や音の再生では困る。

BareRuby では、データの置き場所をコンパイルのときに決める。試作版では、大きさが実行中に決まる文字列や配列は、`arena` という区切りの中で使う。

```ruby
arena(256) do
  reading = i2c.read(0x48, 2, 0x00)
  puts "read #{reading.size} bytes"
end
```

この例では256バイトの場所を用意して、`do` から `end` までの間に使う。**抜けるときに、まとめて片づける**ので、いつ止まるかわからない、ということがない。

ほかに、試作版には次のようなちがいがある。

- 小数は、ふつうの Ruby の `Float` ではなく、`Fixed`(固定小数点)という型
- 配列の範囲外を読み書きしても、検査されない
- 例外(`begin` / `rescue`)は使える。`--no-exceptions` で外すと小さくなる

## Spinel・PicoRuby・UIAPruby とのちがい

| | BareRuby | Spinel | PicoRuby | UIAPruby |
|---|---|---|---|---|
| おもな対象 | マイコン | PC(Linux・macOS) | マイコン | UIAPduino |
| 動き方 | 機械語 | 機械語 | マイコン上の VM | マイコン上の小さな VM |
| 途中で作るもの | C++ | C | バイトコード | バイトコード |
| GC | **なし** | あり | あり | (資料に記載なし) |
| 今使えるか | 試作版だけ | 使える(開発中) | 使える | 使える |

- **Spinel との関係**:プログラム全体の型を推論して機械語にする、という考え方は同じ。発表資料では、Spinel の考え方を参考にしたとされている。Spinel にもマイコン向けの対応はあるが、有志が手入れしているもの
- **PicoRuby + Spinel という方法もある**:全体は PicoRuby で書き、重い処理だけを Spinel で機械語にする。BareRuby は VM をなくして、全部を機械語にする
- UIAPruby については [03-uiapruby.md](03-uiapruby.md)

## 今の状況(2026-12-26)

| | どんなものか | 状況 |
|---|---|---|
| [uproad/bareruby-prototype](https://github.com/uproad/bareruby-prototype) | 作れるかどうかを試すための、**使い捨ての試作版** | 実際のボードで動いている |
| [bareruby/bareruby](https://github.com/bareruby/bareruby) | 本番用の版 | 開発が活発に進んでいる。README はまだほとんど空 |
| [gem の bareruby](https://rubygems.org/gems/bareruby) 0.1.0 | 本番用の版の、最初の公開(2026-09-25) | 名前と骨組みだけ。**入れても、まだ何もできない** |

### 試作版が動いたボード(作者の記録より)

| ボード | 実際のボードで |
|---|---|
| Raspberry Pi Pico、Pico 2 W | 動いた |
| Raspberry Pi Pico W、Pico 2 | ビルドはできる。動かしていない |
| Arduino Mega 2560(互換ボード) | 動いた |
| FREENOVE ESP32-S3-WROOM | 動いた |
| ST NUCLEO-F446RE | 動いた |

## 試作版を試すには

README にある流れは次のとおり(未確認)。**Ruby 4.0 以上**が必要。

1. `git clone https://github.com/uproad/bareruby-prototype` で取ってくる
2. `./bareruby new ../hello` でプロジェクトを作る
3. できた `Gemfile` の中の、使うボードの行のコメントを外して `bundle install`
4. `bin/bareruby target add` で、ボードを選ぶ
5. ボードの BOOTSEL ボタンを押しながら USB でつなぎ、`bin/bareruby deploy` で書きこむ

- はじめてのときは、ボード用の開発キットを自動で取ってくる。Pico 用だけで約1.3GB ある
- 試作版は「使い捨て」と書かれていて、テストやエラーの説明はほとんどない。作品づくりに使うより、様子を見るためのもの

## メモ

- 開発中のプロジェクトなので、ここに書いたことは変わる可能性が高い。公式リポジトリで確かめる
- 表のうち PicoRuby の列の「GC」「使えるか」は、AI(Claude)の一般的な知識によるもので、資料では確かめていない
- この記事で見た版:試作版は `c98d814`(2026-09-01)、本番用の版は `2f53c35`(2026-12-26)
