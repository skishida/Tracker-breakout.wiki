# VIVE Trackerのハードウェア仕様


## Tracker (2018)

* https://fccid.io/NM82PYV200
  * AT SAM G55J 19
    * 120 MHz(MAX) Cortex-M4 with FPU
  * nRF82832(MAX) (Bluetooth)
    * 64 MHz Cortex-M4 with FPU
  * MPU6500 6DoF IMU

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