### Welcome to the ChromeControler-No-Selenium-WebDriver-VBAJSON wiki!

# 概要
このリポジトリではVBAでSeleniumもWebDriverもVBAJSONも使用せずに、クロームを操作するプログラムを作成しています。

以下のような状況の方の参考になれば幸いです。

* 会社でSeleniumの導入が許可してもらえない

* Seleniumを使用しているけど、Chromeのバージョンアップに対応するのが面倒


# 実装方法

クロームをローカル内でリモートサーバーとして立ち上げ、WebSocketでChromeDevtoolsProtocol通信を行う事でクロームを操作しています。


