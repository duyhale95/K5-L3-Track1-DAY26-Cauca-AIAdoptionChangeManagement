# Chia việc tuần tự cho 3 người · Day26 AI Adoption & Change Management

Ba người làm **nối tiếp nhau**: Người 1 → Người 2 → Người 3 → Người 1 rà và nộp. Mỗi người có phần **Giao việc** để đọc, phần **Prompt AI** để dán vào AI agent, và **Bàn giao** để người sau kiểm khi nhận việc.

## 0. Quy ước chung (cả nhóm đọc trước)

- **Thứ tự:** chưa nhận bàn giao thì chưa bắt đầu. Trong lúc chờ, đọc trước các doc của phần mình và gom bằng chứng (đã ẩn danh) gửi Người 1.
- **Git:** làm trên fork của nhóm trưởng. Chạy `git pull` trước khi làm; commit có tiền tố `[N1]`, `[N2]` hoặc `[N3]`; push xong mới báo người sau.
- **Mã dùng chung:** `W#` là workflow, `A#` là nguyên nhân và can thiệp đi kèm, `M#` là chỉ số. Mã đã đặt thì không đổi tên.
- **Không bịa số:** chưa có số thì ghi `Chưa đo` kèm người đo, cách đo và ngày dự kiến. Chỉ đưa dữ liệu đã ẩn danh vào repo ([RULES.md](../RULES.md)).
- **Chỉ sửa mục của mình** trong `report/dashboard-v2.md`. Thấy lỗi ở mục người khác thì nhắn người đó sửa.

| | Người 1 · Nhóm trưởng, điều phối, bằng chứng | Người 2 · Workflow | Người 3 · Đo lường và quyết định |
|---|---|---|---|
| **Phút** | 0–40, và 110–120 để rà, nộp | 40–80 | 80–110 |
| **Docs** | [01](01-de-bai-va-chuan-bi.md), [02](02-khoa-pham-vi.md), [03](03-chan-doan.md) | [04](04-thiet-ke-can-thiep.md), [05](05-do-luong-va-dashboard.md) (Khối A) | [05](05-do-luong-va-dashboard.md), [06](06-memo-va-nop-bai.md) |
| **Viết vào** | `TEAM.md`; dashboard mục 1–3 | dashboard mục 4–7 (Khối A), tên nháp M# | dashboard mục 8–9; `report/decision-memo.md`; link trong `README.md` |
| **Rubric** | P1, P2, C1, C2, C3 (40đ) | T1, T2, T3 (25đ) | D1, D2, D3, M1, M2 (35đ) |

## 1. Khung `report/dashboard-v2.md` (Người 1 tạo)

```markdown
# Dashboard Hành Động v2 · <Tên nhóm>

## 1. Phạm vi            <!-- N1 -->
## 2. Triệu chứng và đơn vị quan sát   <!-- N1 -->
## 3. Chẩn đoán: quét 5 vùng, nguyên nhân gốc, framework   <!-- N1 -->
## 4. Workflow AS-IS / TO-BE và phân công người–AI   <!-- N2 -->
## 5. Kiểm soát tin cậy và bàn giao   <!-- N2 -->
## 6. Lộ trình 30–60–90   <!-- N2 -->
## 7. Khối A · Chẩn đoán – Can thiệp   <!-- N2, cột M# nháp -->
## 8. Khối B · Đo lường – Quyết định   <!-- N3 -->
## 9. Mốc và luật quyết định Tiếp tục / Sửa / Dừng   <!-- N3 -->
```

---

## 2. Người 1: Điều phối, phạm vi và chẩn đoán (phút 0–40)

### Giao việc

