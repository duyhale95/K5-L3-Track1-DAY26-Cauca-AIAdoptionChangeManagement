# Dashboard Hành Động v2 · Cauca

## 1. Phạm vi

### 1.1. Công cụ AI, nhóm người dùng và mục tiêu công việc

- **Công cụ AI:** **Google Gemini** (giao diện web, chức năng tóm tắt văn bản và soạn nháp phản hồi/tài liệu).
- **Nhóm người dùng chính:** **Nhân viên CSKH tuyến 1 (Tier 1 Support)** xử lý yêu cầu hỗ trợ hằng ngày qua hệ thống ticket.
- **Phân biệt các vai trò liên quan:**
  - *Người dùng trực tiếp:* Nhân viên CSKH tuyến 1.
  - *Người quyết định (phê duyệt quy trình/ngưỡng):* Trưởng nhóm CSKH (Team Lead).
  - *Người chịu trách nhiệm dữ liệu & chính sách:* Phụ trách Vận hành / Tài liệu chính sách (Ops/KB Owner).
  - *Người nhận ca chuyển cấp:* Kỹ thuật tuyến 2 (Tier 2) đối với lỗi kỹ thuật; Trưởng nhóm CSKH đối với khiếu nại/ngoại lệ chính sách.
- **Mục tiêu công việc:** Gửi phản hồi chính xác theo đúng chính sách hiện hành hoặc chuyển ca đầy đủ ngữ cảnh sang tuyến 2 trong thời gian cam kết (SLA), giảm việc phải hỏi đi hỏi lại hoặc làm lại. Một ca được coi là **xong** khi khách hàng nhận được phản hồi đúng chính sách (không phải mở lại vì trả lời sai) hoặc tuyến 2 nhận đủ thông tin để xử lý ngay mà không trả ngược ca.

### 1.2. Các workflow trong phạm vi (`W1`–`W3`)

| Mã & Tên | Điểm bắt đầu | Đầu vào (nguồn được phép) | Các bước chính hiện tại | Đầu ra & điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|
| **W1 · Phản hồi hỏi đáp chính sách & hướng dẫn cơ bản** | Khách hàng gửi ticket hỏi đáp mới; hệ thống gán cho CSKH tuyến 1. | Nội dung ticket (đã bỏ thông tin định danh nếu đưa vào Gemini) + Kho tài liệu chính sách nội bộ (KB). | 1. Đọc ticket → 2. Tra cứu KB thủ công → 3. (Tùy chọn) Copy câu hỏi và đoạn KB sang Gemini để soạn nháp → 4. Chỉnh sửa lại và gửi khách. | Phản hồi gửi cho khách hàng đúng chính sách hiện hành; ticket chuyển trạng thái *Đã trả lời / Đóng*. | Các câu hỏi liên quan đến điều khoản pháp lý đặc thù hoặc thay đổi hợp đồng (chuyển thẳng Pháp chế/Sales). |
| **W2 · Tóm tắt lịch sử để chuyển cấp lỗi kỹ thuật sang tuyến 2** | CSKH tuyến 1 xác định ticket là lỗi kỹ thuật vượt thẩm quyền sau khi trao đổi nhiều lượt. | Chuỗi trao đổi ticket (đã ẩn danh PII) + ảnh/mô tả lỗi khách cung cấp. | 1. Đọc lại toàn bộ chuỗi tin nhắn dài → 2. (Tùy chọn) Dán sang Gemini để tóm tắt → 3. Tự bổ sung bước tái hiện lỗi → 4. Gán ticket sang hàng đợi Tier 2. | Phiếu bàn giao tóm tắt rõ bối cảnh, bước tái hiện, mức độ ưu tiên; Tier 2 tiếp nhận không trả ngược. | Sự cố hệ thống diện rộng (P0/Outage) do đội trực sự cố xử lý theo quy trình khẩn cấp riêng. |
| **W3 · Soạn phản hồi xin lỗi / xử lý khiếu nại mức cơ bản** | Khách hàng phản ánh chậm trễ, trải nghiệm chưa tốt hoặc yêu cầu giải thích trong khung chính sách chuẩn. | Nội dung khiếu nại + lịch sử xử lý ca + mẫu phản hồi chuẩn của bộ phận. | 1. Kiểm tra lịch sử ca → 2. (Tùy chọn) Nhờ Gemini viết nháp giọng văn lịch sự → 3. Sửa lại theo thực tế và chính sách → 4. Gửi Trưởng nhóm duyệt (nếu cần) rồi gửi khách. | Phản hồi đúng giọng văn, không cam kết vượt thẩm quyền; khách xác nhận hoặc ca chuyển đóng. | Khiếu nại yêu cầu bồi thường tài chính, đe dọa truyền thông hoặc pháp lý (chuyển thẳng Trưởng nhóm/Quản lý). |

