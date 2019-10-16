# Welcome to the EicDesignLab wiki!

## よくある質問

* Q. ソースコードはどこにありますか？
  * A. ダウンロード方法も含めて https://github.com/msiplab/EicDesignLab/ に情報があります。

* Q. マニュアルと同じRaspberry Pi Zero の Fritzing パーツを選択する方法は？
  * A. キーワード「Pi Zero」でパーツ検索をしてリスタップされる「Pi Zero」パーツを選択してください。

## 補足

- マニュアル図3.2, 図5.1の回路において、フォトリフレクタのエミッタ端子に接続されている抵抗100kΩは，適宜変更してください。10kΩに変えることを推奨します。

## マニュアル訂正

### 2019年10月1日版

- 図5.1 で LED 回路が抜けています。図3.2を参考にBCM23に赤色LEDを接続してください。
- ソースコード4.1およびその他Mockテストコードにおいて，Fail時にGPIOPinInUseエラーが送出される不具合がありました。以下のように修正をしてください。

誤

      # 評価
      self.assertEqual(actual,expctd)
      # 破棄
      xxx.__del__()

正

      # 評価
      try:
        self.assertEqual(actual,expctd)
      finally:
        xxx.close()

- P.34: 誤「リモートGPIO」→ 正「SPI」