| Việc | Ghi vào | Rubric | Xong khi |
|---|---|---|---|
| Điền tên nhóm, nhóm trưởng, 3 dòng thành viên và cột phân công | `TEAM.md` | Bắt buộc | Không còn dòng mẫu `…` ở bảng thành viên |
| Tạo khung dashboard (mục 1 ở trên) | `report/dashboard-v2.md` | | Đủ 9 mục |
| Chốt 1 công cụ AI và 1 nhóm người dùng; tách rõ người dùng, người quyết định, người giữ dữ liệu, người nhận ca chuyển cấp; nêu mục tiêu công việc | Mục 1 | P1 | Một câu nói được: "Công cụ nào, cho ai, vướng ở bước nào" |
| 2–4 workflow `W1…W4`, mỗi cái đủ 6 trường: tên, điểm bắt đầu, đầu vào, các bước hiện tại, đầu ra/điểm kết thúc, ngoài phạm vi | Mục 1 | P1 | Phân biệt được các W# chỉ nhờ tên |
| Triệu chứng viết theo mẫu: ai, ở bước nào, dấu hiệu gì, trong phạm vi nào; kèm đơn vị quan sát và quy tắc đưa vào/loại ra | Mục 2 | P2 | Là điều quan sát hoặc đo được, không phải giả thuyết |
| Quét 5 vùng (Sẵn sàng, Workflow, Con người, Tin cậy, Đo lường): tín hiệu đã thấy, điều chưa biết, nhãn `Có tín hiệu / Chưa thấy / Chưa đủ dữ liệu` | Mục 3 | C1 | Đủ 5 dòng |
| Chọn 1–2 nguyên nhân `A1`, `A2`, mỗi cái có bằng chứng (loại, phạm vi, mẫu số, hạn chế) và cách giải thích khác | Mục 3 | C2 | Nguyên nhân giải thích được triệu chứng, không lặp lại triệu chứng |
| Chọn framework (Readiness, Mollick, ADKAR, Chuỗi kiểm soát tin cậy) kèm lý do và điều nó làm thay đổi trong thiết kế | Mục 3 | C3 | Bỏ tên framework đi, lập luận vẫn đứng được |

### Prompt AI

```text
Bạn là trợ lý cho bài lab nhóm "K5-L3-Track1-Day26 AI Adoption & Change Management".
Vai của tôi: Người 1 – Nhóm trưởng / Điều phối + Bằng chứng. Tôi làm phút 0–40, là người đầu tiên.

BỐI CẢNH (đọc trước khi làm):
- README.md, RUBRIC.md, RULES.md, TEAM.md
- docs/01-de-bai-va-chuan-bi.md, docs/02-khoa-pham-vi.md, docs/03-chan-doan.md
- docs/PROMPTS-chia-viec.md (mục 0 và 1)

TÌNH HUỐNG (tôi điền):
- Công cụ AI + chức năng liên quan: {{...}}
- Nhóm người dùng chính: {{...}}
- Công việc / mục tiêu đầu ra: {{...}}
- Cách làm hiện tại (các bước, ai làm): {{...}}
- Triệu chứng quan sát được: {{...}}
- Bằng chứng đã có (ĐÃ ẨN DANH: số tổng hợp, ghi chú quan sát, phỏng vấn ngắn theo vai trò, kết quả QA): {{...}}
- Thành viên (họ tên, MSSV): {{...}}

NHIỆM VỤ:
1. Điền TEAM.md: tên nhóm, nhóm trưởng, bảng 3 thành viên + cột phân công theo docs/PROMPTS-chia-viec.md.
2. Tạo report/dashboard-v2.md đúng khung 9 mục.
3. Mục 1 Phạm vi (P1): 1 công cụ, 1 nhóm người dùng, phân biệt các vai liên quan, mục tiêu; bảng W1–W4 đủ 6 trường.
4. Mục 2 Triệu chứng (P2): ai – bước – dấu hiệu – phạm vi; đơn vị quan sát; quy tắc đưa vào/loại ra.
5. Mục 3 Chẩn đoán (C1, C2, C3): bảng quét 5 vùng có nhãn; A1/A2 với bằng chứng, hạn chế,
   cách giải thích khác; framework đã chọn + lý do + nó thay đổi thiết kế thế nào.

LUẬT BẮT BUỘC:
1. KHÔNG tạo ra số liệu, trích dẫn phỏng vấn, log hay kết quả. Chỉ dùng dữ liệu tôi đưa ở trên.
   Thiếu thì ghi "Chưa đo"/"Chưa đủ dữ liệu" + cách kiểm, hoặc HỎI TÔI.
2. Chỉ sửa TEAM.md và mục 1–3 của report/dashboard-v2.md. Mục 4–9 để trống.
3. Không ghi tên cá nhân trong dữ liệu; mô tả theo vai trò.
4. Tiếng Việt, bảng Markdown, ngắn gọn.

KHI XONG: tự chấm P1, P2, C1, C2, C3 theo RUBRIC.md (Đủ / Một phần / Không đạt), liệt kê chỗ thiếu,
rồi viết "Ghi chú bàn giao cho Người 2" (5–8 gạch đầu dòng: W# nào quan trọng nhất, A1/A2 là gì,
framework gợi ý gì cho thiết kế, chỗ nào còn là giả thuyết).
```

