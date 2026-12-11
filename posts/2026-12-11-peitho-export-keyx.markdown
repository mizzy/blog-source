---
title: Peithoにexport keyxを入れた
date: 2026-12-11 19:47:07 +0900
---

自作プレゼンツール[Peitho](https://github.com/mizzy/peitho)に、Keynoteで編集できるファイルを書き出す`peitho export keyx`を入れた。[v1.53.0](https://github.com/mizzy/peitho/releases/tag/v1.53.0)でリリースしている。[前回の記事](/blog/2026/12/07/1/)で書いた`export pptx`のKeynote版。

リリースの翌日に、不具合をいくつか直した[v1.53.1](https://github.com/mizzy/peitho/releases/tag/v1.53.1)を出している。この記事の内容は、v1.53.1で確かめたもの。

きっかけは、`export pptx`を入れたときにmiyagawaさんからもらった返信。Appleの[creator-studio-doc-format](https://github.com/apple/creator-studio-doc-format)を教えてもらった。

<blockquote class="twitter-tweet"><a href="https://x.com/miyagawa/status/2129887787407364168"></a></blockquote> <script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

---

## .keyxとは

`.keyx`はKeynote Interchange Formatというファイル形式で、Appleが[ドキュメント](https://developer.apple.com/documentation/keynoteinterchangeformat)とJSON Schemaを公開している。読み書きするためのPythonライブラリ[apple/creator-studio-doc-format](https://github.com/apple/creator-studio-doc-format)もある（Peithoはこのライブラリは使っていない）。

中身はZIPで、JSONと画像などのファイルが入っている。Peithoが書き出したものを`unzip -l`で見るとこうなっている。

```text
    82522  01-01-1980 00:00   main.json
       25  01-01-1980 00:00   manifest.json
    11697  01-01-1980 00:00   presets.json
   239014  01-01-1980 00:00   Data/resource-1.png
   ...
```

注意点がふたつある。

- `.keyx`を開けるのはKeynote 16。それより前のKeynoteでは開けない（Keynote 14.3で試して開けなかった）。古いKeynoteの場合は、`export pptx`で書き出したpptxをKeynoteで開けば良い
- `.keyx`は、ほかのツールとプレゼンテーションをやり取りするための形式（[Appleのドキュメント](https://developer.apple.com/documentation/keynoteinterchangeformat/understanding-keynote-interchange-format-structure)の説明）。Keynoteで開いて保存すると`.key`になる

また、この形式のバージョンは1.0 betaとのこと。

---

## 使い方

```sh
peitho export keyx
```

デッキと同じディレクトリに`<デッキ名>.keyx`ができる。出力先は`-o`で変えられる。

```sh
peitho export keyx deck.md -o out.keyx
```

オプションは`-o`（`--out`）だけ。

仕組みは`export pptx`と同じで、裏でChromeを起動してスライドを描画させ、テキストの位置や大きさを測って、その位置にKeynoteのオブジェクトを書いている。なのでChromeがインストールされている必要がある。測るところから、何をテキストにして何を画像にするかを決めるところまでは、`export pptx`と同じコードを使っている。

デザインの元になるのも、`export pptx`と同じくレイアウトのHTMLとテーマのCSSだけ。Keynoteのテーマを別に用意する必要はない。

---

## どんなkeyxができるか

Keynoteで開いて、そのまま編集できるファイルを書き出す。

- Peithoのレイアウトは、同じ名前のKeynoteのスライドレイアウトになる。スロットの最初のテキストはそのプレースホルダになる。`title`スロットがタイトル、それ以外で最初のテキストのスロットが本文、残りのスロットはスロット名のタグがついたプレースホルダ
- リストはKeynoteのリストになる
- コードブロックはテキストになる。コードブロックの枠は、テキストとは別の図形になる（角丸の枠も）
- Markdownの表は、Keynoteの表になる
- Markdownの画像は、Keynoteの画像になる。ブラウザでの表示と同じように切り抜かれ、角が丸くなる
- 外部へのリンクはハイパーリンクになる。相対リンク、`#`だけのリンク、対応していないスキームのリンクは、見た目だけ残したテキストになって、`note:`が出る
- スピーカーノートは、Keynoteの発表者ノートに入る

`export pptx`と同じく、`peitho build`や`export pdf`では出力に入らないスピーカーノートが、keyxには入る。人に渡すときに見せたくなければ、Keynoteで消してから渡す必要がある。

アニメーションGIFやアニメーションPNGは、ループするムービーとして書き出す。Keynoteは画像のアニメーションを落としてしまうため。

`reveal`で段階的に表示するスライドは、`public_reveal`の設定に従う。デフォルトでは全部表示した状態の1枚になり、`steps`にすると段階ごとに1枚ずつになる。この形式にはビルドやトランジションがないので、Keynoteのアニメーションにはならない。

下書きのスライド（draft）と`present_only`のスライドは、keyxには入らない。

---

## 再現度

自分が[YAPC::Tokyo 2026で発表したスライド](https://decks.gosu.ke/yapc-tokyo-2026/)をv1.53.1で書き出して、Keynote 16.0で開いてみた。前回の記事でpptxにしたのと同じスライド。

このスライドは111枚で、`public_reveal: steps`にしているので、段階的に表示するスライドが段階ごとに分かれて、keyxでは126枚になる。書き出しにかかった時間は30秒ほど。

前回の記事で、テーマのCSSが存在しないCSSを`@import`しているので、その行を外さないと`export pptx`に失敗する、と書いた。いまは警告を出して、その`@import`を飛ばして進むようになっているので、スライドには手を入れずにそのまま書き出せる。

```text
warning: 00-fonts.css imports "fonts/inter/index.css", which is not a file in the output; browsers ignore it and the PowerPoint and Keynote exports skip it
```

Keynoteでは126枚とも開けた。

keyxにはフォント名が「Noto Sans JP Thin」と書かれている。このMacにNoto Sans JPが入っていない状態で開くと、Keynoteはフォントが見つからないという警告を1件出して、文字をすべて別のフォントに置き換えて表示した。

![Keynoteの警告パネル](/images/2026/12/peitho-keyx-warnings.png)

Noto Sans JP（可変フォントの`NotoSansJP[wght].ttf`）を入れた状態で開くと、警告は出ず、Noto Sans JPで表示された。以下は、フォントを入れた状態で確かめたもの。

126枚すべてについて、ブラウザでの表示（`export pdf`で書き出したPDF）とKeynoteでの表示を並べて見比べた。

- 中身が欠けているスライドや、位置が大きくずれているスライドはなかった
- 文字が、ブラウザでの表示より太く見える
- 18枚で、行の折り返す位置が違う。このスライドのテーマは`word-break: auto-phrase`を指定していて、ブラウザでは文節の区切りで折り返すが、Keynoteでは行の端まで文字を詰めてから折り返す
- インラインコードの前後の余白がなくなっている。背景の四角は背景画像のほうに入っているので、テキストの位置と合っていない
- 箇条書きの行頭の「•」が、ブラウザでの表示より小さい
- 自己紹介のスライドで、リンクの前に置いたアイコンとリンクのテキストが重なっている。前回の記事に書いた、pptxでの崩れと同じもの
- 脚注の番号が2つ続くところで、ブラウザでは「1,2」と表示されるものが、Keynoteでは「12」になっている（[issue #904](https://github.com/mizzy/peitho/issues/904)）。この「,」はテーマのCSSが`::before`で足しているもの

フォントが入っていない状態では、文字の幅も変わるので、折り返す位置が違うスライドは20枚ほどあった。

以下、それぞれ上が`peitho preview`、下がKeynote。`peitho preview`のほうは、発表時にだけ表示するスライドが先頭に1枚入っているので、ページ番号が1つずれている。Keynoteのほうは、表示メニューで「発表者ノートを表示」を選んで、スライドの下にスピーカーノートを出している。

表紙。

![表紙をpeitho previewで表示したところ](/images/2026/12/peitho-keyx-yapc-cover-preview.png)

![表紙をKeynoteで開いたところ](/images/2026/12/peitho-keyx-yapc-cover-keynote.png)

箇条書きのスライド。脚注とリンク、スピーカーノートも入っている。

![箇条書きのスライドをpeitho previewで表示したところ](/images/2026/12/peitho-keyx-yapc-list-preview.png)

![箇条書きのスライドをKeynoteで開いたところ](/images/2026/12/peitho-keyx-yapc-list-keynote.png)

コードのスライド。1行めの脚注の番号は「12」になっている。

![コードのスライドをpeitho previewで表示したところ](/images/2026/12/peitho-keyx-yapc-code-preview.png)

![コードのスライドをKeynoteで開いたところ](/images/2026/12/peitho-keyx-yapc-code-keynote.png)

図のスライド。図は1枚の画像になっていて、タイトルはテキストのまま。

![図のスライドをpeitho previewで表示したところ](/images/2026/12/peitho-keyx-yapc-diagram-preview.png)

![図のスライドをKeynoteで開いたところ](/images/2026/12/peitho-keyx-yapc-diagram-keynote.png)

自己紹介のスライド。アイコンとリンクのテキストが重なっている。

![自己紹介のスライドをpeitho previewで表示したところ](/images/2026/12/peitho-keyx-yapc-profile-preview.png)

![自己紹介のスライドをKeynoteで開いたところ](/images/2026/12/peitho-keyx-yapc-profile-keynote.png)

Keynoteの右側に出ているとおり、スライドレイアウトはPeithoのレイアウトの名前になっている。このスライドでは`cover`、`profile`、`books`、`topic`、`section`、`code`、`diagram`、`code-between`、`quote`の9つ。

### テキストのままのものと、画像になったもの

タイトル、本文の段落、箇条書き、コードブロック、脚注、ページ番号は、Keynoteのテキストになっている。

画像になったのは、書き出し時に`note:`が出た26か所。

- 図（22か所）。段階的に表示する図は、段階ごとに1枚ずつの画像になる
- SVGを直接埋め込んでいるところ（2か所）
- 表（1か所）。このスライドの表は、Keynoteの表のセルでは表せない罫線を持っているので、Keynoteの表にはならなかった
- アジェンダの一覧（1か所）。テキストがflexやgridのコンテナの直下に置かれているため

```text
note: slide 'ch2-outcome-table' step 0, slot 'body', fragment 'body:0' at source line 274: table was exported as an image because its borders cannot be represented as table cell borders
note: slide 'agenda' step 0, slot 'body', fragment 'body:0' at source line 97: content was exported as an image because its text is directly inside a flex or grid container
```

他に、背景画像に残ったものとして、スライドの中身についている罫線（9か所）、`::before`などで足したもの（2か所）、影（1か所）の`note:`が出ている。

### v1.53.1で直ったもの

このスライドの章扉では、見出しを画面には表示せず、HTMLには残している（1pxの箱に入れて、`clip-path: inset(50%)`で隠す、というよくあるやり方）。v1.53.0では、この見出しが隠れているものとして扱われず、幅1pxのテキストとして書き出されていた。Keynoteで開くと、白い文字が1文字ずつ縦に並んで見える。

v1.53.1では、レイアウトのCSSが隠しているものとして扱って、書き出さないようにした（[issue #889](https://github.com/mizzy/peitho/issues/889)）。左がv1.53.0、右がv1.53.1で書き出したものを、それぞれKeynoteで開いたところ（フォントを入れる前に撮ったもの）。

![章扉のスライド。左がv1.53.0、右がv1.53.1](/images/2026/12/peitho-keyx-yapc-section.png)

書き出さなかったものは`note:`で表示する。章扉は10枚あるので、10件出る。

```text
note: slide 'ch1-create-read' step 0, slot 'title', fragment 'title:0' at source line 111: content is hidden by the layout's CSS and was not exported
```

---

## Keynoteで編集したときの挙動

Keynote 16.0で編集したときにどうなるかは、スクリプトでKeynoteを操作して確かめて、[記録](https://github.com/mizzy/peitho/blob/main/docs/testing/editable-keyx-keynote.md)を残している。

- スライドレイアウトのほうでタイトルや本文の位置、フォント、サイズ、色を変えると、そのレイアウトを使っているスライドも変わる。タグのついたテキストや画像のプレースホルダも同じ。スライドが自分で持っている位置や書式は、そのまま残る
- スロットの2つめ以降のテキストのかたまりや、2枚め以降の画像は、プレースホルダではない普通のオブジェクトなので、レイアウトを変えてもついてこない
- レイアウトから新しいスライドをつくると、そのレイアウトのプレースホルダと背景が入る。タグのついたテキストのプレースホルダには、スロット名がテキストとして入っているので、それを書き換えて使う
- 番号つきリストの途中に項目を足すと、後ろの番号がずれる。1以外から始まるリストは、その番号から始まる
- 表のセルを編集しても、表の大きさは変わらない
- 画像を置き換えても、枠の位置と大きさ、角丸は残る

ページ番号は、`public_reveal: final`（デフォルト）の場合はKeynoteのスライド番号になる。なので、スライドを並べ替えると番号もついてくる。ただし、テーマが番号の前に文字を置いている場合（`Page 3`のような形）は、ただのテキストになって`note:`が出る。Keynoteのスライド番号は、番号が先頭に来る形にしかできないため。`3 / 12`のような形の、総数のほうもただのテキストになる。`public_reveal: steps`の場合は、ページ番号はすべてただのテキストになる。

---

## テキストにできないもの

何が画像になり、何が背景に残るかは、`export pptx`と同じ測り方で決めているので、[前回の記事](/blog/2026/12/07/1/)に書いたものと同じ。

- レイアウトが描いているもののうち、スライドの中身ではないものは、スライドごとに1枚の背景画像になる
- 数式、埋め込みカード、SVGやWebPの画像、Keynoteのテキストでは表せないものは、その部分だけ画像になる
- スライドの中身についている影やグラデーション、`::before`や`::after`で足したものは、背景画像に残る

`export pptx`と同じく、これらは書き出し時に`note:`で表示する。上のスライドで出たのはこういうもの。

```text
note: slide 'ch4-kinds' step 0, slot 'figure', fragment 'figure:0' at source line 527: content is rasterized as a picture
note: slide 'ch9-preface' step 0, slot 'cover', fragment 'cover:0' at source line 1515: in-content shadow remains in the background
```

v1.53.1からは、リストや引用の中で段落が横に並んでいたり重なっていたりする場合も、その部分が1枚の画像になる。v1.53.0では、こういうものがあると書き出し全体がエラーになっていた。

フォントはkeyxに埋め込まない。テーマが`@font-face`で読み込んでいるWebフォントについては、書き出し時に警告を出す。上のスライドで出たのはこれ。

```text
warning: slide 'cover' step 0, slot 'title', fragment 'title:0' at source line 20: font "Noto Sans JP Thin" is not embedded in the .keyx; Keynote shows a substitute font on a computer without it
```

Keynoteのほうも、そのフォントが入っていなければ、上の画像のとおり、開いたときに同じフォントを警告に出す。

フォントについては、もうひとつKeynote特有の話がある。Keynoteのテキストのスタイルは、フォントをひとつしか持てない。なので、テーマが欧文と日本語で別のフォントを指定している場合は、テキストを日本語の部分とそれ以外の部分に分けて、それぞれにフォントを書いている（[issue #867](https://github.com/mizzy/peitho/issues/867)）。`…`、`※`、`→`のような記号は、欧文のフォントになる。

---

## エラーになるもの

書き出せずにエラーで止まるものが3つある。エラーには、どのスライドのどの部分かが出る。

- 0.25ptより細い、または100ptより太い罫線を持つ枠や表のセル。ファイル形式の制限なので、レイアウトのCSSで罫線を変える必要がある
- 切り抜かれている、または角が丸くなっているアニメーション画像。アニメーション画像はムービーとして書き出すのだけど、Keynoteのムービーにはマスクがないため
- 行区切りや段落区切りの文字（U+2028、U+2029、U+000B、U+000C、U+0085）を含むテキスト。普通の改行は関係ない

3つめを実際に試すと、こう表示される。

```text
error: Keynote export failed
       caused by: slide 'title' step 0, slot 'body', fragment 'body:0' at source line 3: text contains U+2028, which cannot be written inside Keynote text; remove it from the Markdown
```

他に、黙って変わるのではなく`note:`を出して調整するものがある。

- Keynoteの表は、セルの左右の余白を2ptより小さくできない。測った余白がそれより小さい場合は、2ptにする
- 9段より深いリストは、9段めとして書く。番号はそのまま

---

## 確認の方法

生成した`main.json`は、テストでAppleのJSON Schemaに照らして検証している。スキーマのアーカイブにはライセンスの記載がないので、リポジトリにはコミットしていない。テストがAppleの公開URLから取得して、リポジトリに書いてあるSHA-256と照らし合わせる。

ただし、スキーマに合っていても、Keynoteで正しく表示されるとは限らない。Keynoteは、読めないものがあってもファイルを開くのをやめず、その部分を落として開く。たとえば、スライドが存在しないレイアウトを指していると、警告を出したうえで最初のレイアウトを使う。存在しないプリセット（スタイルの定義）を指している場合は、警告も出さずに別のフォントで表示する。

なので、`export pptx`でPowerPointに対してやったのと同じく、実際のKeynote 16で開いて確かめる手順を用意している。13項目のチェックリストがあって、書き出し処理のソースを変えたら、やり直さないとテストが通らないようにしている。

v1.53.0のリリース前の確認では、25個のkeyxを書き出して、ブラウザでの表示とKeynoteでの表示を並べた画像101枚を見比べている。1回めの確認では、番号つきリストに項目を足しても番号がずれない、という不具合が見つかった（[issue #898](https://github.com/mizzy/peitho/issues/898)）。すべての項目に開始番号を明示して書いていたのが原因で、Keynoteが自分で数えられるところには書かないように直してからリリースしている。

リンクについては、リンク先がkeyxに書いたものと一致していることを、KeynoteからPDFを書き出して確かめている。Keynoteで実際にクリックして開くことは、スクリプトではできないので、手で確かめた（[issue #900](https://github.com/mizzy/peitho/issues/900)）。

---

## まだ確かめていないこと

- フォントを入れた状態で、文字がブラウザでの表示より太く見える原因
- 脚注の番号の間の「,」（[issue #904](https://github.com/mizzy/peitho/issues/904)）が、背景画像に入っていないのか、入っているけれど隠れたりずれたりしているのか
- Keynoteの画面を手で操作しての編集。編集の確認は、すべてKeynoteのスクリプティングインターフェース経由で行っている
- Keynote 16.0以外のバージョン
- 英語表示のKeynoteでの警告の内容

詳しくは[ドキュメント](https://peitho.gosu.ke/guide/cli/#editable-keynote)に書いてある。
