# 🛡️ Phát hiện URL Lừa đảo (Phishing URL Detection) bằng Học máy và Stacking Ensemble

> **Báo cáo Tiểu luận Học phần Học máy**  
> **Trường Đại học Công nghệ Thông tin và Truyền thông (ICTU) – Khoa Công nghệ Thông tin**

---

## 👥 Thông tin Nhóm thực hiện

- **Tên nhóm:** Nhóm 03
- **Lớp:** KHMT K22A
- **Giảng viên hướng dẫn:** TS. Nguyễn Tuấn Anh
- **Thành viên thực hiện:**
  1. **Nguyễn Văn Minh** – Thiết kế kiến trúc pipeline, trích xuất đặc trưng từ chuỗi URL, chiến lược chia tập theo tên miền chống rò rỉ, huấn luyện mô hình & thực nghiệm ablation.
  2. **Phạm Thị Bích Liên** – Tổng quan bài toán, khảo sát & làm sạch dữ liệu, xây dựng từ điển 20 đặc trưng, trực quan hóa phân bố dữ liệu.
  3. **Nguyễn Văn Chỉnh** – Phân tích dữ liệu khám phá (EDA), biến đổi `SelectiveLog1p` & chuẩn hóa `StandardScaler`, kiểm định chéo, phân tích lỗi & đóng gói kết quả.

---

## 📌 Giới thiệu Đề tài

Lừa đảo trực tuyến (**Phishing**) là một trong những hình thức tấn công phổ biến và nguy hiểm nhất hiện nay. Đường dẫn **URL** chính là điểm tiếp xúc đầu tiên giữa người dùng và trang web giả mạo. Nếu hệ thống có thể phát hiện URL độc hại **chỉ dựa vào chuỗi ký tự URL**, trình duyệt có thể đưa ra cảnh báo ngay trước khi tải trang, giúp tránh độ trễ và rủi ro tiếp xúc với mã độc.

Tuy nhiên, các bộ dữ liệu công khai thường tồn tại hai vấn đề lớn khiến điểm số đánh giá bị "ảo" (lạc quan giả tạo):
1. **Rò rỉ tên miền (Domain Leakage):** Nhiều URL cùng thuộc một tên miền xuất hiện ở cả tập huấn luyện và tập kiểm tra khi chia ngẫu nhiên (lên tới **18,4%** trên PhiUSIIL và **75,6%** trên Mendeley khi chia ngẫu nhiên 80/20).
2. **Lối tắt do cách thu thập dữ liệu (Dataset Collection Shortcuts):** Sự khác biệt hình thức bắt nguồn từ nguồn thu thập chứ không phải bản chất lừa đảo (ví dụ: trong PhiUSIIL, hầu hết URL hợp pháp đều là trang chủ `https://www...` không có đường dẫn `path`; trong Mendeley, **99,99%** URL hợp pháp bắt đầu bằng `https://` trong khi tỉ lệ này ở URL phishing chỉ là **6,21%**).

**Mục tiêu của dự án:**
- Xây dựng quy trình học máy 11 bước chặt chẽ, hạn chế rò rỉ bằng cách chia theo tên miền đăng ký, với mục tiêu `0%` tên miền giao nhau giữa Train / Validation / Test.
- Thiết kế 3 bộ đặc trưng (`full`, `no_scheme`, `host_only`) để khảo sát mức độ nhạy của hiệu năng đối với việc loại bỏ các thành phần URL có nguy cơ tạo lối tắt thu thập.
- Huấn luyện và so sánh 5 mô hình đơn (**Logistic Regression**, **Random Forest**, **XGBoost**, **Linear SVM**, **Complement Naive Bayes**) cùng mô hình kết hợp **Stacking Ensemble**, đối chiếu với 2 mô hình cơ sở (**Majority**, **Decision Stump**).

---

## 📂 Cấu trúc Kho lưu trữ

```text
├── Bao cao mon Hoc may.pdf                 # Báo cáo tiểu luận hoàn chỉnh (bản PDF)
├── Bao cao mon Hoc may.tex                 # Mã nguồn LaTeX của báo cáo tiểu luận
├── Bộ data PhiUSILL.ipynb                  # Notebook thực nghiệm quy trình 11 bước trên bộ dữ liệu PhiUSIIL
├── Bộ data Mendeley Phishing URL.ipynb     # Notebook thực nghiệm quy trình 11 bước trên bộ dữ liệu Mendeley
└── README.md                               # Tài liệu giới thiệu và hướng dẫn dự án
```