### Bàn giao 1 (Người 2 kiểm khi nhận)

- [ ] `TEAM.md` đã có đủ 3 người.
- [ ] Mục 1–3 đã đủ; mỗi W# có điểm bắt đầu và điểm kết thúc.
- [ ] A1/A2 có bằng chứng; chỗ nào còn là giả thuyết đã được đánh dấu.
- [ ] Đã commit `[N1]` và push. Ghi chú bàn giao đã gửi vào nhóm chat.

---

## 3. Người 2: Workflow và thiết kế can thiệp (phút 40–80)

### Giao việc

| Việc | Ghi vào | Rubric | Xong khi |
|---|---|---|---|
| Với mỗi A#: thay đổi ở bước nào, ai làm, điều kiện hoàn thành | Mục 4, mục 7 | T1 | Mỗi can thiệp nối với A1 hoặc A2 |
| AS-IS và TO-BE cho từng W#, cùng điểm bắt đầu/kết thúc; W# nào không đổi thì nói lý do | Mục 4 | T1 | Theo được một ca đi qua cả hai luồng |
| Phân công người–AI theo Mollick (Just Me / Delegated / Automated); tách bước tạo nháp khỏi bước phê duyệt; ghi rõ ai có thẩm quyền với ngoại lệ | Mục 4 | T1 | Mỗi bước có owner |
| Kiểm soát ở 3 thời điểm: trước khi AI xử lý, khi có đầu ra, sau khi dùng; mỗi kiểm soát có owner và dấu hiệu theo dõi | Mục 5 | T2 | |
| Bàn giao: điều kiện kích hoạt, người chuyển, người nhận, thông tin tối thiểu, hạn, phương án quá hạn; đường lui khi AI sai hoặc không trả lời | Mục 5 | T2 | Thử qua 3 ca: chuẩn, thiếu dữ liệu, AI sai nhưng nghe hợp lý |
| Lộ trình 30–60–90: mỗi mốc có việc phải xong, người phụ trách, dữ liệu cần xem, điều kiện qua, việc làm nếu không qua | Mục 6 | T3 | Đủ 5 cột × 3 mốc |
| Khối A: A#, triệu chứng, vùng, W#, bằng chứng, nguyên nhân, framework, can thiệp, owner, dấu hiệu hoàn thành, **M# nháp** (ít nhất 1 cấp sản phẩm, 1 cấp workflow) | Mục 7 | chuẩn bị cho D1 | Đây là dashboard v1 |

### Prompt AI

