<p align="center">
  <img src="public/assets/logo.png" width="96" alt="Biểu trưng Tôm Cá Khoẻ">
</p>

<h1 align="center">Tôm Cá Khoẻ</h1>

<p align="center">Chẩn đoán bệnh, theo dõi nước ao và chăm sóc vật nuôi thuỷ sản.</p>

<p align="center">
  <a href="#giao-diện">Giao diện</a> ·
  <a href="#chạy-trên-máy">Chạy trên máy</a> ·
  <a href="#triển-khai-render">Triển khai Render</a> ·
  <a href="#kiểm-thử">Kiểm thử</a>
</p>

Tôm Cá Khoẻ là ứng dụng Flutter cho người nuôi thuỷ sản. Ứng dụng hỗ trợ gửi ảnh hoặc mô tả triệu chứng, đánh giá chỉ số nước, tra thư viện bệnh, quản lý ao và theo dõi lượng thức ăn. Trang quản trị giúp chuyên gia xử lý yêu cầu và cập nhật kết quả cho người nuôi.

## Giao diện

Ảnh chụp giao diện Flutter với dữ liệu mẫu và hình ảnh minh hoạ.

| Trang chủ | Chẩn đoán | Thư viện |
| :---: | :---: | :---: |
| <img src="docs/anh-readme/trang-chu.png" width="230" alt="Trang chủ với chức năng chẩn đoán, nước ao và dinh dưỡng"> | <img src="docs/anh-readme/chan-doan.png" width="230" alt="Màn chẩn đoán với ô chọn loại nuôi và gửi ảnh"> | <img src="docs/anh-readme/thu-vien.png" width="230" alt="Thư viện bệnh có tìm kiếm và bộ lọc loài"> |

<details>
<summary>Giao diện Windows</summary>

<img src="docs/anh-readme/windows-trang-chu.png" width="900" alt="Trang chủ Tôm Cá Khoẻ ở bố cục Windows">

</details>

## Chạy trên máy

| Môi trường | Bắt đầu |
| --- | --- |
| **Windows x64** | Giải nén gói đầy đủ và mở `Chay-Tom-Ca-Khoe.cmd` để chạy ứng dụng cùng backend. Dùng `Chay-Backend.cmd` để chỉ mở backend và trang quản trị. [Hướng dẫn Windows và sửa mã nguồn](docs/CHAY-MA-NGUON-TREN-WINDOWS.md) |
| **Mac Intel** | Mở `Chay-Tom-Ca-Khoe.command` trong gói Mac để chạy backend cục bộ. [Hướng dẫn Mac, Android qua USB và iOS Simulator](docs/CHAY-TREN-MAY.md) |

Có thể tạo lại gói Windows đầy đủ bằng workflow **Build Windows nội bộ** trong GitHub Actions.

Để chạy backend từ mã nguồn trên máy có Node.js 22 trở lên và npm, mở Terminal tại thư mục gốc.

```sh
npm ci --omit=dev
```

```sh
node scripts/chay-noi-bo.js
```

Mở [trang quản trị cục bộ](http://127.0.0.1:3000/admin.html). Lần đầu chạy, lấy mật khẩu chung từ `.env.noi-bo` để thiết lập quản trị chính. Dữ liệu mặc định được lưu trong `data/noi-bo/`. Chế độ này dùng kết quả AI minh hoạ và hiện OTP thử trong Terminal. [Hướng dẫn cấu hình và sao lưu](docs/CHAY-TREN-MAY.md)

## Triển khai Render

Dùng Web Service loại Docker với `Dockerfile` ở gốc dự án. MongoDB Atlas lưu dữ liệu và ảnh. Cấu hình kiểm tra dịch vụ tại `/api/health`, rồi dùng `/api/catalog` để kiểm tra kết nối cơ sở dữ liệu. Bản cài Flutter dùng `API_BASE` để trỏ đến địa chỉ HTTPS của dịch vụ. [Hướng dẫn triển khai Render từng bước](docs/CHAY-TREN-RENDER.md)

## Kiểm thử

Chuẩn bị cả thư viện phát triển ở thư mục gốc. Lượt kiểm thử máy chủ đầu tiên có thể cần mạng để lấy MongoDB thử.

```sh
npm ci
```

```sh
npm test
```

Trong thư mục `app`, dùng Flutter để kiểm tra mã và chạy các bài test.

```sh
flutter analyze
```

```sh
flutter test
```

## Mã nguồn

| Đường dẫn | Nội dung |
| --- | --- |
| `app/` | Ứng dụng Flutter cho Android, iOS và Windows |
| `server.js`, `src/` | API Node.js và Express |
| `public/` | Trang quản trị và trang giới thiệu |
| `deploy/` | Cấu hình triển khai và sao lưu |
| `.github/workflows/` | Build bộ cài Windows và gói Windows nội bộ |
| `docs/` | [Tài liệu API](docs/API.md) và [bàn giao dự án](docs/BAN-GIAO.md) |