---

## 📊 Bộ dữ liệu Sử dụng

Dự án tiến hành thực nghiệm độc lập và đối chiếu trên 2 bộ dữ liệu công khai quy mô lớn:

| Chỉ tiêu | Bộ dữ liệu PhiUSIIL (Chính) | Bộ dữ liệu Mendeley Phishing URL |
| :--- | :---: | :---: |
| **Nguồn công bố** | UCI ML Repository (ID 967) – CC BY 4.0 | Mendeley Data (`10.17632/vfszbj9b36.1`) – CC BY 4.0 |
| **Số URL ban đầu** | 235.795 URL (56 cột, chỉ giữ cột `URL` & `label`) | 450.176 URL (`URL dataset.csv`, 2 cột `url` & `type`) |
| **Số URL bị loại khi làm sạch** | 425 (URL trùng lặp) | 567 (URL không hợp lệ / lỗi cú pháp) |
| **Số URL sau làm sạch** | **235.370 URL** | **449.609 URL** |
| **Số tên miền đăng ký** | 197.709 tên miền | 140.237 tên miền |
| **Số URL trung bình / tên miền** | 1,19 | 3,21 |
| **Tỉ lệ lớp Phishing (lớp dương)** | **42,71%** (Tỉ lệ lệch lớp `1,34 : 1`) | **23,11%** (Tỉ lệ lệch lớp `3,31 : 1`) |
| **Chia tập theo tên miền (70/15/15)** | Train: 165.320 \| Val: 34.891 \| Test: 35.159 | Train: 315.162 \| Val: 64.138 \| Test: 70.309 |

---

## 🧬 Trích xuất Đặc trưng & 3 Bộ Đặc trưng Đối chứng

Từ mỗi chuỗi URL, nhóm trích xuất **20 đặc trưng số** thuộc 5 nhóm:
- **Độ dài (4):** `url_length`, `hostname_length`, `path_length`, `query_length`
- **Ký tự & Độ ngẫu nhiên (9):** `num_dots`, `num_hyphens`, `num_underscores`, `num_slashes`, `num_digits`, `digit_ratio`, `letter_ratio`, `num_special_chars`, `url_entropy` (Entropy Shannon)
- **Tên miền (3):** `has_ip_host`, `num_subdomains`, `tld_length` (tách theo *Public Suffix List* bằng `tldextract`)
- **Giao thức & Cấu trúc (3):** `is_https`, `has_at_symbol`, `num_query_params`
- **Từ vựng nghi ngờ (1):** `num_suspicious_words` (`login`, `signin`, `verify`, `secure`, `account`, `update`, `bank`, `confirm`, `password`, `paypal`, `webscr`)

Để kiểm chứng ảnh hưởng của lối tắt thu thập dữ liệu, các đặc trưng và chuỗi ký tự được tổ chức thành **3 bộ**:
1. **`full` (20 đặc trưng / URL gốc):** Giữ nguyên toàn bộ thông tin URL. Dùng làm mốc tham chiếu; kết quả có thể chịu ảnh hưởng của sai lệch thu thập.
2. **`no_scheme` (19 đặc trưng / URL đã bỏ scheme & `www.`):** Loại bỏ giao thức (`http://`, `https://`), tiền tố `www.` và dấu `/` cuối URL, đồng thời bỏ đặc trưng `is_https`.
3. **`host_only` (10 đặc trưng / chỉ dùng `hostname`):** Chỉ giữ lại phần `hostname` đã bỏ `www.`. Đây là **bộ đặc trưng chính** để đánh giá khả năng phân loại trên tên miền chưa gặp khi giảm phụ thuộc vào các lối tắt đã nhận diện.

---

## ⚙️ Quy trình Thực nghiệm 11 Bước & Hệ thống Mô hình

