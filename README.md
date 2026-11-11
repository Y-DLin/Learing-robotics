# Arduino practice

#### All this practice are according to [New tutorials - Paul McWhorter](https://www.youtube.com/playlist?list=PLGs0VKk2DiYw-L-RibttcvK-WBZm8WLEP)


## 1. Control the light

### (1) control Built-in LED (2026/11/11)
![LED閃爍](./LED閃爍.png)
* **Overview:** Use Arduino's built-in LED (Pin 13) to blink every 1 second.
* **What I learned:**
  1. `digitalWrite(pin, value)`: Turns a digital pin ON (`HIGH`) or OFF (`LOW`).
  2. `delay(ms)`: Pauses the program for a set time in milliseconds (`1000 ms = 1 second`).
* **Note:** Make sure to select the correct board and port before uploading.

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
