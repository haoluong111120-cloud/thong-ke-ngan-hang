# Thống kê số liệu ngân hàng Nhà Nước Việt Nam (giả định)

Bảng điều khiển một trang (HTML/CSS/JavaScript thuần) mô phỏng số liệu của 30 ngân hàng Việt Nam: số dư trong nước, dự trữ ngoại hối, lưu lượng giao dịch trong nước/quốc tế, xếp hạng, bảng chi tiết và bảng tài chính 2026.

## Tính năng chính

- Chọn kỳ theo **ngày / tháng / quý**, lọc theo nhóm ngân hàng, tìm theo mã hoặc tên.
- 4 thẻ KPI, biểu đồ xu hướng, Top 10, bảng chi tiết sắp xếp được, xuất CSV.
- Trang chi tiết từng ngân hàng: logo, số liệu tài chính 2026, 8 thẻ KPI và bảng giao dịch 30 ngày.
- Nút **Kiểm tra** dưới mỗi thẻ KPI: mở bảng đối chiếu số liệu (theo ngày hoặc theo ngân hàng).
- Danh sách **giao dịch có dấu hiệu vi phạm** nhập tay: thêm/sửa trạng thái, chọn và xóa nhiều giao dịch, phân trang 7 dòng/trang.
- Logo 30 ngân hàng được nhúng sẵn trong `index.html` (không cần thư mục ảnh).

## Đồng bộ dữ liệu giữa các máy

Trang dùng **Supabase** (Postgres + Auth) làm backend. Dữ liệu giao dịch lưu theo tài khoản đăng nhập và tự đồng bộ giữa các máy:

1. Bấm **Đăng nhập** ở đầu trang (hoặc **Tài khoản** trong mục giao dịch).
2. **Đăng ký** bằng email + mật khẩu, rồi **Đăng nhập**.
3. Máy thứ hai mở cùng link, đăng nhập **cùng email/mật khẩu** là thấy dữ liệu.

Dữ liệu cũ trong `localStorage` được đẩy lên tài khoản ở lần đăng nhập đầu tiên. Nếu đăng ký xong chưa đăng nhập được, kiểm tra email xác nhận (hoặc tắt **Confirm email** trong Supabase → Authentication → Providers → Email).

Cạnh nút **Tài khoản** còn có **Xuất** / **Nhập** để chuyển dữ liệu thủ công (file JSON) khi cần.

## Đưa lên GitHub Pages (không cần cài Git)

1. Vào <https://github.com/new>, đặt tên repo (ví dụ `thong-ke-ngan-hang`), chọn **Public**, bấm **Create repository**.
2. Trong repo, bấm **Add file → Upload files**, kéo thả `index.html`, `README.md` và `.nojekyll` vào, rồi **Commit changes**.
3. Vào **Settings → Pages**, mục **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main**, thư mục **/(root)** → **Save**.
4. Đợi khoảng 1 phút, trang sẽ có tại:
   `https://<tên-tài-khoản>.github.io/<tên-repo>/`

## Nếu đã cài Git

```bash
git init
git add .
git commit -m "Thống kê số liệu ngân hàng (giả định)"
git branch -M main
git remote add origin https://github.com/<tên-tài-khoản>/<tên-repo>.git
git push -u origin main
```

Sau đó bật GitHub Pages như bước 3.

## Ghi chú

- Toàn bộ số liệu là **giả định**, tạo bằng thuật toán; phần số liệu tài chính 2026 lấy từ tài liệu được cung cấp.
- Trang tự chứa: logo/ảnh nhúng base64 trong `index.html`, không phụ thuộc thư mục ngoài.
- Dung lượng `index.html` khoảng 660 KB do chứa ảnh logo.