### Quy trình 11 bước thống nhất
`Bước 0: Cấu hình` ➔ `Bước 1: Thu thập dữ liệu` ➔ `Bước 2: Trích xuất đặc trưng` ➔ `Bước 3: Tiền xử lý & Chia dữ liệu theo tên miền` ➔ `Bước 4: Huấn luyện LR, RF, XGBoost` ➔ `Bước 5: Huấn luyện SVM, NB & Stacking Ensemble` ➔ `Bước 6: Đánh giá trên tập Test` ➔ `Bước 7: Mô hình cơ sở & Pipeline thống nhất` ➔ `Bước 8: Kiểm định chéo 5-Fold theo tên miền` ➔ `Bước 9: So sánh với mô hình cơ sở` ➔ `Bước 10: Phân tích quá khớp & Phân tích lỗi dự đoán`.

### Các mô hình được xây dựng
- **Mô hình cơ sở (Baselines):**
  - `Majority`: Luôn dự đoán lớp đa số (Hợp pháp).
  - `Decision Stump`: Cây quyết định 1 tầng (`max_depth = 1`, `class_weight = 'balanced'`).
- **Mô hình đơn học trên đặc trưng thủ công:**
  - `Logistic Regression`: Pipeline gồm `SelectiveLog1p` (biến đổi $\ln(1+x)$ cho các cột đếm có độ lệch `skew > 2`) ➔ `StandardScaler` ➔ `LogisticRegression(class_weight='balanced')` tối ưu `C` qua 5-fold Group CV.
  - `Random Forest`: 300 cây, `max_features='sqrt'`, `min_samples_leaf=2`, `class_weight='balanced_subsample'`.
  - `XGBoost`: `tree_method='hist'` (cấu hình GPU phụ thuộc phiên bản XGBoost), `learning_rate=0.05`, `max_depth=8`, `subsample=0.8`, `colsample_bytree=0.8`, kèm `early_stopping_rounds=50` trên 10% tập Train tách theo tên miền.
- **Mô hình đơn học trực tiếp trên chuỗi ký tự:**
  - `Linear SVM`: Vector hóa TF-IDF n-gram ký tự độ dài `1–5` (tối đa 200.000 đặc trưng, `sublinear_tf=True`) + `LinearSVC(C=1, class_weight='balanced')` hiệu chỉnh xác suất bằng Platt Scaling (`CalibratedClassifierCV`).
  - `Complement Naive Bayes`: `CountVectorizer` bigram ký tự + `ComplementNB(alpha=1.0)`.
- **Mô hình kết hợp (`Stacking Ensemble` - Holdout Stacking / Blending):**
  - Kết hợp xác suất đã biến đổi sang thang **logit** của 4 mô hình thành phần (`Random Forest`, `XGBoost`, `Linear SVM`, `Complement NB`) bằng bộ kết hợp cấp hai (Meta-learner) là `LogisticRegression(C=1)` học trên tập **Validation**.

---

## 📈 Kết quả Thực nghiệm Nổi bật

### 1. Kết quả trên tập Test ở bộ đặc trưng chính (`host_only`, ngưỡng mặc định 0,5)

Các chỉ số dưới đây được giữ nguyên từ báo cáo thực nghiệm ban đầu. Dòng ngưỡng 0,716 là thực nghiệm bổ sung, không thuộc so sánh cùng ngưỡng 0,5. Dấu — biểu thị chỉ số chưa được cung cấp.

