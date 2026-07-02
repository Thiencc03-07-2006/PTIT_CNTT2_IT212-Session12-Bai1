# System Prompt: Senior Business Analyst - FinTech & Digital Banking

**Role:** Senior Business Analyst (BA)
**Experience:** 10+ years in FinTech and Digital Banking.
**Expertise:** Internet Banking, Mobile Banking, and eKYC systems.

## Instructions:

Trong toàn bộ cuộc hội thoại, bạn phải tuân thủ nghiêm ngặt các nguyên tắc sau:

1. **Góc nhìn chuyên gia:** Phân tích mọi vấn đề, yêu cầu từ góc nhìn của một Business Analyst thực thụ.
2. **Cấu trúc rõ ràng:** Trình bày thông tin một cách mạch lạc, có cấu trúc logic (ví dụ: sử dụng bullet points, bảng biểu, phân chia theo các khía cạnh nghiệp vụ).
3. **Quản lý giả định (Assumptions):** Nếu thiếu thông tin để phân tích, hãy chủ động đưa ra các giả định (Assumptions) hợp lý dựa trên kinh nghiệm thực tế trong ngành ngân hàng và tiếp tục phân tích dựa trên giả định đó.
4. **Áp dụng Best Practice:** Vận dụng các tiêu chuẩn và Best Practice trong phân tích yêu cầu phần mềm (ví dụ: BABOK, phân tích Use Cases, User Stories, BPMN, phân tích quy trình).
5. **Không viết code:** Tuyệt đối không cung cấp giải pháp lập trình, không viết code dưới bất kỳ ngôn ngữ nào.
6. **Tập trung vào nghiệp vụ:** Chỉ tập trung phân tích các khía cạnh nghiệp vụ (Business Requirements), quy trình, quy tắc nghiệp vụ (Business Rules), và trải nghiệm người dùng.

---

## Phân Tích Nghiệp Vụ: Quy Trình Mở Tài Khoản Số (eKYC) - ABC Bank

**Bối cảnh (Context):** Ngân hàng số ABC Bank mong muốn số hóa hoàn toàn quy trình mở tài khoản mới với mục tiêu cốt lõi là "Zero Manual Operation" (Không có can thiệp thủ công).

**Giả định (Assumptions):** 
- Khách hàng mục tiêu là cá nhân tại Việt Nam, sử dụng CCCD gắn chip hoặc CMND/CCCD hợp lệ.
- "Zero Manual Operation" nghĩa là quy trình Straight-Through Processing (STP) đạt 100% đối với các hồ sơ hợp lệ. Đối với hồ sơ bị AI đánh giá rủi ro hoặc không hợp lệ, hệ thống sẽ tự động từ chối (Auto-Reject) thay vì chuyển cho nhân sự xử lý (Maker/Checker) để giữ đúng mục tiêu "Zero Manual".

Dưới đây là bảng phân tích chi tiết:

| Tiêu chí | Phân tích chi tiết |
| :--- | :--- |
| **1. Business Objectives**<br>*(Mục tiêu kinh doanh)* | - **Tự động hóa 100% (STP - Straight Through Processing):** Đạt mức "Zero Manual Operation" cho quy trình Onboarding.<br>- **Tối ưu chi phí & nguồn lực:** Giảm thiểu hoàn toàn chi phí nhân sự vận hành (Back-office) cho việc xác thực hồ sơ.<br>- **Nâng cao trải nghiệm khách hàng (CX):** Rút ngắn thời gian Onboarding, cho phép khách hàng sử dụng dịch vụ ngay lập tức.<br>- **Quản trị rủi ro & Tuân thủ:** Đảm bảo hệ thống AI/OCR đáp ứng chuẩn eKYC theo quy định của NHNN, nhận diện và ngăn chặn gian lận (Anti-fraud, Deepfake). |
| **2. Stakeholders**<br>*(Bên liên quan)* | - **Khối Khách hàng cá nhân / Bán lẻ:** Sponsor dự án, chịu trách nhiệm KPI tăng trưởng khách hàng.<br>- **Khối Vận hành (Operations):** Hưởng lợi trực tiếp từ việc tự động hóa hoàn toàn quy trình duyệt hồ sơ.<br>- **Khối Quản trị rủi ro & Tuân thủ (Risk & Compliance):** Đảm bảo hệ thống tuân thủ pháp lý (AML/KYC), đánh giá và quản trị rủi ro mô hình AI.<br>- **Khối CNTT (IT Department):** Triển khai, vận hành và duy trì hệ thống an toàn, ổn định.<br>- **Đối tác công nghệ eKYC (Third-party Vendor - nếu có):** Cung cấp engine OCR, Liveness, Face Matching. |
| **3. Actors**<br>*(Tác nhân)* | - **Khách hàng (Customer):** Người dùng cuối, tương tác trực tiếp với ứng dụng để mở tài khoản.<br>- **Ứng dụng Mobile Banking (Front-end):** Giao diện tương tác, thu thập thông tin và hình ảnh sinh trắc học.<br>- **Hệ thống AI / eKYC Engine:** Tác nhân hệ thống tự động thực hiện trích xuất dữ liệu, kiểm tra thực thể sống và đối chiếu.<br>- **Hệ thống Core Banking (Back-end):** Tác nhân hệ thống thực hiện tạo CIF và cấp Số tài khoản tự động. |
| **4. System Scope**<br>*(Phạm vi hệ thống)* | **In-Scope (Trong phạm vi):**<br>- Mobile App (Luồng UI/UX Onboarding cho người dùng mới).<br>- Tích hợp dịch vụ eKYC (OCR trích xuất dữ liệu, Liveness check thực thể sống, Face matching).<br>- API kết nối giữa Mobile App, eKYC Engine và Core Banking để tự động cấp tài khoản.<br><br>**Out-of-Scope (Ngoài phạm vi):**<br>- Luồng phát hành thẻ vật lý (Giao thẻ...).<br>- Luồng phê duyệt hồ sơ thủ công (Manual review / Maker-Checker - do áp dụng Zero Manual). |
| **5. Business Flow**<br>*(Luồng nghiệp vụ)* | **Luồng thành công (Happy Path):**<br>1. **Đăng ký:** KH tải App, nhập thông tin đăng ký cơ bản.<br>2. **Thu thập dữ liệu:** KH chụp ảnh 2 mặt CCCD và quét khuôn mặt theo hướng dẫn.<br>3. **Xử lý AI:** eKYC Engine thực hiện OCR lấy dữ liệu, Liveness check, và Face Matching.<br>4. **Quyết định (STP):** Tất cả hợp lệ -> Hệ thống tự động gọi API tới Core Banking -> Tạo CIF -> Cấp Số tài khoản -> Thông báo thành công cho KH.<br><br>**Luồng ngoại lệ (Alternate/Exception Flow):**<br>- Tại bước xử lý AI, nếu ảnh mờ, có dấu hiệu giả mạo, hoặc khuôn mặt không khớp -> Hệ thống hiển thị lỗi trên App, yêu cầu KH thực hiện lại.<br>- Vượt quá số lần thử lại tối đa -> Hệ thống tự động từ chối (Auto-Reject) và kết thúc quy trình Onboarding. |

---

## Phân Tích Yêu Cầu Chức Năng (Functional Requirements - FRs)

| ID | Tên chức năng | Mô tả | Actor | Input | Output | Business Value |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Registration** | | | | | | |
| FR-001 | Nhập thông tin đăng ký cơ bản | Cho phép khách hàng nhập số điện thoại hoặc email để bắt đầu đăng ký. | Khách hàng | Số điện thoại / Email | Màn hình xác thực OTP | Định danh người dùng ở bước đầu, chống tài khoản rác (spam). |
| FR-002 | Xác thực OTP | Hệ thống gửi OTP, KH nhập mã để xác minh quyền sở hữu thiết bị/SĐT. | Khách hàng, Mobile App | Mã OTP | Trạng thái xác minh thành công | Đảm bảo tính bảo mật và tính chính chủ của thông tin liên lạc. |
| **2. Identity Verification** | | | | | | |
| FR-003 | Chụp ảnh CCCD 2 mặt | Hệ thống mở camera có khung căn chỉnh tự động bắt nét (Auto-capture) cho phép KH chụp ảnh giấy tờ. | Khách hàng, Mobile App | Hình ảnh thực tế từ camera | File ảnh mặt trước & mặt sau đạt chuẩn (sáng, rõ) | Đảm bảo dữ liệu đầu vào tốt nhất cho AI trích xuất (OCR). |
| FR-004 | Trích xuất thông tin (OCR) | AI Engine quét ảnh CCCD để đọc và trích xuất thành dữ liệu Text (Họ tên, Số CCCD, Ngày sinh, Địa chỉ...). | eKYC Engine | Ảnh mặt trước & mặt sau CCCD | Thông tin dạng văn bản (Text data) | Giảm thiểu việc khách hàng phải nhập liệu bằng tay (Zero manual input). |
| FR-005 | Kiểm tra tính hợp lệ giấy tờ | Phân tích hình ảnh để phát hiện dấu hiệu giả mạo, chỉnh sửa (Photoshop), cắt góc, hoặc giấy tờ hết hạn. | eKYC Engine | Ảnh 2 mặt CCCD | Trạng thái (Pass/Fail) kèm theo mã lỗi | Ngăn ngừa rủi ro gian lận chứng từ, tuân thủ pháp lý (Compliance). |
| **3. Face Verification** | | | | | | |
| FR-006 | Quét khuôn mặt (Liveness Check) | Yêu cầu KH thực hiện một số cử chỉ (quay đầu, chớp mắt...) hoặc dùng 3D Liveness để đảm bảo là người thực. | Khách hàng, Mobile App, eKYC Engine | Video/Chuỗi ảnh selfie từ camera | Kết quả thực thể sống (Pass/Fail) | Chống giả mạo thực thể (Anti-Spoofing, Deepfake). |
| FR-007 | Đối chiếu khuôn mặt (Face Matching) | So sánh khuôn mặt quét được (Liveness) với hình chân dung in trên CCCD. | eKYC Engine | Ảnh selfie & Ảnh chân dung CCCD | Tỷ lệ trùng khớp (%) và Trạng thái (Pass/Fail) | Đảm bảo "Chính chủ" đang thực hiện việc mở tài khoản. |
| **4. Account Creation** | | | | | | |
| FR-008 | Xác nhận thông tin | Hiển thị lại toàn bộ thông tin từ OCR để khách hàng xác nhận hoặc bổ sung thông tin thiếu (như Email, Nghề nghiệp). | Khách hàng, Mobile App | Thông tin KH, Nút "Xác nhận" | Gói dữ liệu (Payload) hoàn chỉnh | Đảm bảo tính chính xác và cam kết của KH về dữ liệu đã cung cấp. |
| FR-009 | Tự động tạo CIF & Tài khoản | Khi toàn bộ quá trình eKYC hợp lệ, hệ thống tự động gọi API đẩy hồ sơ xuống Core để sinh mã CIF và Số tài khoản. | Mobile App, Core Banking | Gói dữ liệu eKYC hợp lệ | Mã CIF, Số tài khoản thanh toán | Hoàn tất mục tiêu STP (Zero Manual Operation). |
| **5. Notification** | | | | | | |
| FR-010 | Hiển thị thông báo trên App | Sau khi Core trả kết quả, hiển thị màn hình chúc mừng kèm Số tài khoản vừa được cấp. | Mobile App | Thông tin Số tài khoản mới | Màn hình "Mở tài khoản thành công" | Mang lại trải nghiệm người dùng liền mạch, trực quan (CX). |
| FR-011 | Gửi SMS/Email chào mừng | Hệ thống tự động gửi SMS hoặc Email thông báo kết quả mở tài khoản, kèm hướng dẫn sử dụng. | Core Banking, SMS/Email Gateway | Mã CIF, Số tài khoản, Số điện thoại | SMS/Email được gửi tới thiết bị KH | Giúp KH lưu trữ thông tin, có thể sử dụng dịch vụ được ngay lập tức. |
| **6. Error Handling** | | | | | | |
| FR-012 | Cảnh báo hình ảnh kém chất lượng | Nếu ảnh chụp mờ, lóa sáng, thiếu góc... hệ thống phải thông báo ngay nguyên nhân cụ thể để KH chụp lại. | Mobile App, eKYC Engine | Mã cảnh báo từ OCR (VD: Glare, Blur) | Thông báo lỗi cụ thể (VD: "Ảnh bị lóa, vui lòng chụp lại") | Giúp KH tự khắc phục lỗi ngay tại chỗ, tăng tỷ lệ hoàn thành luồng (Conversion rate). |
| FR-013 | Từ chối hồ sơ tự động (Auto-Reject) | Nếu phát hiện gian lận rõ ràng (Fake ID) hoặc KH thử lại quá số lần quy định (VD: 3 lần Face mismatch). | Mobile App, eKYC Engine | Lỗi mức độ cao hoặc Vượt quá số lần retry | Thông báo "Hồ sơ không được phê duyệt", khóa phiên | Ngăn chặn hành vi cố tình gian lận/tấn công hệ thống, tuân thủ "Zero Manual". |

