# SotekFin

**Ứng dụng vay tiêu dùng dành cho khách hàng cá nhân**

[Mở prototype](https://sotekfin-prototype.vercel.app) &nbsp;|&nbsp; [Đọc SRS](https://cdn.jsdelivr.net/gh/lebaanhminh2/sotekfin@main/srs/SRS_SotekFin.pdf) &nbsp;|&nbsp; [Quy trình BPMN](quy-trinh/README.md) &nbsp;|&nbsp; [Cơ sở dữ liệu](co-so-du-lieu/README.md)

![Các màn hình chính của SotekFin](prototype/man-chinh.png)

| Vai trò | Thời gian | Loại dự án |
|---|---|---|
| Business Analyst | 11/2026 - 12/2026 | Dự án thực hành, khóa Business Analyst SmartSotek |

**Công cụ:** draw.io, Figma, Word, HTML/CSS/JavaScript, AI Coding Agent (dựng prototype)

## Bối cảnh

Công ty tài chính SmartSotek cho vay tiêu dùng qua hai kênh: bán hàng trực tiếp và telesale. Nhân viên thu hồ sơ tận nơi, nhập thủ công lên BPM, sau đó hồ sơ lần lượt qua bộ phận nhập liệu, thẩm định, phê duyệt và vận hành. Danh sách khách hàng, báo cáo ngày và yêu cầu thẩm định được trao đổi qua Zalo.

Khi đội telesale lên tới khoảng 500 người, cách làm này khó kiểm soát và khách hàng phản ánh giải ngân chậm. SotekFin chuyển phần việc với khách hàng lên ứng dụng: mở tài khoản, nộp hồ sơ, ký hợp đồng và trả nợ.

## Phạm vi

| Nhóm | Chức năng |
|---|---|
| Tài khoản | Đăng nhập, Đăng xuất, Quên mật khẩu, Đăng ký tài khoản (eKYC) |
| Khoản vay | Đăng ký khoản vay, Theo dõi hồ sơ vay |
| Trả nợ | Thanh toán khoản vay, Tất toán trước hạn, Liên kết tài khoản ngân hàng |
| Tiện ích | Thông báo, Tra cứu điểm thu chi hộ |

Hệ thống liên quan: BPM, Core, eKYC/OCR, SMS, ngân hàng, đối tác thu chi hộ.

## 1. Quy trình nghiệp vụ

Năm quy trình hiện tại được mô hình hóa bằng BPMN: bán hàng trực tiếp, bán hàng telesale, báo cáo telesale, thẩm định và phê duyệt, giải ngân.

![Quy trình thẩm định, phê duyệt](quy-trinh/4-tham-dinh-phe-duyet.png)

[Xem năm quy trình](quy-trinh/README.md)

## 2. Prototype

248 màn hình cho 11 chức năng, thao tác được trên trình duyệt, bao gồm các trường hợp lỗi và ngoại lệ.

**Đăng ký khoản vay**

![Luồng đăng ký khoản vay](prototype/dang-ky-khoan-vay.png)

**Theo dõi hồ sơ, ký hợp đồng và nhận tiền**

![Luồng theo dõi hồ sơ, ký hợp đồng và nhận tiền](prototype/theo-doi-nhan-tien.png)

[Mở prototype](https://sotekfin-prototype.vercel.app) &nbsp;|&nbsp; [Xem theo chức năng](prototype/README.md)

## 3. Cơ sở dữ liệu

31 bảng, 34 quan hệ. Tài liệu có ERD mức khái niệm, ERD mức vật lý, mô tả từng cột và ma trận chức năng - bảng dữ liệu.

![ERD tổng quan](co-so-du-lieu/erd-tong-quan.png)

[Xem ERD chi tiết và mô tả bảng](co-so-du-lieu/README.md)

## 4. Tài liệu đặc tả (SRS)

141 trang. Hai chức năng Đăng nhập và Đăng ký khoản vay được đặc tả đầy đủ với 11 flowchart và 18 API.

| Flowchart: Ký online, gửi hồ sơ | Sequence diagram: API Submit application |
|---|---|
| ![Flowchart ký online, gửi hồ sơ](srs/flowchart-ky-online-gui-ho-so.png) | ![Sequence diagram API Submit application](srs/sequence-submit-application.png) |

[Đọc SRS (PDF)](https://cdn.jsdelivr.net/gh/lebaanhminh2/sotekfin@main/srs/SRS_SotekFin.pdf) &nbsp;|&nbsp; [Mục lục và bản Word](srs/README.md)
