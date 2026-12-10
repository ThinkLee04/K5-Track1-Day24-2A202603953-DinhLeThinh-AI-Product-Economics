# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| NV0 · sheet 0 và README mục 1 | Đánh `Chưa` cho 6 đầu vào, ghi Đề bài 3 ở E10, điền họ tên, mã học viên, sản phẩm | Chọn Đề 3, cung cấp họ tên và mã học viên | Xác nhận chưa dùng bài buổi trước nào nên không đánh `Có`; lớp còn để trống, tự điền |
| Phần A · ba báo cáo (G7:G17, C21:E31, C37:C70, C75:C78, C86:C89) | Phân loại 11 giao dịch theo kỳ, tính ba báo cáo, soạn lời giải thích G7:G17 và trả lời câu 1–4, thêm Bài 5 | Tự viết lại câu trả lời câu 2 và câu 3 (C76, C77) bằng lời của mình. G7:G17, C75 và C78 giữ nguyên chữ AI soạn, tôi đọc lại và thấy đúng | Mọi ô tự kiểm báo Đạt (bảng cân đối cân, lưu chuyển tiền khớp, lỗ −174, dòng tiền kinh doanh −19); đối chiếu tay tiền tháng 2 giảm 88 triệu |
| NV1 · chi phí mỗi việc (sheet 1) | Nhập bảng số của Đề 3, viết cột nguồn / lý do cho từng dòng | Chọn dùng nguyên số của đề | Đọc B24 = 52 đồng, giá token đối chiếu sheet 9; không đổi số của đề |
| NV2 · định giá (sheet 2) | Nhập gói giá 99.000 đồng + 300 việc + 300 đồng/việc, hai nhóm khách, lương 3 triệu; soạn lý do chọn gói kết hợp | Chọn dùng nguyên số của đề | B18, B19 báo Đạt; đọc ba phép thử giá (3,3% và 12,3% lương; biên 89,5%) |
| NV3 · giả định ba kịch bản (sheet 3) | Nhập cột Cơ sở C7:C13 và nguồn F7:F13 theo Đề 3; giữ mặc định cột Lạc quan, Xấu | Chọn dùng nguyên số của đề | B21, B22 báo Đạt; chạy `tom_tat.py` đọc sheet 4, 5. Chạy thử trên bản sao với CAC 350.000 đồng và rời bỏ 8% để tham khảo, không đưa vào file |
| NV4 · 5 câu quyết định (sheet 7) | Soạn bản đầu của 5 câu: quyết định Dừng, giá, biến nguy hiểm nhất, luật NẾU – TRONG – THÌ – KHÔNG THÌ, mức cảnh báo | Tự viết lại câu 1, 2, 3 và 5 (A15, A18, A21, A27) bằng lời của mình. Câu 4 (A24) giữ nguyên chữ AI soạn | Đối chiếu số với sheet 4, 5 (LTV ÷ CAC 1,19, NPV −5.591 triệu, biến chi phí có một khách, dòng 72–77); `kiem_nop_bai.py` không còn lỗi hay cảnh báo |
| NV5 · 3 slide | Soạn bản đầu của 3 slide và bảng con số Slide 2 từ file Excel | Tự viết lại chữ ở Slide 1 và Slide 3 bằng lời của mình (đổi câu, đổi cách diễn đạt); giữ bảng Slide 2 vì là số lấy từ file | `kiem_nop_bai.py` báo Slide 2 khớp 9/9 dòng và câu đầu Slide 1 có quyết định và giá; đối chiếu số với sheet 4, 5 |