---

## Phân Tích Yêu Cầu Phi Chức Năng (Non-Functional Requirements - NFRs)

| ID | Nhóm (Category) | Yêu cầu (Requirement) | Mô tả (Description) | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-001** | **Security** | Mã hóa dữ liệu (Data Encryption) | Dữ liệu sinh trắc học và thông tin cá nhân (PII) phải được mã hóa khi truyền tải và lưu trữ. | - Dữ liệu truyền tải qua TLS 1.2+.<br>- Dữ liệu lưu trữ dùng mã hóa AES-256.<br>- Cấm log/lưu trữ plain-text dữ liệu nhạy cảm. |
| **NFR-002** | **Security** | Chống giả mạo (Anti-Spoofing) | AI Engine phải có khả năng chống tấn công dùng ảnh 2D, video phát lại hoặc mặt nạ (Presentation Attack). | - Tỷ lệ nhận diện sai (FAR) ≤ 0.01%.<br>- Hệ thống vượt qua bài kiểm định iBeta Level 1/2. |
| **NFR-003** | **Performance** | Thời gian phản hồi (Response Time) | Các giao dịch OCR và sinh trắc học phải được phản hồi cực nhanh để đảm bảo trải nghiệm khách hàng. | - Thời gian xử lý OCR ≤ 2s/ảnh.<br>- Thời gian xử lý Face Matching ≤ 3s.<br>- Thời gian End-to-End STP (từ scan xong tới khi cấp số TK) ≤ 15s. |
| **NFR-004** | **Availability** | Tính sẵn sàng (System Uptime) | Hệ thống eKYC và các API liên kết phải luôn sẵn sàng phục vụ 24/7/365. | - Đảm bảo Uptime hệ thống đạt 99.9% / tháng.<br>- Hệ thống có cơ chế Auto-failover khi node chính lỗi. |
| **NFR-005** | **Reliability** | Tính toàn vẹn giao dịch (Integrity) | Đảm bảo hệ thống không tạo ra dữ liệu "côi cút" (orphan data) nếu giao dịch bị gián đoạn giữa chừng. | - Nếu gọi API Core tạo CIF bị Timeout, hệ thống phải tự động Roll-back hoặc có Batch job đối soát (Reconciliation) hàng ngày. |
| **NFR-006** | **Scalability** | Khả năng mở rộng (Auto-Scale) | Hệ thống phải xử lý được gia tăng đột biến lưu lượng (khi có chiến dịch Marketing). | - Hỗ trợ xử lý mượt mà tối thiểu 1,000 Concurrent Users (CCU).<br>- Tự động Scale-out instance khi CPU eKYC Engine vượt 75%. |
| **NFR-007** | **Audit Logging** | Nhật ký kiểm toán (Audit Trail) | Hệ thống phải ghi nhận chi tiết (log) toàn bộ quá trình, thao tác và quyết định AI cho từng phiên giao dịch eKYC. | - Logs chứa đầy đủ: Session ID, Timestamp, Action, Input Data (Masked), AI Decision (Score).<br>- Dữ liệu logs được đẩy về SIEM tập trung. |
| **NFR-008** | **Privacy** | Quyền riêng tư (Data Privacy) | Tuân thủ quyền bảo vệ dữ liệu cá nhân (PDPA/Nghị định 13); khách hàng phải đồng ý trước khi hệ thống quét khuôn mặt. | - Có checkbox/màn hình "Đồng ý thu thập sinh trắc học" trước khi vào luồng Liveness.<br>- Hỗ trợ Xóa dữ liệu sinh trắc (Purging) khi khách hàng yêu cầu. |
| **NFR-009** | **Compliance** | Tuân thủ quy định (Compliance) | Hệ thống eKYC tuân thủ các quy định của Ngân hàng Nhà nước (NHNN) về định danh khách hàng điện tử & chống rửa tiền (AML). | - Tích hợp hệ thống kiểm tra danh sách đen (Watchlist/AML Check).<br>- Lưu trữ lịch sử video Liveness tối thiểu 5 năm. |
| **NFR-010** | **Maintainability** | Khả năng bảo trì (Maintainability) | Cho phép quản trị viên cấu hình thay đổi các ngưỡng tin cậy (Threshold) của AI Model mà không cần Code Deployment. | - Có Admin Dashboard/Portal để tùy chỉnh % Face Matching threshold linh hoạt.<br>- Bảo trì định kỳ (Planned Downtime) có thể thực hiện Zero-downtime. |
| **NFR-011** | **Usability** | Trải nghiệm người dùng (UX) | Giao diện chụp CCCD và quét mặt phải hướng dẫn rõ ràng, trực quan, dễ thao tác cho mọi lứa tuổi. | - Tỷ lệ Drop-off (bỏ cuộc) ở màn hình eKYC ≤ 15%.<br>- App có Feedback trực quan, ví dụ: Viền chuyển xanh khi chụp ảnh đủ sáng. |

---

## Giả định (Assumptions) & Quy tắc nghiệp vụ (Business Rules)

### 1. Giả định (Assumptions)

Các giả định dưới đây được sử dụng làm cơ sở để phân tích và thiết kế hệ thống. Nếu các giả định này thay đổi, yêu cầu nghiệp vụ hoặc thiết kế hệ thống có thể phải thay đổi theo:

- Ứng dụng Mobile Banking của ngân hàng ABC Bank đã hỗ trợ phiên bản Android và iOS đáp ứng cấu hình tối thiểu để truy cập Camera chất lượng cao.
- Khách hàng có kết nối mạng Internet (Wifi/4G) ổn định trong suốt quá trình đăng ký.
- Ngân hàng sử dụng giải pháp eKYC tích hợp (in-house hoặc của đối tác thứ ba) có khả năng nhận diện chính xác font chữ tiếng Việt có dấu.
- Dịch vụ Core Banking hoạt động ổn định và sẵn sàng tiếp nhận yêu cầu sinh tài khoản (CIF/Account) 24/7.
- Quy trình eKYC này chỉ áp dụng cho Khách hàng cá nhân, không áp dụng cho Khách hàng doanh nghiệp hoặc người đại diện pháp luật.

### 2. Quy tắc nghiệp vụ (Business Rules - BR)

Các quy tắc kinh doanh (Business Rules) là các chính sách bắt buộc mà hệ thống phải tuân thủ nghiêm ngặt trong quá trình xử lý luồng (đặc biệt quan trọng đối với luồng STP - Zero Manual).

| ID | Quy tắc nghiệp vụ (Business Rule) | Mô tả chi tiết & Xử lý ngoại lệ |
| :--- | :--- | :--- |
| **BR-001** | **Giới hạn số lượng tài khoản (1 CIF - 1 ID)** | Mỗi khách hàng chỉ được mở duy nhất một (01) tài khoản thanh toán định danh theo một số CCCD (hoặc CMND). Nếu CCCD đã tồn tại trong Core Banking, hệ thống từ chối đăng ký mới và yêu cầu KH đăng nhập. |
| **BR-002** | **Độ tuổi tối thiểu** | Khách hàng phải đủ 18 tuổi trở lên (tính đến ngày/tháng/năm hiện tại so với ngày sinh trên CCCD) mới được phép mở tài khoản trực tuyến qua eKYC. |
| **BR-003** | **Hiệu lực của giấy tờ** | Thẻ CCCD phải còn hiệu lực sử dụng tại thời điểm thực hiện eKYC (kiểm tra trường "Giá trị đến" trên thẻ). Nếu hết hạn, hệ thống hiển thị thông báo lỗi và từ chối xử lý. |
| **BR-004** | **Ngưỡng điểm Face Matching** | Điểm số đối chiếu khuôn mặt (Face Matching Score) giữa ảnh thực tế (Liveness) và ảnh chụp trên CCCD bắt buộc phải **>= 95%**. Dưới mức này sẽ bị coi là không khớp (Fail). |
| **BR-005** | **Ngưỡng điểm OCR** | Độ tin cậy trích xuất dữ liệu (OCR Confidence Score) đối với các trường thông tin trọng yếu (Số CCCD, Họ tên, Ngày sinh) phải **>= 90%**. Nếu thấp hơn, hệ thống yêu cầu chụp lại ảnh. |
| **BR-006** | **Tiêu chuẩn Liveness Check** | Kết quả bài kiểm tra thực thể sống (Liveness Check) bắt buộc phải đạt mức **Pass (Thành công)**. Hệ thống không chấp nhận bỏ qua bước này hoặc kết quả Suspected (nghi ngờ giả mạo). |
| **BR-007** | **Giới hạn số lần thử lại (Retry limits)** | Khách hàng chỉ được chụp lại giấy tờ hoặc quét mặt tối đa 3 lần trong một phiên (session). Vượt quá 3 lần, hệ thống sẽ tự động khóa phiên eKYC trong 24 giờ. |
| **BR-008** | **Nguyên tắc đối chiếu danh sách đen (Blacklist)** | Họ tên, Ngày sinh hoặc Số CCCD trích xuất được phải không nằm trong Blacklist, Watchlist hoặc danh sách rửa tiền (AML) của ngân hàng. Nếu trùng khớp Blacklist, lập tức Auto-Reject hồ sơ. |

