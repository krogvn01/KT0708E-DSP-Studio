# KT0708E DSP Studio

App web chỉnh **EQ 16 band**, Echo, Reverb, Volume/DRC và nạp cấu hình vào chip **KT0708E**.

- Đọc / ghi chip **không cần mật khẩu** (Force Read)
- Chạy trực tiếp trên trình duyệt (Chrome / Edge)
- Có thể cài như **APK** trên Android (PWA)

---

## Dùng ngay trên web

1. Mở link GitHub Pages (sau khi bật Pages):  
   `https://<username>.github.io/KT0708E-DSP-Studio/`
2. Dùng **Chrome** hoặc **Edge** (Android / Windows / Mac).
3. Cắm OTG + dây USB data vào bo KT0708E.
4. Bấm **Kết nối Serial / OTG** → chọn cổng.
5. Bấm **Đọc thẳng chip** → chỉnh EQ → **Ghi vào chip**.

> **Safari** (iPhone / iPad / Mac): chỉ xem giao diện được. Để kết nối chip phải dùng Chrome hoặc Edge.

---

## Bật GitHub Pages

1. Vào repo → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: `main` / folder `/ (root)`
4. Save → đợi 1–2 phút

---

## Tạo file APK cài được

### Cách nhanh nhất — PWABuilder

1. Vào [https://www.pwabuilder.com](https://www.pwabuilder.com)
2. Dán link GitHub Pages của bạn (ví dụ `https://username.github.io/KT0708E-DSP-Studio/`)
3. Bấm **Start** → chờ phân tích
4. Chọn **Android** → **Generate Package**
5. Tải file `.apk` về và cài trên điện thoại

Không cần Android Studio.

### Cách khác — Thêm vào màn hình chính

Trên Android Chrome: mở link → menu → **Thêm vào màn hình chính** / **Install app**.  
App sẽ chạy như ứng dụng độc lập (PWA).

---

## Tính năng

| Tính năng | Mô tả |
|-----------|--------|
| EQ 16 Band | EQ_PTMIC — đúng số band tối đa chip nhớ được |
| Force Read | Đọc chip không gửi mật khẩu |
| Echo / Reverb | Chỉnh level, delay, feedback, time |
| Volume / DRC | Pre/Post vol + limiter |
| Xuất / Nhập | File JSON cấu hình |
| Log realtime | Xem lệnh TX / RX |

---

## File trong repo

```
index.html              ← App chính
manifest.webmanifest    ← PWA / APK
icon-192.png
icon-512.png
kt_protocol.xlsx        ← Protocol UART gốc (tham khảo)
README.md
```

---

## Lưu ý

- Baud mặc định: **115200**
- Sau khi ghi vào chip nên **tắt nguồn bo rồi bật lại** để kiểm tra lưu bền
- Nếu chip trả lỗi `0xE8` thì mới cần dùng nút “Thử gửi Password”
- Protocol lấy từ phần mềm `F86 CONTROL.exe`

---

MIT License — dùng tự do cho mục đích cá nhân / kỹ thuật.
