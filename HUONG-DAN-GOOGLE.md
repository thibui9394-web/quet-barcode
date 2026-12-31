# Lấy mã đăng nhập Google cho app Kiểm kính

Làm một lần trên máy tính, khoảng 10 phút. Xong sẽ có **3 mã** để dán vào app.
App chỉ xin quyền `drive.file`: chỉ mở được Sheet bạn tự chọn hoặc Sheet do app tạo, không đọc được file nào khác trong Drive.

## 1. Tạo dự án

1. Mở https://console.cloud.google.com, đăng nhập Gmail của bạn.
2. Bấm ô chọn dự án ở thanh trên cùng → **Dự án mới** (New project) → đặt tên `Kiem kinh` → **Tạo**.
3. Chờ vài giây, nhớ chọn đúng dự án `Kiem kinh` ở thanh trên cùng.

## 2. Bật 2 API

1. Vào https://console.cloud.google.com/apis/library
2. Tìm **Google Sheets API** → bấm vào → **Bật** (Enable).
3. Quay lại, tìm **Google Picker API** → **Bật**.

## 3. Màn hình xin quyền (OAuth consent)

1. Vào https://console.cloud.google.com/auth/overview → **Bắt đầu** (Get started).
2. Tên ứng dụng: `Kiểm kính`, email hỗ trợ: Gmail của bạn → **Tiếp**.
3. Đối tượng (Audience): **Bên ngoài** (External) → **Tiếp**.
4. Email liên hệ: Gmail của bạn → **Tiếp** → tích đồng ý → **Tạo**.
5. Vào mục **Đối tượng** (Audience) → phần **Người dùng thử** (Test users) → **Thêm người dùng** → nhập Gmail của bạn → **Lưu**.
6. Vào mục **Truy cập dữ liệu** (Data access) → **Thêm hoặc xoá phạm vi** → tìm `drive.file` → tích dòng `.../auth/drive.file` → **Cập nhật** → **Lưu**.

## 4. Mã thứ nhất: Client ID

1. Vào https://console.cloud.google.com/auth/clients → **Tạo ứng dụng** (Create client).
2. Loại ứng dụng: **Ứng dụng web** (Web application), tên: `Kiểm kính`.
3. **Nguồn gốc JavaScript được phép** (Authorized JavaScript origins) → **Thêm URI** → dán đúng:
   `https://thibui9394-web.github.io`
   (không có dấu `/` ở cuối)
4. **Tạo** → chép **Client ID** (dạng `1234....apps.googleusercontent.com`).

## 5. Mã thứ hai: API key

1. Vào https://console.cloud.google.com/apis/credentials → **Tạo thông tin xác thực** → **Khoá API** (API key).
2. Bấm vào khoá vừa tạo để sửa:
   - **Hạn chế ứng dụng**: chọn **Trang web** (Websites) → thêm `https://thibui9394-web.github.io/*`
   - **Hạn chế API**: chọn **Hạn chế khoá** → tích **Google Picker API**
3. **Lưu** → chép khoá (dạng `AIza...`).

## 6. Mã thứ ba: Số dự án

Vào https://console.cloud.google.com/iam-admin/settings → chép **Số dự án** (Project number, toàn chữ số).

## 7. Dán vào app

Mở `index.html`, tìm đoạn này và dán 3 mã vào giữa các dấu nháy:

```js
const GOOGLE = {
  clientId: '',  // mã thứ nhất
  apiKey: '',    // mã thứ hai
  appId: ''      // mã thứ ba
};
```

Hoặc gửi 3 mã cho Claude để dán giúp. Ba mã này không phải mật khẩu: chúng nằm công khai trong trang web, và chỉ chạy được trên địa chỉ `thibui9394-web.github.io`.

## Dùng trên điện thoại

1. Mở app → **Cài đặt** → **Đăng nhập Google** → chọn Gmail → **Cho phép**.
   - Nếu hiện "Google chưa xác minh ứng dụng này": bấm **Tiếp tục**. Đây là app của chính bạn.
2. Bấm **Chọn Sheet có sẵn** (hoặc **Tạo Sheet mới**).
3. App tự tạo tab **Danh sách**, **Nhật ký**, **Kết quả** trong Sheet. Dán danh sách hàng vào tab **Danh sách** rồi trong app bấm **Cập nhật** ở mục Kết quả.

Mỗi lần đăng nhập Google giữ được khoảng 1 giờ. Hết giờ, nút trên cùng báo "Hết phiên Google": bấm vào là đăng nhập lại. Trong lúc đó cứ quét bình thường, các lượt quét được giữ trên máy và tự gửi sau khi đăng nhập.
