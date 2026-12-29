# Thu thập và xử lý dữ liệu

Thư mục này chứa toàn bộ dữ liệu gốc, quy trình làm sạch, chuẩn hóa trường thông tin và bảng dữ liệu sạch dùng cho giai đoạn phân tích chuyên sâu.

## Cấu trúc thư mục
1. [`origin-data/`](./origin-data/README.md): Chứa tệp dữ liệu nguyên thủy `stackoverflow_full.csv` gồm 73.462 hồ sơ ứng viên và bảng mô tả chi tiết 15 cột dữ liệu ban đầu.
2. [`processed/`](./processed/README.md): Chứa notebook Python `hr_analysis.ipynb` thực hiện toàn bộ quy trình tiền xử lý và tệp dữ liệu sạch `clean_data.csv` gồm 72.874 bản ghi và 17 cột.

## Quy trình tiền xử lý đã thực hiện
1. Kiểm tra cấu trúc và trùng lặp: Rà soát kiểu dữ liệu, giá trị thiếu và bản ghi trùng lặp trên tập 73.462 hồ sơ ban đầu.
2. Loại bỏ dữ liệu bất hợp lý: Loại bỏ 588 bản ghi có số năm lập trình tổng cộng nhỏ hơn số năm lập trình chuyên nghiệp (`YearsCode < YearsCodePro`), giữ lại 72.874 bản ghi hợp lệ. Trong các bước phân tích chuyên đề nhân sự IT, các trường không phục vụ phân tích như `Accessibility` hoặc các mẫu lỗi logic độ tuổi cũng được lọc tương ứng.
3. Chuẩn hóa định danh: Đổi cột chỉ mục mặc định thành cột `ID` rõ ràng để thuận tiện tra cứu và kết nối bảng.
4. Phân nhóm quốc gia theo 5 châu lục: Ánh xạ toàn bộ các quốc gia trong cột `Country` sang trường mới `Châu lục` gồm Châu Âu (43 quốc gia), Châu Á (49 quốc gia), Châu Mỹ (32 quốc gia), Châu Phi (44 quốc gia), Châu Đại Dương (3 quốc gia) và Khu vực khác (`Nomadic`).