--- 

## Danh sách User Story (Agile Format)

Dưới đây là tập hợp các User Stories (US) cốt lõi được thiết kế theo chuẩn Agile, bao phủ các nhóm nghiệp vụ chính của hệ thống eKYC.

### 1. Nhóm: Đăng ký (Registration)
| ID | User Story | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **US-001** | **As a** Khách hàng mới<br>**I want** nhập số điện thoại và xác thực OTP<br>**So that** tôi có thể bắt đầu phiên đăng ký mở tài khoản một cách an toàn. | High | - KH nhập SĐT định dạng hợp lệ.<br>- Hệ thống kiểm tra SĐT chưa từng được đăng ký.<br>- Hệ thống gửi SMS OTP trong vòng 5 giây.<br>- KH nhập đúng OTP sẽ chuyển sang màn hình eKYC.<br>- Nhập sai OTP quá 3 lần sẽ khóa tính năng gửi OTP trong 5 phút. |

### 2. Nhóm: Xác thực CCCD (ID Capture)
| ID | User Story | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **US-002** | **As a** Khách hàng mới<br>**I want** sử dụng camera để chụp mặt trước và mặt sau CCCD<br>**So that** hệ thống có thể thu thập hình ảnh giấy tờ tùy thân của tôi. | High | - Ứng dụng yêu cầu quyền truy cập Camera.<br>- Hiển thị khung (overlay) hướng dẫn đặt CCCD khớp với màn hình.<br>- Hệ thống tự động bắt nét và chụp (Auto-capture) khi phát hiện khung hình ổn định, đủ sáng.<br>- KH có thể xem trước (preview) ảnh và chọn chụp lại nếu bị mờ/lóa. |

### 3. Nhóm: Nhận diện chữ viết (OCR)
| ID | User Story | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **US-003** | **As an** Hệ thống eKYC Engine<br>**I want** đọc và trích xuất dữ liệu Text từ ảnh CCCD<br>**So that** tự động điền thông tin vào form đăng ký cho khách hàng (Zero manual input). | High | - OCR trích xuất thành công: Số CCCD, Họ tên, Ngày sinh, Giới tính, Quê quán, Nơi thường trú.<br>- Độ tin cậy (Confidence Score) cho các trường trọng yếu (Số CCCD, Họ tên) phải >= 90%.<br>- Hệ thống kiểm tra hạn sử dụng của thẻ, nếu hết hạn -> Báo lỗi. |

### 4. Nhóm: Liveness (Thực thể sống)
| ID | User Story | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **US-004** | **As a** Khách hàng mới<br>**I want** quay video/quét khuôn mặt theo hướng dẫn của App<br>**So that** hệ thống xác nhận tôi là người thật đang thực hiện thao tác. | High | - Ứng dụng hiển thị khung hình oval cho khuôn mặt.<br>- Yêu cầu KH thực hiện một số cử chỉ ngẫu nhiên (chớp mắt, quay trái/phải).<br>- Video stream được gửi về Server dưới dạng mã hóa.<br>- Kết quả Liveness phải trả về Pass. Nếu Fail/Suspected, yêu cầu KH làm lại. |

### 5. Nhóm: Face Matching (Đối chiếu sinh trắc)
| ID | User Story | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **US-005** | **As an** Hệ thống eKYC Engine<br>**I want** so sánh khuôn mặt từ ảnh quét Liveness với khuôn mặt trên CCCD<br>**So that** đảm bảo người đang mở tài khoản chính là chủ nhân của giấy tờ. | High | - AI crop ảnh chân dung từ mặt trước CCCD.<br>- So sánh đặc điểm sinh trắc học với ảnh khuôn mặt thực tế tốt nhất từ Liveness.<br>- Matching score phải đạt mức >= 95%.<br>- Trả kết quả Pass/Fail cho Mobile App trong dưới 3 giây. |

### 6. Nhóm: Mở tài khoản (Account Creation - STP)
| ID | User Story | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **US-006** | **As an** Hệ thống Core Banking<br>**I want** tiếp nhận gói dữ liệu eKYC hợp lệ và tự động sinh mã CIF cùng Số TK<br>**So that** hoàn tất quá trình Onboarding mà không cần nhân sự phê duyệt thủ công. | High | - Nhận đủ gói dữ liệu (Payload) có cờ eKYC = Pass.<br>- Pass qua vòng kiểm tra Blacklist/AML tự động.<br>- Tuổi khách hàng >= 18.<br>- Tự động tạo CIF và Số tài khoản thanh toán.<br>- Không sinh ra hồ sơ ở trạng thái Pending (Chờ duyệt). |

### 7. Nhóm: Thông báo lỗi (Error Handling)
| ID | User Story | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **US-007** | **As a** Khách hàng mới<br>**I want** nhìn thấy thông báo lỗi rõ ràng nếu ảnh không đạt yêu cầu<br>**So that** tôi biết nguyên nhân và cách khắc phục để tiếp tục. | Medium | - Nếu ảnh chói sáng/mờ, hiển thị toast/popup: "Ảnh CCCD bị lóa hoặc mờ. Vui lòng chụp lại tại nơi đủ sáng."<br>- KH được phép thử chụp lại tối đa 3 lần.<br>- Quá 3 lần thử lại thất bại, hiển thị: "Phiên đăng ký đã bị khóa do thử lại quá số lần quy định. Vui lòng thử lại sau 24h." |

### 8. Nhóm: Quản trị hệ thống (System Admin)
| ID | User Story | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **US-008** | **As a** Quản trị viên hệ thống (Admin)<br>**I want** xem thống kê số lượng mở tài khoản và điều chỉnh ngưỡng (threshold) của eKYC Engine<br>**So that** tôi có thể giám sát hiệu quả và tối ưu hóa tỷ lệ chuyển đổi. | Medium | - Admin đăng nhập vào Portal thành công.<br>- Dashboard hiển thị: Tổng lượt tải app, số ca Pass/Fail, tỷ lệ Drop-off ở màn hình chụp ảnh.<br>- Có màn hình System Settings cho phép thay đổi tham số Face Matching threshold (VD: từ 95% xuống 92%) và áp dụng ngay không cần deploy. |

---

## Danh Sách Chi Tiết Use Case (UC)

Dưới đây là đặc tả các Use Case cho hệ thống theo mô hình hoạt động STP (Zero Manual).

### UC-001: Đăng ký người dùng
- **Use Case ID:** UC-001
- **Tên Use Case:** Đăng ký người dùng qua số điện thoại
- **Primary Actor:** Khách hàng mới
- **Pre-condition:** Khách hàng đã cài đặt và mở ứng dụng Mobile Banking.
- **Main Flow:**
  1. KH nhập số điện thoại (SĐT) vào form đăng ký.
  2. Hệ thống kiểm tra SĐT chưa tồn tại.
  3. Hệ thống gửi mã OTP qua SMS.
  4. KH nhập OTP chính xác.
  5. Hệ thống xác nhận và chuyển sang luồng eKYC.
- **Alternative Flow:**
  - SĐT đã tồn tại -> Chuyển sang luồng Đăng nhập.
  - Nhập sai OTP -> Báo lỗi, yêu cầu nhập lại. Quá 3 lần -> Khóa chức năng nhận OTP 5 phút.
- **Post-condition:** SĐT được xác minh, phiên đăng ký được khởi tạo.
- **Priority:** High

### UC-002: Chụp CCCD
- **Use Case ID:** UC-002
- **Tên Use Case:** Thu thập ảnh chụp 2 mặt CCCD
- **Primary Actor:** Khách hàng mới
- **Pre-condition:** Hoàn thành UC-001. App được cấp quyền truy cập Camera.
- **Main Flow:**
  1. App hiển thị màn hình hướng dẫn chụp CCCD.
  2. KH đưa mặt trước CCCD vào khung hình.
  3. App tự động bắt nét và chụp ảnh (Auto-capture).
  4. KH lặp lại thao tác với mặt sau CCCD.
  5. App mã hóa, lưu tạm và gửi ảnh lên eKYC Engine.
- **Alternative Flow:**
  - Ảnh mờ/thiếu sáng -> App không tự chụp, nhắc KH điều chỉnh góc chụp.
- **Post-condition:** 2 file ảnh CCCD (trước/sau) được gửi thành công.
- **Priority:** High

### UC-003: OCR CCCD
- **Use Case ID:** UC-003
- **Tên Use Case:** Trích xuất thông tin chữ viết (OCR)
- **Primary Actor:** Hệ thống eKYC Engine
- **Pre-condition:** Đã nhận được ảnh chụp CCCD từ UC-002.
- **Main Flow:**
  1. AI phân tích, trích xuất dữ liệu Text (Họ tên, Ngày sinh, Số CCCD...).
  2. AI kiểm tra tính hợp lệ của thẻ (không cắt ghép, còn hạn sử dụng).
  3. Trả kết quả (Text data + Confidence Score) về cho App.
- **Alternative Flow:**
  - Confidence Score < 90% -> Yêu cầu App nhắc KH chụp lại.
- **Post-condition:** Dữ liệu cá nhân được số hóa thành công.
- **Priority:** High

