# Cơ sở dữ liệu

[← Về trang giới thiệu](../README.md)

Cơ sở dữ liệu của app khách hàng: 31 bảng, 34 quan hệ. Sơ đồ sửa được nằm ở [erd.drawio](erd.drawio).

**ERD tổng quan**, mức khái niệm: có những thực thể nào, liên quan với nhau thế nào.

![ERD tổng quan](erd-tong-quan.png)

**ERD chi tiết**, mức vật lý: bảng, cột, kiểu dữ liệu, khóa.

![ERD chi tiết](erd-chi-tiet.png)

## 1. Quy ước

| Quy ước | Ý nghĩa |
|---|---|
| Tên khóa | Khóa chính là tên bảng thêm `_ID`. Khóa ngoại giữ nguyên tên khóa chính của bảng cha, nên nhìn tên là biết nối tới bảng nào |
| PK, FK, UK | Khóa chính, khóa ngoại, không được trùng. Bảng có hai dòng PK là khóa chính ghép từ hai cột |
| identity | Số tự tăng, hệ thống tự sinh khi thêm dòng |
| M/O | M là bắt buộc có giá trị, O là được để trống. Cột vừa O vừa UK thì chỉ xét trùng giữa các dòng có giá trị |
| `BẢNG.CỘT` | Cách ghi một cột ở nơi khác, nhất là khi map API. Ví dụ `LOAN.LOAN_CODE` là cột LOAN_CODE của bảng LOAN |
| `_DATE`, `_AT` | `_DATE` là ngày, `_AT` là ngày kèm giờ. Riêng `CREATED_DATE`, `LAST_MODIFIED_DATE` cũng kèm giờ |
| `_URL` | Đường dẫn tới ảnh hoặc tệp, không lưu tệp trong bảng |
| BIT | 1 là có, 0 là không |
| Tiền, lãi suất | Tiền là `DECIMAL(18,2)`, lãi suất là `DECIMAL(18,4)` |
| Số nợ | `OUTSTANDING_PRINCIPAL`, `REMAINING_AMOUNT`, `PRINCIPAL_AFTER`, `LATE_INTEREST` do Core tính rồi gửi sang, app không tự tính |

Bảng nào cũng có thêm bốn cột theo dõi, không ghi lại ở từng bảng:

| Field | Data Type | M/O | Description |
|---|---|---|---|
| CREATED_DATE | DATETIME2(3) | M | Lúc tạo dòng |
| CREATED_BY | VARCHAR(50) | M | Ai tạo: tên đăng nhập, mã nhân viên hoặc tên hệ thống |
| LAST_MODIFIED_DATE | DATETIME2(3) | O | Lần sửa gần nhất |
| LAST_MODIFIED_BY | VARCHAR(50) | O | Ai sửa lần gần nhất |

## 2. Danh sách bảng

**App**: SotekFin tạo và giữ. **BPM**, **Core**: lấy từ hệ thống đó. Có hai tên thì mỗi bên ghi một phần. **Danh mục**: có sẵn, app chỉ đọc.

