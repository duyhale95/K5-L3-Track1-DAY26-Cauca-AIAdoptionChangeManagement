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

### 4.1. Nối nguyên nhân gốc (`A1`, `A2`) với can thiệp cụ thể

| Mã | Hành động can thiệp chính | Bước thay đổi (`W#`) | Người phụ trách (Owner) | Điều kiện hoàn thành | Chỉ số phản ánh (`M#` nháp) |
|---|---|---|---|---|---|
| **A1** | Xây dựng **Bộ 3 mẫu Prompt + Khung đầu vào chuẩn** (đặt sẵn cạnh macro/công cụ làm việc) và phân rõ bước người làm (`Just Me`) với bước giao AI (`Delegated`), bỏ thao tác tự nghĩ prompt và copy-paste thừa. | Bước 2–3 của `W1`; Bước 2–3 của `W2`; Bước 2 của `W3`. | `Ops/KB Owner` xây dựng bộ mẫu; `Trưởng nhóm CSKH` duyệt và hướng dẫn `CSKH tuyến 1` áp dụng. | Bộ 3 mẫu prompt (`W1`, `W2`, `W3`) + hướng dẫn lọc PII nhanh 30 giây được ban hành và chạy thử thông suốt trên 5 ca mẫu/workflow *(Đề xuất)*. | `M2` (workflow), `M3` (workflow), `M1` (sản phẩm) |
| **A2** | Thiết lập **Chuỗi kiểm soát tin cậy 3 thời điểm (Trước – Khi có đầu ra – Sau)**, tách bạch **tạo nháp (`Delegated`)** khỏi **phê duyệt (`Just Me`)**: buộc Gemini trích dẫn đúng đoạn KB/lịch sử cung cấp hoặc trả `"Không đủ căn cứ"`, áp dụng checklist xác minh 3 điểm và kênh báo lỗi lặp. | Điểm chặn đầu vào (trước bước dùng AI), bước kiểm tra/duyệt cuối (Bước 4 `W1`, Bước 3–4 `W2`, Bước 3–4 `W3`) và QA hậu kiểm. | `Trưởng nhóm CSKH` chịu trách nhiệm cơ chế duyệt, QA mẫu và đóng lỗi; `Ops/KB Owner` quản lý KB & quy tắc PII; `CSKH tuyến 1` thực hiện đối chiếu từng ca. | Ban hành danh mục ca được/không được dùng AI, checklist 3 điểm, quy tắc buộc trích dẫn nguồn trong prompt và kênh báo lỗi lặp có người xử lý + SLA. | `M1` (sản phẩm), `M5` (sản phẩm/rủi ro), `M4` (workflow), `M2` (workflow) |

### 4.2. So sánh luồng AS-IS và TO-BE theo từng workflow (`W1`–`W3`)

> Tất cả các workflow `W1`–`W3` đều được giữ nguyên **điểm bắt đầu** và **điểm kết thúc** như Mục 1.2 để đảm bảo so sánh trước–sau trên cùng đơn vị quan sát (1 ticket hợp lệ). Các mức thời hạn/tỷ lệ ghi *(Đề xuất)* sẽ được nhóm chốt lại sau khi có số baseline.

#### Workflow `W1` · Phản hồi hỏi đáp chính sách & hướng dẫn cơ bản

| Mục so sánh | AS-IS · Trước can thiệp | TO-BE · Sau can thiệp |
|---|---|---|
| **Bắt đầu, kết thúc** | **Bắt đầu:** Khách gửi ticket hỏi đáp mới, hệ thống gán CSKH tuyến 1.<br>**Kết thúc:** Phản hồi đúng chính sách gửi khách; ticket chuyển *Đã trả lời / Đóng*. | Giữ nguyên điểm bắt đầu và điểm kết thúc để đo so sánh trước–sau. |
| **Từng bước** | 1. Đọc ticket → 2. Tra cứu KB thủ công → 3. (Tùy chọn) Mở tab Gemini, tự xóa PII, tự gõ prompt + dán câu hỏi & đoạn KB → 4. Đọc lại, phải tra lại KB và viết lại gần hết → 5. Gửi khách. | 1. Đọc ticket & lọc phạm vi (`Just Me` – CSKH tuyến 1) → 2. Chọn đúng bài KB còn hiệu lực (`Just Me` – CSKH tuyến 1) → 3. Xóa PII theo checklist nhanh, dán câu hỏi + đoạn KB vào **Mẫu Prompt W1** (yêu cầu chỉ bám đoạn KB, trích dẫn căn cứ) để Gemini **tạo nháp** (`Delegated` – AI nháp, CSKH kiểm) → 4. Đối chiếu nháp với KB theo **Checklist 3 điểm**, chỉnh sửa & **phê duyệt gửi** (`Just Me` – CSKH tuyến 1). |
| **Bàn giao** | Ca pháp lý/hợp đồng chuyển Pháp chế/Sales nhưng chưa có rào chặn rõ trước bước dùng AI; ca KB mơ hồ hỏi truyền miệng. | **Chặn đầu vào:** Ca pháp lý/hợp đồng chuyển thẳng Pháp chế/Sales ngay ở Bước 1 (không qua Gemini). Ca KB thiếu/mâu thuẫn chuyển `Trưởng nhóm CSKH` xác nhận và gắn thẻ báo `Ops/KB Owner`. |
| **Đường lui** | Khi ngại AI sai hoặc thao tác lâu, nhân viên bỏ hẳn Gemini để tự viết tay không đồng nhất. | Nếu Gemini lỗi, không truy cập được, báo `"Không đủ căn cứ"` hoặc trả sai chính sách: bỏ qua nháp AI, dùng ngay **mẫu phản hồi tĩnh trong KB** để gửi khách đúng SLA và ghi nhận vào kênh báo lỗi AI. |

