# GMT Motor Test Kit 使用手冊

## **Features**

* **__Cycle by Cycle realtime** PRM motoring/recording
* Integrated Power Supply Control
* Current Meaurement by **build-in ADC**
* **Histogram** for startup test result
* **Error Capturing** on Startup test
* **Realtime** plot of RPM and current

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

## **Startup(啟動) Test**

### 測試參數定義

#### `Pole Pairs`

>![image](https://user-images.githubusercontent.com/76684362/231037682-8d033187-9508-46c2-aeed-d618410c669b.png)
>
>提供FG頻率換算RPM
>
> :bulb:RPM計算公式如下
>
> $$
> RPM = \frac{FG\ Frequency(Hz)\ *\ 60}{Pole\ Pairs}
> $$

>![image](https://user-images.githubusercontent.com/76684362/231037754-f81cebbe-9f68-4e06-87a9-1ffd3fccfba4.png)