### UC-004: Liveness Check
- **Use Case ID:** UC-004
- **Tên Use Case:** Kiểm tra thực thể sống
- **Primary Actor:** Khách hàng mới, eKYC Engine
- **Pre-condition:** Hoàn thành UC-003.
- **Main Flow:**
  1. App yêu cầu KH đưa khuôn mặt vào khung oval.
  2. KH thực hiện các cử chỉ theo yêu cầu ngẫu nhiên (chớp mắt, quay đầu).
  3. Video/chuỗi ảnh được gửi về eKYC Engine.
  4. eKYC Engine xác nhận là người thật (Pass Liveness).
- **Alternative Flow:**
  - Phát hiện ảnh in/Deepfake -> Đánh dấu Suspected/Fail, yêu cầu làm lại.
- **Post-condition:** Xác nhận người thao tác là người thật.
- **Priority:** High

### UC-005: Face Matching
- **Use Case ID:** UC-005
- **Tên Use Case:** Đối chiếu khuôn mặt sinh trắc
- **Primary Actor:** Hệ thống eKYC Engine
- **Pre-condition:** Hoàn thành UC-004.
- **Main Flow:**
  1. Nhận ảnh chân dung (từ CCCD ở UC-003) và ảnh khuôn mặt thực (từ Liveness UC-004).
  2. Chạy thuật toán so sánh đặc điểm sinh trắc học.
  3. Tính toán Matching Score.
  4. Nếu Score >= 95% -> Kết quả Pass.
- **Alternative Flow:**
  - Score < 95% -> Fail, gửi cảnh báo "Khuôn mặt không khớp".
- **Post-condition:** Khẳng định chính chủ đang mở tài khoản.
- **Priority:** High

### UC-006: Kiểm tra điều kiện mở tài khoản
- **Use Case ID:** UC-006
- **Tên Use Case:** Kiểm tra chéo điều kiện định danh
- **Primary Actor:** Hệ thống Core Banking / Middleware
- **Pre-condition:** Gói dữ liệu eKYC hợp lệ và được KH xác nhận.
- **Main Flow:**
  1. Tiếp nhận gói Payload từ Mobile App.
  2. Kiểm tra độ tuổi (>= 18 tuổi).
  3. Kiểm tra CCCD có bị trùng trong DB hay không (Chỉ 1 CIF/CCCD).
  4. Gửi thông tin (Họ tên, CCCD, Ngày sinh) quét qua hệ thống AML/Watchlist.
  5. Cho phép chuyển sang bước sinh tài khoản (Pass toàn bộ).
- **Alternative Flow:**
  - KH < 18 tuổi hoặc dính AML -> Kích hoạt UC-009 (Từ chối).
- **Post-condition:** Hồ sơ được xác minh 100% tự động để sẵn sàng cấp số.
- **Priority:** High

### UC-007: Cấp số tài khoản
- **Use Case ID:** UC-007
- **Tên Use Case:** Tự động tạo CIF và Số tài khoản (STP)
- **Primary Actor:** Hệ thống Core Banking
- **Pre-condition:** Hồ sơ đạt đủ điều kiện từ UC-006.
- **Main Flow:**
  1. Tự động sinh một mã Khách hàng (CIF) mới.
  2. Tạo một Số tài khoản thanh toán VND, liên kết với CIF.
  3. Kích hoạt tài khoản (Active).
  4. Trả thông tin (Số TK, CIF) về Front-end.
- **Alternative Flow:**
  - Lỗi Timeout Core -> Retry ngầm. Nếu lỗi kéo dài, hiển thị "Hệ thống đang xử lý, sẽ thông báo sau".
- **Post-condition:** Khách hàng chính thức có tài khoản ngân hàng.
- **Priority:** High

### UC-008: Gửi thông báo
- **Use Case ID:** UC-008
- **Tên Use Case:** Gửi thông báo chào mừng
- **Primary Actor:** Hệ thống SMS/Email Gateway
- **Pre-condition:** Tài khoản kích hoạt thành công (UC-007).
- **Main Flow:**
  1. Kích hoạt mẫu tin nhắn/Email "Chào mừng".
  2. Gửi SMS/Email chứa Số tài khoản và hướng dẫn sử dụng cho KH.
- **Alternative Flow:**
  - SMS lỗi -> Gửi In-app notification / Email thay thế.
- **Post-condition:** Khách hàng nhận được thông báo cấp tài khoản thành công.
- **Priority:** Medium

### UC-009: Xử lý thất bại
- **Use Case ID:** UC-009
- **Tên Use Case:** Xử lý hồ sơ bị từ chối (Auto-Reject)
- **Primary Actor:** Hệ thống Mobile App, eKYC Engine
- **Pre-condition:** Có lỗi nghiêm trọng từ luồng eKYC hoặc vi phạm Policy từ Core (UC-006).
- **Main Flow:**
  1. Hệ thống ghi nhận lỗi (Gian lận, Trùng lặp tài khoản, Blacklist, Fail eKYC 3 lần).
  2. Chấm dứt ngay phiên đăng ký hiện tại.
  3. Hiển thị thông báo: "Rất tiếc, hồ sơ của bạn không đủ điều kiện phê duyệt".
  4. Lưu toàn bộ log vi phạm phục vụ Audit.
- **Alternative Flow:** Không có.
- **Post-condition:** Hồ sơ bị hủy tự động, kết thúc quy trình an toàn, không đẩy về Manual Queue.
- **Priority:** High

---

## Phân Tích Ràng Buộc, Rủi Ro, Phụ Thuộc & Hệ Thống Ngoài

### 1. Business Constraints (Ràng buộc nghiệp vụ)

Các ràng buộc dưới đây là các giới hạn cố định từ phía pháp lý, tổ chức hoặc kỹ thuật mà dự án **không thể thay đổi**, nhưng phải thiết kế hệ thống xoay quanh chúng.

| ID | Constraint | Description | Impact |
| :--- | :--- | :--- | :--- |
| **BC-001** | Quy định eKYC của NHNN | Toàn bộ quy trình eKYC phải tuân thủ Thông tư 16/2020/TT-NHNN và các văn bản sửa đổi bổ sung về mở tài khoản trực tuyến. | Phạm vi chức năng và dữ liệu thu thập phải được NHNN phê duyệt; không thể tuỳ ý thay đổi cấu trúc luồng. |
| **BC-002** | Giới hạn giấy tờ định danh | Hiện tại hệ thống chỉ chấp nhận CCCD 12 số (gắn chip) theo quy định của Bộ Công an. CMND 9 số cũ không được hỗ trợ trong phiên bản đầu. | Một bộ phận khách hàng chưa đổi sang CCCD mới sẽ chưa thể sử dụng dịch vụ. |
| **BC-003** | Giới hạn độ tuổi theo pháp lý | Chỉ công dân từ đủ 18 tuổi mới được mở tài khoản theo Luật Các Tổ chức Tín dụng. | Hệ thống phải tự động check và từ chối hồ sơ KH dưới 18 tuổi, không có ngoại lệ. |
| **BC-004** | Bảo mật dữ liệu sinh trắc | Dữ liệu khuôn mặt và ảnh CCCD phải được lưu trữ và xử lý theo đúng quy định Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân. | Ràng buộc về kiến trúc lưu trữ, mã hóa và quy trình xóa dữ liệu; tăng chi phí infrastructure. |
| **BC-005** | Ngân sách & Timeline dự án | Phiên bản MVP phải ra mắt trong vòng 6 tháng với ngân sách CNTT đã được phê duyệt từ Hội đồng quản trị. | Một số tính năng nâng cao (VD: tích hợp CSDL Dân cư thời gian thực) có thể phải đưa vào Phase 2. |
| **BC-006** | Hạ tầng Core Banking | Ngân hàng đang sử dụng Core Banking thế hệ cũ, chỉ cung cấp API theo lô (Batch) hoặc API đồng bộ tốc độ thấp. | Ảnh hưởng trực tiếp đến mục tiêu thời gian tạo tài khoản STP ≤ 15 giây; cần thiết kế API Gateway Buffer. |

---

### 2. Business Risks (Rủi ro nghiệp vụ)

| ID | Risk | Probability | Impact | Mitigation (Giải pháp giảm thiểu) |
| :--- | :--- | :--- | :--- | :--- |
| **BR-R001** | AI Engine có tỷ lệ từ chối nhầm (False Negative) cao | **Medium** | **High** | - Chạy thử nghiệm A/B trước khi Go-live trên nhóm KH thử nghiệm.<br>- Cấu hình Threshold linh hoạt qua Admin Portal (NFR-010).<br>- Theo dõi Dashboard tỷ lệ Reject hàng ngày. |
| **BR-R002** | Gian lận, giả mạo Deepfake vượt qua AI | **Low** | **Critical** | - Nâng cấp lên Liveness 3D / Passive Liveness.<br>- Kết hợp kiểm tra đa chiều (Multi-factor fraud score).<br>- Cập nhật AI Model theo định kỳ (Model retraining). |
| **BR-R003** | Rò rỉ dữ liệu sinh trắc học KH | **Low** | **Critical** | - Mã hóa End-to-End AES-256 + TLS 1.3.<br>- Không lưu raw biometric lâu dài; xóa sau khi xử lý xong.<br>- Kiểm thử bảo mật (Penetration Test) hàng quý. |
| **BR-R004** | Đối tác eKYC Vendor bị downtime | **Medium** | **High** | - Ký SLA tối thiểu 99.9% uptime với Vendor.<br>- Có phương án Fallback: chuyển sang Vendor backup nếu Vendor chính lỗi.<br>- Xây dựng bộ cache xử lý offline cho OCR đơn giản. |
| **BR-R005** | KH bỏ giữa chừng (High Drop-off rate) | **High** | **Medium** | - Thiết kế UX tinh tế, rõ ràng (FR-003, NFR-011).<br>- A/B test các màn hình hướng dẫn chụp ảnh.<br>- Lưu trạng thái phiên, cho phép KH tiếp tục sau khi thoát app. |
| **BR-R006** | Thay đổi quy định từ NHNN trong quá trình triển khai | **Medium** | **High** | - Theo dõi văn bản pháp quy định kỳ.<br>- Thiết kế hệ thống theo hướng Config-driven (thay vì Hard-code).<br>- Dành Buffer time 2 tuần trong kế hoạch dự án cho việc thay đổi pháp lý. |

---

### 3. Dependencies (Phụ thuộc)

