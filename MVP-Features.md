# Flappy-Devs — Hệ Thống Thu Gom Phế Liệu*

> **Tài liệu này mô tả phiên bản đầu tiên (MVP)** cho nền tảng kết nối người bán phế liệu với đơn vị thu mua, sử dụng Ma trận Tác động - Công sức (Impact-Effort Matrix) để xác định ưu tiên tính năng.

---

## 1. Tổng Quan Sản Phẩm

### Vấn Đề Cần Giải Quyết

Việc bán phế liệu hiện nay còn nhiều bất cập:
- Người bán không nắm được giá thị trường ở thời điểm hiện tại.
- Khó đặt lịch thu mua linh hoạt, thường phải chờ xe đi ngang qua.
- Thiếu minh bạch về phân loại phế liệu và giá cả.
- Chưa có kênh kết nối trực tiếp giữa người bán và các vựa thu mua uy tín.

### Đối Tượng Người Dùng

| Nhóm | Mô tả |
|------|-------|
| **Người bán** | Hộ gia đình, văn phòng có phế liệu cần bán | 
| **Đơn vị thu mua / Quản lý** | Vựa ve chai, công ty tái chế |

---

## 2. Danh Sách Toàn Bộ Tính Năng

### Nhóm A — Đặt Lịch Thu Gom

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| A1 | Chụp ảnh phế liệu | Người dùng chụp hoặc tải ảnh phế liệu cần bán |
| A2 | Chọn loại phế liệu | Phân loại: sắt, nhôm, đồng, giấy, nhựa, điện tử... |
| A3 | Xem giá cập nhật | Hiển thị bảng giá thu mua tại thời điểm đặt lịch |
| A4 | Hẹn giờ thu mua | Chọn ngày, khung giờ phù hợp |
| A5 | Chọn địa chỉ | Nhập tay hoặc dùng định vị để lấy vị trí |

### Nhóm B — Quản Lý Tài Khoản

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| B1 | Đăng ký / Đăng nhập | Xác thực qua số điện thoại (Mã OTP) |
| B2 | Hồ sơ người dùng | Tên, địa chỉ, lịch sử giao dịch |
| B3 | Sổ địa chỉ | Lưu nhiều địa chỉ thu gom thường dùng |

### Nhóm C — Theo Dõi & Thông Báo

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| C1 | Thông báo chốt lịch | Gửi thông báo trên ứng dụng khi lịch được chốt |
| C2 | Theo dõi đơn hàng | Chờ xác nhận -> Đã xác nhận -> Đang đến -> Hoàn thành |
| C3 | Nhắc nhở trước giờ | Gửi thông báo 1 giờ trước lịch hẹn |
| C4 | Cảnh báo đổi giá | Thông báo khi giá phế liệu biến động mạnh |

### Nhóm D — Thanh Toán & Giao Dịch

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| D1 | Lịch sử giao dịch | Xem lại các lần bán, số tiền đã nhận |
| D2 | Thanh toán điện tử | Chuyển khoản qua ví điện tử / ngân hàng |
| D3 | Tích điểm thưởng | Điểm tích lũy đổi ưu đãi cho người dùng thường xuyên |

### Nhóm E — Đánh Giá & Cộng Đồng

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| E1 | Đánh giá thu mua | Chấm điểm và nhận xét sau mỗi lần giao dịch |
| E2 | Chat với thu mua | Nhắn tin trực tiếp để trao đổi chi tiết |
| E3 | Tin tức tái chế | Bài viết về môi trường, hướng dẫn phân loại rác |

### Nhóm F — Quản Trị Hệ Thống

| ID | Tính Năng | Mô Tả |
|----|-----------|-------|
| F1a | Danh sách đơn hàng | Xem toàn bộ đơn: lọc theo ngày, trạng thái, khu vực |
| F1b | Chi tiết đơn hàng | Xem ảnh, loại hàng, khối lượng dự kiến, người đặt, giờ hẹn, bản đồ |
| F1c | Xác nhận / Từ chối | Duyệt hoặc từ chối đơn, có thể đổi giờ hẹn khi xác nhận |
| F1d | Cập nhật tiến độ | Đánh dấu "Đang đến" và "Hoàn thành" theo thực tế |
| F2 | Quản lý bảng giá | Cập nhật giá theo thị trường, theo khu vực |
| F3 | Quản lý vùng phục vụ | Thiết lập khu vực hoạt động của từng đơn vị thu mua |

