# Ảnh sang pixel art (lab)

Biến mọi bức ảnh thành **khối Mini World** và viết sẵn script Lua để dựng nó trong bản đồ của bạn.

## Cách dùng

1. Thả ảnh vào công cụ, bấm để chọn tệp, hoặc dán bằng `Ctrl+V`.
2. Chọn **kích thước** theo số khối (mặc định giữ tỉ lệ).
3. Chọn **Tường** hoặc **Sàn** và hướng của nó.
4. Bấm **Lưu vào dự án** hoặc **Tải .lua**, rồi chạy script trong bản đồ.

## Tuỳ chọn

| Tuỳ chọn | Tác dụng |
|---|---|
| Dithering | Chuyển màu mượt hơn với ít màu |
| Màu nền | Tô các điểm ảnh trong suốt |
| Cỡ mỗi đợt | Số khối đặt mỗi bước |
| Nghỉ mỗi đợt | Chờ giữa các bước (20 tick = 1 giây) |

> Ảnh lớn sẽ đặt rất nhiều khối. Hãy bắt đầu nhỏ (32 × 32) rồi tăng dần.

- [x] Chạy không cần mạng, ảnh không rời máy bạn
- [x] Tiếng Anh và tiếng Việt
- [x] Mở riêng bằng trình duyệt nào cũng được (lưu vào dự án thì cần Studio)
