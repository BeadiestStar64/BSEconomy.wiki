# ようこそ

BSEconomyのWIKIへようこそ！

※本プラグインはBSシリーズプラグインの一つです。他のBSシリーズプラグインを使用している場合、**BSCoreプラグインの使用をお勧めします**。

# BSCoreプラグインとは?

BSCoreプラグインは、BSシリーズプラグイン同士の連携を担当するプラグインです。

導入後にそれぞれのBSシリーズプラグインのconfirg.yml内で`Use_BSCore: true`に設定することによって、BSCoreプラグインが機能します。

**[BSCoreプラグインはこちら](https://github.com/BeadiestStar64/BSCore)**

# コマンド一覧
|コマンド名|必要な権限(デフォルト)|使い方|コマンド内容|
|:---:|:---:|:---:|:---:|
|money|bseconomy.everyone (誰でも利用できます)|/money (MCID)|実行したプレイヤーの銀行残高を表示します。|
|bank|bseconomy.admin (権限プラグインを使用しない場合、op権限が必要です)|[こちら](https://github.com/BeadiestStar64/BSEconomy/wiki/%E6%97%A5%E6%9C%AC%E8%AA%9EWIKI#bank%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E5%BC%95%E6%95%B0%E4%B8%80%E8%A6%A7)で詳しく紹介します|BSEconomyの様々な設定等を行います。|

# bankコマンドの引数一覧
|第1引数|第2引数|第3引数|第4引数|説明|
|:---:|:---:|:---:|:---:|:---:|
|reload||||config.ymlを再読み込みします。|
|money|set|(MCID)|(金額)|指定したプレイヤーの残高を、指定した金額に設定します。|
||remove|(MCID)|(金額)|設定したプレイヤーの残高を、指定した金額分減額します。|
||add|(MCID)|(金額)|設定したプレイヤーの残高を、指定した金額分増額します。|
|account|create|(MCID)|(金額)|指定したプレイヤーの口座を作成します。金額が指定されていない場合、config.yml内の初期資金が適用されます。|
||remove|(MCID)|(confirm)|指定したプレイヤーの銀行口座を削除します。confirmが空白の場合は、/bank ruinous confirmを実行し、処理を確定する必要があります。|
|ruinous|confirm|||BSEconomy内で、破滅的な行動を許可する場合のみ実行してください。このコマンドは、タブコンプリートが作動しません。|