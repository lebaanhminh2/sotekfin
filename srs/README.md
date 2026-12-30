# Tài liệu đặc tả (SRS)

[← SotekFin](../README.md) &nbsp;|&nbsp; [Đọc bản PDF](https://cdn.jsdelivr.net/gh/lebaanhminh2/sotekfin@main/srs/SRS_SotekFin.pdf) &nbsp;|&nbsp; [Tải bản Word](SRS_SotekFin.docx?raw=1)

| Mục | Nội dung | Trang |
|---|---|---|
| 1. Thông tin chung | Mục đích, thuật ngữ, yêu cầu chung, quy ước API | [4](https://cdn.jsdelivr.net/gh/lebaanhminh2/sotekfin@main/srs/SRS_SotekFin.pdf#page=4) |
| 2. Danh sách chức năng | 11 chức năng, hệ thống liên quan, mức ưu tiên | [5](https://cdn.jsdelivr.net/gh/lebaanhminh2/sotekfin@main/srs/SRS_SotekFin.pdf#page=5) |
| 3. Cơ sở dữ liệu | ERD, 31 bảng dữ liệu | [6](https://cdn.jsdelivr.net/gh/lebaanhminh2/sotekfin@main/srs/SRS_SotekFin.pdf#page=6) |
| 4. Đăng nhập | 4 flowchart, 7 API | [43](https://cdn.jsdelivr.net/gh/lebaanhminh2/sotekfin@main/srs/SRS_SotekFin.pdf#page=43) |
| 5. Đăng ký khoản vay | 7 flowchart, 11 API | [80](https://cdn.jsdelivr.net/gh/lebaanhminh2/sotekfin@main/srs/SRS_SotekFin.pdf#page=80) |

Cấu trúc đặc tả của mỗi chức năng:

1. Mô tả màn hình: thành phần, kiểu dữ liệu, điều kiện kiểm tra
2. Luồng xử lý: flowchart theo khách hàng, FE, BE và hệ thống liên quan
3. Mô tả luồng xử lý: logic của từng bước
4. Danh sách API: sequence diagram, input, output, mã lỗi, mapping cơ sở dữ liệu

## Flowchart: Ký online, gửi hồ sơ

<img src="flowchart-ky-online-gui-ho-so.png" alt="Flowchart ký online, gửi hồ sơ" width="640">

## Sequence diagram: API Submit application

<img src="sequence-submit-application.png" alt="Sequence diagram API Submit application" width="640">
