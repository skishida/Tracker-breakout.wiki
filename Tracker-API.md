# OpenVR / Unity でトラッカーを触る

## 入力確認

### かんたんな動作確認


* ｢トラッカーの役割｣ を｢ハンドヘルド｣に設定
  * ![](img/svr-config.png)
* 画面を戻り，｢コントローラのテスト｣を選択
* 左下から該当のトラッカー(本物のコントローラーと間違えないように!)を選択
  * ![](img/svr-ctrl.png)
* 2番ピン(GND)と3~6番ピンを接続してみて(3~6をGNDに落としてみて)反応があることを確認
* ![](img/svr-ctrl-off.png)
* ![](img/svr-ctrl-on.png)



## 出力確認

以下のスクリプトを適当なGameObjectにアタッチして，適当に用意したボタンなどから `OnClick()` を呼んであげます．

※ トラッカーの役割を｢無効｣に設定する必要があります．

```C#
using UnityEngine;
using Valve.VR;
using System;

public class VibrationTest : MonoBehaviour
{
  public SteamVR_Input_Sources hand;
  public SteamVR_Action_Vibration vibration;

  [Range(0, 3500)] public float freq = 220f;
  [Range(0, 10)] public float dura = 1f;
  [Range(0, 1)] public float amp = 1f;

  void Update()
  {
  }

  public void OnClick()
  {
    Debug.Log("clicked");
    vibration.Execute(0, dura, freq, amp, hand);
  }
}
```

関数の詳細は以下の通り．

https://valvesoftware.github.io/steamvr_unity_plugin/api/Valve.VR.SteamVR_Action_Vibration.html より
```C#
public void Execute(float secondsFromNow, float durationSeconds, float frequency, float amplitude, SteamVR_Input_Sources inputSource)
```
|Type|Name|Description|
|-|-|-|
|System.Single|secondsFromNow|How long from the current time to execute the action (in seconds - can be 0)|
|System.Single|durationSeconds|How long the haptic action should last (in seconds)|
|System.Single|frequency|How often the haptic motor should bounce (0 - 320 in hz. The lower end being more useful)|
|System.Single|amplitude|How intense the haptic action should be (0 - 1)|
|SteamVR_Input_Sources|inputSource|The device you would like to execute the haptic action. Any if the action is not device specific.|

### トラッカーに対して実行すると

もちろん，上記APIの想定通りの振動をしてくれるのは，VIVEコントローラーやIndexコントローラーなどのLRA(Haptic振動子)が搭載されている機種に限られます．

VIVEトラッカーに対してこれを実行したときの挙動を以下に示します．

* ポゴピンから80~4000msの間，H(約3.3V)が出力される．
* 出力される時間はおおよそ以下のようにして決定されている模様(実測に基づく推測)
  * `出力 [ms] = lerp(80, 500000 / Freq [Hz], Amplitude)` 
  * Duration は関与しない．
  * Freqの範囲は125~3300Hz．100を指定しても125Hzと同じ挙動を示す．
  * 例:500Hz，Amp=0.4のとき，248ms
  
### (余談)Index Controllerに対して実行すると

* Freq は25~3300Hz程度間では変化する模様．

## 注意

* 試行錯誤的に求められた値が記述されています．
* SDKのバージョンやトラッカーのファームウェアverによって挙動が異なることがあります．
  * SteamVR Plugin 2.5.0 (sdk 1.8.19)
  * 2020/7月時点でトラッカーのファームウェアは最新