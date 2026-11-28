# CrossDesk — Bản hỗ trợ Tiếng Việt

Đây là bản làm lại (remake) của [CrossDesk](https://github.com/kunkundi/crossdesk) — phần mềm điều khiển máy tính từ xa đa nền tảng — với **giao diện Tiếng Việt** bên cạnh Tiếng Anh và các ngôn ngữ sẵn có.

Tài liệu đầy đủ (build, tải về, máy chủ tự triển khai…) xem tại [README.md](README.md) (tiếng Anh).

## Chuyển đổi ngôn ngữ

### Máy tính (Windows / macOS / Linux)

1. Mở CrossDesk → **Cài đặt** (Settings).
2. Ở mục **Ngôn ngữ** (Language), chọn **Tiếng Việt** hoặc **English**.
3. Bấm **Lưu**. Giao diện đổi ngôn ngữ ngay.

Mặc định ứng dụng **theo ngôn ngữ hệ thống**: nếu Windows/macOS/Linux đang dùng tiếng Việt (`vi`, `vi-VN`) thì CrossDesk tự hiển thị Tiếng Việt.

Trong `config.ini`, khóa `language` ở mục `[Settings]` nhận các giá trị:

| Giá trị | Ngôn ngữ |
| --- | --- |
| `1` | English |
| `13` | Tiếng Việt |
| `10` | Theo hệ thống |

### Chế độ không giao diện (Linux headless console)

```text
settings language vi      # Tiếng Việt
settings language en-US   # English
settings language system  # Theo hệ thống
```

### Di động (Android / iOS / HarmonyOS)

Ứng dụng dùng ngôn ngữ của hệ thống. Trên Android 13+ và iOS có thể chọn riêng ngôn ngữ cho ứng dụng trong phần Cài đặt của hệ điều hành → Ứng dụng → CrossDesk → Ngôn ngữ.

## Cách bản dịch được tổ chức

- Toàn bộ chuỗi giao diện nằm trong [localization/catalog.json](localization/catalog.json); mỗi chuỗi có thêm khóa `"vi"`.
- Chạy trình sinh tài nguyên sau khi sửa bản dịch:

  ```sh
  python3 localization/generate.py          # sinh lại tài nguyên cho desktop, Android, iOS, HarmonyOS
  python3 localization/generate.py --check  # kiểm tra đủ bản dịch và placeholder
  ```

- Placeholder như `{0}`, `%s`, `%1$@` phải giữ nguyên số lượng và loại.

Bản dịch tiếng Việt ban đầu có hỗ trợ của máy; nếu thấy câu chữ chưa tự nhiên, chỉ cần sửa giá trị `"vi"` trong `catalog.json` rồi chạy lại trình sinh.
