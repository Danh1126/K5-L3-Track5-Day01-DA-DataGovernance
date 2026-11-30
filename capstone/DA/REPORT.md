# Báo cáo nhóm · Mổ xẻ một sự cố

Chép tệp này thành `capstone/DA/REPORT.md` rồi thay mọi dấu "…" bằng nội dung của nhóm. Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** DA
- **Thành viên:** Nguyễn Khánh Duy, Nguyễn Duy Anh
- **Ca được giao:** london-whale-jpmorgan-2012

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** Sự cố xảy ra vì không ai ban hành và cưỡng chế quyết định "chặn triển khai" (hard gate) buộc hoàn thành cơ sở dữ liệu nạp tự động trước khi đưa mô hình đo rủi ro VaR mới vào sử dụng chính thức, khiến dữ liệu bị nhập tay vào bảng tính chứa lỗi công thức và che giấu mức độ rủi ro thực tế.
- **Con số đáng chú ý nhất:** Thiệt hại giao dịch trực tiếp lên tới **ít nhất 6,2 tỷ USD** (kèm khoảng 13 tháng từ lúc bắt đầu phê duyệt/triển khai mô hình lỗi đầu năm 2012 đến khi Thượng viện Mỹ công bố báo cáo điều trần ngày 15/03/2013; độ trễ phát hiện nội bộ kéo dài 101 ngày, tương đương ~3,5 tháng từ 30/01/2012 đến 10/05/2012).
- **Đề nghị:** **Giám đốc Quản trị Rủi ro (Chief Risk Officer - CRO)** phê duyệt và áp dụng kiểm soát cổng chặn tự động (Deployment Gate) đối với mọi mô hình rủi ro mới/cập nhật, hoàn thành trước ngày **15/12/2026**.

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó. *(Khoảng cách từ khi mô hình VaR mới áp dụng vào ngày 30/01/2012 đến khi JPMorgan công bố lỗ và thu hồi mô hình vào ngày 10/05/2012 là **101 ngày (~3,5 tháng)**).*

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| 30/01/2012 | **Lỗi bắt đầu:** Mô hình VaR mới của bộ phận CIO (Chief Investment Office) được phê duyệt có điều kiện (phải xây dựng cơ sở dữ liệu nạp tự động), nhưng được đưa vào vận hành thực tế khi hạ tầng chưa xong; nhân viên phải copy-paste dữ liệu thủ công qua nhiều bảng tính Excel có lỗi công thức (chia cho tổng thay vì trung bình), làm giảm một nửa chỉ số VaR hiển thị. | Trưởng bộ phận Quản trị Rủi ro Mô hình (Head of Model Risk Group), Trưởng nhóm Định lượng (Quantitative Research Lead) & Chuyên viên phân tích rủi ro CIO (CIO Risk Analyst) | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), tr. 6, 152, 168–172 |
| Tháng 01 – 03/2012 | Danh mục tín dụng tổng hợp (Synthetic Credit Portfolio - SCP) liên tục vượt hạn mức rủi ro nhưng chỉ số VaR bị bóp méo thấp giả tạo; thay vì giảm vị thế, bộ phận CIO nâng hạn mức và thay đổi phương pháp đo lường (mô hình VaR mới) để tiếp tục mở rộng vị thế giao dịch. | Giám đốc Đầu tư (Chief Investment Officer - CIO) & Giám đốc Rủi ro bộ phận CIO (CIO Chief Risk Officer) | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), tr. 5–6, 150–155 |
| Tháng 04/2012 | Truyền thông tài chính (Bloomberg, Wall Street Journal) đưa tin về các giao dịch khổng lồ bất thường của "Cá voi London" (London Whale) làm biến động thị trường phái sinh tín dụng; nội bộ ngân hàng bắt đầu rà soát lại định giá và mô hình. | Phóng viên tài chính, Giám đốc Điều hành (CEO) & Giám đốc Quản trị Rủi ro Tập đoàn (CRO) | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), tr. 7, 175–180 |
| 10/05/2012 | **Được phát hiện & công bố:** JPMorgan Chase chính thức thừa nhận khoản lỗ giao dịch 2 tỷ USD (sau đó tăng lên ít nhất 6,2 tỷ USD), xác nhận mô hình VaR mới có lỗi nghiêm trọng trong tính toán bảng tính và thu hồi mô hình này để quay lại mô hình cũ. | Giám đốc Điều hành (CEO), Giám đốc Quản trị Rủi ro Tập đoàn (CRO) & Trưởng ban Rà soát đặc biệt (Task Force Lead) | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), tr. 7, 172, 184–186 |
| 15/03/2013 | **Được xử lý / Tổng kết điều tra:** Tiểu ban Điều tra Thường trực Thượng viện Mỹ công bố báo cáo điều tra toàn diện và tổ chức phiên điều trần công khai về các sai phạm quản trị rủi ro và kiểm soát nội bộ của JPMorgan Chase. | Chủ tịch và Thành viên Tiểu ban Điều tra Thường trực Thượng viện Mỹ (U.S. Senate Permanent Subcommittee on Investigations) | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), tr. 1–10 (Tóm tắt điều hành) |

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | JPMorgan Chase chịu khoản lỗ giao dịch ít nhất 6,2 tỷ USD do đưa mô hình đo rủi ro VaR mới vào sử dụng chính thức khi điều kiện tự động hóa dữ liệu chưa hoàn tất, dẫn đến việc nhập liệu thủ công qua bảng tính Excel bị sai công thức và che giấu mức độ rủi ro thực tế của danh mục phái sinh tín dụng. | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), 15/03/2013, tr. 6, 168–172 |
| 2 | Lỗi gì tồn tại? | Gồm 2 lớp lỗi: **(1) Lỗi quy trình/kiểm soát:** Phê duyệt có điều kiện nhưng không có cơ chế khóa kỹ thuật, cho phép vận hành thực tế (production) trên quy trình thủ công tạm thời; **(2) Lỗi kỹ thuật/công thức:** Khi copy-paste dữ liệu giữa các bảng tính Excel, công thức tính biến động (volatility) bị chia cho *tổng* của hai mức giá thay vì *trung bình* của chúng, làm chỉ số VaR bị chia đôi một cách giả tạo. | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), 15/03/2013, tr. 6, 170–172 |
| 3 | Ai đã thấy, khi nào? | Trưởng bộ phận Quản trị Rủi ro Mô hình (Head of Model Risk Group) và Trưởng nhóm Định lượng (Quantitative Research Lead) đã biết việc thiếu hạ tầng dữ liệu tự động ngay thời điểm phê duyệt có điều kiện (tháng 01/2012) nhưng vẫn cho phép chạy tay; đến cuối tháng 04 – đầu tháng 05/2012, Trưởng ban Rà soát đặc biệt (Task Force Lead) mới phát hiện lỗi công thức bảng tính sau khi thị trường và truyền thông phát hiện biến động bất thường của danh mục SCP. | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), 15/03/2013, tr. 168–172, 184 |
| 4 | Quyết định nào đã không được ra? | Không có quyết định **đình chỉ triển khai (No-Go / Hold)** mô hình VaR mới cho đến khi cơ sở dữ liệu nạp tự động hoàn thành và vượt qua kiểm thử đối soát (UAT); đồng thời không có quyết định **đóng băng hạn mức giao dịch** khi các chỉ báo rủi ro cũ liên tục phát tín hiệu vượt ngưỡng. | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), 15/03/2013, tr. 5–6, 150–155, 168 |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | Vai trò **Data / Model Owner** — cụ thể là **Giám đốc Quản trị Rủi ro Tập đoàn (Chief Risk Officer - CRO)**. *Lý do:* CRO là chủ sở hữu cao nhất đối với khung quản trị rủi ro và tính toàn vẹn của chỉ số đo lường rủi ro toàn ngân hàng; chỉ CRO mới có đủ thẩm quyền độc lập với bộ phận kinh doanh (CIO) để ra quyết định từ chối nghiệm thu mô hình chưa đạt điều kiện hạ tầng và giữ nguyên hạn mức rủi ro. | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), 15/03/2013, tr. 6, 148–152 |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Gần nhất với kiểu hỏng **Thao tác thủ công & Bỏ qua kiểm soát (Manual Workaround / Control Bypass)** kết hợp **Lỗi biến đổi dữ liệu (Data Transformation / Formula Error)**. *Dấu hiệu đo được từ trước:* (1) Sự sụt giảm đột ngột ~50% của chỉ số VaR ngay ngày chuyển đổi mô hình (30/01/2012) trong khi quy mô vị thế danh mục không giảm; (2) Tần suất vượt ngưỡng VaR (VaR backtesting exceptions) tăng bất thường; (3) Số lượng bảng tính Excel trung gian phải thao tác thủ công hàng ngày trong quy trình báo cáo rủi ro cấp ngân hàng. | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), 15/03/2013, tr. 168–174 |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | - **Trực tiếp:** Ít nhất **6,2 tỷ USD** lỗ giao dịch thực tế được ghi nhận tại thời điểm điều tra của Thượng viện *(lưu ý: ngoài phạm vi báo cáo tháng 03/2013, ngân hàng còn chịu thêm các án phạt hành chính từ các cơ quan quản lý Mỹ và Anh vào cuối năm 2013)*.<br>- **Làm lại (Rework):** Khoảng **50 – 150 triệu USD** *(giả định chi phí thuê tư vấn độc lập, kiểm toán lại toàn bộ mô hình định giá/VaR, xây dựng lại hệ thống dữ liệu tự động và tái cấu trúc bộ phận CIO trong 12–18 tháng)*.<br>- **Cơ hội bị lỡ:** Khoảng **500 triệu – 1,5 tỷ USD** *(giả định sụt giảm vốn hóa thị trường ngắn hạn ~14 tỷ USD sau công bố lỗ, mất lợi nhuận từ việc phải đóng băng/thu hẹp danh mục đầu tư tự doanh và chi phí cơ hội của ban lãnh đạo trong hơn 1 năm xử lý điều trần)*. | Báo cáo Thượng viện Mỹ (S. Hrg. 113-96), 15/03/2013, tr. 1, 7, 185 |

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Cổng chặn triển khai mô hình bắt buộc tự động hóa (Mandatory Automated Pipeline Deployment Gate) |
| Đặt ở đâu | Quy trình phê duyệt đưa mô hình vào vận hành chính thức (Model Release / Production Deployment Pipeline) tại Bộ phận Quản trị Rủi ro Mô hình. |
| Ngưỡng hoặc điều kiện | **0% thao tác nhập/dán thủ công (copy-paste)** từ nguồn dữ liệu gốc đến đầu vào mô hình; mọi điều kiện kèm theo trong biên bản phê duyệt (Conditional Approval) phải đạt trạng thái *100% Hoàn thành & Nghiệm thu* trước khi cấp quyền chạy Production. |
| Người ký (một chức danh) | Giám đốc Quản trị Rủi ro (Chief Risk Officer - CRO) |
| Tự động thế nào | Hệ thống quản lý vòng đời mô hình (Model Inventory System) khóa cứng trạng thái "Active/Production"; chỉ tự động mở khóa khi nhận đủ chữ ký số nghiệm thu kỹ thuật của bộ phận Data Engineering và phê duyệt cuối cùng của CRO. |
| Bằng chứng để lại | Nhật ký phê duyệt trên hệ thống Model Governance (approval logs), mã nguồn ETL đã kiểm thử (CI/CD test reports) và biên bản nghiệm thu UAT có chữ ký số. |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | **Rất đáng làm.** *Giả định:* Chi phí thiết lập quy trình và cổng khóa tự động là ~50.000 USD + chi phí kiểm tra ~2.000 USD × 20 lần ra mắt/cập nhật mô hình/năm = **90.000 USD/năm**. So với rủi ro thiệt hại thảm họa (xác suất 2%/năm × thiệt hại trung bình 1 tỷ USD = **20.000.000 USD/năm**), chi phí kiểm soát chỉ bằng **0,45%** giá trị rủi ro kỳ vọng. |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm thử chạy song song & Cảnh báo sai lệch chỉ số VaR (Parallel Run & VaR Variance Circuit Breaker) |
| Đặt ở đâu | Hệ thống tính toán và tổng hợp báo cáo rủi ro hàng ngày (Daily Risk Reporting Engine) trước khi gửi số liệu lên Ban điều hành. |
| Ngưỡng hoặc điều kiện | Khi chuyển đổi sang mô hình mới, bắt buộc chạy song song (Parallel Run) với mô hình cũ tối thiểu **30 ngày giao dịch**. Nếu chỉ số VaR giữa hai mô hình chênh lệch **> 15%** trong khi danh mục không thay đổi tương ứng, hệ thống tự động gắn cờ đỏ và tạm giữ số liệu cũ làm chuẩn kiểm soát hạn mức. |
| Người ký (một chức danh) | Trưởng bộ phận Quản trị Rủi ro Mô hình (Head of Model Risk Management) |
| Tự động thế nào | Script đối soát tự động chạy hàng đêm (nightly batch job) so sánh đầu ra của mô hình mới và mô hình cũ; tự động gửi cảnh báo khẩn (alert) và khóa việc nới lỏng hạn mức giao dịch nếu vượt ngưỡng 15%. |
| Bằng chứng để lại | Báo cáo đối soát chạy song song hàng ngày (Daily Parallel Run Reconciliation Logs) và lịch sử cảnh báo chênh lệch trên hệ thống giám sát rủi ro. |
| Đáng làm không | **Rất đáng làm.** *Giả định:* Chi phí viết script đối soát và tích hợp cảnh báo ban đầu là ~10.000 USD + chi phí vận hành/rà soát cảnh báo ~50 USD/ngày × 250 ngày giao dịch/năm = **22.500 USD/năm** (tương đương ~15.000 USD/năm chi phí duy trì từ năm thứ 2 trở đi). So với thiệt hại kỳ vọng tránh được (xác suất xảy ra sai lệch mô hình nghiêm trọng 5%/năm × thiệt hại trung bình nếu không phát hiện sớm 500 triệu USD = **25.000.000 USD/năm**), chi phí kiểm soát chỉ chiếm **0,09%** rủi ro kỳ vọng. |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm soát toàn vẹn công thức & khóa chỉnh sửa bảng tính tính toán rủi ro (EUC Formula Integrity & Hash Verification Check) |
| Đặt ở đâu | Kho lưu trữ tập trung các bảng tính tính toán rủi ro (Central EUC Repository) trước bước đọc dữ liệu vào hệ thống tổng hợp báo cáo VaR hàng ngày. |
| Ngưỡng hoặc điều kiện | 0 sai lệch mã băm (checksum/hash) đối với các ô chứa công thức tính toán (formula cells) so với bản mẫu đã được kiểm toán; 0% tệp Excel được phép đọc vào hệ thống báo cáo nếu nằm ngoài thư mục khóa quyền ghi hoặc chứa công thức bị sửa đổi chưa phê duyệt. |
| Người ký (một chức danh) | Trưởng phòng Kiểm soát Rủi ro Thị trường (Head of Market Risk Control) |
| Tự động thế nào | Hệ thống kiểm soát EUC tự động quét cấu trúc ô công thức (formula audit script) và đối chiếu mã băm SHA-256 của tệp bảng tính mỗi tối trước khi chạy job tổng hợp; nếu phát hiện công thức bị thay đổi (như đổi phép tính trung bình thành tổng) hoặc tệp chưa được khóa quyền ghi, hệ thống tự động từ chối nạp dữ liệu và gửi cảnh báo cho bộ phận Kiểm soát Rủi ro. |
| Bằng chứng để lại | Nhật ký kiểm tra mã băm tệp hàng ngày (Daily EUC Hash & Formula Audit Logs) và lịch sử kiểm soát phiên bản tệp (Version Control Diff History). |
| Đáng làm không | Rất đáng làm. Giả định: Chi phí triển khai công cụ giám sát EUC và viết script kiểm tra mã băm công thức là ~15.000 USD + chi phí rà soát cảnh báo ~40 USD/ngày × 250 ngày giao dịch/năm = 25.000 USD/năm. So với rủi ro thiệt hại kỳ vọng do lỗi công thức thủ công gây ra (xác suất xảy ra lỗi nhập/sửa công thức trên bảng tính vận hành hàng ngày là 10%/năm × thiệt hại trung bình nếu không chặn kịp 300 triệu USD = 30.000.000 USD/năm), chi phí kiểm soát chỉ bằng 0,08% giá trị rủi ro kỳ vọng. |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

