# Dự án: Máy Chơi Game Cầm Tay (Bài tập lớn môn Hệ Thống Nhúng)

[cite_start]Đây là dự án bài tập lớn kết thúc học phần **Hệ Thống Nhúng** [cite: 4, 13] [cite_start]của sinh viên Trường Đại học Đại Nam[cite: 2]. [cite_start]Mục tiêu của dự án là thiết kế, triển khai và đánh giá một hệ thống nhúng hoàn chỉnh dưới dạng máy chơi game cầm tay, vận dụng kiến thức từ lý thuyết đến thực hành[cite: 23, 24, 83].

## 👥 Thông tin
* [cite_start]**Trường:** Đại học Đại Nam [cite: 2]
* [cite_start]**Học phần:** Hệ Thống Nhúng [cite: 4]
* **Giáo viên hướng dẫn:** ThS. [cite_start]Nguyễn Văn Nhân [cite: 6]
* [cite_start]**Nhóm 4 - Sinh viên thực hiện:** [cite: 8]
    * [cite_start]Vũ Đức Thắng (1771020620) [cite: 8]
    * [cite_start]Vũ Đức Toàn (1771020673) [cite: 8]
    * [cite_start]Nguyễn Phương Anh (1671020026) [cite: 8]
    * [cite_start]Nguyễn Doãn Bình An (1771020024) [cite: 8]

## 🎮 Tính năng chính
* [cite_start]**Vi điều khiển trung tâm:** Arduino Uno (sử dụng ATmega328P)[cite: 45, 83, 150].
* [cite_start]**Màn hình:** Màn hình ST7789 TFT màu, kích thước 240x240[cite: 50, 113, 181].
* [cite_start]**Điều khiển:** 6 nút bấm vật lý (A, B, C, D, E, F)[cite: 114, 237].
* [cite_start]**Âm thanh:** Còi Buzzer thụ động để phát hiệu ứng âm thanh (bắn, va chạm, ăn mồi)[cite: 51, 96, 190].
* **Giao diện:** Sử dụng mô hình máy trạng thái (State Machine) để quản lý các luồng:
    * [cite_start]Menu chính [cite: 55, 246]
    * Các trò chơi
    * [cite_start]Màn hình Game Over (hiển thị điểm và tên game)[cite: 264, 290].

## 🕹️ Các trò chơi tích hợp
[cite_start]Dự án bao gồm 3 trò chơi 2D cơ bản[cite: 112, 233]:

### 1. Game Shooter (Bắn súng)
* [cite_start]**Mô tả:** Người chơi điều khiển tàu (Cyan) di chuyển 4 hướng[cite: 249, 250]. [cite_start]Kẻ địch (Đỏ) di chuyển ngẫu nhiên[cite: 249, 292].
* [cite_start]**Điều khiển:** [cite: 250]
    * `A/B/C/D`: Di chuyển Lên/Phải/Xuống/Trái.
    * [cite_start]`F`: Bắn đạn (Vàng)[cite: 249, 339].
    * [cite_start]`E`: Thoát về Menu[cite: 338].

### 2. Game Snake (Rắn săn mồi)
* **Mô tả:** Điều khiển rắn ăn mồi để tăng độ dài. [cite_start]Trò chơi kết thúc khi rắn va vào tường hoặc tự cắn thân[cite: 257, 294].
* [cite_start]**Điều khiển:** [cite: 255]
    * `A/B/C/D`: Điều khiển 4 hướng Lên/Phải/Xuống/Trái.
    * [cite_start]`F`: Tăng tốc[cite: 255, 339].
    * [cite_start]`E`: Thoát về Menu[cite: 338].

### 3. Game Pong (Đánh bóng)
* [cite_start]**Mô tả:** Người chơi (thanh Xanh lá) đấu với AI (thanh Đỏ)[cite: 259]. [cite_start]Ai đạt 5 điểm trước sẽ thắng[cite: 262, 297].
* [cite_start]**Điều khiển:** [cite: 260]
    * `A`: Di chuyển thanh lên.
    * `C`: Di chuyển thanh xuống.
    * [cite_start]`E`: Thoát về Menu[cite: 338].

## 🛠️ Sơ đồ phần cứng (Pinout)
[cite_start]Dựa trên mô tả mã nguồn `maychoigam.ino`[cite: 326], đây là sơ đồ kết nối phần cứng:

| Linh kiện | Chân (Pin) Arduino | Chức năng |
| :--- | :--- | :--- |
| Màn hình (CS) | `D10` | [cite_start]SPI Chip Select [cite: 330] |
| Màn hình (DC) | `D9` | [cite_start]SPI Data/Command [cite: 331] |
| Màn hình (RST) | `D12` | [cite_start]SPI Reset [cite: 332] |
| **Nút A** | `D2` | [cite_start]Lên (Shooter, Snake, Pong, Menu) [cite: 334] |
| **Nút B** | `D3` | [cite_start]Phải (Shooter, Snake) [cite: 335] |
| **Nút C** | `D4` | [cite_start]Xuống (Shooter, Snake, Pong, Menu) [cite: 336] |
| **Nút D** | `D5` | [cite_start]Trái (Shooter, Snake) [cite: 337] |
| **Nút E** | `D6` | [cite_start]Chọn (Menu) / **Thoát về Menu** (trong game) [cite: 338] |
| **Nút F** | `D7` | [cite_start]Bắn (Shooter) / Tăng tốc (Snake) [cite: 339] |
| **Còi Buzzer** | `A2` | [cite_start]Phát âm thanh (tone) [cite: 333] |

## 📁 Cấu trúc thư mục
* [cite_start]`diygamecontroller.ino`: Mã nguồn chính (sketch) cho Arduino (tương ứng tệp `maychoigam.ino` trong báo cáo)[cite: 60, 326].
* [cite_start]`BaoCaoNhom4.HTN.docx`: Tệp báo cáo chi tiết của dự án, phân tích thiết kế và quy trình thực hiện[cite: 3].
* `Gioi thieu ve san pham.mp4`: Video demo, giới thiệu sản phẩm.
* `chi tiet noi day.jpg`: Hình ảnh sơ đồ đấu nối phần cứng.

## 🚀 Hướng phát triển (Trích từ báo cáo)
* [cite_start]**Nâng cấp phần cứng:** Chuyển sang vi điều khiển 32-bit (như **ESP32**) để khắc phục hiện tượng nhấp nháy màn hình bằng kỹ thuật "Double Buffering"[cite: 389, 390].
* [cite_start]**Lưu trữ:** Tích hợp **thẻ nhớ MicroSD** để lưu điểm cao (High Score) và cho phép tải các game mới từ thẻ[cite: 391].
* [cite_start]**Âm thanh:** Tích hợp module DAC I2S để phát âm thanh 8-bit (chiptune) thay vì còi buzzer đơn âm[cite: 392].
* [cite_start]**Hoàn thiện:** Thiết kế mạch in (PCB) và in 3D vỏ máy để biến sản phẩm thành một thiết bị hoàn chỉnh[cite: 393].