---

## 2. Triệu chứng và đơn vị quan sát

- **Triệu chứng quan sát được:** Trong quá trình xử lý ticket hằng ngày ở các bước soạn phản hồi (`W1`, `W3`) và tóm tắt chuyển cấp (`W2`), nhân viên CSKH tuyến 1 đã được khuyến khích dùng Google Gemini nhưng thường xuyên bỏ qua công cụ để tự viết tay, hoặc sau khi lấy bản nháp từ Gemini vẫn phải đối chiếu lại kho tài liệu và viết lại gần như toàn bộ trước khi gửi/chuyển cấp.
  - *Trạng thái đo lường:* **Chưa có số đo định lượng** (mới ghi nhận qua quan sát thao tác quy trình). Cần đo baseline trước khi pilot để xác định tỷ lệ ca bỏ qua AI và tỷ lệ bản nháp bị sửa lại quá nửa.
- **Đơn vị quan sát:** **1 ticket hợp lệ** thuộc `W1`, `W2` hoặc `W3` do nhân viên CSKH tuyến 1 tiếp nhận và xử lý trong kỳ quan sát (dự kiến lấy mẫu 1 tuần làm việc).
- **Quy tắc đưa vào / loại ra:**
  - *Đưa vào:* Ticket mới phát sinh hoặc chuyển cấp trong kỳ quan sát thuộc đúng phạm vi `W1`–`W3`.
  - *Loại ra:* Ticket trùng lặp (merge từ cùng một yêu cầu không tính hai lần), ticket spam/tự động không cần phản hồi, và các ca thuộc mục *Ngoài phạm vi* (chuyển thẳng Pháp chế/P0/khiếu nại bồi thường — theo dõi riêng để không làm méo số trung bình).

---

## 3. Chẩn đoán: quét 5 vùng, nguyên nhân gốc, framework

### 3.1. Quét 5 vùng

| Vùng | Tín hiệu đã thấy (quan sát quy trình) | Điều chưa biết / chưa đo | Đánh giá |
|---|---|---|---|
| **Sẵn sàng** | Nhân viên truy cập được Google Gemini bản web; kho tài liệu chính sách (KB) có sẵn nhưng nằm riêng ở hệ thống nội bộ, không kết nối với Gemini. | Chưa rà soát bao nhiêu tài liệu trong KB đã cũ/trùng lặp; chưa rõ chính sách bảo mật dữ liệu cụ thể khi dán nội dung ticket lên Gemini web. | **Có tín hiệu** |
| **Workflow** | Gemini nằm tách biệt ngoài công cụ ticket; nhân viên phải mở tab riêng, tự xóa thông tin cá nhân khách hàng, copy câu hỏi + đoạn KB dán vào, rồi copy ngược lại để sửa. | Chưa đo thời gian trung bình cho thao tác chuyển đổi công cụ và tỷ lệ ca nhân viên chọn viết tay ngay từ đầu. | **Có tín hiệu** |
| **Con người** | Nhân viên truy cập được Gemini nhưng chưa có dữ liệu khảo sát hay phỏng vấn chính thức về lý do bỏ qua công cụ. | Chưa khảo sát riêng mức độ đồng thuận (Desire) hay kỹ năng viết prompt (Knowledge) của từng nhóm thâm niên. | **Chưa đủ dữ liệu** |
| **Tin cậy** | Đầu ra của Gemini đôi khi tự suy diễn chi tiết chính sách nghe hợp lý nhưng không có trong KB; chưa có checklist kiểm chứng và chưa rõ ai chịu trách nhiệm nếu gửi nháp sai cho khách. | Chưa đo tỷ lệ lỗi sai chính sách (hallucination) trên đầu ra AI thô và số ca bị Tier 2 trả ngược do tóm tắt thiếu ý. | **Có tín hiệu** |
| **Đo lường** | Hiện chưa có chỉ số đo chất lượng đầu ra AI hay tỷ lệ làm lại; mới dừng ở việc nhắc nhân viên "tận dụng AI". | Chưa có baseline về thời gian xử lý ticket, tỷ lệ sửa nháp và tỷ lệ mở lại ticket (reopen). | **Có tín hiệu** |

### 3.2. Nguyên nhân gốc (`A1`, `A2`)

