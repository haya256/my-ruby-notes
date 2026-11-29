---
title: rbenv で Ruby のバージョンを切りかえる
nav_order: 2
summary: rbenv のしくみ、global・local・shell の使い分け、よくあるエラー
keywords: [rbenv, ruby-build, バージョン管理, .ruby-version, global, local, shell, shim, shims, プロキシ, exec, RBENV_VERSION, rbenv install, venv, pyenv, Python, Bundler, command not found, is not installed]
checked: 2026-11-29
verified: 未確認
thirdparty: [rbenv]
source:
  - AI(Claude)が試した(rbenv 1.3.2、ruby-build 20260311、Ruby 3.3.10、Python 3.12.3、WSL の Linux)。自分では未確認。インストールの手順は AI も試していない
  - https://github.com/rbenv/rbenv
  - https://github.com/rbenv/ruby-build
  - https://github.com/pyenv/pyenv
  - https://docs.python.org/3/library/venv.html
---

# rbenv で Ruby のバージョンを切りかえる

> rbenv は、Rubyの公式機能ではありません。Ruby 本体とは別に開発されている、バージョンを切りかえるためのツールです。

## 要点

- rbenv は、1台の PC に Ruby の**バージョンをいくつも入れて、フォルダごとに使い分ける**ためのツール
- バージョンの選ばれ方は **`rbenv shell` > `.ruby-version`(`rbenv local`)> `rbenv global`** の順。`rbenv version` で「今どれが、なぜ選ばれているか」がわかる
- 困ったらまず `rbenv version`。`command not found` も `is not installed` も、たいていこれで原因がわかる

## しくみ

`ruby` と打ったときに動くのは、本物の Ruby ではなく rbenv の **shim**(取り次ぎ役。くわしくは下の「shim ってなに?」)。

```bash
type ruby
# ruby is /home/you/.rbenv/shims/ruby

rbenv which ruby
# /home/you/.rbenv/versions/3.3.10/bin/ruby
```

1. `ruby` → `~/.rbenv/shims/ruby`(shim)が動く
2. shim は rbenv に取り次ぐ。rbenv が「今どのバージョンを使うか」を選ぶ(下の「バージョンの選ばれ方」)
3. そのバージョンの本物 `~/.rbenv/versions/3.3.10/bin/ruby` を動かす

### shim ってなに?

- つづりは **shim**(h が入る)。英語で、すき間に挟む**薄い板・くさび**のこと(家具のガタつきを直すために脚の下に挟む板など)。シムシティの Sim(simulation の略)とは関係ない
- ソフトウェアでは「本物と呼び出す側の**間に挟まって、取り次ぐ小さなプログラム**」をこう呼ぶ
- たとえると、会社の**受付**。「ruby さんお願いします」と言うと、受付(shim)が rbenv に取り次ぎ、rbenv が「このフォルダなら 3.3.10 の ruby さん」と本物を呼ぶ。こちらは毎回同じ `ruby` と打つだけで、フォルダに合わせて相手が変わる

shim の中身は、Ruby 本体ではなく20行ほどの bash のスクリプト。大事なのは最後の1行だけ。

```bash
# ~/.rbenv/shims/ruby の最後の行
exec "/home/you/.rbenv/bin/rbenv" exec "$program" "$@"
```

自分では何もせず、「`ruby` が、この引数で呼ばれた」と rbenv にそのまま渡している。

### プロキシとのちがい

「間に入って取り次ぐ」のはプロキシと同じ。ちがいは、**取り次いだら shim は消える**こと。

```
プロキシ:あなた ⇄ プロキシ ⇄ 本物     (ずっと間にいる)
shim　　:あなた → shim → 本物        (渡したら消える)
          あなた ⇄ 本物               (あとは直接)
```

- `exec` は「今のプログラムを、指定したプログラムに**入れかえる**」命令。shim → rbenv → 本物の Ruby と、同じプロセスが中身を入れかえていく
- 確かめ方:`bash -c 'echo $$; ruby -e "puts Process.pid"'` を実行すると、シェルと Ruby の PID が同じ番号になる(間に別のプロセスが残っていない)
- なので「**最初の1回だけ取り次ぐプロキシ**」と考えるとよい。動き出したあとは Ruby と直接やりとりするので、遅くなったり、入出力がおかしくなったりしない

