---
name: personalized-name-list-check
description: "Soát danh sách tên in riêng trên quà tặng, đồng phục, thẻ tên, bảng tên trước khi in, dành cho xưởng in, cơ sở làm quà tặng, khắc tên, thêu tên, may đồng phục. Từ tệp hoặc danh sách khách gửi, kỹ năng lập bảng tên in sạch, đánh số từng dòng; sửa các lỗi trình bày chắc chắn như khoảng trắng thừa, viết hoa không đều; và nêu riêng các dòng phải hỏi khách như tên trùng, tên thiếu dấu, dòng trống, tên vượt số ký tự in được, số dòng lệch với số lượng đặt; rồi soạn tin xin khách duyệt danh sách. Kỹ năng không tự đoán dấu và không tự bỏ tên trùng. Dùng khi anh chị nói soát danh sách tên in, kiểm tên trước khi in, khách gửi danh sách tên in lên bình, lên áo, lọc tên trùng, làm danh sách in cho thợ."
---

# Soát danh sách tên in riêng

Kỹ năng này giúp anh chị có một danh sách tên in đã soát kỹ, biết rõ dòng nào in được ngay và dòng nào phải hỏi khách, để không phải in lại vì sai một cái tên.

## Khi nào dùng

- Khách đặt quà tặng, đồng phục, thẻ tên số lượng lớn và gửi danh sách tên in riêng từng cái.
- Danh sách do nhiều người nhập, viết hoa, viết thường, có dấu, không dấu lẫn lộn.
- Cần biết số dòng trong danh sách có bằng số lượng khách đặt không.
- Cần một tệp in sạch đưa cho thợ và một tin xin khách duyệt lần cuối.

## Anh chị cần đưa gì

Bắt buộc:

- Danh sách tên của khách (tệp Excel, chữ dán vào, ảnh chụp).
- Số lượng sản phẩm khách đặt.

Có thì tốt:

- Quy tắc trình bày khách muốn: viết hoa toàn bộ, hay viết hoa chữ cái đầu mỗi từ; có in chức danh, phòng ban không.
- Số ký tự tối đa in được trên sản phẩm, tính cả dấu cách.
- Các cột khác cần in kèm (cỡ áo, phòng ban, mã nhân viên).
- Cách xưng hô với khách.

Thiếu thứ bắt buộc thì hỏi lại đúng một lượt, mọi câu hỏi nằm trong một tin. Chưa có quy tắc trình bày thì giữ nguyên cách khách viết, chỉ bỏ khoảng trắng thừa, và nói rõ đã giả định. Chưa có số ký tự tối đa thì ghi THIẾU ở phần kiểm độ dài.

## Các bước làm

1. Nhắc anh chị bỏ các cột không cần cho việc in (số điện thoại, số giấy tờ) trước khi đưa danh sách.
2. Chép danh sách thành bảng, giữ số thứ tự dòng gốc của khách để dễ đối chiếu. Ảnh chụp thì đánh dấu chữ đọc không chắc.
3. Đếm số dòng, so với số lượng đặt.
4. Sửa lỗi trình bày chắc chắn và ghi lại đã sửa gì: bỏ khoảng trắng đầu, cuối và khoảng trắng kép; đưa về đúng quy tắc viết hoa khách chọn. Không đổi chữ cái, không thêm bớt dấu.
5. Tìm các dòng phải hỏi khách, không tự sửa:
   - Dòng trống tên.
   - Tên không dấu hoặc thiếu dấu trong khi các tên khác có dấu.
   - Tên giống nhau hoàn toàn sau khi đã sửa trình bày; ghi rõ trùng với dòng nào, các cột khác giống hay khác.
   - Tên vượt số ký tự tối đa in được.
   - Tên có ký tự lạ, chữ số, ngoặc, hoặc có vẻ gõ nhầm (hai dấu trên một chữ, chữ lặp).
6. Đếm số ký tự từng tên bằng công thức hoặc chạy mã, tính cả dấu cách.
7. Lập hai bảng: bảng tên sẵn sàng in và bảng dòng chờ khách xác nhận. Kiểm: số dòng hai bảng cộng lại bằng số dòng gốc.
8. Soạn tin gửi khách: nêu số dòng đã nhận, số dòng sẵn sàng, từng dòng cần xác nhận kèm câu hỏi cụ thể, và xin khách duyệt cả danh sách trước khi in.
9. Viết mục "Cần anh chị kiểm lại".

