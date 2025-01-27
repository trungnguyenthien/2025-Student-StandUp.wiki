![image](https://github.com/user-attachments/assets/18c59b02-4a6b-4afe-9e77-09a7950eb51b)

Để phát âm thanh từ thẻ nhớ với khả năng tích hợp dễ dàng vào NodeMCU hoặc Arduino, bạn có thể sử dụng **module DFPlayer Mini**. Đây là một module nhỏ gọn, dễ sử dụng và hỗ trợ phát nhiều định dạng âm thanh từ thẻ nhớ micro SD.

## Thông số kỹ thuật của DFPlayer Mini

- **Khoảng cách phát âm thanh**: Hỗ trợ phát âm thanh từ thẻ micro SD với dung lượng tối đa lên đến 32GB.
- **Định dạng âm thanh**: Hỗ trợ các định dạng như MP3 và WAV, cho phép bạn phát nhiều loại âm thanh khác nhau.
- **Kết nối đơn giản**: Có thể kết nối trực tiếp với loa và điều khiển thông qua giao tiếp UART với Arduino hoặc NodeMCU.
- **Nguồn cấp**: Hoạt động với nguồn điện từ 3.2V đến 5V.

## Cách kết nối DFPlayer Mini với Arduino hoặc NodeMCU

### Kết nối chân

- **VCC**: Kết nối với nguồn 5V.
- **GND**: Kết nối với đất (GND).
- **TX**: Chân truyền dữ liệu, kết nối tới chân RX của Arduino/NodeMCU.
- **RX**: Chân nhận dữ liệu, kết nối tới chân TX của Arduino/NodeMCU.
- **SPK1 và SPK2**: Kết nối với loa.

### Mã mẫu

Dưới đây là đoạn mã mẫu để sử dụng DFPlayer Mini với Arduino:

```cpp
#include "SoftwareSerial.h"
#include "DFRobotDFPlayerMini.h"

SoftwareSerial mySerial(10, 11); // RX, TX
DFRobotDFPlayerMini myDFPlayer;

void setup() {
    mySerial.begin(9600);
    Serial.begin(9600);
    
    if (!myDFPlayer.begin(mySerial)) {
        Serial.println("Không thể khởi động DFPlayer Mini.");
        while (true);
    }
    Serial.println("DFPlayer Mini đã khởi động.");
    myDFPlayer.volume(10); // Đặt âm lượng (0-30)
}

void loop() {
    myDFPlayer.play(1); // Phát file âm thanh số 1
    delay(5000); // Đợi 5 giây để phát xong
}
```

### Giải thích mã

- **SoftwareSerial**: Thư viện cho phép tạo cổng serial ảo để giao tiếp với DFPlayer Mini.
- **myDFPlayer.play(1)**: Lệnh phát file âm thanh đầu tiên trên thẻ nhớ. Bạn có thể thay đổi số trong ngoặc để phát các file khác nhau (file được đánh số từ 1).

## Cách chuẩn bị thẻ nhớ

1. **Định dạng thẻ nhớ**: Đảm bảo thẻ nhớ được định dạng FAT32.
2. **Tên file âm thanh**: Lưu các file âm thanh dưới dạng MP3 hoặc WAV và đặt tên theo thứ tự như `0001.mp3`, `0002.mp3`, v.v.

Module DFPlayer Mini là lựa chọn lý tưởng cho các dự án cần phát âm thanh từ thẻ nhớ và có thể dễ dàng tích hợp vào các mạch điều khiển như NodeMCU hoặc Arduino.

Citations:
* [1] http://arduino.vn/bai-viet/923-module-am-thanh-wtv020-module-am-thanh-ket-hop-voi-nho-micro-sd-mot-giai-phap-thong
* [2] https://www.youtube.com/watch?v=8OqK9yA3aGQ
* [3] https://giaiphapchung.vn/module-doc-the-nho-mp3-phat-nhac-cho-arduino
* [4] http://arduino.vn/bai-viet/541-sdcard-breakout-board-cach-dung-mach-doc-ghi-trong-du-su-dung-am-thanh
* [5] https://shopee.vn/Module-Micro-SD-Card-(M%E1%BA%A1ch-%C4%91%E1%BB%8Dc-th%E1%BA%BB-nh%E1%BB%9B-ph%C3%A1t-nh%E1%BA%A1c-MP3-cho-Arduino)-i.104103144.4373612712
* [6] https://imaker.vn/mp3-tf-16p-mach-phat-nhac-mp3-mini-tu-the-nho
* [7] https://chipn24.com/d21-module-audio-mini-wtv020-mp3-ket-hop-arduino-id418.html
* [8] https://hshop.vn/mach-phat-omthanh-mp3-ket-hop-amply-dfplayer-mini