#### Workflow `W2` · Tóm tắt lịch sử để chuyển cấp lỗi kỹ thuật sang tuyến 2

| Mục so sánh | AS-IS · Trước can thiệp | TO-BE · Sau can thiệp |
|---|---|---|
| **Bắt đầu, kết thúc** | **Bắt đầu:** CSKH tuyến 1 xác định ticket là lỗi kỹ thuật vượt thẩm quyền sau nhiều lượt trao đổi.<br>**Kết thúc:** Phiếu bàn giao đủ bối cảnh, bước tái hiện, mức ưu tiên; Tier 2 tiếp nhận không trả ngược. | Giữ nguyên điểm bắt đầu và điểm kết thúc để đo tỷ lệ Tier 2 trả ngược và thời gian xử lý trước–sau. |
| **Từng bước** | 1. Đọc lại toàn bộ chuỗi tin nhắn dài → 2. (Tùy chọn) Dán sang Gemini tự gõ yêu cầu tóm tắt → 3. Tự rà và bổ sung bước tái hiện lỗi → 4. Gán ticket sang hàng đợi Tier 2. | 1. Xác nhận không phải sự cố diện rộng P0 (`Just Me` – CSKH tuyến 1) → 2. Ẩn danh PII, dán chuỗi trao đổi vào **Mẫu Prompt W2** (khung bắt buộc 4 mục: *Bối cảnh – Bước tái hiện – Dữ liệu đã thử – Thông tin còn thiếu*) để Gemini **tạo nháp tóm tắt** (`Delegated` – AI nháp, CSKH kiểm) → 3. Đối chiếu nháp với chuỗi gốc, bổ sung ảnh/log đã ẩn danh nếu cần & **phê duyệt phiếu chuyển cấp** (`Just Me` – CSKH tuyến 1) → 4. Gán hàng đợi Tier 2. |
| **Bàn giao** | Gán thẳng sang hàng đợi Tier 2; thiếu chuẩn thông tin tối thiểu nên dễ bị Tier 2 trả ngược hỏi lại. | Chuyển từ `CSKH tuyến 1` → `Kỹ thuật tuyến 2 (Tier 2)` qua hệ thống ticket, bắt buộc đủ 4 mục chuẩn + mức ưu tiên (chi tiết SLA và phương án quá hạn ở Mục 5.2). |
| **Đường lui** | Nếu tóm tắt thiếu ý, Tier 2 trả ngược làm kéo dài thời gian xử lý. | Nếu khách mô tả lỗi chưa đủ thông tin: dùng mẫu hỏi bổ sung gửi khách trước khi chuyển Tier 2. Nếu Gemini lỗi hoặc tóm tắt sai ngữ cảnh: điền trực tiếp **form bàn giao chuẩn 4 mục** trên hệ thống ticket và báo lỗi mẫu prompt. |

#### Workflow `W3` · Soạn phản hồi xin lỗi / xử lý khiếu nại mức cơ bản

