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

### 4.1. Nối nguyên nhân gốc (`A1`, `A2`) với can thiệp

| Mã | Can thiệp chính | Bước thay đổi (`W#`) | Người phụ trách | Điều kiện xong | Chỉ số theo dõi (`M#` nháp) |
|---|---|---|---|---|---|
| **A1** | Soạn sẵn bộ 3 mẫu prompt và khung đầu vào cố định cho `W1`, `W2`, `W3` đặt ngay cạnh danh sách macro đang dùng, kèm hướng dẫn xóa thông tin cá nhân (PII) trước khi dán. Chốt rõ bước nào người làm (`Just Me`), bước nào giao Gemini nháp (`Delegated`) để đỡ phải tự nghĩ prompt và copy-paste lòng vòng. | Bước 2–3 của `W1`; Bước 2–3 của `W2`; Bước 2 của `W3`. | `Ops/KB Owner` soạn bộ mẫu; `Trưởng nhóm CSKH` duyệt và hướng dẫn `CSKH tuyến 1` dùng. | Ban hành đủ 3 mẫu prompt (`W1`–`W3`), hướng dẫn lọc PII và chạy thử ổn trên 5 ca mẫu mỗi loại *(đề xuất)*. | `M2` (workflow), `M3` (workflow), `M1` (sản phẩm) |
| **A2** | Đặt kiểm soát ở 3 thời điểm (Trước – Khi có đầu ra – Sau) và tách hẳn bước AI tạo nháp (`Delegated`) khỏi bước người duyệt gửi (`Just Me`). Mẫu prompt buộc Gemini trích đúng đoạn KB/lịch sử được dán vào, thiếu thì trả `"Không đủ căn cứ"`. Trước khi gửi, CSKH rà theo checklist 3 điểm; sau khi gửi, QA chấm mẫu và có chỗ báo lỗi lặp. | Điểm chặn trước khi mở Gemini, bước rà và duyệt cuối (Bước 4 `W1`, Bước 3–4 `W2`, Bước 3–4 `W3`) và khâu QA sau xử lý. | `Trưởng nhóm CSKH` phụ trách cơ chế duyệt, QA mẫu và đóng lỗi; `Ops/KB Owner` giữ KB và quy định PII; `CSKH tuyến 1` đối chiếu từng ca. | Có danh mục ca không được đưa lên AI, checklist 3 điểm, câu lệnh buộc trích nguồn trong mẫu prompt và chỗ ghi nhận lỗi lặp có người xử lý + hạn đóng lỗi. | `M1` (sản phẩm), `M5` (sản phẩm/rủi ro), `M4` (workflow), `M2` (workflow) |

### 4.2. So sánh AS-IS và TO-BE cho `W1`–`W3`

Cả ba workflow giữ nguyên điểm bắt đầu và điểm kết thúc như Mục 1.2 để đo trước–sau trên cùng đơn vị quan sát (1 ticket hợp lệ). Các mốc thời hạn và tỷ lệ ghi *(đề xuất)* sẽ chốt lại sau khi có số baseline.

#### `W1` · Phản hồi hỏi đáp chính sách & hướng dẫn cơ bản

