# Tổng quan dữ liệu đầu vào

Đây là bộ dữ liệu gồm thông tin của 73.462 ứng viên ngành công nghệ thông tin với quy mô toàn cầu.

| Chỉ tiêu | Giá trị |
| :--- | :--- |
| Số bản ghi | 73.462 |
| Số trường dữ liệu | 15 |
| Được tuyển (`Employed = 1`) | 39.392 (53,62%) |
| Không được tuyển (`Employed = 0`) | 34.070 (46,38%) |

## Đặc điểm dữ liệu
Các trường dữ liệu được chia thành các nhóm gồm thông tin cá nhân, trình độ học vấn và tình trạng việc làm, kinh nghiệm lập trình, mức lương, kỹ năng máy tính và biến mục tiêu `Employed`.

Trong đó, `Employed` là biến mục tiêu phân biệt ứng viên đã trúng tuyển và ứng viên không trúng tuyển. Các trường `YearsCode`, `YearsCodePro`, `PreviousSalary` và `ComputerSkills` cung cấp thông tin định lượng phục vụ phân tích; trong khi `EdLevel`, `Gender`, `MainBranch`, `Age`, `Country` và `MentalHealth` cung cấp các chiều phân loại ứng viên.

## Hồ sơ chi tiết các ứng viên: [stackoverflow_full.csv](./stackoverflow_full.csv)

| Tên cột | Ý nghĩa | Kiểu dữ liệu |
| :--- | :--- | :--- |
| `Unnamed: 0` (ID) | Mã định danh ứng viên | Số nguyên |
| `Age` | Nhóm tuổi của ứng viên (`<35` hoặc `>35`) | Chuỗi |
| `Accessibility` | Có gặp khó khăn về tiếp cận / khiếm khuyết hay không | Nhị phân |
| `EdLevel` | Trình độ học vấn | Chuỗi |
| `Employment` | Tình trạng đang có việc làm tại thời điểm khảo sát | Nhị phân |
| `Gender` | Giới tính của ứng viên (`Man`, `Woman`, `NonBinary`) | Chuỗi |
| `MentalHealth` | Có gặp vấn đề về sức khỏe tinh thần hay không | Nhị phân |
| `MainBranch` | Phân loại nhóm nghề (`Dev` hoặc `NotDev`) | Chuỗi |
| `YearsCode` | Tổng số năm đã lập trình | Số nguyên |
| `YearsCodePro` | Số năm lập trình trong môi trường chuyên nghiệp | Số nguyên |
| `Country` | Quốc gia cư trú | Chuỗi |
| `PreviousSalary` | Mức lương ở công việc trước đây (USD/năm) | Số thực |
| `HaveWorkedWith` | Danh sách ngôn ngữ, công cụ đã từng làm việc | Chuỗi |
| `ComputerSkills` | Tổng số lượng kỹ năng máy tính ứng viên sở hữu | Số nguyên |
| `Employed` | Kết quả tuyển dụng (`1`: được tuyển, `0`: không được tuyển) | Nhị phân |
