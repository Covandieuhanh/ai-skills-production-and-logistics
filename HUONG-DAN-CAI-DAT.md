# Hướng dẫn cài một kỹ năng vào Claude

Anh chị không cần biết lập trình. Mỗi kỹ năng là một tệp nén, tải về rồi tải lên Claude là dùng được.

## Các bước

1. Mở thư mục [`tai-ve`](tai-ve) của kho này, bấm vào tệp nén của kỹ năng anh chị cần, rồi bấm nút tải về (Download). Không giải nén.
2. Mở Claude trên trình duyệt hoặc ứng dụng máy tính. Vào Settings, mục Capabilities, bật chức năng chạy mã và tạo tệp (tên trên màn hình là "Code execution and file creation" hoặc "Create and edit files").
3. Bấm "Customize" ở thanh bên, vào mục Skills, bấm dấu cộng, chọn "Create skill" rồi "Upload a skill", và chọn tệp nén vừa tải. Nếu thanh bên hiện "Plugins" thì bấm "Plugins", "Add", "Upload plugin".
4. Bật kỹ năng vừa tải lên.
5. Mở một cuộc trò chuyện mới và nói việc anh chị cần bằng tiếng Việt, kèm tệp hoặc ảnh của anh chị. Ví dụ: "Làm báo giá cho khách này theo bảng giá tôi gửi kèm".

## Thử trước bằng dữ liệu mẫu

Trong mỗi kỹ năng có thư mục `vi-du` gồm dữ liệu mẫu và kết quả mẫu. Anh chị gửi dữ liệu mẫu cho Claude trước, so với kết quả mẫu, rồi mới dùng với dữ liệu thật.

## Điều cần biết

- Tên nút trên màn hình Claude có thể đổi theo thời gian. Hướng dẫn chính thức của Anthropic: https://support.claude.com/en/articles/12512180-using-skills-in-claude
- Việc tài khoản miễn phí có tải được kỹ năng riêng hay không thì tài liệu chính thức chưa thống nhất. Nếu không thấy mục Skills, anh chị vẫn dùng được bằng cách mở tệp `SKILL.md` của kỹ năng, chép toàn bộ nội dung vào đầu cuộc trò chuyện, rồi nói việc cần làm.
- Che số điện thoại, số giấy tờ, số tài khoản của khách trước khi gửi cho AI khi việc đang làm không cần tới.
- Kết quả của AI là bản nháp. Anh chị kiểm lại con số và nội dung trước khi gửi khách, ký hay nộp.