| Bộ dữ liệu | Mô hình | Precision | Recall | F1-score | MCC | FPR | FNR | ROC-AUC | AP |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **PhiUSIIL** | Decision Stump *(Baseline)* | — | — | 0,6456 | 0,4466 | — | — | — | — |
| | Logistic Regression | 0,8141 | 0,6415 | 0,7176 | 0,5603 | 0,1070 | 0,3585 | 0,7947 | 0,8176 |
| | Random Forest | 0,8560 | 0,6439 | 0,7349 | 0,5991 | 0,0791 | 0,3561 | 0,8372 | 0,8497 |
| | XGBoost | 0,8640 | 0,6501 | 0,7420 | 0,6104 | 0,0748 | 0,3499 | 0,8444 | 0,8571 |
| | Complement NB | 0,8323 | 0,5692 | 0,6761 | 0,5291 | 0,0838 | 0,4308 | 0,8173 | 0,8214 |
| | Linear SVM | **0,8908** | 0,7308 | 0,8029 | 0,6907 | **0,0655** | 0,2692 | 0,9075 | 0,9113 |
| | **Stacking Ensemble** | 0,8741 | **0,7785** | **0,8235** | **0,7103** | 0,0820 | **0,2215** | **0,9111** | **0,9167** |
| **Mendeley** | Decision Stump *(Baseline)* | — | — | 0,3472 | 0,3121 | — | — | — | — |
| | Logistic Regression | 0,4649 | 0,5440 | 0,5014 | 0,3407 | 0,1849 | 0,4560 | 0,7455 | 0,5100 |
| | Random Forest | 0,4313 | 0,5764 | 0,4934 | 0,3208 | 0,2245 | 0,4236 | 0,7561 | 0,5550 |
| | XGBoost | 0,4651 | 0,5701 | 0,5123 | 0,3520 | 0,1936 | 0,4299 | 0,7679 | 0,5815 |
| | Complement NB | 0,4187 | 0,6994 | 0,5239 | 0,3566 | 0,2867 | 0,3006 | 0,7607 | 0,5839 |
| | Linear SVM | **0,7401** | 0,5447 | 0,6275 | **0,5481** | **0,0565** | 0,4553 | 0,8742 | 0,7544 |
| | **Stacking Ensemble** *(ngưỡng 0,5)* | 0,5236 | **0,8159** | **0,6379** | 0,5231 | 0,2192 | **0,1841** | **0,8907** | **0,7813** |
| | **Stacking Ensemble** *(ngưỡng Val 0,716)* | — | — | **0,6832** | — | 0,0882 | 0,3262 | **0,8907** | **0,7813** |

### 2. Thực nghiệm đối chứng đặc trưng (F1-score trên Test)

| Bộ dữ liệu | Mô hình | Bộ `full` | Bộ `no_scheme` | Bộ `host_only` | Mức giảm (`full` ➔ `host_only`) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **PhiUSIIL** | **Stacking Ensemble** | 0,9977 | 0,8689 | **0,8235** | `-0,1742` |
| | **Linear SVM** | 0,9973 | 0,8626 | **0,8029** | `-0,1944` |
| **Mendeley** | **Stacking Ensemble** | 0,9955 | 0,8769 *(0,9213 ở ngưỡng Val)* | **0,6379** *(0,6832 ở ngưỡng Val)* | `-0,3576` |
| | **Linear SVM** | 0,9954 | 0,9084 | **0,6275** | `-0,3679` |

> 💡 **Phát hiện quan trọng:**
> - Trên bộ `full`, chỉ một cây quyết định 1 tầng (`Decision Stump`) với luật duy nhất `is_https <= 0.5` đã đạt **F1 = 0,9772** trên Mendeley; và luật `num_slashes <= 2.5` đạt **Precision = 1,0000** trên PhiUSIIL. Đây là bằng chứng cho thấy các dấu hiệu cấu trúc đơn giản có khả năng phân biệt nhãn rất mạnh trong các bộ dữ liệu này; điểm F1 trên 0,99 cần được diễn giải thận trọng.
> - Khi giới hạn đầu vào ở `host_only`, **Stacking Ensemble** đạt F1 Test cao nhất trong các mô hình được báo cáo tại ngưỡng 0,5; kết quả F1 kiểm định chéo 5-fold được báo cáo là (`0,8305 ± 0,0293` trên PhiUSIIL và `0,6259 ± 0,0685` trên Mendeley).

---

## Phân tích và thảo luận kết quả

### So sánh mô hình tại cùng ngưỡng 0,5

| Bộ dữ liệu | Linear SVM F1 | Stacking F1 | Chênh lệch F1 (điểm phần trăm) | CV F1 của Stacking (mean ± SD) |
|---|---:|---:|---:|---:|
| PhiUSIIL | 0,8029 | 0,8235 | +2,06 | 0,8305 ± 0,0293 |
| Mendeley | 0,6275 | 0,6379 | +1,04 | 0,6259 ± 0,0685 |

Stacking cải thiện F1 trên cả hai bộ dữ liệu, nhưng chưa có kiểm định thống kê để kết luận mức cải thiện có ý nghĩa. Trên Mendeley, Linear SVM có Precision cao hơn (0,7401 so với 0,5236), MCC cao hơn (0,5481 so với 0,5231) và FPR thấp hơn (0,0565 so với 0,2192). Vì vậy, lựa chọn mô hình cần phụ thuộc mục tiêu sử dụng, không chỉ F1.