| Mục so sánh | AS-IS (trước can thiệp) | TO-BE (sau can thiệp) |
|---|---|---|
| **Bắt đầu, kết thúc** | Bắt đầu khi khách gửi ticket hỏi đáp và hệ thống gán CSKH tuyến 1. Kết thúc khi khách nhận phản hồi đúng chính sách và ticket chuyển *Đã trả lời / Đóng*. | Giữ nguyên để đo so sánh trước–sau. |
| **Từng bước** | 1. Đọc ticket → 2. Tự tìm trong KB → 3. (Tùy chọn) Mở tab Gemini, tự xóa PII, tự gõ prompt rồi dán câu hỏi và đoạn KB → 4. Đọc nháp, lại mở KB dò và viết lại gần hết → 5. Gửi khách. | 1. Đọc ticket, kiểm tra xem có thuộc phạm vi không (`Just Me` – CSKH tuyến 1) → 2. Mở đúng bài KB còn hiệu lực (`Just Me` – CSKH tuyến 1) → 3. Xóa PII, dán câu hỏi và đoạn KB vào Mẫu Prompt `W1` (buộc bám đoạn KB, ghi rõ căn cứ) để Gemini tạo nháp (`Delegated`) → 4. Dò nháp với KB gốc theo checklist 3 điểm, sửa lại nếu cần rồi duyệt gửi (`Just Me` – CSKH tuyến 1). |
| **Bàn giao** | Ca pháp lý/hợp đồng chuyển Pháp chế/Sales nhưng chưa có bước chặn trước khi dùng AI; gặp KB khó hiểu thì hỏi miệng nhau. | Ca pháp lý/hợp đồng chuyển thẳng Pháp chế/Sales ngay ở Bước 1, không dán vào Gemini. Ca KB thiếu hoặc mâu thuẫn chuyển `Trưởng nhóm CSKH` chốt cách trả lời và gắn thẻ báo `Ops/KB Owner`. |
| **Đường lui** | Thấy mất công hoặc ngại AI bịa nên tự viết tay, mỗi người viết một kiểu. | Nếu Gemini lỗi, không mở được, trả `"Không đủ căn cứ"` hoặc viết sai chính sách: bỏ bản nháp, lấy ngay mẫu trả lời có sẵn trong KB để gửi đúng hạn và báo lỗi mẫu prompt. |

#### `W2` · Tóm tắt lịch sử để chuyển cấp lỗi kỹ thuật sang tuyến 2

| Mục so sánh | AS-IS (trước can thiệp) | TO-BE (sau can thiệp) |
|---|---|---|
| **Bắt đầu, kết thúc** | Bắt đầu khi CSKH tuyến 1 xác định ticket là lỗi kỹ thuật vượt thẩm quyền sau nhiều lượt trao đổi. Kết thúc khi phiếu bàn giao đủ bối cảnh, bước tái hiện, mức ưu tiên và Tier 2 nhận không trả ngược. | Giữ nguyên để so sánh tỷ lệ Tier 2 trả ngược và thời gian xử lý trước–sau. |
| **Từng bước** | 1. Đọc lại cả chuỗi tin nhắn dài → 2. (Tùy chọn) Dán sang Gemini rồi tự gõ yêu cầu tóm tắt → 3. Tự rà và điền thêm bước tái hiện lỗi → 4. Chuyển ticket sang hàng đợi Tier 2. | 1. Kiểm tra không phải sự cố diện rộng P0 (`Just Me` – CSKH tuyến 1) → 2. Xóa PII, dán chuỗi tin nhắn vào Mẫu Prompt `W2` (khung 4 mục: *Bối cảnh – Bước tái hiện – Việc tuyến 1 đã thử – Thông tin còn thiếu*) để Gemini tóm tắt nháp (`Delegated`) → 3. Đối chiếu lại với lịch sử gốc, đính kèm ảnh/log đã ẩn danh rồi chốt phiếu (`Just Me` – CSKH tuyến 1) → 4. Chuyển sang hàng đợi Tier 2. |
| **Bàn giao** | Gán thẳng sang Tier 2, hay thiếu thông tin nên bị trả ngược hỏi lại. | Chuyển từ `CSKH tuyến 1` sang `Kỹ thuật tuyến 2 (Tier 2)` trên hệ thống ticket, bắt buộc đủ 4 mục và mức ưu tiên (SLA và cách xử lý khi quá hạn ghi ở Mục 5.2). |
| **Đường lui** | Tóm tắt thiếu ý thì Tier 2 trả ngược, kéo dài thời gian xử lý. | Nếu khách mô tả lỗi chưa rõ: gửi mẫu hỏi bổ sung trước, chưa đẩy sang Tier 2. Nếu Gemini lỗi hoặc tóm tắt sai ý: tự điền vào form 4 mục có sẵn trên hệ thống ticket và báo lỗi. |

#### `W3` · Soạn phản hồi xin lỗi / xử lý khiếu nại mức cơ bản

