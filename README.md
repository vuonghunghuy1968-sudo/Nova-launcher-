# Nova TV Launcher

Trình khởi chạy (Launcher) giao diện **AT4K × Liquid Glass** dành cho **Android TV, TV Box và máy tính bảng**. Gọn nhẹ, không quảng cáo, tối ưu điều khiển bằng remote D-pad.

[https://img.shields.io/badge/phiên_bản-2.1_Xuân_Quang-f97316?style=flat-square]
[https://img.shields.io/badge/Android-5.0%2B_(API_21--34]-16a34a?style=flat-square)
[https://img.shields.io/badge/package-vn.nova.tv-3b82f6?style=flat-square]

## Tải xuống
- **Bản mới nhất (APK):** [Tải Nova-TV.apk tại Releases](https://github.com/vuonghunghuy1968-sudo/Nova-launcher-/releases/latest)
- **Bản build tự động:** [Xem GitHub Actions](https://github.com/vuonghunghuy1968-sudo/Nova-launcher-/actions)

## Tính năng nổi bật
- **Màn hình chính AT4K × Liquid Glass:** 3 thẻ kính mờ trực quan (Ngày & Thời tiết tối giản, Lịch tháng mini khoanh tròn hôm nay, Đồng hồ viền 56 vạch) cùng thanh Dock kính mờ gọn 1 hàng.
- **Logo Nova TV chuyển động:** Hiệu ứng nổi nhẹ, hào quang ấm và vệt sáng kính chéo (tự động tắt khi bật Chế độ máy yếu).
- **Truyền hình IPTV & Lịch chiếu (EPG):** Tích hợp sẵn 23 nguồn kênh công khai, tự động chuyển nguồn dự phòng thông minh, lọc lỗi danh sách M3U, hỗ trợ đổi kênh `CH+ / CH-` và xem trước lịch chiếu.
- **Cài đặt 2 cột & Thông tin thiết bị:**
  - 10 lối tắt mở thẳng **Cài đặt máy** gốc (Wi-Fi, Bluetooth, Màn hình, Âm thanh, Ứng dụng, Bộ nhớ, Ngày & Giờ, Ngôn ngữ, Thông tin OS).
  - Xem trực tiếp thông số thiết bị (Model, phiên bản Android/API, RAM, dung lượng bộ nhớ trống, CPU, trạng thái mạng).
- **Cá nhân hoá sâu:** 6 phong cách giao diện (`Kính Sáng`, `Lụa Kem`, `Đêm Cổ Điển`, `OLED`, `Đỏ Xuân`, `Cực Quang`), tự đổi Sáng/Tối theo giờ, 5 nguồn ảnh nền HD (Tết, Phong cảnh VN, Bing, Google Backdrop).
- **Trải nghiệm mượt mà:** Âm thanh điều hướng và gõ phím cơ ASMR, chế độ máy yếu (Lite), hẹn giờ ngủ, sao lưu/khôi phục cài đặt JSON.
- **Ghi đè nút Home kiểu Projectivy:** Hỗ trợ dịch vụ Trợ năng giúp giữ Nova TV làm màn hình chính mà không cần root.

## Hướng dẫn cài đặt
1. Tải file **`Nova-TV.apk`** từ mục [Releases](https://github.com/vuonghunghuy1968-sudo/Nova-launcher-/releases/latest).
2. Chép sang Android TV / TV Box / máy tính bảng và cài đặt (cho phép cài từ nguồn không xác định nếu máy hỏi).
3. Mở **Nova TV**, hoàn thành màn hình Setup 3 bước (Ngôn ngữ, Giao diện & Nền, Khu vực & IPTV).

> Nếu nâng cấp từ bản cũ gặp thông báo *“Xung đột chữ ký”*, hãy vào **Cài đặt → Thiết bị & Hệ thống → Sao lưu cài đặt (JSON)**, gỡ bản cũ rồi cài bản mới.

## Tự build APK bằng GitHub Actions
Mã nguồn sử dụng workflow `.github/workflows/build.yml` (Java 17 · Gradle 8.7 · Android SDK 34). Mỗi khi đẩy bản cập nhật lên nhánh `main`, GitHub Actions sẽ tự động biên dịch và xuất artifact **`Nova-TV-APK`**.

## Thông tin kỹ thuật
| Mục | Giá trị |
| --- | --- |
| Package ID | `vn.nova.tv` |
| Phiên bản | `2.1` (`versionCode: 2`) |
| Android tối thiểu | Android 5.0 (`minSdk 21`) |
| Android mục tiêu | Android 14 (`targetSdk 34`) |