### shim はコマンドごとにある

`~/.rbenv/shims/` には `ruby` のほかに `irb`・`gem`・`bundle`・`rake` など、Ruby と一緒に入るコマンドの数だけ並んでいる。gem でコマンドを入れると、そのコマンドの shim もここに増える。

`irb` や `gem` も同じ。それぞれのバージョンは `~/.rbenv/versions/` の下に入っている。gem もそのバージョンごとの場所に入る(`gem env` の `INSTALLATION DIRECTORY` が `~/.rbenv/versions/3.3.10/lib/ruby/gems/3.3.0` になる)ので、**バージョンを切りかえると、入れた gem も別になる**。

## バージョンの選ばれ方

上から順に見て、最初に見つかったものが使われる。

| 順 | 設定のしかた | 設定されるもの | 効く範囲 |
|---|---|---|---|
| 1 | `rbenv shell 3.3.10` | 環境変数 `RBENV_VERSION` | その端末(シェル)と、そこから起動したプログラムだけ |
| 2 | `rbenv local 3.3.10` | 今のフォルダに `.ruby-version` ができる | そのフォルダと、その下のフォルダ |
| 3 | `rbenv global 3.3.10` | `~/.rbenv/version` | 自分のユーザー全体(ほかで設定されていないとき) |

狭い範囲の設定ほど優先される(端末 > フォルダ > ユーザー全体)。

`global` は「PC 全体」ではなく「**自分のユーザー全体**」。設定は自分のホームディレクトリの中(`~/.rbenv/version`)に書かれるので、同じ PC のほかのユーザーには影響しない。rbenv 自体も、ユーザーごとに `~/.rbenv` に入れるものになっている。

`rbenv version` が、選ばれたバージョンと理由(`set by ...`)を出す。

```bash
rbenv version
# 3.3.10 (set by /home/you/.rbenv/version)                ← global の設定で選ばれた
# 3.3.10 (set by /path/to/proj/.ruby-version)              ← local の設定で選ばれた
# 3.3.10 (set by RBENV_VERSION environment variable)       ← shell の設定で選ばれた
```

- `.ruby-version` は**下のフォルダにも効く**(`proj/.ruby-version` があれば、`proj/sub/` でもそのバージョンになる)
- `.ruby-version` の中身はバージョンの文字だけ(例:`3.3.10`)。チームで同じバージョンを使うために、プロジェクトの git に入れることが多い
- `rbenv shell` はシェルの関数として動くので、`~/.bashrc` で `rbenv init` していないと使えない。1回だけなら `RBENV_VERSION=3.3.10 ruby -v` のように、コマンドの前に書いても同じことになる

## よく使うコマンド

| コマンド | やること |
|---|---|
| `rbenv versions` | 入っているバージョンの一覧(`*` が今のバージョン) |
| `rbenv version` | 今のバージョンと、その理由 |
| `rbenv global 3.3.10` | 自分のユーザー全体のバージョンを設定する |
| `rbenv local 3.3.10` | このフォルダのバージョンを設定する(`.ruby-version` を作る) |
| `rbenv local --unset` | このフォルダの `.ruby-version` を消す |
| `rbenv shell 3.3.10` | この端末だけのバージョンを設定する |
| `rbenv which irb` | 本物のコマンドの場所 |
| `rbenv install --list` | 入れられるバージョンの一覧(ruby-build が必要) |
| `rbenv install 3.4.9` | バージョンを入れる(ruby-build が必要) |

`rbenv install --list` は、2026-11-29 には `3.2.10`・`3.3.10`・`3.4.9`・`4.0.1` などを出した(ほかに JRuby・mruby・TruffleRuby なども出る)。

## よくあるエラー

### `rbenv: ruby: command not found`

```
rbenv: ruby: command not found

The `ruby' command exists in these Ruby versions:
  3.3.10
```

バージョンが入っているのに、**どのバージョンを使うかが設定されていない**(global も local もない)ときに出る。`rbenv global` をまだ一度も実行していないと、こうなる。

→ `rbenv global 3.3.10`(または、そのフォルダで `rbenv local 3.3.10`)

### `rbenv: version '3.4.9' is not installed`

```
rbenv: version `3.4.9' is not installed (set by /path/to/proj/.ruby-version)
```