| Mục so sánh | AS-IS · Trước can thiệp | TO-BE · Sau can thiệp |
|---|---|---|
| **Bắt đầu, kết thúc** | **Bắt đầu:** Khách hàng phản ánh chậm trễ, trải nghiệm chưa tốt hoặc yêu cầu giải thích trong khung chính sách chuẩn.<br>**Kết thúc:** Phản hồi đúng giọng văn, không cam kết vượt thẩm quyền; khách xác nhận hoặc ca chuyển đóng. | Giữ nguyên điểm bắt đầu và điểm kết thúc. |
| **Từng bước** | 1. Kiểm tra lịch sử ca → 2. (Tùy chọn) Nhờ Gemini viết nháp giọng văn lịch sự → 3. Tự sửa lại toàn bộ vì sợ AI hứa quá thẩm quyền → 4. Gửi Trưởng nhóm duyệt (nếu cần) rồi gửi khách. | 1. Kiểm tra lịch sử ca & rà dấu hiệu ngoại lệ (đòi bồi thường/truyền thông/pháp lý) (`Just Me` – CSKH tuyến 1) → 2. Ẩn danh PII, dán tóm tắt sự việc + mẫu khung chính sách cho phép vào **Mẫu Prompt W3** (cấm tự đề xuất bồi thường/cam kết ngoài khung) để Gemini **tạo nháp giọng văn** (`Delegated` – AI nháp, CSKH kiểm) → 3. Kiểm **Checklist 3 điểm**, đặc biệt rà câu cam kết (`Just Me` – CSKH tuyến 1) → 4. **Phê duyệt & gửi**: ca trong khung chuẩn do CSKH tuyến 1 duyệt; ca nhạy cảm/ngoại lệ chuyển `Trưởng nhóm CSKH` duyệt (`Just Me` – Team Lead) trước khi gửi. |
| **Bàn giao** | Chưa rõ ranh giới ca nào CSKH tự gửi, ca nào bắt buộc Trưởng nhóm duyệt. | Ca đòi bồi thường tài chính/đe dọa truyền thông/pháp lý chuyển thẳng `Trưởng nhóm CSKH / Quản lý` ngay Bước 1. Ca nhạy cảm cần ngoại lệ chính sách chuyển `Trưởng nhóm CSKH` duyệt trước khi gửi (chi tiết ở Mục 5.2). |
| **Đường lui** | Nhân viên né dùng AI, tự viết tay từ đầu hoặc chép mẫu cũ cứng nhắc. | Nếu Gemini sinh câu cam kết vượt thẩm quyền hoặc giọng văn không phù hợp: từ chối nháp AI, dùng **mẫu xin lỗi tĩnh chuẩn** của bộ phận (kèm xác nhận `Trưởng nhóm CSKH` nếu ca phức tạp) và ghi nhận lỗi. |

### 4.3. Phân công người–AI theo Mollick và thẩm quyền phê duyệt

> **Nguyên tắc giai đoạn pilot:** Tách hoàn toàn **tạo nháp (`Delegated`)** khỏi **phê duyệt/gửi (`Just Me`)**. **Không bật `Automated`** (gửi trực tiếp cho khách hoặc tự động chuyển cấp không qua người kiểm) vì Gemini chưa tích hợp trực tiếp vào KB/ticket và rủi ro sai chính sách (hallucination) chưa được đo lường đầy đủ. Mọi quyết định có tác động lớn hoặc ngoại lệ thuộc thẩm quyền con người.

| Workflow | Bước trong TO-BE | Phân loại Mollick | Phần AI làm | Phần người làm & Owner | Thẩm quyền ngoại lệ |
|---|---|---|---|---|---|
| `W1`, `W2`, `W3` | Phân loại phạm vi, kiểm tra điều kiện đầu vào & lọc PII | **`Just Me`** | Không tham gia | `CSKH tuyến 1` kiểm tra ticket, loại ca ngoài phạm vi, xóa PII trước khi dán. | Ca ngoài phạm vi chuyển thẳng `Pháp chế/Sales`, `Đội P0` hoặc `Trưởng nhóm/Quản lý`. |
| `W1`, `W3` | Chọn chính sách/mẫu khung áp dụng trong KB | **`Just Me`** | Không tham gia | `CSKH tuyến 1` chọn đúng đoạn KB còn hiệu lực. | KB thiếu/mâu thuẫn → `Trưởng nhóm CSKH` chốt cách trả lời, `Ops/KB Owner` cập nhật KB. |
| `W1` | Soạn nháp phản hồi hỏi đáp từ câu hỏi + đoạn KB chuẩn | **`Delegated`** | Tạo nháp theo Mẫu Prompt W1, trích dẫn đúng đoạn KB hoặc báo `"Không đủ căn cứ"`. | `CSKH tuyến 1` cung cấp đầu vào chuẩn và nhận bản nháp để kiểm tra. | Không có thẩm quyền tự gửi; nếu AI thiếu căn cứ → quay về đường lui mẫu tĩnh. |
| `W2` | Tóm tắt chuỗi trao đổi dài thành phiếu chuyển cấp 4 mục | **`Delegated`** | Rút gọn lịch sử đã ẩn danh theo Mẫu Prompt W2, chỉ rõ mục thông tin còn thiếu. | `CSKH tuyến 1` rà soát độ chính xác so với chuỗi gốc và bổ sung bước tái hiện. | Không tự chuyển Tier 2 nếu thiếu thông tin tối thiểu. |
| `W3` | Soạn nháp giọng văn xin lỗi/giải thích trong khung chuẩn | **`Delegated`** | Gợi ý cách diễn đạt lịch sự theo Mẫu Prompt W3 trong giới hạn chính sách cung cấp. | `CSKH tuyến 1` kiểm soát nội dung cam kết và độ chính xác sự việc. | Cấm giao AI quyết định bồi thường hoặc cam kết ngoại lệ. |
| `W1`, `W2`, `W3` | Kiểm tra Checklist 3 điểm, phê duyệt cuối & gửi/chuyển cấp | **`Just Me`** | Không tham gia | `CSKH tuyến 1` (ca trong khung chuẩn); `Trưởng nhóm CSKH` (ca khiếu nại nhạy cảm/ngoại lệ `W3`). | Mọi ngoại lệ chính sách hoặc sự cố cần đính chính do `Trưởng nhóm CSKH` chịu trách nhiệm quyết định cuối. |

