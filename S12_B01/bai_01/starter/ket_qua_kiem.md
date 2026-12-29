# Phiếu kết quả đo trang cũ

Họ tên: Nguyễn Hồng Quân
Lớp: CNTT2
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Google Chrome (chưa xác nhận phiên bản)

| Việc đo (chế độ thiết bị, 390 px) | Kết quả bạn thấy |
|---|---|
| Trang cũ, chưa có thẻ viewport: thẻ Console gõ `innerWidth` (bề rộng trang dựng) | 980 px |
| Sau khi thêm thẻ viewport, trước khi xóa Bố cục cũ: trang rộng bao nhiêu (gõ `document.documentElement.scrollWidth`); khối nào thò ra mép phải | 512 px. Khung lọc và các thẻ sản phẩm có kích thước cố định gây tràn ngang (đối chiếu CSS cũ). |
| Cùng lúc đó: chiều cao một liên kết menu và nút "Thêm vào giỏ" (rê chuột trong thẻ Elements) | Liên kết menu: 42.09375 px. Nút Thêm vào giỏ: 24.5 px. |
| Sau khi làm xong bài: `innerWidth` và `document.documentElement.scrollWidth` ở 390 px | innerWidth: 390 px; scrollWidth: 390 px. Trang không còn tràn ngang. |