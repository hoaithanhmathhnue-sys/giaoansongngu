# Cập nhật online cho app Giáo án song ngữ (giaoansongngu.exe)

Mỗi lần mở, app đọc file `manifest.json` trong kho này:
https://github.com/hoaithanhmathhnue-sys/giaoansongngu
Người dùng cũng có thể bấm nút **Kiểm tra cập nhật** ở góc trên bên phải.
Khi có bản mới, app hiện khung vàng kèm nút **Cập nhật ngay**. Bấm nút này, app sẽ:
1. tải exe mới,
2. kiểm tra mã SHA-256,
3. thay file cũ,
4. tự mở lại.

Cấu hình và API key của người dùng vẫn giữ nguyên.

## A. Đổi thông báo, quảng cáo, màu (không cần build lại)
Mở `manifest.json` trên GitHub, bấm hình bút chì, sửa xong bấm **Commit changes**. Khoảng 5 phút sau, người dùng sẽ thấy thay đổi ở lần mở app hoặc lần bấm Kiểm tra cập nhật tiếp theo.

- **notice**: dòng thông báo ở đầu app. Để `"text": ""` thì không hiện gì.
  - `level` nhận một trong ba giá trị: `info` (xanh), `warn` (vàng), `ok` (xanh lá).
  - `link` và `link_text` là nút xem thêm, có thể bỏ trống.
- **promos**: danh sách ô quảng cáo, xếp 2 cột. Mỗi ô gồm:
  - `title`: chữ đậm.
  - `text`: chữ thường, có thể để trống.
  - `url`: link, bắt buộc bắt đầu bằng `https://`.
  - `badge`: chữ trong vòng tròn, tối đa 6 ký tự. Ghi `"logo"` để dùng logo GIAOVIENAI.
  - `c1` và `c2`: hai màu chuyển của vòng tròn.
  - Muốn ẩn đường link dưới ô thì thêm `"show_url": false`.
  - Ghi `"promos": []` sẽ trở về 4 quảng cáo có sẵn trong app.
- **theme**: đổi màu chủ đạo, ví dụ `{"brand": "#0d9488", "brand-d": "#0f766e", "brand-dd": "#115e59", "brand-l": "#14b8a6"}`.
- **css**: CSS thêm cho người rành kỹ thuật. App không cho nạp ảnh hay file từ ngoài.

Lưu ý: file phải đúng cú pháp JSON (dấu phẩy, ngoặc kép). Nếu sai, app giữ bản đã đọc lần trước và không bị hỏng.

## B. Phát hành bản exe mới
Cách nhanh nhất: nhắn Claude "phát hành bản mới". Claude sẽ build, đưa exe vào thư mục `ban-phat-hanh/` của kho này và cập nhật `manifest.json`.

Tự làm theo các bước sau:
1. Tăng số phiên bản ở dòng `VERSION = "..."` trong `dichde\webapp.py`, ví dụ 1.4 lên 1.5.
2. Chạy `build.bat` để được `dist\giaoansongngu.exe`.
3. Chạy `phat-hanh.bat`, nhập ghi chú bản mới. Chương trình tự tính mã SHA-256 và ghi vào `phat-hanh\manifest.json`.
4. Vào https://github.com/hoaithanhmathhnue-sys/giaoansongngu/releases/new:
   - Tag ghi `v1.5`, đúng số phiên bản.
   - Kéo thả file `dist\giaoansongngu.exe` vào.
   - Bấm **Publish release**.
5. Vào https://github.com/hoaithanhmathhnue-sys/giaoansongngu/upload/main, kéo thả `phat-hanh\manifest.json` vào rồi bấm **Commit changes**.

Bước 5 phải làm sau bước 4. Nếu manifest lên trước, người dùng sẽ tải hụt file.

## Vì sao an toàn
- App chỉ cài file có mã SHA-256 khớp với manifest. File tải về bị lỗi hoặc bị thay sẽ bị từ chối.
- Link trong manifest phải là `https://`. Thông báo hiện dưới dạng chữ thuần, không chạy được mã.
- Mất mạng thì app vẫn chạy bình thường, chỉ không có thông báo mới.
