---
title: Peithoにexport pptxを入れた
date: 2026-12-07 19:26:57 +0900
---

自作プレゼンツール[Peitho](https://github.com/mizzy/peitho)に、編集できるPowerPointファイルを書き出す`peitho export pptx`を入れた。[v1.52.0](https://github.com/mizzy/peitho/releases/tag/v1.52.0)でリリースしている。

実装のきっかけは[tokuhiromさん](https://x.com/tokuhirom)のこのポスト。

<blockquote class="twitter-tweet"><a href="https://x.com/tokuhirom/status/2127932555311903046"></a></blockquote> <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

`export pptx`、自分に需要がないから入れてなかった、というのもあるのだけど、実は以前に試しに実装させてみたところ、生成されたファイルをPowerPointで開いたら、壊れてるので修復しますか、といったダイアログが出たので、対応めんどくさそうだな、と思ってやめていた。

が、tokuhiromさんのポストを見て、再チャレンジしてみるか、と思って入れてみた。以前は軽くお試しぐらいの感覚でClaude Codeに実装させてみたのだけど、それだとうまくいかなかったので、今回は最初にしっかりと設計や方向性をClaude Codeと練ってから実装させた。`export pptx`が動くまでに2日半、そこから、画像にする範囲を必要な部分だけに絞ったり、テキストの位置のずれを直したり、PowerPointで実際に開いて確認したり、といった対応をして、リリースまでは5日ぐらいかかった。

---

## 使い方

```sh
peitho export pptx
```

デッキと同じディレクトリに`<デッキ名>.pptx`ができる。出力先は`-o`で変えられる。

```sh
peitho export pptx deck.md -o out.pptx
```

書き出すときは、裏でChromeを起動してスライドを描画させ、テキストの位置や大きさを測っている。なので`export pdf`と同じく、Chromeがインストールされている必要がある。

---

## どんなpptxができるか

スライド1枚につきスクリーンショットを1枚貼る、という方式ではない。PowerPointで開いて、そのまま編集できるファイルを書き出す。

- テキストは、画像ではなくテキストとして入る。リストやコードブロックも編集できるテキストになる
- Peithoのレイアウトは、PowerPointのスライドレイアウトになる。各スライドのテキストはそのプレースホルダに入り、位置や書式はスライドレイアウトから引き継ぐ
- Markdownの表は、PowerPointの表になる
- Markdownの画像は、PowerPointの画像になる。GIFはアニメーションしたまま入る
- リンクはハイパーリンクになる
- スピーカーノートは、PowerPointのノート欄に入る

`peitho build`や`export pdf`ではスピーカーノートは出力に入らないのだけど、pptxには入る。人に渡すときに見せたくなければ、PowerPointで消してから渡す必要がある。

レイアウトが描いているもののうち、スライドの中身ではないもの（レイアウトに直接書いた文字、ロゴ、罫線、グラデーション、影など）は、スライドごとに1枚の背景画像になる。見た目はそのままで、上のテキストを編集しても動かない。

デザインの元になるのは、これまでどおりレイアウトのHTMLとテーマのCSSだけ。pptx用のテンプレートを別に用意する必要はない。Chromeで測った結果から、スライドマスター、スライドレイアウト、テーマをつくっている。

`reveal`で段階的に表示するスライドは、`export pdf`と同じで`public_reveal`の設定に従う。デフォルトでは全部表示した状態の1枚になり、`steps`にすると段階ごとに1枚ずつになる。

---

## 再現度

自分が[YAPC::Tokyo 2026で発表したスライド](https://decks.gosu.ke/yapc-tokyo-2026/)を書き出して、同じスライドを`peitho preview`とPowerPointで開いて並べてみた。それぞれ、上が`peitho preview`、下がPowerPoint。

なお、スライドで使っているNoto Sans JPをこのMacにはインストールしていないので、PowerPointでは日本語のフォントが別のものに置き換わっている。

また、このスライドはそのままだと`export pptx`に失敗する。テーマのCSSが、存在しないCSSを`@import`している行があるため。`peitho build`や`export pdf`はこれを無視して進むのだけど、`export pptx`だけがエラーになる（[issue #829](https://github.com/mizzy/peitho/issues/829)）。今回はその行を外してから書き出している。こちらは対応中。

表紙。

![表紙をpeitho previewで表示したところ](/images/2026/12/peitho-pptx-cover-preview.png)

![表紙をPowerPointで開いたところ](/images/2026/12/peitho-pptx-cover-powerpoint.png)

画像を並べたスライド。

![画像を並べたスライドをpeitho previewで表示したところ](/images/2026/12/peitho-pptx-books-preview.png)

![画像を並べたスライドをPowerPointで開いたところ](/images/2026/12/peitho-pptx-books-powerpoint.png)

箇条書きのスライド。脚注とリンク、スピーカーノートも入っている。

![箇条書きのスライドをpeitho previewで表示したところ](/images/2026/12/peitho-pptx-list-preview.png)

![箇条書きのスライドをPowerPointで開いたところ](/images/2026/12/peitho-pptx-list-powerpoint.png)

コードのスライド。

![コードのスライドをpeitho previewで表示したところ](/images/2026/12/peitho-pptx-code-preview.png)

![コードのスライドをPowerPointで開いたところ](/images/2026/12/peitho-pptx-code-powerpoint.png)

---

## テキストにできないもの

数式、埋め込みカード、Mermaidの図、SVGやWebPの画像は、PowerPointの画像になる。それ以外でも、PowerPointのテキストでは表せないもの（両端揃えのテキストや、PowerPointでは引けない罫線を持つ表など）は、その部分だけ画像になる（[PR #811](https://github.com/mizzy/peitho/pull/811)）。スライドの他の部分は編集できるまま。

スライドの中身を画像にしたり、背景に残したりした場合は、書き出し時に`note:`で表示する。黙って画像にすることはない。

```text
note: slide 'pricing' step 0, slot 'body', fragment 'body:2' at source line 41: table was exported as an image because adjacent cells draw different borders on one edge
```

また、フォントはpptxに埋め込まない。デッキで使っているフォントが入っていないマシンで開くと、フォントが置き換わって、改行位置が変わったりする。これは避けようがないので、テーマが`@font-face`で読み込んでいるWebフォントについては、書き出し時に警告を出すようにしている。

```text
warning: slide 'intro' step 0, slot 'title', fragment 'title:0' at source line 1: font "Inter" is not embedded; recipients without it will see substitution and different line breaks
```

手元のマシンにインストールされているフォントは、開く側のマシンに入っているかどうかわからないので、警告は出ない。

詳しくは[ドキュメント](https://peitho.gosu.ke/guide/cli/#editable-powerpoint)に書いてある。

---

## まだ崩れるところ

表示が崩れるケースもまだ残っている。いまわかっているのはこのあたり。

- 行の途中に、背景画像に残るもの（CSSでサイズを決めたアイコンや、`::after`で足した矢印など）があると、後ろのテキストがその上に重なる（[issue #814](https://github.com/mizzy/peitho/issues/814)）
- 箇条書きの行頭記号が背景画像に残っている場合、PowerPointで項目を足したり消したりしても、行頭記号はついてこない（[issue #824](https://github.com/mizzy/peitho/issues/824)）

ひとつめの例。自己紹介のスライドで、リンクの前にアイコンを置いている。`peitho preview`ではこう表示される。

![自己紹介のスライドをpeitho previewで表示したところ](/images/2026/12/peitho-pptx-profile-preview.png)

PowerPointで開くと、アイコンとリンクのテキストが重なっている。アイコンは背景画像に残っていて、テキストはアイコンの分を空けずに続けて書かれるので、位置が合わなくなる。

![自己紹介のスライドをPowerPointで開いたところ](/images/2026/12/peitho-pptx-profile-powerpoint.png)

---

## 修復ダイアログの原因

以前の実装で出ていた修復ダイアログ、今回あらためて原因を調べたら、ノートマスターとスライドマスターが、同じテーマのファイル（`theme1.xml`）を参照していることだった。ノートマスターに専用のテーマ（`theme2.xml`）を持たせるだけで、ダイアログは出なくなった。

もうひとつ、ノートマスターにタイトルのプレースホルダがあると、やはり修復ダイアログが出る。こちらはそのプレースホルダを消せば出なくなる。

どちらもPowerPointは何が悪いのか教えてくれないので、ひとつずつ変えては開いて確かめる、というのをClaude Codeにやってもらった。

生成したXMLは全部、テストでECMA-376のスキーマに照らして検証している。ただし、スキーマに合っていても修復ダイアログは出るので、生成したファイルを実際にPowerPointで開いて、ダイアログが出ないことを確かめるスクリプトも用意した。
