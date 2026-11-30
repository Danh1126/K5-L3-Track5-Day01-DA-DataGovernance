# Vòng 3 · Ca nào thiếu gì? (theo nhóm · 7 phút)

> Ba ca dưới đây là **sự kiện có thật**, tóm tắt từ báo cáo công khai. Nguồn và chi tiết: [ho-so-ca/](../ho-so-ca/).

Với mỗi thẻ, ghi: thiếu **một người, một quy tắc hay một bước kiểm tra**; chuỗi ba bước (lỗi tồn tại → có người thấy → quyết định chính thức) đứt ở đâu; dẫn một chi tiết trong thẻ làm bằng chứng.

**Tàu Mars Climate Orbiter, NASA, 1999.** Phần mềm mặt đất của nhà thầu xuất dữ liệu xung lực theo đơn vị Anh (lbf·s), trong khi đặc tả giao tiếp yêu cầu hệ mét (N·s). Theo báo cáo điều tra, sai lệch đã được nhận thấy từ tháng 4/1999. Những người thấy trao đổi qua email; vấn đề không vào quy trình xử lý bất thường chính thức. Tàu bị mất khi tiến vào quỹ đạo sao Hỏa.

**London Whale, JPMorgan, 2012.** Một mô hình đo rủi ro mới được phê duyệt kèm điều kiện phải xây cơ sở dữ liệu nạp tự động. Mô hình được đưa vào dùng khi điều kiện chưa xong; dữ liệu được nhập tay vào bảng tính có lỗi công thức, và mức rủi ro hiện ra thấp hơn thực tế. Ngân hàng lỗ ít nhất 6,2 tỷ USD.

**Robodebt, Úc, 2015–2019.** Hệ thống tự động tính nợ trợ cấp bằng cách lấy trung bình thu nhập, trong khi luật tính theo thu nhập thực của từng kỳ. Cách tính này chạy nhiều năm trước khi bị dừng. Theo báo cáo Ủy ban Hoàng gia, nhà nước hoàn 746 triệu đô la Úc cho khoảng 381.000 người; tổng nợ bị xóa hoặc giảm là 1,751 tỷ đô la Úc (đã gồm khoản hoàn).

| Ca | Thiếu gì | Chuỗi đứt ở đâu | Bằng chứng trong thẻ |
|---|---|---|---|
| Tàu sao Hỏa | Một quy tắc (quy trình bắt buộc đưa mọi bất thường vào hệ thống xử lý chính thức) và một người (người có thẩm quyền nhận báo cáo và ra quyết định dừng/sửa hệ thống) | Đứt ở bước có người thấy -> quyết định chính thức | "sai lệch đã được nhận thấy từ tháng 4/1999. Những người thấy trao đổi qua email; vấn đề không vào quy trình xử lý bất thường chính thức" |
| London Whale | Một bước kiểm tra (cổng kiểm soát điều kiện tiên quyết — release gate — chặn việc đưa mô hình vào vận hành khi chưa hoàn thành cơ sở dữ liệu tự động) và một người (người ký xác nhận đủ điều kiện trước khi go-live) | Đứt ngay từ bước lỗi tồn tại -> có người thấy (lỗi công thức trên bảng tính nhập tay không bị phát hiện trước khi dùng) và thiếu quyết định chính thức chặn vận hành khi chưa đủ điều kiện | "Một mô hình đo rủi ro mới được phê duyệt kèm điều kiện phải xây cơ sở dữ liệu nạp tự động. Mô hình được đưa vào dùng khi điều kiện chưa xong; dữ liệu được nhập tay vào bảng tính có lỗi công thức" |
| Robodebt | Một quy tắc (quy tắc đối chiếu logic nghiệp vụ của thuật toán với quy định pháp luật trước khi triển khai) và một bước kiểm tra (kiểm toán tuân thủ định kỳ công thức tính nợ tự động) | Đứt ở bước lỗi tồn tại -> có người thấy (sai lệch giữa công thức trung bình thu nhập và luật kéo dài nhiều năm mà không có cơ chế nội bộ phát hiện và dừng lại kịp thời) | "Hệ thống tự động tính nợ trợ cấp bằng cách lấy trung bình thu nhập, trong khi luật tính theo thu nhập thực của từng kỳ. Cách tính này chạy nhiều năm trước khi bị dừng." |