CV và Test F1 tương đối gần nhau; tuy nhiên độ lệch chuẩn trên Mendeley lớn hơn khoảng 2,34 lần PhiUSIIL. Chưa đủ căn cứ kết luận không có quá khớp nếu thiếu kết quả Train, từng fold và learning curve.

### Ảnh hưởng của ngưỡng phân loại trên Mendeley (`host_only`)

| Chỉ số | Ngưỡng 0,5 | Ngưỡng 0,716 |
|---|---:|---:|
| F1 | 0,6379 | 0,6832 |
| FPR | 0,2192 | 0,0882 |
| FNR | 0,1841 | 0,3262 |
| Recall | 0,8159 | 0,6738 |

Recall tại ngưỡng 0,716 được suy ra từ `1 - FNR`. F1 tăng 4,53 điểm phần trăm và FPR giảm 13,10 điểm phần trăm, nhưng FNR tăng 14,21 điểm phần trăm. Ngưỡng phù hợp cần cân nhắc chi phí bỏ sót phishing và cảnh báo nhầm. Cần xác minh ngưỡng được chọn mà không sử dụng Test; nếu Validation đồng thời dùng để fit meta-learner, nên dùng tập riêng hoặc dự đoán ngoài fold để chọn ngưỡng.

### Diễn giải thực nghiệm đối chứng

F1 của Stacking giảm 17,42 điểm phần trăm trên PhiUSIIL và 35,76 điểm phần trăm trên Mendeley khi chuyển từ `full` sang `host_only` tại ngưỡng 0,5. Mức giảm này phản ánh ảnh hưởng tổng hợp của thay đổi biểu diễn đầu vào, không phải phép đo chính xác phần hiệu năng do lối tắt. Path và query có thể chứa tín hiệu phishing hữu ích; hostname cũng có thể mang sai lệch nguồn thu thập (TLD, độ dài, tên miền phụ). Do đó `host_only` không đồng nghĩa với loại bỏ toàn bộ sai lệch dữ liệu.

## Giới hạn và kế hoạch kiểm chứng bổ sung

Hai bộ dữ liệu hiện được đánh giá độc lập. Chưa có kết quả cross-dataset trong README này, nên chưa thể khẳng định khả năng tổng quát hóa giữa các nguồn dữ liệu hoặc trong môi trường triển khai thực tế.

### Checklist kiểm chứng (chưa xác nhận bằng mã nguồn trong lần rà soát README)

- [ ] Kiểm tra URL trùng sau chuẩn hóa, nhãn mâu thuẫn và quy ước lớp dương phishing trên cả hai bộ dữ liệu.
- [ ] Xuất số lượng tên miền giao nhau từng cặp Train/Validation/Test, kể cả các fold và tập early stopping; kiểm tra phân bố nhãn từng tập.
- [ ] Xác minh `SelectiveLog1p`, `StandardScaler`, TF-IDF và CountVectorizer chỉ fit trên dữ liệu huấn luyện tương ứng của mỗi fold.
- [ ] Kiểm tra SVM calibration sử dụng các fold tách theo tên miền; không dùng Test để hiệu chỉnh xác suất, huấn luyện meta-learner hoặc chọn ngưỡng.
- [ ] Xác minh toàn bộ pipeline, bao gồm tầng kết hợp, được huấn luyện lại bên trong từng fold CV; giữ Test độc lập.
- [ ] Thực nghiệm cross-dataset hai chiều: PhiUSIIL → Mendeley và Mendeley → PhiUSIIL; thống nhất nhãn, loại tên miền giao nhau với dữ liệu huấn luyện và không tinh chỉnh trên tập đích.
- [ ] So sánh Holdout Stacking (Blending) với OOF Stacking, Soft Voting và Linear SVM; loại bỏ từng mô hình thành phần để đánh giá đóng góp.
- [ ] Báo cáo khoảng tin cậy hoặc bootstrap theo nhóm tên miền, kết quả từng fold và phân tích lỗi FP/FN.
- [ ] Đo thời gian suy luận, tài nguyên sử dụng; cố định phiên bản thư viện, dữ liệu, Public Suffix List và seed để hỗ trợ tái lập.

## Kết luận

