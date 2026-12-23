# Audit Tool – bản web (GitHub Pages + Box)

Trang web chạy phần tính toán ngay trong trình duyệt. Dữ liệu chỉ nằm trên Box của công ty.
Không có máy chủ riêng. Repo không chứa bảng giá, lương hay file kế toán.

## Cấu trúc trên Box
```
Folder gốc (rootFolderId)
├─ GC268100/                     (hoặc folder có sẵn bắt đầu bằng "GC268100 ")
│   └─ Audit/
│       ├─ 01_Source/            file Excel đã nạp
│       ├─ 02_Pictures/          ảnh hoá đơn đã dán
│       ├─ 03_Export/            Final GC268100.xlsx (Detail), Final GC268100 - Sale.xlsx
│       ├─ audit_job.json        trạng thái hiện tại của job
│       └─ audit_history_GC268100.json   tạo khi bấm Save
└─ _Audit Settings/audit_settings.json   cost items, nhân viên, commission (dùng chung)
```

## Cài đặt (làm một lần)
1. **GitHub:** tạo repo public mới trong `guilingroup`, ví dụ `Audit-Tool-Web`. Upload `index.html`, `app.zip`, `.nojekyll`.
   Rồi Settings → Pages → Deploy from a branch → `main`, thư mục `/ (root)`.
2. **Box Developer Console** (app đang dùng cho commission) → Configuration:
   - OAuth 2.0 Redirect URI: thêm `https://guilingroup.github.io/Audit-Tool-Web/` (giữ các địa chỉ cũ).
   - CORS Domains: phải có `https://guilingroup.github.io` (commission web đã dùng thì không cần thêm).
3. **Mở trang:** dán Client Secret một lần → Sign in with Box.

Muốn đổi Client ID hoặc folder gốc: sửa hai giá trị `boxClientId`, `rootFolderId` trong `index.html`.

## Chuyển dữ liệu từ bản cài máy
1. Bản cài máy: Settings → Backup → **Export backup** (`audit_backup.json`).
2. Bản web: Settings → Backup → **Restore** → chọn file đó. Cost items, nhân viên, commission và các job được đưa lên Box.
   Job đã có trên Box được giữ nguyên.
3. Lịch sử: bản cài máy History → **Export all history**; bản web mở một job bất kỳ → History → **Import history**.
4. Không commit hai file này lên GitHub.

## Khác với bản cài máy
- Mỗi thay đổi được lưu ngay lên Box. Nếu người khác vừa lưu cùng job, app tải bản của họ và báo bạn làm lại thay đổi cuối.
- Người khác thay đổi gì, màn hình bạn cập nhật ở lần thao tác kế tiếp.
- Bấm ô file để chọn file (file được chép vào `01_Source`). **Reload files** đọc lại file nào đã có phiên bản mới trên Box.
- Mã job gắn với tên folder, không đổi trong app.
- **Delete job** chỉ xoá `audit_job.json` (vào thùng rác Box), folder và file vẫn còn.
- Export backup trên web chỉ gồm settings và các job đã mở trong phiên đó. Dữ liệu chính nằm trên Box.
