# SCAN & PHOTO STUDIO PRO – TAMTH

Ứng dụng web tiếng Việt gồm:
- Scan tài liệu từ camera hoặc ảnh tải lên, chỉnh sáng/tương phản và xuất PDF.
- Chỉnh ảnh chân dung bằng bộ lọc ánh sáng, tương phản, bão hòa và làm mềm.
- Gộp nhiều ảnh thành PDF, sắp xếp thứ tự trang và xuất file.
- Tạo mã QR từ URL hoặc văn bản, tùy chỉnh màu/kích thước, tải PNG.
- Kho lưu trữ PDF bằng IndexedDB trên trình duyệt.

## Sử dụng
Mở website qua HTTPS hoặc localhost. Quyền camera chỉ hoạt động trên HTTPS/localhost.

## GitHub Pages
Repository Settings → Pages → Build and deployment → GitHub Actions. Workflow tại `.github/workflows/pages.yml` sẽ tự triển khai khi push lên `main`.

## Lưu trữ & quyền riêng tư
Tệp được lưu trong IndexedDB của trình duyệt hiện tại. Dữ liệu không tự đồng bộ giữa các thiết bị và có thể mất nếu người dùng xóa dữ liệu website/trình duyệt. Không tải ảnh lên máy chủ.

## Thư viện ngoài
jsPDF và QRCode.js được tải từ CDN.