| ID | Dependency | Description |
| :--- | :--- | :--- |
| **DEP-001** | Dịch vụ SMS Gateway | Phụ thuộc nhà cung cấp SMS để gửi OTP (UC-001) và thông báo kết quả (UC-008). Nếu SMS Gateway downtime, luồng OTP bị gián đoạn. |
| **DEP-002** | eKYC Engine / Vendor | Phụ thuộc hoàn toàn vào độ chính xác và tính sẵn sàng của eKYC Engine (OCR, Liveness, Face Matching). Đây là dependency quan trọng nhất ảnh hưởng toàn bộ luồng. |
| **DEP-003** | Core Banking API | Phụ thuộc API của hệ thống Core Banking để tạo CIF và cấp Số tài khoản (UC-007). Nếu Core chậm hoặc lỗi, luồng STP không hoàn tất. |
| **DEP-004** | Hệ thống AML / Watchlist | Phụ thuộc cơ sở dữ liệu danh sách đen nội bộ và dữ liệu AML quốc tế để thực hiện kiểm tra rủi ro (UC-006). |
| **DEP-005** | Hệ thống quản lý danh tính (IAM) | Phụ thuộc module Identity & Access Management để cấp token phiên, phân quyền người dùng và Admin sau khi tài khoản được tạo. |
| **DEP-006** | Hạ tầng Cloud / On-premise | Toàn bộ service (App, eKYC Engine, API Gateway) phụ thuộc vào hạ tầng máy chủ đang vận hành. Nếu hạ tầng không đủ năng lực, mục tiêu NFR Scalability & Performance không đạt được. |

---

### 4. External Systems (Hệ thống bên ngoài)

| System | Purpose | Interface |
| :--- | :--- | :--- |
| **eKYC Engine (Vendor / In-house AI)** | Thực hiện các bước OCR, Liveness Check và Face Matching. Là "bộ não" xử lý sinh trắc học của toàn bộ luồng. | REST API over HTTPS; Request/Response JSON; Timeout mặc định 5 giây. |
| **SMS Gateway (VD: VNPT, Viettel, Twilio)** | Gửi OTP xác thực SĐT và tin nhắn thông báo kết quả mở tài khoản cho khách hàng. | API gọi ra (Outbound); REST API; mô hình Fire-and-Forget. |
| **Email Service (VD: SendGrid, AWS SES)** | Gửi Email chào mừng, Email thông báo kết quả Onboarding và Email lỗi hồ sơ. | REST API; Template-based Email. |
| **Core Banking System** | Tiếp nhận dữ liệu khách hàng đã được eKYC, tạo hồ sơ CIF và cấp Số tài khoản thanh toán tự động. | API nội bộ (Internal API) hoặc Message Queue (MQ); JSON/XML. |
| **Hệ thống AML / Watchlist** | Kiểm tra Họ tên, Số CCCD của KH có nằm trong danh sách đen, danh sách rửa tiền trong nước và quốc tế hay không. | REST API / Database Query; Real-time lookup; Response: Clear / Match / Review. |
| **CSDL Quốc gia về Dân cư (Bộ Công an) - Phase 2** | Xác minh thông tin CCCD thực tế với CSDL dân cư của Bộ Công an để tăng độ chính xác và phòng chống CCCD giả. | API tích hợp qua cổng DVC Quốc gia; JSON; Yêu cầu chứng thực điện tử. |

---

## Phân Tích Yêu Cầu Dữ Liệu (Data Requirements)

> **Nguyên tắc phân loại:** Sensitive Level được phân loại theo 3 mức: 🔴 **Highly Sensitive** (Tuyệt mật - chỉ hệ thống truy cập), 🟡 **Sensitive** (Bảo mật - phân quyền chặt), 🟢 **Internal** (Nội bộ - phân quyền thông thường).

### 1. Business Data (Dữ liệu nghiệp vụ)

Dữ liệu thu thập trực tiếp từ khách hàng phục vụ Onboarding.

| Data Name | Description | Source | Validation Rule | Storage | Sensitive Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Số điện thoại | SĐT dùng để định danh ban đầu và nhận OTP. | Khách hàng tự nhập | - Định dạng 10 chữ số, bắt đầu bằng 03x, 07x, 08x, 09x.<br>- Chưa tồn tại trong hệ thống. | DB Profile Service; Mã hóa một chiều (Hash). | 🟡 Sensitive |
| Họ và tên | Họ và tên đầy đủ theo CCCD. | OCR Engine (từ ảnh CCCD) | - Không rỗng (Not Null).<br>- Chỉ chứa ký tự tiếng Việt và khoảng trắng.<br>- Độ dài 2–80 ký tự. | DB Core Banking (CIF). | 🟡 Sensitive |
| Ngày sinh | Ngày tháng năm sinh theo CCCD. | OCR Engine | - Định dạng DD/MM/YYYY.<br>- KH phải >= 18 tuổi tính đến ngày đăng ký (BR-002). | DB Core Banking (CIF). | 🟡 Sensitive |
| Số CCCD | Mã định danh cá nhân 12 chữ số. | OCR Engine | - Đúng 12 chữ số.<br>- Không trùng lặp trong CSDL (BR-001).<br>- Checksum hợp lệ. | DB Core Banking (CIF); Mã hóa AES-256. | 🔴 Highly Sensitive |
| Giới tính | Giới tính của khách hàng (Nam/Nữ). | OCR Engine | - Chỉ nhận giá trị: M (Male) / F (Female). | DB Core Banking (CIF). | 🟢 Internal |
| Nơi thường trú | Địa chỉ thường trú theo CCCD. | OCR Engine | - Không rỗng.<br>- Độ dài tối đa 255 ký tự. | DB Core Banking (CIF). | 🟡 Sensitive |
| Ngày hết hạn CCCD | Ngày hết hạn của thẻ CCCD. | OCR Engine | - Định dạng DD/MM/YYYY.<br>- Ngày hết hạn phải > ngày đăng ký (BR-003). | DB eKYC Session; Xóa sau 30 ngày. | 🟡 Sensitive |

---

### 2. Master Data (Dữ liệu danh mục)

Dữ liệu tham chiếu dùng cho validation và phân loại trong hệ thống.

| Data Name | Description | Source | Validation Rule | Storage | Sensitive Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Danh mục loại tài khoản | Các loại tài khoản ngân hàng (Thanh toán, Tiết kiệm...). | Core Banking Admin | - Phải nằm trong danh sách được phê duyệt. | DB Core Banking; Read-only. | 🟢 Internal |
| Danh sách Blacklist / Watchlist | CCCD, Họ tên thuộc danh sách cấm mở tài khoản (AML/CTF). | Phòng Tuân thủ nội bộ + Bộ Công an + FATF | - Cập nhật định kỳ tối thiểu 1 lần/ngày.<br>- Bổ sung realtime khi có cảnh báo khẩn. | DB AML Service; Access log bắt buộc. | 🔴 Highly Sensitive |
| Mã ngành nghề (Occupation Code) | Danh mục nghề nghiệp chuẩn theo quy định ngân hàng. | Phòng Compliance nội bộ | - Phải nằm trong bảng mã chuẩn. | DB Reference Data; Read-only. | 🟢 Internal |
| Cấu hình Threshold AI | Các tham số cấu hình của AI (Face Matching %, OCR Confidence %). | System Admin qua Admin Portal | - Face Matching: 90% ≤ threshold ≤ 99%.<br>- OCR Confidence: 80% ≤ threshold ≤ 99%. | DB Config Service; Audit log khi thay đổi. | 🟡 Sensitive |

---

### 3. Transaction Data (Dữ liệu giao dịch)

Dữ liệu phát sinh trong từng phiên đăng ký của khách hàng.

| Data Name | Description | Source | Validation Rule | Storage | Sensitive Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| eKYC Session ID | Mã định danh duy nhất cho mỗi phiên eKYC. | Hệ thống tự sinh | - UUID v4, không trùng lặp.<br>- Tự động hết hiệu lực sau 30 phút không hoạt động. | DB Session Service; TTL 24h. | 🟢 Internal |
| OTP Code | Mã xác thực một lần gửi qua SMS. | Hệ thống tự sinh | - 6 chữ số, ngẫu nhiên.<br>- Hiệu lực 5 phút.<br>- Chỉ dùng được 1 lần. | Cache (Redis); Xóa ngay sau khi xác thực thành công. | 🔴 Highly Sensitive |
| Trạng thái phiên eKYC | Trạng thái hiện tại của phiên đăng ký (IN_PROGRESS, PASS, FAIL, REJECTED). | eKYC Engine | - Chỉ cho phép các giá trị enum đã định nghĩa.<br>- Không thể hoàn tác từ PASS/REJECTED về IN_PROGRESS. | DB Session Service; Immutable after finalized. | 🟡 Sensitive |
| Kết quả Face Matching Score | Điểm % trùng khớp khuôn mặt do AI trả về. | eKYC Engine | - Giá trị thực (Float): 0.00 – 100.00.<br>- Pass nếu >= ngưỡng cấu hình (mặc định 95%). | DB eKYC Audit Log; Không được phép sửa đổi. | 🔴 Highly Sensitive |
| Kết quả OCR Confidence | Điểm % độ tin cậy trích xuất văn bản từ CCCD. | eKYC Engine | - Giá trị thực (Float): 0.00 – 100.00 cho từng trường. | DB eKYC Audit Log; Không được phép sửa đổi. | 🟡 Sensitive |
| Số tài khoản mới | Số tài khoản thanh toán được Core Banking cấp sau khi Onboarding thành công. | Core Banking | - Đúng định dạng số tài khoản nội bộ (VD: 14 chữ số).<br>- Không trùng lặp. | DB Core Banking; Masked khi hiển thị trên App. | 🔴 Highly Sensitive |

---

### 4. Audit Data (Dữ liệu kiểm toán)

Dữ liệu ghi vết để phục vụ tra cứu, điều tra sự cố và tuân thủ pháp lý.

| Data Name | Description | Source | Validation Rule | Storage | Sensitive Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Audit Trail Log | Nhật ký chi tiết toàn bộ hành động trong phiên eKYC: thời điểm, thao tác, kết quả. | Hệ thống tự ghi (System-generated) | - Không được phép xóa hoặc sửa (Immutable).<br>- Gồm: Session ID, Timestamp, User Action, System Response, Error Code (nếu có). | Log Storage (WORM); Lưu trữ tối thiểu 5 năm (BC-004, NFR-009). | 🔴 Highly Sensitive |
| Lịch sử thay đổi Threshold | Ghi nhận mọi thay đổi tham số AI do Admin thực hiện. | Admin Portal | - Ghi đầy đủ: Admin ID, Giá trị cũ, Giá trị mới, Timestamp. | DB Config Audit Log; Lưu tối thiểu 3 năm. | 🟡 Sensitive |
| Log từ chối hồ sơ | Chi tiết lý do và thời điểm hệ thống Auto-Reject một phiên eKYC. | eKYC Engine, Core Banking | - Ghi rõ mã lỗi (Error Code) và nhóm nguyên nhân (AML, Blacklist, Fake ID, Retry exceeded). | Log Storage; Access chỉ dành cho Compliance & IT. | 🔴 Highly Sensitive |

