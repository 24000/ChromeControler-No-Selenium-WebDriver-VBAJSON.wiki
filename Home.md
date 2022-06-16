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
* URLOpen()　<br>指定のURLを開く
* ExecuteJavaScript() <br>JavaScriptコードの実行
* GetElementByXpath() <br>Xpathで指定する要素の取得
* SwitchFrameByNameOrURLOrIndex　<br>iframeの切り替え
* SwitchFrameToDefault <br>デフォルトフレームへ切り替え
* IsExistsElementByXpath <br>Xpathで指定する要素の存在確認
* WaitForElementToAppearByXpath <br>Xpathで指定する要素の出現を最大指定秒数待つ
* PushOkButtonOnDialog <br>アラートダイアログのOKボタン押下
* SleepByWindowsAPI <br>指定ミリ秒数待つ