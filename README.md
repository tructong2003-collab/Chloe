# Chloe's House

Trang học tiếng Trung cá nhân (đã khoá bằng mật khẩu).

## Cài như app (PWA)

Trang cài được lên điện thoại/máy tính và mở được khi không có mạng nhờ `manifest.webmanifest`, `sw.js` và các file `app-icon-*.png`.
Khi tạo lại `index.html` (trang nhập mật khẩu), giữ lại trong `<head>` các thẻ `manifest`, `theme-color`, `apple-touch-icon`
và dòng đăng ký `navigator.serviceWorker.register('sw.js')` ở đầu script.

App học ngoại ngữ riêng: `hoc-ngoai-ngu/`.
