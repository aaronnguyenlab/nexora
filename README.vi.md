# Nexora

**Go deeper. Think further.**

Deep Research & Analytical AI

## Nhận diện thương hiệu

<details>
<summary>Xem hệ thống logo và poster giới thiệu Nexora</summary>

<p><img src="assets/brand/nexora-logo-system.png" alt="Hệ thống logo Nexora gồm logo ngang, logo xếp dọc, biểu tượng ứng dụng, phiên bản đơn sắc và huy hiệu thương hiệu" width="720"></p>

<p><img src="assets/brand/nexora-launch-poster.png" alt="Poster Nexora dạng dọc với tagline và các mục về cấu trúc vấn đề, thu thập bằng chứng, phân biệt sự thật với giả định và đầu ra" width="420"></p>

Poster được hiển thị nguyên trạng như file đã cung cấp; nội dung quảng bá trên hình là artwork, không phải tuyên bố tính năng hoặc phát hành đã được xác minh riêng. Xem các hướng dẫn bên dưới để biết phạm vi đã đối chiếu với gói.
</details>

Nexora hỗ trợ người dùng cấu trúc câu hỏi nghiên cứu phức tạp, thu thập bằng chứng và trình bày kết quả cùng giả định, nguồn và giới hạn nghiên cứu.

## Các skill trong gói

- `/research` — Quy trình nghiên cứu có hướng dẫn với SCQ, cây vấn đề, giả thuyết, kiểm tra nguồn và đầu ra có cấu trúc.
- `/research-setup` — Hướng dẫn thiết lập và kiểm tra trạng thái connector.
- `/survey` — Thiết kế bảng hỏi có hướng dẫn và phân tích câu trả lời khảo sát.

Tài liệu gói mô tả các tham chiếu nghiên cứu, script tạo báo cáo/data pack, dữ liệu mẫu và tài liệu đánh giá. Manifest của artifact đã xem xét ghi phiên bản **0.9.0** và tác giả **Nguyễn Việt An**.

## Nguồn dữ liệu và tích hợp

Gói mô tả các connector và nguồn dữ liệu công khai tùy chọn như nghiên cứu học thuật, tìm kiếm web, dữ liệu tài chính, khảo sát và dữ liệu kinh tế vĩ mô. Một số dịch vụ cần người dùng đăng nhập hoặc cung cấp khóa API của riêng mình. Tính khả dụng và kết quả phụ thuộc vào dịch vụ đã kết nối.

## Sử dụng có trách nhiệm

Kết quả nghiên cứu chỉ hỗ trợ ra quyết định, không thay thế việc đọc nguồn gốc, kiểm tra phép tính hoặc đánh giá chuyên môn và học thuật. Hãy xác minh các tuyên bố và số liệu quan trọng bằng nguồn sơ cấp, đồng thời nêu rõ giới hạn.

## Gói và khả năng tương thích

Artifact v0.9.0 đã xem xét là plugin Claude. Chưa có gói ChatGPT riêng được cung cấp hoặc xác minh. Hiện chưa có GitHub Release công khai.

## Quyền riêng tư, bảo mật và giới hạn

Script thiết lập lưu khóa provider tùy chọn dưới dạng văn bản thuần trong `research-keys.json` trên máy người dùng. Giữ tệp riêng tư; không commit, tải lên hoặc chia sẻ. Khi sử dụng, connector/provider nhận yêu cầu hoặc nội dung cần thiết cho thao tác đã chọn. Nội dung dùng Gemini miễn phí có thể được sử dụng để cải thiện sản phẩm Google.

Khi cấu hình `FRED_API_KEY`, `free_data.py` đưa khóa vào tham số truy vấn gửi đến API FRED. Cách tải `fredgraph.csv` không cần khóa và có ít metadata hơn. Hướng dẫn quyền riêng tư trong plugin không phải bộ lọc kỹ thuật; không gửi tệp riêng tư, dữ liệu cá nhân hoặc nội dung chưa công bố đến dịch vụ bên ngoài.

Tính khả dụng của API phụ thuộc mạng và giới hạn dịch vụ; Agent Reach có một số kênh thử nghiệm có thể ngừng hoạt động khi nền tảng thay đổi. Kết quả nghiên cứu có thể sai, nên cần kiểm tra số liệu quan trọng bằng nguồn gốc.

Repository và gói đã xem xét không có tệp license/notice. README này không cấp hoặc xác định điều khoản license.

## Tài liệu

- [Hướng dẫn sử dụng](docs/vi/huong-dan-su-dung.md) · [User guide in English](docs/en/user-guide.md)
- [Tình trạng cài đặt](docs/vi/cai-dat.md) · [Installation status in English](docs/en/installation.md)
- [Quyền riêng tư và bảo mật](docs/vi/quyen-rieng-tu-bao-mat.md) · [Privacy, security, and limitations in English](docs/en/privacy-security.md)
- [Tài liệu QA và kiểm thử](docs/en/qa-testing.md) · [Changelog từ nội dung gói](CHANGELOG.md)
- [Hỗ trợ](SUPPORT.md) · [Đóng góp](CONTRIBUTING.md) · [Lộ trình đề xuất](ROADMAP.md)
- [README in English](README.md) · [Mục lục tài liệu](docs/README.md)
