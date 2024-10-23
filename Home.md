# 電子情報通信設計製図wikiへようこそ!

マニュアルの訂正や補足事項などをまとめています。適宜参照してください。

## デモ用回路図作成の際の注意

以下の手順にしたがい、Schematic Frameを回路図に挿入してください。
1. Fritzing上で回路図表示に切り替え
1. パーツウィンドウから「Schematic Frame」を検索し、回路図上に配置<p align="center"><img src="https://github.com/msiplab/EicDesignLab/wiki/materials/fritzingpdf1.png"
width="360px"></p>
1. インスペクターウィンドウのproject欄に「R6電子情報通信設計製図　第〇班」と記載
1. descr欄に「センサ・アクチュエータ中間報告デモ回路」と記載
1. （オプション）rev欄にバージョン番号「1」などを記載<p align="center"><img src="https://github.com/msiplab/EicDesignLab/wiki/materials/fritzingpdf2.png"
width="360px"></p>
1. メニューバーから「ファイル」→「エクスポート」→「as Image」→「PDF...」を選択<p align="center">
<img src="https://github.com/msiplab/EicDesignLab/wiki/materials/fritzingpdf3.png"
width="360px"></p>

1. 保存場所とファイル名を指定して「保存」
1. 保存したPDFファイルをTeamsの各グループ提出フォルダから提出

## よくある質問

* Q. ソースコードはどこにありますか？
  * A. ダウンロード方法も含めて https://github.com/msiplab/EicDesignLab/ に情報があります。

* Q. マニュアルと同じRaspberry Pi Zero の Fritzing パーツを選択する方法は？
  * A. キーワード「Pi Zero」でパーツ検索をしてリストアップされる「Pi Zero」パーツを選択してください。

* Q. MCP3004の部品パーツが見当たらないのですがどこからかダウンロード出来たりするのでしょうか？
  * A. まず、パーツリストから「IC」を見つけてください。次にインスペクターで「chip label」に「MCP3004」と入力し、「Edit Pin Labels」を編集してください。

## 補足

- SDカードの容量が足りなくなってきたと思ったら以下のコマンドを試してみてください。

      $ sudo apt-get autoremove

  もしくは

      $ sudo apt-get autoclean

- マニュアル図3.2, 図5.1の回路において、フォトリフレクタのエミッタ端子に接続されている抵抗100kΩは，適宜変更してください。10kΩに変えることを推奨します。
- スレッド版ライントレーサー用クラス定義の例です。メソッド line_follow()の出力をRobotオブジェクトの source に繋ぐことができます。

      import numpy as np
      
      class LineFollower:
          def __init__(self,photorefs):
              self.prs = photorefs                
          
          def prs2mtrs(self):
              """ フォトリフレクタの値をモーター制御の強度値に変換 """
              # フォトリフレクタの値を読み出し
              vec_x = np.array([ self.prs[idx].value for idx in range(len(self.prs)) ])
              
              # モーター制御の強度値を計算（ここを工夫）
              vec_y = ... 
 
              # 出力範囲を[-1,1]に直して出力
              left, right = vec_y[0], vec_y[1]
              return (clamped(left),clamped(right))

          def line_follow(self):
              while True:
                  yield self.prs2mtrs()

      def clamped(v):
          return max(-1,min(1,v))

## マニュアル訂正

### 2019年10月1日版

- P.43 のコマンド例に誤りがあります。

誤

      $ sudo cp eiclab_shutdown_button.py /usr/local/sbin/a

正

      $ sudo cp eiclab_shutdown_button.py /usr/local/sbin/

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