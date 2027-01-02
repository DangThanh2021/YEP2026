# YEP 2026 · Govita Solution

Thiệp mời online Year End Party 2026, chào Xuân Đinh Mùi 2027.

- Trang: https://dangthanh2021.github.io/YEP2026/
- Thiệp ghi tên khách: thêm `?to=Tên khách` vào cuối link, ví dụ `https://dangthanh2021.github.io/YEP2026/?to=Nguyễn%20Văn%20A`
- Ngày giờ, địa điểm trên trang: sửa khối `CONFIG` và phần `.when` trong `index.html`; trên thiệp in sửa `card.html`.

| File | Dùng cho |
|---|---|
| `index.html` | Trang thiệp: mở phong bì, Ngựa 2026 trao năm cho Dê 2027, nền ADN, điện tim, pháo hoa, quét thiệp in |
| `assets/ngua.webp`, `assets/de.webp`, `assets/de-head.webp` | Ảnh Ngựa, Dê và đầu Dê trên dấu sáp |
| `card.html`, `assets/qr.png` | Nguồn của thiệp in: mở ở 1748 × 1240 px rồi chụp thành `card.png`. Giữ nguyên chỗ con dê và mã QR |
| `card.png` | File in thiệp khổ A6 ngang, 1748 × 1240 px, 300 dpi |
| `card-web.jpg` | Ảnh thiệp trên trang và khi chia sẻ link |
| `card-mind.txt` | Dữ liệu nhận diện thiệp in (MindAR, base64). Đổi `card.png` thì phải tạo lại file này |