| Mục so sánh | AS-IS (trước can thiệp) | TO-BE (sau can thiệp) |
|---|---|---|
| **Bắt đầu, kết thúc** | Bắt đầu khi khách phản ánh chậm trễ, trải nghiệm chưa tốt hoặc cần giải thích trong khung chính sách chuẩn. Kết thúc khi phản hồi đúng giọng văn, không hứa vượt thẩm quyền và khách xác nhận hoặc ca đóng. | Giữ nguyên. |
| **Từng bước** | 1. Xem lịch sử ca → 2. (Tùy chọn) Nhờ Gemini viết nháp giọng văn lịch sự → 3. Phải sửa gần hết vì sợ AI hứa quá quyền → 4. Gửi Trưởng nhóm duyệt (nếu thấy cần) rồi gửi khách. | 1. Xem lịch sử ca, kiểm tra dấu hiệu ngoại lệ như đòi bồi thường, dọa truyền thông hay pháp lý (`Just Me` – CSKH tuyến 1) → 2. Xóa PII, dán tóm tắt sự việc và khung chính sách cho phép vào Mẫu Prompt `W3` (cấm tự đề xuất bồi thường hay cam kết ngoài khung) để Gemini viết nháp (`Delegated`) → 3. Rà checklist 3 điểm, soi kỹ các câu cam kết (`Just Me` – CSKH tuyến 1) → 4. Duyệt và gửi: ca trong khung chuẩn do CSKH tuyến 1 tự gửi; ca nhạy cảm hoặc cần ngoại lệ chuyển `Trưởng nhóm CSKH` duyệt (`Just Me`) trước khi gửi. |
| **Bàn giao** | Chưa rõ ca nào CSKH được tự gửi, ca nào phải xin duyệt. | Ca đòi bồi thường tài chính, dọa truyền thông hoặc pháp lý chuyển thẳng `Trưởng nhóm CSKH / Quản lý` từ Bước 1. Ca nhạy cảm cần ngoại lệ chuyển `Trưởng nhóm CSKH` duyệt trước khi gửi (xem Mục 5.2). |
| **Đường lui** | Nhân viên ngại dùng AI, tự gõ lại từ đầu hoặc chép mẫu cũ nghe hơi cứng. | Nếu Gemini viết câu cam kết vượt quyền hoặc giọng văn lệch tông: bỏ nháp AI, dùng mẫu xin lỗi chuẩn của bộ phận (nhờ `Trưởng nhóm CSKH` xem qua nếu ca căng) và báo lỗi mẫu prompt. |

### 4.3. Phân công người–AI theo Mollick và thẩm quyền ngoại lệ

Trong giai đoạn pilot, nhóm tách hẳn việc tạo nháp (`Delegated`) với việc duyệt gửi (`Just Me`) và **không bật `Automated`** (không để AI tự gửi khách hay tự chuyển cấp). Lý do là Gemini bản web chưa nối trực tiếp vào KB hay hệ thống ticket, và nhóm chưa đo được mức độ sai chính sách thực tế. Mọi quyết định có rủi ro hoặc ca ngoại lệ đều do người chốt.

| Workflow | Bước trong TO-BE | Phân loại Mollick | Việc AI làm | Việc người làm & Owner | Thẩm quyền ngoại lệ |
|---|---|---|---|---|---|
| `W1`, `W2`, `W3` | Lọc phạm vi, kiểm tra đầu vào và xóa PII | `Just Me` | Không tham gia | `CSKH tuyến 1` đọc ticket, tách ca ngoài phạm vi, xóa PII trước khi dán. | Ca ngoài phạm vi chuyển thẳng `Pháp chế/Sales`, `Đội P0` hoặc `Trưởng nhóm/Quản lý`. |
| `W1`, `W3` | Chọn đúng bài KB hoặc khung chính sách áp dụng | `Just Me` | Không tham gia | `CSKH tuyến 1` tìm đoạn KB còn hiệu lực. | KB thiếu hoặc mâu thuẫn → `Trưởng nhóm CSKH` chốt câu trả lời, `Ops/KB Owner` sửa KB. |
| `W1` | Tạo nháp phản hồi từ câu hỏi và đoạn KB | `Delegated` | Viết nháp theo Mẫu Prompt `W1`, dẫn đúng đoạn KB hoặc báo `"Không đủ căn cứ"`. | `CSKH tuyến 1` đưa đầu vào đúng chuẩn và nhận nháp để kiểm tra. | Không tự gửi; nếu AI thiếu căn cứ thì chuyển sang dùng mẫu có sẵn trong KB. |
| `W2` | Tóm tắt chuỗi tin nhắn thành phiếu chuyển cấp 4 mục | `Delegated` | Gom gọn lịch sử đã ẩn danh theo Mẫu Prompt `W2`, chỉ ra mục nào còn thiếu. | `CSKH tuyến 1` đối chiếu lại với tin nhắn gốc và thêm bước tái hiện nếu thiếu. | Không chuyển Tier 2 khi chưa đủ thông tin tối thiểu. |
| `W3` | Tạo nháp phản hồi xin lỗi/giải thích trong khung chuẩn | `Delegated` | Gợi ý cách diễn đạt lịch sự theo Mẫu Prompt `W3` trong phạm vi chính sách đã dán. | `CSKH tuyến 1` kiểm tra đúng sự việc và không lọt cam kết quá quyền. | Không giao AI quyết định mức bồi thường hay ngoại lệ. |
| `W1`, `W2`, `W3` | Rà checklist 3 điểm, duyệt cuối và gửi/chuyển cấp | `Just Me` | Không tham gia | `CSKH tuyến 1` (ca trong khung chuẩn); `Trưởng nhóm CSKH` (ca nhạy cảm hoặc ngoại lệ ở `W3`). | Mọi ngoại lệ chính sách hay ca cần gửi đính chính do `Trưởng nhóm CSKH` quyết định. |

