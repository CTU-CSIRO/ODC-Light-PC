# Cài bộ ODC tập huấn Ea Kao

Bộ bàn giao gồm **2 tệp ZIP**: gói cài ODC và bộ cache **9 TIFF (~1,10 GiB)**. Giữ hai tệp `.sha256` đi kèm để kiểm tra khi chép sang máy khác.

1. Tạo thư mục `D:\ODC-data`, giải nén **nội dung** `ODC-data-eakao-9tiff.zip` vào đó. Cấu trúc phải là:

   ```text
   D:\ODC-data\
   ├── manifest.json
   └── files\
       └── 9 tệp .tif
   ```

   Nếu công cụ giải nén tự tạo thêm thư mục mang tên ZIP, chuyển `manifest.json` và thư mục `files` lên trực tiếp trong `D:\ODC-data`.
2. Giải nén `odc-local-eakao-training-20261228.zip` vào **thư mục mới**. Mở Docker Desktop ở chế độ Linux containers, rồi chạy `Start.cmd` trong thư mục vừa giải nén.
3. Chờ dòng `Using local TIFF cache at D:\ODC-data` và `Ready`. Mở Jupyter tại [http://localhost:8888/lab](http://localhost:8888/lab); token nằm trong tệp `.env` của thư mục cài.
4. Chạy notebook `01` đến `05` theo thứ tự. Bài `03`–`05` in nguồn từng band; với bộ cache này, Landsat 2022 và Sentinel-2 2024 sẽ đọc **Local**.
5. Notebook `06` xem nhiều năm nên các năm cũ có thể đọc từ Drive. Notebook `07` đọc S3 qua Internet; hai bài này là phần mở rộng.

Nếu máy đã cài bản trước với cùng project Docker, hãy dừng bản trước, **chép tệp `.env` cũ sang thư mục cài mới** trước khi chạy `Start.cmd`; giữ nguyên Docker volume. Không chạy `docker compose down -v`. Nếu dùng ổ dữ liệu khác, đặt `ODC_CACHE_HOST_DIR=<đường dẫn chứa manifest.json>` trong `.env`.

Cần tối thiểu 4 GiB RAM Windows còn trống khi khởi động, 20 GiB ổ C và 12 GiB trên ổ giải nén. Có thể chạy `Check.ps1` để kiểm tra sau khi cài.

