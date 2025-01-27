![image](https://github.com/user-attachments/assets/0d13195d-0443-433b-a49f-ec5ec6154ec2)

Để đo khoảng cách cụ thể của vật thể trong khoảng từ 2 đến 3 mét, bạn có thể sử dụng **cảm biến siêu âm HC-SR04**. Đây là một trong những cảm biến phổ biến nhất cho các ứng dụng đo khoảng cách nhờ vào độ chính xác và khả năng hoạt động tốt.

## Thông số kỹ thuật của cảm biến HC-SR04

- **Khoảng cách đo**: Cảm biến HC-SR04 có thể đo khoảng cách từ 2 cm đến 400 cm (4 mét), với độ chính xác khoảng 0,3 cm[1][2].
- **Nguyên lý hoạt động**: Cảm biến sử dụng sóng siêu âm. Khi bạn phát một xung từ chân Trig, cảm biến sẽ gửi sóng siêu âm và chờ nhận sóng phản xạ từ vật thể. Thời gian giữa việc phát sóng và nhận sóng sẽ được sử dụng để tính toán khoảng cách[3][4].

## Cách kết nối và lập trình

### Kết nối chân

Cảm biến HC-SR04 có 4 chân:
- **Vcc**: Kết nối với nguồn 5V.
- **Trig**: Chân đầu ra để phát sóng siêu âm.
- **Echo**: Chân đầu vào để nhận sóng phản xạ.
- **GND**: Kết nối với đất.

### Mã mẫu

Dưới đây là đoạn mã mẫu để sử dụng cảm biến HC-SR04 với Arduino:

![image](https://github.com/user-attachments/assets/70ae2a4f-b9ba-4d5f-a30e-6f236996e6d2)

```cpp
#define TRIG_PIN 9
#define ECHO_PIN 10

void setup() {
    Serial.begin(9600);
    pinMode(TRIG_PIN, OUTPUT);
    pinMode(ECHO_PIN, INPUT);
}

void loop() {
    long duration, distance;
    
    digitalWrite(TRIG_PIN, LOW);
    delayMicroseconds(2);
    digitalWrite(TRIG_PIN, HIGH);
    delayMicroseconds(10);
    digitalWrite(TRIG_PIN, LOW);
    
    duration = pulseIn(ECHO_PIN, HIGH);
    
    // Tính khoảng cách (cm)
    distance = duration * 0.034 / 2; // Tốc độ âm thanh ~ 340 m/s
    
    if (distance >= 2 && distance <= 300) { // Kiểm tra trong phạm vi
        Serial.print("Khoảng cách đến vật thể: ");
        Serial.print(distance);
        Serial.println(" cm");
    } else {
        Serial.println("Vượt quá phạm vi đo.");
    }
    
    delay(1000); // Đợi 1 giây trước khi đo lại
}
```

### Giải thích mã

- **pulseIn()**: Hàm này đo thời gian mà chân Echo ở trạng thái HIGH.
- **Tính toán khoảng cách**: Khoảng cách được tính bằng công thức $$ \text{distance} = \frac{\text{duration} \times 0.034}{2} $$, trong đó $$0.034$$ là tốc độ âm thanh trong không khí tính bằng cm/μs[1][4].

Cảm biến HC-SR04 là lựa chọn lý tưởng cho các dự án cần đo khoảng cách cụ thể và có thể dễ dàng tích hợp với NodeMCU hoặc Arduino.

Citations:
* [1] http://arduino.vn/bai-viet/233-su-dung-cam-bien-khoang-cach-hc-sr04
* [2] https://www.iotzone.vn/esp32/su-dung-cam-bien-khoang-cach-hc-sr04/
* [3] https://linhkiendientuhoanglong.com/do-khoang-cach-bang-cam-bien-sieu-am-arduino
* [4] https://arduinokit.vn/do-khoang-cach-bang-cam-bien-sieu-am-hc-srf04/
* [5] https://arduinokit.vn/do-khoang-cach-bang-cam-bien-hc-srf04-su-dung-esp8266-va-blynk/
* [6] https://www.youtube.com/watch?v=awvgsolqUpk
* [7] https://thanhelectronics.com/index.php/2024/03/21/arduino-do-khoang-cach-voi-hc-sr04-hien-thi-lcd-16x2/
* [8] https://shop.lotoda.vn/huong-dan-lam-du-an-doc-va-hien-thi-nhiet-do-do-am-tren-lotoda-mobile-app-1624593467