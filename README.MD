# PEDIATRIC INSULIN RESISTANCE EXWAS

## Thông tin về cơ sở dữ liệu
- **Cohort**: 
- **Reseacrher**: Hoang Kim Nhu Dan
- **Analyst**: Nguyen Thanh Nam


## Các vấn đề cần quan tâm về chất lượng/đặc điểm dữ liệu 
**Vấn đề về chất lượng dữ liệu đầu vào**
- Giá trị lặp lại.
- Định dạng dữ liệu có phù hợp với kì vọng hay không, định dạng dữ liệu có phù hợp cho mô hình kiểm định hay không.
- Mức độ missing data, hình thức missing data (MCAR, MAR, MNAR)

**Đặc điểm dữ liệu sẽ ảnh hưởng đến quá trình phân tích**
- Mức độ lệch của dữ liệu. 
- Sự tồn tại của giá trị ngoại lai. 
- Thang đo khác nhau giữa các biến số. 
- Các biến số có variation quá thấp, chỉ tồn tại một giá trị duy nhất ở tất cả các bản ghi, hoặc một giá trị xuất hiện ưu thế, hoặc một giá trị chỉ xuất hiện một lần duy nhất. 
- Các biến số đa cộng tuyến. 
- Các biến số phái sinh từ các biến số khác. 
- Các biến số có giá trị định danh, không có giá trị phân tích. 

## Data Analysis Workflow 
1. Làm sạch dữ liệu. 
2. Chuẩn bị dữ liệu trước khi đưa vào MICE imputaion. 
3. Sau khi có bộ dữ liệu đầy đủ, nhận định về các đặc điểm dữ liệu sẽ ảnh hưởng đến quá trình phân tích. 
4. Thực hiện các điều chỉnh cần thiết. 
5. Tạo ra các cơ sở dữ liệu phù hợp với những mục tiêu phân tích khác nhau: 
    - Dữ liệu thô. 
    - Dữ liệu đã loại bỏ các biến danh định, hoặc có bao gồm các biến danh định. 
    - Dữ liệu đã loại bỏ các biến đa cộng tuyến. 
    - Dữ liệu đã được normalization và/hoặc standardization. 

## Các bước phân tích nào sẽ được áp dụng
- MICE imputation.
- Mô tả đặc điểm dịch tễ học cơ bản của dân số nghiên cứu. 
- Thống kê phân tích tương quan giữa các nhóm bằng những mô hình đơn giản: Chi2, Fisher, T test.
- Generalized Linear Model. 
- Exposures correlation.
- Principal Component Analysis. 
- Clustering Analysis.
- ExWAS.

Mỗi bước phân tích trên sẽ có những yêu cầu khác nhau về đặc điểm cơ sở dữ liệu. 

## Chuẩn bị dữ liệu trước khi đưa vào MICE imputaion
- Loại bỏ những cột không cần thiết (ngày, id)
- Kiểm tra mức độ thiếu dữ liệu (thiếu > 50% khiến kết quả điền khuyết không đáng tin cậy)
- Mã hóa biến số danh định thành dạng số. Trong môi trường R, thiết lập rõ các biến số danh định là factor hoặc ordered
- Loại bỏ những biến có variation quá thấp.
- Kiểm tra mức độ đa cộng tuyến, xem xét loại bỏ biến có mức độ đa cộng tuyến mạnh

**Những bước không bắt buộc khi chuẩn bị dữ liệu cho MICE imputation**
- Normalization, ví dụ bằng box-cox, log
- Standardization, ví dụ bằng z-score scaling 

**Hậu quả của biến có variation quá thấp**
- Không cung cấp thông tin: Biến này không có sự biến thiên (variation), do đó không thể giải thích sự khác biệt hay dự đoán sự biến thiên của bất kỳ biến nào khác (kể cả trong mô hình MICE hay GLM).
- Gây lỗi tính toán: Trong hồi quy (cốt lõi của GLM và MICE), mô hình sẽ cố gắng chia cho phương sai bằng không, dẫn đến lỗi toán học hoặc mô hình thất bại khi ước lượng hệ số hồi quy.

## Làm sao để nhận định một biến số có phân quá lệch
- Sử dụng Kiểm định Shapiro-Wilk. 
- Skewness Lớn hơn $1$ (hoặc nhỏ hơn $-1$) -> Lệch nặng (Cần xem xét biến đổi).