---

## 3. Ma Trận Đánh Giá Tính Năng (Impact - Effort)

Phân loại tính năng dựa trên **Mức độ tác động đến người dùng** (Impact) và **Công sức phát triển** (Effort):

```text
    TÁC ĐỘNG CAO
         |
   Dễ Làm| Cần Đầu Tư
Hiệu Quả | Lâu Dài
  -------+-----------
Việc Nhỏ | Tốn Công
Dễ Làm   | Ít Hiệu Quả
         |
    TÁC ĐỘNG THẤP
    
 CÔNG SỨC ÍT ---- CÔNG SỨC NHIỀU
```

### Bảng Đánh Giá Chi Tiết

| ID | Tính Năng | Tác Động (1-5) | Công Sức (1-5) | Phân Loại | Làm MVP? |
|----|-----------|:---:|:---:|-----------|:---:|
| **A1** | Chụp ảnh phế liệu | 5 | 2 | Dễ làm, Hiệu quả cao | ✅ |
| **A2** | Chọn loại phế liệu | 5 | 2 | Dễ làm, Hiệu quả cao | ✅ |
| **A3** | Xem giá cập nhật | 5 | 3 | Dễ làm, Hiệu quả cao | ✅ |
| **A4** | Hẹn giờ thu mua | 5 | 3 | Dễ làm, Hiệu quả cao | ✅ |
| **A5** | Chọn địa chỉ (Định vị) | 5 | 2 | Dễ làm, Hiệu quả cao | ✅ |
| **B1** | Đăng ký / Đăng nhập | 5 | 2 | Dễ làm, Hiệu quả cao | ✅ |
| **C1** | Thông báo chốt lịch | 5 | 2 | Dễ làm, Hiệu quả cao | ✅ |
| **C2** | Theo dõi đơn hàng | 4 | 3 | Dễ làm, Hiệu quả cao | ✅ |
| **F2** | Quản lý bảng giá | 5 | 3 | Dễ làm, Hiệu quả cao | ✅ |
| **B2** | Hồ sơ người dùng | 3 | 2 | Việc nhỏ dễ làm | ✅ |
| **D1** | Lịch sử giao dịch | 4 | 2 | Dễ làm, Hiệu quả cao | ✅ |
| **E1** | Đánh giá thu mua | 4 | 2 | Dễ làm, Hiệu quả cao | ✅ |
| **C3** | Nhắc nhở trước giờ | 3 | 2 | Việc nhỏ dễ làm | ❌ |
| **B3** | Sổ địa chỉ | 3 | 2 | Việc nhỏ dễ làm | ❌ |
| **E2** | Chat với thu mua | 4 | 4 | Cần đầu tư lâu dài | ❌ |
| **D2** | Thanh toán điện tử | 4 | 4 | Cần đầu tư lâu dài | ❌ |
| **D3** | Tích điểm thưởng | 3 | 3 | Cần đầu tư lâu dài | ❌ |
| **C4** | Cảnh báo đổi giá | 3 | 3 | Cần đầu tư lâu dài | ❌ |
| **F1a**| Danh sách đơn hàng | 5 | 2 | Dễ làm, Hiệu quả cao | ✅ |
| **F1b**| Chi tiết đơn hàng | 5 | 3 | Dễ làm, Hiệu quả cao | ✅ |
| **F1c**| Xác nhận / Từ chối | 5 | 3 | Dễ làm, Hiệu quả cao | ✅ |
| **F1d**| Cập nhật tiến độ | 5 | 2 | Dễ làm, Hiệu quả cao | ✅ |
| **F3** | Quản lý vùng phục vụ| 3 | 4 | Tốn công ít hiệu quả | ❌ |
| **E3** | Tin tức tái chế | 2 | 3 | Tốn công ít hiệu quả | ❌ |

---

