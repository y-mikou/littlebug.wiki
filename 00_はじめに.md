# テキスト⇔HTML相互変換「リトルバグ」

## これはなに？
以下の機能を持ったbashスクリプトです。

- 一定程度規則(マークアップ)に則って書かれたただのテキスト(.txt)に対しHTMLタグを付与してhtmlファイルとする。
- あるいは上記によって付与したhtmlタグを除去して、出来る限り元のマークアップ文書（テキスト）に戻す。

特に、小説のような形式で書かれた日本語文章に特化します。

txt→html変換時に、スタイルには専用のクラスを付与することで、html→txt変換(htmlタグ除去/簡易なマークアップへの戻し)時の目印とします。

## 目的
プレーンなテキストとして執筆された小説などを

- WEBで公開するためにhtmlにする
- CSS組版して物理本にする

ときの作業を軽減したい。

> 特に、CSS組版時にHTMLへ加えた修正を元のtxtファイルへ反映しなきゃならんとき。


## どんなマークアップが使えるのか
ごった煮です。

- [VFM](https://github.com/vivliostyle/vfm)
- [でんでんマークダウン](https://conv.denshochan.com/markdown)
- [Pixiv小説特殊タグ](https://www.pixiv.help/hc/ja/articles/235584168-%E5%B0%8F%E8%AA%AC%E4%BD%9C%E5%93%81%E3%81%AE%E6%9C%AC%E6%96%87%E5%86%85%E3%81%AB%E4%BD%BF%E3%81%88%E3%82%8B%E7%89%B9%E6%AE%8A%E3%82%BF%E3%82%B0%E3%81%A8%E3%81%AF-)
- [カクヨム記法](https://kakuyomu.jp/help/entry/notation)

から、私が使いたいものを抽出して、さらに自分が欲しいものを追加しています。

詳しくは[変換概要](https://github.com/y-mikou/littlebug/wiki/03_%E5%A4%89%E6%8F%9B%E6%A6%82%E8%A6%81)を参照してください。
