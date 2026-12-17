# Trợ lý tài chính cá nhân hoá (bản thử)

**Bài toán:** khách khó nhận ra khoản chi bất thường và không biết nên điều chỉnh gì.
**Người dùng:** khách hàng cá nhân của ngân hàng số.

## Cách làm
1. Tạo dữ liệu giao dịch giả lập (50 khách, 6 tháng).
2. Phân tích bằng SQL và Pandas.
3. Phát hiện bất thường bằng z-score, đánh giá bằng precision, recall, F1.
4. Dự báo chi tháng tới bằng hồi quy tuyến tính, gợi ý theo luật.
5. Gemini viết lời khuyên (không có API key thì dùng luật).

## Cách chạy
Mở `tro_ly_tai_chinh.ipynb` trong Google Colab, chạy từ trên xuống.

## Giới hạn
Dữ liệu giả lập; ngưỡng được chọn và đánh giá trên cùng bộ dữ liệu; lời khuyên của AI cần người kiểm tra.

*Dự án cá nhân, xây dựng với sự hỗ trợ của trợ lý AI.*