---

## 5. Kiểm soát tin cậy và bàn giao

### 5.1. Kiểm soát ở 3 thời điểm

| Thời điểm | Cách kiểm soát | Rủi ro cần chặn | Owner | Dấu hiệu theo dõi |
|---|---|---|---|---|
| **Trước khi AI xử lý** | - Chặn ca ngoài phạm vi (pháp lý/hợp đồng, P0/Outage, đòi bồi thường/dọa truyền thông) ngay lúc đọc ticket, không đưa lên Gemini.<br>- Xóa họ tên, SĐT, email, mã định danh khách hàng trước khi dán lên bản web.<br>- Chỉ lấy đoạn KB còn hạn rà soát *(đề xuất: cập nhật trong vòng 90 ngày)*. | Lộ dữ liệu cá nhân (PII) lên web ngoài; dùng AI cho ca vượt quyền hoặc bám tài liệu cũ. | `CSKH tuyến 1` (làm từng ca); `Ops/KB Owner` (giữ lịch cập nhật KB và quy định PII). | Số ca lộ PII hoặc đưa ca ngoài phạm vi lên AI (mục tiêu = 0); tỷ lệ bài KB trong phạm vi pilot còn hạn rà soát. |
| **Khi có đầu ra AI** | - Mẫu prompt buộc Gemini chỉ dùng thông tin đã dán, ghi rõ đoạn căn cứ và báo `"Không đủ căn cứ"` nếu thiếu.<br>- CSKH rà checklist 3 điểm trước khi duyệt: (1) mọi ý chính sách đều khớp KB gốc; (2) đủ 4 mục chuyển cấp (`W2`) và không có câu hứa quá quyền (`W3`); (3) không còn chỗ bỏ trống hay sai tên/số liệu.<br>- Thấy câu nghe hợp lý nhưng không có trong KB gốc thì bỏ ngay, không gửi. | AI tự suy diễn chính sách, hứa vượt thẩm quyền hoặc tóm tắt sót chi tiết kỹ thuật. | `CSKH tuyến 1` (ca chuẩn); `Trưởng nhóm CSKH` (ca nhạy cảm/ngoại lệ ở `W3`). | Tỷ lệ bản nháp AI thô qua được checklist 3 điểm ngay lần đầu (`M1`); số ca CSKH phải hủy nháp AI vì sai căn cứ. |
| **Sau khi dùng đầu ra** | - QA chấm ngẫu nhiên mỗi tuần *(đề xuất: 15–20% ticket có dùng AI hoặc ít nhất 15 ca/tuần)* so với KB gốc và phản hồi từ Tier 2.<br>- Tạo nhãn/biểu mẫu báo lỗi ngay trên hệ thống ticket để tuyến 1 và Tier 2 ghi lại lỗi AI.<br>- Nếu lỡ gửi sai chính sách cho khách: `Trưởng nhóm CSKH` gửi đính chính trong vòng 2 giờ làm việc *(đề xuất)*. Nếu cùng một kiểu lỗi lặp từ 2 lần/tuần trở lên *(đề xuất)*: tạm tắt mẫu prompt đó, quay lại cách làm thủ công cho đến khi `Ops/KB Owner` sửa xong. | Sai chính sách lọt ra ngoài mà không ai biết; cùng một lỗi AI lặp lại nhiều lần không có người sửa. | `Trưởng nhóm CSKH` và `Phụ trách QA` (chấm QA, gửi đính chính, đóng lỗi); `Ops/KB Owner` (sửa KB và mẫu prompt). | Tỷ lệ ticket mở lại do trả lời sai và tỷ lệ Tier 2 trả ngược (`M4`); số sự cố nghiêm trọng (`M5`); số lỗi lặp được xử lý đúng hạn. |

