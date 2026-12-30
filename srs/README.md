# Tài liệu đặc tả (SRS)

[← Về trang giới thiệu](../README.md)

### [Đọc tài liệu (PDF, 141 trang)](SRS_SotekFin.pdf)

Bản Word: [SRS_SotekFin.docx](SRS_SotekFin.docx)

| Mục | Nội dung | Trang |
|---|---|---|
| 1 đến 3 | Thông tin chung, danh sách 11 chức năng, ERD và 31 bảng dữ liệu | 4 |
| 4. Đăng nhập | 4 flowchart, 7 API | 43 |
| 5. Đăng ký khoản vay | 7 flowchart, 11 API | 80 |

Mỗi chức năng được đặc tả theo bốn phần:

1. **Mô tả màn hình:** ảnh từng màn, từng thành phần trên màn và quy tắc kiểm tra
2. **Luồng xử lý:** flowchart chia làn theo khách hàng, FE, BE và hệ thống liên quan
3. **Mô tả luồng xử lý:** giải thích từng bước của flowchart
4. **Danh sách API:** sequence diagram, dữ liệu vào, dữ liệu ra và mapping sang cột trong cơ sở dữ liệu

## Ví dụ: ký online và gửi hồ sơ vay

Flowchart

<img src="flowchart-ky-online-gui-ho-so.png" alt="Flowchart ký online, gửi hồ sơ" width="640">

Sequence diagram của API Submit application

<img src="sequence-submit-application.png" alt="Sequence diagram API Submit application" width="640">