---

## 5. Kiểm soát tin cậy và bàn giao

### 5.1. Chuỗi kiểm soát tin cậy ở 3 thời điểm

| Thời điểm | Cơ chế kiểm soát cụ thể | Rủi ro cần chặn | Owner | Dấu hiệu theo dõi |
|---|---|---|---|---|
| **1. Trước khi AI xử lý** | - **Cổng lọc phạm vi:** Chặn ngay ca pháp lý/hợp đồng, P0/Outage, khiếu nại bồi thường/truyền thông — không đưa vào Gemini.<br>- **Quy tắc PII:** Bắt buộc xóa tên khách, SĐT, email, mã định danh trước khi dán vào Gemini web.<br>- **Kiểm tra hiệu lực KB:** Chỉ dán đoạn KB có ghi ngày cập nhật còn hiệu lực *(Đề xuất: rà soát ≤ 90 ngày)*. | Rò rỉ dữ liệu khách hàng (PII) lên công cụ web; AI xử lý ca ngoài thẩm quyền hoặc bám theo chính sách đã hết hạn. | `CSKH tuyến 1` (thực hiện từng ca); `Ops/KB Owner` (quản lý ngày hiệu lực KB và quy định PII). | Số ca vi phạm PII / đưa ca ngoài phạm vi vào AI (mục tiêu = 0); tỷ lệ bài KB trong phạm vi pilot còn hạn rà soát. |
| **2. Khi có đầu ra AI** | - **Ràng buộc trích dẫn:** Mẫu prompt yêu cầu Gemini chỉ bám đoạn KB/lịch sử dán vào, ghi rõ đoạn căn cứ và trả `"Không đủ căn cứ"` nếu thiếu.<br>- **Checklist xác minh 3 điểm (bắt buộc trước khi duyệt):** (1) Mọi ý chính sách đều khớp đoạn KB gốc; (2) Đủ 4 mục chuyển cấp (`W2`) và không có câu cam kết vượt thẩm quyền (`W3`); (3) Không còn chữ giữ chỗ/lỗi diễn đạt.<br>- **Quy tắc chặn:** Câu nghe hợp lý nhưng không có căn cứ trong KB → **chặn ngay**, hủy nháp, dùng đường lui. | AI tự suy diễn chính sách (hallucination), hứa hẹn vượt thẩm quyền hoặc tóm tắt thiếu ý quan trọng. | `CSKH tuyến 1` (duyệt ca chuẩn); `Trưởng nhóm CSKH` (duyệt ca nhạy cảm/ngoại lệ `W3`). | Tỷ lệ bản nháp AI thô đạt Checklist 3 điểm ngay lần đầu (`M1`); số ca bị CSKH chặn/từ chối dùng nháp AI. |
| **3. Sau khi dùng đầu ra** | - **QA hậu kiểm theo mẫu:** Chấm ngẫu nhiên *(Đề xuất: 15–20% ticket có dùng AI hoặc tối thiểu 15 ca/tuần)* so với KB gốc và phản hồi từ Tier 2.<br>- **Kênh báo lỗi lặp:** Biểu mẫu/nhãn lỗi chung trên hệ thống ticket cho CSKH tuyến 1 và Tier 2 báo lỗi AI.<br>- **Thu hồi & ngắt mạch:** Nếu phản hồi sai chính sách đã gửi khách → `Trưởng nhóm CSKH` gửi đính chính trong vòng **2 giờ làm việc** *(Đề xuất)*. Nếu cùng mẫu lỗi lặp **≥ 2 lần/tuần** *(Đề xuất)* → tạm tắt mẫu prompt đó, chuyển về đường lui thủ công đến khi `Ops/KB Owner` sửa xong. | Lỗi sai chính sách lọt ra khách hàng không được phát hiện; cùng một lỗi AI lặp đi lặp lại không có người sửa gốc. | `Trưởng nhóm CSKH` / `Phụ trách QA` (chấm QA, gửi đính chính, đóng lỗi); `Ops/KB Owner` (sửa KB/mẫu prompt). | Tỷ lệ ticket mở lại do sai chính sách & tỷ lệ Tier 2 trả ngược (`M4`); số sự cố nghiêm trọng (`M5`); tỷ lệ lỗi lặp được đóng đúng hạn. |