## 4. Các Tính Năng Cốt Lõi Cho MVP

Dựa trên bảng đánh giá, phiên bản đầu tiên (MVP) sẽ tập trung vào **16 tính năng** mang lại hiệu quả cao nhất với chi phí phát triển thấp nhất:

### Luồng 1 — Người Bán Đặt Lịch Thu Gom

```text
[1] Đăng ký / Đăng nhập (B1)
        |
[2] Chụp ảnh phế liệu (A1)
        |
[3] Chọn loại phế liệu (A2)
        |
[4] Xem giá thu mua (A3)
        |
[5] Chọn địa chỉ và Hẹn giờ (A4, A5)
        |
[6] Xác nhận đặt lịch
        |
[7] Nhận thông báo chốt lịch (C1)
        |
[8] Theo dõi trạng thái đơn hàng (C2)
        |
[9] Hoàn thành -> Đánh giá (E1) và Ghi nhận lịch sử (D1)
```

### Luồng 2 — Người Quản Lý Xử Lý Đơn Hàng

```text
[1] Đăng nhập tài khoản quản lý (B1)
        |
[2] Xem danh sách đơn hàng mới (F1a)
    |  Lọc theo: ngày / trạng thái / khu vực
        |
[3] Xem chi tiết đơn (F1b)
    |  Bao gồm: Ảnh, phân loại, ước lượng
    |  Người liên hệ, địa chỉ, giờ hẹn, bản đồ
        |
[4] Xác nhận / Từ chối / Chỉnh sửa giờ hẹn (F1c)
    |  -> Hệ thống tự động báo cho người bán (C1)
        |
[5] Cập nhật tiến độ: "Đang đến" -> "Hoàn thành" (F1d)
    |  -> Người bán cập nhật được tình hình tức thời (C2)
        |
[6] Đơn hoàn thành -> Người bán để lại đánh giá (E1)
```

### Danh Sách Tính Năng Cụ Thể Trong MVP

| # | ID | Tính Năng | Lý Do Lựa Chọn |
|---|-----|-----------|-----------|
| 1 | B1 | Đăng ký / Đăng nhập | Bắt buộc để xác định danh tính hai bên |
| 2 | A1 | Chụp ảnh phế liệu | Giúp định giá sơ bộ, tránh cãi vã lúc thu gom |
| 3 | A2 | Chọn loại phế liệu | Cần thiết để áp dụng đúng bảng giá |
| 4 | A3 | Xem giá cập nhật | Điểm ăn tiền của app, tạo sự minh bạch |
| 5 | A4 | Hẹn giờ thu mua | Lý do chính để người dùng tải app |
| 6 | A5 | Chọn địa chỉ | Định vị chuẩn giúp xe tải đến đúng nơi |
| 7 | C1 | Thông báo chốt lịch | Trải nghiệm cơ bản, giúp người bán an tâm |
| 8 | C2 | Theo dõi đơn hàng | Giảm bớt sốt ruột cho người chờ bán |
| 9 | D1 | Lịch sử giao dịch | Giúp người dùng tính toán thu nhập ve chai |
| 10 | E1 | Đánh giá thu mua | Bộ lọc tự nhiên để loại vựa thu mua làm ăn kém |
| 11 | F2 | Quản lý bảng giá | Tính năng sống còn của Admin để giá luôn chuẩn |
| 12 | B2 | Hồ sơ người dùng | Bắt buộc để quản lý tài khoản |
| 13 | F1a| Danh sách đơn hàng | Dashboard bắt buộc cho Admin điều phối việc |
| 14 | F1b| Chi tiết đơn hàng | Thông tin cốt lõi để chuẩn bị đúng xe, đúng người |
| 15 | F1c| Xác nhận / Từ chối | Nghiệp vụ chốt đơn hàng ngày của Admin |
| 16 | F1d| Cập nhật tiến độ | Đồng bộ thông tin, báo cho khách biết xe sắp tới |

---

## 5. Lý Do Lựa Chọn

### Vì Sao Chọn Các Tính Năng Này?

