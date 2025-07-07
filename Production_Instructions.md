Split-ergo40pct-alpha(無線分割 40 パーセント＋ α)

こちらは　[Auto-KDK](https://booth.pm/ja/items/6604431) よって作成されたキーボード、 「Split-ergo40pct-alpha」 の制作ガイドになります。

<details><summary>【目次】</summary>
<!-- TOC depthfrom:1 orderedlist:true -->

- [1. 基板の確認](#1-%E5%9F%BA%E6%9D%BF%E3%81%AE%E7%A2%BA%E8%AA%8D)
  - [1.1. 同梱品](#11-%E5%90%8C%E6%A2%B1%E5%93%81)
  - [1.2. 部材調達部品](#12-%E9%83%A8%E6%9D%90%E8%AA%BF%E9%81%94%E9%83%A8%E5%93%81)
  - [1.3. マウントタイプ別の部品](#13-%E3%83%9E%E3%82%A6%E3%83%B3%E3%83%88%E3%82%BF%E3%82%A4%E3%83%97%E5%88%A5%E3%81%AE%E9%83%A8%E5%93%81)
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
  - [4.1. コントローラー にソフトを導入する](#41-%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%A9%E3%83%BC-%E3%81%AB%E3%82%BD%E3%83%95%E3%83%88%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%99%E3%82%8B)
  - [4.2. PC とキーボードを接続する](#42-pc-%E3%81%A8%E3%82%AD%E3%83%BC%E3%83%9C%E3%83%BC%E3%83%89%E3%82%92%E6%8E%A5%E7%B6%9A%E3%81%99%E3%82%8B)
- [5. 修正](#5-%E4%BF%AE%E6%AD%A3)
  - [5.1. キーの反応しない部分を修正](#51-%E3%82%AD%E3%83%BC%E3%81%AE%E5%8F%8D%E5%BF%9C%E3%81%97%E3%81%AA%E3%81%84%E9%83%A8%E5%88%86%E3%82%92%E4%BF%AE%E6%AD%A3)
- [6. 組み立て](#6-%E7%B5%84%E3%81%BF%E7%AB%8B%E3%81%A6)
  - [6.1. トップケース](#61-%E3%83%88%E3%83%83%E3%83%97%E3%82%B1%E3%83%BC%E3%82%B9)
  - [6.2. ボトムケース](#62-%E3%83%9C%E3%83%88%E3%83%A0%E3%82%B1%E3%83%BC%E3%82%B9)
  - [6.3. 組み立て](#63-%E7%B5%84%E3%81%BF%E7%AB%8B%E3%81%A6)
  - [6.4. スイッチの取り付け](#64-%E3%82%B9%E3%82%A4%E3%83%83%E3%83%81%E3%81%AE%E5%8F%96%E3%82%8A%E4%BB%98%E3%81%91)
  - [6.5. キーキャップの取り付け](#65-%E3%82%AD%E3%83%BC%E3%82%AD%E3%83%A3%E3%83%83%E3%83%97%E3%81%AE%E5%8F%96%E3%82%8A%E4%BB%98%E3%81%91)
  - [6.6. 組み立て完了](#66-%E7%B5%84%E3%81%BF%E7%AB%8B%E3%81%A6%E5%AE%8C%E4%BA%86)
- [7. ソフトウェアの導入](#7-%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E3%81%AE%E5%B0%8E%E5%85%A5)
  - [7.1. ZMK](#71-zmk)
  - [7.2. 書き込み方法](#72-%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E6%96%B9%E6%B3%95)
  - [7.3. ブルートゥースのペアリング](#73-%E3%83%96%E3%83%AB%E3%83%BC%E3%83%88%E3%82%A5%E3%83%BC%E3%82%B9%E3%81%AE%E3%83%9A%E3%82%A2%E3%83%AA%E3%83%B3%E3%82%B0)
  - [7.4. キー配列の変更](#74-%E3%82%AD%E3%83%BC%E9%85%8D%E5%88%97%E3%81%AE%E5%A4%89%E6%9B%B4)
- [8. Split-ergo40pct-alpha の使い方](#8-split-ergo40pct-alpha-%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)
  - [8.1. キーコードについて](#81-%E3%82%AD%E3%83%BC%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [9. Github について](#9-github-%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
  - [9.1. Github でアカウントを作る](#91-github-%E3%81%A7%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%82%92%E4%BD%9C%E3%82%8B)
  - [9.2. split-ergo40pct-alpha をフォークします。](#92-split-ergo40pct-alpha-%E3%82%92%E3%83%95%E3%82%A9%E3%83%BC%E3%82%AF%E3%81%97%E3%81%BE%E3%81%99)
  - [9.3. ファイルの活用](#93-%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E6%B4%BB%E7%94%A8)

<!-- /TOC -->

</details>

![完成写真](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-06-15%2013%2053%2040.jpg)

※ こちらは完成写真（マウントタイプ：インテグレーテッドマウント）になります。（参考）

> [!NOTE]
> マウントタイプ等の現在の設定値です。
> ![現在の設定値](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/ebca38220acece1f4ba86774b073c12b61030210/Doc/images/auto-kdk-pages-dev-2025-07-06.png)

> [!WARNING]
> auto-kdk にて、モジュール配置（キーレイアウト、トラックボールのレイアウト）を変更すると PCB 基板が使えなくなってしまいます。

> [!CAUTION]
> こちらの制作ガイドは、インテグレーテッドマウントタイプ（ケース、スイッチプレートが一体となっているタイプのこと）のモノになります。
> 現在のケースの設定値をご覧になりたい方は、リポジトリをフォークしていただきます。
> ローカル PC にリポジトリファイルをダウンロードして auto-kdk にアクセスします。
> 「split-ergo40pct.json」ファイルを「読込」よりアップロードしてください。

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
※ 画像は、左手側のみを掲載しています。

![必須部品](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2045%2011.jpg)

| 名前                                          | 数       | 調達先                      | 備考                                                                                                                            |
| :-------------------------------------------- | :------- | :-------------------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| 無線版コントローラ x2 セット (コンスルー付き) | 1 セット | Booth.pm                    | のぎけす屋: Auto-KDK キーボード自動設計キット                                                                                   |
| コンスルー                                    |          | 　                          | Auto-KDK キーボード自動設計キットに同梱                                                                                         |
| 14mm マウスセンサーモジュール                 | 1 個     | Booth.pm                    | のぎけす屋                                                                                                                      |
| バッテリー                                    | 2 個     | 千石電商など                | ケースに収まるサイズをお選びください (例：DTP603048, 860mAh)                                                                    |
| ケース（トップ＆ボトム）左右                  | 1 セット | JLC3DP,DMM.make など        | インテグレーテッドマウント                                                                                                      |
| Choc v2 Low Profile Switch Socket             | 54 個+   | 遊舎工房,TALP KEYBOARD など |                                                                                                                                 |
| Low Profile キースイッチ                      | 54 個+   | 遊舎工房,TALP KEYBOARD など | Choc v2 対応品をお求めください                                                                                                  |
| Low Profile キーキャップ                      | 54 個+   | 遊舎工房,TALP KEYBOARD など | Choc v2 対応で 1U サイズをお選びください                                                                                        |
| トラックボール(34mm)                          | 1 個     | アマゾンなど                | ペリックス 交換用トラックボール                                                                                                 |
| 2mm セラミックベアリングボール                | 3 個+    | アマゾンなど                | 支持球用 uxcell 10 個入りを購入して残りは予備部品                                                                               |
| FFC ケーブル(0.5mm ピッチ, 6 ピン, 同一面)    | 1 本     | アマゾンなど                | 長さはトラックボールからコントローラまでのマンハッタン距離+50mm くらいあれば十分だと思います。(uxcell: 長さ 150mm を使ってます) |
| USB ケーブル                                  | 1 本     | 遊舎工房、Amazon など       | パソコンに対応したケーブル                                                                                                      |

> [!NOTE]
> ケースを発注する場合、[auto-kdk のマニュアル（JLC3DP 編）](https://github.com/sekigon-gonnoc/auto-kdk#jlc3dp%E3%81%AB%E7%99%BA%E6%B3%A8%E3%81%99%E3%82%8B) に詳しく書かれていますのでそちらを参照ください。
> 発注に使用するファイルは、[9. Github について](#9-github-%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6) を一読していただきファイルを利用してください。
> 3D プリンターをお持ちの方でご自身でケースをプリントする場合は、PLA のフィラメントで十分です。

> [!CAUTION]
>
> Li-Po バッテリーの使用上の注意をよく確認したうえで、適切に取り扱ってください。 トラブルに関しては、当方では一切の責任を負いかねます。

## 1.3. マウントタイプ別の部品

| 名前             | 数       | 調達先                    | 備考                                    |
| :--------------- | :------- | :------------------------ | :-------------------------------------- |
| スイッチプレート | 1 セット |                           | ガスケットマウント,タッドポールマウント |
| フォーム         | 1 セット | 遊社工房など              | ガスケットマウント                      |
| タッドポール     | 必要数   | Greenkeys Shop, GEONWORKS | タッドポールマウント                    |

> [!NOTE]
> インテグレーテッドマウントタイプを選択の場合は、マウントタイプ別の部品は調達する必要はありません。

> [!CAUTION]
>
> ガスケットマウント、タッドポールマウントどちらも試験的な取り組みですのでケースなどの不具合があるかも知れません。
> その点を了承の上でマウント方式を選択してください。

# 2. 準備

## 2.1. 必要な工具

組み立てに下記の工具が必要です。
[遊舎工房](https://shop.yushakobo.jp/products/a9900to)さんの入門セットでも良いです。

| 名称                       | 入門セットに含まれているもの | 備考 |
| :------------------------- | :--------------------------- | :--- |
| はんだごて（温度調節付き） | ◯                            |      |
| こて台                     | ◯                            |      |
| こて先（C 型）             | ◯                            |      |
| はんだ（線形 φ0.8mm）      | ◯                            |      |
| はんだ吸い取り線           | ◯                            |      |
| フラックス                 | ◯                            |      |
| ピンセット（わし口）       | ◯                            |      |
| マスキングテープ           |                              |      |

## 2.2. ソフトウェア (ファームウェア)

Split-ergo40pct-alpha を動作させるには、ご準備いただいた コントローラー へファームウェアの書き込みが必要です。
こちらで準備したソフトウェアがありますのでそちらを[Releases](https://github.com/nuovotaka/split-ergo40pct-alpha/releases)よりダウンロードして書き込みを行なってください。
ソフトの書き込みについての詳細は [4. テスト](#4-%E3%83%86%E3%82%B9%E3%83%88) 及び [7. ソフトウェアの導入](#7-%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E3%81%AE%E5%B0%8E%E5%85%A5) にてソフトウェアの書き込みを行いますのでそれまでお待ちください。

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
こちらは左手側の表面になります。

![基板　裏側　左手側](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2045%2032.jpg)

> [!NOTE]
> コントローラーを取り付ける位置の穴に半田が付かないようにマスキングテープで穴を塞ぐ

写真ではすでにソケットが付いていますがコントローラーを取り付ける位置が明示されている方が裏側になります。

![キーソケット](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2057%2053.jpg)
キーソケット

![キーソケットの向き](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2058%2004.jpg)
こちらの突起のある方が基板の表側になるように基板の裏からソケットをつけるようにしてください。

- 予備ハンダを行って作業を進めてください。
- キーソケットは左右の基板で全部で５４箇所になります。
- 予備はんだだけで取り付けが終わっていないか確認をしてください。取り付け不良の原因となります。

![ソケットが基板と並行か？](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2047%2022.jpg)
キーソケットが基板と並行か？

> [!WARNING]
> ソケットが取り付けの穴にハマっておらず浮いた状態では最後の組み立て時にキースイッチがはまらなくなりますのでしっかりと基板に接しているか確認してください。

## 3.3. コントローラーへコンスルー を取り付け

コンスルーを PCB 基板に裏面から取り付けます。（向きにご注意ください。）

> [!WARNING]
> 後で抜き差しできるようにコンスルーと PCB 基板ははんだ付けしませんのでご注意ください。

> [!IMPORTANT]
> はんだ付けするのはコンスルーと コントローラー だけです。

![コントローラーを基板の裏からこの向きで取り付けます](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2047%2054.jpg)
コントローラー、コンスルーと PCB 基板

![コントローラーにコンスルーを取り付けた状態](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2048%2054.jpg)
コントローラーにコンスルーを取り付けた状態

![コンスルーのピン窓がどちらもこちらを向いている状態で取り付ける](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2049%2003.jpg)
コンスルーのピン窓がどちらもこちらを向いている状態で取り付ける

![コンスルーはキーピッチが１９mmなので両サイドの丸穴を使う](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/2feefa32c81d4cb1b458a45cba1728d7fa9a1686/Doc/images/2025-07-02%2013%2051%2041.jpg)
コンスルーの取り付け位置

- コントローラー とコンスルーをはんだで取り付けます。
- ピン数が多いのでコンスルーと コントローラー が浮かないように四隅を取り付けてください。（対角線上のピンから順番に取り付ける）
- 残りのピンをはんだ付けしていきます。

> [!IMPORTANT]
> コントローラー が故障した場合にも取り替えが可能になりますので PCB 基板とコンスルーをはんだ付けしないでください。

## 3.4. トラックボール

![FFC ケーブル](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2024%2049.jpg)
青い色の方が上になるように取り付けます。

![コンタクトタイプータイプ A で同じ側](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2025%2005.jpg)
コンタクトタイプ　タイプ　 A 　同じ側のケーブルになります。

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

基板からコントローラーを取り外し以下の作業を行う。
![コントローラーのスイッチの右にあるのが電池コネクタ](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2051%2041.jpg)

![コネクタは上側に切り欠きがある](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2052%2002.jpg)
この画像の場合、左がマイナス側、右がプラス側になります。

![電池のコネクタ](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2052%2033.jpg)
画像は、プラス極（赤）、マイナス極（黒）を変更してあります。
商品を購入した状態では、プラス、マイナスが逆になっている場合がありますので極性を確認してください。

![電池コネクタの正しい極性](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2053%2013.jpg)
電池コネクタの正しい極性

![コネクタのコードをピンを押さえて入れ替える](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2013%2053%2053.jpg)
コネクタのコードをピンを押さえて入れ替える。
くれぐれもショートにはお気を付けてください。

# 4. テスト

いよいよはんだ付けした部品のチェックを行います。
ソフトウェアを コントローラー に書き込みます。その際、電池は接続されていなくてもコントローラーにソフトウェアを書き込むことは可能です。
コントローラーのスイッチをオフにして USB ケーブルをさすことで行うことができます。
詳しくは、[7.2. 書き込み方法](#72-%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E6%96%B9%E6%B3%95) を参照ください。

※ コントローラーのスイッチをオフにして USB ケーブルをさし、電池の充電を行います。
コントローラーの LED が点灯します。消灯で満充電です。

## 4.1. コントローラー にソフトを導入する

[7. ソフトウェアの導入](#7-%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E3%81%AE%E5%B0%8E%E5%85%A5) を参照してソフトを導入してください。

複数箇所にキースイッチを取り付けます。（できるだけキーマップで、アルファベットがある位置が良いと思います）

![キースイッチの取り付け](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2000%2015.jpg)
キースイッチの取り付け。ピンが２本のモノと３本のモノがありますが、最低でも２本はソケットに刺さっていないとキーの反応がありません。

![できるだけバラバラにしましょう](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2002%2057.jpg)
バラバラに取り付けましょう。

![コントローラーを取り付けます](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2003%2014.jpg)

## 4.2. PC とキーボードを接続する

- ブルートゥースでペアリングします。「split-ergo40pct」が表示されなければ、何かの不具合がある可能性があります。
- ソフトが書き込まれているか、電池が充電されているかを確認してください。
- トラックボールが付いている関係上、メインは右手側、サブが左手側になります。
- テキストエディタやメモ帳などに文字が入力されることを確認します。ひとまず何かしらの文字が入力されて コントローラー が動作しているかだけご確認ください。

# 5. 修正

## 5.1. キーの反応しない部分を修正

はんだ付け不良が原因だと思われますのでしっかりとパッドとキーソケットがはんだでついているかを確認ください。
ソケットが浮いていないかなどの確認も必要です。

- ハンダを必要以上に溶かしすぎていないか？
- どこかとくっついていないか？
- そもそもスイッチの向きが合っているか？

# 6. 組み立て

## 6.1. トップケース

キースイッチの穴が左右で５４個あいている形状のモノをトップケースと呼びます。

## 6.2. ボトムケース

PCB 基板、コントローラーや電池が収納できるようになっているモノをボトムケースと呼びます。

![ボトムケースに基板、コントローラー、電池が収まった状態](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2014%2044.jpg)
ボトムケースに基板、コントローラー、電池が収まった状態

## 6.3. 組み立て

ボトムケースに基板、コントローラー、電池を取り付けケース内に納めます。
上からトップケースを合わせ組み付けます。
その時、手前側のノッチのある方から合わせ最後に上部を組み付けます。

![手前側のノッチのある方](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2015%2036.jpg)
手前側
![上部](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2016%2012.jpg)
上部

![ケースの上部](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2016%2043.jpg)
ケースの上部

## 6.4. スイッチの取り付け

四隅の穴に準備いただいたスイッチを取り付けていきます。
取り付け時は垂直にスイッチを取り付けるようにしてください。

![四隅にスイッチを取り付けた状態](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2017%2046.jpg)
四隅にスイッチを取り付けた状態

傾けて取り付けますとスイッチについているピンが曲がったり折れたりしてソケットに入らなくなります。
ソケットとピンがうまくはまっていない場合は、キーが反応しなかったりその他の不具合の原因となります。

## 6.5. キーキャップの取り付け

- キーマップを変更してからでも大丈夫です。

## 6.6. 組み立て完了

- ![完了](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/3afb500baeedcfc2237389f16e8c50b6784ab41c/Doc/images/2025-07-02%2014%2035%2006.jpg)

# 7. ソフトウェアの導入

ソフトウェア（ファームウェア）の導入です。

## 7.1. ZMK

Split-ergo40pct-alpha は ZMK ファームウェアに対応しています。
Split-ergo40pct-alpha では 最新の [Releases](https://github.com/nuovotaka/split-ergo40pct-alpha/releases) よりファームをダウンロードしていただき、左右のファイルがありますのでそれぞれに間違えないように書き込みを行なってください。

## 7.2. 書き込み方法

1. コントローラーのスイッチをオフにする。
2. USB ケーブルを コントローラーと PC と接続する。
3. コントローラーが Boot モード になります。そして、ソフトウェア（ファームウェア）を書き込める状態になります。
4. 左右それぞれに合ったファイル（左手側 : split_ergo40pct_left-akdk_bt1-zmk.uf2, 右手側 : split_ergo40pct_right-akdk_bt1-zmk.uf2）をドライブにドラック＆ドロップで書き込んでください。
5. 書き込みが終了すると、ドライブが消えます。

エラー等が出力された場合は、[ZMK firmware Flashing Issues](https://zmk.dev/docs/troubleshooting/flashing-issues) を確認ください。
不安な場合は、reset というファイル名のついたファイルがありますからそれを一度書き込んで、再接続の後、正しいファイルを書き込みます。

## 7.3. ブルートゥースのペアリング

「split-ergo40pct」というデバイス名になります。
こちらを PC とペアリングしてください。

- 上手く接続できない時は、[zmk connection-issues](https://zmk.dev/docs/troubleshooting/connection-issues) を確認ください。
  Windows PC で Realtek 製 や Intel 製 のチップを使っている場合や、Broadcom チップセットを搭載した古い Intel Mac をご利用の場合に稀に接続が上手くいかない時があります。
  特に PC 側からキーボードが認識されているにも関わらず接続できない時は、[Discussions](https://github.com/nuovotaka/split-ergo40pct-alpha/discussions) で質問してください。
  こちらでファイルを用意します。

## 7.4. キー配列の変更

- 現在のキーマップは、以下です（Mac 用 US 配列）
  ![keymap](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/2feefa32c81d4cb1b458a45cba1728d7fa9a1686/keymap.png)

[Keymap-editor](https://github.com/nickcoutsos/keymap-editor) Github のページの README をよく読み [Keymap Editor](https://nickcoutsos.github.io/keymap-editor/) にアクセスしてキーマップを変更してください。
キーマップ変更後は、ソフトウエアの書き換えが必要になります。

> [!NOTE]
> 動画で使い方を徹底解説しているのがありましたので参考までに。
> 繊細ガジェットレビュー さんの Youtube が参考になると思います。
> [How to use Keymap Editor](https://www.youtube.com/watch?v=gD6gS43Troc)

# 8. Split-ergo40pct-alpha の使い方

- レイヤーは 4 つ設定していますが増やすことも可能です。
- レイヤーに割り当てているキーに関しては、レイヤーを切り替えた時にその割り当てのキーには別のキーを割り当てない方が良いです。

以上で Split-ergo40pct-alpha の制作ガイドは終了です。

> [!NOTE]
> Split-ergo40pct-alpha についてのご質問や不具合等については Github の [Discussions](https://github.com/nuovotaka/split-ergo40pct-alpha/discussions) や issues へご投稿ください。
> 日本語でどうぞ。なるべく早くご回答させていただきます。

## 8.1. キーコードについて

[ZMK KEYCODE](https://zmk.dev/docs/keymaps/list-of-keycodes)のサイトを参照のこと。詳しく解説されています。

# 9. Github について

## 9.1. Github でアカウントを作る

- アカウントをお持ちの方は次へ
- メールアドレスとパスワードを設定しアカウントを作る

![新規アカウントを作成した状態](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/cdd34debdedeb47b372b17a8b0afe31505ca488f/Doc/images/github-dashboard.jpg)

## 9.2. split-ergo40pct-alpha をフォークします。

簡単にいうと自分のアカウントにファイルのコピーを作成すること

![ファイルの検索](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/cdd34debdedeb47b372b17a8b0afe31505ca488f/Doc/images/github-dashboard.jpg)
検索をしてファイルを探す

![ファイルのフォークの準備](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/cdd34debdedeb47b372b17a8b0afe31505ca488f/Doc/images/github-search.jpg)

- ファイルをフォークします
- １から順番にクリックしてください。

![ファイルのフォークをする](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/cdd34debdedeb47b372b17a8b0afe31505ca488f/Doc/images/github-nuovotaka-split-ergo40pct-alpha.jpg)
![create fork](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/cdd34debdedeb47b372b17a8b0afe31505ca488f/Doc/images/github-nuovotaka-split-ergo40pct-alpha-fork_page.jpg)

- 「Create fork」でファイルをフォークします

![ファイルのダウンロード](https://github.com/nuovotaka/split-ergo40pct-alpha/blob/cdd34debdedeb47b372b17a8b0afe31505ca488f/Doc/images/github-new-account-split-ergo40pct-alpha.jpg)

- ファイルのフォークができました
- 続いてファイルを自分の PC へコピーします
- 順番に押下しファイルをダウンロードします

## 9.3. ファイルの活用

> [!NOTE]
>
> - ケースの発注の場合は、フォルダの中の「case」から「stl」という拡張子がついているファイルを JLC3DP へアップロードしてください。
> - ケースのマウントの方式を変更したい方は、こちらのファイルの中の「json」という拡張子がついているファイルを使って auto-kdk にアクセスし「読込」よりファイルをアップロードして変更してください。
