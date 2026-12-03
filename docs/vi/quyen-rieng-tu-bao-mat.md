# Quyền riêng tư, bảo mật và giới hạn

Trang này ghi lại hành vi quan sát được trong gói Nexora v0.9.0 đã xem xét. Đây không phải chứng nhận bảo mật hoặc cam kết về các nhà cung cấp bên thứ ba.

## Thông tin xác thực

- Các script thiết lập ghi khóa API tùy chọn dưới dạng JSON văn bản thuần trong `research-keys.json` trên máy người dùng. Gói không mô tả cơ chế mã hóa hoặc kiểm soát truy cập cho tệp này.
- Giữ tệp ở máy cá nhân và không chia sẻ. Không commit, tải lên, gửi email hoặc đính kèm tệp vào issue. Khi báo lỗi thiết lập, chỉ ghi tên khóa, tuyệt đối không ghi giá trị.
- Các prompt của script ẩn nội dung khi nhập, nhưng tệp đã lưu vẫn đọc được như văn bản thông thường.
- Khi cấu hình `FRED_API_KEY`, `free_data.py` đưa khóa vào tham số truy vấn gửi đến API FRED. Cách tải `fredgraph.csv` không cần khóa và tránh gửi khóa, nhưng có ít metadata hơn.

## Dữ liệu gửi đến provider

Khi dùng connector hoặc API, yêu cầu cần thiết cho thao tác đó sẽ được gửi đến dịch vụ đã chọn. Công cụ AI miễn phí tùy chọn nhận prompt hoặc bản ghi được gửi để lấy ý kiến thứ hai hoặc phân loại. Gói cảnh báo nội dung dùng Gemini miễn phí có thể được sử dụng để cải thiện sản phẩm Google.

Skill research hướng dẫn người dùng không gửi tệp riêng tư, dữ liệu cá nhân hoặc nội dung chưa công bố đến connector hay API AI. Đây là hướng dẫn sử dụng, không phải bộ lọc kỹ thuật ngăn gửi dữ liệu nhạy cảm. Hãy kiểm tra prompt và tệp trước khi gửi, đồng thời xem điều khoản và cách xử lý dữ liệu hiện hành của từng provider.

## Báo cáo vấn đề

Nếu nghi ngờ có lỗ hổng, không đưa thông tin xác thực, dữ liệu riêng tư hoặc payload khai thác vào issue công khai. Repository hiện chưa công bố kênh báo cáo bảo mật riêng tư; maintainer nên cung cấp kênh này trước khi yêu cầu báo cáo bảo mật công khai. Với lỗi thông thường và ý tưởng sản phẩm, dùng [mẫu issue](../../.github/ISSUE_TEMPLATE/).

## Phạm vi và giới hạn

Gói có cấu hình MCP connector từ xa và script gửi yêu cầu ra API. Tài liệu này không kiểm toán hạ tầng provider, Claude host hoặc mọi luồng dữ liệu có thể có. Tài liệu không hàm ý có giấy phép hay chứng nhận bảo mật.

## Giới hạn sản phẩm được tài liệu trong gói nêu

- Tính khả dụng của connector, API và provider AI phụ thuộc tài khoản, mạng, giới hạn dịch vụ và hoạt động hiện tại của provider. Gói lưu ý rằng allowlist mạng có thể chặn một số API dữ liệu công khai và AI miễn phí.
- Agent Reach là tùy chọn; gói cho biết các kênh đăng nhập dùng lại phiên Chrome của người dùng và khuyến nghị dùng tài khoản phụ. Gói mô tả X, Facebook và Instagram là kênh thử nghiệm, có thể ngừng hoạt động khi nền tảng thay đổi.
- Kết quả nghiên cứu có thể sai. Gói khuyến nghị kiểm tra tuyên bố và số liệu quan trọng với nguồn gốc.
- Host/phiên bản Claude được hỗ trợ, các bước cài đặt công khai và khả năng tương thích ChatGPT chưa được xác minh; xem [tình trạng cài đặt](../vi/cai-dat.md).
