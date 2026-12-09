# Đọc báo

Tổng hợp tin tức từ RSS của các trang báo điện tử lớn ở Việt Nam: vnexpress, thanhnien, tuoitre

## Tính năng

- Giao diện đơn giản
- Đọc báo không quảng cáo

## Phát triển
- Cài đặt: `pnpm install`
- Chạy lệnh: `pnpm exec vite` (vite proxy `/vnexpress.net`, `/thanhnien.vn`, `/tuoitre.vn`)
- Production: `docker build .` — nginx phục vụ `dist` và proxy 3 trang báo (xem `nginx.conf`)

Live: https://doc-bao.vuau.xyz
