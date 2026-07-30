# Nhận diện Chế độ Thị trường Tài chính bằng Gaussian HMM

## Bài toán
Phân loại thị trường chứng khoán S&P 500 thành các "chế độ" (regime) 
khác nhau — ví dụ Tăng (Bull), Giảm (Bear), Đi ngang (Sideway) — dựa 
trên dữ liệu chuỗi thời gian giá đóng cửa, nhằm phục vụ quản trị rủi ro 
và hỗ trợ ra quyết định đầu tư.

## Dữ liệu
- Nguồn: Yahoo Finance API (chỉ số S&P 500)
- File sử dụng: sp500_clean.xlsx
- Các biến đầu vào (features): `log_return`, `volatility`, `drawdown`

## Phương pháp
1. **Tiền xử lý:** Chuyển đổi cột Date sang datetime, loại bỏ giá trị 
   NaN/Inf, sắp xếp theo thời gian.
2. **Chuẩn hóa:** StandardScaler cho các biến đầu vào trước khi đưa 
   vào mô hình.
3. **Huấn luyện mô hình:** Gaussian HMM (Hidden Markov Model) với 
   3 trạng thái ẩn (K=3), huấn luyện bằng thuật toán **Baum-Welch (EM)**.
4. **Suy luận trạng thái:**
   - **Viterbi**: xác định chuỗi trạng thái (regime) khả dĩ nhất tại 
     mỗi thời điểm.
   - **Forward-Backward**: tính xác suất posterior cho từng trạng thái.
5. **Phân tích kết quả:** Thống kê mô tả theo từng regime (mean, std 
   của log_return, volatility, drawdown) để gán nhãn Bull/Bear/Sideway; 
   trích xuất ma trận chuyển trạng thái (transition matrix).

## Trực quan hóa
- Giá đóng cửa S&P 500 tô màu theo regime theo thời gian
- Xác suất từng regime theo thời gian (Forward-Backward)
- Heatmap ma trận chuyển trạng thái
- Boxplot phân phối log_return theo từng regime

## Công nghệ
Python, hmmlearn (GaussianHMM), scikit-learn (StandardScaler), 
pandas, numpy, matplotlib



Lưu ý: cần đặt file `sp500_clean.xlsx` cùng thư mục với notebook 
trước khi chạy.

## Kết quả chính
- Mô hình phân loại thành công 3 trạng thái thị trường dựa trên đặc 
  trưng thống kê (log_return, volatility, drawdown) khác biệt rõ rệt 
  giữa các regime.
- Ma trận chuyển trạng thái cho thấy xác suất thị trường duy trì hoặc 
  chuyển đổi giữa các chế độ, hỗ trợ đánh giá độ bền vững của xu hướng 
  hiện tại.