### 5.2. Bàn giao và đường lui khi AI lỗi

| Tình huống | Điều kiện kích hoạt | Người chuyển | Người nhận | Thông tin tối thiểu | Thời hạn *(đề xuất)* | Quá hạn & đường lui |
|---|---|---|---|---|---|---|
| **Chuyển cấp kỹ thuật (`W2`)** | Lỗi kỹ thuật vượt thẩm quyền tuyến 1, không phải sự cố diện rộng P0. | `CSKH tuyến 1` | `Kỹ thuật tuyến 2 (Tier 2)` | Phiếu 4 mục đã rà lại: (1) bối cảnh ngắn; (2) bước tái hiện lỗi; (3) việc tuyến 1 đã thử; (4) ảnh/mô tả lỗi và mức ưu tiên. | Tier 2 xác nhận nhận ca trong 4 giờ làm việc (ca gấp: 1 giờ). | Quá hạn: `CSKH tuyến 1` nhắc trên kênh điều phối và báo `Trưởng nhóm CSKH` liên hệ Trưởng nhóm Tier 2. Nếu phiếu thiếu ý, Tier 2 trả ngược và ghi rõ mục cần bổ sung. |
| **Xin duyệt ngoại lệ / khiếu nại nhạy cảm (`W1`, `W3`)** | Khách đòi ngoại lệ chính sách, phản ứng gay gắt hoặc KB thiếu/mâu thuẫn. | `CSKH tuyến 1` | `Trưởng nhóm CSKH` | Mã ticket, tóm tắt lịch sử xử lý, đoạn KB liên quan (hoặc ghi rõ chỗ thiếu), hướng xử lý đề xuất nếu có. | Phản hồi duyệt trong 2 giờ làm việc. | Quá hạn: đẩy lên `Quản lý CSKH`, đồng thời gửi khách tin nhắn báo đang kiểm tra theo mẫu chuẩn để không trễ phản hồi đầu tiên. |
| **Chuyển ca ngoài phạm vi (`W1`–`W3`)** | Liên quan pháp lý/hợp đồng, sự cố P0, đòi bồi thường tiền hoặc dọa đưa lên truyền thông. | `CSKH tuyến 1` | `Pháp chế/Sales` (pháp lý); `Đội trực sự cố` (P0); `Trưởng nhóm / Quản lý` (bồi thường). | Mã ticket, lý do ngoài phạm vi và tóm tắt yêu cầu của khách (không dán qua Gemini). | Chuyển trong 30 phút kể từ lúc đọc ticket. | Quá hạn xác nhận: `Trưởng nhóm CSKH` nhắn trực tiếp đầu mối bộ phận nhận để ca không bị treo. |
| **Đường lui khi AI lỗi / thiếu căn cứ** | Không vào được Gemini, AI trả `"Không đủ căn cứ"` hoặc viết sai chính sách/vượt thẩm quyền. | `CSKH tuyến 1` | Tự xử lý thủ công + gắn thẻ báo `Ops/KB Owner` và `Trưởng nhóm CSKH`. | Mã ticket, loại lỗi (mất kết nối / thiếu căn cứ / sai chính sách), đoạn prompt và KB đã dùng (đã ẩn danh). | Xử lý ticket theo SLA bình thường; ghi thẻ báo lỗi trong ngày. `Ops/KB Owner` rà sửa lỗi lặp trong 2 ngày làm việc. | Chuyển ngay sang mẫu trả lời có sẵn trong KB (`W1`, `W3`) hoặc form điền tay 4 mục (`W2`). Nếu cùng một mẫu prompt lỗi từ 2 lần/tuần trở lên thì tạm ngưng dùng mẫu đó. |

