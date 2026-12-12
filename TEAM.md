# TEAM — Danh sách thành viên nhóm

**Bắt buộc:** giữ tệp `TEAM.md` ở thư mục gốc của fork nộp bài. Liệt kê đầy đủ mọi thành viên, **bao gồm nhóm trưởng**. Thêm hoặc bớt dòng cho đúng số người thực tế; không để dòng điền mẫu trong bản nộp.

- **Tên nhóm:** Cauca
- **Nhóm trưởng:** Đoàn Công Hải

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Đoàn Công Hải | 2A202603739 | Nhóm trưởng · Điều phối & Bằng chứng | Khóa phạm vi (P1, P2), chẩn đoán 5 vùng & nguyên nhân (C1–C3), phản biện chéo & nộp bài |
| 2 | Hà Lê Duy | 2A202603851 | Workflow & Thiết kế can thiệp | Vẽ AS-IS/TO-BE, phân công người–AI, kiểm soát & bàn giao, lộ trình 30–60–90, Khối A (T1–T3) |
| 3 | Nguyễn Thiên Bảo | 2A202603861 | Đo lường & Quyết định | Hoàn thiện Khối B, luật Tiếp tục/Sửa/Dừng, viết `decision-memo.md`, cập nhật link `README.md` (D1–D3, M1–M2) |

## INDIVIDUAL — Đóng góp của từng thành viên

Thêm một mục cho mỗi người trong bảng, kể cả nhóm trưởng. Ghi việc thực tế đã làm, không chỉ chép lại phân công ban đầu. Không cần tạo tệp riêng cho từng người.

### Đoàn Công Hải - 2A202603739

- **Công việc đã làm:** Người 1: khởi tạo `TEAM.md` và khung 9 mục cho `report/dashboard-v2.md`; hoàn thiện mục 1 (Phạm vi), mục 2 (Triệu chứng & đơn vị quan sát), mục 3 (Quét 5 vùng, nguyên nhân gốc `A1`/`A2`, chọn framework).
- **Minh chứng:** `TEAM.md`; `report/dashboard-v2.md` mục 1–3; commit `[N1]`.
- **Điều đã học:** Khó nhất ở bước đầu là tách được triệu chứng thấy bằng mắt (nhân viên ngại dùng Gemini) khỏi nguyên nhân gốc nằm ở quy trình và kiểm soát tin cậy. Giữ kỷ luật ghi `Chưa đo` thay vì ước lượng cảm tính giúp cả nhóm biết chính xác cần bấm giờ và chấm mẫu gì ở Tuần 1 để chốt thiết kế.

### Hà Lê Duy - 2A202603851

- **Công việc đã làm:** Người 2: viết mục 4–7 trong `report/dashboard-v2.md` (nối `A1`/`A2` với can thiệp, luồng AS-IS/TO-BE cho `W1`–`W3`, phân công người–AI theo Mollick, kiểm soát 3 thời điểm và bàn giao/đường lui, lộ trình 30–60–90 ngày, Khối A với 5 chỉ số nháp `M1`–`M5`); kiểm tra phần bàn giao của Người 1.
- **Minh chứng:** `TEAM.md`; `report/dashboard-v2.md` mục 4–7; commit `[N2]`.
- **Điều đã học:** Vẽ lại từng bước mới thấy nhân viên ngại dùng Gemini không hẳn vì thiếu kỹ năng, mà do thao tác copy-paste lắt nhắt và thiếu chốt kiểm tra nên không ai dám gửi nháp đi. Khi tách rõ việc AI nháp với việc người duyệt và có sẵn đường lui cho ca lỗi, quy trình mới dùng được thật.

### Nguyễn Thiên Bảo - 2A202603861

- **Công việc đã làm:** Người 3: hoàn thiện mục 8 (Khối B đo lường chi tiết cho `M1`–`M5` ở cả cấp sản phẩm và cấp workflow, quy tắc so sánh trước–sau) và mục 9 (luật quyết định Dừng / Sửa / Tiếp tục pilot / Mở rộng cùng quy tắc ưu tiên khi chỉ số trái chiều) trong `report/dashboard-v2.md`; đối chiếu chéo liên kết `A1`/`A2` ↔ `M1`–`M5`; viết `report/decision-memo.md` kèm mục Sử dụng AI và gắn link bài làm vào `README.md`.
- **Minh chứng:** `TEAM.md`; `report/dashboard-v2.md` mục 8–9; `report/decision-memo.md`; `README.md`; commit `[N3]`.
- **Điều đã học:** Thiết kế Khối B xong mới thấy rõ việc đếm lượt mở AI gần như không giúp ra quyết định nếu thiếu chỉ số chất lượng và lỗi lọt sau duyệt. Quan trọng nhất là phải chốt sẵn thứ tự ưu tiên rủi ro trước khi đo thật, để khi tốc độ nhanh hơn nhưng tỷ lệ làm lại tăng lên thì cả nhóm biết phải dừng hoặc sửa ngay chứ không vội mở rộng.