```text
Bạn là trợ lý cho bài lab nhóm "K5-L3-Track1-Day26 AI Adoption & Change Management".
Vai của tôi: Người 2 – Workflow. Tôi làm phút 40–80, sau Người 1.

BỐI CẢNH (đọc trước khi làm):
- RUBRIC.md, RULES.md, docs/04-thiet-ke-can-thiep.md, docs/05-do-luong-va-dashboard.md (phần Khối A)
- docs/PROMPTS-chia-viec.md (mục 0, 1, 3)
- report/dashboard-v2.md mục 1–3 (Người 1 đã viết; KHÔNG sửa các mục này)

TÌNH HUỐNG: đọc mục 1–3 của report/dashboard-v2.md.
Ghi chú bàn giao từ Người 1: {{dán vào}}
Thông tin thêm tôi biết về quy trình (ai nhận việc, kênh chuyển, thời hạn): {{...}}

NHIỆM VỤ:
1. Mục 4 (T1): mỗi A# nối với một thay đổi (bước, người làm, điều kiện xong); bảng AS-IS/TO-BE cho từng W#
   (bắt đầu/kết thúc, từng bước, bàn giao, đường lui); gắn từng bước TO-BE với Just Me / Delegated / Automated;
   tách bước tạo nháp khỏi bước phê duyệt.
2. Mục 5 (T2): bảng kiểm soát ở 3 thời điểm (trước / khi có đầu ra / sau), mỗi dòng có owner và dấu hiệu theo dõi;
   bảng bàn giao (điều kiện, người chuyển, người nhận, thông tin tối thiểu, hạn, phương án quá hạn).
   Chạy thử với 3 ca: ca chuẩn, ca thiếu dữ liệu, ca AI trả sai nghe hợp lý. Chỗ nào chưa rõ ai xử lý thì bổ sung.
3. Mục 6 (T3): lộ trình 0–30 / 31–60 / 61–90, cột: việc phải xong, người phụ trách, dữ liệu xem, điều kiện qua,
   việc làm nếu không qua.
4. Mục 7 Khối A: một dòng cho mỗi A#, các cột theo docs/05, cột "Chỉ số liên kết" ghi mã M# nháp kèm tên ngắn
   và cấp (sản phẩm/workflow). Phải có ít nhất 1 M# cấp sản phẩm và 1 M# cấp workflow.

LUẬT BẮT BUỘC:
1. KHÔNG tạo ra số liệu hay kết quả. Thời hạn hay ngưỡng mà nhóm chưa thống nhất thì ghi "Đề xuất" hoặc HỎI TÔI.
2. Chỉ sửa mục 4–7. Giữ nguyên mã W#, A# của Người 1.
3. Không giao mặc định cho AI các quyết định có tác động lớn hoặc ngoại lệ.
4. Tiếng Việt, bảng Markdown, ngắn gọn.

KHI XONG: tự chấm T1, T2, T3 theo RUBRIC.md, liệt kê chỗ thiếu, rồi viết "Ghi chú bàn giao cho Người 3"
(danh sách M# nháp, mỗi cái đo can thiệp nào, dữ liệu nào đã có hoặc chưa có, ai có thể làm owner).
```

### Bàn giao 2 (Người 3 kiểm khi nhận)

- [ ] Mỗi W# có cả AS-IS lẫn TO-BE; mỗi bàn giao có người nhận và đường lui.
- [ ] Lộ trình có đủ 3 mốc × 5 cột.
- [ ] Khối A: mỗi dòng A# có ít nhất 1 M#; có cả M# cấp sản phẩm lẫn cấp workflow.
- [ ] Đã commit `[N2]` và push. Ghi chú bàn giao đã gửi.

---

## 4. Người 3: Đo lường, quyết định và memo (phút 80–110)

### Giao việc