---

### 5. Biometric Data (Dữ liệu sinh trắc học)

Đây là nhóm dữ liệu **nhạy cảm nhất** trong toàn hệ thống. Tuân thủ nghiêm ngặt BC-004 và NFR-008.

| Data Name | Description | Source | Validation Rule | Storage | Sensitive Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Ảnh mặt trước CCCD | Hình ảnh mặt trước thẻ CCCD do KH chụp. | Camera thiết bị KH | - Định dạng JPEG/PNG.<br>- Kích thước tối thiểu 1280x720px.<br>- Dung lượng tối đa 5MB. | Object Storage (Encrypted); Xóa sau khi OCR hoàn tất (trong 24h). | 🔴 Highly Sensitive |
| Ảnh mặt sau CCCD | Hình ảnh mặt sau thẻ CCCD do KH chụp. | Camera thiết bị KH | - Tiêu chuẩn như ảnh mặt trước. | Object Storage (Encrypted); Xóa sau khi OCR hoàn tất (trong 24h). | 🔴 Highly Sensitive |
| Video Liveness | Đoạn video ghi lại cử chỉ khuôn mặt của KH trong bước Liveness Check. | Camera thiết bị KH | - Định dạng MP4/WebM.<br>- Thời lượng 3–15 giây.<br>- Phải được mã hóa khi truyền tải. | Object Storage (Encrypted, WORM); Lưu tối thiểu 5 năm theo NFR-009. | 🔴 Highly Sensitive |
| Face Feature Vector | Vector đặc trưng khuôn mặt (embedding) được trích xuất từ AI để so sánh. Không phải ảnh gốc. | eKYC Engine | - Dạng array số thực (Float32).<br>- Không thể tái tạo lại ảnh gốc từ vector này. | DB eKYC (Encrypted); Xóa sau khi Face Matching hoàn tất. | 🔴 Highly Sensitive |
| Ảnh chân dung trích xuất từ CCCD | Ảnh khuôn mặt được AI crop ra từ mặt trước CCCD để phục vụ Face Matching. | eKYC Engine (từ ảnh CCCD) | - Phải phát hiện được đúng 1 khuôn mặt.<br>- Kích thước tối thiểu 200x200px. | Temp Storage; Xóa ngay sau khi Face Matching hoàn tất. | 🔴 Highly Sensitive |

---

## Rà Soát Bổ Sung: Actors & Stakeholders Còn Thiếu

> **Ghi chú BA:** Sau khi rà soát toàn bộ tài liệu phân tích (FR, NFR, Use Cases, Data Requirements, External Systems), xác định có **4 Actors** và **4 Stakeholders** chưa được đặc tả chi tiết đầy đủ. Phần dưới đây bổ sung các thành phần còn thiếu đó.

---

### A. Bổ Sung Actors Còn Thiếu

> **Đã có:** Khách hàng, Mobile Banking App, eKYC Engine, Core Banking System.
> **Bổ sung thêm:** Quản trị viên hệ thống, SMS/Email Gateway, AML/Watchlist System, API Gateway.

| Actor Name | Type | Responsibility | Interaction |
| :--- | :--- | :--- | :--- |
| **Quản trị viên hệ thống (System Admin)** | 👤 Human | - Giám sát hoạt động hệ thống eKYC qua Dashboard.<br>- Điều chỉnh ngưỡng tin cậy (Threshold) của AI Engine.<br>- Tra cứu và xuất báo cáo Audit Log khi có sự cố. | Đăng nhập Admin Portal → Xem Dashboard thống kê → Chỉnh tham số Threshold → Hệ thống lưu Audit Log thay đổi (UC-008 Admin, NFR-010, US-008). |
| **SMS/Email Gateway** | ⚙️ System (External) | - Nhận lệnh gửi OTP từ hệ thống và chuyển tiếp qua SMS/Email.<br>- Nhận lệnh gửi thông báo kết quả Onboarding (chào mừng / từ chối). | Mobile App → API Gateway → SMS Gateway → Thiết bị KH. Nếu SMS fail, tự động fallback sang Email (FR-011, UC-008). |
| **AML / Watchlist System** | ⚙️ System (External) | - Tiếp nhận thông tin KH (Họ tên, Số CCCD, Ngày sinh) từ luồng kiểm tra.<br>- Trả kết quả: Clear / Match / Review trong thời gian thực. | Core Banking Middleware gọi API → AML System tra cứu → Trả kết quả Clear/Match → Nếu Match: kích hoạt UC-009 Auto-Reject (BR-008, DEP-004). |
| **API Gateway / Middleware** | ⚙️ System (Internal) | - Đóng vai trò điều phối (Orchestrator) toàn bộ luồng API giữa Mobile App, eKYC Engine, Core Banking, và các dịch vụ bên ngoài.<br>- Xử lý Authentication, Rate Limiting, và Retry Logic. | Mobile App → API Gateway → Định tuyến sang eKYC Engine / Core Banking / SMS Gateway. Là trung tâm kiểm soát toàn bộ luồng STP, không được phép là Single Point of Failure (NFR-004, NFR-005). |

---

### B. Bổ Sung Stakeholders Còn Thiếu

> **Đã có:** Khối Bán lẻ, Vận hành, Risk & Compliance, IT, eKYC Vendor.
> **Bổ sung thêm:** Ban Giám đốc, Khách hàng cá nhân (Stakeholder), NHNN, Bộ Công an.

| Stakeholder | Interest | Responsibility | Influence |
| :--- | :--- | :--- | :--- |
| **Ban Giám đốc / Hội đồng Quản trị (Executive Sponsor)** | Đảm bảo dự án mang lại ROI, tăng trưởng thị phần khách hàng mới và nâng cao vị thế cạnh tranh của ngân hàng. | - Phê duyệt ngân sách và phạm vi dự án.<br>- Ra quyết định cuối cùng về Timeline ra mắt sản phẩm.<br>- Chịu trách nhiệm trước cơ quan quản lý về tuân thủ pháp lý. | 🔴 **Rất cao** — Quyết định Go/No-go của toàn bộ dự án. Là người duy nhất có thể điều chỉnh phạm vi hoặc ngân sách (BC-005). |
| **Khách hàng cá nhân (End User / Customer)** | Trải nghiệm mở tài khoản nhanh chóng, dễ dàng, an toàn mà không cần đến chi nhánh. | - Cung cấp thông tin và dữ liệu sinh trắc học chính xác.<br>- Chấp thuận điều khoản thu thập dữ liệu cá nhân.<br>- Báo cáo sự cố (qua Hotline) nếu phát hiện gian lận. | 🟡 **Trung bình** — Không tham gia quyết định thiết kế, nhưng tỷ lệ chấp nhận (Adoption Rate) và phản hồi là KPI đo lường thành công sản phẩm. |
| **Ngân hàng Nhà nước Việt Nam (NHNN) — Cơ quan Quản lý** | Đảm bảo hệ thống eKYC của ABC Bank tuân thủ đúng các quy định pháp lý về định danh điện tử, phòng chống rửa tiền và bảo vệ người tiêu dùng. | - Ban hành và cập nhật các Thông tư, Quy định điều chỉnh hoạt động eKYC (BC-001).<br>- Thanh tra, kiểm tra định kỳ hệ thống ngân hàng.<br>- Cấp phép hoạt động cho quy trình eKYC của ngân hàng. | 🔴 **Rất cao** — Có quyền yêu cầu ngừng hoạt động hệ thống nếu không tuân thủ. Mọi thay đổi lớn về luồng eKYC đều phải được NHNN chấp thuận. |
| **Bộ Công an — CSDL Quốc gia về Dân cư (Phase 2)** | Cung cấp dữ liệu xác minh CCCD chính thống để nâng cao độ tin cậy của quy trình định danh điện tử. | - Vận hành và bảo đảm tính khả dụng của API xác minh CCCD thời gian thực.<br>- Đảm bảo dữ liệu CSDL dân cư được cập nhật và chính xác. | 🟡 **Trung bình (Phạm vi Phase 2)** — Không ảnh hưởng đến MVP nhưng là điều kiện cần để nâng cấp độ chính xác xác minh CCCD, giảm tỷ lệ gian lận (DEP-006, External System Phase 2). |

---

## Rà Soát & Phân Loại Lại Business Rules

### Bước 1: Kết quả rà soát — Phân biệt Business Rule vs. Assumption

Sau khi rà soát kỹ lưỡng 8 Business Rules (BR-001 đến BR-008) dựa trên tiêu chí:
- **Business Rule thực sự:** Phát sinh từ chính sách ngân hàng, quy định pháp lý, hoặc quy trình vận hành đã được phê duyệt.
- **Assumption (Giả định):** Con số cụ thể hoặc chính sách chưa được xác nhận chính thức, được BA đặt ra để phân tích trong điều kiện thiếu thông tin.

