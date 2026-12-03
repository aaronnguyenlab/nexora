# Tình trạng cài đặt

**Trạng thái: chờ chủ sở hữu xác minh. Đây chưa phải hướng dẫn cài đặt.**

Artifact v0.9.0 đã xem xét có manifest plugin Claude (`.claude-plugin/plugin.json`), tệp `.mcp.json` và thư mục `skills/`. Điều này xác định loại artifact là plugin Claude, nhưng chưa xác nhận sản phẩm/phiên bản Claude được hỗ trợ, nơi tải công khai, lệnh cài đặt, cách cập nhật hoặc gỡ cài đặt. Chưa có gói riêng cho ChatGPT được cung cấp hoặc xác minh.

Chưa có artifact công khai hoặc địa chỉ tải được chủ sở hữu phê duyệt trong tài liệu này. Chưa công bố bước cài đặt vì quy trình phân phối và cài đặt chưa được xác minh.

## Điều đã xác nhận về script thiết lập

Gói có các helper nhập khóa cho Windows (`Nhap API key.bat` và `set_keys.ps1`) cùng helper Python (`set_keys.py`). Các script này nhập khóa provider tùy chọn vào `research-keys.json`; chúng không cài plugin và không xác định hệ điều hành hoặc Claude host nào được hỗ trợ.

## Việc cần xác nhận trước khi công bố hướng dẫn cài đặt

- [ ] Artifact và địa chỉ tải công khai được chủ sở hữu phê duyệt.
- [ ] Sản phẩm Claude, phiên bản và hệ điều hành được hỗ trợ.
- [ ] Các bước cài đặt chính xác đã được kiểm tra trên host dự kiến.
- [ ] Hướng dẫn đăng nhập connector và thiết lập khóa tùy chọn đã được xác minh.
- [ ] Các bước cập nhật, gỡ bỏ và xử lý sự cố đã được xác minh.
- [ ] Có kiểm tra xác minh đã được ghi lại và kết quả tương ứng.

Cho đến khi các mục này được xác nhận, chỉ xem [hướng dẫn sử dụng](huong-dan-su-dung.md) là mô tả quy trình được tài liệu trong gói nêu ra, không phải bằng chứng rằng đã có thể cài đặt.
