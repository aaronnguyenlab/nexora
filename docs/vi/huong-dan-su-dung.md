# Hướng dẫn sử dụng

Tài liệu này tóm tắt các quy trình được mô tả trong gói plugin Claude Nexora v0.9.0 đã xem xét. Tài liệu không xác nhận plugin đã được cài đặt hoặc các connector có sẵn trong tài khoản cụ thể. Xem [tình trạng cài đặt](cai-dat.md) trước khi thiết lập.

## Chọn quy trình

| Skill | Mục đích |
|---|---|
| `/research` | Làm rõ câu hỏi bằng SCQ, cây vấn đề và giả thuyết; lập kế hoạch; thu thập và kiểm tra bằng chứng; chuẩn bị tóm tắt cùng các tệp báo cáo/data pack được yêu cầu. |
| `/research-setup` | Kiểm tra cấu hình connector và khóa API tùy chọn, sau đó hướng dẫn các bước thiết lập người dùng chọn. |
| `/survey` | Thiết kế bảng hỏi, có thể tạo biểu mẫu qua Tally, và phân tích câu trả lời khi connector khả dụng. |

Quy trình research hướng tới việc trình bày rõ giả định, bằng chứng, kỳ dữ liệu, trích dẫn và giới hạn. Kết quả chỉ hỗ trợ ra quyết định; không thay thế việc kiểm tra nguồn gốc hoặc đánh giá chuyên môn và học thuật.

## Nguồn dữ liệu và dịch vụ tùy chọn

Gói cấu hình các MCP connector: Parallel Search, OpenAlex, Consensus, Bigdata.com, Alpha Vantage và Tally. Zacks Data được mô tả là tùy chọn và không nằm trong gói. Google Drive, Sheets và Docs được khuyến nghị kết nối riêng. Các script dữ liệu công khai hỗ trợ World Bank, IMF DataMapper và FRED. Agent Reach là tích hợp cục bộ tùy chọn cho nghiên cứu mạng xã hội.

Các nhà cung cấp AI miễn phí tùy chọn (Gemini, Groq, OpenRouter và Cerebras) đưa ra ý kiến thứ hai hoặc hỗ trợ gắn nhãn theo lô; tài liệu trong gói nói rằng kết quả AI không phải là nguồn. Hãy kiểm tra connector/provider trong môi trường thực tế trước khi sử dụng. Tính khả dụng, yêu cầu tài khoản, giới hạn truy cập và kết quả có thể thay đổi.

## Kiểm tra kết quả

- Đối chiếu số liệu quan trọng với nguồn được trích dẫn, gồm giá trị, đơn vị, kỳ dữ liệu và ngày công bố.
- Xem phản hồi từ provider và ý kiến AI là bằng chứng cần kiểm tra, không phải sự thật đã xác minh.
- Kiểm tra báo cáo, data pack, giả định và giới hạn trước khi chia sẻ hoặc nộp.
- Tuân thủ quy định của trường học hoặc nơi làm việc về việc sử dụng AI.

Đọc [quyền riêng tư và bảo mật](quyen-rieng-tu-bao-mat.md) để biết cách xử lý khóa, luồng dữ liệu và các lưu ý đã xác định. Không gửi tệp riêng tư, dữ liệu cá nhân hoặc nội dung chưa công bố đến dịch vụ bên ngoài.

## Tương thích

Artifact đã xem xét là plugin Claude. Chưa có gói ChatGPT riêng được cung cấp hoặc xác minh. Tài liệu này chưa xác định sản phẩm và phiên bản Claude được hỗ trợ; xem [tình trạng cài đặt](cai-dat.md).
