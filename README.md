# Phân tích tình hình nhân sự tuyển dụng ngành CNTT

Sử dụng bộ dữ liệu về tình hình tuyển dụng nhân sự công nghệ thông tin với quy mô hơn 73.000 ứng viên toàn cầu, repository này thực hiện quy trình phân tích dữ liệu từ khâu làm sạch, chuẩn hóa đến khai thác các phát hiện và đề xuất giải pháp cho bài toán tuyển dụng và giữ chân nhân sự.

Quá trình phân tích bao gồm các bước dưới đây, người đọc có thể truy cập trực tiếp bằng cách nhấn vào từng bước:

1. [Hiểu bài toán kinh tế](#bài-toán-kinh-tế)
2. [Thu thập và xử lý dữ liệu](./processing-raw-data/README.md)
   - [Dữ liệu nguyên thủy](./processing-raw-data/origin-data/README.md)
   - [Làm sạch và tiền xử lý dữ liệu](./processing-raw-data/processed/README.md)
3. [Phân tích dữ liệu, kể chuyện và đề xuất hành động](./analysis/README.md)
   - [Phát hiện 1: Khai phá thị trường nhân tài theo châu lục](./analysis/README.md#phát-hiện-1-khai-phá-thị-trường-nhân-tài-theo-châu-lục)
   - [Phát hiện 2: Bẫy số lượng kỹ năng và nghịch lý chi phí với học vị cao](./analysis/README.md#phát-hiện-2-bẫy-số-lượng-kỹ-năng-và-nghịch-lý-chi-phí-với-học-vị-cao)
   - [Phát hiện 3: Thực trạng sức khỏe tinh thần trong đội ngũ nhân sự IT](./analysis/README.md#phát-hiện-3-thực-trạng-sức-khỏe-tinh-thần-trong-đội-ngũ-nhân-sự-it)
4. [Dashboard trực quan hóa Power BI](./analysis/pbi-visualization/README.md)
5. [Báo cáo tổng hợp và slide trình bày](./report/README.md)

Trong file `README.md` này sẽ giải thích bối cảnh, mục đích phân tích, thứ tự đọc các thư mục và công nghệ sử dụng.

## Danh mục nội dung
- [Bài toán kinh tế](#bài-toán-kinh-tế)
- [Mục đích phân tích](#mục-đích-phân-tích)
- [Tóm tắt kết quả nổi bật](#tóm-tắt-kết-quả-nổi-bật)
- [Giải thích](#giải-thích)
- [Lời kết](#lời-kết)

## Bài toán kinh tế

### Định nghĩa sự sai lệch tiêu chí tuyển dụng
Sai lệch tuyển dụng là hiện tượng người phỏng vấn hoặc hệ thống sàng lọc bị chi phối bởi các yếu tố không phản ánh đúng năng lực thực chất của ứng viên, như ngoại hình, giới tính, độ tuổi, bằng cấp, xuất thân hay thói quen đếm số lượng công cụ trên hồ sơ. Thay vì dựa trên tư duy cốt lõi, khả năng thích ứng và tiềm năng đóng góp dài hạn, quyết định tuyển dụng dễ bị dẫn dắt bởi định kiến vô thức hoặc tiêu chí máy móc. Hậu quả trực tiếp là nhiều nhân sự chất lượng cao bị loại đáng tiếc, trong khi bộ máy hiện tại gặp khó khăn khi đáp ứng các yêu cầu công nghệ mới. - [glints.com](https://glints.com/vn/blog/hiring-bias-la-gi/)

### Ảnh hưởng - Tại sao cần hạn chế sai lệch tuyển dụng?
Sai lệch trong tuyển dụng khiến những ứng viên có năng lực không được đánh giá công bằng và làm giảm chất lượng đầu vào của tổ chức. Các nghiên cứu thực nghiệm cho thấy tình trạng bất lợi trong tuyển dụng vẫn tồn tại ở nhiều nhóm đối tượng. Nghiên cứu tổng hợp của [Lippens, Vermeiren và Baert (2023) trên European Economic Review](https://doi.org/10.1016/j.euroecorev.2022.104315) chỉ ra sự phân biệt đối xử vẫn xuất hiện rõ với người lớn tuổi, người khuyết tật và nhiều nhóm ứng viên khác mà chưa có dấu hiệu suy giảm mang tính hệ thống theo thời gian.

Tại Mỹ, [nghiên cứu của Quillian và cộng sự (2017)](https://doi.org/10.1073/pnas.1706255114) cho thấy từ năm 1989, ứng viên da trắng nhận được trung bình nhiều hơn 36% lời mời phản hồi so với ứng viên người Mỹ da đen có hồ sơ tương đương.

Trong bối cảnh chuyển đổi số và trí tuệ nhân tạo bùng nổ, nhu cầu nhân sự công nghệ tăng mạnh nhưng nguồn cung chất lượng cao lại khan hiếm. Do đó, việc phân tích dữ liệu ứng viên để đánh giá lại tiêu chí sàng lọc, mở rộng thị trường thu hút nhân tài và chăm lo sức khỏe tinh thần cho đội ngũ hiện tại là yêu cầu cấp thiết nhằm tối ưu chi phí và duy trì năng lực cạnh tranh.

## Mục đích phân tích
Dự án tập trung khai thác dữ liệu hơn 72.800 hồ sơ ứng viên ngành CNTT nhằm giải quyết ba câu hỏi trọng tâm:
1. Đâu là thị trường nhân tài công nghệ tiềm năng về chất lượng, độ tuổi và chi phí chưa được khai phá hết?
2. Vì sao các ứng viên có trình độ Thạc sĩ và Tiến sĩ lại có tỷ lệ trúng tuyển thấp bất thường, và tiêu chí sàng lọc hiện tại đang gặp vấn đề gì?
3. Thực trạng sức khỏe tinh thần của đội ngũ nhân sự đã trúng tuyển đang diễn biến ra sao theo giới tính, độ tuổi, thâm niên và áp lực đa nhiệm kỹ năng?

Từ các bằng chứng định lượng, bài phân tích đề xuất bộ giải pháp cụ thể giúp giảm thiểu sai lệch tuyển dụng, tối ưu ngân sách nhân sự và hạn chế rủi ro kiệt sức trong đội ngũ công nghệ.

## Tóm tắt kết quả nổi bật

| Chủ đề phân tích | Phát hiện chính | Đề xuất hành động |
| :--- | :--- | :--- |
| Thị trường nhân tài theo châu lục | Châu Âu và Châu Mỹ chiếm 76,94% hồ sơ nhưng lương nhân tài rất cao (78.414 – 99.000 USD). Châu Á và Châu Phi có tỷ lệ nhân tài trẻ dưới 35 tuổi cao nhất (83,4% và 79,3%) với mức lương chỉ hơn 36.000 USD. | Đẩy mạnh truyền thông và mở rộng phễu tuyển dụng sang khu vực Châu Á và Châu Phi cho chiến lược dài hạn. |
| Tiêu chí sàng lọc và bằng cấp cao | Tỷ lệ trúng tuyển của PhD chỉ đạt 28,69% và Master đạt 48,60%, thấp hơn nhiều so với NoHigherEd (58,97%) do bẫy đếm số lượng kỹ năng và ưu tiên nhân sự giá rẻ ngắn hạn, dù nhóm học vị cao có tỷ lệ có việc làm ngoài thị trường 85%–92% và sức khỏe tinh thần ổn định nhất (15%–20% áp lực). | Chuyển tiêu chí sàng lọc từ đếm số kỹ năng sang đánh giá tư duy cốt lõi và năng lực tự học; đầu tư ngân sách phù hợp cho nhân sự học vị cao để lấy độ bền bỉ dài hạn. |
| Sức khỏe tinh thần đội ngũ IT | 23,36% nhân sự đã trúng tuyển (9.127 người) gặp áp lực tinh thần. Theo tỷ lệ nội bộ, nhóm Nữ (42,08%) và Non-binary (41,27%) cao gần gấp đôi Nam (22,21%), nhưng theo quy mô tổng ca mắc, Nam giới chiếm tới 89,49%. Nhân tài trẻ dưới 35 tuổi sở hữu từ 25 kỹ năng trở lên chạm đỉnh áp lực 26,82%. | Triển khai chính sách hỗ trợ tâm lý theo nhóm rủi ro (nhân sự trẻ dưới 35 tuổi, nhóm 5–14 năm và 35–40 năm kinh nghiệm, Nữ và Non-binary) và tái phân bổ khối lượng công việc cho nhóm đa nhiệm từ 25 kỹ năng trở lên. |

## Giải thích

### Thứ tự đọc các thư mục trong repository
Mỗi thư mục đều có kèm một file `README.md` riêng nên được đọc trước khi xem dữ liệu và biểu đồ bên trong:

1. Thư mục [`processing-raw-data/`](./processing-raw-data/README.md): Trình bày nguồn dữ liệu gốc (`origin-data/stackoverflow_full.csv`, 73.462 bản ghi), quy tắc loại bỏ bản ghi bất hợp lý, phân nhóm 172 quốc gia vào 5 châu lục, notebook xử lý (`processed/hr_analysis.ipynb`) và bảng dữ liệu sạch (`processed/clean_data.csv`, 72.874 bản ghi).
2. Thư mục [`analysis/`](./analysis/README.md): Chứa toàn bộ phần kể chuyện qua dữ liệu, 21 biểu đồ trực quan (`figures/`) và các đề xuất hành động gắn trực tiếp với 3 nhóm phát hiện lớn.
3. Thư mục [`analysis/pbi-visualization/`](./analysis/pbi-visualization/README.md): Chứa file báo cáo động Power BI (`hr_analytics_dashboard.pbix`) cho phép tương tác và lọc theo từng chiều dữ liệu.
4. Thư mục [`report/`](./report/README.md): Lưu trữ 2 báo cáo PDF hoàn chỉnh và 4 bộ slide trình bày cho từng chuyên đề phân tích.

### Công nghệ sử dụng
- Excel và CSV: lưu trữ, rà soát sơ bộ và kiểm tra chất lượng dữ liệu đầu vào.
- Python (Pandas, NumPy, Matplotlib, Seaborn): làm sạch dữ liệu, chuẩn hóa phân vùng châu lục, phân tích khám phá và trực quan hóa toàn bộ 21 biểu đồ.
- Power BI: xây dựng dashboard động hỗ trợ theo dõi trực quan và tương tác đa chiều.

## Lời kết
Dự án này là kết quả của quá trình tự nghiên cứu và niềm đam mê ứng dụng tư duy dữ liệu và thống kê vào các bài toán nhân sự thực tế của em. Với tư cách là một sinh viên chuyên ngành Toán - Tin tại Trường Đại học Khoa học Tự nhiên - ĐHQGHN, em tin rằng mọi vấn đề phức tạp trong vận hành và quản trị nhân lực đều có thể được nhìn rõ và tối ưu hóa thông qua dữ liệu.

Dù đây là những bước đi đầu tiên trên hành trình phân tích dữ liệu, dự án đã giúp em rèn luyện tư duy phản biện, kỹ năng xử lý dữ liệu bằng Python, trực quan hóa bằng Power BI và khả năng chuyển hóa con số thành các đề xuất nghiệp vụ thực tế. Em rất mong nhận được những ý kiến đóng góp từ các anh chị và các bạn độc giả để bài phân tích ngày càng hoàn thiện hơn.

Em xin chân thành cảm ơn mọi người đã dành thời gian theo dõi dự án này.

Thông tin liên hệ:
- Tác giả: Nguyễn Văn Bình
- Email: binhnguyenvan422@gmail.com
- GitHub: [https://github.com/EnbacMig21](https://github.com/EnbacMig21)