### 5.2. Cơ chế bàn giao và đường lui khi AI lỗi

| Tuyến bàn giao / Đường lui | Điều kiện kích hoạt | Người chuyển | Người nhận | Thông tin tối thiểu bắt buộc | Thời hạn (SLA) *(Đề xuất)* | Phương án quá hạn & Đường lui |
|---|---|---|---|---|---|---|
| **Chuyển cấp kỹ thuật (`W2`)** | Ticket là lỗi kỹ thuật vượt thẩm quyền tuyến 1, không phải P0. | `CSKH tuyến 1` | `Kỹ thuật tuyến 2 (Tier 2)` | Phiếu 4 mục đã kiểm chứng: (1) Bối cảnh ngắn gọn; (2) Bước tái hiện lỗi; (3) Thao tác tuyến 1 đã thử; (4) Ảnh/mô tả lỗi & mức ưu tiên. | Tier 2 xác nhận tiếp nhận trong **4 giờ làm việc** (ca ưu tiên cao: **1 giờ**). | Quá hạn: `CSKH tuyến 1` nhắc trên kênh điều phối và báo `Trưởng nhóm CSKH` leo thang sang Trưởng nhóm Tier 2. Thiếu dữ liệu: Tier 2 trả ngược kèm danh sách mục thiếu cụ thể. |
| **Chuyển duyệt ngoại lệ / khiếu nại nhạy cảm (`W1`, `W3`)** | Khách đòi ngoại lệ chính sách, phản ứng gay gắt hoặc KB thiếu/mâu thuẫn. | `CSKH tuyến 1` | `Trưởng nhóm CSKH` | Mã ticket, tóm tắt lịch sử đã xử lý, đoạn KB liên quan (hoặc nêu rõ điểm thiếu), phương án đề xuất (nếu có). | Phản hồi duyệt trong **2 giờ làm việc**. | Quá hạn: chuyển tiếp lên `Quản lý CSKH` hoặc gửi khách thông báo giữ liên hệ theo mẫu chuẩn để không vỡ SLA phản hồi đầu tiên. |
| **Chuyển ca ngoài phạm vi (`W1`–`W3`)** | Ticket liên quan pháp lý/hợp đồng, sự cố diện rộng P0, hoặc đòi bồi thường tài chính/đe dọa truyền thông. | `CSKH tuyến 1` | `Pháp chế/Sales` (pháp lý); `Đội trực sự cố` (P0); `Trưởng nhóm / Quản lý` (bồi thường). | Mã ticket, phân loại lý do ngoài phạm vi, tóm tắt nguyên văn yêu cầu khách (không đưa qua Gemini). | Chuyển ngay trong vòng **30 phút** từ lúc đọc ticket. | Quá hạn xác nhận: `Trưởng nhóm CSKH` liên hệ trực tiếp đầu mối bộ phận nhận để đảm bảo ca không bị treo. |
| **Đường lui khi AI lỗi / không đủ căn cứ (`Fallback`)** | Gemini gián đoạn truy cập, báo `"Không đủ căn cứ"`, hoặc sinh nội dung sai chính sách/vượt thẩm quyền. | `CSKH tuyến 1` | Tự xử lý theo quy trình thủ công + gắn thẻ báo `Ops/KB Owner` / `Trưởng nhóm CSKH`. | Mã ticket, loại lỗi (không truy cập / thiếu căn cứ / sai chính sách), đoạn prompt/KB đã dùng (đã ẩn danh). | Xử lý xong ticket theo SLA thường; ghi thẻ báo lỗi trong ngày. `Ops/KB Owner` rà sửa lỗi lặp trong **2 ngày làm việc**. | Dùng ngay **mẫu phản hồi tĩnh trong KB** (`W1`, `W3`) hoặc **form điền tay 4 mục** (`W2`) để hoàn tất ca an toàn; nếu mẫu prompt lỗi lặp ≥ 2 lần/tuần thì tạm dừng mẫu đó. |

### 5.3. Kiểm thử luồng qua 3 tình huống (Walkthrough)