#### 1. Xử Lý Đúng Vấn đề lớn nhất nhất Của Người Dùng
Mục tiêu sống còn: **"Bán phế liệu nhanh, biết trước giá, gọi người thu mua dễ dàng."**
Nhóm tính năng từ A1 đến A5 xử lý trọn vẹn nhu cầu này mà không vẽ vời thêm tiện ích phức tạp.

#### 2. Tiêu Chí "Chỉ Cần Đủ Xài"
Phiên bản đầu không cần đẹp hay hoành tráng, chỉ cần **chạy trơn tru từ lúc đặt đến lúc bán xong**. Luồng đặt lịch 9 bước ở trên đã mang lại giá trị thiết thực ngay tắp lự.

#### 3. Bắt Buộc Phải Có Tính Năng Quản Trị Hệ Thống (Admin)
Làm app cho khách xong mà phía thu mua không có màn hình quản lý đơn thì hệ thống chết tắc. Vựa thu mua phải có chỗ để **nhìn thấy đơn -> chốt lịch -> báo xe đang tới**. Thiếu phần quản trị (F1a-F1d) thì khách đặt đơn cũng chẳng ai xử lý.

Đây là những thao tác thao tác quản lý dữ liệu cơ bản (CRUD), lập trình nhanh nhưng không thể thiếu để toàn bộ quy trình vận hành được.

#### 4. Những Tính Năng Cắt Bỏ & Lý Do

| Tính Năng Bị Cắt | Lý Do Bỏ Qua Lúc Này |
|-----------|---------------------|
| Thanh toán điện tử | Trả tiền mặt cho nhanh, tích hợp cổng thanh toán mất nhiều tuần code |
| Chat trực tiếp | Ban đầu cứ gọi điện thoại, làm chat realtime tốn rất nhiều công |
| Tích điểm, đổi quà | App mới ra chưa có ai dùng, làm tích điểm không giải quyết được gì |
| Tin tức, đọc báo | Khách lên app để bán ve chai lấy tiền, không phải đọc báo |
| Vẽ bản đồ vùng phục vụ | Có thể lập trình cứng (hard-code) khu vực ban đầu để tiết kiệm thời gian |

---

## 6. Lộ Trình Phát Triển

```text
+----------------------------------------------------------+
| GIAI ĐOẠN 1 — Ra Mắt MVP (Tháng 1-3)                     |
|                                                          |
| Phía người bán (Khách hàng):                             |
| [x] Đặt lịch thu gom (A1-A5)                             |
| [x] Đăng ký & Hồ sơ cá nhân (B1, B2)                     |
| [x] Thông báo & Xem tiến độ (C1, C2)                     |
| [x] Lịch sử bán & Đánh giá (D1, E1)                      |
|                                                          |
| Phía người mua (Admin / Vựa):                            |
| [x] Xem danh sách đơn hàng (F1a)                         |
| [x] Xem chi tiết thông tin (F1b)                         |
| [x] Xử lý chốt lịch / đổi giờ (F1c)                      |
| [x] Báo tình trạng xe chạy (F1d)                         |
| [x] Thay đổi bảng giá (F2)                               |
+----------------------------------------------------------+
         |
         v Chạy thử thực tế, xem phản hồi
+----------------------------------------------------------+
| GIAI ĐOẠN 2 — Cải Thiện Dịch Vụ (Tháng 4-6)              |
| [ ] Nhắn tin nội bộ (E2)                                 |
| [ ] Tích hợp chuyển khoản Momo/Ngân hàng (D2)            |
| [ ] Lưu nhiều địa chỉ lấy hàng (B3)                      |
| [ ] Báo thức nhắc nhở sắp đến giờ (C3)                   |
+----------------------------------------------------------+
         |
         v Tăng trưởng người dùng
+----------------------------------------------------------+
| GIAI ĐOẠN 3 — Mở Rộng Quy Mô (Tháng 7-12)                |
| [ ] Hệ thống tích điểm, đổi quà (D3)                     |
| [ ] Tự động báo khi giá ve chai tăng mạnh (C4)           |
| [ ] Cấu hình bản đồ vùng phục vụ động (F3)               |
| [ ] Thêm bài viết kiến thức môi trường (E3)              |
+----------------------------------------------------------+
```