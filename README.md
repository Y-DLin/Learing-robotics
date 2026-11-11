# Arduino practice

## 1. Control the light

### (1) control Built-in LED

#### 筆記說明
這裡可以寫下你的學習心得、腳位說明或遇到的問題。例如：透過控制內建腳位 `LED_BUILTIN`（通常是 D13），讓板子上的 LED 燈每隔一秒閃爍一次。

#### 程式碼
```cpp
void setup() {
  // 初始化內建 LED 腳位為輸出模式
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  // 開燈
  delay(1000);                      // 等待 1 秒
  digitalWrite(LED_BUILTIN, LOW);   // 關燈
  delay(1000);                      // 等待 1 秒
}
```

#### 實作照片
![Built-in LED 照片](./images/led_photo.jpg)

#### 實作影片（方法一：轉成 GIF 動圖，最推薦）
![Built-in LED 演示](./images/led_demo.gif)

#### 實作影片（方法二：直接上傳 MP4 影片）
https://github.com