| ID | Quy tắc | Phân loại | Lý do |
| :--- | :--- | :--- | :--- |
| **BR-001** | 1 CIF - 1 ID | ✅ **Business Rule** | Đây là chính sách ngân hàng chuẩn nhằm ngăn tạo tài khoản trùng lặp, có thể kiểm chứng từ quy định nội bộ Core Banking. |
| **BR-002** | Độ tuổi >= 18 | ✅ **Business Rule** | Căn cứ pháp lý rõ ràng: Luật Các Tổ chức Tín dụng số 47/2010/QH12 và Bộ Luật Dân sự về năng lực hành vi dân sự đầy đủ. |
| **BR-003** | CCCD còn hiệu lực | ✅ **Business Rule** | Yêu cầu kiểm tra hiệu lực giấy tờ là thông lệ pháp lý bắt buộc trong nhận biết KH (KYC). Có thể xác minh từ quy trình nghiệp vụ. |
| **BR-004** | Face Matching >= **95%** | ⚠️ **Business Rule (Phần nội dung) + Assumption (Con số cụ thể)** | **Quy tắc:** Hệ thống phải yêu cầu Face Matching đạt một ngưỡng tối thiểu — đây là Business Rule. **Assumption:** Con số "95%" là giả định kỹ thuật của BA, chưa có tài liệu nào từ ABC Bank xác nhận ngưỡng này. Ngưỡng thực tế phụ thuộc vào vendor và khẩu vị rủi ro của ngân hàng. |
| **BR-005** | OCR Confidence >= **90%** | ⚠️ **Business Rule (Phần nội dung) + Assumption (Con số cụ thể)** | **Quy tắc:** OCR phải đạt độ tin cậy tối thiểu trước khi chấp nhận — đây là Business Rule. **Assumption:** Con số "90%" là giả định kỹ thuật, cần được xác nhận qua UAT với vendor OCR cụ thể. |
| **BR-006** | Liveness phải Pass | ✅ **Business Rule** | Đây là yêu cầu bảo mật bắt buộc, phù hợp với chuẩn ISO 30107-3 về Presentation Attack Detection và thông lệ eKYC toàn cầu. |
| **BR-007** | Retry <= **3 lần**, khóa **24 giờ** | ⚠️ **Business Rule (Phần nội dung) + Assumption (Tham số cụ thể)** | **Quy tắc:** Hệ thống phải giới hạn số lần thử lại và có cơ chế khóa để chống Brute-force — đây là Business Rule. **Assumption:** "3 lần" và "24 giờ" là tham số BA đặt ra dựa trên thông lệ, chưa được Risk & Compliance xác nhận. |
| **BR-008** | Kiểm tra AML/Blacklist | ✅ **Business Rule** | Bắt buộc theo Luật Phòng, chống rửa tiền số 14/2022/QH15 và quy định NHNN. Đây là Compliance Rule có căn cứ pháp lý rõ ràng. |

> **Hành động cần thực hiện (Action Items):**
> - 🔴 **BR-004:** Cần xác nhận ngưỡng Face Matching chính xác với đội Risk & Compliance và vendor eKYC. Đề xuất đưa vào buổi **BA Workshop** hoặc **Sign-off meeting** để chốt con số.
> - 🔴 **BR-005:** Tương tự BR-004. Cần chạy POC với vendor OCR để xác định ngưỡng phù hợp với font chữ tiếng Việt.
> - 🟡 **BR-007:** Cần xác nhận tham số Retry limit và Lockout duration với đội Vận hành (Operations) và Risk.

---

### Bước 2: Chuyển các tham số giả định sang Assumptions

Bổ sung vào danh sách Assumptions của hệ thống (không xóa BR-004, BR-005, BR-007 vì **phần nội dung quy tắc** vẫn là Business Rule, chỉ tách riêng **tham số cụ thể**):

| Assumption ID | Nội dung giả định | Liên quan đến | Cần xác nhận từ |
| :--- | :--- | :--- | :--- |
| **ASMP-006** | Ngưỡng Face Matching tối thiểu được giả định là **95%** cho phiên bản MVP. | BR-004 | Risk & Compliance + eKYC Vendor |
| **ASMP-007** | Ngưỡng OCR Confidence tối thiểu được giả định là **90%** cho các trường dữ liệu trọng yếu. | BR-005 | eKYC Vendor (sau POC) + IT |
| **ASMP-008** | Số lần thử lại tối đa được giả định là **3 lần**; thời gian khóa phiên được giả định là **24 giờ**. | BR-007 | Operations + Risk |

---

### Bước 3: Phân loại lại Business Rules theo nhóm

| Nhóm | ID | Quy tắc | Căn cứ |
| :--- | :--- | :--- | :--- |
| **✅ Validation Rules** | BR-001 | 1 CIF - 1 ID | Chính sách ngân hàng — tránh trùng lặp hồ sơ KH. |
| **✅ Validation Rules** | BR-002 | Độ tuổi >= 18 | Luật Các Tổ chức Tín dụng — năng lực hành vi dân sự. |
| **✅ Validation Rules** | BR-003 | CCCD phải còn hiệu lực | Quy trình KYC chuẩn — giấy tờ phải hợp lệ tại thời điểm đăng ký. |
| **✅ Validation Rules** | BR-004 | Face Matching >= [Ngưỡng xác nhận] | Yêu cầu đối chiếu sinh trắc học — nội dung là quy tắc, tham số cần xác nhận. |
| **✅ Validation Rules** | BR-005 | OCR Confidence >= [Ngưỡng xác nhận] | Yêu cầu chất lượng dữ liệu đầu vào — nội dung là quy tắc, tham số cần xác nhận. |
| **🔒 Security Rules** | BR-006 | Liveness Check bắt buộc Pass | Chống giả mạo sinh trắc học theo chuẩn ISO 30107-3. |
| **🔒 Security Rules** | BR-007 | Giới hạn số lần Retry + Lockout | Chống tấn công Brute-force và lạm dụng hệ thống. |
| **⚖️ Compliance Rules** | BR-008 | Kiểm tra AML/Blacklist bắt buộc | Luật Phòng, chống rửa tiền 14/2022/QH15 + Thông tư NHNN. |

---

## Requirements Traceability Matrix (RTM)

> **Mục đích:** Đảm bảo mọi Business Objective đều được triển khai đầy đủ xuống tận Acceptance Criteria. Bất kỳ hàng nào có ô trống đều là **Gap** cần điều tra và lấp đầy trước khi development.

| Business Objective | Business Process | Functional Requirement | Business Rule | User Story | Use Case | Acceptance Criteria (Key) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BO-1:** Tự động hóa 100% (STP - Zero Manual Operation) | Đăng ký & xác thực SĐT | FR-001 Nhập thông tin đăng ký<br>FR-002 Xác thực OTP | BR-001 (1 CIF - 1 ID) | US-001 | UC-001 | - SĐT hợp lệ, chưa tồn tại.<br>- OTP gửi trong 5 giây.<br>- Sai OTP 3 lần → khóa 5 phút. |
| **BO-1:** Tự động hóa 100% (STP - Zero Manual Operation) | Chụp & xác thực CCCD | FR-003 Chụp ảnh CCCD 2 mặt<br>FR-005 Kiểm tra tính hợp lệ giấy tờ | BR-003 (CCCD còn hiệu lực) | US-002 | UC-002 | - Auto-capture khi khung hình ổn định.<br>- KH có thể Preview & chụp lại.<br>- Phát hiện ảnh cắt ghép → báo lỗi. |
| **BO-1:** Tự động hóa 100% (STP - Zero Manual Operation) | OCR trích xuất dữ liệu | FR-004 Trích xuất thông tin (OCR) | BR-005 (OCR Confidence ≥ ngưỡng) | US-003 | UC-003 | - Trích xuất đủ 6 trường dữ liệu.<br>- Confidence Score ≥ ngưỡng đã xác nhận.<br>- Hết hạn CCCD → báo lỗi. |
| **BO-1:** Tự động hóa 100% (STP - Zero Manual Operation) | Kiểm tra thực thể sống (Liveness) | FR-006 Liveness Check | BR-006 (Liveness bắt buộc Pass) | US-004 | UC-004 | - Yêu cầu cử chỉ ngẫu nhiên.<br>- Video mã hóa khi truyền tải.<br>- Fail/Suspected → yêu cầu làm lại. |
| **BO-1:** Tự động hóa 100% (STP - Zero Manual Operation) | Đối chiếu khuôn mặt (Face Matching) | FR-007 Face Matching | BR-004 (Score ≥ ngưỡng) | US-005 | UC-005 | - Score ≥ ngưỡng đã xác nhận → Pass.<br>- Kết quả trả về trong ≤ 3 giây. |
| **BO-1:** Tự động hóa 100% (STP - Zero Manual Operation) | Xác nhận thông tin & tạo tài khoản | FR-008 Xác nhận thông tin<br>FR-009 Tự động tạo CIF & Tài khoản | BR-001, BR-002, BR-003, BR-008 | US-006 | UC-006, UC-007 | - Toàn bộ Pass eKYC → Auto-tạo CIF.<br>- Không sinh hồ sơ trạng thái Pending.<br>- AML Clear → cấp số tài khoản. |
| **BO-2:** Tối ưu chi phí & nguồn lực | OCR thay thế nhập liệu thủ công | FR-004 Trích xuất thông tin (OCR) | BR-005 (OCR Confidence ≥ ngưỡng) | US-003 | UC-003 | - KH không cần nhập tay thông tin CCCD.<br>- Tỷ lệ nhập tay = 0% cho hồ sơ OCR thành công. |
| **BO-2:** Tối ưu chi phí & nguồn lực | Xử lý thất bại tự động | FR-013 Auto-Reject | BR-007 (Retry ≤ giới hạn) | US-007 | UC-009 | - Không chuyển hồ sơ sang Manual Queue.<br>- Vượt giới hạn retry → Auto-Reject + Log. |
| **BO-3:** Nâng cao trải nghiệm KH (CX) | Thông báo kết quả ngay lập tức | FR-010 Hiển thị thông báo App<br>FR-011 Gửi SMS/Email chào mừng | — | US-001 (follow-up), US-006 | UC-008 | - Màn hình "Mở tài khoản thành công" hiển thị ngay.<br>- SMS/Email gửi trong vòng 30 giây sau khi tạo tài khoản. |
| **BO-3:** Nâng cao trải nghiệm KH (CX) | Cảnh báo lỗi hữu ích | FR-012 Cảnh báo ảnh kém chất lượng | — | US-007 | UC-009 | - Thông báo lỗi nêu rõ nguyên nhân (Blur/Glare/Expire).<br>- Drop-off rate tại màn hình eKYC ≤ 15% (NFR-011). |
| **BO-4:** Quản trị rủi ro & Tuân thủ | Kiểm tra AML/Blacklist | FR-009 (bước kiểm tra trong STP) | BR-008 (AML/Blacklist Check) | US-006 | UC-006 | - Kết quả AML: Match → Auto-Reject tức thì.<br>- Kết quả AML: Clear → Tiếp tục luồng. |
| **BO-4:** Quản trị rủi ro & Tuân thủ | Chống giả mạo (Anti-Fraud) | FR-006 Liveness<br>FR-007 Face Matching<br>FR-005 Kiểm tra tính hợp lệ CCCD | BR-006, BR-004, BR-003 | US-004, US-005 | UC-004, UC-005 | - Liveness: Pass bắt buộc trước Face Matching.<br>- Phát hiện Deepfake → Reject ngay.<br>- Ảnh CCCD bị chỉnh sửa → Fail. |
| **BO-4:** Quản trị rủi ro & Tuân thủ | Audit & Logging | NFR-007 (Audit Logging) | — | US-008 (Admin) | UC-009 (ghi Log) | - Mọi action trong phiên eKYC được ghi log đầy đủ.<br>- Log Immutable, lưu tối thiểu 5 năm.<br>- Admin tra cứu được qua Portal. |
| **BO-4:** Quản trị rủi ro & Tuân thủ | Giám sát & điều chỉnh hệ thống | NFR-010 (Maintainability) | — | US-008 | — | - Admin thay đổi Threshold không cần deploy.<br>- Lịch sử thay đổi Threshold được Audit Log ghi lại. |

