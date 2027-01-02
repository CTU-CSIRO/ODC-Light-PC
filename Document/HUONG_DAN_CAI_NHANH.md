# Hướng dẫn cài nhanh ODC Ea Kao

## 1. Chuẩn bị máy

- Cài Docker Desktop, chọn Linux containers và chờ Docker Engine chạy.
- Cần ít nhất 4 GiB RAM trống, 20 GiB trống trên ổ C và 12 GiB trống trên ổ giải nén. Không tắt Docker khi đang chạy notebook.
- Cần Internet cho lần tải bộ cài và các bước Sentinel-1, DEM của bài phân loại cà phê.

## 2. Tải và giải nén

Tải tại [GitHub Release](https://github.com/CTU-CSIRO/ODC-Light-PC/releases/tag/v2026.12.28-eakao):

- `ODC-data.zip`: dữ liệu ảnh cho notebook 01–05.
- `ODC-Light-PC-Installer.zip`: bộ chạy ODC, notebook và dữ liệu đầu vào phân loại cà phê.
- `ODC-Light-PC-Installer.zip.sha256`: mã kiểm tra bộ cài.

Có thể kiểm tra bộ cài trong PowerShell bằng `Get-FileHash .\ODC-Light-PC-Installer.zip -Algorithm SHA256`, rồi đối chiếu với tệp `.sha256`.

Giải nén `ODC-data.zip` vào **D:\** để có cấu trúc:

```text
D:\ODC-data\
├── manifest.json
└── files\
    └── 9 tệp .tif
```

Giải nén `ODC-Light-PC-Installer.zip` vào một thư mục riêng, ví dụ `D:\ODC-training`. Thư mục này phải chứa trực tiếp `Start.cmd`, `compose.yaml`, `Setup.ps1`, `images`, `notebooks` và `wheels`.

Nếu đặt dữ liệu 01–05 ở nơi khác, chạy `Setup.ps1` trước, rồi thêm `ODC_CACHE_HOST_DIR=<thư mục chứa manifest.json>` vào `.env` trước khi chạy `Start.cmd`.

## 3. Khởi động và đăng nhập

1. Mở Docker Desktop và chờ Engine sẵn sàng.
2. Chạy `Start.cmd` trong thư mục đã giải nén. Lần đầu cần thời gian để nạp image và chuẩn bị dịch vụ; thư viện cà phê được cài từ các wheel đi kèm.
3. Chờ thông báo `Using local TIFF cache at D:\ODC-data` (hoặc đường dẫn bạn cấu hình) và `Ready`.
4. Mở [JupyterLab](http://localhost:8888/lab). Nếu hỏi token, mở `.env`, sao chép giá trị sau `JUPYTER_TOKEN=` vào ô đăng nhập.

Các dịch vụ khác:

- [ODC Explorer](http://localhost:8080): xem danh mục và phạm vi dữ liệu.
- [pgAdmin](http://localhost:5050): quản lý cơ sở dữ liệu; tài khoản nằm ở `PGADMIN_EMAIL` và `PGADMIN_PASSWORD` trong `.env`.

Giữ kín `.env` vì tệp chứa thông tin đăng nhập. Các địa chỉ trên dùng cổng mặc định; nếu đã đổi cổng trong `.env`, dùng cổng tương ứng.

## 4. Chạy notebook 01–05

Mở notebook trong JupyterLab, chọn kernel Python 3, chạy từng ô từ trên xuống bằng **Shift+Enter**. Chờ ô hiện số thứ tự thay cho `[*]` rồi chạy ô tiếp theo.

Bài 03–05 hiển thị nguồn ảnh Local hoặc Drive. Dữ liệu local được đọc từ `D:\ODC-data`. Nếu không có bản local hợp lệ, một số bước có thể quay về Drive và phụ thuộc mạng hoặc quota.

## 5. Phân loại cây cà phê

Mở `coffee_eakao_S1_Planet_RF.ipynb`. Bộ cài đã kèm ảnh Planet 8 band, ranh giới nghiên cứu, mẫu huấn luyện và điểm kiểm định. Khi Jupyter khởi động, dữ liệu được đưa vào `workspace/coffee_eakao/data`.

Chạy tuần tự Phase 0 đến Phase 8 trong cùng kernel:

- Phase 0: kiểm tra thư viện, đặt đường dẫn và tham số.
- Phase 1: đọc Planet, tính chỉ số và hiển thị mẫu.
- Phase 2: tải và tổng hợp Sentinel-1 qua Microsoft Planetary Computer, cần Internet.
- Phase 3: tính đặc trưng GLCM; có thể mất vài phút.
- Phase 4: tải DEM, tính địa hình, cần Internet.
- Phase 5: xuất stack 38 band.
- Phase 6–7: huấn luyện Random Forest và đánh giá trên tập kiểm định.
- Phase 8: phân loại toàn vùng và xuất bản đồ.

Kết quả nằm trong `workspace/coffee_eakao/output`, gồm:

- `PLCFEakao_S1Planet.tif`: bản đồ phân loại, 0 = lớp khác, 1 = cà phê, 255 = vùng không phân loại.
- `S1Planet3m38bands_2026.tif`: stack đầu vào 38 band.
- Các PNG minh họa, ma trận nhầm lẫn và độ quan trọng biến.

Lưu notebook bằng **Ctrl+S** sau khi chạy xong. Nếu kernel bị khởi động lại, các biến và mô hình trong RAM sẽ mất; cần chạy lại các ô chuẩn bị trước khi tiếp tục. Notebook 06–07 đã được loại khỏi bộ cài này.

## 6. Dừng, mở lại và cập nhật

Dừng công việc trong notebook, lưu bằng Ctrl+S, rồi chạy `Stop.ps1`. Lần sau mở Docker Desktop và chạy lại `Start.cmd`. Dữ liệu và kết quả trong `workspace` được giữ trên máy.

Khi chuyển từ bộ cài cũ: dừng bản cũ, sao lưu `.env` và `workspace`, giải nén bộ mới vào thư mục riêng, chép `.env` và dữ liệu làm việc cần giữ sang đó rồi chạy `Start.cmd`. Giữ nguyên Docker volumes; không chạy hai bản cùng lúc. Bản đã cài cũ có thể đã có notebook trong workspace nên cần chọn đúng notebook cà phê được cung cấp với bản mới.

## 7. Khi gặp sự cố

- Không kết nối được Docker: kiểm tra Docker Desktop đang chạy ở Linux-container mode.
- Thiếu dung lượng hoặc RAM: giải phóng tài nguyên theo thông báo, sau đó chạy lại `Start.cmd`.
- Cổng đang được dùng: dừng bộ ODC cũ hoặc đổi cổng tương ứng trong `.env` rồi khởi động lại.
- Notebook báo `FileNotFoundError`: kiểm tra tên tệp và đường dẫn trong `workspace/coffee_eakao/data`.
- Ô còn `[*]`: ô vẫn đang xử lý; xem thông báo tiến độ. Nếu có traceback, dừng chạy các ô sau và lưu lại lỗi đầu tiên.
- Tải Sentinel-1/DEM thất bại: kiểm tra Internet và chạy lại ô bị lỗi sau khi kết nối ổn định.
