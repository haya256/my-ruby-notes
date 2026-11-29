---
title: UIAPruby で数百円のマイコンを Ruby で動かす
nav_order: 3
summary: UIAPduino 向けの Ruby 環境。ブラウザでバイトコードに変換するしくみと、できること・制限
keywords: [UIAPruby, UIAPduino, URB Lab, マイコン, 電子工作, CH32V003, RISC-V, TinyVM, バイトコード, Prism, パーサー, オブジェクト指向, .urb, WebHID, Prism, mruby, Wakayama.rb, UIAP, Umeta & Ikki Automotive Parts, Arduino, URB Block Lab, ブロック, Scratch, EEPROM, GPIO, PWM, ADC, Lチカ]
checked: 2026-11-29
verified: ネットのみ
thirdparty: [UIAPruby, UIAPduino]
source:
  - https://github.com/tarosay/uiap-hid-web
  - https://tarosay.github.io/uiap-hid-web/uiapruby.html
  - https://speakerdeck.com/tarosay/shu-bai-yuan-karashi-merurubydian-zi-gong-zuo
  - https://uiap.jp/
  - https://www.tindie.com/products/uiap/uiapduino-pro-micro-ch32v003-v14
  - https://docs.zephyrproject.org/latest/boards/uiap/uiapduino_pro_micro_ch32v003/doc/index.html
  - https://www.ruby-lang.org/ja/news/2024/12/25/ruby-3-4-0-released/
  - https://github.com/ruby/prism
  - https://tarosay.github.io/uiap-hid-web/uiapruby-block.html
  - https://github.com/tarosay/scratch3-uiapduino
  - https://github.com/tarosay/uiap-hid-web/blob/main/docs/lib/urb/compiler.js
  - https://github.com/tarosay/uiap-hid-web/blob/main/docs/sketches/UIAPrubyVm/UIAPrubyVm.ino
---

# UIAPruby で数百円のマイコンを Ruby で動かす

> UIAPruby と UIAPduino は、Rubyの公式機能ではありません。UIAPduino は UIAP が作っているマイコンボード、UIAPruby はそのボード向けに Ruby コミュニティ Wakayama.rb が開発している Ruby 環境です。この記事の内容は公式ページなどの情報をまとめたもので、実機では未確認です。

## 要点

- **UIAPruby** は、290円ほどのマイコンボード **UIAPduino** を、Ruby の書き方で動かせる環境。和歌山の Ruby コミュニティ **Wakayama.rb** が開発していて、リポジトリは MIT ライセンスで公開されている
- マイコンの上では **Ruby は動いていない**。ブラウザが Ruby のコードを独自のバイトコードに変換し、マイコン上の小さな VM がそれを実行する
- そのため、書ける Ruby には制限がある。その代わり、ボード一式は約600円で、ブラウザだけで開発できる

## どんなものか

LED を点滅させる(いわゆる「Lチカ」)コードは、次のとおり(公式ページの例)。

```ruby
led = GPIO.new(2, GPIO::OUT)
loop do
  led.on
  sleep(0.2)
  led.off
  sleep(0.2)
end
```

ボタンを押している間だけ LED を点ける例(リポジトリの README の例)。

```ruby
led    = GPIO.new(2, GPIO::OUT)
button = GPIO.new(11, GPIO::IN | GPIO::PULL_UP)
loop do
  if button.low?
    led.on
  else
    led.off
  end
end
```

## ボードと Ruby 環境は、作っているところが別

| | 作っているところ | どんなところか |
|---|---|---|
| **UIAPduino**(ボード) | **UIAP**(Umeta & Ikki Automotive Parts) | 愛知県碧南市を拠点にした、日本のものづくりのチーム。マイコンボードのほか、車の電装品も作っている |
| **UIAPruby**(Ruby 環境) | **Wakayama.rb** | 和歌山の Ruby コミュニティ |

UIAPduino について:

