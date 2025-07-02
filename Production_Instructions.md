Split-ergo40pct-alpha(無線分割 40 パーセント＋ α)

こちらは　 Split-ergo40pct-alpha の制作ガイドになります。

<details><summary>【目次】</summary>
<!-- TOC depthfrom:1 orderedlist:true -->

- [1. 基板の確認](#1-%E5%9F%BA%E6%9D%BF%E3%81%AE%E7%A2%BA%E8%AA%8D)
  - [1.1. 同梱品](#11-%E5%90%8C%E6%A2%B1%E5%93%81)
  - [1.2. 部材調達部品](#12-%E9%83%A8%E6%9D%90%E8%AA%BF%E9%81%94%E9%83%A8%E5%93%81)
- [2. 準備](#2-%E6%BA%96%E5%82%99)
  - [2.1. 必要な工具](#21-%E5%BF%85%E8%A6%81%E3%81%AA%E5%B7%A5%E5%85%B7)
  - [2.2. ソフトウェア ファームウェア](#22-%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2-%E3%83%95%E3%82%A1%E3%83%BC%E3%83%A0%E3%82%A6%E3%82%A7%E3%82%A2)
- [3. 実装](#3-%E5%AE%9F%E8%A3%85)
  - [3.1. はんだ付けの前に](#31-%E3%81%AF%E3%82%93%E3%81%A0%E4%BB%98%E3%81%91%E3%81%AE%E5%89%8D%E3%81%AB)
  - [3.2. キーソケットの取り付け](#32-%E3%82%AD%E3%83%BC%E3%82%BD%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E5%8F%96%E3%82%8A%E4%BB%98%E3%81%91)
  - [3.3. コントローラーへコンスルー を取り付け](#33-%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%83%BC%E3%81%B8%E3%82%B3%E3%83%B3%E3%82%B9%E3%83%AB%E3%83%BC-%E3%82%92%E5%8F%96%E3%82%8A%E4%BB%98%E3%81%91)
  - [3.4. トラックボール](#34-%E3%83%88%E3%83%A9%E3%83%83%E3%82%AF%E3%83%9C%E3%83%BC%E3%83%AB)
  - [3.5. 支持球の取り付け](#35-%E6%94%AF%E6%8C%81%E7%90%83%E3%81%AE%E5%8F%96%E3%82%8A%E4%BB%98%E3%81%91)
  - [3.6. マウスモジュール](#36-%E3%83%9E%E3%82%A6%E3%82%B9%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB)
  - [3.7. 接続完了](#37-%E6%8E%A5%E7%B6%9A%E5%AE%8C%E4%BA%86)
  - [3.8. 全ての部品が取り付けできているか確認](#38-%E5%85%A8%E3%81%A6%E3%81%AE%E9%83%A8%E5%93%81%E3%81%8C%E5%8F%96%E3%82%8A%E4%BB%98%E3%81%91%E3%81%A7%E3%81%8D%E3%81%A6%E3%81%84%E3%82%8B%E3%81%8B%E7%A2%BA%E8%AA%8D)
  - [3.9. コントローラーの電池接続コネクタと電池のコネクタを確認する](#39-%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%83%BC%E3%81%AE%E9%9B%BB%E6%B1%A0%E6%8E%A5%E7%B6%9A%E3%82%B3%E3%83%8D%E3%82%AF%E3%82%BF%E3%81%A8%E9%9B%BB%E6%B1%A0%E3%81%AE%E3%82%B3%E3%83%8D%E3%82%AF%E3%82%BF%E3%82%92%E7%A2%BA%E8%AA%8D%E3%81%99%E3%82%8B)
- [4. テスト](#4-%E3%83%86%E3%82%B9%E3%83%88)
  - [4.1. コントローラー にソフトを導入し動作確認](#41-%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%83%BC-%E3%81%AB%E3%82%BD%E3%83%95%E3%83%88%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%97%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D)
- [5. 修正](#5-%E4%BF%AE%E6%AD%A3)
  - [5.1. キーの反応しない部分を修正](#51-%E3%82%AD%E3%83%BC%E3%81%AE%E5%8F%8D%E5%BF%9C%E3%81%97%E3%81%AA%E3%81%84%E9%83%A8%E5%88%86%E3%82%92%E4%BF%AE%E6%AD%A3)
- [6. 組み立て後でも取り付けできる部品の取り付け](#6-%E7%B5%84%E3%81%BF%E7%AB%8B%E3%81%A6%E5%BE%8C%E3%81%A7%E3%82%82%E5%8F%96%E3%82%8A%E4%BB%98%E3%81%91%E3%81%A7%E3%81%8D%E3%82%8B%E9%83%A8%E5%93%81%E3%81%AE%E5%8F%96%E3%82%8A%E4%BB%98%E3%81%91)
- [7. 組み立て](#7-%E7%B5%84%E3%81%BF%E7%AB%8B%E3%81%A6)
  - [7.1. トッププレート](#71-%E3%83%88%E3%83%83%E3%83%97%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88)
  - [7.2. ボトムプレート](#72-%E3%83%9C%E3%83%88%E3%83%A0%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88)
  - [7.3. 組み立て](#73-%E7%B5%84%E3%81%BF%E7%AB%8B%E3%81%A6)
  - [7.4. スイッチの取り付け](#74-%E3%82%B9%E3%82%A4%E3%83%83%E3%83%81%E3%81%AE%E5%8F%96%E3%82%8A%E4%BB%98%E3%81%91)
  - [7.5. 組み立て完了](#75-%E7%B5%84%E3%81%BF%E7%AB%8B%E3%81%A6%E5%AE%8C%E4%BA%86)
- [8. ソフトウェアの導入](#8-%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E3%81%AE%E5%B0%8E%E5%85%A5)
  - [8.1. ZMK](#81-zmk)
    - [8.1.1. 書き込み方法](#811-%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E6%96%B9%E6%B3%95)
    - [8.1.2. ブルートゥースのペアリング](#812-%E3%83%96%E3%83%AB%E3%83%BC%E3%83%88%E3%82%A5%E3%83%BC%E3%82%B9%E3%81%AE%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0)
  - [8.2. キー配列の変更](#82-%E3%82%AD%E3%83%BC%E9%85%8D%E5%88%97%E3%81%AE%E5%A4%89%E6%9B%B4)
- [9. Split-ergo40pct-alpha の使い方](#9-split-ergo40pct-alpha-%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)
  - [9.1. キーコードについて](#91-%E3%82%AD%E3%83%BC%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

<!-- /TOC -->

</details>

![完成写真](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-06-15%2013%2053%2040.jpg)

# 1. 基板の確認

商品が届きましたら同梱品の確認をお願いします。

## 1.1. 同梱品

![基本部品](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-06-16%208%2024%2033.jpg)

- 左手用の基板
- 右手用の基板

写真は面付け基板の表面です。

## 1.2. 部材調達部品

部品調達先の敬称は略させていただきます。

組み立て前に下記の部品をご準備ください。
![必須部品](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2045%2011.jpg)

| 名前                              | 数          | 調達先                | 備考                              |
| :-------------------------------- | :---------- | :-------------------- | :-------------------------------- |
| 無線版コントローラー              | x ２ セット | Booth.pm              | Auto-KDK キーボード自動設計キット |
| コンスルー                        |             | キットに同梱          |                                   |
| Choc v2 Low Profile Switch Socket | 54 個+      | 遊舎工房など          |                                   |
| Low Profile キースイッチ          | 54 個+      | 遊舎工房など          |                                   |
| Low Profile キーキャップ          | 54 個+      | 遊舎工房など          | 1U サイズをお選びください         |
| USB ケーブル                      | 1 本        | 遊舎工房、Amazon など | パソコンに対応したケーブル        |

# 2. 準備

## 2.1. 必要な工具

組み立てに下記の工具が必要です。
[遊舎工房](https://shop.yushakobo.jp/products/a9900to)さんの入門セットでも良いです。

| 名称                       | 入門セットに含まれているもの | 備考 |
| :------------------------- | :--------------------------- | :--- |
| はんだごて（温度調節付き） | ◯                            |      |
| こて台                     | ◯                            |      |
| こて先（C 型）　           | ◯                            |      |
| はんだ（線形 φ0.8mm）      | ◯                            |      |
| はんだ吸い取り線           | ◯                            |      |
| フラックス                 | ◯                            |      |
| ピンセット（わし口）       | ◯                            |      |
| マスキングテープ           |                              |      |

## 2.2. ソフトウェア (ファームウェア)

Split-ergo40pct-alpha を動作させるには、ご準備いただいた コントローラー へファームウェアの書き込みが必要です。
こちらで準備したソフトウェアがありますのでそちらを[Releases]()よりダウンロードして書き込みを行なってください。
ソフトの書き込みについての詳細は [4. テスト](#4-%E3%83%86%E3%82%B9%E3%83%88) にてソフトウェアの書き込みを行いますのでそれまでお待ちください。

# 3. 実装

はんだづけ作業の始まりです。
はんだづけ作業は、背の低いものから取り付けていきます。今回はキーソケットとコントローラーのみです。

- Hot-Swap キーソケット
- コントローラー（コンスルー使用）

の順で進めていきます。

## 3.1. はんだ付けの前に

作業途中でこて先を交換するときは、はんだゴテの電源を抜きプライヤーなどの工具を使って交換してください。
くれぐれも素手などで行わないようにお願いします。

こて先に C 型 。はんだゴテの温度を３２０度設定にする。

## 3.2. キーソケットの取り付け

取り付けは、左右どちらから始めても構いませんがテストを行う段階で左右どちらもソケットを取り付けてあること。

![基板の表面　左手側](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2045%2022.jpg)

![基板　裏側　左手側](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2045%2032.jpg)
写真ではすでにソケットが付いていますがコントローラーを取り付ける位置が明示されている方が裏側になります。

![キーソケット](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2057%2053.jpg)

![キーソケットの向き](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2058%2004.jpg)
こちらの突起のある方が基板の表側になるように基板の裏からソケットをつけるようにしてください。

- 予備ハンダを行って作業を進めてください。
- キーソケットは左右の基板で全部で５４箇所になります。
- 予備はんだだけで取り付けが終わっていないか確認をしてください。取り付け不良の原因となります。

![ソケットが基板と並行か？](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2047%2022.jpg)

※ 注意点は、ソケットが取り付けの穴にハマっておらず浮いた状態では最後の組み立て時にキースイッチがはまらなくなりますのでしっかりと基板に接しているか確認してください。

## 3.3. コントローラーへコンスルー を取り付け

コンスルーを基板におもて面から取り付けます。（向きにご注意ください。）
後で抜き差しできるようにコンスルーと基板ははんだ付けしませんのでご注意ください。

はんだ付けするのはコンスルーと コントローラー だけです。

![コントローラーを基板の裏からこの向きで取り付けます](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2047%2054.jpg)

![コントローラーにコンスルーを取り付けた状態](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2048%2054.jpg)

![コンスルーのピン窓がどちらもこちらを向いている状態で取り付ける](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2049%2003.jpg)

![コンスルーはキーピッチが１９mmなので両サイドの丸穴を使う](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2051%2041.jpg)

- コントローラー とコンスルーをはんだで取り付けます。
- ピン数が多いのでコンスルーと コントローラー が浮かないように四隅を取り付けてください。（対角線上のピンから順番に取り付ける）
- 残りのピンをはんだ付けしていきます。

※ コントローラー が故障した場合にも取り替えが可能になりますので基板とコンスルーをはんだ付けしないでください。

## 3.4. トラックボール

![FFC ケーブル](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2024%2049.jpg)
青い色の方が上になるように取り付けます。

![コンタクトタイプータイプ A で同じ側](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2025%2005.jpg)

- [組み立て](https://github.com/sekigon-gonnoc/auto-kdk/blob/master/manual/TrackBall.md#%E7%B5%84%E3%81%BF%E7%AB%8B%E3%81%A6)

![黒色のフラップをあげてケーブルを奥まで差し込みフラップを下ろして接続完了の状態](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2030%2052.jpg)
コントローラーの画像ですが、マウスモジュールも同様です。

## 3.4.1. 支持球の取り付け

- こちらは、[Auto-KDK のドキュメント](https://github.com/sekigon-gonnoc/auto-kdk/blob/master/manual/TrackBall.md#%E6%94%AF%E6%8C%81%E7%90%83%E3%81%AE%E5%9B%BA%E5%AE%9A)をご確認ください。

## 3.4.2. マウスモジュール

- こちらは、[Auto-KDK のドキュメント](https://github.com/sekigon-gonnoc/auto-kdk/blob/master/manual/TrackBall.md#%E3%82%BB%E3%83%B3%E3%82%B5%E3%83%BC%E3%81%AE%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D)をご確認ください。

## 3.4.3. 接続完了

![コントローラーとモジュールの状態](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2031%2018.jpg)

## 3.5. 全ての部品が取り付けできているか確認

- はんだ付け部分が山のすそのの様になっているか？
- ソケットが基板としっかりとはんだ付けされているか？
- はんだが部品の両方に渡ってついていないか？（ショートしている）
- はんだがボール状になっていないか?(パッドとはんだが馴染んでいない故についていない)

## 3.6. コントローラーの電池接続コネクタと電池のコネクタを確認する

![コントローラーのスイッチの右にあるのが電池コネクタ](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2051%2041.jpg)

![コネクタは上側に切り欠きがある](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2052%2002.jpg)
この画像の場合、左がマイナス側、右がプラス側になります。

![電池のコネクタ](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2052%2033.jpg)
画像は、プラス極（赤）、マイナス極（黒）を変更してあります。
商品を購入した状態では、プラス、マイナスが逆になっている場合がありますので極性を確認してください。

![電池コネクタの正しい極性](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2053%2013.jpg)

![コネクタのコードをピンを押さえて入れ替える](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2053%2053.jpg)
くれぐれもショートにはお気を付けてください。

# 4. テスト

いよいよはんだ付けした部品のチェックを行います。
ソフトウェアを コントローラー に書き込みます。

## 4.1. コントローラー にソフトを導入し動作確認

[ソフトウェアの導入](#8-%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E3%81%AE%E5%B0%8E%E5%85%A5) を参照してソフトを導入してください。

複数箇所にキースイッチを取り付けます。（できるだけキーマップで、アルファベットがある位置が良いと思います）

![キースイッチの取り付け](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2000%2015.jpg)

![できるだけ列をバラバラにしましょう](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2002%2057.jpg)

![コントローラーを取り付けます](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2003%2014.jpg)
テキストエディタやメモ帳などに文字が入力されることを確認します。ひとまず何かしらの文字が入力されて コントローラー が動作しているかだけご確認ください。

# 5. 修正

## 5.1. キーの反応しない部分を修正

はんだ付け不良が原因だと思われますのでしっかりとパッドとキーソケットがはんだでついているかを確認ください。
ソケットが浮いていないかなどの確認も必要です。

- ハンダを必要以上に溶かしすぎていないか？
- どこかとくっついていないか？
- そもそもスイッチの向きが合っているか？

# 6. 組み立て後でも取り付けできる部品の取り付け

- キーキャップを取り付ける

# 7. 組み立て

## 7.1. トッププレート

キースイッチの穴が左右で５４個あいているプレートをトッププレートと呼びます。

## 7.2. ボトムプレート

PCB 基板、コントローラーや電池が収納できるようになっているモノをボトムプレートと呼びます。

![ボトムプレートに基板、コントローラー、電池が収まった状態](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2014%2044.jpg)

## 7.3. 組み立て

ボトムプレートに基板、コントローラー、電池を取り付けプレート内に納めます。
上からトッププレートを合わせ組み付けます。
その時、[手前側のノッチのある方](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2015%2036.jpg)から合わせ最後に[上部](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2016%2012.jpg)を組み付けます。

![ケースの上部](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2016%2043.jpg)

## 7.4. スイッチの取り付け

四角の穴に準備いただいたスイッチを取り付けていきます。
取り付け時は垂直にスイッチを取り付けるようにしてください。

![四角にスイッチを取り付けた状態](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2017%2046.jpg)

傾けて取り付けますとスイッチについているピンが曲がったり折れたりしてソケットに入らなくなります。
ソケットとピンがうまくはまっていない場合は、キーが反応しなかったりその他の不具合の原因となります。

## 7.5. 組み立て完了

- ![完了](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2035%2006.jpg)

# 8. ソフトウェアの導入

ソフトウェアの導入です。

## 8.1. ZMK

Split-ergo40pct-alpha は ZMK ファームウェアに対応しています。
Split-ergo40pct-alpha では 最新の [Releases](https://github.com/nuovotaka/split-ergo40pct-alpha/releases) よりファームをダウンロードしていただき、左右のファイルがありますのでそれぞれに間違えないように書き込みを行なってください。

### 書き込み方法

1. スイッチをオフにする。
2. USB ケーブルを コントローラーと PC と接続する。
3. Boot モードでマイコンが起動しファイルを書き込める状態になります。
4. 左右それぞれに合ったファイルをドライブにドラック＆ドロップで書き込んでください。
5. 書き込みが終了すると、ドライブが消えます。

エラー等が出力された場合は、[ZMK firmware Flashing Issues](https://zmk.dev/docs/troubleshooting/flashing-issues) を確認ください。
不安な場合は、reset というファイル名のついたファイルがありますからそれを一度書き込んで、再接続の後、正しいファイルを書き込みます。

### ブルートゥースのペアリング

「split-ergo40pct」というデバイス名になります。
こちらを PC とペアリングしてください。

## 8.2.3. キー配列の変更

[Keymap-editor](https://github.com/nickcoutsos/keymap-editor) Github のページの README をよく読み [Keymap Editor](https://nickcoutsos.github.io/keymap-editor/) にアクセスしてキーマップを変更してください。

# 9. Split-ergo40pct-alpha の使い方

- レイヤーは 4 つ設定していますが増やすことも可能です。
- レイヤーに割り当てているキーに関しては、レイヤーを切り替えた時にその割り当てのキーには別のキーを割り当てない方が良いです。

以上で Split-ergo40pct-alpha の制作ガイドは終了です。
Split-ergo40pct-alpha についてのご質問や不具合等については Github の [Discussions](https://github.com/nuovotaka/split-ergo40pct-alpha/discussions) へご投稿ください。
日本語でどうぞ。なるべく早くご回答させていただきます。

## 9.1. キーコードについて

[ZMK KEYCODE](https://zmk.dev/docs/keymaps/list-of-keycodes)のサイトを参照のこと。詳しく解説されています。