| Kịch bản thử nghiệm | Đường đi qua TO-BE & Điểm kiểm soát | Ai xử lý & Đường lui | Kết quả kiểm tra thiết kế |
|---|---|---|---|
| **1. Ca chuẩn** *(Khách hỏi chính sách đổi trả có sẵn trong KB còn hiệu lực — `W1`; hoặc lỗi kỹ thuật đủ bước tái hiện — `W2`)* | Ticket vào → CSKH xác nhận trong phạm vi & chọn đoạn KB còn hạn → lọc PII theo checklist nhanh → dán vào Mẫu Prompt `W1`/`W2` (`Delegated`) → Gemini trả nháp kèm trích dẫn căn cứ → CSKH đối chiếu Checklist 3 điểm (`Just Me`) → chỉnh nhẹ và gửi khách / chuyển Tier 2. | `CSKH tuyến 1` làm chủ từ đầu đến cuối; `Phụ trách QA` hậu kiểm theo mẫu tuần. | Luồng thông suốt, rõ bước AI và bước người, giảm thao tác nghĩ prompt và viết lại. |
| **2. Ca thiếu dữ liệu** *(Khách mô tả lỗi mơ hồ không có bước tái hiện ở `W2`, hoặc chính sách chưa có trong KB ở `W1`)* | **Bị chặn ngay ở kiểm soát Trước:** CSKH phát hiện thiếu thông tin đầu vào nên **không dán bừa lên Gemini để đoán**. Nếu đã dán, Mẫu Prompt buộc Gemini trả `"Không đủ căn cứ"`. | - Với `W2` thiếu thông tin từ khách: `CSKH tuyến 1` dùng mẫu hỏi bổ sung gửi khách, chưa chuyển Tier 2.<br>- Với `W1` thiếu/mâu thuẫn KB: `CSKH tuyến 1` chuyển `Trưởng nhóm CSKH` chốt câu trả lời và gắn thẻ cho `Ops/KB Owner` cập nhật KB. | Không có ca thiếu dữ liệu nào bị đẩy bừa qua AI hay chuyển thiếu thông tin sang Tier 2. |
| **3. Ca AI trả sai nhưng nghe hợp lý** *(Gemini tự thêm điều khoản hoàn tiền 100% trong 30 ngày ở `W1`/`W3` dù đoạn KB dán vào chỉ ghi 7 ngày)* | **Bị chặn ở kiểm soát Khi có đầu ra:** CSKH chạy Checklist 3 điểm, đối chiếu phần trích dẫn với đoạn KB gốc → phát hiện chi tiết "30 ngày" không có trong KB → **hủy/sửa đoạn sai**, không gửi. Nếu lỡ lọt ra ngoài và bị phát hiện qua QA/khách phản hồi → kích hoạt kiểm soát Sau. | - Chặn kịp: `CSKH tuyến 1` dùng mẫu tĩnh KB để gửi đúng hạn và ghi nhận vào kênh báo lỗi AI.<br>- Nếu đã lọt: `Trưởng nhóm CSKH` gửi đính chính trong **2 giờ làm việc** *(Đề xuất)*; lỗi lặp ≥ 2 lần/tuần → tạm tắt mẫu prompt để `Ops/KB Owner` chỉnh sửa. | Có rào chặn trước khi gửi và có cơ chế thu hồi/ngắt mạch nếu lọt lỗi; không giao trách nhiệm mặc định cho AI. |

---

## 6. Lộ trình 30–60–90