| Việc | Ghi vào | Rubric | Xong khi |
|---|---|---|---|
| Khối B: M#, cấp, định nghĩa, công thức (tử số/mẫu số, đơn vị; với thời gian thì ghi điểm đầu/cuối và trung vị hay trung bình), baseline hoặc `Chưa đo` (người đo, cách lấy mẫu, ngày), target, ngưỡng, dữ liệu đo (nguồn, trường, tần suất), kỳ đo, owner, hành động khi xấu | Mục 8 | D2 | Không ô nào để trống; không dùng 0 thay cho ô trống |
| Đối chiếu: mỗi A# có M#, mỗi M# được nhắc đều có trong Khối B; đủ 2 cấp; không chỉ đếm lượt dùng | Mục 7–8 | D1 | Báo Người 2 nếu cần sửa Khối A |
| Luật Tiếp tục / Sửa / Dừng theo thứ tự: rủi ro buộc dừng → dưới target hoặc thiếu bằng chứng thì sửa/đo lại → đủ điều kiện mới tiếp tục (tách pilot với mở rộng). Mỗi luật có chỉ số kích hoạt, kỳ đo, hành động, người làm, mốc kiểm lại. Nêu quy tắc khi các chỉ số trái chiều (chất lượng/rủi ro được ưu tiên hơn tốc độ/lượt dùng) | Mục 9 | D3 | |
| Memo 5 ý: (0) mở đầu bằng quyết định, đã đo hay có điều kiện; (1) triệu chứng và nguyên nhân; (2) bằng chứng và framework; (3) can thiệp chính; (4) quyết định và căn cứ theo M#; (5) việc tiếp theo: ai, gì, hạn, cách kiểm lại. Cuối memo có mục "Sử dụng AI" | `report/decision-memo.md` | M1, M2 | Phạm vi, mã, ngưỡng khớp dashboard |
| Thêm link 2 sản phẩm vào README của fork | `README.md` | Nộp bài | |

### Prompt AI

```text
Bạn là trợ lý cho bài lab nhóm "K5-L3-Track1-Day26 AI Adoption & Change Management".
Vai của tôi: Người 3 – Đo lường & Quyết định. Tôi làm phút 80–110, sau Người 2.

BỐI CẢNH (đọc trước khi làm):
- RUBRIC.md, RULES.md, SUBMISSION.md, docs/05-do-luong-va-dashboard.md, docs/06-memo-va-nop-bai.md
- docs/PROMPTS-chia-viec.md (mục 0, 1, 4)
- report/dashboard-v2.md mục 1–7 (Người 1 và 2 đã viết; KHÔNG sửa, chỉ báo lỗi)

Ghi chú bàn giao từ Người 2: {{dán vào}}
Dữ liệu đo thật đã có (ĐÃ ẨN DANH, ghi kỳ và mẫu số): {{... hoặc "chưa có"}}

NHIỆM VỤ:
1. Mục 8 Khối B (D1, D2): mỗi M# trong Khối A thành một dòng, đủ các cột: cấp, định nghĩa, công thức + đơn vị,
   baseline (hoặc "Chưa đo" + người đo + cách lấy mẫu + ngày dự kiến), target, ngưỡng hành động, dữ liệu đo,
   kỳ đo, owner, hành động khi xấu (không dùng "tiếp tục theo dõi" làm hành động duy nhất).
2. Kiểm liên kết A# ↔ M#; liệt kê chỗ lệch để tôi báo Người 2.
3. Mục 9 (D3): luật Tiếp tục / Sửa / Dừng theo thứ tự ưu tiên rủi ro → chất lượng → tốc độ/lượt dùng;
   mỗi luật có chỉ số/sự cố kích hoạt, kỳ đo, hành động, người làm, mốc kiểm lại; tách "tiếp tục pilot" với "mở rộng".
4. Tạo report/decision-memo.md (M1, M2) theo 5 ý của docs/06; dẫn đúng mã M#; nếu chưa đo thì viết là
   "đề xuất có điều kiện". Cuối memo thêm mục "Sử dụng AI": dùng vào việc gì, giữ/sửa gì, kiểm lại bằng cách nào
   ({{nhóm điền}}).
5. Thêm vào README.md một mục "Bài làm của nhóm" có link tới report/dashboard-v2.md và report/decision-memo.md.

LUẬT BẮT BUỘC:
1. KHÔNG tạo ra số liệu baseline hay kết quả pilot. Số nào không có trong dữ liệu tôi đưa thì ghi "Chưa đo".
   Target là mục tiêu, không phải kết quả.
2. Chỉ sửa mục 8–9 của dashboard, decision-memo.md và README.md.
3. Memo ngắn (khoảng 1 trang), phải khớp dashboard về phạm vi, mã, ngưỡng và quyết định.
4. Tiếng Việt.

KHI XONG: tự chấm D1, D2, D3, M1, M2 theo RUBRIC.md, liệt kê chỗ thiếu, rồi viết "Ghi chú bàn giao cho Người 1 (rà và nộp)".
```

