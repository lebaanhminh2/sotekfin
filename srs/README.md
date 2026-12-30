# Tài liệu đặc tả (SRS)

[← Về trang giới thiệu](../README.md)

| Phần | Nội dung | Số trang |
|---|---|---|
| [1. Thông tin chung và cơ sở dữ liệu](SRS_1-thong-tin-chung-va-co-so-du-lieu.pdf) | Quy tắc chung, danh sách 11 chức năng, ERD và 31 bảng dữ liệu | 42 |
| [2. Đăng nhập](SRS_2-dang-nhap.pdf) | Mô tả màn hình, 4 flowchart, 7 API | 37 |
| [3. Đăng ký khoản vay](SRS_3-dang-ky-khoan-vay.pdf) | Mô tả màn hình, 7 flowchart, 11 API | 62 |

Tải bản đầy đủ 141 trang: [PDF](SRS_SotekFin.pdf?raw=1), [Word](SRS_SotekFin.docx?raw=1)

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
