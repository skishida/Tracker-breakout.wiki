# VIVE Trackerのハードウェア仕様


## Tracker (2018)

* https://fccid.io/NM82PYV200
  * AT SAM G55J 19
    * 120 MHz(MAX) Cortex-M4 with FPU
  * nRF82832(MAX) (Bluetooth)
    * 64 MHz Cortex-M4 with FPU
  * MPU6500 6DoF IMU
  * ICE40HX8K FPGA

* https://developer.vive.com/resources/knowledgebase/vive-tracker-developer-guidelines/
  * ポゴピンの電流出力は最大 20 mA
  * AC接続のUSB経由の充電は1000mA，フル充電に2時間
  * ポゴピン入力の充電は500mA，フル充電に3時間


## Tracker (2017)

* https://fccid.io/NM82PYV100
  * LPC 11U37F
    * 50 MHz(MAX) Cortex-M0
  * nRF51822 (Bluetooth)
    * 16 MHz(MAX) Cortex-M0
  * MPU6500 6DoF IMU
  * ICE40HX8K FPGA
  * M25P40 SPI Flash

* https://developer.vive.com/resources/knowledgebase/vive-tracker-developer-guidelines/
  * 電流出力は最大 20 mA
  * AC接続のUSB経由の充電は1000mA，フル充電に1.5時間
  * ポゴピン入力の充電は500mA，フル充電に3時間


## 補足

* 両verでElectrical Characeristicsに違いがない
  * 2017のほうは，LPC11u37のデータシートと一致
    * https://www.nxp.com/docs/en/data-sheet/LPC11U3X.pdf
      * Table.5 Static characteristics 内｢High-drive output pin｣
  * 2018のほうは，ATSAMG55Jと完全には一致しない
    * http://ww1.microchip.com/downloads/en/devicedoc/Atmel-11289-32-bit-Cortex-M4-Microcontroller-SAM-G55_Datasheet.pdf
      * Table 39-3.DC Characteristics

## 各ピンの使い方


## ポゴピン経由の充電時の挙動

* 手持ちの環境でざっくりと測定しました．
  * 用意した5V電源の出力側のコンデンサの影響などが含まれる可能性があります．
* 電池残量約30%→100%まで
  * だいたい400mA～420mAで充電されるようです．
  * 充電が完了する10分前あたりから，200mAくらいまでゆっくり電流値が減ります．
  * 200mAを切ったあたりで30mAほどに落ち込みます．とくに何もしなければこの状態がずっと続きます．
* 100%になった状態から電源を入れるなど
  * 電源ボタンを長押しすると，100mAほど消費し始めます．
  * PCとのリンクが確立すると，一瞬350mAほど消費しますが，1分程かけて270mAまで減ります．
  * その後，起動している間は130mAほど消費し続けます．

* ちなみに，POWERピンとGRIPボタンは共通となっています．
  * これは，当然，ボタン入力と給電が排他利用であることを示しています．
  * GRIPピンが2.5V程で内部プルアップされており，ボタンなどでGNDに落としてあげることで入力判定がなされます，
    * 他のピンは3.3Vで内部プルアップされているようです．


