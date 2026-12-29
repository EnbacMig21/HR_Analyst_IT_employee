# Phân tích dữ liệu, kể chuyện và đề xuất hành động

Thư mục này tổng hợp toàn bộ 21 biểu đồ phân tích trong [`figures/`](./figures/), file dashboard động trong [`pbi-visualization/`](./pbi-visualization/README.md) cùng phần phân tích chuyên sâu và đề xuất giải pháp cho ba vấn đề cốt lõi của bài toán nhân sự công nghệ.

## Danh mục nội dung
- [Bối cảnh và định nghĩa chỉ số](#bối-cảnh-và-định-nghĩa-chỉ-số)
- [Phát hiện 1: Khai phá thị trường nhân tài theo châu lục](#phát-hiện-1-khai-phá-thị-trường-nhân-tài-theo-châu-lục)
- [Phát hiện 2: Bẫy số lượng kỹ năng và nghịch lý chi phí với học vị cao](#phát-hiện-2-bẫy-số-lượng-kỹ-năng-và-nghịch-lý-chi-phí-với-học-vị-cao)
- [Phát hiện 3: Thực trạng sức khỏe tinh thần trong đội ngũ nhân sự IT](#phát-hiện-3-thực-trạng-sức-khỏe-tinh-thần-trong-đội-ngũ-nhân-sự-it)
- [Tổng kết đề xuất hành động](#tổng-kết-đề-xuất-hành-động)

## Bối cảnh và định nghĩa chỉ số
Từ 72.874 hồ sơ ứng viên sạch (trong đó có hơn 39.000 nhân sự trúng tuyển), bài phân tích đi qua ba góc nhìn bổ trợ nhau: mở rộng nguồn cung nhân tài toàn cầu, đánh giá lại tiêu chí sàng lọc đầu vào và bảo vệ sức khỏe tinh thần cho đội ngũ nhân sự sau tuyển dụng.

Một số quy ước sử dụng trong phân tích:
- Tỷ lệ trúng tuyển: tỷ lệ ứng viên có `Employed = 1` trên tổng số ứng viên nộp hồ sơ của từng nhóm.
- Nhóm nhân tài chất lượng cao: nhóm ứng viên sở hữu từ 25 kỹ năng máy tính trở lên (`ComputerSkills >= 25`).
- Nhóm gặp áp lực tinh thần: nhân sự đã trúng tuyển có ghi nhận gặp vấn đề về stress, lo âu hoặc trầm cảm (`MentalHealth = Yes`).

---

## Phát hiện 1: Khai phá thị trường nhân tài theo châu lục

Câu hỏi đặt ra: Đâu là thị trường nhân sự công nghệ giàu tiềm năng nhưng chưa được khai thác đúng mức?

### 1. Tổng thể nguồn ứng viên hiện tại
Cơ cấu hồ sơ hiện nay tập trung áp đảo ở hai thị trường truyền thống là Châu Âu (45,26%) và Châu Mỹ (31,68%), chiếm tổng cộng 76,94% lượng ứng viên toàn cầu. Trong khi đó, Châu Á mới đóng góp 17,40% và Châu Phi chỉ chiếm 2,74%.

<p align="center">
  <img width="80%" src="./figures/co_cau_ung_vien_clean.png" alt="Cơ cấu phân bố ứng viên theo châu lục">
  <br><i>Hình 1: Cơ cấu phân bố 72.874 ứng viên theo châu lục sau khi làm sạch.</i>
</p>

### 2. Chất lượng và mật độ nhân tài
Xét trên tổng số nhân tài xuất sắc toàn cầu, Châu Âu và Châu Mỹ vẫn chiếm phần lớn nhưng Châu Á đã đóng góp tới khoảng 20%. Đáng chú ý hơn, khi xét theo tỷ lệ nhân tài trên tổng số ứng viên của chính khu vực đó, Châu Phi và Châu Á lại vươn lên dẫn đầu. Do quy mô ứng viên Châu Phi còn rất nhỏ (2,74%), Châu Á nổi lên là thị trường có dư địa khai thác lớn nhất ở thời điểm hiện tại.

<p align="center">
  <img width="48%" src="./figures/co_cau_trong_tong_nhan_tai_moi.png" alt="Cơ cấu đóng góp nhân tài theo châu lục">
  <img width="48%" src="./figures/ty_le_nhan_tai_moi_theo_chau_luc.png" alt="Tỷ lệ nhân tài trên tổng ứng viên theo châu lục">
  <br><i>Hình 2: Cơ cấu đóng góp trong tổng nhân tài và tỷ lệ nhân tài nội khu vực theo châu lục.</i>
</p>

### 3. Chênh lệch mức lương trung bình của nhân tài
Sự chênh lệch chi phí giữa các khu vực là rất rõ rệt. Mức lương trung bình của nhóm nhân tài tại Châu Mỹ lên tới khoảng 99.000 USD và Châu Âu là 78.414 USD. Ngược lại, nhóm nhân tài cùng tiêu chuẩn tại Châu Á và Châu Phi chỉ có mức lương trung bình khoảng hơn 36.000 USD — thấp hơn từ 2 đến gần 3 lần.

<p align="center">
  <img width="82%" src="./figures/luong_trung_binh_nhan_tai_chau_luc.png" alt="Lương trung bình nhóm nhân tài theo châu lục">
  <br><i>Hình 3: Mức lương trung bình của nhóm nhân tài theo từng châu lục.</i>
</p>

### 4. Cơ cấu độ tuổi và tiềm năng gắn bó dài hạn
Châu Á dẫn đầu về độ trẻ của lực lượng nhân tài với 83,4% dưới 35 tuổi, tiếp theo là Châu Phi với 79,3%. Trong khi đó, tỷ lệ người trẻ tại Châu Âu và Châu Mỹ thấp hơn đáng kể (lần lượt 62,52% và 58,98%), cho thấy xu hướng già hóa rõ hơn ở các thị trường truyền thống.

<p align="center">
  <img width="48%" src="./figures/ty_le_duoi_35_theo_chau_luc.png" alt="Tỷ lệ nhân tài dưới 35 tuổi theo châu lục">
  <img width="48%" src="./figures/co_cau_nhan_tai_theo_chau_luc_va_tuoi.png" alt="Cơ cấu nhân tài theo châu lục và độ tuổi">
  <br><i>Hình 4: Tỷ lệ nhân sự dưới 35 tuổi và cơ cấu độ tuổi nhân tài giữa các châu lục.</i>
</p>

Nhận định cốt lõi: Châu Âu và Châu Mỹ là trụ cột ở hiện tại nhưng chi phí cao và cơ cấu tuổi đang già dần; Châu Á và Châu Phi là thị trường chiến lược của tương lai nhờ mật độ nhân tài tốt, lực lượng trẻ dồi dào và mức lương cạnh tranh.

---

## Phát hiện 2: Bẫy số lượng kỹ năng và nghịch lý chi phí với học vị cao

Câu hỏi đặt ra: Vì sao chất lượng nhân sự đầu vào chưa đáp ứng kịp các yêu cầu công nghệ mới dù công ty tiếp nhận hàng chục nghìn hồ sơ mỗi năm?

### 1. Sự thất thế bất thường của nhóm Tiến sĩ và Thạc sĩ
Dữ liệu cho thấy một nghịch lý rõ rệt trong kết quả tuyển dụng theo học vấn: nhóm Tiến sĩ (`PhD`) có tỷ lệ trúng tuyển thấp nhất toàn hệ thống với chỉ 28,69%, tiếp theo là Thạc sĩ (`Master`) với 48,60%. Ngược lại, nhóm không học đại học (`NoHigherEd`) đạt 58,97% và nhóm bằng cấp khác (`Other`) đạt 58,47%.

Ngay cả khi xét theo từng mốc thâm niên từ 0–4 năm tới 15–19 năm kinh nghiệm, tỷ lệ được nhận việc của `PhD` và `Master` vẫn duy trì ở mức thấp hơn hẳn so với các bậc học vị còn lại.

<p align="center">
  <img width="48%" src="./figures/pass_rate_by_edlevel.png" alt="Tỷ lệ trúng tuyển theo bậc học vị">
  <img width="48%" src="./figures/employed_rate_5y_by_edlevel.png" alt="Tỷ lệ trúng tuyển theo thâm niên và học vị">
  <br><i>Hình 5: Tỷ lệ trúng tuyển theo trình độ học vấn và diễn biến theo các mốc 5 năm kinh nghiệm.</i>
</p>

### 2. Hai nguyên nhân gốc rễ phía sau nghịch lý

Nguyên nhân thứ nhất đến từ nghịch lý chi phí và kỳ vọng lương. Ngay ở giai đoạn đầu sự nghiệp (0–4 năm kinh nghiệm), mức lương trung bình của `PhD` đã vượt mức 72.000 USD, cao hơn rõ rệt so với `Master` (khoảng 50.000 USD) và `Undergraduate` (khoảng 43.000 USD). Do ưu tiên tối ưu ngân sách ngắn hạn và tuyển lao động dưới 10 năm kinh nghiệm có mức lương thấp hơn, quy trình tuyển dụng có xu hướng từ chối nhóm học vị cao.

<p align="center">
  <img width="48%" src="./figures/average_salary_5y_by_edlevel.png" alt="Mức lương trung bình theo thâm niên và học vị">
  <img width="48%" src="./figures/xu_huong_luong_theo_kinh_nghiem.png" alt="Xu hướng lương theo số năm kinh nghiệm">
  <br><i>Hình 6: Mức lương trung bình theo bậc học vị và xu hướng lương theo thâm niên.</i>
</p>

Nguyên nhân thứ hai là bẫy đếm số lượng kỹ năng trong sàng lọc hồ sơ. Biểu đồ tương quan cho thấy khi số lượng `ComputerSkills` tăng lên, tỷ lệ trúng tuyển tăng gần như tuyến tính và tiến sát mức tối đa. Quy trình sàng lọc đang quá phụ thuộc vào việc đếm số lượng công cụ ứng viên liệt kê, vô tình loại bỏ những ứng viên học thuật có chiều sâu chuyên môn nhưng chỉ tập trung vào các kỹ năng cốt lõi thay vì dàn trải.

<p align="center">
  <img width="48%" src="./figures/tuong_quan_slg_skills_va_tyle_pass.png" alt="Tương quan giữa số lượng kỹ năng và tỷ lệ trúng tuyển">
  <img width="48%" src="./figures/salary_by_skills_line.png" alt="Tương quan mức lương theo số lượng kỹ năng">
  <br><i>Hình 7: Tương quan giữa số lượng kỹ năng với tỷ lệ trúng tuyển và mức lương.</i>
</p>

### 3. Giá trị dài hạn bị bỏ lỡ của nhóm học vị cao
Dù có tỷ lệ trúng tuyển thấp tại quy trình sàng lọc hiện tại, nhóm `PhD` và `Master` lại được thị trường chung trọng dụng với tỷ lệ có việc làm ổn định quanh mức 85%–92% xuyên suốt nhiều mốc kinh nghiệm. Quan trọng hơn, đây chính là hai nhóm ghi nhận tỷ lệ gặp áp lực tinh thần, stress hoặc trầm cảm thấp nhất (chỉ quanh mức 15%–20%) ở hầu hết các giai đoạn thâm niên, chứng minh khả năng tự phục hồi tâm lý và chịu áp lực công việc vượt trội.

<p align="center">
  <img width="48%" src="./figures/employment_rate_5y_by_edlevel.png" alt="Tỷ lệ có việc làm chung theo học vị và thâm niên">
  <img width="48%" src="./figures/mental_health_rate_custom_35plus.png" alt="Tỷ lệ gặp vấn đề sức khỏe tinh thần theo học vị và kinh nghiệm">
  <br><i>Hình 8: Tỷ lệ có việc làm ngoài thị trường và sức khỏe tinh thần của các bậc học vị theo thâm niên.</i>
</p>

---

## Phát hiện 3: Thực trạng sức khỏe tinh thần trong đội ngũ nhân sự IT

Trong tổng số nhân sự đã được tuyển dụng, có tới 23,36% (tương đương 9.127 người) phản hồi đang gặp vấn đề về stress, lo âu hoặc trầm cảm. Gần 1/4 lực lượng công nghệ đang chịu áp lực tâm lý cho thấy đây là vấn đề mang tính hệ thống chứ không phải hiện tượng cá biệt.

### 1. Hai góc nhìn về giới tính: tỷ lệ nội bộ và quy mô tổng thể
Xét theo tỷ lệ mắc trong từng nhóm giới tính, Nữ giới chịu rủi ro cao nhất với 42,08%, sát phía sau là nhóm Non-binary với 41,27%, cao gần gấp đôi so với Nam giới (22,21%). Tuy nhiên, do đặc thù cơ cấu nhân lực ngành công nghệ có số lượng nam giới áp đảo, nếu xét trên tổng số ca gặp áp lực trong toàn đội ngũ thì Nam giới lại chiếm tới 89,49% (Nữ giới 7,22% và Non-binary 3,29%). Do đó, doanh nghiệp cần thiết kế song song chương trình hỗ trợ chuyên sâu cho nhóm có tỷ lệ rủi ro cao (Nữ và Non-binary) và chương trình diện rộng cho nhóm chiếm quy mô lớn nhất (Nam giới).

<p align="center">
  <img width="48%" src="./figures/bieu_do_tram_cam_theo_gioi_tinh.png" alt="Tỷ lệ áp lực tinh thần theo giới tính">
  <img width="48%" src="./figures/co_cau_gioi_tinh_cua_ng_pass_va_mac_benh.png" alt="Cơ cấu giới tính trong nhóm nhân sự gặp áp lực">
  <br><i>Hình 9: Tỷ lệ áp lực tinh thần trong từng giới tính và cơ cấu giới tính trong tổng số ca mắc.</i>
</p>

### 2. Áp lực phân hóa theo độ tuổi và thâm niên
Nhóm nhân sự trẻ dưới 35 tuổi chiếm 68,24% tổng số ca gặp áp lực tâm lý. Khi bóc tách theo thâm niên, tỷ lệ áp lực xuất hiện cao ngay ở người mới vào nghề (23,7%) do áp lực thích nghi, tập trung số lượng lớn nhất ở giai đoạn 5–14 năm kinh nghiệm (giai đoạn gánh vác công việc chính và đứng trước ngã rẽ sự nghiệp), rồi giảm dần nhưng bất ngờ bật tăng trở lại ở nhóm 35–40 năm kinh nghiệm (20,8%).

<p align="center">
  <img width="48%" src="./figures/co_cau_do_tuoi_pie_chart.png" alt="Cơ cấu độ tuổi nhóm nhân sự gặp vấn đề tinh thần">
  <img width="48%" src="./figures/real_tram_cam_theo_do_tuoi.png" alt="Tỷ lệ gặp áp lực tinh thần theo số năm kinh nghiệm">
  <br><i>Hình 10: Cơ cấu độ tuổi và tỷ lệ gặp áp lực tinh thần theo số năm kinh nghiệm.</i>
</p>

### 3. Hệ quả từ áp lực đa nhiệm công nghệ
Một phát hiện đáng chú ý là mối liên hệ trực tiếp giữa việc sở hữu quá nhiều kỹ năng và căng thẳng tâm lý. Nhóm nhân viên nắm giữ từ 25 kỹ năng trở lên ghi nhận tỷ lệ lo âu chạm mức 25,95%. Đặc biệt, khi kết hợp giữa độ tuổi và năng lực đa nhiệm, nhóm nhân sự trẻ xuất sắc dưới 35 tuổi sở hữu từ 25 kỹ năng trở lên đạt đỉnh áp lực cao nhất với 26,82%, phản ánh rõ nguy cơ kiệt sức sớm khi phải liên tục chuyển đổi qua nhiều vai trò và công cụ.

<p align="center">
  <img width="48%" src="./figures/ty_le_da_nang.png" alt="Tỷ lệ áp lực tinh thần của nhóm đa nhiệm kỹ năng">
  <img width="48%" src="./figures/ty_le_ng_mac_theo_tuoi.png" alt="So sánh tỷ lệ áp lực tinh thần theo độ tuổi và nhóm năng lực">
  <br><i>Hình 11: Mức độ áp lực tinh thần ở nhóm đa nhiệm từ 25 kỹ năng trở lên theo từng nhóm tuổi.</i>
</p>

---

## Tổng kết đề xuất hành động

### 1. Mở rộng phễu tuyển dụng sang thị trường Châu Á và Châu Phi
- Đẩy mạnh truyền thông thương hiệu tuyển dụng và chương trình làm việc từ xa tại các thị trường công nghệ đang lên ở Châu Á và Châu Phi để tiếp cận nguồn nhân tài trẻ dưới 35 tuổi có chi phí tối ưu hơn 2–3 lần so với Châu Âu và Châu Mỹ.
- Xây dựng chiến lược cân bằng danh mục nhân sự: duy trì đội ngũ nòng cốt hiện tại ở Âu – Mỹ đồng thời xây dựng lớp nhân sự kế cận tại Á – Phi.

### 2. Cải cách tiêu chí sàng lọc và định giá nhân tài học vị cao
- Thay đổi cách chấm điểm hồ sơ từ việc đếm số lượng kỹ năng dàn trải sang đánh giá tư duy giải quyết vấn đề, chiều sâu chuyên môn và khả năng tự học công nghệ mới.
- Nhìn nhận bằng cấp Thạc sĩ và Tiến sĩ như một chỉ báo tích cực về khả năng tự nghiên cứu và độ bền bỉ tâm lý; sẵn sàng phân bổ ngân sách ban đầu phù hợp cho các vị trí nghiên cứu, kiến trúc hệ thống và dữ liệu để giảm chi phí tuyển dụng thay thế về lâu dài.

### 3. Chương trình chăm sóc sức khỏe tinh thần có trọng tâm
- Ưu tiên các biện pháp giảm tải căng thẳng cho những nhóm rủi ro rõ rệt: nhân sự mới vào nghề, nhóm 5–14 năm kinh nghiệm, nhóm 35–40 năm kinh nghiệm, nhóm Nữ giới, nhóm Non-binary và diện rộng cho đội ngũ Nam giới dưới 35 tuổi.
- Kiểm soát khối lượng công việc và phân tách rõ phạm vi vai trò cho nhóm nhân sự đa nhiệm sở hữu từ 25 kỹ năng trở lên, kết hợp chính sách nghỉ ngơi và các buổi lắng nghe góp ý định kỳ để phòng ngừa kiệt sức sớm.