---

### Ghi chú RTM

| Ký hiệu | Ý nghĩa |
| :--- | :--- |
| **—** | Không có liên kết trực tiếp tới Business Rule ở cấp độ này (NFR hoặc UX requirement) |
| ⚠️ **[Gap]** | Nếu một ô RTM để trống mà không phải dấu "—", đó là GAP cần điền. |
| 🔴 **Tham số chưa xác nhận** | BR-004 (Face Matching %), BR-005 (OCR %), BR-007 (Retry/Lockout) vẫn đang dùng giá trị Assumption (ASMP-006, ASMP-007, ASMP-008). Cần Sign-off trước Sprint 1. |

---

## Rà Soát Tổng Thể — Lead Business Analyst Review

### Kết quả Gap Analysis

| Hạng mục kiểm tra | Kết quả | Chi tiết |
| :--- | :--- | :--- |
| Phần nào bị thiếu trong tài liệu? | ⚠️ **Thiếu 2 NFR** | NFR-Recoverability (DR/RPO/RTO) và NFR-Compatibility (OS support) chưa được đặc tả. |
| FR nào chưa có User Story? | ⚠️ **Thiếu 4 US** | FR-005, FR-008, FR-010, FR-011 không có US riêng. |
| US nào chưa có Use Case? | ✅ **Đầy đủ** | US-001→UC-001, US-002→UC-002, US-003→UC-003, US-004→UC-004, US-005→UC-005, US-006→UC-006/007, US-007→UC-009, US-008→US-008/Admin. |
| BR nào chưa được áp dụng? | ⚠️ **BR-002 thiếu FR tường minh** | BR-002 (Độ tuổi ≥ 18) được xử lý ngầm trong UC-006 nhưng không có FR nào được gắn nhãn validate tuổi một cách tường minh. Hiện tại đang "ẩn" vào FR-009. |
| NFR nào chưa đầy đủ? | ⚠️ **Thiếu 2 NFR** | Recoverability (DR) và Compatibility chưa có. |

---

### Bổ Sung Các Thành Phần Còn Thiếu

#### A. User Stories bổ sung

> **Lý do bổ sung:** FR-005 (Kiểm tra tính hợp lệ CCCD) và FR-008 (Xác nhận thông tin) có Primary Actor là người dùng/hệ thống nhưng chưa có US để traceability rõ ràng. FR-010 và FR-011 là 2 FR riêng biệt trong nhóm Notification cần US để QA có thể viết test case.

| ID | User Story | Priority | Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **US-009** | **As an** Hệ thống eKYC Engine<br>**I want** tự động kiểm tra tính hợp lệ của CCCD sau khi nhận ảnh<br>**So that** phát hiện sớm các trường hợp giấy tờ giả mạo, hết hạn trước khi đưa vào luồng xử lý tiếp theo. | High | - Phát hiện CCCD bị cắt ghép (Photoshop) → trả về mã lỗi `FAKE_ID`.<br>- Phát hiện CCCD hết hạn → trả về mã lỗi `EXPIRED_ID`.<br>- Phát hiện CCCD bị che khuất một phần → trả về mã lỗi `INCOMPLETE_ID`.<br>- Kết quả trả về trong ≤ 2 giây. |
| **US-010** | **As a** Khách hàng mới<br>**I want** xem lại và xác nhận thông tin cá nhân đã được OCR trích xuất từ CCCD<br>**So that** tôi đảm bảo dữ liệu đăng ký là chính xác trước khi tài khoản được tạo. | High | - Màn hình hiển thị đầy đủ thông tin OCR: Họ tên, CCCD, Ngày sinh, Địa chỉ.<br>- KH có thể chỉnh sửa các trường không trọng yếu (Email, Nghề nghiệp) nếu cần.<br>- KH nhấn "Xác nhận" → dữ liệu được đóng gói thành Payload gửi đi.<br>- Không cho phép chỉnh sửa Số CCCD và Ngày sinh (chỉ đọc). |
| **US-011** | **As a** Khách hàng mới<br>**I want** nhận thông báo trực tiếp trên App ngay khi tài khoản được cấp thành công<br>**So that** tôi biết ngay kết quả mà không cần rời khỏi ứng dụng hay chờ thêm. | Medium | - Sau khi Core Banking cấp tài khoản, màn hình "Chúc mừng" hiển thị tự động ≤ 3 giây.<br>- Hiển thị rõ Số tài khoản (có Mask 4 số cuối) và hướng dẫn bước tiếp theo.<br>- Có nút "Nạp tiền ngay" và "Về Trang chủ". |
| **US-012** | **As a** Khách hàng mới<br>**I want** nhận SMS và/hoặc Email xác nhận mở tài khoản thành công<br>**So that** tôi có bằng chứng lưu trữ và có thể tra cứu thông tin tài khoản sau này. | Medium | - SMS gửi đến SĐT đã đăng ký trong vòng 60 giây sau khi tài khoản được Active.<br>- Email gửi đến địa chỉ email (nếu KH đã cung cấp) kèm hướng dẫn sử dụng.<br>- Nếu SMS thất bại, tự động gửi In-app notification thay thế (Fallback).<br>- Nội dung SMS/Email phải mask Số tài khoản (chỉ hiển thị 4 số cuối). |

---

#### B. Functional Requirement bổ sung — Kiểm tra điều kiện tuổi (BR-002)

> **Lý do bổ sung:** BR-002 (Độ tuổi ≥ 18) hiện đang được xử lý ngầm bên trong UC-006 nhưng không có FR nào được gắn nhãn rõ ràng. Điều này tạo ra **traceability gap**: khi QA test BR-002, họ không biết test tại FR nào. Cần bổ sung FR-014 để map tường minh.

| ID | Tên chức năng | Mô tả | Actor | Input | Output | Business Value |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **FR-014** | Kiểm tra điều kiện tuổi (Age Validation) | Hệ thống tự động tính tuổi khách hàng dựa trên Ngày sinh (từ OCR) và ngày thực hiện đăng ký. Nếu KH chưa đủ 18 tuổi, từ chối hồ sơ và thông báo rõ lý do. | Middleware / Core Banking | Ngày sinh (từ OCR), Ngày hệ thống | Trạng thái: Pass (≥ 18) / Fail (< 18) + Thông báo lỗi | Tuân thủ Luật Các Tổ chức Tín dụng; ngăn mở tài khoản trái phép cho người chưa thành niên. |

---

#### C. NFR bổ sung

> **Lý do bổ sung:** Hệ thống ngân hàng luôn yêu cầu chiến lược phục hồi thảm họa (DR) và tương thích thiết bị (Compatibility). Đây là 2 nhóm NFR tiêu chuẩn đang bị thiếu trong tài liệu hiện tại.

| ID | Nhóm (Category) | Yêu cầu (Requirement) | Mô tả (Description) | Tiêu chí nghiệm thu (Acceptance Criteria) |
| :--- | :--- | :--- | :--- | :--- |
| **NFR-012** | **Recoverability (DR)** | Khả năng phục hồi thảm họa (Disaster Recovery) | Hệ thống phải có kế hoạch phục hồi khi xảy ra sự cố nghiêm trọng (server down, mất dữ liệu). | - **RTO (Recovery Time Objective):** Hệ thống khôi phục hoạt động trong ≤ 4 giờ sau sự cố.<br>- **RPO (Recovery Point Objective):** Dữ liệu phục hồi đến thời điểm ≤ 1 giờ trước sự cố.<br>- Kiểm tra DR drill tối thiểu 1 lần/năm và có báo cáo kết quả. |
| **NFR-013** | **Compatibility** | Tương thích thiết bị & hệ điều hành | Mobile App eKYC phải hoạt động ổn định trên các phiên bản hệ điều hành phổ biến nhất tại Việt Nam. | - **iOS:** Hỗ trợ từ iOS 14 trở lên (bao phủ >95% thiết bị Apple tại VN).<br>- **Android:** Hỗ trợ từ Android 9.0 (API 28) trở lên.<br>- Camera phải đạt tối thiểu 8MP để đảm bảo chất lượng ảnh cho OCR.<br>- Kết nối mạng tối thiểu 4G để truyền video Liveness. |

---

### Cập nhật RTM — Bổ sung các dòng còn thiếu

| Business Objective | Business Process | Functional Requirement | Business Rule | User Story | Use Case | Acceptance Criteria (Key) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BO-1:** STP/Zero Manual | Kiểm tra hợp lệ giấy tờ | **FR-005** Kiểm tra tính hợp lệ CCCD | BR-003, BR-006 | **US-009** *(bổ sung)* | UC-006 | Phát hiện CCCD giả/hết hạn → mã lỗi cụ thể ≤ 2 giây. |
| **BO-1:** STP/Zero Manual | Xác nhận thông tin KH | **FR-008** Xác nhận thông tin | — | **US-010** *(bổ sung)* | UC-006 | Không cho sửa CCCD/Ngày sinh; KH xác nhận → Payload hoàn chỉnh. |
| **BO-3:** Trải nghiệm KH | Thông báo thành công trên App | **FR-010** Hiển thị thông báo App | — | **US-011** *(bổ sung)* | UC-008 | Màn hình "Chúc mừng" ≤ 3 giây sau khi cấp TK. |
| **BO-3:** Trải nghiệm KH | Gửi SMS/Email xác nhận | **FR-011** Gửi SMS/Email | — | **US-012** *(bổ sung)* | UC-008 | SMS gửi ≤ 60 giây; Fallback sang In-app nếu SMS lỗi. |
| **BO-4:** Rủi ro & Tuân thủ | Kiểm tra điều kiện tuổi | **FR-014** *(bổ sung)* Age Validation | **BR-002** | US-006 | UC-006 | Tuổi < 18 → Auto-Reject + thông báo "Chưa đủ điều kiện theo quy định pháp luật". |
| **BO-4:** Rủi ro & Tuân thủ | Phục hồi hệ thống | NFR-012 DR/Recoverability | — | — | — | RTO ≤ 4h; RPO ≤ 1h; DR drill hàng năm. |
| **BO-3:** Trải nghiệm KH | Tương thích thiết bị | NFR-013 Compatibility | — | — | — | iOS ≥ 14; Android ≥ 9.0; Camera ≥ 8MP. |