## Làm sao biết một giá trị ngoại lai là đáng kể 
- không nên loại outlier một cách máy móc vì chúng có thể là tín hiệu sinh học thật (ví dụ: một người tiếp xúc rất cao với PFOS do nghề nghiệp). Nhưng vẫn có trường hợp cần loại.
- **Phạm vi Liên Tứ phân vị (IQR Rule)**: Đây là phương pháp phổ biến nhất và ít bị ảnh hưởng bởi chính ngoại lai hơn so với sử dụng độ lệch chuẩn.
    - Ngưỡng dưới: $Q_1 - 3 \times IQR$
    - Ngưỡng trên: $Q_3 + 3 \times IQR$
    - Bất kỳ quan sát nào nằm ngoài giới hạn này được coi là ngoại lai đáng kể (hoặc ngoại lai cực đoan).
- **Standard Deviation Rule - Z-score**: Phương pháp này hiệu quả nhất khi dữ liệu gần với phân phối chuẩn:
    - Tính Z-score: Tính Z-score (điểm chuẩn hóa) cho mỗi điểm dữ liệu.
    - Ngoại lai đáng kể: Bất kỳ giá trị nào có $|Z| > 3$. Điều này có nghĩa là điểm dữ liệu đó nằm cách giá trị trung bình hơn 3 độ lệch chuẩn.


## Hiện tượng đa cộng tuyến 
Đa cộng tuyến (Multicollinearity) là một hiện tượng thống kê xảy ra trong mô hình hồi quy đa biến, khi hai hay nhiều biến độc lập (biến dự báo/giải thích) có mối tương quan tuyến tính quá mạnh mẽ với nhau. Hiện tượng này vi phạm một trong những giả định cơ bản của mô hình hồi quy tuyến tính cổ điển, đó là các biến độc lập phải độc lập tuyến tính với nhau.

- Cộng tuyến (Collinearity): Xảy ra khi chỉ hai biến độc lập có tương quan mạnh.
- Đa cộng tuyến (Multicollinearity): Là trường hợp tổng quát hơn, xảy ra khi ba biến độc lập trở lên có tương quan mạnh hoặc một biến độc lập có thể được giải thích tốt bằng tổ hợp tuyến tính của các biến độc lập khác.

Khi các biến độc lập tương quan quá mạnh, mô hình hồi quy không thể tách biệt tác động riêng lẻ của từng biến lên biến phụ thuộc. Nó giống như việc cố gắng phân biệt ảnh hưởng của "Lương cơ bản" và "Lương trước thuế" lên "Khả năng chi tiêu" – hai yếu tố này gần như là một.

**Hậu quả của đa cộng tuyến** 
- Hệ số hồi quy ($\hat{\beta}$) trở nên rất nhạy cảm với những thay đổi nhỏ trong dữ liệu (ví dụ: thêm hoặc bớt một vài quan sát).
- Sai số chuẩn (Standard Error) của các hệ số tăng lên đáng kể. Khi sai số chuẩn lớn, khoảng tin cậy (Confidence Interval) mở rộng, khiến ước lượng trở nên kém chính xác.
- Do sai số chuẩn tăng, giá trị kiểm định $t$ giảm, dẫn đến khả năng cao là biến độc lập thực sự có ý nghĩa lại bị kết luận là không có ý nghĩa thống kê (giá trị $p$ lớn).
- Không thể xác định được tác động riêng biệt của từng biến độc lập.
- Mô hình tổng thể có thể giải thích tốt sự biến thiên của biến phụ thuộc ($R^2$ cao), nhưng hầu hết các hệ số hồi quy của biến độc lập lại không có ý nghĩa thống kê.

**Các bước phát hiện và khắc phục**
- Hệ số tương quan: Xem ma trận tương quan giữa các biến độc lập. Hệ số tương quan tuyệt đối lớn hơn $0.8$ (hoặc $0.7$ tùy theo quy tắc ngón tay cái) là một dấu hiệu cảnh báo.
- Hệ số phóng đại phương sai (VIF - Variance Inflation Factor): Đây là phương pháp phổ biến nhất. Quy tắc: Nếu VIF > 5 (hoặc VIF > 10 là nghiêm trọng), có dấu hiệu đa cộng tuyến cần xử lý.