Đóng góp chính của đề tài là quy trình đánh giá theo nhóm tên miền, thực nghiệm đối chứng ba biểu diễn URL và so sánh mô hình đơn với Holdout Stacking trên hai bộ dữ liệu. Kết quả được báo cáo cho thấy Stacking đạt F1 cao nhất tại ngưỡng 0,5 trên `host_only` (0,8235 và 0,6379), trong khi Linear SVM là đối chứng cạnh tranh, đặc biệt về cảnh báo nhầm trên Mendeley. Các kết quả `full` gần 1,0 cần được xem xét trong bối cảnh sai lệch thu thập. Khả năng tổng quát hóa ngoài nguồn dữ liệu và mức độ an toàn khi triển khai vẫn cần kiểm chứng bổ sung.

---

## 🚀 Hướng dẫn Cài đặt và Chạy lại Thực nghiệm

### 1. Chạy trên Kaggle (Môi trường chạy được khuyến nghị)
Hai notebook được thiết kế để chạy trực tiếp trên **Kaggle** với GPU **Tesla T4**:
1. Tải lên notebook `Bộ data PhiUSILL.ipynb` hoặc `Bộ data Mendeley Phishing URL.ipynb`.
2. Gắn bộ dữ liệu đầu vào vào mục **Input**:
   - Với notebook PhiUSIIL: thêm dataset chứa tệp `PhiUSIIL_Phishing_URL_Dataset.csv`.
   - Với notebook Mendeley: thêm dataset chứa tệp `URL dataset.csv`.
3. Trong phần **Settings** của Kaggle Notebook:
   - Chọn **Accelerator:** `GPU T4 x2` (hoặc `GPU T4`).
   - Bật **Internet:** `On` (để cài đặt thư viện `tldextract`).
4. Nhấn **Run All** để chạy toàn bộ quy trình từ Bước 0 đến Bước 10 (`random_state = 42`).

### 2. Chạy trên máy cá nhân (Local Environment)
Nếu chạy trên máy cục bộ, hãy cài đặt Python 3.10+ cùng các thư viện cần thiết (cần kiểm tra tương thích phiên bản và cấu hình CPU/GPU):

```bash
pip install numpy pandas scikit-learn xgboost matplotlib seaborn tldextract joblib
```

Sau khi chạy hoàn tất, notebook sẽ tự động xuất toàn bộ mô hình và kết quả ra thư mục làm việc:
- `split_70_15_15.npz`: Chỉ số phân chia tập Train / Validation / Test / Early-stopping theo tên miền.
- `model_lr_{bộ}.joblib`, `model_rf_{bộ}.joblib`, `model_xgb_{bộ}.json`, `model_svm_{bộ}.joblib`, `model_nb_{bộ}.joblib`, `model_stacking_meta_{bộ}.joblib`: Các mô hình đã huấn luyện cho từng bộ đặc trưng (`host_only`, `no_scheme`, `full`).
- `predictions.npz`: Xác suất dự đoán trên tập Validation và Test.
- `test_results.csv`, `test_results_val_threshold.csv`, `test_results_with_baseline.csv`: Các bảng chỉ số đánh giá trên tập Test.
- `cv_scores_by_fold.csv`, `cv_mean_std.csv`, `train_vs_cv.csv`: Kết quả kiểm định chéo 5-fold và phân tích quá khớp.
- `figures/`: Toàn bộ biểu đồ trực quan hóa EDA, Validation/Learning Curve, Ma trận nhầm lẫn, đường ROC, Precision–Recall và Phân tích lỗi.

### 3. Biên dịch Báo cáo LaTeX
Tệp `Bao cao mon Hoc may.tex` được soạn thảo chuẩn định dạng XeLaTeX tiếng Việt. Để biên dịch sang PDF:
- Trên **Overleaf**: Tải lên tệp `Bao cao mon Hoc may.tex` (cùng thư mục ảnh `img/`), vào **Menu ➔ Compiler ➔ chọn XeLaTeX** rồi nhấn **Recompile**.


> **Lưu ý tái lập:** Seed cố định không bảo đảm kết quả giống tuyệt đối giữa các phiên bản thư viện, GPU và môi trường chạy. Danh sách đầu ra và số liệu trong tài liệu được kế thừa từ README ban đầu; chưa được xác minh bằng việc chạy lại notebook trong lần chỉnh sửa này.