| Mục | Bảng | Tên | Nguồn |
|---|---|---|---|
| 4.1 | [CUSTOMER](#41-bảng-customer-khách-hàng) | Khách hàng | App |
| 4.2 | [USER_ACCOUNT](#42-bảng-user_account-tài-khoản-đăng-nhập) | Tài khoản đăng nhập | App |
| 4.3 | [DEVICE](#43-bảng-device-thiết-bị) | Thiết bị | App |
| 4.4 | [LOGIN_HISTORY](#44-bảng-login_history-lịch-sử-đăng-nhập) | Lịch sử đăng nhập | App |
| 4.5 | [OTP](#45-bảng-otp-mã-gửi-qua-sms) | Mã gửi qua SMS | App |
| 4.6 | [EKYC](#46-bảng-ekyc-xác-thực-căn-cước) | Xác thực căn cước | App |
| 4.7 | [CONSENT](#47-bảng-consent-đồng-ý-của-khách) | Đồng ý của khách | App |
| 4.8 | [POLICY](#48-bảng-policy-văn-bản-điều-khoản) | Văn bản điều khoản | App |
| 5.1 | [NOTIFICATION](#51-bảng-notification-thông-báo) | Thông báo | App |
| 5.2 | [CAMPAIGN](#52-bảng-campaign-chương-trình) | Chương trình | App |
| 6.1 | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | Hồ sơ vay | App, BPM |
| 6.2 | [APPLICATION_CONTACT](#62-bảng-application_contact-người-liên-hệ) | Người liên hệ | App |
| 6.3 | [APPLICATION_DOCUMENT](#63-bảng-application_document-giấy-tờ-của-hồ-sơ) | Giấy tờ của hồ sơ | App, BPM |
| 6.4 | [DOCUMENT_FILE](#64-bảng-document_file-ảnh-tệp-giấy-tờ) | Ảnh, tệp giấy tờ | App |
| 6.5 | [APPLICATION_HISTORY](#65-bảng-application_history-lịch-sử-hồ-sơ) | Lịch sử hồ sơ | App, BPM |
| 6.6 | [LOAN_CONTRACT](#66-bảng-loan_contract-hợp-đồng-vay) | Hợp đồng vay | App, BPM |
| 7.1 | [LOAN](#71-bảng-loan-khoản-vay) | Khoản vay | Core |
| 7.2 | [REPAYMENT_SCHEDULE](#72-bảng-repayment_schedule-lịch-trả-nợ) | Lịch trả nợ | Core |
| 7.3 | [PAYMENT](#73-bảng-payment-giao-dịch-trả-nợ) | Giao dịch trả nợ | App, Core |
| 7.4 | [PAYMENT_ALLOCATION](#74-bảng-payment_allocation-tiền-trả-vào-từng-kỳ) | Tiền trả vào từng kỳ | Core |
| 7.5 | [LINKED_BANK_ACCOUNT](#75-bảng-linked_bank_account-tài-khoản-liên-kết) | Tài khoản liên kết | App |
| 8.1 | [LOAN_PRODUCT](#81-bảng-loan_product-sản-phẩm-vay) | Sản phẩm vay | Danh mục |
| 8.2 | [PRODUCT_TERM](#82-bảng-product_term-kỳ-hạn-của-sản-phẩm) | Kỳ hạn của sản phẩm | Danh mục |
| 8.3 | [DOCUMENT_TYPE](#83-bảng-document_type-loại-giấy-tờ) | Loại giấy tờ | Danh mục |
| 8.4 | [PRODUCT_DOCUMENT](#84-bảng-product_document-giấy-tờ-theo-sản-phẩm) | Giấy tờ theo sản phẩm | Danh mục |
| 8.5 | [STAFF](#85-bảng-staff-nhân-viên) | Nhân viên | Danh mục |
| 8.6 | [PROVINCE](#86-bảng-province-tỉnh-thành-phố) | Tỉnh, thành phố | Danh mục |
| 8.7 | [WARD](#87-bảng-ward-phường-xã) | Phường, xã | Danh mục |
| 8.8 | [SERVICE_POINT](#88-bảng-service_point-điểm-thu-chi-hộ) | Điểm thu, chi hộ | Danh mục |
| 8.9 | [BANK](#89-bảng-bank-ngân-hàng) | Ngân hàng | Danh mục |
| 8.10 | [SYSTEM_PARAM](#810-bảng-system_param-tham-số-hệ-thống) | Tham số hệ thống | Danh mục |

## 3. Quan hệ giữa các bảng

Đọc từ bảng cha sang bảng con. Ví dụ dòng CUSTOMER – LOAN_APPLICATION: một khách hàng nộp không hoặc nhiều hồ sơ vay, một hồ sơ vay thuộc đúng một khách hàng. Quan hệ định danh là khi khóa ngoại nằm trong khóa chính của bảng con, trên sơ đồ vẽ nét liền; còn lại vẽ nét đứt.

| STT | Bảng cha | Quan hệ | Bảng con | Số lượng cha – con | Khóa ngoại ở bảng con | Định danh |
|---|---|---|---|---|---|---|
| 1 | [CUSTOMER](#41-bảng-customer-khách-hàng) | đăng nhập bằng | [USER_ACCOUNT](#42-bảng-user_account-tài-khoản-đăng-nhập) | 1 – 1 | CUSTOMER_ID |  |
| 2 | [USER_ACCOUNT](#42-bảng-user_account-tài-khoản-đăng-nhập) | dùng trên | [DEVICE](#43-bảng-device-thiết-bị) | 1 – 1..n | USER_ACCOUNT_ID |  |
| 3 | [DEVICE](#43-bảng-device-thiết-bị) | ghi lại ở | [LOGIN_HISTORY](#44-bảng-login_history-lịch-sử-đăng-nhập) | 1 – 0..n | DEVICE_ID |  |
| 4 | [USER_ACCOUNT](#42-bảng-user_account-tài-khoản-đăng-nhập) | nhận | [OTP](#45-bảng-otp-mã-gửi-qua-sms) | 0..1 – 0..n | USER_ACCOUNT_ID |  |
| 5 | [CUSTOMER](#41-bảng-customer-khách-hàng) | xác thực bằng | [EKYC](#46-bảng-ekyc-xác-thực-căn-cước) | 1 – 1..n | CUSTOMER_ID |  |
| 6 | [CUSTOMER](#41-bảng-customer-khách-hàng) | đưa ra | [CONSENT](#47-bảng-consent-đồng-ý-của-khách) | 1 – 1..n | CUSTOMER_ID |  |
| 7 | [POLICY](#48-bảng-policy-văn-bản-điều-khoản) | được đồng ý ở | [CONSENT](#47-bảng-consent-đồng-ý-của-khách) | 1 – 0..n | POLICY_ID |  |
| 8 | [CUSTOMER](#41-bảng-customer-khách-hàng) | nhận | [NOTIFICATION](#51-bảng-notification-thông-báo) | 1 – 0..n | CUSTOMER_ID |  |
| 9 | [CAMPAIGN](#52-bảng-campaign-chương-trình) | gửi qua | [NOTIFICATION](#51-bảng-notification-thông-báo) | 0..1 – 0..n | CAMPAIGN_ID |  |
| 10 | [CUSTOMER](#41-bảng-customer-khách-hàng) | nộp | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | 1 – 0..n | CUSTOMER_ID |  |
| 11 | [WARD](#87-bảng-ward-phường-xã) | là nơi ở trong | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | 0..1 – 0..n | CURRENT_WARD_ID |  |
| 12 | [BANK](#89-bảng-bank-ngân-hàng) | nhận tiền cho | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | 0..1 – 0..n | BANK_ID |  |
| 13 | [SERVICE_POINT](#88-bảng-service_point-điểm-thu-chi-hộ) | chi tiền cho | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | 0..1 – 0..n | SERVICE_POINT_ID |  |
| 14 | [STAFF](#85-bảng-staff-nhân-viên) | phụ trách | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | 0..1 – 0..n | STAFF_ID |  |
| 15 | [LOAN_PRODUCT](#81-bảng-loan_product-sản-phẩm-vay) | áp dụng cho | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | 1 – 0..n | LOAN_PRODUCT_ID |  |
| 16 | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | khai | [APPLICATION_CONTACT](#62-bảng-application_contact-người-liên-hệ) | 1 – 0..n | LOAN_APPLICATION_ID | Có |
| 17 | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | kèm theo | [APPLICATION_DOCUMENT](#63-bảng-application_document-giấy-tờ-của-hồ-sơ) | 1 – 0..n | LOAN_APPLICATION_ID |  |
| 18 | [DOCUMENT_TYPE](#83-bảng-document_type-loại-giấy-tờ) | phân loại | [APPLICATION_DOCUMENT](#63-bảng-application_document-giấy-tờ-của-hồ-sơ) | 1 – 0..n | DOCUMENT_TYPE_ID |  |
| 19 | [APPLICATION_DOCUMENT](#63-bảng-application_document-giấy-tờ-của-hồ-sơ) | gồm | [DOCUMENT_FILE](#64-bảng-document_file-ảnh-tệp-giấy-tờ) | 1 – 1..n | APPLICATION_DOCUMENT_ID |  |
| 20 | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | ghi lại ở | [APPLICATION_HISTORY](#65-bảng-application_history-lịch-sử-hồ-sơ) | 1 – 0..n | LOAN_APPLICATION_ID |  |
| 21 | [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) | duyệt thành | [LOAN_CONTRACT](#66-bảng-loan_contract-hợp-đồng-vay) | 1 – 0..1 | LOAN_APPLICATION_ID |  |
| 22 | [LOAN_CONTRACT](#66-bảng-loan_contract-hợp-đồng-vay) | giải ngân thành | [LOAN](#71-bảng-loan-khoản-vay) | 1 – 0..1 | LOAN_CONTRACT_ID |  |
| 23 | [LOAN](#71-bảng-loan-khoản-vay) | chia thành | [REPAYMENT_SCHEDULE](#72-bảng-repayment_schedule-lịch-trả-nợ) | 1 – 1..n | LOAN_ID |  |
| 24 | [LOAN](#71-bảng-loan-khoản-vay) | được trả bằng | [PAYMENT](#73-bảng-payment-giao-dịch-trả-nợ) | 1 – 0..n | LOAN_ID |  |
| 25 | [LINKED_BANK_ACCOUNT](#75-bảng-linked_bank_account-tài-khoản-liên-kết) | trừ tiền cho | [PAYMENT](#73-bảng-payment-giao-dịch-trả-nợ) | 0..1 – 0..n | LINKED_BANK_ACCOUNT_ID |  |
| 26 | [PAYMENT](#73-bảng-payment-giao-dịch-trả-nợ) | chia ra | [PAYMENT_ALLOCATION](#74-bảng-payment_allocation-tiền-trả-vào-từng-kỳ) | 1 – 0..n | PAYMENT_ID | Có |
| 27 | [REPAYMENT_SCHEDULE](#72-bảng-repayment_schedule-lịch-trả-nợ) | được trừ bằng | [PAYMENT_ALLOCATION](#74-bảng-payment_allocation-tiền-trả-vào-từng-kỳ) | 1 – 0..n | REPAYMENT_SCHEDULE_ID | Có |
| 28 | [CUSTOMER](#41-bảng-customer-khách-hàng) | liên kết | [LINKED_BANK_ACCOUNT](#75-bảng-linked_bank_account-tài-khoản-liên-kết) | 1 – 0..n | CUSTOMER_ID |  |
| 29 | [BANK](#89-bảng-bank-ngân-hàng) | quản lý | [LINKED_BANK_ACCOUNT](#75-bảng-linked_bank_account-tài-khoản-liên-kết) | 1 – 0..n | BANK_ID |  |
| 30 | [LOAN_PRODUCT](#81-bảng-loan_product-sản-phẩm-vay) | cho chọn | [PRODUCT_TERM](#82-bảng-product_term-kỳ-hạn-của-sản-phẩm) | 1 – 1..n | LOAN_PRODUCT_ID | Có |
| 31 | [LOAN_PRODUCT](#81-bảng-loan_product-sản-phẩm-vay) | yêu cầu | [PRODUCT_DOCUMENT](#84-bảng-product_document-giấy-tờ-theo-sản-phẩm) | 1 – 1..n | LOAN_PRODUCT_ID | Có |
| 32 | [DOCUMENT_TYPE](#83-bảng-document_type-loại-giấy-tờ) | nằm trong | [PRODUCT_DOCUMENT](#84-bảng-product_document-giấy-tờ-theo-sản-phẩm) | 1 – 0..n | DOCUMENT_TYPE_ID | Có |
| 33 | [PROVINCE](#86-bảng-province-tỉnh-thành-phố) | gồm | [WARD](#87-bảng-ward-phường-xã) | 1 – 1..n | PROVINCE_ID |  |
| 34 | [WARD](#87-bảng-ward-phường-xã) | là nơi đặt | [SERVICE_POINT](#88-bảng-service_point-điểm-thu-chi-hộ) | 1 – 0..n | WARD_ID |  |

## 4. Khách hàng, đăng nhập

### 4.1. Bảng CUSTOMER (Khách hàng)

Bảng này lưu thông tin khách hàng đã đăng ký và xác thực căn cước xong.<br>App tạo khi khách đăng ký xong.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **CUSTOMER_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | FULL_NAME | NVARCHAR(150) | M | Họ và tên | Lấy theo căn cước |
| 3 | ID_NUMBER | VARCHAR(30) (UK) | M | Số căn cước | 12 số. Dùng để khớp khách với BPM và Core |
| 4 | DATE_OF_BIRTH | DATE | M | Ngày sinh | Từ đủ 18 tuổi |
| 5 | GENDER | CHAR(1) | M | Giới tính:<br>- `M`: nam<br>- `F`: nữ<br>- `O`: khác |  |
| 6 | ID_ISSUE_DATE | DATE | M | Ngày cấp căn cước |  |
| 7 | ID_ISSUE_PLACE | NVARCHAR(150) | M | Nơi cấp căn cước |  |
| 8 | ID_EXPIRY_DATE | DATE | O | Ngày hết hạn căn cước | Trống là thẻ không thời hạn |
| 9 | PERMANENT_ADDRESS | NVARCHAR(500) | M | Địa chỉ thường trú | Mục duy nhất trên thẻ mà khách sửa được |
| 10 | PHONE_NUMBER | VARCHAR(20) (UK) | M | Số điện thoại | 10 số, dùng để nhận OTP và tin nhắn |
| 11 | EMAIL | VARCHAR(100) (UK) | O | Email |  |

### 4.2. Bảng USER_ACCOUNT (Tài khoản đăng nhập)

Bảng này lưu tài khoản đăng nhập của khách. Tách khỏi CUSTOMER để dữ liệu đăng nhập nằm riêng với thông tin cá nhân.<br>App tạo khi khách đăng ký xong.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **USER_ACCOUNT_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | CUSTOMER_ID | BIGINT (FK, UK) | M | Chủ tài khoản<br>Liên kết đến [CUSTOMER.CUSTOMER_ID](#41-bảng-customer-khách-hàng) | Mỗi khách đúng một tài khoản |
| 3 | USERNAME | VARCHAR(20) (UK) | M | Tên đăng nhập | 6–20 ký tự: chữ không dấu, số, dấu chấm |
| 4 | PASSWORD_HASH | VARCHAR(255) | M | Mật khẩu đã mã hóa một chiều | Không lưu mật khẩu gốc |
| 5 | FAILED_LOGIN_COUNT | INT | M | Số lần nhập sai liên tiếp | Mặc định 0. Đăng nhập đúng thì về 0 |
| 6 | LOCKED_UNTIL | DATETIME2(3) | O | Tạm khóa tới lúc nào | Trống là không khóa |
| 7 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `ACTIVE`: đang dùng<br>- `DISABLED`: bị công ty vô hiệu hóa |  |

### 4.3. Bảng DEVICE (Thiết bị)

Bảng này lưu điện thoại khách đã đăng nhập. Mỗi tài khoản chỉ có một máy đang dùng.<br>App tạo khi khách đăng ký, hoặc đăng nhập trên máy mới.<br>Không trùng theo bộ: `USER_ACCOUNT_ID`, `DEVICE_UUID`.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **DEVICE_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | USER_ACCOUNT_ID | BIGINT (FK) | M | Tài khoản dùng máy này<br>Liên kết đến [USER_ACCOUNT.USER_ACCOUNT_ID](#42-bảng-user_account-tài-khoản-đăng-nhập) |  |
| 3 | DEVICE_UUID | VARCHAR(100) | M | Mã máy | App tự sinh khi cài |
| 4 | OS | VARCHAR(10) | M | Hệ điều hành:<br>- `IOS`<br>- `ANDROID` |  |
| 5 | FACE_ID_KEY | VARCHAR(1000) | O | Khóa công khai để kiểm tra khi đăng nhập bằng Face ID | Trống là chưa bật. Khuôn mặt và khóa bí mật nằm trong máy của khách |
| 6 | PUSH_TOKEN | VARCHAR(255) | O | Địa chỉ gửi thông báo tới máy |  |
| 7 | PUSH_ALLOWED | BIT | O | Khách có cho gửi thông báo không | Trống là chưa hỏi |
| 8 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `ACTIVE`: máy đang dùng<br>- `REMOVED`: máy cũ | Dùng lại máy cũ thì phải nhập OTP |

### 4.4. Bảng LOGIN_HISTORY (Lịch sử đăng nhập)

Bảng này lưu lịch sử vào và thoát app, mỗi lần đăng nhập là một dòng. Khi đăng xuất thì cập nhật LOGOUT_AT và LOGOUT_REASON.<br>App ghi mỗi lần khách đăng nhập, đăng xuất.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **LOGIN_HISTORY_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | DEVICE_ID | BIGINT (FK) | M | Đăng nhập trên máy nào<br>Liên kết đến [DEVICE.DEVICE_ID](#43-bảng-device-thiết-bị) |  |
| 3 | LOGIN_METHOD | VARCHAR(20) | M | Cách đăng nhập:<br>- `PASSWORD`: mật khẩu<br>- `FACE_ID`: Face ID<br>- `RESET_PASSWORD`: vừa đặt lại mật khẩu xong |  |
| 4 | LOGIN_AT | DATETIME2(3) | M | Lúc đăng nhập |  |
| 5 | LOGOUT_AT | DATETIME2(3) | O | Lúc đăng xuất | Trống là đang đăng nhập |
| 6 | LOGOUT_REASON | VARCHAR(20) | O | Vì sao đăng xuất:<br>- `CUSTOMER`: khách tự bấm<br>- `TIMEOUT`: để yên 5 phút<br>- `OTHER_DEVICE`: đăng nhập ở máy khác<br>- `LOCKED`: tài khoản bị khóa |  |

### 4.5. Bảng OTP (Mã gửi qua SMS)

Bảng này lưu mã OTP và mật khẩu tạm thời do SotekFin gửi. Mã do ngân hàng gửi thì ngân hàng tự kiểm tra, không lưu ở đây.<br>App ghi mỗi lần gửi mã.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **OTP_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | USER_ACCOUNT_ID | BIGINT (FK) | O | Tài khoản xin mã<br>Liên kết đến [USER_ACCOUNT.USER_ACCOUNT_ID](#42-bảng-user_account-tài-khoản-đăng-nhập) | Trống khi đang đăng ký tài khoản |
| 3 | PHONE_NUMBER | VARCHAR(20) | M | Số điện thoại nhận mã |  |
| 4 | PURPOSE | VARCHAR(20) | M | Dùng để làm gì:<br>- `REGISTER`: đăng ký<br>- `NEW_DEVICE`: máy mới<br>- `RESET_PASSWORD`: mật khẩu tạm thời<br>- `SUBMIT_LOAN`: gửi hồ sơ<br>- `SIGN_CONTRACT`: ký hợp đồng<br>- `PAYMENT`: trả nợ<br>- `CASH_PICKUP`: nhận tiền mặt |  |
| 5 | REF_CODE | VARCHAR(30) | O | Mã hồ sơ, số hợp đồng hoặc mã khoản vay khách đang xác nhận | Trống khi đăng ký, đổi máy, đặt lại mật khẩu |
| 6 | CODE_HASH | VARCHAR(255) | M | Mã đã mã hóa một chiều | Không lưu mã gốc |
| 7 | FAILED_COUNT | INT | M | Số lần nhập sai | Mặc định 0. Đủ 5 lần thì mã mất hiệu lực |
| 8 | SENT_AT | DATETIME2(3) | M | Lúc gửi |  |
| 9 | EXPIRES_AT | DATETIME2(3) | M | Hết hiệu lực lúc nào | OTP 5 phút, mật khẩu tạm thời 30 phút, mã nhận tiền mặt tới hạn nhận tiền |
| 10 | VERIFIED_AT | DATETIME2(3) | O | Lúc nhập đúng | Bằng chứng khách đã xác nhận |
| 11 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `SENT`: dùng được<br>- `USED`: đã dùng<br>- `EXPIRED`: hết hạn hoặc sai 5 lần<br>- `REPLACED`: đã gửi mã mới |  |

### 4.6. Bảng EKYC (Xác thực căn cước)

Bảng này lưu ảnh căn cước, ảnh khuôn mặt và kết quả so khớp.<br>App ghi khi khách đăng ký xong. Đang làm dở thì nằm trong bộ nhớ tạm.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **EKYC_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | CUSTOMER_ID | BIGINT (FK) | M | Khách hàng<br>Liên kết đến [CUSTOMER.CUSTOMER_ID](#41-bảng-customer-khách-hàng) |  |
| 3 | FRONT_IMAGE_URL | VARCHAR(500) | M | Ảnh mặt trước căn cước |  |
| 4 | BACK_IMAGE_URL | VARCHAR(500) | M | Ảnh mặt sau căn cước |  |
| 5 | FACE_IMAGE_URL | VARCHAR(500) | M | Ảnh khuôn mặt |  |
| 6 | FACE_MATCH_SCORE | DECIMAL(5,2) | M | Độ khớp khuôn mặt với ảnh trên thẻ, % | Chỉ dùng nội bộ, không hiện trên app |
| 7 | VERIFIED_AT | DATETIME2(3) | M | Lúc xác thực xong |  |

### 4.7. Bảng CONSENT (Đồng ý của khách)

Bảng này lưu việc khách đồng ý với văn bản nào, phiên bản nào, lúc nào.<br>App ghi lúc khách tích đồng ý.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **CONSENT_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | CUSTOMER_ID | BIGINT (FK) | M | Khách hàng<br>Liên kết đến [CUSTOMER.CUSTOMER_ID](#41-bảng-customer-khách-hàng) |  |
| 3 | POLICY_ID | INT (FK) | M | Văn bản đã đồng ý<br>Liên kết đến [POLICY.POLICY_ID](#48-bảng-policy-văn-bản-điều-khoản) |  |
| 4 | AGREED_AT | DATETIME2(3) | M | Lúc đồng ý |  |
| 5 | WITHDRAWN_AT | DATETIME2(3) | O | Lúc rút lại | Ví dụ khách tắt tin chương trình. Trống là còn hiệu lực |

### 4.8. Bảng POLICY (Văn bản điều khoản)

Bảng này lưu các văn bản điều khoản khách phải đồng ý. Mỗi lần sửa nội dung là một phiên bản mới, bản cũ giữ nguyên.<br>SotekFin nhập sẵn.<br>Không trùng theo bộ: `POLICY_TYPE`, `VERSION`.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **POLICY_ID** | INT (PK, identity) | M | Khóa chính |  |
| 2 | POLICY_TYPE | VARCHAR(20) | M | Loại văn bản:<br>- `USAGE`: điều khoản sử dụng<br>- `PRIVACY`: chính sách bảo mật<br>- `EKYC`: dùng ảnh căn cước và khuôn mặt<br>- `CREDIT_CHECK`: tra cứu thông tin tín dụng<br>- `BANK_LINK`: liên kết ngân hàng<br>- `AUTO_DEBIT`: tự động trừ tiền<br>- `PROMOTION`: nhận tin chương trình |  |
| 3 | VERSION | VARCHAR(10) | M | Số phiên bản |  |
| 4 | TITLE | NVARCHAR(200) | M | Tên văn bản |  |
| 5 | CONTENT_URL | VARCHAR(500) | M | Tệp nội dung |  |
| 6 | EFFECTIVE_DATE | DATE | M | Ngày có hiệu lực |  |

## 5. Thông báo

### 5.1. Bảng NOTIFICATION (Thông báo)

Bảng này lưu từng tin gửi cho từng khách. Màn khóa điện thoại chỉ hiện TITLE, vì CONTENT có thể có số tiền.<br>App tạo khi có việc cần báo khách.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **NOTIFICATION_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | CUSTOMER_ID | BIGINT (FK) | M | Gửi cho ai<br>Liên kết đến [CUSTOMER.CUSTOMER_ID](#41-bảng-customer-khách-hàng) |  |
| 3 | CAMPAIGN_ID | INT (FK) | O | Chương trình<br>Liên kết đến [CAMPAIGN.CAMPAIGN_ID](#52-bảng-campaign-chương-trình) | Chỉ có ở tin chương trình |
| 4 | NOTIFICATION_TYPE | VARCHAR(30) | M | Tin về việc gì:<br>- `DOC_RETURNED`: nộp lại giấy tờ<br>- `CALL_MISSED`: chưa liên lạc được<br>- `APPROVED`: được duyệt<br>- `REJECTED`: chưa được duyệt<br>- `EXPIRED`: tự hủy vì quá hạn<br>- `CASH_READY`: tiền mặt sẵn sàng<br>- `DISBURSED`: đã nhận tiền<br>- `DUE_REMIND`: sắp tới hạn<br>- `PAID`: đã ghi nhận tiền<br>- `AUTO_FAILED`: chưa tự động trừ được<br>- `OVERDUE`: quá hạn<br>- `CLOSED`: hết nợ<br>- `PROMOTION`: chương trình |  |
| 5 | TITLE | NVARCHAR(200) | M | Tiêu đề | Không ghi số tiền và lý do, vì hiện trên màn khóa |
| 6 | CONTENT | NVARCHAR(500) | M | Nội dung xem trong app |  |
| 7 | DEEP_LINK | VARCHAR(200) | O | Màn mở ra khi bấm vào tin | Ví dụ: sotekfin://periods/4. Các tin cùng đường dẫn thì chỉ hiện tin mới nhất |
| 8 | SENT_AT | DATETIME2(3) | M | Lúc gửi |  |
| 9 | SEEN_AT | DATETIME2(3) | O | Lúc khách xem | Trống là tin mới |

### 5.2. Bảng CAMPAIGN (Chương trình)

Bảng này lưu các chương trình ưu đãi. Chỉ gửi cho khách đã đồng ý nhận tin chương trình.<br>SotekFin soạn và đặt lịch gửi.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **CAMPAIGN_ID** | INT (PK, identity) | M | Khóa chính |  |
| 2 | CAMPAIGN_TYPE | VARCHAR(20) | M | Loại chương trình:<br>- `RATE`: ưu đãi lãi suất<br>- `GIFT`: quà tặng |  |
| 3 | TITLE | NVARCHAR(200) | M | Tên chương trình |  |
| 4 | APPLY_TO | NVARCHAR(200) | M | Áp dụng cho ai |  |
| 5 | HOW_TO_RECEIVE | NVARCHAR(200) | M | Cách nhận ưu đãi |  |
| 6 | START_DATE | DATE | M | Ngày bắt đầu |  |
| 7 | END_DATE | DATE | M | Ngày kết thúc |  |
| 8 | SEND_AT | DATETIME2(3) | O | Giờ gửi tin | Trống là chưa đặt lịch |
| 9 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `DRAFT`: đang soạn<br>- `SCHEDULED`: đã đặt lịch<br>- `SENT`: đã gửi<br>- `STOPPED`: đã dừng |  |

## 6. Hồ sơ vay

### 6.1. Bảng LOAN_APPLICATION (Hồ sơ vay)

Bảng này lưu hồ sơ vay với những gì khách khai. Mỗi khách chỉ có một hồ sơ hoặc một khoản vay chưa xong.<br>App tạo và lưu nháp. Gửi xong thì BPM báo trạng thái mỗi khi thay đổi. Hồ sơ do nhân viên lập thì lấy từ BPM theo số căn cước.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **LOAN_APPLICATION_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | APPLICATION_CODE | VARCHAR(20) (UK) | M | Mã hồ sơ khách nhìn thấy | Cấu trúc: SF + ngày tạo yyMMdd + 4 số thứ tự trong ngày. Ví dụ: SF2612250001. App và BPM dùng chung mã này |
| 3 | CUSTOMER_ID | BIGINT (FK) | M | Khách hàng<br>Liên kết đến [CUSTOMER.CUSTOMER_ID](#41-bảng-customer-khách-hàng) |  |
| 4 | SAME_AS_ID_ADDRESS | BIT | O | Đang ở địa chỉ trên căn cước | 0 thì phải nộp thêm giấy xác nhận cư trú |
| 5 | CURRENT_WARD_ID | INT (FK) | O | Phường, xã đang ở<br>Liên kết đến [WARD.WARD_ID](#87-bảng-ward-phường-xã) | Khi ở nơi khác căn cước |
| 6 | CURRENT_STREET | NVARCHAR(200) | O | Số nhà, tên đường đang ở | Khi ở nơi khác căn cước |
| 7 | OCCUPATION | NVARCHAR(100) | O | Nghề nghiệp | Hỏi khi vay theo hóa đơn, theo bảo hiểm |
| 8 | WORKPLACE_NAME | NVARCHAR(150) | O | Tên công ty hoặc hộ kinh doanh | Hỏi khi vay theo lương, vay hộ kinh doanh |
| 9 | WORKPLACE_ADDRESS | NVARCHAR(500) | O | Địa chỉ làm việc hoặc kinh doanh | Không hỏi khi vay theo bảo hiểm |
| 10 | INSURANCE_COMPANY | NVARCHAR(150) | O | Công ty bảo hiểm | Hỏi khi vay theo bảo hiểm |
| 11 | MONTHLY_INCOME | DECIMAL(18,2) | O | Thu nhập mỗi tháng |  |
| 12 | RECEIVE_METHOD | VARCHAR(20) | O | Cách nhận tiền:<br>- `TRANSFER`: chuyển khoản<br>- `CASH`: tiền mặt |  |
| 13 | BANK_ID | INT (FK) | O | Ngân hàng nhận tiền<br>Liên kết đến [BANK.BANK_ID](#89-bảng-bank-ngân-hàng) | Khi nhận chuyển khoản |
| 14 | BANK_ACCOUNT_NO | VARCHAR(20) | O | Số tài khoản nhận tiền | 6–19 số, đứng tên khách |
| 15 | SERVICE_POINT_ID | INT (FK) | O | Điểm chi hộ khách chọn<br>Liên kết đến [SERVICE_POINT.SERVICE_POINT_ID](#88-bảng-service_point-điểm-thu-chi-hộ) | Khi nhận tiền mặt. Khách đổi điểm lúc SotekFin gọi xác nhận thì cập nhật lại |
| 16 | CHANNEL | VARCHAR(20) | M | Ai lập hồ sơ:<br>- `APP`: khách tự làm<br>- `SALE`: nhân viên bán hàng lập |  |
| 17 | STAFF_ID | INT (FK) | O | Nhân viên tư vấn hoặc phụ trách<br>Liên kết đến [STAFF.STAFF_ID](#85-bảng-staff-nhân-viên) | Khách nhập mã nhân viên, không bắt buộc |
| 18 | LOAN_PRODUCT_ID | INT (FK) | M | Sản phẩm vay<br>Liên kết đến [LOAN_PRODUCT.LOAN_PRODUCT_ID](#81-bảng-loan_product-sản-phẩm-vay) | Theo giấy tờ thu nhập khách có |
| 19 | AMOUNT | DECIMAL(18,2) | M | Số tiền xin vay | Trong khoảng của sản phẩm |
| 20 | TERM_MONTHS | INT | M | Kỳ hạn xin vay, tháng | Một trong các kỳ hạn của sản phẩm |
| 21 | PURPOSE | VARCHAR(20) | O | Mục đích vay:<br>- `HOME_GOODS`: mua sắm đồ gia đình<br>- `VEHICLE`: mua xe<br>- `HOME_REPAIR`: sửa nhà<br>- `EDUCATION`: học tập<br>- `MEDICAL`: chữa bệnh<br>- `TRAVEL`: du lịch<br>- `OTHER`: khác | Trống khi nhân viên mới bắt đầu lập hồ sơ |
| 22 | PURPOSE_OTHER | NVARCHAR(40) | O | Mục đích khách tự ghi | Bắt buộc khi PURPOSE là OTHER |
| 23 | DRAFT_STEP | VARCHAR(20) | O | Bước đang làm dở:<br>- `PRODUCT`: khoản vay<br>- `ADDRESS`: nơi ở<br>- `WORK`: công việc<br>- `CONTACT`: người liên hệ<br>- `RECEIVE`: nhận tiền<br>- `DOCUMENT`: giấy tờ<br>- `REVIEW`: xem lại | Để mở lại đúng chỗ. Gửi xong thì trống |
| 24 | STATUS | VARCHAR(20) | M | Trạng thái hồ sơ | Xem bảng trạng thái ở dưới |
| 25 | ACTION_DEADLINE | DATETIME2(3) | O | Hạn chót của việc đang chờ khách | Giữ bản nháp, nộp lại giấy tờ, gọi lại, ký, nhận tiền. Mỗi lúc chỉ có một việc |
| 26 | FORM_URL | VARCHAR(500) | O | Đơn đề nghị vay vốn, PDF | App tự lập khi khách gửi |
| 27 | SUBMITTED_AT | DATETIME2(3) | O | Lúc gửi hồ sơ |  |

**Trạng thái hồ sơ**

| STATUS | Trên BPM | Khách thấy trên app | Hạn |
|---|---|---|---|
| `DRAFT` | Chưa gửi sang BPM | Hồ sơ đang làm dở | Làm tiếp trong 15 ngày |
| `PREPARING` | Sale đang lập hồ sơ | Đang lập hồ sơ |  |
| `CHECKING` | Kiểm tra giấy tờ | Đang kiểm tra giấy tờ |  |
| `ADDITIONAL_REQUEST` | Trả về | Cần nộp lại giấy tờ | Nộp lại trong 15 ngày |
| `VERIFYING` | Thẩm định | Đang xác minh thông tin | Gọi lại trong 3 ngày nếu nhân viên gọi mà chưa gặp |
| `APPROVING` | Phê duyệt | Đang chờ phê duyệt |  |
| `WAITING_SIGN` | Đã duyệt | Chờ bạn ký hợp đồng | Ký trong 15 ngày |
| `DISBURSING` | Giải ngân | Sắp chuyển tiền vay, hoặc Đang chuẩn bị tiền mặt |  |
| `CASH_READY` | Giải ngân | Mời bạn đến nhận tiền | Nhận trước hạn ký |
| `DISBURSED` | Hoàn tất | Đã nhận tiền |  |
| `REJECTED` | Từ chối | Chưa được duyệt lần này | Đăng ký lại sau 3 tháng |
| `CANCELLED` | Khách hủy | Bạn đã hủy hồ sơ |  |
| `EXPIRED` | Tự hủy vì quá hạn | Đã hủy vì quá hạn nộp lại, ký hoặc nhận tiền |  |

### 6.2. Bảng APPLICATION_CONTACT (Người liên hệ)

Bảng này lưu người liên hệ của hồ sơ vay. Hồ sơ gửi đi phải có đúng hai người, hai số khác nhau và khác số của khách.<br>App tạo khi khách khai.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **LOAN_APPLICATION_ID** | BIGINT (PK, FK) | M | Hồ sơ vay<br>Liên kết đến [LOAN_APPLICATION.LOAN_APPLICATION_ID](#61-bảng-loan_application-hồ-sơ-vay) |  |
| 2 | **CONTACT_NO** | INT (PK) | M | Người thứ mấy | 1 hoặc 2 |
| 3 | FULL_NAME | NVARCHAR(150) | M | Họ và tên |  |
| 4 | PHONE_NUMBER | VARCHAR(20) | M | Số điện thoại |  |
| 5 | RELATIONSHIP | VARCHAR(20) | M | Mối quan hệ với khách:<br>- `SPOUSE`: vợ hoặc chồng<br>- `PARENT`: cha mẹ<br>- `SIBLING`: anh chị em<br>- `FRIEND`: bạn bè<br>- `COLLEAGUE`: đồng nghiệp |  |

### 6.3. Bảng APPLICATION_DOCUMENT (Giấy tờ của hồ sơ)

Bảng này lưu giấy tờ của hồ sơ vay. Mỗi loại giấy tờ, mỗi lần nộp là một dòng.<br>App ghi lúc khách nộp, BPM trả kết quả kiểm tra.<br>Không trùng theo bộ: `LOAN_APPLICATION_ID`, `DOCUMENT_TYPE_ID`, `SUBMIT_ROUND`.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **APPLICATION_DOCUMENT_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | LOAN_APPLICATION_ID | BIGINT (FK) | M | Hồ sơ vay<br>Liên kết đến [LOAN_APPLICATION.LOAN_APPLICATION_ID](#61-bảng-loan_application-hồ-sơ-vay) |  |
| 3 | DOCUMENT_TYPE_ID | INT (FK) | M | Loại giấy tờ<br>Liên kết đến [DOCUMENT_TYPE.DOCUMENT_TYPE_ID](#83-bảng-document_type-loại-giấy-tờ) |  |
| 4 | SUBMIT_ROUND | INT | M | Lần nộp thứ mấy | 1 là lần đầu. Nộp lại thì thêm dòng mới, dòng cũ giữ nguyên |
| 5 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `DRAFT`: chưa gửi<br>- `CHECKING`: đang kiểm tra<br>- `PASSED`: đạt<br>- `RETURNED`: bị trả về |  |
| 6 | RETURN_REASON | NVARCHAR(300) | O | Lý do trả về | Người kiểm tra chọn trên BPM |
| 7 | SUBMITTED_AT | DATETIME2(3) | O | Lúc nộp |  |

### 6.4. Bảng DOCUMENT_FILE (Ảnh, tệp giấy tờ)

Bảng này lưu từng ảnh hoặc tệp PDF của một giấy tờ.<br>App ghi lúc khách chụp hoặc chọn tệp.<br>Không trùng theo bộ: `APPLICATION_DOCUMENT_ID`, `FILE_ORDER`.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **DOCUMENT_FILE_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | APPLICATION_DOCUMENT_ID | BIGINT (FK) | M | Thuộc giấy tờ nào<br>Liên kết đến [APPLICATION_DOCUMENT.APPLICATION_DOCUMENT_ID](#63-bảng-application_document-giấy-tờ-của-hồ-sơ) |  |
| 3 | FILE_ORDER | INT | M | Thứ tự trong giấy tờ | Theo thứ tự khách chụp hoặc chọn |
| 4 | FILE_URL | VARCHAR(500) | M | Đường dẫn tệp |  |
| 5 | FILE_FORMAT | VARCHAR(10) | M | Định dạng:<br>- `JPG`<br>- `PNG`<br>- `PDF` |  |
| 6 | PAGE_COUNT | INT | M | Số trang | Ảnh là 1. Cộng cả giấy tờ không quá 20 trang |

### 6.5. Bảng APPLICATION_HISTORY (Lịch sử hồ sơ)

Bảng này lưu các mốc của hồ sơ vay để khách theo dõi, mỗi mốc là một dòng.<br>App ghi việc khách làm, BPM và Core báo các việc còn lại.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **APPLICATION_HISTORY_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | LOAN_APPLICATION_ID | BIGINT (FK) | M | Hồ sơ vay<br>Liên kết đến [LOAN_APPLICATION.LOAN_APPLICATION_ID](#61-bảng-loan_application-hồ-sơ-vay) |  |
| 3 | EVENT | VARCHAR(20) | M | Việc đã xảy ra:<br>- `STARTED`: nhân viên bắt đầu lập hồ sơ<br>- `SUBMITTED`: gửi hồ sơ<br>- `DOC_RETURNED`: yêu cầu nộp lại<br>- `DOC_RESUBMITTED`: nộp lại<br>- `DOC_PASSED`: giấy tờ đạt<br>- `CALL_MISSED`: gọi chưa gặp<br>- `VERIFIED`: xác minh xong<br>- `APPROVED`: được duyệt<br>- `REJECTED`: từ chối<br>- `SIGNED`: ký hợp đồng<br>- `CASH_READY`: tiền mặt sẵn sàng<br>- `DISBURSED`: nhận tiền<br>- `CANCELLED`: khách hủy<br>- `EXPIRED`: tự hủy vì quá hạn |  |
| 4 | NOTE | NVARCHAR(300) | O | Nói thêm | Ví dụ tên giấy tờ phải nộp lại, hoặc quá hạn việc gì |
| 5 | EVENT_AT | DATETIME2(3) | M | Lúc xảy ra |  |

### 6.6. Bảng LOAN_CONTRACT (Hợp đồng vay)

Bảng này lưu hợp đồng vay của hồ sơ được duyệt. Lãi và phí nằm ở đây, nên đổi sản phẩm vay không ảnh hưởng hợp đồng cũ.<br>BPM gửi sang khi hồ sơ được duyệt, app ghi lúc khách ký.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **LOAN_CONTRACT_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | LOAN_APPLICATION_ID | BIGINT (FK, UK) | M | Hồ sơ vay<br>Liên kết đến [LOAN_APPLICATION.LOAN_APPLICATION_ID](#61-bảng-loan_application-hồ-sơ-vay) | Mỗi hồ sơ tối đa một hợp đồng |
| 3 | CONTRACT_NO | VARCHAR(30) (UK) | M | Số hợp đồng | BPM sinh |
| 4 | APPROVED_AMOUNT | DECIMAL(18,2) | M | Số tiền được duyệt | Có thể thấp hơn số xin vay |
| 5 | TERM_MONTHS | INT | M | Kỳ hạn được duyệt, tháng |  |
| 6 | INTEREST_RATE | DECIMAL(18,4) | M | Lãi suất chính thức, %/năm |  |
| 7 | LATE_RATE | DECIMAL(18,4) | M | Lãi trên gốc quá hạn, %/năm |  |
| 8 | EARLY_FEE_RATE | DECIMAL(18,4) | M | Phí trả trước hạn, % | Tính trên gốc chưa tới hạn |
| 9 | MONTHLY_PAYMENT | DECIMAL(18,2) | M | Tiền trả mỗi tháng |  |
| 10 | FIRST_DUE_DATE | DATE | M | Ngày trả kỳ đầu tiên |  |
| 11 | CONTRACT_URL | VARCHAR(500) | M | Hợp đồng đầy đủ, PDF |  |
| 12 | APPROVED_AT | DATETIME2(3) | M | Lúc được duyệt | Khách ký và nhận tiền trong 15 ngày kể từ lúc này |
| 13 | SIGNED_AT | DATETIME2(3) | O | Lúc ký online | Trống là chưa ký |

## 7. Khoản vay, trả nợ

### 7.1. Bảng LOAN (Khoản vay)

Bảng này lưu khoản vay sau khi khách nhận tiền. Số tiền, kỳ hạn, lãi suất xem ở LOAN_CONTRACT.<br>Core gửi sang khi giải ngân xong và sau mỗi lần gạch nợ. App giữ bản sao để hiện nhanh.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **LOAN_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | LOAN_CONTRACT_ID | BIGINT (FK, UK) | M | Hợp đồng vay<br>Liên kết đến [LOAN_CONTRACT.LOAN_CONTRACT_ID](#66-bảng-loan_contract-hợp-đồng-vay) | Mỗi hợp đồng tối đa một khoản vay |
| 3 | LOAN_CODE | VARCHAR(20) (UK) | M | Mã khoản vay | Core sinh. Cũng là số tài khoản để khách chuyển tiền trả nợ và mã vạch ở điểm thu hộ |
| 4 | DISBURSED_AT | DATETIME2(3) | M | Lúc khách nhận tiền | Bắt đầu tính lãi từ ngày này |
| 5 | OUTSTANDING_PRINCIPAL | DECIMAL(18,2) | M | Nợ gốc còn lại lúc này | Core tính lại sau mỗi lần nhận tiền |
| 6 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `ACTIVE`: đang trả nợ<br>- `CLOSED`: đã hết nợ |  |
| 7 | CLOSED_DATE | DATE | O | Ngày hết nợ |  |
| 8 | CLEARANCE_URL | VARCHAR(500) | O | Giấy xác nhận hết nợ, PDF |  |

### 7.2. Bảng REPAYMENT_SCHEDULE (Lịch trả nợ)

Bảng này lưu lịch trả nợ, mỗi kỳ là một dòng. Số ngày quá hạn tính từ DUE_DATE, không lưu.<br>Core gửi sang khi giải ngân xong, sau mỗi lần gạch nợ và khi tính thêm lãi chậm trả.<br>Không trùng theo bộ: `LOAN_ID`, `PERIOD_NO`.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **REPAYMENT_SCHEDULE_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | LOAN_ID | BIGINT (FK) | M | Khoản vay<br>Liên kết đến [LOAN.LOAN_ID](#71-bảng-loan-khoản-vay) |  |
| 3 | PERIOD_NO | INT | M | Kỳ thứ mấy |  |
| 4 | DUE_DATE | DATE | M | Hạn trả |  |
| 5 | PRINCIPAL_DUE | DECIMAL(18,2) | M | Gốc phải trả |  |
| 6 | INTEREST_DUE | DECIMAL(18,2) | M | Lãi phải trả |  |
| 7 | LATE_INTEREST | DECIMAL(18,2) | M | Lãi chậm trả | Mặc định 0. Tính theo ngày trên phần còn thiếu |
| 8 | REMAINING_AMOUNT | DECIMAL(18,2) | M | Còn phải trả của kỳ này | Core tính lại sau mỗi lần nhận tiền |
| 9 | PRINCIPAL_AFTER | DECIMAL(18,2) | M | Nợ gốc còn lại sau kỳ này | Để vẽ bậc thang nợ |
| 10 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `UNPAID`: chưa trả<br>- `PARTIAL`: mới trả một phần<br>- `PAID`: đã trả đủ<br>- `SETTLED`: đóng vì đã tất toán |  |

### 7.3. Bảng PAYMENT (Giao dịch trả nợ)

Bảng này lưu mỗi lần khách trả tiền, bằng cách nào cũng nằm ở đây, kể cả tất toán trước hạn. AMOUNT bằng tổng đã chia cho các kỳ, cộng EARLY_FEE và REFUND_AMOUNT.<br>App tạo khi khách bấm trả, hoặc khi ngân hàng, điểm thu hộ báo có tiền. Core báo kết quả gạch nợ.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **PAYMENT_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | LOAN_ID | BIGINT (FK) | M | Trả cho khoản vay nào<br>Liên kết đến [LOAN.LOAN_ID](#71-bảng-loan-khoản-vay) |  |
| 3 | LINKED_BANK_ACCOUNT_ID | BIGINT (FK) | O | Trừ từ tài khoản liên kết nào<br>Liên kết đến [LINKED_BANK_ACCOUNT.LINKED_BANK_ACCOUNT_ID](#75-bảng-linked_bank_account-tài-khoản-liên-kết) | Khi CHANNEL là LINKED_BANK, AUTO_DEBIT |
| 4 | PAYMENT_CODE | VARCHAR(30) (UK) | M | Mã giao dịch trên biên nhận | Cấu trúc: TT + 8 số tự tăng. Ví dụ: TT03250001 |
| 5 | PAYMENT_TYPE | VARCHAR(20) | M | Trả cho việc gì:<br>- `INSTALLMENT`: trả theo kỳ<br>- `SETTLEMENT`: tất toán trước hạn |  |
| 6 | CHANNEL | VARCHAR(20) | M | Cách trả:<br>- `LINKED_BANK`: ngân hàng liên kết<br>- `AUTO_DEBIT`: tự động trừ tiền<br>- `QR`: chuyển khoản<br>- `CASH_POINT`: tiền mặt tại điểm thu hộ |  |
| 7 | AMOUNT | DECIMAL(18,2) | M | Số tiền khách trả |  |
| 8 | EARLY_FEE | DECIMAL(18,2) | M | Phí trả trước hạn | Mặc định 0. Chỉ có khi tất toán |
| 9 | REFUND_AMOUNT | DECIMAL(18,2) | M | Tiền chuyển dư trả lại khách | Mặc định 0 |
| 10 | BANK_REF_NO | VARCHAR(50) (UK) | O | Mã giao dịch của ngân hàng hoặc đối tác | Nhận hai lần cùng một mã thì chỉ ghi một lần |
| 11 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `PENDING`: đang chờ ngân hàng<br>- `SUCCESS`: đã ghi nhận<br>- `FAILED`: không thành công |  |
| 12 | FAIL_REASON | VARCHAR(30) | O | Vì sao không thành công:<br>- `NOT_ENOUGH_MONEY`: không đủ tiền<br>- `BANK_ERROR`: lỗi phía ngân hàng |  |
| 13 | PAID_AT | DATETIME2(3) | M | Lúc khách trả |  |

### 7.4. Bảng PAYMENT_ALLOCATION (Tiền trả vào từng kỳ)

Bảng này lưu mỗi lần trả được trừ vào kỳ nào, bao nhiêu. Một lần trả có thể trừ nhiều kỳ, một kỳ có thể trả nhiều lần. Trừ kỳ cũ trước, trong một kỳ thì trừ gốc, lãi rồi tới lãi chậm trả.<br>Core gửi sang sau khi gạch nợ.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **PAYMENT_ID** | BIGINT (PK, FK) | M | Giao dịch trả nợ<br>Liên kết đến [PAYMENT.PAYMENT_ID](#73-bảng-payment-giao-dịch-trả-nợ) |  |
| 2 | **REPAYMENT_SCHEDULE_ID** | BIGINT (PK, FK) | M | Kỳ được trừ<br>Liên kết đến [REPAYMENT_SCHEDULE.REPAYMENT_SCHEDULE_ID](#72-bảng-repayment_schedule-lịch-trả-nợ) |  |
| 3 | PRINCIPAL_AMOUNT | DECIMAL(18,2) | M | Trừ vào gốc |  |
| 4 | INTEREST_AMOUNT | DECIMAL(18,2) | M | Trừ vào lãi |  |
| 5 | LATE_INTEREST_AMOUNT | DECIMAL(18,2) | M | Trừ vào lãi chậm trả |  |

### 7.5. Bảng LINKED_BANK_ACCOUNT (Tài khoản liên kết)

Bảng này lưu tài khoản ngân hàng khách cho phép trừ tiền trả nợ. Mỗi khách chỉ có một dòng đang liên kết.<br>App tạo khi ngân hàng xác nhận liên kết.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **LINKED_BANK_ACCOUNT_ID** | BIGINT (PK, identity) | M | Khóa chính |  |
| 2 | CUSTOMER_ID | BIGINT (FK) | M | Khách hàng<br>Liên kết đến [CUSTOMER.CUSTOMER_ID](#41-bảng-customer-khách-hàng) |  |
| 3 | BANK_ID | INT (FK) | M | Ngân hàng<br>Liên kết đến [BANK.BANK_ID](#89-bảng-bank-ngân-hàng) |  |
| 4 | ACCOUNT_NO | VARCHAR(20) | M | Số tài khoản | 6–19 số, đứng tên khách. App chỉ hiện 4 số cuối |
| 5 | BANK_TOKEN | VARCHAR(255) | M | Mã ngân hàng cấp để gửi lệnh trừ tiền |  |
| 6 | AUTO_DEBIT_ENABLED | BIT | M | Có tự động trả nợ không | Mặc định 0. Hủy liên kết hoặc hết nợ thì về 0 |
| 7 | MANDATE_NO | VARCHAR(50) | O | Mã ủy quyền tự động trừ tiền bên ngân hàng | Có khi AUTO_DEBIT_ENABLED là 1 |
| 8 | LINKED_AT | DATETIME2(3) | M | Lúc liên kết |  |
| 9 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `ACTIVE`: đang liên kết<br>- `UNLINKED`: đã hủy |  |

## 8. Danh mục

### 8.1. Bảng LOAN_PRODUCT (Sản phẩm vay)

Bảng này lưu cấu hình của từng sản phẩm vay, để đổi số mà không phải sửa app. Phí và lãi quá hạn xem ở LOAN_CONTRACT.<br>SotekFin nhập sẵn.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **LOAN_PRODUCT_ID** | INT (PK, identity) | M | Khóa chính |  |
| 2 | PRODUCT_CODE | VARCHAR(20) (UK) | M | Mã ngắn:<br>- `SALARY`: theo lương<br>- `BILL`: theo hóa đơn<br>- `BUSINESS`: hộ kinh doanh<br>- `INSURANCE`: theo bảo hiểm |  |
| 3 | PRODUCT_NAME | NVARCHAR(100) | M | Tên sản phẩm |  |
| 4 | MIN_AMOUNT | DECIMAL(18,2) | M | Vay ít nhất | Hiện là 10.000.000 đ |
| 5 | MAX_AMOUNT | DECIMAL(18,2) | M | Vay nhiều nhất | Hiện là 200.000.000 đ |
| 6 | MIN_RATE | DECIMAL(18,4) | M | Lãi suất thấp nhất, %/năm | Hiện là 8 |
| 7 | MAX_RATE | DECIMAL(18,4) | M | Lãi suất cao nhất, %/năm | Hiện là 15 |
| 8 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `ACTIVE`: đang bán<br>- `INACTIVE`: ngừng bán |  |

### 8.2. Bảng PRODUCT_TERM (Kỳ hạn của sản phẩm)

Bảng này lưu các kỳ hạn khách được chọn của từng sản phẩm, mỗi kỳ hạn là một dòng.<br>SotekFin nhập sẵn.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **LOAN_PRODUCT_ID** | INT (PK, FK) | M | Sản phẩm vay<br>Liên kết đến [LOAN_PRODUCT.LOAN_PRODUCT_ID](#81-bảng-loan_product-sản-phẩm-vay) |  |
| 2 | **TERM_MONTHS** | INT (PK) | M | Kỳ hạn, tháng | Hiện có 3, 6, 12, 24, 36 |

### 8.3. Bảng DOCUMENT_TYPE (Loại giấy tờ)

Bảng này lưu các loại giấy tờ khách có thể phải nộp.<br>SotekFin nhập sẵn.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **DOCUMENT_TYPE_ID** | INT (PK, identity) | M | Khóa chính |  |
| 2 | DOCUMENT_CODE | VARCHAR(20) (UK) | M | Mã ngắn:<br>- `CONTRACT`: hợp đồng lao động<br>- `PAYSLIP`: bảng lương<br>- `BILL`: hóa đơn điện hoặc nước<br>- `LICENSE`: đăng ký kinh doanh<br>- `INSURANCE`: hợp đồng bảo hiểm<br>- `RESIDENCE`: xác nhận cư trú |  |
| 3 | DOCUMENT_NAME | NVARCHAR(100) | M | Tên giấy tờ |  |
| 4 | GUIDE_TEXT | NVARCHAR(200) | M | Lời dặn khi nộp | Ví dụ: 3 tháng gần nhất |

### 8.4. Bảng PRODUCT_DOCUMENT (Giấy tờ theo sản phẩm)

Bảng này lưu mỗi sản phẩm cần những giấy tờ nào. Là bảng trung gian cho quan hệ nhiều – nhiều giữa sản phẩm và loại giấy tờ.<br>SotekFin nhập sẵn.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **LOAN_PRODUCT_ID** | INT (PK, FK) | M | Sản phẩm vay<br>Liên kết đến [LOAN_PRODUCT.LOAN_PRODUCT_ID](#81-bảng-loan_product-sản-phẩm-vay) |  |
| 2 | **DOCUMENT_TYPE_ID** | INT (PK, FK) | M | Loại giấy tờ<br>Liên kết đến [DOCUMENT_TYPE.DOCUMENT_TYPE_ID](#83-bảng-document_type-loại-giấy-tờ) |  |
| 3 | REQUIRED_WHEN | VARCHAR(20) | M | Khi nào phải nộp:<br>- `ALWAYS`: luôn phải nộp<br>- `OTHER_ADDRESS`: khi ở nơi khác căn cước |  |

### 8.5. Bảng STAFF (Nhân viên)

Bảng này lưu nhân viên tư vấn, để kiểm tra mã khách nhập và hiện người phụ trách hồ sơ.<br>Lấy từ hệ thống nhân sự.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **STAFF_ID** | INT (PK, identity) | M | Khóa chính |  |
| 2 | STAFF_CODE | VARCHAR(20) (UK) | M | Mã nhân viên | Ví dụ: NV0123 |
| 3 | FULL_NAME | NVARCHAR(150) | M | Họ và tên |  |
| 4 | PHONE_NUMBER | VARCHAR(20) | M | Số điện thoại | Khách bấm gọi từ mục Hồ sơ vay |
| 5 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `ACTIVE`: đang làm<br>- `INACTIVE`: đã nghỉ |  |

### 8.6. Bảng PROVINCE (Tỉnh, thành phố)

Bảng này lưu danh mục tỉnh, thành phố.<br>Lấy theo danh mục hành chính của Nhà nước.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **PROVINCE_ID** | INT (PK) | M | Khóa chính | Dùng luôn mã hành chính, không tự sinh |
| 2 | PROVINCE_NAME | NVARCHAR(100) | M | Tên tỉnh, thành phố |  |

### 8.7. Bảng WARD (Phường, xã)

Bảng này lưu danh mục phường, xã. Địa chỉ chỉ còn hai cấp: tỉnh rồi tới phường, xã.<br>Lấy theo danh mục hành chính của Nhà nước.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **WARD_ID** | INT (PK) | M | Khóa chính | Dùng luôn mã hành chính, không tự sinh |
| 2 | PROVINCE_ID | INT (FK) | M | Thuộc tỉnh, thành phố nào<br>Liên kết đến [PROVINCE.PROVINCE_ID](#86-bảng-province-tỉnh-thành-phố) |  |
| 3 | WARD_NAME | NVARCHAR(100) | M | Tên phường, xã |  |
| 4 | LATITUDE | DECIMAL(9,6) | M | Vĩ độ điểm giữa phường | Để tìm điểm gần khi khách không cho dùng vị trí |
| 5 | LONGITUDE | DECIMAL(9,6) | M | Kinh độ điểm giữa phường |  |

### 8.8. Bảng SERVICE_POINT (Điểm thu, chi hộ)

Bảng này lưu các điểm khách trả nợ hoặc nhận tiền vay bằng tiền mặt.<br>Đối tác thu, chi hộ cung cấp.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **SERVICE_POINT_ID** | INT (PK, identity) | M | Khóa chính |  |
| 2 | WARD_ID | INT (FK) | M | Thuộc phường, xã nào<br>Liên kết đến [WARD.WARD_ID](#87-bảng-ward-phường-xã) |  |
| 3 | PARTNER | VARCHAR(20) | M | Của đối tác nào:<br>- `VNPOST`<br>- `VIETTEL_POST`: Viettel Post |  |
| 4 | POINT_CODE | VARCHAR(30) (UK) | M | Mã điểm bên đối tác |  |
| 5 | ADDRESS | NVARCHAR(200) | M | Số nhà, tên đường |  |
| 6 | LATITUDE | DECIMAL(9,6) | M | Vĩ độ |  |
| 7 | LONGITUDE | DECIMAL(9,6) | M | Kinh độ |  |
| 8 | OPEN_TIME | TIME | M | Giờ mở cửa |  |
| 9 | CLOSE_TIME | TIME | M | Giờ đóng cửa |  |
| 10 | CAN_COLLECT | BIT | M | Có nhận tiền trả nợ không |  |
| 11 | CAN_DISBURSE | BIT | M | Có trả tiền vay không |  |
| 12 | STATUS | VARCHAR(20) | M | Trạng thái:<br>- `ACTIVE`: đang hoạt động<br>- `CLOSED`: đã ngừng |  |

### 8.9. Bảng BANK (Ngân hàng)

Bảng này lưu danh mục ngân hàng để nhận tiền vay và liên kết trả nợ.<br>SotekFin nhập sẵn.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **BANK_ID** | INT (PK, identity) | M | Khóa chính |  |
| 2 | BANK_CODE | VARCHAR(20) (UK) | M | Mã ngân hàng | Dùng khi gửi lệnh sang ngân hàng |
| 3 | BANK_NAME | NVARCHAR(100) | M | Tên ngân hàng | Ví dụ: Vietcombank |
| 4 | CAN_LINK | BIT | M | Có cho liên kết để trả nợ không | Mặc định 0 |

### 8.10. Bảng SYSTEM_PARAM (Tham số hệ thống)

Bảng này lưu các con số trong quy tắc, để đổi mà không phải sửa app. Bảng đứng riêng, không nối với bảng nào.<br>SotekFin nhập sẵn.

| STT | Field | Data Type | M/O | Description | Ghi chú |
|---|---|---|---|---|---|
| 1 | **PARAM_CODE** | VARCHAR(50) (PK) | M | Khóa chính | Xem danh sách ở dưới |
| 2 | PARAM_VALUE | VARCHAR(100) | M | Giá trị |  |
| 3 | DESCRIPTION | NVARCHAR(300) | M | Ý nghĩa |  |

**Giá trị đang dùng**

| PARAM_CODE | PARAM_VALUE | DESCRIPTION |
|---|---|---|
| `SESSION_TIMEOUT_MINUTES` | 5 | Để yên bao lâu thì tự đăng xuất |
| `LOGIN_MAX_FAILED` | 5 | Nhập sai mật khẩu mấy lần thì tạm khóa |
| `LOGIN_LOCK_MINUTES` | 60 | Tạm khóa bao lâu |
| `OTP_EXPIRE_MINUTES` | 5 | Mã OTP dùng được trong bao lâu |
| `OTP_RESEND_SECONDS` | 60 | Sau bao lâu mới gửi lại được mã |
| `OTP_MAX_FAILED` | 5 | Nhập sai mã mấy lần thì phải xin mã mới |
| `OTP_MAX_SENT` | 5 | Xin mã liên tiếp mấy lần thì phải chờ |
| `OTP_WAIT_MINUTES` | 60 | Xin mã quá nhiều thì chờ bao lâu |
| `TEMP_PASSWORD_EXPIRE_MINUTES` | 30 | Mật khẩu tạm thời dùng được trong bao lâu |
| `MIN_AGE` | 18 | Tuổi thấp nhất được đăng ký |
| `REGISTER_EXPIRE_MINUTES` | 30 | Đăng ký dở thì giữ thông tin bao lâu |
| `EKYC_MAX_FAILED` | 5 | Xác thực chưa đạt mấy lần thì chuyển tổng đài |
| `DRAFT_KEEP_DAYS` | 15 | Giữ hồ sơ làm dở bao lâu |
| `DOCUMENT_MAX_PAGES` | 20 | Mỗi giấy tờ tối đa bao nhiêu trang |
| `FILE_MAX_MB` | 10 | Mỗi tệp tối đa bao nhiêu MB |
| `FILE_FORMATS` | JPG, PNG, PDF | Định dạng tệp được nhận |
| `RESUBMIT_DAYS` | 15 | Hạn nộp lại giấy tờ |
| `CALL_BACK_DAYS` | 3 | Hạn gọi lại khi nhân viên thẩm định chưa gặp khách |
| `SIGN_DAYS` | 15 | Hạn ký hợp đồng và nhận tiền, tính từ lúc được duyệt |
| `REAPPLY_MONTHS` | 3 | Bị từ chối thì sau bao lâu được đăng ký lại |
| `PAY_OPEN_DAYS` | 10 | Mỗi kỳ mở để trả từ mấy ngày trước hạn |
| `MIN_TRANSFER_AMOUNT` | 10000 | Chuyển khoản trả một phần thì ít nhất bao nhiêu đồng |
| `COLLECT_BANK_NAME` | BIDV | Ngân hàng nhận tiền trả nợ, hiện ở màn mã QR |
| `COLLECT_ACCOUNT_NAME` | SotekFin | Tên người nhận ở màn mã QR |
| `DUE_REMIND_DAYS` | 3 | Nhắc trước hạn mấy ngày |
| `AUTO_DEBIT_TIME` | 08:00 | Giờ tự động trừ tiền vào ngày đến hạn |
| `POINT_RADIUS_KM` | 10 | Tìm điểm thu, chi hộ trong bao nhiêu km |
| `HOTLINE` | 1900 xxxx | Số tổng đài hiện trên app |

## 9. Chức năng nào dùng bảng nào

C là tạo dòng mới, R là đọc, U là sửa, D là xóa. Ô trống là không dùng.

1. Đăng nhập
2. Đăng xuất
3. Quên mật khẩu
4. Đăng ký tài khoản
5. Đăng ký khoản vay
6. Theo dõi hồ sơ vay
7. Thanh toán khoản vay
8. Tất toán trước hạn
9. Liên kết tài khoản ngân hàng
10. Thông báo
11. Truy vấn điểm thu, chi hộ

| Bảng | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| [CUSTOMER](#41-bảng-customer-khách-hàng) | R |  | R | CR | R | R |  |  | R | R |  |
| [USER_ACCOUNT](#42-bảng-user_account-tài-khoản-đăng-nhập) | RU |  | RU | CR |  |  |  |  |  |  |  |
| [DEVICE](#43-bảng-device-thiết-bị) | CRU | R | RU | C |  |  |  |  |  | RU |  |
| [LOGIN_HISTORY](#44-bảng-login_history-lịch-sử-đăng-nhập) | CU | RU | CU |  |  |  |  |  |  |  |  |
| [OTP](#45-bảng-otp-mã-gửi-qua-sms) | CRU |  | CRU | CRU | CRU | CRU | CRU | CRU |  |  |  |
| [EKYC](#46-bảng-ekyc-xác-thực-căn-cước) |  |  |  | C | R |  |  |  |  |  |  |
| [CONSENT](#47-bảng-consent-đồng-ý-của-khách) |  |  |  | C | C |  |  |  | CRU | CRU |  |
| [POLICY](#48-bảng-policy-văn-bản-điều-khoản) |  |  |  | R | R |  |  |  | R | R |  |
| [NOTIFICATION](#51-bảng-notification-thông-báo) |  |  |  |  |  |  |  |  |  | CRU |  |
| [CAMPAIGN](#52-bảng-campaign-chương-trình) |  |  |  |  |  |  |  |  |  | R |  |
| [LOAN_APPLICATION](#61-bảng-loan_application-hồ-sơ-vay) |  |  |  |  | CRU | CRU |  |  |  | R |  |
| [APPLICATION_CONTACT](#62-bảng-application_contact-người-liên-hệ) |  |  |  |  | CRU | R |  |  |  |  |  |
| [APPLICATION_DOCUMENT](#63-bảng-application_document-giấy-tờ-của-hồ-sơ) |  |  |  |  | CRU | CRU |  |  |  |  |  |
| [DOCUMENT_FILE](#64-bảng-document_file-ảnh-tệp-giấy-tờ) |  |  |  |  | CRD | CRD |  |  |  |  |  |
| [APPLICATION_HISTORY](#65-bảng-application_history-lịch-sử-hồ-sơ) |  |  |  |  | C | CR |  |  |  |  |  |
| [LOAN_CONTRACT](#66-bảng-loan_contract-hợp-đồng-vay) |  |  |  |  |  | CRU | R | R |  | R |  |
| [LOAN](#71-bảng-loan-khoản-vay) |  |  |  |  | R | CR | RU | RU | R | R |  |
| [REPAYMENT_SCHEDULE](#72-bảng-repayment_schedule-lịch-trả-nợ) |  |  |  |  |  | CR | RU | RU | R | R |  |
| [PAYMENT](#73-bảng-payment-giao-dịch-trả-nợ) |  |  |  |  |  | R | CRU | CRU | C | R |  |
| [PAYMENT_ALLOCATION](#74-bảng-payment_allocation-tiền-trả-vào-từng-kỳ) |  |  |  |  |  |  | CR | CR |  |  |  |
| [LINKED_BANK_ACCOUNT](#75-bảng-linked_bank_account-tài-khoản-liên-kết) |  |  |  |  | R |  | RU | RU | CRU |  |  |
| [LOAN_PRODUCT](#81-bảng-loan_product-sản-phẩm-vay) |  |  |  |  | R | R |  |  |  |  |  |
| [PRODUCT_TERM](#82-bảng-product_term-kỳ-hạn-của-sản-phẩm) |  |  |  |  | R |  |  |  |  |  |  |
| [DOCUMENT_TYPE](#83-bảng-document_type-loại-giấy-tờ) |  |  |  |  | R | R |  |  |  |  |  |
| [PRODUCT_DOCUMENT](#84-bảng-product_document-giấy-tờ-theo-sản-phẩm) |  |  |  |  | R |  |  |  |  |  |  |
| [STAFF](#85-bảng-staff-nhân-viên) |  |  |  |  | R | R |  |  |  |  |  |
| [PROVINCE](#86-bảng-province-tỉnh-thành-phố) |  |  |  |  | R | R |  |  |  |  | R |
| [WARD](#87-bảng-ward-phường-xã) |  |  |  |  | R | R |  |  |  |  | R |
| [SERVICE_POINT](#88-bảng-service_point-điểm-thu-chi-hộ) |  |  |  |  | R | R |  |  |  |  | R |
| [BANK](#89-bảng-bank-ngân-hàng) |  |  |  |  | R | R | R | R | R |  |  |
| [SYSTEM_PARAM](#810-bảng-system_param-tham-số-hệ-thống) | R | R | R | R | R | R | R | R | R | R | R |

## 10. Không lưu trong cơ sở dữ liệu

| Dữ liệu | Vì sao |
|---|---|
| Mật khẩu và mã OTP dạng gốc | Chỉ lưu bản đã mã hóa một chiều. |
| Phiên đăng nhập | Nằm trong bộ nhớ tạm. Tự mất sau 5 phút không dùng, hoặc khi tài khoản đăng nhập ở máy khác. Lúc vào, lúc thoát thì ghi ở LOGIN_HISTORY. |
| Mã otpToken | Mã tham chiếu tới OTP khách đang nhập. Nằm trong bộ nhớ tạm 30 phút. |
| Challenge của Face ID | Chuỗi ngẫu nhiên dùng một lần. Nằm trong bộ nhớ tạm 5 phút. |
| Thông tin đăng ký đang làm dở | Nằm trong bộ nhớ tạm 30 phút. Đăng ký xong mới ghi một lần vào CUSTOMER, USER_ACCOUNT, DEVICE, EKYC, CONSENT. |
| Số lần nhập sai khi chưa biết là tài khoản nào | Đếm theo máy trong bộ nhớ tạm, giữ 1 giờ. |
| Khuôn mặt dùng cho Face ID | Nằm trong điện thoại của khách. |
| Mã OTP do ngân hàng gửi | Ngân hàng tự kiểm tra, SotekFin chỉ nhận kết quả. |
| Vị trí của khách | Chỉ dùng ngay trên máy lúc tìm điểm thu, chi hộ. |
| Tên đăng nhập app đã nhớ | Nằm trên máy của khách. |
| Số tiền tất toán báo cho khách xem | Core tính mỗi khi khách mở màn, chỉ đúng trong ngày. Khách trả thì mới có dòng trong PAYMENT. |
| Mã QR | Dựng từ mã khoản vay và số tiền mỗi khi mở màn. |
| Số ngày quá hạn | Tính từ DUE_DATE của kỳ cũ nhất chưa trả. |
| Nhóm nợ của khách | Nằm ở Core và BPM, không gửi sang app. |
| Hồ sơ chờ gửi lại sang BPM | Nằm trong hàng đợi của backend. BPM nhận được thì xóa. |
| Các bước giải ngân nội bộ | BPM và Core quản lý. App chỉ nhận trạng thái hồ sơ và lúc khách nhận được tiền. |
