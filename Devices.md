# Devices (Router)
このリポジトリ内で弄ってるルータなど。

## Buffalo WHR-G300N (master)
~~dtsでmtdパーティションが定義されておらず、起動中にKernelPanicを起こす問題を修正。~~
-> 2017/08 末辺りにLEDE公式で修正された

- ~~ただしネットワーク周りが挙動不審で、WANとLANをブリッジするとループ（？）っぽい挙動を起こし、過負荷に陥って死ぬ~~
  - いつの間にか修正されていた（2017/01/22 確認）
- ~~ブリッジせず純粋にルータとして使うだけなら、まあなんとか~~
- SoCのスペック的にパワーは無し
- Flashが4MBポッキリなので、USB関連無いとはいえぶっちゃけキツイ
- シリアル立ててコンソール読んで、U-Bootのコマンドラインから`$run ut_fw`を実行。そうすると192.168.1.2にfirmware.binをTFTPで取りに行くので、sysupgradeファームを取らせればOK

## Buffalo WZR-900DHP (master)
torvalds/linux のdtsにて、LEDが定義されておらずLuCIから設定できない問題を修正。

- SoC 1c1T 800MHz, Flash 128MB, RAM 256MBとそれなりのスペック
- USB 3.0 Type-A搭載
- 以前導入したときはCFE miniWebServerからの導入で問題なかったような気がするものの、最近試したらNG。CFEからnflash1.trx2をeraseしたうえでnflash1.trxにフラッシュするやり方に
    - ちょくちょくI/O errorを出すようになった個体がある（普通に動くけどsysupgradeでコケたり）
- WZR-900DHP2とハード的には同一の模様

## Nexx WT1520 (master)
~~dtsにreset buttonが定義されておらず、ネットワークの設定をしくじるとシリアル無しでは詰む問題を修正。~~

修正したコードがKernel 4.9辺りから動作せず、諦めて修正部分を削除

LuCIのSwitch設定に表示されていた実際には存在しないポートを削除。

- リセットボタン関連の情報は [もくのすけのスペース](https://mokunosuke.wordpress.com/2014/10/20/windows%e4%bd%bf%e3%81%84%e3%81%aeopenwrt%ef%bc%88%e3%83%93%e3%83%ab%e3%83%89%e7%b7%a8%ef%bc%89/) より（多謝）
- WAN x1, LAN x1の2ポート構成
- Flashが4MBなうえ、USB周りのパッケージも必要なのでWHR-G300N以上につらい
- シリアルを読んでU-Bootからsysupgradeファームを投げつけるか、オリジナルファームで立ち上がっているtelnetを利用する（[参考](http://nullpoarchives.orz.hm/dn-84749_openwrt.html)）

## Nexx WT3020 (master)
LuCIのSwitch設定で表示されていた、実際には存在しないポートを削除。

- WT1520同様、WAN x1, LAN x1 計2ポート構成
- Flashが8MBのため、WT1520よりも一気に楽になる
- WT1520と同様に投入

## Planex VR500 (master)
Flashの扱いに関する、srchack氏のパッチを導入。無しでは再起動に失敗する。

- 前から投げられてるのに一向にマージされないとかなんとか
    - 最近動きがあったらしい（？）
- SoC 2C4T 880MHz, Flash 64MB, RAM 256MB
- USB 3.0 Type-A, 2.0 Type-A 各1ポート搭載
- srchack氏のブログに紹介されている通り、純正ファームのWebUIからinitramfsファーム投入後、そこからsysupgradeファームで上書き
- ハード的にはVR500-A1が同一っぽい？

## IO-DATA WN-G300DGR (device/wn-g300dgr)
2chのOpenWrtスレで話題が出ており、気になったため試しに機種サポートを追加してみたもの

- WAN x1, LAN x3 計4ポート構成
  - SoC は RT3052 だがスイッチチップ (RTL8366RB) を別途搭載し、全ポート 1Gbps 対応を実現
- Flash 4MB, RAM 32MB
- ***当該ルータを持っていないので検証不可、人柱向け***
- 大半のコードは構成が似通っている Sitecom WL-351 からの流用
- LED と button 類は個別に適切にしたほうが良いかと思い、一旦すべて削除
- USB 関連のパッケージは導入済み
  - dts かどこかで別途定義する必要があった気がする（WL-351 には USB ポートが無い）
- 実機へのファーム投入については [ここ](http://royalwin.blog.so-net.ne.jp/2013-02-20) を参考
