# Memo Quyết Định · Áp Dụng Google Gemini Cho Đội CSKH Tuyến 1 (Nhóm Cauca)

- **Gửi:** Trưởng nhóm CSKH (Team Lead) & Quản lý CSKH
- **Từ:** Nhóm Cauca (Đoàn Công Hải, Hà Lê Duy, Nguyễn Thiên Bảo)
- **Phạm vi:** Google Gemini bản web trên 3 workflow `W1` (hỏi đáp chính sách), `W2` (tóm tắt chuyển cấp kỹ thuật sang Tier 2), `W3` (soạn phản hồi xin lỗi/khiếu nại mức cơ bản) cho đội CSKH tuyến 1.
- **Tài liệu đối chiếu:** [Dashboard Hành Động v2](dashboard-v2.md)

---

## Quyết định: SỬA quy trình và chạy pilot hẹp có điều kiện (chưa mở rộng toàn đội)

Đây là **đề xuất có điều kiện** (không phải kết quả pilot đã đo) vì hiện tại cả 5 chỉ số `M1`–`M5` đều đang ở trạng thái **`Chưa đo`**. Nhóm đề xuất **chưa mở rộng** Google Gemini web ra toàn đội CSKH tuyến 1, mà ưu tiên đo baseline trong Tuần 1 (**Ngày 7**), sửa cách dùng theo luồng TO-BE có kiểm soát, rồi chỉ chạy **pilot hẹp với 3–5 CSKH tuyến 1** trong 30–60 ngày trước khi quyết định mở rộng hay dừng ở **Ngày 90**.

---

## 1. Triệu chứng và nguyên nhân gốc

Trong quá trình xử lý ticket hằng ngày ở `W1`–`W3`, CSKH tuyến 1 đã được khuyến khích dùng Google Gemini nhưng thường xuyên bỏ qua công cụ để viết tay, hoặc sau khi lấy bản nháp vẫn phải mở lại kho chính sách (KB) và viết lại gần hết trước khi gửi/chuyển cấp.

Từ việc quét 5 vùng, nhóm chốt **2 nguyên nhân gốc**:
- **`A1` (Workflow · `W1`–`W3`):** Gemini bản web tách rời khỏi hệ thống ticket và không có mẫu prompt/ngữ cảnh chuẩn theo từng loại ca. Công sức tự lọc PII, mở 3 tab (Ticket ↔ KB ↔ Gemini) và gõ lại prompt tốn hơn tự viết tay.
- **`A2` (Tin cậy · `W1`–`W3`):** Chưa tách rõ phần AI tạo nháp với phần người phê duyệt, chưa bắt buộc đối chiếu đoạn KB gốc trước khi gửi và chưa có kênh báo/xử lý lỗi lặp. Nhân viên ngại AI trả lời sai nghe hợp lý nên chọn né dùng hoặc tự viết lại toàn bộ.

---

## 2. Bằng chứng hiện có và lý do chọn framework

- **Bằng chứng & hạn chế:** Hiện nhóm mới có bằng chứng từ **rà soát thiết kế quy trình hiện tại** (xác nhận thao tác nhảy 3 hệ thống, thiếu mẫu đầu vào chuẩn, thiếu danh mục ca cấm dùng AI và chưa có checklist đối chiếu KB). Do **chưa có số đo định lượng**, nhóm giữ nguyên trạng thái `Chưa đo` và đặt kế hoạch kiểm chứng trong Tuần 1 (**Ngày 7**): bấm giờ 15–20 ticket hợp lệ (3–5 CSKH, 5 ngày làm việc) để kiểm `A1`, đồng thời QA chấm 15–20 bản nháp AI thô + hỏi nhanh ẩn danh 3–5 CSKH và kiểm tra hạn cập nhật KB để kiểm `A2` (tách riêng giả thuyết về kỹ năng dùng AI và KB lỗi thời).
- **Framework được chọn và tác động lên thiết kế:**
  - **Khung phân công Mollick (`Just Me` / `Delegated` / `Automated`) cho `A1`:** Giúp chốt ranh giới thao tác để bỏ copy-paste thừa — bước lọc phạm vi/PII, chọn bài KB và duyệt gửi giữ là `Just Me`; chỉ giao bước tóm tắt (`W2`) và soạn nháp theo khung (`W1`, `W3`) cho Gemini (`Delegated`); **không bật `Automated`** trong giai đoạn pilot.
  - **Chuỗi kiểm soát tin cậy (Trước – Khi có đầu ra – Sau) cho `A2`:** Buộc thiết kế đủ 3 lớp chặn — *Trước* (chặn ca ngoài phạm vi, xóa PII, chỉ dùng KB còn hạn), *Khi có đầu ra* (buộc trích nguồn hoặc trả `"Không đủ căn cứ"` + rà checklist 3 điểm), *Sau* (QA mẫu tuần + kênh báo lỗi lặp có hạn đóng lỗi).

