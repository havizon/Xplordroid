<p align="center">
  <img src="./assets/xplodroid-banner.svg" alt="XploDroid Banner" width="100%" />
</p>

# XploDroid

**Trình Quản Lý Tệp Android Hiệu Năng Cao · Nhân C11 16 KB · Material 3**

[![Google Play](https://img.shields.io/badge/Google%20Play-XploDroid-01875F?logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.havizon.xplodroid)
[![Version](https://img.shields.io/badge/Release-v1.1.6-0EA5E9)](#tải-xuống--cài-đặt)
[![Platform](https://img.shields.io/badge/Android-8.0%2B%20(API%2026--36)-3DDC84)](#yêu-cầu-hệ-thống)
[![Page Alignment](https://img.shields.io/badge/ELF%20Alignment-16%20KB%20Ready-00BFA5)](#yêu-cầu-hệ-thống)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-D32F2F)](./LICENSE)
[![Developer](https://img.shields.io/badge/Developer-HAVIZON%20(DK47)-1976D2)](https://havizon.com)

> **Ngôn ngữ:** [English](./README.md) | **Tiếng Việt**

---

## Tổng Quan

**XploDroid** (`com.havizon.xplodroid`, phiên bản hiện tại **`v1.1.6`**) là trình quản lý tệp Android thuần bản địa, gọn nhẹ, phát triển bằng Kotlin, Jetpack Compose Material 3 và nhân xử lý C11 căn lề 16 KB. Tối ưu cho độ phản hồi nhanh, tiết kiệm RAM và sao chép chống mất dữ liệu, **XploDroid** hoạt động ổn định trên các thiết bị Android hiện đại, không quảng cáo và không chứa thành phần dư thừa.

> **Thông Báo Phân Phối Chính Thức & Mã Nguồn Đóng:**
> Nhằm bảo vệ tính toàn vẹn ứng dụng và an toàn cho người dùng, **XploDroid** được phát hành chính thức qua **[Google Play Store](https://play.google.com/store/apps/details?id=com.havizon.xplodroid)** và hệ sinh thái **[havizon.com](https://havizon.com/products)**. Dự án **không đăng tải tệp APK thô** trực tiếp trên GitHub. Kho lưu trữ công khai này đóng vai trò trang giới thiệu sản phẩm, ghi chú phát hành, tài liệu và tiếp nhận phản hồi lỗi. Mã nguồn thuộc bản quyền độc quyền (**[All Rights Reserved](./LICENSE)**).

---

## Giao Diện & Tính Năng (`v1.1.6`)

<p align="center">
  <img src="./assets/xplodroid-showcase.svg" alt="Tổng quan tính năng XploDroid v1.1.6" width="100%" />
</p>

---

## Tính Năng Chính (`v1.1.6`)

### Trình Duyệt Tệp & Truyền Tải Chống Gián Đoạn
- **Bộ Nhớ Trong & Lưu Trữ Ngoài:** Duyệt bộ nhớ thiết bị (`/storage/emulated/0`), thẻ nhớ microSD và USB OTG mượt mà qua Storage Access Framework (SAF).
- **Thao Tác Tệp Nhanh Gọn:** Nhấn giữ chọn nhiều tệp, Sao chép, Cắt, Dán trực tiếp sang thư mục đích, Đổi tên, Tạo mới tệp/thư mục, Sắp xếp, Tìm kiếm nhanh, Dấu trang, Tệp gần đây và bộ lọc Thư viện (`Ảnh`, `Video`, `Âm thanh`, `Tài liệu`, `Nén`, `APK`).
- **Bảo Vệ Dữ Liệu & Thùng Rác:** Hỗ trợ phục hồi tiến trình sao chép/di chuyển bị ngắt quãng (`.xpart`), Thùng rác khôi phục hoặc hủy hoàn toàn, bộ nhớ đệm thư mục tức thì và ảnh thu nhỏ L1/L2.

### Nhân C11 16 KB & Bảo Mật Hệ Thống
- **Nhân Xử Lý C11 Tốc Độ Cao:** Thư viện bản địa `libxplocore.so` căn lề `16 KB` hỗ trợ tính mã băm `XXH64` và `BLAKE3` cùng `SHA-256`, `MD5`, `CRC32`.
- **Kiểm Tra Giả Mạo & Cách Ly:** Nhận diện tệp giả mạo phần mở rộng theo magic-byte, phân tích tệp trong tiến trình cách ly (`isolatedProcess`), bảo vệ chống **Zip-Slip** và bảo vệ mã nguồn bằng R8 `fullMode`.
- **Quyền Riêng Tư Chủ Động:** Tắt sao lưu tự động (`android:allowBackup="false"`) và hỗ trợ **Xóa Sạch Dữ Liệu** (Nuclear Wipe) một chạm.

### Tệp Nén, Trình Xem Tích Hợp & Chia Sẻ LAN
- **Duyệt & Giải Nén Nhiều Định Dạng:** Mở xem bên trong và giải nén `.zip`, `.7z`, `.tar`, `.tar.gz` (`.tgz`), `.tar.xz`, `.tar.bz2` an toàn.
- **Trình Xem & Công Cụ Tích Hợp:** Xem ảnh phóng to 2 ngón, trình phát Video, trình phát Âm thanh có thanh tua, trình đọc Văn bản/Code/CSV/Markdown tiết kiệm RAM `O(1)`, trình xem PDF gốc Android và Quản lý ứng dụng.
- **LocalSend v2 (Wi-Fi P2P):** Dò tìm và gửi/nhận tệp trực tiếp giữa các thiết bị trong cùng mạng Wi-Fi với kết nối mã hóa TLS, đối chiếu vân tay SHA-256 TOFU và xác nhận thủ công.
- **Song Ngữ & Giao Diện Material 3:** Hỗ trợ đầy đủ **Tiếng Việt** & **English**, tùy chọn giao diện Sáng / Tối / AMOLED Đen / Màu động theo hệ thống.

---

## Tải Xuống & Cài Đặt

<p align="left">
  <a href="https://play.google.com/store/apps/details?id=com.havizon.xplodroid">
    <strong>Tải XploDroid v1.1.6 trên Google Play Store →</strong>
  </a>
</p>

| Kênh Phân Phối | Phiên Bản | Mã Gói (Package ID) | Ghi Chú |
| :--- | :--- | :--- | :--- |
| **[Google Play Store](https://play.google.com/store/apps/details?id=com.havizon.xplodroid)** | `v1.1.6` | `com.havizon.xplodroid` | Kênh chính thức được Google Play Protect kiểm duyệt, tự động cập nhật và không chứa quyền cài APK ngoài. |
| **[Hệ Sinh Thái HAVIZON](https://havizon.com/products)** | `v1.1.6` | `com.havizon.xplodroid` | Trang thông tin sản phẩm chính thức và thông báo phát hành từ nhà phát triển. |

> **Cảnh Báo Bảo Mật:** Chỉ tải **XploDroid** trực tiếp từ **Google Play** hoặc **[havizon.com](https://havizon.com/products)**. Không cài đặt các tệp APK chỉnh sửa từ nguồn không xác định.

---

## Yêu Cầu Hệ Thống

| Thông Số | Chi Tiết |
| :--- | :--- |
| **Phiên Bản Android** | Android `8.0` (`API 26`) đến Android `16` (`compileSdk 36`, `targetSdk 35`) |
| **Kiến Trúc CPU (ABI)** | `arm64-v8a`, `armeabi-v7a`, `x86_64` |
| **Căn Lề Trang Nhớ** | Chuẩn `16 KB` ELF page-size (`zipalign -c -P 16`: PASS) |
| **Mã Gói (Package ID)** | `com.havizon.xplodroid` |

---

## Tài Liệu & Hỗ Trợ

- **[English README](./README.md)** — Product documentation in English
- **[Ghi Chú Phát Hành](https://github.com/havizon/Xplordroid/releases)** — Thông báo các bản phát hành chính thức
- **[Báo Lỗi & Góp Ý](https://github.com/havizon/Xplordroid/issues)** — Gửi báo cáo lỗi hoặc đề xuất cải tiến
- **[Giấy Phép Bản Quyền](./LICENSE)** — Điều khoản bản quyền độc quyền (All Rights Reserved)
- **Website Chính Thức:** [`https://havizon.com`](https://havizon.com) · [`https://havizon.com/products`](https://havizon.com/products)

---

## Bản Quyền & Giấy Phép

Bản quyền © 2026 **HAVIZON (DEV: DK47)**. **All Rights Reserved.**

Mọi hành vi sao chép, chỉnh sửa, dịch ngược mã nguồn hoặc phân phối lại mã nguồn, tài nguyên và tệp biên dịch của XploDroid khi chưa có sự đồng ý bằng văn bản đều bị nghiêm cấm. Xem chi tiết tại **[LICENSE](./LICENSE)**.
