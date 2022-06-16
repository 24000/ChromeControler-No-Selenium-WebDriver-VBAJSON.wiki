### Welcome to the ChromeControler-No-Selenium-WebDriver-VBAJSON wiki!

# 概要
このリポジトリではVBAでSeleniumもWebDriverもVBAJSONも使用せずに、クロームを操作するプログラムを作成しています。

以下のような状況の方の参考になれば幸いです。

* 会社でSeleniumの導入が許可してもらえない

* Seleniumを使用しているけど、Chromeのバージョンアップに対応するのが面倒


# 実装方法

クロームをローカル内でリモートサーバーとして立ち上げ、<br>
WebSocketでChromeDevtoolsProtocol通信を行いクロームを操作しています。

# 使用方法
1. リポジトリのクラスを全てインポートする。
2. コード内で以下の変数宣言、代入を行う<br>
<pre><code>Dim 変数名 as IWebDriver  
Set 変数名 = new ChromeControler
</code></pre>

# 現在実装されているメソッド
* URLOpen()　　指定のURLを開く
* 
* 
* 

