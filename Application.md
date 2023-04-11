# GMT Motor Test Kit 使用手冊 

*update: 2022.03.16*

## Table of Contents

:::spoiler

[toc]

:::

## **APP Download Link**

[github v0.1.2.7:arrow_left:](https://github.com/billwanggithub/GMT_Motor_Testkit_Release_new/blob/570e5ca656ca2e2d25dbffb42402e4ff2824938b/APP/motor_testkit_v0.1.1.2.7z)

## **Firmware Download Link**

[github v0102:arrow_left:](https://github.com/billwanggithub/GMT_Motor_Testkit_Release_new/blob/1a2c8fc899bfc13b1ec24ecd332780964ef3ccaa/firmware/motor_testkit_0102.bin)

---

## **Features**

* **Cycle by Cycle realtime** PRM motoring/recording
* Integrated Power Supply Control
* Current Meaurement by **build-in ADC**
* **Histogram** for startup test result
* **Error Capturing** on Startup test
* **Realtime** plot of RPM and current

---

## **Test Overview**

```mermaid
flowchart LR
motortest["Motor#nbsp;Test"]
  node_1("Startup#nbsp;Test")
  node_2("Fan#nbsp;Curve#nbsp;Test")
  node_3("Rolling#nbsp;Test")
  node_4("Simple#nbsp;Mode")
  node_5("Sweep#nbsp;Mode")
  node_6("Lookup#nbsp;Table#nbsp;Mode")
  node_10("Simple#nbsp;Mode")
  node_11("Voltage#nbsp;Jump#nbsp;Mode")
  node_12("Duty#nbsp;Jump#nbsp;Mode")
  node_7("Duty#nbsp;Loop")
  node_8("Voltage#nbsp;Loop")
  motortest --> node_1
  motortest --> node_2
  motortest --> node_3
  node_1 --> node_4
  node_1 --> node_5
  node_1 --> node_6
  node_3 --> node_10
  node_3 --> node_11
  node_3 --> node_12
  node_2 --> node_7
  node_2 --> node_8
```

---

## **Startup(啟動) Test**

### 測試參數定義

#### `Pole Pairs`

>![pole pairs](https://i.imgur.com/fnBMmBt.png)
>
>提供FG頻率換算RPM
>
> :bulb:RPM計算公式如下
>
> $$
> RPM = \frac{FG\ Frequency(Hz)\ *\ 60}{Pole\ Pairs}
> $$
>![RPM Calculation](https://i.imgur.com/FeqiaYy.png)

#### `Max. Test Time/Motor Stop Delay`

>![1](https://i.imgur.com/j8vmImd.png)
>![1](https://i.imgur.com/FPGrqZJ.png)
>:::info
>:bulb: Max. Test Time是在量測到第一個FG才開始計算
>
>:bulb: FG消失1秒後如果馬達還有慣性續轉,可調整Motor Stop Delay.等馬達真正停轉後再開始下一次測試
>:::

#### `Duty On/Off Stuff`

>![1](https://i.imgur.com/Dl11QYt.png) ![1](https://i.imgur.com/raYEeix.png)
![1](https://i.imgur.com/uHWvBxo.png)

#### `Power On/OFF Stuff`

>![1](https://i.imgur.com/9zpcNCV.png) ![1](https://i.imgur.com/j8vmImd.png)

#### `RPM Limit`

>![1](https://i.imgur.com/EKyjU9n.png)
>
>:warning: FG 頻率在**1Hz以下**均視為0Hz(RPM=0, 停轉)
>![RPM Limit](https://i.imgur.com/mEK9Bub.png)

#### `Max. 1st FG Time/Start Stall Time`

>:::info
>:bulb:==Start Stall Time==
>
> 啟動時超過**Stall Time**時,尚未看到第一個FG變化,**會停止**本次測試跳到下一次測試
>
>:bulb:==Max. 1st FG Time==
>
>啟動時若第一個FG變化超過**Max. 1st FG Time**,**不會停止**本次測試,若error有勾選會記錄
>:::
>![1](https://i.imgur.com/cyUqiir.png) ![1](https://i.imgur.com/TiLXdhE.png)

#### `Running RPM error`

>![1](https://i.imgur.com/n0QpK0X.png)
![1](https://i.imgur.com/5n9kdj9.png)
$$
 \Large \color{Red}{Rising\ RPM\ Error  = \LARGE \frac{RPM_{n+1}-RPM_{n}}{RPM_{n}}} \\
\Large \color{Red}{Falling\ RPM\ Error = \LARGE\frac{RPM_{m}-RPM_{m+1}}{RPM_{m+1}}}
 $$

#### `Auto Stable Test`

>:bulb: **Enable**時,在指定的轉速穩定時間內達成[轉速穩定條件](https://hackmd.io/VTtx3Je1R2-bkXGfu2KUkg?both#%E8%BD%89%E9%80%9F%E7%A9%A9%E5%AE%9A%E6%A2%9D%E4%BB%B6)時會停止本次測試跳到下一次測試.否則會提示test time out
>
>:bulb: **error**有**打勾**時,當設定的轉速穩定時間內未到達轉速穩定條件,會提示unstable error
>
>![1](https://i.imgur.com/EzyQMVk.png)
>
>##### **誤差計算方式**
>
>![1](https://i.imgur.com/hYO3MTC.png)
$$
>\Large \color{Red}{error1  = \LARGE \frac{max-average}{average}} 
$$
$$
\Large \color{Red}{error2  = \LARGE \frac{average-min}{average}} \\
$$
>
>##### 轉速穩定條件
>
> :bulb: **在設定的時間(Time)內的RPM的平均值與此時間內的最大RPM的誤差(error1)或最小RPM的誤差(error2)均要小於設定值(error)**
>
> $$
\LARGE \color{Red}{max最大值(erro1, error2) <= {誤差設定值error(\%)\ in\ Stable\ Time}}
$$

#### `Snapshot`

>![1](https://i.imgur.com/2nVasXZ.png)
>
>:bulb: 每次測試RPM曲線會儲存成png圖檔

---

### Basic Test

![pic](https://i.imgur.com/7TfHqti.png) ![pic](https://i.imgur.com/Xl44vz5.png)

---

### Sweep Test

![1](https://i.imgur.com/TWn70KX.png)

#### 設定Duty及Power測試參數

  ![1](https://i.imgur.com/XHmgBh0.png)

#### 設定ON/OFF Mode

![1](https://i.imgur.com/napFBTa.png)

* Duty Loop

```csharp=
foreach (power in power list)
{
    foreach (duty in duty list)
    {
        //Max. Test Time是否超過?
        //Enable Auto Test Enabled => RPM是否穩定?
        //紀錄RPM,電流,電壓,Duty..
    }
}
```

* Voltage Loop

```csharp=
foreach (duty in duty list)
{
    foreach (power in power list)
    {
        //Max. Test Time是否超過?
        //Enable Auto Test Enabled => RPM是否穩定?
        //紀錄RPM,電流,電壓,Duty..
    }
}
```

---

### Lookup Table Test

* 先做一次 [Fancurve test](https://hackmd.io/VTtx3Je1R2-bkXGfu2KUkg?both#Fan-Curve%E8%BD%89%E9%80%9F%E6%9B%B2%E7%B7%9A-Test)
  * 設定 Sweep type: Duty or Power
  * 只要勾選UP即可.設定每一步的測試時間(Sampling time )

    ![1](https://i.imgur.com/K8tINN7.png)
    ![1](https://i.imgur.com/hCEapPA.png)

  * 觀察每個step轉速是否穩定,視需要加減Sampling Time

    ![1](https://i.imgur.com/vuFzvpM.png)
  
  * 結果會存成 fancurve***.csv

    ![1](https://i.imgur.com/qGSVDZW.png)

* 切換到Startup Test. 勾選 Lookup table

    ![1](https://i.imgur.com/bTkGvNa.png)

* 切換到Lookup Table. 載入fan curve table.
  >==只會載入方向是UP的測試結果==

    ![1](https://i.imgur.com/zNSrK0J.png)

* 設定Final RPM與Target RPM的±誤差範圍

    > ***Target RPM相關測試參數***

    ![1](https://i.imgur.com/HrPJDKx.png)

* 點擊測試按鈕
![1](https://i.imgur.com/qGjQ4xr.png)

:bulb: Startup Test Histogram可儲存成csv格式

![1](https://i.imgur.com/obRklLE.png)

:bulb:　Startup Test測試表格相關功能

![1](https://i.imgur.com/HPA9EgF.png)

---

## **Fan Curve(轉速曲線) Test**

![1](https://i.imgur.com/SSGZIJM.png)

### **Sweep Type**

#### Duty loop(Power Fixed)

```c=
foreach (power in power list)
{
    foreach (duty in duty list)
    {
        Delay(sampling time)
        //紀錄RPM,電流,電壓,Duty..
    }
}
```

#### Voltage loop(PWM FIxed)

```c=
foreach (duty in duty list)
{
    foreach (power in power list)
    {
        Delay(sampling time)
        //紀錄RPM,電流,電壓,Duty..
    }
}
```

---

## **Rolling(滾動模式) Test**

![1](https://i.imgur.com/f5G9b1k.png)
![1](https://i.imgur.com/uJqWdzV.png)

:::info
:bulb: ==RPM Window Size==: RPM視窗內的RPM點數
:::

### Simple Mode

![1](https://i.imgur.com/smw37ON.png)

### Duty Jump Mode

>==可設定多點Duty來回跳動==
![1](https://i.imgur.com/Itwdotn.png)

### Voltage Jump Mode

>==可設定多點電壓來回跳動==
![1](https://i.imgur.com/a8zYVGn.png)

## Setting

![Setting](https://i.imgur.com/3eiqN8p.png)

* **Save as default**:
    存成APP 啟動時所載入的設定檔
* **Save as ..**:
    另存新檔
* **Load from file**:
    載入之前儲存的設定檔

## **Others**

:bulb:　可使用 ==CTRL+ALT+Z== Hot Key 截圖到 Clipboard

> 把鼠標移動到你要的圖上 再按CTRL+ALT+Z

> 可改成==CTRL+ALT+A==

選擇Hotkey

 ![Select Hotkey](https://i.imgur.com/hAiRcmO.png)

存成default setup後重啟APP

![](https://i.imgur.com/HhTTdTN.png)


:warning: **FG 頻率在==1Hz==以下均視為0Hz(RPM=0, 停轉)**

---

## **Firmware更新**

* 關掉motor test APP
* 按住==S1==按鍵
![hardware config](https://i.imgur.com/f3a0L7F.png)
* 重新插拔USB線後再放掉==S1==
* 執行Firmware_Upgrade.exe
* 檢查左下角是否顯示==ON==
![on sign](https://i.imgur.com/rKw4PKa.png)
* 按下FIRMWARE UPDATE
![upgrade button](https://i.imgur.com/GifpK2Z.png)
* [選取firmware(.bin)](https://hackmd.io/VTtx3Je1R2-bkXGfu2KUkg?both#Firmware-Download-Link)
* 更新firmware結束後,重新插拔USB線

---

## **Release Notes**

* v0.1.2.6, 230407
  * Fix pwm scroll bar on rolling  test bug
* v0.1.2.6, 230314
  * Copy to clipboard hot key can be changed to CTRL+ALT+A/Z
  * Fix zero current bug
* v0.1.2.5, 230310
  * Fix  dataGridView_lookup_table_CellFormatting() bug
* v0.1.2.4, 230310
  * fix duty jump  bug
* v0.1.2.3, 230209
  * .netframwork 4.8 downto .netframework 4.7
* v0.1.2.2, 221128
  * Modify Help path
  * Add Max. current calculation exception handling
* v0.1.2.0, 221012
  * Add INA226 current sensor support
  * 修改PWM scrollbar
* v0.1.1.2, 220912
  * 修正rolling jump datalog 同步問題
* v0.1.1.1, 220907
  * 修正rolling duty jump時無data log問題
* v0.1.1.0, 220905
  * 加入在測試前調整PWM   Duty是否輸出的選項
* v0.1.0.11, 220809
  * 加入 rolling duty/voltage datalog
  * 修正 rolling duty/voltage datatable null value問題
* v01010, 220726
  * 修正Rolling mode PWM frequency輸入問題
* v0109, 220725
  * show warning if file is locked when loading startup test log
  * copy fancurve file to startup test if enable lookup table
* v0108, 220722
  * rpm plot 圖例改成靠上水平排列
* v0107, 220721
  * 使用 power Supply 電流給fancurve/startup datalog表格
  * 修正 final rpm reading 有時候會0問題
  * 使用 CTRL+ALT+Z 截圖到 Clipboard
* v0106, 220720
  * 修正running rpm rising/falling error 顯示問題
  * startup增加error description
  * 修正Normal Trigger 有時候會不見問題

---

## **TODO**

* 電流紀錄 Option:Buildin ADC or Power Supply
* Current sensor offset calibration
* 雙風扇量測
* 修改APP HID Driver

---

:::info

**Find this document incomplete?** Leave a comment!

:::

---
Feel free to ping us for questions:

[![GMT Logo](https://i.imgur.com/ncSSco2.png)](http://www.gmt.com.tw/)

:mailbox: bill.wang@gmt.com.tw

###### tags: `GMT TestKit`