### 5.3. Thử luồng qua 3 ca

| Ca thử | Đi qua TO-BE như thế nào | Ai xử lý & đường lui | Kết quả kiểm tra |
|---|---|---|---|
| **1. Ca chuẩn** *(Khách hỏi chính sách đổi trả có sẵn trong KB còn hạn — `W1`; hoặc lỗi kỹ thuật đủ bước tái hiện — `W2`)* | CSKH đọc ticket, xác nhận trong phạm vi, mở đoạn KB còn hạn và xóa PII → dán vào Mẫu Prompt `W1`/`W2` (`Delegated`) → Gemini ra nháp có trích căn cứ → CSKH dò checklist 3 điểm (`Just Me`), chỉnh nhẹ rồi gửi khách hoặc chuyển Tier 2. | `CSKH tuyến 1` xử lý trọn ca; `Phụ trách QA` chấm lại theo mẫu tuần. | Rõ việc AI làm và việc người giữ, không phải tự nghĩ prompt hay viết lại từ đầu. |
| **2. Ca thiếu dữ liệu** *(Khách mô tả lỗi chung chung không có bước tái hiện ở `W2`, hoặc chính sách chưa có trong KB ở `W1`)* | Dừng ngay ở kiểm soát Trước: CSKH thấy thiếu dữ liệu nên không dán lên Gemini để AI đoán mò. Nếu lỡ dán vào, mẫu prompt cũng buộc Gemini trả `"Không đủ căn cứ"`. | Với `W2` thiếu thông tin từ khách: `CSKH tuyến 1` gửi mẫu hỏi thêm, chưa chuyển Tier 2. Với `W1` thiếu/mâu thuẫn KB: `CSKH tuyến 1` chuyển `Trưởng nhóm CSKH` chốt câu trả lời và báo `Ops/KB Owner` bổ sung KB. | Không đẩy ca thiếu thông tin qua AI hay sang Tier 2. |
| **3. Ca AI trả sai nhưng nghe hợp lý** *(Đoạn KB ghi hoàn tiền trong 7 ngày nhưng Gemini lại viết nháp thành 30 ngày ở `W1`/`W3`)* | Chặn ở bước Khi có đầu ra: CSKH chạy checklist 3 điểm, đối chiếu với đoạn KB gốc thấy lệch con số "30 ngày" nên hủy nháp, không gửi. Nếu lọt qua và bị phát hiện lúc QA hoặc khách phản hồi thì chạy kiểm soát Sau. | Nếu chặn kịp: `CSKH tuyến 1` lấy mẫu tĩnh trong KB gửi cho khách rồi gắn thẻ báo lỗi. Nếu đã lọt ra khách: `Trưởng nhóm CSKH` gửi đính chính trong 2 giờ làm việc *(đề xuất)*; lỗi lặp từ 2 lần/tuần thì tạm tắt mẫu prompt để `Ops/KB Owner` chỉnh lại. | Có lớp chặn trước khi gửi và có cách thu hồi, sửa gốc khi lọt lỗi. |

---

## 6. Lộ trình 30–60–90

