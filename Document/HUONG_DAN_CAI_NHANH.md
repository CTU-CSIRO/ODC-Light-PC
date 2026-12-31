# Hướng dẫn cài nhanh ODC Ea Kao

## 1. Chuẩn bị

Cài Docker Desktop và bật chế độ Linux containers. Máy cần ít nhất 4 GiB RAM trống, 20 GiB trống trên ổ C và 12 GiB trên ổ giải nén.

Tải hai tệp từ Release

- `ODC-data.zip`
- `ODC-Light-PC-Installer.zip`

## 2. Giải nén dữ liệu

Giải nén `ODC-data.zip` vào **D:\**. Kiểm tra cấu trúc

```text
D:\ODC-data\
├── manifest.json
└── files\
    └── 9 tệp .tif
```

## 3. Khởi động

Giải nén `ODC-Light-PC-Installer.zip` vào một thư mục mới, chẳng hạn `D:\ODC-training`. Mở Docker Desktop, sau đó chạy `Start.cmd` trong thư mục có `compose.yaml`.

Chờ xuất hiện `Using local TIFF cache at D:\ODC-data` và `Ready`. Mở [Jupyter](http://localhost:8888/lab), lấy token từ `.env` trong thư mục cài. Explorer ở [localhost:8080](http://localhost:8080).

## 4. Chạy bài tập

Chạy lần lượt notebook 01–05. Bài 03–05 sẽ báo nguồn ảnh Local hoặc Drive. Bài 06–07 cần Internet cho phần dữ liệu mở rộng.

Nếu máy đã chạy bản cũ cùng project Docker, dừng bản cũ bằng `Stop.ps1`, chép `.env` cũ sang thư mục mới rồi chạy `Start.cmd`. Giữ Docker volume hiện có.
