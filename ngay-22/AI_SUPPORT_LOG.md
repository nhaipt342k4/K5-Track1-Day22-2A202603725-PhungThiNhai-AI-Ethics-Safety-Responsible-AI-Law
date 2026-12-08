# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

Công cụ AI đã dùng: trợ lý AI tích hợp trong VS Code.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề, lập kế hoạch | Tóm tắt các file hướng dẫn và rubric, liệt kê các bước cần làm theo thứ tự | Đọc lại RUBRIC.md và CHECKPOINTS.md để nắm tiêu chí chấm | Khớp với đề; dùng làm checklist |
| Gợi ý case ngành Y tế | Gợi ý 7 case từ trí nhớ (Epic Sepsis Model, thuật toán rủi ro sức khỏe của Obermeyer 2019, nghiên cứu symptom checker BMJ 2015, NEDA Tessa, naviHealth, DeepMind–Royal Free, IBM Watson) kèm tên nguồn gốc | Chọn Epic Sepsis Model (case 1) và thuật toán Obermeyer (case 2) vì có nghiên cứu khoa học và nhiều số liệu | AI tự cảnh báo số liệu nhớ lại chưa được kiểm; chỉ dùng gợi ý làm từ khóa, mọi số trong bài lấy từ nguồn đã mở (xem hai dòng dưới) |
| Snapshot ngành Y tế | Viết nháp 4 dòng (tác hại, high stakes, dữ liệu nhạy cảm, human review), dẫn QĐ 33/2026 và NĐ 356/2025 theo slide | <!-- Điền: bạn đã sửa những gì trong bản nháp --> | Đối chiếu căn cứ QĐ 33/2026 và NĐ 356/2025 với slide trang 34, 36 <!-- Điền: xác nhận đã đối chiếu --> |
| Case 1 · Epic Sepsis Model | Mở bài gốc JAMA Internal Medicine (Wong và cộng sự, 21/06/2021) để lấy số liệu từ Abstract và Results; viết nháp Brief Case và Harm Map | <!-- Điền: tự mở link JAMA, đối chiếu từng số ở mục 5; viết lại phần nhận định --> | Có vài số trong phần cuối bài mà AI không đọc được nguyên văn nên không đưa vào bài. Sửa một câu nháp: "ESM chỉ phát hiện thêm 183 bệnh nhân…" thành "ESM nhận diện 183 bệnh nhân… không được dùng kháng sinh kịp thời" cho đúng câu trong nguồn |
| Case 2 · Thuật toán rủi ro sức khỏe (Obermeyer 2019) | Thử mở bài gốc Science, PubMed, Nature, Washington Post (đều bị chặn); mở được bài UC Berkeley News (24/10/2019); viết nháp Brief Case và Harm Map | <!-- Điền: tự mở link Berkeley (và Science nếu được), đối chiếu số; viết lại phần nhận định --> | AI nhớ số "17,7% lên 46,5%" và "200 triệu người", nhưng bài Berkeley ghi 18% lên 47% và "over a hundred million Americans": sửa theo nguồn đã mở. AI nhớ tên công ty "Optum" nhưng nguồn mở được không nêu tên, nên bỏ khỏi bài và ghi vào "Chưa có bằng chứng" |
| Case 3 · Symptom checker (Semigran, BMJ 2015) | Trang BMJ bị chặn; mở bài gốc trên PubMed Central để lấy số liệu từ Abstract, Results và Table 2; viết nháp Brief Case và Harm Map | <!-- Điền: tự mở link PMC, đối chiếu số; viết lại phần nhận định --> | Phần Discussion của bài AI không đọc được nguyên văn nên không trích; các tỷ lệ "khoảng 20%", "43%", "66%" ghi rõ là tự tính từ số trong nguồn |
| Kiểm hình thức | Chạy `scripts/kiem_nop_bai.py` sau mỗi file | <!-- Điền: chạy lại trước khi nộp --> | README, Snapshot, case 1, case 2 đều ✓ |