---

## 3. Can thiệp chính

| Mã | Can thiệp cụ thể | Owner | Điều kiện hoàn thành |
|---|---|---|---|
| **A1** | Ban hành bộ 3 mẫu prompt và khung đầu vào chuẩn (`W1`–`W3`) đặt cạnh macro hiện có, kèm hướng dẫn xóa PII và bảng phân vai người–AI. | `Ops/KB Owner` (soạn); `Trưởng nhóm CSKH` (duyệt & triển khai) | Đủ 3 mẫu prompt, hướng dẫn PII và chạy thử ổn trên 5 ca mẫu/workflow *(đề xuất)*. |
| **A2** | Áp dụng kiểm soát 3 thời điểm, tách tạo nháp (`Delegated`) khỏi duyệt gửi (`Just Me`), buộc trích căn cứ KB, chuẩn bị đường lui thủ công (mẫu tĩnh KB / form 4 mục `W2`) và kênh báo lỗi lặp có hạn sửa 2 ngày làm việc. | `Trưởng nhóm CSKH` (duyệt, QA, xử lý sự cố); `Ops/KB Owner` (KB & PII); `CSKH tuyến 1` (đối chiếu từng ca) | Ban hành đủ danh mục ca cấm đưa lên AI, checklist 3 điểm, câu lệnh trích nguồn và luồng báo/đóng lỗi có owner + SLA. |

---

## 4. Căn cứ quyết định theo chỉ số (`M1`–`M5`) và điều kiện đổi quyết định

Toàn bộ đánh giá trước–sau dùng chung đơn vị quan sát **1 ticket hợp lệ** thuộc `W1`–`W3` (loại trừ ticket trùng, spam và ca ngoài phạm vi) và báo cáo tách riêng từng workflow. Thứ tự ưu tiên khi chỉ số trái chiều là: **`M5` (An toàn/PII) > `M4` (Lỗi sau duyệt) > `M1` (Chất lượng nháp AI thô) > `M2` (Ít phải viết lại) > `M3` (Tốc độ xử lý)**.

- **Điều kiện buộc chuyển sang DỪNG ngay:** `M5 >= 1` (lộ PII, đưa ca ngoài phạm vi lên Gemini web, hoặc sai chính sách/hứa vượt quyền lọt ra khách); HOẶC `M4` tăng `> 2` điểm `%` so với baseline (hoặc `> 8%`) trong 2 tuần liên tiếp; HOẶC đến **Ngày 60** cả 3 workflow đều không cải thiện `M2` và `M3`. Khi dừng, chuyển 100% ca về mẫu tĩnh KB (`W1`, `W3`) / form 4 mục (`W2`); nếu đã lọt sai ra khách thì `Trưởng nhóm CSKH` gửi đính chính trong 2 giờ làm việc *(đề xuất)*.
- **Điều kiện giữ ở mức SỬA / ĐO LẠI (không mở rộng):** Thiếu mẫu baseline ở Ngày 7, tỷ lệ KB cũ quá nhiều, hoặc trong pilot `M5 = 0` nhưng `M1 < 75%`, `M2 < 60%` (tăng `< 20` điểm `%` so với baseline), hoặc `M3` không giảm. Nếu chỉ 1 workflow đạt (ví dụ `W2`), thu hẹp phạm vi giữ lại workflow đó và bỏ phần còn lại. Nếu `M3` nhanh hơn nhưng `M4` tăng (nhanh hơn nhưng làm lại nhiều hơn), lập tức dừng hoặc siết lại checklist, không mở rộng.
- **Điều kiện để TIẾP TỤC PILOT (Ngày 30 → 60):** Có đủ baseline thật Ngày 7, xác nhận đúng `A1`/`A2`, `M5 = 0`, `M4` không tăng, và nhóm pilot 3–5 người vận hành đều 3 chốt kiểm soát.
- **Điều kiện để MỞ RỘNG toàn đội (Ngày 90):** Chỉ mở rộng từng `W#` đạt đồng thời: `M5 = 0` suốt 60 ngày, `M4` giảm `>= 25%` so với baseline (hoặc `<= 3%`), `M1 >= 80%`, `M2 >= 70%`, `M3` giảm `>= 20%` so với baseline *(tất cả ngưỡng là đề xuất, chốt lại sau baseline Ngày 7)*, và đã có SOP + người giữ KB/QA dài hạn.