## Yêu cầu về đặc điểm dữ liệu của các hình thức phân tích 
### MICE imputation
- Chỉ có dạng số. 
- Các biến số danh định, dạng số cần được định rõ là factor hoặc ordered. 
- Không có các biến có variation quá thấp. 
- Không có các biến có đa cộng tuyến. 
- Không có các biến không có giá trị tiên đoán cho biến khác. 

### Thống kê mô tả và thống kê phân tích đơn thuần
- Dữ liệu thô. 
- Có thể chấp nhận missing data. 

### Generalized Linear Model
- Với R, các biến danh định có thể để dưới dạng string. 
- Với python, các biến danh định cần chuyển thành dạng số. 
- Các biến số danh định, dạng số cần được định rõ là factor hoặc ordered hoặc categorical. 
- Chọn hàm liên kết phù hợp với phân phối của biến số phụ thuộc. 
- Xử lý đa cộng tuyến. 
- Không yêu cầu normalization. 
- GLM không yêu cầu biến độc lập phải chuẩn hóa. Hệ số hồi quy vẫn có thể ước lượng bình thường. Nên dùng khi:
    - Các biến độc lập có đơn vị và thang đo rất khác nhau (ví dụ: tuổi tính bằng năm, thu nhập tính bằng triệu đồng) → hệ số khó diễn giải.
    - Bạn dùng regularization (Ridge, Lasso, Elastic Net) trong GLM (glmnet) → standardization là bắt buộc để penalty công bằng.
    - Bạn muốn so sánh mức độ ảnh hưởng của các biến (standardized coefficients).
    - Mô hình bị numerical instability (các biến có giá trị quá lớn/nhỏ).

### Exposures correlation
- Hiện chưa rõ nên sử dụng cơ sở dữ liệu nào cho hình thức phân tích này. 
- Do chưa hiểu rõ cơ chế phân tích nền tảng. 

### Principal Component Analysis
- PCA dựa trên phương sai (variance) và hiệp phương sai (covariance).
- Nếu các biến có thang đo khác nhau (ví dụ: chiều cao (cm) vs cân nặng (kg) vs thu nhập (triệu đồng)), biến nào có giá trị lớn hơn sẽ chiếm ưu thế hoàn toàn trong PC1, dù nó không quan trọng hơn về mặt thông tin.
- Không chuẩn hóa → PCA cho kết quả hoàn toàn sai lệch, vô nghĩa.
- Luôn luôn z-score scaling (mean = 0, std = 1) tất cả các biến đầu vào trước khi chạy PCA (trừ trường hợp bạn chắc 100% tất cả biến đã cùng thang đo và cùng đơn vị).
- Box-Cox / Power transform – KHÔNG NÊN dùng cho PCA
    - Box-Cox làm thay đổi phân phối của từng biến riêng lẻ → làm thay đổi hiệp phương sai giữa các biến.
    - PCA quan tâm đến mối quan hệ tuyến tính giữa các biến gốc → transform phi tuyến (Box-Cox, log, sqrt) sẽ bóp méo cấu trúc tương quan → PC không còn phản ánh đúng mối quan hệ thực.
    - Nếu bạn muốn dữ liệu gần chuẩn hơn, hãy dùng Yeo-Johnson (có thể xử lý cả số âm) hoặc để nguyên, vì PCA không yêu cầu phân phối chuẩn của từng biến (chỉ cần mối quan hệ tuyến tính).

### Clustering Analysis.
- Hiện chưa rõ nên sử dụng cơ sở dữ liệu nào cho hình thức phân tích này. 
- Do chưa hiểu rõ cơ chế phân tích nền tảng. 

### ExWAS
- Trong phân tích ExWAS (Exposome-Wide Association Study), đặc biệt với hàm exwas() từ package rexposome (R), việc áp dụng Box-Cox và z-score scaling có quy tắc rất rõ ràng và khác với GLM thông thường hay PCA.
- Exposome thường có phân phối rất lệch (right-skewed), nhiều giá trị dưới ngưỡng phát hiện (LOD).
- Box-Cox/Yeo-Johnson làm phân phối gần chuẩn hơn → giảm false positive/negative.
- Z-score giúp so sánh effect size giữa các chất có đơn vị khác nhau.
- Outcome (biến phụ thuộc) thì không cần normalization và standardization. 
- Covariates (ví dụ: sex, age), không cần làm gì với các biến danh định. Với các biến liên tục như age, nên dùng z-score scaling để quy về cùng thang đo với các biến độc lập chính, thuận tiện cho so sánh và diễn giải kết quả sau này.