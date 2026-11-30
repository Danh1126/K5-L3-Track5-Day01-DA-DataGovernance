# Vòng 1 · Ai quyết định? (cá nhân, rồi so theo cặp · 7 phút)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Với mỗi thẻ, ghi: **(a)** quyết định nằm trong việc này là gì, **(b)** governance hay management, **(c)** ai nên quyết.

Bài kiểm tra một dòng: *việc này đặt ra điều phải làm, hay thi hành điều đã được đặt ra?*

| # | Thẻ | (a) Quyết định bên trong | (b) G hay M | (c) Ai nên quyết |
|---|---|---|---|---|
| 1 | Data Engineering muốn đổi tên một cột trong bảng giá cước cho thống nhất cách đặt tên trong kho dữ liệu. | Management: Thực thi quá trình chuẩn hóa tên cho đúng với quy tắc đặt tên | M | Data engineering lead |
| 2 | Một đối tác bảo hiểm xin dữ liệu chuyến đi của khách để thiết kế gói bảo hiểm chuyến đi. | Goveernance quyết định chính sách chia sẻ dữ liệu cá nhân của khách hàng cho bên thứ ba, phạm vi dữ liệu được phép cấp và điều kiện/bảo mật đi kèm | G | Data owner |
| 3 | Data Engineering xóa log ứng dụng cũ hơn 2 năm để tiết kiệm dung lượng. Con số 2 năm do chính nhóm này chọn. | Governance đặt ra chính sách thời hạn lưu trữ và quy trình hủy những dữ liệu cũ. Tự ý chọn 2 năm là thay phần G | G | Data owner |
| 4 | Nhóm Định giá muốn huấn luyện lại mô hình gợi ý giá giờ cao điểm bằng dữ liệu chuyến đi 6 tháng gần nhất. | Management thực thi cập nhật trọng số mô hình định kỳ theo quy trình đã được phe duyệt | M | Data science |
| 5 | Nhóm Phân tích kinh doanh muốn công bố dashboard doanh thu theo kênh bản mới cho ban điều hành. | Governance phê duyệt định nghĩa nghiệp vụ chính thức của chỉ số "doanh thu theo kênh" và xác nhận nguồn dữ liệu chuẩn | G | Data owner phía tài chính |