---

## 5. Việc tiếp theo

| Hạn | Việc cần làm | Người thực hiện | Cách kiểm lại & mốc đổi quyết định |
|---|---|---|---|
| **Ngày 7** (Cuối Tuần 1) | Đo baseline `M1`–`M5` trên 15–20 ticket hợp lệ & 15–20 bản nháp AI thô; hỏi nhanh ẩn danh 3–5 CSKH; rà tỷ lệ bài KB còn hạn 90 ngày. | `Trưởng nhóm CSKH`, `Phụ trách QA`, `Ops/KB Owner` | Bảng số baseline tách riêng `W1`–`W3`. Nếu KB cũ quá nhiều → dừng pilot để dọn KB trước; nếu thiếu mẫu → đo thêm 1 tuần. |
| **Ngày 14** (Cuối Tuần 2) | Chốt lại ngưỡng `M1`–`M5` theo baseline thật; ban hành 3 mẫu prompt, checklist 3 điểm, quy định PII và kênh báo lỗi; chạy thử 5 ca mẫu/workflow. | `Ops/KB Owner`, `Trưởng nhóm CSKH` | 15 ca chạy thử đạt checklist, 0 ca lộ PII trước khi cho nhóm pilot dùng thật. |
| **Ngày 30** | Chạy pilot hẹp 2 tuần đầu với 3–5 CSKH tuyến 1; kiểm tra tuân thủ PII và danh sách lỗi lặp. | `Trưởng nhóm CSKH`, `Phụ trách QA` | Đối chiếu luật Mục 9 dashboard: đủ điều kiện mới sang chặng 31–60 ngày; có `M5 >= 1` thì dừng ngay. |
| **Ngày 60** | Duy trì pilot ổn định, QA chấm 15–20% ca dùng AI (tối thiểu 15 ca/tuần), rà lỗi lặp 2 tuần/lần và gom phản hồi từ `Kỹ thuật tuyến 2`. | `Trưởng nhóm CSKH`, `Phụ trách QA`, `Ops/KB Owner`, `Tier 2` | Báo cáo tuần `M1`–`M5` theo từng `W#`: loại bỏ workflow không hiệu quả hoặc dừng nếu không cải thiện `M2`/`M3`. |
| **Ngày 90** | So sánh trước–sau toàn kỳ 60 ngày, chốt SOP và lịch bảo trì KB/QA, họp duyệt Mở rộng / Thu hẹp / Dừng. | `Trưởng nhóm CSKH`, `Ops/KB Owner`, `Quản lý CSKH` | Biên bản quyết định đối chiếu 5 điều kiện mở rộng ở Mục 9; chỉ mở rộng các `W#` đạt đủ ngưỡng. |

---

## Sử dụng AI

- **Dùng vào việc gì:** Nhóm tự chốt tình huống CSKH tuyến 1, nguyên nhân gốc `A1`/`A2`, khung 5 chỉ số `M1`–`M5`, thứ tự ưu tiên rủi ro và quyết định có điều kiện; sau đó dùng trợ lý AI để rà các trường còn thiếu theo `RUBRIC.md` (như cách xử lý mẫu số bằng 0, tách riêng `Tiếp tục pilot` với `Mở rộng`), kiểm đối chiếu chéo mã `W#`/`A#`/`M#` giữa hai tệp và rút gọn câu chữ cho dễ đọc.
- **Đã giữ và đã sửa gì:** Giữ các gợi ý về bố cục bảng Khối B và câu hỏi phản biện cho trường hợp chỉ số trái chiều (`M3` nhanh hơn nhưng `M4` tăng); tự chỉnh lại toàn bộ ngưỡng thành mức *(đề xuất)* gắn chặt với kế hoạch đo baseline Ngày 7 và loại bỏ các cách diễn đạt dễ gây hiểu nhầm rằng nhóm đã có kết quả pilot.
- **Cách kiểm lại:** Thành viên phụ trách tự đối chiếu từng dòng `A1`/`A2` → `M1`–`M5` → luật Mục 9 → memo theo checklist của `RUBRIC.md` và `RULES.md`, xác nhận không có số liệu bịa đặt hay thông tin định danh khách hàng trước khi bàn giao cho nhóm trưởng rà soát cuối.
