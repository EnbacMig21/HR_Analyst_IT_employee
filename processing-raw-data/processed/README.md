# Dữ liệu đã làm sạch và notebook xử lý

Thư mục này chứa mã nguồn Python làm sạch, phân tích khám phá và bảng dữ liệu đầu ra phục vụ phân tích và trực quan hóa trên Python.

## Danh sách các tệp
1. [`hr_analysis.ipynb`](./hr_analysis.ipynb): Notebook Python gồm toàn bộ các bước đọc dữ liệu gốc, loại bỏ bản ghi sai logic, chuẩn hóa tên cột, phân nhóm quốc gia theo 5 châu lục, tính toán các chỉ số phân tích và xuất toàn bộ hệ thống biểu đồ.
2. [`clean_data.csv`](./clean_data.csv): Bảng dữ liệu sau làm sạch và làm giàu gồm 72.874 bản ghi và 17 cột.

## So sánh trước và sau làm sạch

| Chỉ tiêu | Dữ liệu gốc (`stackoverflow_full.csv`) | Dữ liệu sạch (`clean_data.csv`) | Thay đổi |
| :--- | :---: | :---: | :--- |
| Tổng số bản ghi | 73.462 | 72.874 | Loại 588 bản ghi sai logic (`YearsCode < YearsCodePro`) |
| Số cột | 15 | 17 | Bổ sung cột `ID` chuẩn hóa và cột `Châu lục` |
| Được tuyển (`Employed = 1`) | 39.392 | 39.074 | 53,62% trên tập sạch |
| Không được tuyển (`Employed = 0`) | 34.070 | 33.800 | 46,38% trên tập sạch |

## Các trường bổ sung trong `clean_data.csv`
- `ID`: Mã định danh duy nhất cho từng ứng viên được chuẩn hóa từ cột chỉ mục gốc.
- `Châu lục`: Nhóm khu vực địa lý ánh xạ từ cột `Country` gồm Châu Âu (43 quốc gia), Châu Á (49 quốc gia), Châu Mỹ (32 quốc gia), Châu Phi (44 quốc gia), Châu Đại Dương (3 quốc gia) và Khu vực khác.
