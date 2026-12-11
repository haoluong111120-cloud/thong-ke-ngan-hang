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

Mặc định danh sách giao dịch lưu trong `localStorage` của **từng trình duyệt**, nên máy khác mở link sẽ không thấy. Trang có sẵn đồng bộ qua GitHub:

1. Tạo **fine-grained token**: GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token.
   - Repository access: **Only select repositories** → chọn repo này.
   - Permissions: **Contents: Read and write**; **Metadata: Read-only**.
2. Mở mục **Giao dịch có dấu hiệu vi phạm** → bấm **Đồng bộ**.
3. Nhập token, repo (`<tài-khoản>/<repo>`) và **mật khẩu đồng bộ**.
4. Máy thứ hai mở cùng link, bấm **Đồng bộ**, nhập **cùng repo + cùng mật khẩu** (token có thể dùng lại).

Dữ liệu được mã hóa AES-GCM trước khi ghi vào nhánh `data` của repo (không ảnh hưởng GitHub Pages). Token và mật khẩu chỉ lưu trong trình duyệt của máy đó. Nên dùng token giới hạn đúng repo và thu hồi khi không dùng nữa.

Cạnh nút **Đồng bộ** còn có **Xuất** / **Nhập** để chuyển dữ liệu thủ công (file JSON) khi cần.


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