> *Lưu ý: Các mốc 30–60–90 ngày là lộ trình triển khai đề xuất sau khi phê duyệt kế hoạch, **không phải hạn nộp bài lab**.*

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu cần xem | Điều kiện qua mốc | Việc làm nếu không qua |
|---|---|---|---|---|---|
| **0–30 ngày**<br>*(Khóa nền, đo baseline & pilot hẹp)* | 1. **Tuần 1 (Ngày 7):** Đo baseline trên 15–20 ticket hợp lệ + chấm 15–20 bản nháp AI thô + hỏi nhanh ẩn danh 3–5 CSKH để kiểm chứng `A1`, `A2` và rà ngày hiệu lực KB.<br>2. **Tuần 2:** Ban hành bộ 3 mẫu prompt (`W1`–`W3`), checklist 3 điểm, quy định PII và kênh báo lỗi.<br>3. **Tuần 3–4:** Chạy pilot hẹp trên 3–5 CSKH tuyến 1. | `Trưởng nhóm CSKH` (chủ trì baseline & pilot); `Ops/KB Owner` (rà KB, ban hành mẫu & quy định PII); `Phụ trách QA` (chấm mẫu AI thô). | Số đo baseline (`M1`–`M5`); tỷ lệ bài KB còn hiệu lực; biên bản kiểm tra tuân thủ PII; nhật ký lỗi 2 tuần đầu pilot. | Có đủ số baseline đáng tin cậy; **0 sự cố rò rỉ PII**; xác nhận được `A1`/`A2` là nguyên nhân chính; nhóm pilot chạy thông suốt đủ 3 bước kiểm soát. | Nếu KB lỗi thời diện rộng → dừng pilot để `Ops/KB Owner` cập nhật KB trước. Nếu xảy ra rò rỉ PII → tạm khóa dùng Gemini web, siết bước lọc đầu vào. Nếu chưa đủ mẫu baseline → gia hạn đo thêm 1 tuần, chưa mở rộng. |
| **31–60 ngày**<br>*(Vận hành pilot ổn định, QA & tinh chỉnh)* | 1. Duy trì pilot 4 tuần liên tục trên nhóm thử nghiệm cho `W1`–`W3`.<br>2. QA hậu kiểm hằng tuần *(Đề xuất: 15–20% ca có dùng AI hoặc ≥ 15 ca/tuần)*.<br>3. Rà soát lỗi lặp định kỳ 2 tuần/lần để chỉnh sửa mẫu prompt, KB và phiếu bàn giao `W2`. | `Trưởng nhóm CSKH` (điều phối, xử lý ngoại lệ, đánh giá mốc 60); `Phụ trách QA` (chấm chất lượng); `Ops/KB Owner` (sửa KB/prompt); `Kỹ thuật tuyến 2` (phản hồi chất lượng ca `W2`). | Chuỗi số liệu theo tuần của `M1`, `M2`, `M3`, `M4`, `M5` (tách riêng theo `W1`, `W2`, `W3`); danh sách lỗi lặp và thời gian đóng lỗi. | Không có sự cố nghiêm trọng (`M5 = 0`); chất lượng bản nháp (`M1`) và tỷ lệ lỗi/trả ngược (`M4`) đạt ngưỡng pilot; tỷ lệ phải viết lại lớn (`M2`) giảm rõ so với baseline. | Nếu có sự cố rủi ro/PII hoặc `M4` xấu đi → tạm dừng dùng Gemini cho workflow bị lỗi, quay về đường lui thủ công. Nếu chất lượng đạt nhưng thao tác vẫn chậm (`M3` không giảm) → giữ nguyên phạm vi pilot để rút gọn mẫu prompt hoặc chỉ giữ 1 workflow hiệu quả nhất thay vì mở rộng. |
| **61–90 ngày**<br>*(Đánh giá giá trị & quyết định mở rộng)* | 1. Tổng kết so sánh trước–sau (baseline vs. pilot) trên cùng đơn vị quan sát, tách riêng từng `W1`–`W3`.<br>2. Hoàn thiện SOP vận hành, lịch rà soát KB định kỳ và phân công owner QA dài hạn.<br>3. Họp chốt quyết định **Mở rộng / Thu hẹp / Dừng** theo luật ở Mục 9. | `Trưởng nhóm CSKH` (tổng hợp & đề xuất quyết định); `Ops/KB Owner` (chốt SOP & lịch bảo trì KB); `Quản lý CSKH` (phê duyệt mở rộng). | Báo cáo so sánh trước–sau toàn kỳ 60 ngày của `M1`–`M5`; phân tích tải công việc QA và lịch sử lỗi lặp. | Đạt đồng thời cả 3 nhóm tiêu chí: An toàn (`M5 = 0`, `M4` không tăng), Chất lượng (`M1` đạt target), Hiệu quả workflow (`M2` giảm, `M3` cải thiện so với baseline) và đã chốt được owner duy trì KB/QA. | **Không mở rộng toàn đội.** Áp dụng luật Mục 9: hoặc thu hẹp chỉ vận hành chính thức cho workflow chứng minh được giá trị (ví dụ `W2`), hoặc dừng dùng Gemini web và đề xuất phương án tích hợp trực tiếp vào công cụ ticket trong giai đoạn sau. |

---

## 7. Khối A · Chẩn đoán – Can thiệp

