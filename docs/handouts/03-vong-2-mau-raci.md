# Vòng 2 · Một dòng RACI (cá nhân · 7 phút)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Quyết định: **"Đổi công thức tính giá cước."** Điền R, A, C hoặc I. Mỗi bên một chữ, kèm một dòng lý do.

R = người làm · A = người chịu trách nhiệm giải trình và ký · C = được hỏi ý kiến trước · I = được báo sau.

| Bên | R, A, C hay I | Vì sao |
|---|---|---|
| Nhóm Định giá | R | Là bộ phận trực tiếp soạn thảo công thức và các hệ số cước theo tuyến trong Bảng giá cước |
| Trưởng khối Vận hành | A | Là người phụ trách khối Vận hành và giữ thẩm quyền phê duyệt cuối cùng cho Bảng giá cước trước khi áp dụng |
| Data Engineering | C | Chịu trách nhiệm nạp Bảng giá cước vào kho dữ liệu mỗi đêm; cần được hỏi ý kiến trước để kiểm tra khả năng tương thích cấu trúc bảng/kiểu dữ liệu và tránh làm hỏng pipeline nạp dữ liệu |
| Đội ứng dụng đặt xe | I | Là bên đọc dữ liệu từ bảng này để hiển thị báo giá cho khách; cần được thông báo sau khi công thức được phê duyệt và nạp thành công (trừ trường hợp đổi công thức đòi hỏi sửa giao diện/logic hiển thị trên app thì mới chuyển thành C) |

**Xong sớm:** ai là A của quyết định "đổi cách tính doanh thu của một kênh" trong bảng doanh thu theo kênh?