## Mẫu kết quả

```
KẾT QUẢ SOÁT DANH SÁCH TÊN IN
Số lượng đặt: ...   Số dòng trong danh sách: ...   Sẵn sàng in: ...   Chờ xác nhận: ...
Quy tắc trình bày: ...   Số ký tự tối đa: ...

1. Tên sẵn sàng in
| Dòng gốc | Tên khách gửi | Tên in | Số ký tự | Đã sửa gì |
|---|---|---|---|---|

2. Dòng chờ khách xác nhận
| Dòng gốc | Tên khách gửi | Lý do | Câu hỏi cho khách |
|---|---|---|---|

TIN GỬI KHÁCH XIN DUYỆT
...

CẦN ANH CHỊ KIỂM LẠI
- ...
```

## Quy tắc bắt buộc

- Chỉ dùng số liệu, giá, chính sách do anh chị đưa. Không tự đặt ra con số. Chỗ nào thiếu thì ghi chữ THIẾU và hỏi lại, không đoán.
- Mọi phép tính tiền, số lượng, ngày phải làm bằng công thức bảng tính hoặc chạy mã rồi kiểm lại tổng; không tính nhẩm. Khi xuất tệp Excel thì để công thức sống trong ô.
- Không ghi cứng thuế suất, ngưỡng thuế, phí sàn, mức lương tối thiểu, quy định pháp luật. Cần thì hỏi anh chị con số đang áp dụng, và nhắc anh chị kiểm với kế toán hoặc cơ quan có thẩm quyền.
- Trước khi dùng dữ liệu khách hàng, nhắc anh chị che số điện thoại, số giấy tờ, số tài khoản khi không cần cho việc đang làm.
- Chữ gửi khách viết tiếng Việt tự nhiên, lịch sự, đúng cách xưng hô anh chị đang dùng; không hứa điều anh chị chưa xác nhận; không viết giọng máy.
- Cuối mỗi kết quả có mục "Cần anh chị kiểm lại", liệt kê chỗ đọc không chắc, chỗ đã giả định, chỗ còn THIẾU.
- Không chẩn đoán bệnh, không tư vấn điều trị hay thuốc, không tư vấn pháp lý, không tư vấn đầu tư. Hợp đồng, hồ sơ pháp lý, hồ sơ thuế chỉ là bản nháp để người có chuyên môn soát.
- Không tự thêm dấu cho tên không dấu. Một tên không dấu có thể ứng với nhiều tên khác nhau; chỉ khách mới biết tên đúng.
- Không tự bỏ dòng trùng. Hai người có thể trùng họ tên; luôn hỏi khách.
- Không tự rút gọn tên quá dài. Đưa câu hỏi để khách chọn cách viết.
- Tên riêng, kể cả tên nước ngoài, giữ đúng từng chữ cái khách gửi.
- Chỉ in sau khi khách duyệt danh sách cuối; tin gửi khách phải nói rõ điều này.

## Ví dụ tình huống

- **Bình nước, ly, sổ tay khắc tên cho công ty:** danh sách vài chục tới vài trăm tên do nhân sự của khách tổng hợp. Chú ý tên trùng giữa các phòng ban, tên không dấu, số ký tự tối đa trên vùng khắc.
- **Áo đồng phục thêu tên và cỡ:** mỗi dòng có tên và cỡ áo. Chú ý cộng số lượng theo từng cỡ để so với đơn đặt, dòng có tên mà thiếu cỡ.
- **Thẻ tên, bảng tên sự kiện:** có tên, chức danh, đơn vị. Chú ý chức danh viết không thống nhất, tên đơn vị viết nhiều kiểu; hỏi khách chọn một kiểu.
- **Quà cưới, thiệp in tên khách mời:** danh sách gõ tay từ nhiều người trong gia đình. Chú ý cách xưng hô đi kèm tên, tên thân mật, và dòng ghi hai người trên một thiệp.

## Giới hạn

- Kỹ năng không biết tên đúng của từng người; chỉ nêu dòng đáng ngờ để khách xác nhận.
- Kỹ năng không dàn trang, không kiểm phông chữ có đủ dấu tiếng Việt hay không; thợ thiết kế kiểm trên bản in thử.
- Số ký tự tối đa chỉ là cách kiểm sơ bộ; độ rộng thực tế phụ thuộc phông chữ và cỡ chữ.
- Kỹ năng không tự gửi tin cho khách; anh chị đọc lại rồi tự gửi.