`.ruby-version` に書いてあるバージョンが、使っている PC に**入っていない**。人からもらったプロジェクトでよく出る。`set by` のファイルが原因。

→ `rbenv install 3.4.9` で入れる。または `.ruby-version` を入っているバージョンに直す

### `.ruby-version` に `3.3` とだけ書いた

```
rbenv: version `3.3' is not installed
```

rbenv は、`3.3` を `3.3.10` に**読みかえてくれない**(rbenv 1.3.2 で AI(Claude)が試した)。`3.3.10` のように最後まで書く。

### ほかのコマンドでは、ないとちゃんと止まる

`rbenv local 9.9.9` のように入っていないバージョンを指定すると、`rbenv: version '9.9.9' not installed` と出て、`.ruby-version` は作られない。手で `.ruby-version` を書いたときだけ、上の `is not installed` になる。

## インストールの流れ

ここでは流れだけを紹介する。細かい手順は OS などによってちがい、変わることもあるので、[rbenv の公式 README](https://github.com/rbenv/rbenv) を見て進める。

- rbenv 本体を `~/.rbenv` に入れ、`~/.bashrc` に設定を足す。たとえば次の2行(書き方は rbenv のバージョンによって変わることがある)
  ```bash
  export PATH="$HOME/.rbenv/bin:$PATH"
  eval "$(rbenv init -)"
  ```
- バージョンを入れる `rbenv install` は、**ruby-build** という別のプラグインのコマンド(`~/.rbenv/plugins/ruby-build` に入れる)
- `rbenv install` は Ruby をその場でコンパイルするので、C コンパイラなどのビルド用の部品が要る(未確認)

## メモ

- gem でコマンド(`rails` など)を入れたのに見つからないときは `rbenv rehash` で shim を作り直す、と言われている(未確認。今の rbenv では自動で作られることが多いらしい)
- 人によって入っているバージョンがちがうので、自分の PC の都合だけで設定した `.ruby-version` は、ほかの人と共有しないほうがよいこともある(その場合は `.gitignore` に入れる)
- 関連:[01-hello-world.md](01-hello-world.md) の「0. Ruby が入っているか確かめる」

### venv(Python)とのちがい

名前は似ているが、やっていることはちがう。

- **rbenv**:Ruby **そのもののバージョン**(3.3.10 か 3.4.9 か)を切りかえる
- **venv**:Python のバージョンはそのままで、**パッケージの置き場所**をプロジェクトごとに分ける

| | rbenv | venv |
|---|---|---|
| 切りかえるもの | 言語本体のバージョン | パッケージの置き場所 |
| 言語本体を入れるか | 入れる(`rbenv install`) | 入れない。今ある Python を使う |
| 分かれる単位 | Ruby のバージョンごと | venv を作ったフォルダごと |
| 有効にするには | フォルダに入るだけ(`.ruby-version` と shim) | `source .venv/bin/activate` を実行する |
| 公式かどうか | Ruby とは別のツール | Python の標準ライブラリ |

それぞれの言語で「相手」にあたるもの:

| やりたいこと | Ruby | Python |
|---|---|---|
| 言語本体のバージョンを切りかえる | rbenv | pyenv |
| ライブラリをプロジェクトごとに分ける | Bundler(`Gemfile`) | venv |

- rbenv の Python 版にあたるのは **pyenv**。pyenv は rbenv と ruby-build をもとに作られていて(pyenv の README に「forked from rbenv and ruby-build」とある)、shim を使うしくみも同じ
- venv の中の `python3` は、もとからある Python へのリンク(`.venv/bin/python3 -> /usr/bin/python3`)で、新しいバージョンは入らない
- rbenv だけだと、gem は **Ruby のバージョンごと**にしか分かれない。同じ 3.3.10 を使うなら、どのフォルダでも `gem env gemdir` は同じ場所になる。プロジェクトごとに gem のバージョンをそろえるのは Bundler の役目で、venv に近いのはこちら
- 名前の由来:rbenv は Ruby environment、venv は virtual environment(仮想環境)