| A# | Triệu chứng | Vùng | Workflow | Bằng chứng & hạn chế | Nguyên nhân gốc | Framework | Can thiệp chính | Owner | Dấu hiệu hoàn thành | Chỉ số liên kết (`M#` nháp) |
|---|---|---|---|---|---|---|---|---|---|---|
| **A1** | CSKH tuyến 1 thường bỏ qua Gemini để tự viết tay, hoặc lấy bản nháp xong vẫn phải tra lại KB và viết lại gần như toàn bộ (`Chưa đo định lượng`). | Workflow | `W1`, `W2`, `W3` | *Bằng chứng:* Rà soát thiết kế quy trình hiện tại (chuyển qua lại 3 nơi Ticket ↔ KB ↔ Gemini web, không có mẫu đầu vào). *Hạn chế:* Chưa bấm giờ định lượng; có giả thuyết phụ về kỹ năng dùng AI. *Kế hoạch kiểm:* Quan sát & bấm giờ 15–20 ticket (3–5 CSKH, xong Ngày 7). | Gemini tách rời khỏi quy trình xử lý ticket và thiếu bộ mẫu prompt/ngữ cảnh chuẩn theo từng loại ca, làm chi phí thao tác (lọc PII, copy-paste, nghĩ prompt) cao hơn tự viết tay. | **Mollick** (`Just Me` / `Delegated` / `Automated`) — tách rõ bước người giữ (lọc phạm vi, chọn KB, phê duyệt) với bước giao AI nháp, không bật `Automated` ở pilot. | Ban hành **Bộ 3 mẫu Prompt + Khung đầu vào chuẩn** (`W1`–`W3`) kèm checklist lọc PII 30 giây đặt ngay cạnh công cụ làm việc và bảng phân vai người–AI. | `Ops/KB Owner` (tạo mẫu); `Trưởng nhóm CSKH` (duyệt & triển khai). | Bộ 3 mẫu prompt + hướng dẫn phân vai được ban hành và chạy thử thành công trên 5 ca mẫu/workflow *(Đề xuất)*. | - **M2** *(Cấp workflow)*: Tỷ lệ ca dùng nháp AI không phải viết lại quá 50% nội dung<br>- **M3** *(Cấp workflow)*: Thời gian xử lý trung vị mỗi ticket hợp lệ (`W1`–`W3`)<br>- **M1** *(Cấp sản phẩm)*: Tỷ lệ bản nháp AI thô đạt Checklist 3 điểm |
| **A2** | CSKH tuyến 1 ngại rủi ro AI trả lời sai nghe hợp lý nên bỏ qua AI hoặc tự viết lại toàn bộ trước khi gửi/chuyển cấp (`Chưa đo định lượng`). | Tin cậy | `W1`, `W2`, `W3` | *Bằng chứng:* Rà soát quy trình hiện tại (chưa có danh mục ca được/không được dùng AI, chưa bắt buộc đối chiếu KB gốc, chưa có kênh báo lỗi AI). *Hạn chế:* Chưa đo tỷ lệ hallucination thực tế; cần kiểm song song độ cập nhật của KB. *Kế hoạch kiểm:* QA chấm 15–20 bản nháp AI thô + hỏi nhanh ẩn danh 3–5 CSKH (xong Ngày 7). | Thiếu ranh giới rõ giữa AI tạo nháp và người phê duyệt, thiếu kiểm soát căn cứ chính sách trước khi gửi và thiếu cơ chế xử lý lỗi lặp. | **Chuỗi kiểm soát tin cậy (Trước – Khi có đầu ra – Sau)** — đặt rào chặn PII/phạm vi, buộc trích dẫn căn cứ + Checklist 3 điểm, và QA hậu kiểm + ngắt mạch lỗi lặp. | Thiết lập **Kiểm soát 3 thời điểm**, tách bước tạo nháp (`Delegated`) khỏi bước phê duyệt (`Just Me`), quy định trích dẫn nguồn/báo `"Không đủ căn cứ"`, đường lui thủ công và kênh báo lỗi lặp có SLA. | `Trưởng nhóm CSKH` (duyệt, QA, xử lý sự cố); `Ops/KB Owner` (KB & PII); `CSKH tuyến 1` (đối chiếu từng ca). | Ban hành đủ danh mục ca cấm dùng AI, Checklist 3 điểm, quy tắc buộc trích dẫn, quy trình đường lui và kênh báo lỗi lặp có owner + SLA. | - **M1** *(Cấp sản phẩm)*: Tỷ lệ bản nháp AI thô đạt Checklist 3 điểm ngay lần đầu<br>- **M5** *(Cấp sản phẩm / Kiểm soát rủi ro)*: Số sự cố nghiêm trọng (rò rỉ PII hoặc sai chính sách lọt ra khách)<br>- **M4** *(Cấp workflow)*: Tỷ lệ ca lỗi sau xử lý (mở lại do sai chính sách hoặc Tier 2 trả ngược)<br>- **M2** *(Cấp workflow)*: Tỷ lệ ca dùng nháp AI không phải viết lại quá 50% nội dung |

---

## 8. Khối B · Đo lường – Quyết định

*(Người 3 điền)*

---

## 9. Mốc và luật quyết định Tiếp tục / Sửa / Dừng

*(Người 3 điền)*