- 名前のとおり、**Arduino IDE で開発できる**ボード。Arduino の世界では、Arduino で開発できるボードに「〜duino」と名前をつけることが多い。ただし、チップは本家の Arduino Uno(AVR)とは別物の CH32V003(RISC-V)
- オープンソースのハードウェアで、日本で設計されている。USB Type-C で電源をとり、そのまま書きこみもできる
- PC からは USB の HID 機器(キーボードなどと同じ種類)に見える。UIAPruby がブラウザの WebHID で通信できるのは、このため
- 国内ではスイッチサイエンスや BOOTH、海外では Elecrow や Tindie で売られている
- 「UIAP」は正式な名前「Umeta & Ikki Automotive Parts」の頭文字と思われる(公式サイトに略の説明はない)

## しくみ:マイコンの上で Ruby は動かさない

UIAPduino のチップ(CH32V003、RISC-V)は、**Flash 16KB・RAM 2KB** しかない。マイコン向けの Ruby として知られる mruby でも、そのまま載せるには小さすぎる。そこで UIAPruby は、重い処理をブラウザ側に任せている。

```
Ruby のコード
  ↓ ① 構文を読む           … Prism(Ruby 公式のパーサー)の WASM 版(npm の @ruby/prism)。ブラウザの中で動く
文法の木
  ↓ ② バイトコードに変換     … UIAPruby のコンパイラ。ブラウザの中で動く
.urb ファイル(URB1 形式)
  ↓ USB で送る(WebHID)。microSD カードに保存される
  ↓ ③ 実行                 … UIAPruby の小さな VM(TinyVM)。マイコンの上で動く
LED が光る
```

Ruby の文法を正しく読む部分(①)には、**Prism** を使っている。Prism は Ruby の公式のパーサーで、Ruby 3.4 からは Ruby 本体でも標準のパーサーとして使われている。そのうえで、変換(②)と実行(③)の部分を、小さなマイコンに合わせて作っている。

- 作者の発表では「VM を丸ごと載せるのではなく、Ruby の最大の魅力である**書き心地**だけを持ち込む」と説明されている
- mruby はビルドに Ruby と rake が必要で、Arduino IDE だけでは完結しない。UIAPruby は「**ブラウザが rake になる**」(発表スライドより)ので、ブラウザだけで完結する
- 使う機能(PWM・音・センサーなど)は、部品として選んで VM に組みこむ方式。mruby の mrbgems にあたるもの、と説明されている
- UIAPruby は mruby や PicoRuby とは別もので、独自のコンパイラと VM を持っている

### Ruby の「書き心地」に絞った設計

UIAPruby は、Ruby をそのまま小さくしたものではなく、**Ruby の文法で書ける、UIAPduino 専用の小さな言語**と考えるとわかりやすい。

- `if`・`loop` などの**文法**は Ruby と同じ
- `GPIO.new`・`PWM.new` などは Ruby 本体にはないもので、UIAPruby が UIAPduino のために用意している
- ふつうの Ruby にある文字列の操作やクラスの定義などは、公式ページには出てこない

書き方はオブジェクト指向そのもので、`led = GPIO.new(2, GPIO::OUT)` でオブジェクトを作り、`led.on` でメソッドを呼ぶ形になっている。

