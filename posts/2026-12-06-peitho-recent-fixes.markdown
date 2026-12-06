---
title: PeithoのYAPCでのフィードバック対応
date: 2026-12-06 10:38:57 +0900
---

自作プレゼンツール[Peitho](https://github.com/mizzy/peitho)、自分がスライドを作成したりプレゼンしたりするために必要な機能はだいたい入ったので、もうあまり手を入れる必要はないかな、と思っていたのだけど、kobakenさん、lestrratさん、fujiwaraさん、まこぴーさん、papixさん、masawadaさん、といった方々が使ってくださっていて、不具合や要望をイシューで報告してくれたり、直接口頭で伝えてもらったりしたので、いくつか修正を行った。

---

## 複数の見出しを見出しごとに編集する（v1.49.0）

11月27日に[kobakenさん](https://github.com/kfly8)から[issue #751](https://github.com/mizzy/peitho/issues/751)をもらっていたのだけど、気づいてなくてYAPCでお会いした時に教えていただいた。

`peitho preview`にはスライド本文をクリックして直接編集する機能がある（[前回の記事](/blog/2026/09/21/1/)で書いたやつ）。ただし、`accepts="inline" arity="1..*"`のスロットに見出しが複数入っている場合、見出しをひとつずつクリックして編集することができなかった。

以前は見出しごとに編集用の`<span>`で包んでいたのだけど、そうするとpreviewとビルド結果でHTMLの構造が変わってしまい、`.slot-title > em`のようなセレクタがpreviewでだけ効かなくなる。なので[PR #679](https://github.com/mizzy/peitho/pull/679)でこのラッパーを外していて、その結果、見出しごとの編集ができなくなっていた。

kobakenさんの提案は、HTMLコメントで各見出しの始まりを示せば良いのでは、というもの。コメントは要素を増やさないので、子セレクタはそのまま効く。この提案どおりに実装した（[PR #754](https://github.com/mizzy/peitho/pull/754)）。previewのときだけ、各見出しの前にこういうコメントが入る。

```html
<!--peitho-edit {"start":N,"end":M,"md":"..."}-->
```

`peitho build`の出力にはこのコメントは入らない。

---

## スマホリモコンのバーをなぞってスライドを移動する（v1.49.0）

YAPCの1日目、lestrratさんにお会いした時に、口頭で直接要望をいただいて実装した。

[スマホリモコン](/blog/2026/07/18/1/)には、かめとうさぎのバーが出ている。うさぎの位置が、今のスライドが全体のどのあたりかを示している。このバーの上で指を動かすと、指の位置に対応するスライドに移動できるようにした（[PR #752](https://github.com/mizzy/peitho/pull/752)）。動画のシークバーと同じ操作。

2日目のクロージングでlestrratさんがPeithoを使って発表するので、要望をいただいたその日のうちに実装して、翌朝リリースした。

---

## present中はMacをスリープさせない（v1.50.0）

対応した理由はこれ。lestrratさんはスマホリモコンを使って発表するスタイルなのだが、自分は直接PCを操作する形でしか発表したことがなかったので、この問題に気づいてなかった。

<blockquote class="twitter-tweet"><a href="https://x.com/gosukenator/status/2126967345185005657"></a></blockquote> <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

`peitho present`で`caffeinate`を起動するようにした（[issue #757](https://github.com/mizzy/peitho/issues/757)、[PR #759](https://github.com/mizzy/peitho/pull/759)）。

```sh
/usr/bin/caffeinate -d -i -w <peithoのpid>
```

`-d`がディスプレイのスリープ、`-i`がアイドル時のシステムスリープを止める。`-w`でPeithoのプロセスに紐づけているので、Peithoが終われば、クラッシュでも`kill -9`でも一緒に終わる。なのでPeitho側に後始末のコードがない。

`caffeinate`の起動に失敗した場合は警告を出すだけで、発表はそのまま始まる。無効にするフラグはつけていない。

スマホリモコン側のスリープは防げていない。ブラウザから画面のスリープを止めるには[Screen Wake Lock API](https://developer.mozilla.org/ja/docs/Web/API/Screen_Wake_Lock_API)を使うのだけど、このAPIはHTTPSか`localhost`で開いたページでしか使えない。スマホリモコンは`http://<PCのIPアドレス>:6173`というHTTPのURLをスマホで開くものなので、使えない。

---

## peitho export html（v1.51.0）

[lestrratさん](https://github.com/lestrrat)から、`peitho export html`を追加するPRをもらった（[PR #761](https://github.com/mizzy/peitho/pull/761)）。

```sh
peitho export html
```

全スライドを1ページに縦に並べたHTMLを書き出す。スライドは最終状態で、スピーカーノートは入らない。`--title`でタイトルを、`--og-slide`と`--base-url`でOG画像にするスライドを指定できる（OG画像をつくるときはChromeが必要）。

`peitho build`でつくる配布用のビューアとの違いはこう。

- ビューアは1枚ずつ表示する。`export html`は全スライドを1ページに並べる
- ビューアは`manifest.json`やスライドを`fetch`するのでHTTPサーバが要る。`export html`は全スライドが`index.html`に入っているので`file://`で開ける

`export pdf`だと、アニメーションGIFは1コマの静止画になってしまう。`export html`ならGIFは動いたままなので、アニメーションを残したまま、通して読める形で配布できる。

lestrratさんのPRをマージした後、Peithoのそれまでの挙動と一貫性を持たせる形で修正を入れた（[PR #763](https://github.com/mizzy/peitho/pull/763)）。

- スライドの載せ方をビューアと同じ仕組みにして、レイアウトの`<script>`がビューアと同じように動くようにした
- キー操作を他の画面と共通のものに揃えた。PageUp/PageDownが効くので、クリッカーで操作できる
- 出力先のディレクトリがビルドの入力を含んでいる場合は、書き込む前にエラーにした

最後のものは`export html`だけの話ではない。それまでは`peitho build --out .`とすると、デッキと同じディレクトリにある`fonts/`や`assets/`を消してしまう可能性があった。出力を書くコマンドすべてで、同じ検査が入っている。

---

## スマホリモコンの初動を速くする（v1.51.1）

YAPCの2日目、クロージングキーノート直前、最前列に座っていたら、壇上のlestrratさんから「スマホリモコン、立ち上がり時の操作が重いんだよね」と苦情をいただいたので、修正を入れた。

26枚のスライドのデッキで、スマホ相当の画面を開いてからNextボタンが押せるようになるまでの時間を測ると、こうだった。

| ネットワーク | Nextが押せるまで |
| --- | --- |
| 制限なし | 94ms |
| 20ms RTT / 20Mbps | 958ms |
| 50ms RTT / 5Mbps | 2322ms |

原因は3つあった。

- スマホリモコンのボタンが、スライドプレビューの読み込みが全部終わるのを待っていた
- スライドのHTMLを1枚ずつ順番に取得していた
- サーバがリクエストを1つずつ処理していたので、1つの遅いダウンロードが他のリクエストを全部止めていた

[PR #765](https://github.com/mizzy/peitho/pull/765)で、ボタンはマニフェストとノートを読み込んだ時点で使えるようにして、プレビューは裏で読み込むようにした。スライドのHTMLは並行で取得する。サーバは、ボディのないGETをリクエストごとのスレッドで処理する。

50MBのファイルを50KB/sでダウンロードしている最中にスマホリモコンを開く、という条件で比べると、1.51.0では25秒たってもNextボタンが押せなかったのが、修正後は117msで押せるようになった。
