# Cài đặt Lunna Web Stack V4

Skill dùng định dạng thư mục SKILL.md chung. Giải nén và sao chép nguyên thư mục lunna-web-stack (bao gồm references).

## Codex
Đặt thư mục vào `.agents/skills/` ở root repository hoặc thư mục skills cấp người dùng được phiên bản Codex hiện tại hỗ trợ. Khởi động lại phiên nếu cần. Kiểm tra tài liệu https://developers.openai.com/codex/skills/ nếu skill không được nhận diện.

## Google Antigravity
Đặt thư mục vào `.agent/skills/` ở root workspace nếu phiên bản Antigravity của bạn sử dụng đường dẫn này. Kiểm tra phần quản lý skills hoặc tài liệu https://antigravity.google/ để xác nhận đường dẫn hiện hành. Nếu không nhận diện, mở SKILL.md trực tiếp và yêu cầu agent làm theo.

## Prompt sử dụng
Sử dụng skill lunna-web-stack để tự phân tích và xây dựng/nâng cấp website này. Tự chọn kiến trúc tối ưu theo yêu cầu thực tế, ưu tiên Free, giữ nguyên chức năng, setup môi trường, kiểm thử, benchmark và triển khai preview nếu đã được cấp quyền. Không phát sinh phí, không thay DNS production hoặc xóa dữ liệu khi chưa được phép. Xuất REPORT.md và SETUP.md.

## Lưu ý
Skill là hướng dẫn cho agent, không phải công cụ tự cấp tài khoản/API key. Cần CLI/connector và quyền truy cập tương ứng. Đường dẫn cài đặt phụ thuộc phiên bản; chưa kiểm thử trên Codex/Antigravity thực tế.
