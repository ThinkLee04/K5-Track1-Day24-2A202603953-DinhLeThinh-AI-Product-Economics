# Ba slide trình bày · Nhiệm vụ 5

Tự viết bằng lời của bạn, kể cả khi nhóm chiếu chung một bộ slide: trên lớp ai cũng có thể bị bốc thăm trình bày. Mọi số lấy từ file Excel của bạn; chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để xem số. Cách viết: [docs/08](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md).

## Slide 1 · Kết luận

Dừng kế hoạch hiện tại, giá 99.000 đồng/tháng (gồm 300 việc, vượt hạn mức tính 300 đồng/việc). Với giá này LTV ÷ CAC chỉ 1,2 và NPV 24 tháng là −5.591 triệu đồng.

Mỗi việc tốn 52 đồng, biên gộp 89,5%, nên phần vận hành ổn. Lỗ nằm ở chi phí có một khách: 700.000 đồng và không lấy lại được, vì khách ở lại 6,7 tháng và chỉ mang về LTV 832.000 đồng. Tiền mặt 1,5 tỷ hết ở tháng 5. Chỉ nên mở lại bằng một thử nghiệm nhỏ, khi đo được chi phí có một khách không quá 360.000 đồng.

## Slide 2 · Bằng chứng

Số của kịch bản cơ sở, trừ dòng ghi "xấu". Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi việc | 52,1 đồng | Sheet 1, B24 |
| Biên lợi nhuận gộp | 89,5% | Sheet 4, C7 |
| LTV ÷ CAC | 1,19 | Sheet 4, C11 |
| LTV ÷ CAC, kịch bản xấu | 0,37 | Sheet 4, D11 |
| Hoàn vốn CAC (tháng) | 5,6 | Sheet 4, C12 |
| Hoàn vốn CAC (tháng), kịch bản xấu | 11,2 | Sheet 4, D12 |
| NPV 24 tháng | −5.591 triệu | Sheet 5, C44 |
| NPV 24 tháng, kịch bản xấu | −6.128 triệu | Sheet 5, D44 |
| Tháng hết tiền, kịch bản xấu | Tháng 5 | Sheet 5, D47 |

## Slide 3 · Rủi ro

Biến nguy hiểm nhất là chi phí có một khách. Nếu nó tăng 20%, NPV cơ sở giảm từ −5.591 xuống −7.897 triệu (thêm −2.306 triệu). Biến này dễ lệch vì giá quảng cáo mạng xã hội thay đổi theo mùa. Tôi đo hằng tuần bằng tiền quảng cáo ÷ khách ký mới.

Luật xử lý: NẾU chi phí có một khách đo thực tế vượt 360.000 đồng, TRONG 4 tuần liên tiếp trên ít nhất 50 khách ký mới, THÌ tạm dừng quảng cáo trả phí và thử kênh bán kèm qua sàn, KHÔNG THÌ không tăng ngân sách quảng cáo hay tuyển thêm người.

Hai mức nguy cần theo dõi: doanh thu bình quân/khách dưới 218.661 đồng (hiện 139.500) và chi phí có một khách trên 360.582 đồng (hiện 700.000).

## Link slide của nhóm (nếu có)

<!-- Dán link Google Slides / Canva / PDF ở chế độ ai có link cũng xem được. Không có thì để trống. -->