Các mốc dưới đây là kế hoạch triển khai đề xuất sau khi duyệt phương án, không phải hạn nộp bài lab.

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu cần xem | Điều kiện qua mốc | Việc làm nếu không qua |
|---|---|---|---|---|---|
| **0–30 ngày**<br>Khóa nền, đo baseline và pilot hẹp | 1. Tuần 1 (Ngày 7): đo baseline trên 15–20 ticket hợp lệ, chấm 15–20 bản nháp AI thô, hỏi nhanh ẩn danh 3–5 CSKH để kiểm lại `A1`, `A2` và rà hạn KB.<br>2. Tuần 2: ban hành 3 mẫu prompt (`W1`–`W3`), checklist 3 điểm, quy định PII và kênh báo lỗi.<br>3. Tuần 3–4: chạy pilot hẹp với 3–5 CSKH tuyến 1. | `Trưởng nhóm CSKH` (baseline & pilot); `Ops/KB Owner` (rà KB, soạn mẫu & quy định PII); `Phụ trách QA` (chấm mẫu nháp AI). | Baseline `M1`–`M5`; tỷ lệ bài KB còn hạn rà soát; kết quả kiểm tra tuân thủ PII; danh sách lỗi 2 tuần đầu pilot. | Có đủ số baseline đo được; 0 ca lộ PII; xác nhận đúng `A1`/`A2`; nhóm pilot chạy được đủ 3 bước kiểm soát. | KB cũ quá nhiều → dừng pilot để `Ops/KB Owner` dọn KB trước. Có ca lộ PII → tạm khóa dùng Gemini web và siết lại bước lọc đầu vào. Chưa đủ mẫu baseline → đo thêm 1 tuần, chưa mở rộng. |
| **31–60 ngày**<br>Chạy pilot ổn định và chỉnh lỗi | 1. Duy trì pilot 4 tuần liên tục trên nhóm thử nghiệm cho `W1`–`W3`.<br>2. QA chấm mẫu hằng tuần *(đề xuất: 15–20% ca có dùng AI hoặc ít nhất 15 ca/tuần)*.<br>3. Rà lỗi lặp 2 tuần/lần để chỉnh mẫu prompt, KB và phiếu bàn giao `W2`. | `Trưởng nhóm CSKH` (điều phối, xử lý ngoại lệ, xét mốc 60); `Phụ trách QA` (chấm chất lượng); `Ops/KB Owner` (sửa KB/prompt); `Kỹ thuật tuyến 2` (góp ý chất lượng phiếu `W2`). | Số liệu theo tuần của `M1`–`M5` tách riêng từng `W1`–`W3`; danh sách lỗi lặp và thời gian đóng lỗi. | `M5 = 0` (không có sự cố nghiêm trọng); `M1` và `M4` đạt ngưỡng pilot; `M2` (tỷ lệ phải viết lại lớn) giảm so với baseline. | Có sự cố rủi ro/PII hoặc `M4` xấu đi → tạm dừng dùng Gemini ở workflow bị lỗi, quay về làm thủ công. Chất lượng ổn nhưng làm vẫn chậm (`M3` không giảm) → giữ nguyên nhóm pilot để rút gọn mẫu prompt hoặc chỉ giữ 1 workflow hiệu quả nhất, chưa mở rộng. |
| **61–90 ngày**<br>Chốt giá trị và quyết định mở rộng | 1. So sánh trước–sau (baseline với pilot) trên cùng đơn vị quan sát, tách riêng `W1`, `W2`, `W3`.<br>2. Viết gọn tài liệu vận hành (SOP), chốt lịch rà KB định kỳ và người giữ QA lâu dài.<br>3. Họp chốt mở rộng, thu hẹp hay dừng theo luật ở Mục 9. | `Trưởng nhóm CSKH` (tổng hợp số và đề xuất); `Ops/KB Owner` (chốt SOP và lịch bảo trì KB); `Quản lý CSKH` (duyệt mở rộng). | Bảng so sánh trước–sau toàn kỳ 60 ngày của `M1`–`M5`; khối lượng công việc QA và thống kê lỗi lặp. | An toàn đạt (`M5 = 0`, `M4` không tăng), chất lượng đạt (`M1` đạt target), công việc nhanh và đỡ phải viết lại hơn baseline (`M2`, `M3` cải thiện), đồng thời đã chốt xong người duy trì KB/QA. | Không mở rộng cả đội. Theo luật Mục 9: chỉ giữ lại workflow thấy rõ hiệu quả (ví dụ `W2`) và bỏ phần còn lại, hoặc dừng hẳn Gemini web để chờ phương án tích hợp trực tiếp vào hệ thống ticket. |

---

## 7. Khối A · Chẩn đoán – Can thiệp

