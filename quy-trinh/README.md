# Quy trình nghiệp vụ

[← SotekFin](../README.md)

Năm quy trình hiện tại của SmartSotek, mô hình hóa bằng BPMN.

| Quy trình | Bên tham gia |
|---|---|
| [1. Bán hàng trực tiếp](#1-bán-hàng-trực-tiếp) | Khách hàng, Direct Sale, Data Entry |
| [2. Bán hàng telesale](#2-bán-hàng-telesale) | Khách hàng, Telesale, Courier, Data Entry |
| [3. Báo cáo telesale](#3-báo-cáo-telesale) | Khách hàng, Telesale, Team lead, Admin sale, Trưởng phòng |
| [4. Thẩm định, phê duyệt](#4-thẩm-định-phê-duyệt) | Khách hàng, Sale, hệ thống contact, thẩm định, thẩm định địa bàn, phê duyệt |
| [5. Giải ngân](#5-giải-ngân) | Khách hàng, Sale, cán bộ vận hành, BPM, Core, đại lý thu chi hộ |

## 1. Bán hàng trực tiếp

Direct Sale tư vấn, thu hồ sơ và nhập thông tin cơ bản lên BPM. Data Entry đối chiếu, nhập phần còn lại hoặc trả hồ sơ về để bổ sung.

![Quy trình bán hàng trực tiếp](1-ban-hang-truc-tiep.png)

## 2. Bán hàng telesale

Sau khi khách hàng đồng ý vay, Courier đến lấy hồ sơ và gửi về cho Telesale nhập lên BPM.

![Quy trình bán hàng telesale](2-ban-hang-telesale.png)

## 3. Báo cáo telesale

Danh sách khách hàng được phân từ Trưởng phòng xuống Telesale vào đầu ngày. Kết quả cuộc gọi được tổng hợp ngược lại vào cuối ngày.

![Quy trình báo cáo telesale](3-bao-cao-telesale.png)

## 4. Thẩm định, phê duyệt

Cán bộ thẩm định tra cứu CIC và gọi điện cho khách hàng. Trường hợp có rủi ro được chuyển sang thẩm định địa bàn trước khi phê duyệt.

![Quy trình thẩm định, phê duyệt](4-tham-dinh-phe-duyet.png)

## 5. Giải ngân

Khoản vay được chuyển khoản hoặc chi tiền mặt tại đại lý. Hồ sơ quá 15 ngày kể từ ngày duyệt mà chưa giải ngân thì bị hủy.

![Quy trình giải ngân](5-giai-ngan.png)

File gốc (draw.io): [sotekfin-5-quy-trinh.drawio](sotekfin-5-quy-trinh.drawio)