一方、公式ページにある TinyVM の命令の一覧は、`GPIO_WRITE`(ピンに書く)・`WAIT_MS`(待つ)・`JMP`(ジャンプする)のような、ハードウェアを直接扱う命令が中心で、オブジェクトを作る命令やメソッドを探して呼ぶ命令は見あたらない。実際、`led.on` のような書き方は、コンパイルのときに「2番ピンに 1 を書く」という命令に置きかえられている。コンパイラのソース([compiler.js](https://github.com/tarosay/uiap-hid-web/blob/main/docs/lib/urb/compiler.js))には、次のような部分がある。

```js
case 'on': case 'high': this.emit({ op: 'GPIO_WRITE', pin: varInfo.pin, value: 1 }); return;
case 'off': case 'low': this.emit({ op: 'GPIO_WRITE', pin: varInfo.pin, value: 0 }); return;
case 'toggle': this.emit({ op: 'GPIO_TOGGLE', pin: varInfo.pin }); return;
```

`led` は、コンパイラが「何番ピンか」を覚えておくための名前で、実行のときにオブジェクトとして存在するわけではない。

RAM 2KB のマイコンでは、実行中にオブジェクトを持っておく余裕はほとんどない。その中で、Ruby らしい読みやすい書き方を使えるようにするための工夫といえる。作者の発表の「Ruby の最大の魅力である**書き心地**だけを持ち込む」という言葉は、この設計をよく表している。

| | 中身 | オブジェクト指向 |
|---|---|---|
| ふつうの Ruby | Ruby 本体 | 中身までオブジェクト指向 |
| mruby・PicoRuby | Ruby を小さくしたもの。もう少し大きいマイコン向け | 中身までオブジェクト指向(クラスも定義できる) |
| UIAPruby | Ruby の文法で書ける専用の言語。RAM 2KB のマイコン向け | 書き方はオブジェクト指向。中身はハードウェアを直接扱う命令 |

### ソースコード

UIAPruby のソースは、リポジトリ [tarosay/uiap-hid-web](https://github.com/tarosay/uiap-hid-web) で MIT ライセンスのもと公開されている。どちらも日本語のコメントが多く、読みやすい。

| 部分 | ファイル | 中身 |
|---|---|---|
| ② コンパイラ | [docs/lib/urb/compiler.js](https://github.com/tarosay/uiap-hid-web/blob/main/docs/lib/urb/compiler.js) | JavaScript。Prism が作った文法の木を、URB1 のバイトコードに変換する |
| ③ VM(TinyVM) | [docs/sketches/](https://github.com/tarosay/uiap-hid-web/tree/main/docs/sketches) の `UIAPrubyVm*.ino` | Arduino のスケッチ(C++)。使う部品の組み合わせごとにファイルがある。基本の部品だけのものは [UIAPrubyVm.ino](https://github.com/tarosay/uiap-hid-web/blob/main/docs/sketches/UIAPrubyVm/UIAPrubyVm.ino) |

## 書ける Ruby と、その制限

| 書けるもの | 補足 |
|---|---|
| `if`・`unless`・`case/when`・`loop`・`while`・`until`・`for` | 基本の制御はいつでも使える。`break`・`next` も使える |
| `&&`・<code>&#124;&#124;</code> | |
| `puts "文字列"`・`print`・`p`・`warn` | 出力は、ブラウザの画面(HID コンソール)に出る |
| `def` | 引数は2つまで。**本物の関数呼び出しではなく、コンパイルのときに中身を埋めこむ**(インライン展開) |
| ラムダ | 中身は式1つだけ。再帰なし、クロージャなし。デフォルト引数・可変長引数・キーワード引数は使えない |
| 比較(`<` など)・小数 | 固定小数点(Q1 という部品を入れたとき)。整数部分が 0〜255 を超えると、表示がおかしくなることがある |
| `$count` のようなグローバル変数 | microSD カードに保存されて、電源を切っても残る(部品を入れたとき) |
| 数値の配列 `Array.new(10)` | 部品を入れたとき |

- 部品を選ぶほど、16KB の Flash を使う。部品の組み合わせによっては入りきらない
- 文字列の操作や、クラスを自分で定義するといった、ふつうの Ruby らしい書き方は、公式ページには出てこない(どこまで使えるかは未確認)

## 使えるハードウェアの機能

| 機能 | 書き方の例 |
|---|---|
| デジタル入出力(LED・ボタン) | `GPIO.new(2, GPIO::OUT)`、`led.on`、`led.toggle`、`button.low?` |
| PWM(モーター・サーボ) | `motor = PWM.new(2)`、`motor.duty(255)`、`servo.angle(90)` |
| アナログ入力 | `sensor = ADC.new(0)`、`sensor.read`(0〜255 の整数) |
| 超音波距離センサー HC-SR04 | `sonar = Ultrasonic.new(3, 4)`、`sonar.read`(cm) |
| ブザー | `buzzer = Tone.new(5)`、`buzzer.tone(440, 0.2)` |
| I2C | SDA が 3番ピン、SCL が 4番ピン |
| タイマー | `every_ms 100 do ... end`、`Timer.new` |
| 乱数 | `rand(6)`、`rand(1..6)`、`srand(42)` |

SD 版では、6〜9番ピンは microSD カードが使うので、GPIO としては使えない。

## 始めるのに必要なもの

| もの | 内容 |
|---|---|
| UIAPduino の SD 版 | 290円ほど。microSD のスロットがついたもの |
| microSD カードアダプタ・microSD カード | アダプタは300円ほど。カードは FAT32 でフォーマットする |
| USB ケーブル | ボードに合うもの(Micro-B か Type-C) |
| LED・スイッチ・ブザーなど | 試したい部品 |
| ブラウザ | **Chrome か Edge**。WebHID を使うので、Firefox・Safari では動かない |
| Arduino IDE | 最初に VM を書きこむときだけ使う。ボードパッケージ「UIAP_HID」の v1.2.15 以降が必要 |

## 始める流れ

公式ページ([UIAPruby のページ](https://tarosay.github.io/uiap-hid-web/uiapruby.html))にある流れは次のとおり。細かい手順は公式ページを見て進める。

1. **VM を書きこむ(最初の1回だけ)**:ページで使う部品を選び、VM のスケッチ(`UIAPrubyVm***.ino`)をダウンロードする。UIAPduino のボタンを押しながら USB を挿し、Arduino IDE で書きこむ
2. **Ruby のコードを書く**:ブラウザのエディタに書く(見本のボタンもある)
3. **コンパイル**:ボタンを押すと、`.urb` ファイルができる
4. **送って動かす**:USB でつないで「SDカードに送信」→「RUN」。ファイル名を `main.urb` にすると、電源を入れたとき(5秒ほど待ってから)自動で動く

## ブロックでも書ける(URB Block Lab)

[URB Block Lab](https://tarosay.github.io/uiap-hid-web/uiapruby-block.html) では、Scratch のようにブロックをつないで UIAPruby のプログラムを作れる。

- 画面に「ブロック」と「Ruby」の2つのタブがあり、ブロックを組むと、Ruby タブに UIAPruby のコードが出てくる(Ruby タブは読むだけで、直接は書きかえられない)
- 流れは「ブロック → Ruby → バイトコード(URB1)→ ボードに書きこむ」。プログラムは PC ではなく、ボードの中で動く
- ボードがなくても、ページを開いてブロックを組み、できた Ruby のコードを見たり、`.rb` ファイルに保存したりできる(ブロックを組むところは未確認)。動きを画面で再現するシミュレーターはない
- ボードに書きこむには、microSD カードの SD 版ではなく、**EEPROM**(データを保存する小さなチップ)をつないだ構成が必要。使える EEPROM は CAT24M01WI か 24FC256
- ブラウザは Chrome か Edge

なお、本物の Scratch 3 から UIAPduino を操作する拡張機能([scratch3-uiapduino](https://github.com/tarosay/scratch3-uiapduino))もある。こちらは PC の中でプログラムが動き、USB でつないだボードをその場で操作するしくみで、Ruby のコードは作らない。

## メモ

- 2026年6月に公開された新しいプロジェクトで、更新が続いている。ここに書いたことも変わる可能性があるので、公式ページで確かめる
- 2026-07-12 より前の VM には、掛け算で ±128 以上の数が壊れる不具合があった。古い VM を使っているときは書きこみ直す(公式ページより)
- ボードパッケージの v1.2.14 までは、11番ピン(タクトスイッチ用)が使えない(公式ページより)
- 作者の発表:関西Ruby会議09 のライトニングトーク「数百円から始めるRuby電子工作」(2026年7月)
- 関連:ふつうの Ruby の `puts`・`p` については [01-hello-world.md](01-hello-world.md)