| Mã | Vùng & Workflow | Nguyên nhân gốc | Bằng chứng & hạn chế | Cách giải thích khác cần kiểm |
|---|---|---|---|---|
| **A1** | **Workflow** (`W1`, `W2`, `W3`) | Gemini tách rời khỏi quy trình xử lý ticket và không có mẫu prompt/ngữ cảnh chuẩn theo từng loại ca, khiến chi phí thao tác (lọc PII, copy-paste qua lại, viết lại prompt từ đầu) cao hơn việc tự viết tay hoặc dùng mẫu cũ. | *Bằng chứng:* **Chưa đo định lượng** (mới rà soát thiết kế quy trình hiện tại: nhân viên phải chuyển qua lại giữa 3 nơi Hệ thống ticket ↔ Kho KB ↔ Gemini web mà không có mẫu đầu vào chuẩn).<br>*Kế hoạch kiểm chứng:* Trưởng nhóm CSKH quan sát và bấm giờ trên mẫu **15–20 ticket hợp lệ** (3–5 nhân viên tuyến 1, trong 5 ngày làm việc); dự kiến xong **cuối tuần 1 (Ngày 7)** của giai đoạn 0–30 ngày. | Có thể nhân viên chưa quen thao tác với Gemini nên làm chậm hơn bình thường (giả thuyết kỹ năng — cần tách khi quan sát cả nhân viên dùng AI thường xuyên). |
| **A2** | **Tin cậy** (`W1`, `W2`, `W3`) | Thiếu ranh giới rõ giữa việc AI tạo nháp với việc người phê duyệt, và thiếu bước kiểm tra căn cứ chính sách trước khi gửi; nhân viên ngại rủi ro AI trả lời sai nghe hợp lý nên chọn bỏ qua AI hoặc tự viết lại toàn bộ để an toàn. | *Bằng chứng:* **Chưa đo định lượng** (mới rà soát quy trình hiện tại: chưa có danh mục ca được/không được dùng AI, chưa có quy định bắt buộc đối chiếu đoạn KB gốc trước khi gửi, và chưa có cơ chế báo lỗi khi AI sinh sai).<br>*Kế hoạch kiểm chứng:* Phụ trách QA chấm mẫu **15–20 bản nháp AI thô** so với KB gốc + hỏi nhanh ẩn danh 3–5 nhân viên tuyến 1 theo vai trò; dự kiến xong **cuối tuần 1 (Ngày 7)** của giai đoạn 0–30 ngày. | Có thể nguyên nhân nằm ở tài liệu KB nội bộ bị lỗi thời chứ không chỉ do thiếu kiểm soát ở bước dùng AI (cần kiểm tra song song ngày cập nhật KB). |

### 3.3. Framework đã chọn và tác động tới thiết kế

Nhóm chỉ chọn **2 công cụ** gắn trực tiếp với `A1` và `A2` (không dùng ADKAR vì chưa đủ dữ liệu về hành vi cá nhân theo từng nhóm thâm niên):

1. **Khung phân công Mollick (`Just Me` / `Delegated` / `Automated`) — cho `A1`:**
   - *Lý do chọn:* Giải quyết trực tiếp việc nhân viên không biết bước nào nên giao Gemini, bước nào nên tự làm để đỡ tốn công copy-paste thừa.
   - *Thay đổi thiết kế TO-BE:* Buộc Người 2 phải gắn nhãn từng bước trong `W1`–`W3`: bước tra cứu/chọn chính sách áp dụng và quyết định gửi cuối cùng là `Just Me`; bước tóm tắt chuỗi dài (`W2`) và soạn nháp theo khung mẫu cố định (`W1`, `W3`) là `Delegated` (AI nháp, người kiểm); không bật `Automated` gửi trực tiếp cho khách ở giai đoạn pilot.
2. **Chuỗi kiểm soát tin cậy (Trước – Trong – Sau) — cho `A2`:**
   - *Lý do chọn:* Giải quyết tâm lý ngại sai và khoảng trống trách nhiệm khi AI trả lời nghe hợp lý nhưng thiếu căn cứ.
   - *Thay đổi thiết kế TO-BE:* Buộc Người 2 thiết kế đủ 3 chốt kiểm soát: *Trước* (chặn dữ liệu PII và ca ngoài phạm vi), *Trong* (bắt buộc Gemini trích dẫn nguồn từ đoạn KB dán vào và nhân viên đối chiếu trước khi duyệt), *Sau* (Trưởng nhóm QA theo mẫu và có kênh báo lỗi lặp để cập nhật mẫu prompt/KB).

---

## 4. Workflow AS-IS / TO-BE và phân công người–AI

*(Người 2 điền)*

---

## 5. Kiểm soát tin cậy và bàn giao

*(Người 2 điền)*

---

## 6. Lộ trình 30–60–90

*(Người 2 điền)*

---

## 7. Khối A · Chẩn đoán – Can thiệp

*(Người 2 điền)*

---

## 8. Khối B · Đo lường – Quyết định

*(Người 3 điền)*

---

## 9. Mốc và luật quyết định Tiếp tục / Sửa / Dừng

*(Người 3 điền)*
