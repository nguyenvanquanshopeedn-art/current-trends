# CURRENT TRENDS – Phiên bản thử nghiệm 1.0

## Thành phần
- `index.html`: ứng dụng web responsive, giao diện tiếng Việt.
- `manifest.webmanifest`: cấu hình cài đặt như ứng dụng (PWA).
- `sw.js`: bộ nhớ đệm cơ bản để mở lại ứng dụng khi offline.
- `icons/`: biểu tượng ứng dụng 192x192 và 512x512.

## Chạy thử
Mở `index.html` trong trình duyệt để xem giao diện. Một số tính năng PWA cần chạy qua HTTPS (ví dụ GitHub Pages).

## Đưa lên GitHub Pages bằng điện thoại
1. Mở repository GitHub `tro-ly-cong-viec` hoặc tạo repository riêng cho CURRENT TRENDS.
2. Tải và giải nén ZIP trên điện thoại.
3. Đưa `index.html`, `manifest.webmanifest`, `sw.js` lên thư mục gốc repository.
4. Vào Settings → Pages → Deploy from a branch → chọn `main` và `/ (root)` → Save.
5. Mở địa chỉ GitHub Pages được GitHub cấp.

## Tính năng bản thử nghiệm
- Lọc theo 6 lĩnh vực và tìm kiếm chủ đề.
- Lưu chủ đề yêu thích bằng bộ nhớ trình duyệt.
- Liên kết đến Google Trends Việt Nam, TikTok Creative Center và YouTube Charts.
- Giao diện tối ưu cho màn hình điện thoại, có thể cài như PWA.

## Giới hạn dữ liệu – cần đọc
Các thẻ chủ đề trong ứng dụng là dữ liệu minh họa để thử nghiệm giao diện, không phải bảng xếp hạng xu hướng trực tiếp. Các liên kết nguồn chính thức mở dữ liệu trên nền tảng gốc. Để hiển thị dữ liệu trực tiếp ngay trong ứng dụng cần bước tích hợp API/nguồn cấp dữ liệu hợp lệ hoặc máy chủ trung gian; không nên giả lập số liệu hay tuyên bố cập nhật tự động khi chưa có kết nối.