Nhóm đề cử **Thẻ 1: Cổng chặn triển khai mô hình bắt buộc tự động hóa (Mandatory Automated Pipeline Deployment Gate)** là giải pháp tối ưu nhất về chi phí nhưng chặn đứng được tận gốc sự cố. Lý do là kiểm soát này chỉ yêu cầu thiết lập một quy tắc quản trị cứng (hard gate) trên hệ thống phê duyệt mô hình hiện có với chi phí rất thấp (~90.000 USD/năm), không đòi hỏi duy trì hạ tầng tính toán song song phức tạp. Nếu cổng chặn này tồn tại vào tháng 01/2012, mô hình VaR mới đã không thể được đưa vào sử dụng khi cơ sở dữ liệu tự động chưa hoàn thành, qua đó loại bỏ hoàn toàn việc nhập tay vào bảng tính Excel và ngăn chặn sai lệch công thức ngay từ đầu.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Ban hành chính sách "Không vận hành thực tế khi chưa hoàn tất hạ tầng dữ liệu tự động" và thiết lập cổng khóa cứng trên hệ thống quản lý mô hình. | Giám đốc Quản trị Rủi ro (CRO) | 15/12/2026 | Cao |
| Rà soát toàn bộ các mô hình rủi ro đang vận hành có sử dụng bảng tính Excel trung gian (EUC) để lập lộ trình tự động hóa hoặc thu hồi. | Giám đốc Quản trị Dữ liệu (CDO) | 30/12/2026 | Cao |
| Thiết lập cơ chế chạy song song bắt buộc 30 ngày và cảnh báo tự động khi chỉ số VaR biến động > 15% giữa các phiên bản mô hình. | Trưởng bộ phận Quản trị Rủi ro Mô hình | 15/01/2027 | Vừa |