### Bàn giao 3 (Người 1 kiểm khi nhận)

- [ ] Mỗi M# trong Khối B đủ cột; số chưa đo đã ghi rõ là `Chưa đo`.
- [ ] Có luật Tiếp tục / Sửa / Dừng và quy tắc ưu tiên khi chỉ số trái chiều.
- [ ] Memo có quyết định ở dòng đầu, đủ 5 ý và mục "Sử dụng AI".
- [ ] README đã có link. Đã commit `[N3]` và push.

---

## 5. Người 1: Phản biện chéo và nộp bài (phút 110–120)

### Giao việc

1. Chọn ngẫu nhiên một dòng A#, lần sang M# rồi tới memo, và hỏi 4 câu của [doc 06](06-memo-va-nop-bai.md):
   - Điều gì cho thấy đây là nguyên nhân, không chỉ là triệu chứng?
   - Không có quyền dùng dữ liệu hoặc AI trả sai thì ca đi đâu, ai duyệt?
   - Ngưỡng nào làm đổi quyết định, đo trên mẫu nào, lúc nào?
   - Nếu nhanh hơn nhưng phải làm lại nhiều hơn thì xử lý thế nào?
2. Chỗ nào trả lời không được thì nhắn đúng người phụ trách mục đó sửa ngay.
3. Rà [checklist trong RUBRIC](../RUBRIC.md#checklist-tự-kiểm-trước-khi-nộp); xóa dữ liệu không được công bố.
4. Nhắc cả 3 người tự viết mục INDIVIDUAL trong `TEAM.md` (mẫu ở mục 6 bên dưới), rồi xóa các dòng mẫu.
5. Kiểm tra tên fork `K5-L3-Track1-DAY26-TenNhom-AIAdoptionChangeManagement`, mở thử dashboard, memo và TEAM.md trên GitHub, nộp **một link fork** lên LMS trước 23:59.

### Prompt AI

```text
Bạn là người phản biện cho bài lab nhóm "K5-L3-Track1-Day26 AI Adoption & Change Management".
CHỈ ĐỌC và RÀ, không tự viết thêm nội dung phân tích.

Đọc: RUBRIC.md, SUBMISSION.md, RULES.md, docs/06-memo-va-nop-bai.md, TEAM.md, README.md,
report/dashboard-v2.md, report/decision-memo.md.

Làm:
1. Chấm từng tiêu chí P1…M2 (Đủ / Một phần / Không đạt) và chỉ đúng dòng/mục làm căn cứ.
2. Lần theo chuỗi triệu chứng → bằng chứng → A# → can thiệp → M# → quyết định; báo chỗ đứt.
3. Kiểm nhất quán giữa dashboard và memo: phạm vi, mã M#, đơn vị, mẫu số, ngưỡng, quyết định.
4. Tìm số liệu không có nguồn hoặc trông như số bịa, dữ liệu có thể định danh, dòng mẫu "…" còn sót trong TEAM.md.
5. Đặt 4 câu hỏi phản biện của docs/06 cho một dòng A# chọn ngẫu nhiên.
Trả về danh sách sửa, sắp theo số điểm rubric bị ảnh hưởng, ghi rõ người phụ trách (N1/N2/N3) cho từng mục.
```

---

## 6. Phụ lục: mẫu INDIVIDUAL trong `TEAM.md`

```markdown
### HoVaTen-MSSV

- **Công việc đã làm:** Người {1/2/3}: {các mục đã viết trong dashboard/memo}
- **Minh chứng:** report/dashboard-v2.md mục {…}; commit `[N{1/2/3}] …`
- **Điều đã học:** {1–2 câu, tự viết}
```