| A# | Triệu chứng | Vùng | Workflow | Bằng chứng & hạn chế | Nguyên nhân gốc | Framework | Can thiệp chính | Owner | Dấu hiệu hoàn thành | Chỉ số liên kết (`M#` nháp) |
|---|---|---|---|---|---|---|---|---|---|---|
| **A1** | CSKH tuyến 1 hay bỏ qua Gemini để tự viết tay, hoặc lấy nháp xong vẫn phải mở lại KB và viết lại gần hết (`Chưa đo định lượng`). | Workflow | `W1`, `W2`, `W3` | Rà soát quy trình hiện tại cho thấy nhân viên phải chuyển qua lại 3 chỗ (Ticket ↔ KB ↔ Gemini web) mà không có mẫu đầu vào. *Hạn chế:* chưa bấm giờ thật; cần kiểm thêm giả thuyết về kỹ năng dùng AI. *Kế hoạch kiểm:* bấm giờ 15–20 ticket (3–5 CSKH, xong Ngày 7). | Gemini nằm tách khỏi công cụ ticket và không có mẫu prompt theo từng loại ca, khiến công sức xóa PII, copy-paste và nghĩ prompt tốn hơn tự viết tay. | **Mollick** (`Just Me` / `Delegated` / `Automated`) — tách bước người giữ (lọc phạm vi, chọn KB, duyệt gửi) với bước giao AI nháp, chưa bật `Automated`. | Ban hành bộ 3 mẫu prompt và khung đầu vào chuẩn (`W1`–`W3`) kèm hướng dẫn xóa PII đặt ngay cạnh macro đang dùng và bảng phân vai người–AI. | `Ops/KB Owner` (soạn mẫu); `Trưởng nhóm CSKH` (duyệt & triển khai). | Đủ 3 mẫu prompt, hướng dẫn phân vai đã ban hành và chạy thử ổn trên 5 ca mẫu/workflow *(đề xuất)*. | - `M2` *(workflow)*: Tỷ lệ ca dùng nháp AI không phải viết lại quá 50% nội dung<br>- `M3` *(workflow)*: Thời gian xử lý trung vị mỗi ticket hợp lệ (`W1`–`W3`)<br>- `M1` *(sản phẩm)*: Tỷ lệ bản nháp AI thô qua checklist 3 điểm |
| **A2** | CSKH tuyến 1 ngại AI trả lời sai nghe hợp lý nên né dùng hoặc tự viết lại toàn bộ trước khi gửi/chuyển cấp (`Chưa đo định lượng`). | Tin cậy | `W1`, `W2`, `W3` | Rà soát quy trình hiện tại cho thấy chưa có danh sách ca cấm dùng AI, chưa bắt buộc dò lại KB gốc và chưa có kênh báo lỗi AI. *Hạn chế:* chưa đo tỷ lệ AI bịa chính sách trên mẫu thật; cần kiểm song song hạn cập nhật KB. *Kế hoạch kiểm:* QA chấm 15–20 bản nháp AI thô và hỏi nhanh ẩn danh 3–5 CSKH (xong Ngày 7). | Chưa tách rõ phần AI tạo nháp với phần người duyệt, thiếu bước đối chiếu căn cứ KB trước khi gửi và chưa có người xử lý khi lỗi lặp lại. | **Chuỗi kiểm soát tin cậy (Trước – Khi có đầu ra – Sau)** — chặn PII và ca ngoài phạm vi từ đầu, buộc trích căn cứ + checklist 3 điểm khi có nháp, và QA hậu kiểm + tạm tắt mẫu lỗi lặp. | Đặt kiểm soát 3 thời điểm, tách tạo nháp (`Delegated`) khỏi duyệt gửi (`Just Me`), buộc trích nguồn hoặc báo `"Không đủ căn cứ"`, chuẩn bị đường lui thủ công và kênh báo lỗi có hạn xử lý. | `Trưởng nhóm CSKH` (duyệt, QA, xử lý sự cố); `Ops/KB Owner` (KB & PII); `CSKH tuyến 1` (đối chiếu từng ca). | Ban hành xong danh mục ca không đưa lên AI, checklist 3 điểm, quy định trích nguồn, đường lui thủ công và kênh báo lỗi có owner + SLA. | - `M1` *(sản phẩm)*: Tỷ lệ bản nháp AI thô qua checklist 3 điểm ngay lần đầu<br>- `M5` *(sản phẩm/rủi ro)*: Số sự cố nghiêm trọng (lộ PII hoặc sai chính sách lọt ra khách)<br>- `M4` *(workflow)*: Tỷ lệ ca lỗi sau xử lý (mở lại do sai chính sách hoặc Tier 2 trả ngược)<br>- `M2` *(workflow)*: Tỷ lệ ca dùng nháp AI không phải viết lại quá 50% nội dung |

---

## 8. Khối B · Đo lường – Quyết định

*(Người 3 điền)*

---

## 9. Mốc và luật quyết định Tiếp tục / Sửa / Dừng

*(Người 3 điền)*
